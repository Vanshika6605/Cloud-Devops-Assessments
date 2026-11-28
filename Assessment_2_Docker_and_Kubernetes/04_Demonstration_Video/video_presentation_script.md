# Demonstration Video: Presentation Script & Walkthrough Guide

**Assignment:** Cloud DevOps - Containerization & Kubernetes Deployment  
**Student Name:** Vanshika Bobade  
**PRN:** 202301040129  
**Application:** MediFlow Medical Delivery Platform  
**Target Duration:** 7 â€“ 10 Minutes  
**Demonstration Mode:** Screen Recording with Voiceover (OBS Studio / Loom / Camtasia)  

---

## ðŸŽ¬ Video Recording Structure & Time Breakdown

```
+----------------------------------------------------------------------------------+
| Timestamp | Segment                               | Visual On Screen                     |
+----------------------------------------------------------------------------------+
| 00:00 - 01:00 | 1. Introduction & Objectives         | Title Slide / Student ID / Overview  |
| 01:00 - 03:00 | 2. Part A: Docker Concepts & Build   | Dockerfile / Terminal / Browser 8092 |
| 03:00 - 05:00 | 3. Part B: K8s Architecture & Config | Architecture Diagram / YAML Manifests|
| 05:00 - 07:30 | 4. In-Cluster Deployment & Proof     | kubectl commands / Pods / Browser    |
| 07:30 - 08:30 | 5. Cloud-Native Concepts & Scaling   | RollingUpdate / Probes / Self-Healing|
| 08:30 - 09:30 | 6. GitHub Repository & Conclusion    | GitHub branch / Summary Table        |
+----------------------------------------------------------------------------------+
```

---

## ðŸŽ™ï¸ Spoken Script (Word-for-Word Walkthrough)

### 1. Introduction & Objectives (00:00 - 01:00)
> *"Hello everyone and respected evaluator. My name is Vanshika Bobade, PRN 202301040129.*  
> *Today, I am demonstrating our practical implementation for Cloud DevOps: Containerization and Kubernetes Deployment.*  
> *For this assignment, I have containerized and orchestrated **MediFlow**, a full-stack medical delivery and pharmacy management platform.*  
> *In this demonstration, I will cover two main parts:*  
> *First, Part A: Docker multi-stage containerization, building our optimized web image, running it in standalone mode, and explaining core container concepts.*  
> *Second, Part B: Kubernetes architecture, crafting production-grade Deployment and NodePort Service manifests, deploying the workload with three replicas, verifying health probes and zero-downtime rolling update strategies, and accessing the live service."*

---

### 2. Part A: Docker Architecture, Image vs Container, & Build (01:00 - 03:00)
*(Screen: Open `output/Assessment_2_Docker_and_Kubernetes/01_Docker/Dockerfile` in VS Code)*

> *"Let us start with Part A: Docker.*  
> *Before jumping into the commands, let's clarify the fundamental difference between a **Docker Image** and a **Docker Container**:*  
> - *A **Docker Image** is an immutable, read-only template built from a sequence of layered filesystems defined in a Dockerfile. It acts as the blueprint.*  
> - *A **Docker Container**, on the other hand, is a running, isolated instance of that image with a thin writable layer on top, consuming CPU, memory, and executing live processes.*  
> *This immutability ensures parity across dev, staging, and productionâ€”guaranteeing that 'what works here works everywhere'.*

*(Screen: Highlight the multi-stage build in Dockerfile)*

> *"Here is our Dockerfile. We implemented an efficient multi-stage build:*  
> - *Stage 1, named `frontend-build`, uses `node:22-alpine` to install dependencies and compile our React and Vite application into static production assets in `/app/dist`.*  
> - *Stage 2, named `web`, uses a lightweight `nginx:alpine` image. It copies only the compiled static bundle from Stage 1 and our custom Nginx configuration, keeping the final production image under 30 Megabytes while stripping out all Node build tools.*  
> - *Notice also the built-in health check probing port 80.*

*(Screen: Switch to terminal or show `01_docker_build_and_run.png`)*

> *"We built the image using:*  
> `docker build --target web --tag mediflow-web:k8s-1.0 .`  
> *And ran it in standalone mode:*  
> `docker run -d --network mediflow-a2-test_default -p 127.0.0.1:8092:80 --name mediflow-a2-test-web mediflow-web:k8s-1.0`  
> *As shown in the logs and `docker ps`, the container started cleanly. When we run `curl http://127.0.0.1:8092/api/health`, it immediately responds with `status: ok` and confirms PostgreSQL connection."*

*(Screen: Show browser with `02_docker_home_page.png` and `03_docker_login_page.png`)*

> *"Here in the browser at port 8092, we can see the full MediFlow customer home page and sign-in portal rendering flawlessly from the standalone container."*

---

