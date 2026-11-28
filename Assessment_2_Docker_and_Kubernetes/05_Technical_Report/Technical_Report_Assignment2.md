# Technical Report: Application Containerization & Kubernetes Deployment

**Course:** Cloud DevOps  
**Assignment:** Containerization with Docker & Deployment with Kubernetes  
**Project:** MediFlow Medical Delivery Platform  
**Student Name:** Vanshika Bobade  
**PRN:** 202301040129  
**Submission Date:** 21 November 2026 / 27 November 2026  
**GitHub Repository:** [https://github.com/Vanshika6605/MedicalDeliveryPlatform/tree/assignment-2-kubernetes](https://github.com/Vanshika6605/MedicalDeliveryPlatform/tree/assignment-2-kubernetes)  
**Primary Report Document:** [`MediFlow Assignment 2 Kubernetes Report.pdf`](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/05_Technical_Report/MediFlow%20Assignment%202%20Kubernetes%20Report.pdf)  

---

## Executive Summary

This report documents the containerization of the **MediFlow** full-stack healthcare logistics and pharmacy management platform using Docker, followed by its orchestration and deployment on a local Kubernetes cluster. The frontend applicationâ€”built with React 18 and Viteâ€”is containerized via a multi-stage Docker build that packages production static assets into an optimized `nginx:alpine` image. The resulting tagged image (`mediflow-web:k8s-1.0`) is verified both in a standalone Docker runtime with mapped host ports, and as a horizontally scaled, self-healing workload consisting of three replicas in a Kubernetes cluster. The Kubernetes architecture enforces declarative desired state, zero-downtime rolling updates, CPU and memory resource governance, HTTP liveness and readiness health checks, and service exposure via a NodePort Service (`30080`).

---

## 1. System Overview & Architecture

MediFlow is a multi-role medical delivery and prescription fulfillment platform consisting of:
- **Client Tier (Frontend):** React 18, Tailwind CSS, Lucide icons, Vite tooling, served through Nginx.
- **Application Tier (Backend):** Node.js 22, Express REST API, JWT authentication, and WebSocket server.
- **Persistence Tier (Database):** PostgreSQL relational database with transactional schemas for users, pharmacies, orders, medicines, and delivery agents.

### Implementation Parameters

| Parameter | Specification |
| :--- | :--- |
| **Frontend Image** | `mediflow-web:k8s-1.0` |
| **Backend Image** | `mediflow-api:k8s-1.0` |
| **Standalone Web Access** | `http://127.0.0.1:8092` (mapped to container port 80) |
| **Kubernetes Namespace** | `mediflow-a2` |
| **Frontend Deployment** | 3 Nginx Replicas with RollingUpdate strategy (`maxSurge: 1`, `maxUnavailable: 0`) |
| **Resource Requests / Limits** | Requests: `50m` CPU, `64Mi` RAM; Limits: `200m` CPU, `128Mi` RAM |
| **Probes** | Liveness: HTTP `/` on port 80; Readiness: HTTP `/api/health` on port 80 |
| **Service Layer** | NodePort Service on external port `30080` targeting container port `80` |
| **Data Services** | 1 Express API Deployment & 1 PostgreSQL StatefulSet with PersistentVolumeClaim |

---

## 2. Part A â€“ Docker Containerization

### 2.1 Theoretical Foundations: Image vs. Container

A container platform decouples software from underlying hardware by containerizing code and dependencies.
- **Docker Image:** A passive, immutable, layered read-only bundle containing the filesystem, binaries, runtime libraries, environment variables, and metadata required to execute an application. Layers are content-addressed and cached.
- **Docker Container:** An active, isolated OS-level process instantiated from an image. It combines the image's read-only layers with an ephemeral Copy-on-Write (CoW) read-write layer, bounded by Linux kernel namespaces (PID, NET, MNT, IPC, UTS) and control groups (cgroups).

### 2.2 Multi-Stage Dockerfile Architecture

The application implements a multi-stage Dockerfile to eliminate build toolchains from the production runtime image:

```dockerfile
# Stage 1: Build React Vite frontend
FROM node:22-alpine AS frontend-build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY index.html vite.config.js ./
COPY public ./public
COPY frontend ./frontend
ENV VITE_API_URL=/api
RUN npm run build

# Stage 2: Production Nginx Web Server
FROM nginx:alpine AS web
COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=frontend-build /app/dist /usr/share/nginx/html
EXPOSE 80
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1
```

**Key Advantages:**
1. **Security Hardening:** The final `nginx:alpine` container contains no Node.js runtime, compilers, or npm build dependencies, eliminating extensive CVE attack vectors.
2. **Resource Efficiency:** The image size is reduced from over 600 MB (development environment) down to ~28 MB.
3. **Automated Healthcheck:** Probes web server vitality every 15 seconds.

### 2.3 Standalone Docker Execution & Verification

The Docker image was built and executed standalone using the following commands:
```powershell
# Build web image
docker build --target web --tag mediflow-web:k8s-1.0 .

# Inspect tag
docker image inspect mediflow-web:k8s-1.0 --format "{{json .RepoTags}}"

# Run standalone container
docker run -d --network mediflow-a2-test_default -p 127.0.0.1:8092:80 `
  --name mediflow-a2-test-web mediflow-web:k8s-1.0

# Verify running container
docker ps --filter "name=mediflow-a2-test-web"

# Healthcheck probe
curl.exe -fsS http://127.0.0.1:8092/api/health
```

**Execution Results:**
- Container started with ID `fa4aa87eb77940bbdb2687a747970c8762f2759eeb257eafe1ea60a0f4a8eefc`.
- Status: `Up (healthy)`. Host port `127.0.0.1:8092` successfully forwarded to container port `80`.
- Health probe curl returned `{"status":"ok","db":"postgresql"}`.
- Home page (`/home`) and Login page (`/login`) rendered without error.

---

## 3. Part B â€“ Kubernetes Deployment & Orchestration

### 3.1 Kubernetes System Architecture

Kubernetes orchestrates containerized workloads across a distributed cluster using a decoupled control plane and worker node model:

1. **Control Plane (Master Node):**
   - **`kube-apiserver`:** The REST interface through which all internal components and external clients communicate.
   - **`etcd`:** Distributed, reliable key-value store maintaining cluster configuration, desired states, and secrets.
   - **`kube-controller-manager`:** Runs reconciliation loops (DeploymentController, ReplicaSetController) that continuously steer actual cluster state toward desired state.
   - **`kube-scheduler`:** Selects candidate worker nodes for newly created Pods based on resource capacity, node selectors, taints, and affinities.

2. **Worker Nodes:**
   - **`kubelet`:** Agent managing Pod lifecycle, registering nodes, and executing container health probes.
   - **`kube-proxy`:** Manages network routing, packet forwarding, and virtual IP translation via iptables/IPVS.
   - **Container Runtime:** Executes container operations (pulling images, creating namespaces).

### 3.2 Deployment Specification (`deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mediflow-web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mediflow-web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: mediflow-web
    spec:
      containers:
        - name: nginx
          image: mediflow-web:k8s-1.0
          imagePullPolicy: Never
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              memory: 64Mi
              cpu: 50m
            limits:
              memory: 128Mi
              cpu: 200m
          livenessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /api/health
              port: http
            periodSeconds: 5
          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/conf.d
              readOnly: true
      volumes:
        - name: nginx-config
          configMap:
            name: mediflow-nginx
```

**Architectural Highlights:**
- **High Availability (3 Replicas):** Distributes traffic across three independent Pods. If one Pod fails, remaining Pods absorb traffic while the ReplicaSet controller launches a replacement.
- **Zero-Downtime Rolling Updates:**
  - `maxSurge: 1`: Allows at most 4 Pods during a deployment.
  - `maxUnavailable: 0`: Ensures 3 Pods remain operational at all times during rollout.
- **Resource Constraints:** Guarantees `50m` CPU and `64Mi` RAM per Pod, while capping resource hogging at `200m` CPU and `128Mi` RAM.
- **Self-Healing Probes:**
  - `livenessProbe`: Probes HTTP `/` on port 80. Failure triggers automatic container restart.
  - `readinessProbe`: Probes HTTP `/api/health` every 5 seconds. Failure detaches the Pod from Service endpoints to avoid sending user traffic to an unhealthy instance.

### 3.3 Service Specification (`service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mediflow-web
spec:
  type: NodePort
  selector:
    app: mediflow-web
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080
```

**Key Functionality:**
- Exposes port `80` across all cluster nodes on static external port `30080`.
- Dynamically discovers Pod IPs matching label `app: mediflow-web` and configures kube-proxy load balancing endpoints.

### 3.4 In-Cluster Execution & Verification

The deployment manifests were applied using:
```powershell
kubectl apply -k ./k8s
kubectl rollout status deployment/mediflow-web -n mediflow-a2
kubectl get pods -n mediflow-a2 -o wide
kubectl get service mediflow-web -n mediflow-a2
kubectl get endpoints mediflow-web -n mediflow-a2
```

**Observed Results:**
- Rollout completed successfully: `deployment "mediflow-web" successfully rolled out`.
- Pod Status: All 3 Pods (`mediflow-web-84fdb76b88-*`) in `Running` state (1/1 Ready).
- Service Endpoints: 3 distinct Pod IP addresses registered under `mediflow-web:http`.
- NodePort Access: Verified locally via `http://127.0.0.1:8094/api/health` returning `{"status":"ok","db":"postgresql"}`.
- Web UI: Home and Login portals rendered with real-time responsive styling and live backend integration.

---

## 4. Evidence Matrix & Artifact Index

All evidence files are organized in the `output/` directory:

| Requirement | Evidence File Location | Description |
| :--- | :--- | :--- |
| **Dockerfile** | `output/Assessment_2_Docker_and_Kubernetes/01_Docker/Dockerfile` | Production multi-stage Dockerfile |
| **Docker Screenshots** | `output/Assessment_2_Docker_and_Kubernetes/01_Docker/screenshots/` | Terminal build/run log, Home UI, Login UI |
| **Deployment YAML** | `output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/deployment.yaml` | 3-replica rolling deployment manifest |
| **Service YAML** | `output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/service.yaml` | NodePort 30080 service manifest |
| **K8s Screenshots** | `output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/` | Cluster nodes, rollout, endpoints, probes, UI |
| **GitHub Repository** | `output/Assessment_2_Docker_and_Kubernetes/03_GitHub_Repository/` | Repository metadata, branch details, proof screenshot |
| **Demonstration Video**| `output/Assessment_2_Docker_and_Kubernetes/04_Demonstration_Video/` | Presentation script, slides outline, link template |
| **Technical Report** | `output/Assessment_2_Docker_and_Kubernetes/05_Technical_Report/` | PDF report & Markdown documentation |

---

## 5. Conclusion

The MediFlow application was successfully containerized and deployed using modern Cloud DevOps principles. The multi-stage Docker build achieved minimal image footprint and hardened security. The Kubernetes deployment demonstrated high availability, automated rolling updates, declarative resource governance, and self-healing through health probes. All verification criteriaâ€”including standalone Docker execution, Kubernetes pod scaling, NodePort service exposure, and GitHub synchronizationâ€”have been rigorously satisfied.
