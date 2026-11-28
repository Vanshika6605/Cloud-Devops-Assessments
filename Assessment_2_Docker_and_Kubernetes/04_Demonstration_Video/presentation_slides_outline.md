# Demonstration Video: Presentation Slides Outline

These slides can be imported into Google Slides, PowerPoint, or Canva for the screen recording.

---

### Slide 1: Title & Student Information
- **Title:** Cloud DevOps — Activity / Assignment 2
- **Topic:** Application Containerization using Docker & Orchestration with Kubernetes
- **Project:** MediFlow Healthcare Delivery & Pharmacy Management Platform
- **Student Name:** Vanshika Bobade
- **PRN:** 202301040129
- **Institution:** MIT Academy of Engineering (MITAOE)
- **Academic Year:** 2026-2027

---

### Slide 2: Objectives & Agenda
- Develop & containerize full-stack application (React 18 + Node.js Express + PostgreSQL)
- **Part A – Docker:**
  - Multi-stage Dockerfile architecture
  - Image vs. Container theoretical differentiation
  - Standalone container execution & port binding verification
- **Part B – Kubernetes:**
  - Kubernetes cluster architecture (Control plane & Worker node components)
  - Deployment specification (3 replicas, rolling updates, resource boundaries, health probes)
  - NodePort Service definition & cluster traffic routing
  - In-cluster execution evidence & browser validation
- **Cloud-Native Best Practices & GitHub Repository**

---

### Slide 3: Docker Concepts: Image vs. Container
- **Docker Image:**
  - Static, immutable blueprint built from read-only filesystem layers.
  - Portable, content-addressable, shareable via container registries.
- **Docker Container:**
  - Dynamic runtime instance executing an image with a thin read/write layer.
  - Process isolation via Linux kernel Namespaces (PID, NET, IPC) and cgroups (CPU, RAM).
- **Core Benefit:** "Build once, run anywhere" with absolute environmental parity.

---

### Slide 4: Multi-Stage Dockerfile Walkthrough
- **Stage 1: `frontend-build`**
  - Base: `node:22-alpine`
  - Copies source code, runs `npm run build` using Vite.
  - Produces optimized static assets in `/app/dist`.
- **Stage 2: `web` (Production Image)**
  - Base: `nginx:alpine` (~25 MB).
  - Copies compiled HTML/JS/CSS without Node.js dependencies.
  - Custom Nginx reverse proxy configuration.
  - Built-in HTTP health check at 15s intervals.
- **Stage 3: `api`**
  - Base: `node:22-bookworm-slim` for Express REST API backend.

---

### Slide 5: Standalone Docker Verification
- **Build Command:** `docker build --target web --tag mediflow-web:k8s-1.0 .`
- **Run Command:** `docker run -d -p 127.0.0.1:8092:80 --name mediflow-a2-test-web mediflow-web:k8s-1.0`
- **Verification:**
  - Container State: Running (Up 28 minutes).
  - Health check: `curl http://127.0.0.1:8092/api/health` -> `{"status":"ok","db":"postgresql"}`.
  - User Interface: Home (`/home`) and Login (`/login`) rendered successfully.

---

### Slide 6: Kubernetes Architecture Overview
- **Control Plane (Master):**
  - `kube-apiserver`: Core REST gateway.
  - `etcd`: Distributed key-value store for cluster state.
  - `kube-controller-manager`: Enforces desired state (ReplicaSets, Deployments).
  - `kube-scheduler`: Assigns pods based on affinity and resources.
- **Worker Node:**
  - `kubelet`: Node agent ensuring pods and containers run as specified.
  - `kube-proxy`: Implements network rules and service load balancing.
  - `containerd/docker`: Container runtime.

---

### Slide 7: Kubernetes Workload Design (`deployment.yaml`)
- **High Availability:** 3 Pod replicas managed by a ReplicaSet controller.
- **Zero-Downtime Rollout:**
  - `maxSurge: 1`: Spawns 1 additional pod before terminating old ones.
  - `maxUnavailable: 0`: Guarantees 100% capacity during updates.
- **Resource Limits & Requests:**
  - Requests: 50m CPU, 64Mi RAM (guaranteed allocation).
  - Limits: 200m CPU, 128Mi RAM (prevents node starvation).
- **Self-Healing Probes:**
  - `livenessProbe`: Probes HTTP `/` every 15s (restarts container on deadlock).
  - `readinessProbe`: Probes HTTP `/api/health` every 5s (removes unready pods from endpoints).

---

### Slide 8: Service Routing (`service.yaml`)
- **Service Type:** NodePort.
- **Port Mapping:**
  - NodePort: `30080` (accessible across all cluster nodes).
  - Port: `80` (internal cluster service virtual IP).
  - TargetPort: `80` (container port).
- **Selector:** `app: mediflow-web`.
- **Dynamic Load Balancing:** Automatically updates iptables endpoints across all 3 healthy pods.

---

### Slide 9: In-Cluster Verification & Running Pods
- **Deployment Rollout:** 3/3 pods successfully placed and in `Running` state.
- **Endpoints:** 3 distinct Pod IPs registered under `mediflow-web` Service.
- **NodePort Access:** Verified connectivity on port 30080.
- **UI Access:** Home and Login portals rendered with real-time API connectivity.

---

### Slide 10: Cloud-Native Summary & Submission Details
- **Declarative Infrastructure:** Manifest-driven, reproducible, versioned.
- **Self-Healing:** Automatic container restarts and replica maintenance.
- **GitHub Repository:** [MedicalDeliveryPlatform](https://github.com/Vanshika6605/MedicalDeliveryPlatform)
  - Branch: `assignment-2-kubernetes`
  - Commit: `41b1404`
- **Deliverables Submitted:**
  - Dockerfile & Docker runtime screenshots
  - `deployment.yaml` & `service.yaml`
  - Kubernetes execution screenshots & logs
  - Full Technical Report (PDF & Markdown)
  - Demonstration Video link
