# Part B: Kubernetes Deployment Evidence & Architecture Guide

**Student Name:** Vanshika Bobade  
**PRN:** 202301040129  
**Application:** MediFlow Medical Delivery Platform  
**Target Cluster:** Local Kubernetes (K3s / Minikube)  
**Namespace:** `mediflow-a2`  

---

## 1. Basic Kubernetes Architecture

Kubernetes is an open-source container orchestration engine that automates application deployment, scaling, management, and self-healing across a cluster of nodes.

```
+-------------------------------------------------------------------------------+
|                             KUBERNETES CLUSTER                                |
|                                                                               |
|  +-------------------------------------------------------------------------+  |
|  |                         CONTROL PLANE (MASTER)                          |  |
|  |  +--------------------+  +--------------------+  +-------------------+  |  |
|  |  |  kube-apiserver    |  |       etcd         |  | kube-controller-  |  |  |
|  |  | (Cluster Gateway)  |  | (State Datastore)  |  |     manager       |  |  |
|  |  +--------------------+  +--------------------+  +-------------------+  |  |
|  |  +--------------------+                                                 |  |
|  |  |   kube-scheduler   |                                                 |  |
|  |  | (Pod Placement)    |                                                 |  |
|  |  +--------------------+                                                 |  |
|  +-------------------------------------------------------------------------+  |
|                                       | (Cluster Management API)              |
|                                       v                                       |
|  +-------------------------------------------------------------------------+  |
|  |                         WORKER NODE(S)                                  |  |
|  |  +-------------------+   +--------------------+   +------------------+  |  |
|  |  |      kubelet      |   |     kube-proxy     |   | Container Engine |  |  |
|  |  | (Node Agent)      |   | (Network Proxy)    |   | (containerd/dock)|  |  |
|  |  +-------------------+   +--------------------+   +------------------+  |  |
|  |                                                                         |  |
|  |  +-------------------------------------------------------------------+  |  |
|  |  |                      PODS (mediflow-a2)                           |  |  |
|  |  |  [ Pod 1: mediflow-web ]  [ Pod 2: mediflow-web ]                |  |  |
|  |  |  [ Pod 3: mediflow-web ]  [ Pod: mediflow-api ]                   |  |  |
|  |  |  [ StatefulSet Pod: postgres-0 (PVC attached) ]                 |  |  |
|  |  +-------------------------------------------------------------------+  |  |
|  |                                                                         |  |
|  |  +-------------------------------------------------------------------+  |  |
|  |  |                SERVICE LAYER (mediflow-web NodePort)              |  |  |
|  |  |       NodePort: 30080  --->  ClusterPort: 80  --->  Pods: 80     |  |  |
|  |  +-------------------------------------------------------------------+  |  |
|  +-------------------------------------------------------------------------+  |
+-------------------------------------------------------------------------------+
```

### A. Control Plane Components
1. **kube-apiserver:** The central communication hub exposed via REST/JSON. All administrative tools (`kubectl`), nodes, and internal controllers interact exclusively with the API server.
2. **etcd:** A strongly consistent, distributed key-value store holding cluster state, secrets, configurations, and workload specifications.
3. **kube-controller-manager:** Runs core controller loops (e.g., Deployment Controller, ReplicaSet Controller, Node Controller) ensuring that desired state equals actual state.
4. **kube-scheduler:** Evaluates resource constraints, affinities, taints, and tolerations to assign newly created Pods to optimal worker nodes.

### B. Worker Node Components
1. **kubelet:** Primary node daemon that registers the node with the API server, ensures containers described in PodSpecs are running and healthy, and executes probe checks.
2. **kube-proxy:** Manages host network routing and IP translation rules (via iptables/IPVS), enabling stable Service virtual IPs and NodePort traffic routing to backend Pods.
3. **Container Runtime:** The low-level runtime (containerd/Docker) responsible for downloading images, spawning namespaces/cgroups, and running container processes.

---

## 2. Workload Specifications

### A. Deployment Manifest (`deployment.yaml`)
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

#### Key Engineering Highlights:
- **3 Replicas:** High-availability frontend deployment preventing single point of failure (SPOF).
- **RollingUpdate Strategy:** `maxSurge: 1` allows one temporary extra Pod during updates; `maxUnavailable: 0` guarantees zero downtime during code updates.
- **Resource Management:** Requests (50m CPU, 64Mi RAM) guarantee scheduling headroom; Limits (200m CPU, 128Mi RAM) prevent noisy neighbors from exhausting node memory.
- **Self-Healing Probes:**
  - `livenessProbe`: Periodically polls `/` every 15s. If Nginx hangs or crashes, kubelet restarts the container.
  - `readinessProbe`: Checks `/api/health` through Nginx reverse proxy every 5s. If backend connectivity fails, traffic is temporarily detached from the Pod without terminating it.
- **ConfigMap Decoupling:** Injects reverse proxy rules via `mediflow-nginx` volume mount without modifying image binaries.

---

### B. Service Manifest (`service.yaml`)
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

#### Key Highlights:
- **Service Type NodePort:** Exposes internal port `80` across all cluster nodes on static external port `30080`.
- **Selector Matching:** Selects all Pods with label `app: mediflow-web`. As Pods scale or restart, `Endpoints` are dynamically updated.
- **Load Balancing:** Automatically distributes client requests across the three ready Pod replicas.

---

## 3. Deployment & Verification Commands

```powershell
# 1. Apply manifests to mediflow-a2 namespace
kubectl apply -k ./k8s

# 2. Check rollout status
kubectl rollout status deployment/mediflow-web -n mediflow-a2

# 3. Verify running Pods and replicas
kubectl get pods -n mediflow-a2 -o wide

# 4. Verify Services and Endpoints
kubectl get service mediflow-web -n mediflow-a2
kubectl get endpoints mediflow-web -n mediflow-a2

# 5. Verify Pod resource limits & health probes
kubectl describe deployment mediflow-web -n mediflow-a2

# 6. Test NodePort Service Connectivity
curl.exe -fsS http://127.0.0.1:8094/api/health
```

---

## 4. Evidence Screenshots & Verification Table

| Evidence File | Path | Verification Highlights |
| :--- | :--- | :--- |
| **Cluster Node & Images** | [01_k8s_node_and_images.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/01_k8s_node_and_images.png) | Verifies running Kubernetes node, local image tags `mediflow-web:k8s-1.0` and `mediflow-api:k8s-1.0` with `imagePullPolicy: Never`. |
| **Rollout & Endpoints** | [02_k8s_rollout_and_nodeport.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/02_k8s_rollout_and_nodeport.png) | Demonstrates 3/3 Pod replicas in `Running` state, successful rollout status, and 3 active Endpoints attached to `mediflow-web` Service. |
| **Probes & Pod Logs** | [03_web_resources_probes_logs.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/03_web_resources_probes_logs.png) | Shows resource limits (64-128Mi RAM, 50-200m CPU), active liveness/readiness HTTP probes, and HTTP 200 health log traffic. |
| **NodePort API Verification** | [04_nodeport_api_verification.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/04_nodeport_api_verification.png) | Verifies host network mapping to NodePort 30080 and curl test returning `{"status":"ok","db":"postgresql"}`. |
| **In-Cluster Home UI** | [05_k8s_web_home_page.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/05_k8s_web_home_page.png) | Browser screenshot of MediFlow Home portal accessed via the Kubernetes cluster service. |
| **In-Cluster Login UI** | [06_k8s_web_login_page.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/screenshots/06_k8s_web_login_page.png) | Browser screenshot of MediFlow Login page accessed via the Kubernetes cluster service. |
