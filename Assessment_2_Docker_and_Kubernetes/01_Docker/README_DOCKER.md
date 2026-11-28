# Part A: Docker Containerization Evidence & Concepts

**Student Name:** Vanshika Bobade  
**PRN:** 202301040129  
**Application:** MediFlow Medical Delivery Platform (Web Frontend & API)  
**Target Image:** `mediflow-web:k8s-1.0`  

---

## 1. Key Concepts: Docker Images vs. Containers

| Dimension | Docker Image | Docker Container |
| :--- | :--- | :--- |
| **Definition** | An immutable, read-only template consisting of layered filesystems and instructions. | A runnable, isolated instance of a Docker image with a writable container layer. |
| **State** | Static, passive, stored on disk or in a registry. | Dynamic, active (running, stopped, paused), consuming CPU and RAM. |
| **Analogy** | Blueprint of a building or a class definition in OOP. | The constructed physical building or an object instance in OOP. |
| **Modifiability**| Cannot be modified once built (immutable); updates create a new image tag. | Has a temporary Copy-on-Write (CoW) read-write layer where changes occur during runtime. |
| **Creation** | Created via `docker build` using instructions in a `Dockerfile`. | Created and started via `docker run` or `docker create`. |

### Cloud-Native Significance
- **Immutability & Reproducibility:** Because images are immutable, identical images run identically across development, staging, testing, and production environments ("build once, run anywhere").
- **Layer Caching:** Docker builds use content-addressable layers. Only layers that change need to be recomputed, making builds fast and saving storage.
- **Process Isolation:** Containers leverage Linux namespaces (PID, NET, MNT, IPC, UTS) and cgroups (CPU, memory, I/O limits) to provide lightweight isolation without the overhead of full virtual machines.

---

## 2. Dockerfile Architecture & Multi-Stage Build

The MediFlow application uses a multi-stage Docker build to keep production images secure, lightweight, and performant:

```dockerfile
# Stage 1: Build the React + Vite frontend assets
FROM node:22-alpine AS frontend-build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY index.html vite.config.js ./
COPY public ./public
COPY frontend ./frontend
ENV VITE_API_URL=/api
RUN npm run build

# Stage 2: Production Web Server (Nginx)
FROM nginx:alpine AS web
COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=frontend-build /app/dist /usr/share/nginx/html
EXPOSE 80
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1

# Stage 3: Backend Express API Target
FROM node:22-bookworm-slim AS api
WORKDIR /app
RUN mkdir uploads && chown node:node uploads
COPY backend/package.json backend/package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund
COPY --chown=node:node backend/src ./src
ENV NODE_ENV=production
USER node
EXPOSE 5000
CMD ["node", "src/index.js"]
```

### Why Multi-Stage?
1. **Minimal Attack Surface:** Compilers, package managers (`npm`), and source files remain in the build stage and are discarded. Only static HTML/JS/CSS bundles are transferred to the final `nginx:alpine` image.
2. **Compact Image Size:** `nginx:alpine` is only ~25 MB base, compared to several hundred megabytes for a complete Node.js build environment.
3. **Built-in Healthcheck:** Periodically probes `http://127.0.0.1/` to verify web server vitality.

---

## 3. Step-by-Step Execution Commands

### Step 1: Build the Docker Image
```powershell
docker build --target web --tag mediflow-web:k8s-1.0 .
```
- **Target:** `web` specifies the production Nginx web image.
- **Tag:** `mediflow-web:k8s-1.0` uniquely versions this release.

### Step 2: Inspect Built Image
```powershell
docker image inspect mediflow-web:k8s-1.0 --format "{{json .RepoTags}}"
```
*Expected Output:* `["mediflow-web:k8s-1.0"]`

### Step 3: Run the Application in Standalone Container
```powershell
docker run -d `
  --network mediflow-a2-test_default `
  -p 127.0.0.1:8092:80 `
  --name mediflow-a2-test-web `
  mediflow-web:k8s-1.0
```
- `-d`: Run in detached background mode.
- `-p 127.0.0.1:8092:80`: Binds host port `8092` to container port `80`.
- `--network`: Connects to backend API and PostgreSQL services.

### Step 4: Verify Container Status & Logs
```powershell
docker ps --filter "name=mediflow-a2-test-web" --format "{{.Names}}  {{.Status}}  {{.Ports}}"
docker logs --tail 10 mediflow-a2-test-web
```

### Step 5: Test Endpoint & API Proxy
```powershell
curl.exe -fsS http://127.0.0.1:8092/api/health
```
*Response:*
```json
{"status":"ok","db":"postgresql"}
```

---

## 4. Evidence Files & Screenshots

| Evidence File | Path | Description |
| :--- | :--- | :--- |
| **Execution Screenshot** | [01_docker_build_and_run.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/01_Docker/screenshots/01_docker_build_and_run.png) | Terminal log showing Docker image build, tag inspection, container run, `docker ps`, API healthcheck curl, and Nginx logs. |
| **Home Page UI** | [02_docker_home_page.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/01_Docker/screenshots/02_docker_home_page.png) | Browser screenshot of running container at `http://127.0.0.1:8092/home`. |
| **Login Page UI** | [03_docker_login_page.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/01_Docker/screenshots/03_docker_login_page.png) | Browser screenshot of running container at `http://127.0.0.1:8092/login`. |
| **Build Log** | [docker-build.log](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/01_Docker/logs/docker-build.log) | Complete build log output. |
| **Support Log** | [docker-support.log](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/01_Docker/logs/docker-support.log) | Container runtime and networking log. |