### 3. Part B: Kubernetes Architecture & YAML Manifests (03:00 - 05:00)
*(Screen: Show Kubernetes Architecture diagram)*

> *"Now let us transition to Part B: Kubernetes Orchestration.*  
> *Kubernetes follows a master-worker distributed architecture:*  
> - *The **Control Plane** consists of the **kube-apiserver** as the central management gateway, **etcd** for distributed state storage, the **controller-manager** to enforce desired states, and the **scheduler** to assign pods to healthy nodes.*  
> - *The **Worker Nodes** run the **kubelet** daemon to manage container lifecycles, **kube-proxy** for network routing, and the **container runtime**.*

*(Screen: Open `output/Assessment_2_Docker_and_Kubernetes/02_Kubernetes/deployment.yaml` and `service.yaml`)*

> *"Let's examine our manifests:*  
> *In `deployment.yaml`:*  
> 1. *We set `replicas: 3` for high availability across our frontend tier.*  
> 2. *We configure a `RollingUpdate` strategy with `maxSurge: 1` and `maxUnavailable: 0`. This guarantees zero downtime because Kubernetes brings up a healthy new pod before terminating an old one.*  
> 3. *We enforce strict **resource limits and requests**: each pod requests 50 millicores of CPU and 64 Megabytes of RAM, bounded by limits of 200 millicores and 128 Megabytes to prevent resource exhaustion.*  
> 4. *We implement **self-healing probes**: an HTTP `livenessProbe` checking Nginx every 15 seconds, and a `readinessProbe` checking `/api/health` every 5 seconds to ensure traffic is only routed to fully ready pods.*

> *In `service.yaml`:*  
> *We define a **NodePort Service** exposing port 80 externally via port `30080`. It matches `app: mediflow-web` to dynamically load balance client traffic across all three pod replicas."*

---

### 4. In-Cluster Deployment, Pod Verification & Service Access (05:00 - 07:30)
*(Screen: Show terminal or `02_k8s_rollout_and_nodeport.png` and `03_web_resources_probes_logs.png`)*

> *"We deployed our manifests into the `mediflow-a2` namespace using:*  
> `kubectl apply -k ./k8s`  
> *Let's inspect the running workloads:*  
> - *`kubectl get nodes` confirms our cluster node is Ready.*  
> - *`kubectl rollout status deployment/mediflow-web` confirms all 3 replicas successfully rolled out.*  
> - *`kubectl get pods -n mediflow-a2` shows all three `mediflow-web` pods running and healthy, alongside the backend API and PostgreSQL StatefulSet.*  
> - *`kubectl get endpoints mediflow-web` confirms three distinct pod IP addresses registered behind our NodePort Service.*  
> - *Running `kubectl describe deployment mediflow-web` verifies our 64 to 128 Megabyte memory limits and active health probes."*

*(Screen: Show browser with `05_k8s_web_home_page.png` and `06_k8s_web_login_page.png`)*

> *"Now let's verify service accessibility from Windows:*  
> *We perform an API health check against the exposed port, returning an immediate HTTP 200 with `status: ok`.*  
> *Opening our browser at the NodePort URL, we see MediFlow's responsive home portal, live order flows, and customer authentication fully functional through the Kubernetes Service.*  
> *Traffic is dynamically load-balanced across our three worker pods in the background."*

---

### 5. Cloud-Native Concepts & Resilience (07:30 - 08:30)
*(Screen: Show comparison table or architecture overview)*

> *"To summarize the core Cloud-Native principles demonstrated in this project:*  
> 1. ***Declarative Infrastructure:** We defined our desired cluster state in YAML manifests rather than imperatively configuring servers.*  
> 2. ***Self-Healing & Resilience:** If any web pod crashes, the kubelet and ReplicaSet controller immediately spawn a replacement pod.*  
> 3. ***Zero-Downtime Rollouts:** Our rolling update parameters prevent service disruptions during upgrades.*  
> 4. ***Decoupled Configuration:** ConfigMaps separate our Nginx reverse proxy configuration from the container image, adhering to Twelve-Factor App principles.*  
> 5. ***Resource Quotas:** Requests and limits protect cluster stability and enable predictable scaling."*

---

### 6. GitHub Repository & Conclusion (08:30 - 09:30)
*(Screen: Show GitHub repository in browser / `github_repository_proof.png`)*

> *"All code, Docker configurations, Kubernetes manifests, deployment automation scripts, and documentation have been version-controlled and pushed to GitHub.*  
> *The repository is publicly accessible at:*  
> `https://github.com/Vanshika6605/MedicalDeliveryPlatform`  
> *Under the dedicated branch: `assignment-2-kubernetes`, at commit `41b1404`.*  
> *The repository contains the exact `Dockerfile`, `deployment.yaml`, `service.yaml`, and a comprehensive technical report PDF.*  
> *Thank you very much for your time and evaluation."*
