# GitHub Repository Submission Evidence

**Student Name:** Vanshika Bobade  
**PRN:** 202301040129  
**Application:** MediFlow Medical Delivery Platform  

---

## 1. Repository Links & Metadata

- **GitHub Repository URL:** [https://github.com/Vanshika6605/MedicalDeliveryPlatform](https://github.com/Vanshika6605/MedicalDeliveryPlatform)
- **Dedicated Branch:** [`assignment-2-kubernetes`](https://github.com/Vanshika6605/MedicalDeliveryPlatform/tree/assignment-2-kubernetes)
- **Latest Verified Commit SHA:** `41b14047b79e0027af6688a7458bddd022e9d6e2`
- **Short Commit Hash:** `41b1404`
- **Commit Message:** `Support verification on an existing local cluster`
- **Remote URL:** `https://github.com/Vanshika6605/MedicalDeliveryPlatform.git`

---

## 2. Published Branch Directory Structure

The `assignment-2-kubernetes` branch contains the complete source code, Docker configurations, and Kubernetes manifests:

```
MedicalDeliveryPlatform/ (branch: assignment-2-kubernetes)
â”‚
â”œâ”€â”€ Dockerfile                  # Multi-stage production container definition
â”œâ”€â”€ compose.yaml                # Multi-container orchestration (web, api, postgres)
â”œâ”€â”€ deploy.ps1                  # Automated deployment script for local clusters
â”œâ”€â”€ README.md                   # Comprehensive deployment & architecture documentation
â”œâ”€â”€ .dockerignore               # Optimized Docker build context filter
â”‚
â”œâ”€â”€ k8s/                        # Kubernetes Manifests
â”‚   â”œâ”€â”€ deployment.yaml         # Web Deployment (3 replicas, probes, resource limits)
â”‚   â”œâ”€â”€ service.yaml            # NodePort Service (Port 80 -> NodePort 30080)
â”‚   â”œâ”€â”€ backend.yaml            # API Deployment & PostgreSQL StatefulSet
â”‚   â”œâ”€â”€ kustomization.yaml      # Declarative resource overlay & ConfigMap generator
â”‚   â””â”€â”€ nginx.conf              # Reverse proxy configuration ConfigMap source
â”‚
â”œâ”€â”€ frontend/                   # React 18 + Vite Frontend Application
â”‚   â”œâ”€â”€ src/                    # Source components, pages, context, and styles
â”‚   â””â”€â”€ ...
â”‚
â”œâ”€â”€ backend/                    # Node.js + Express REST API
â”‚   â”œâ”€â”€ src/                    # API endpoints, controllers, models, and middleware
â”‚   â””â”€â”€ ...
â”‚
â””â”€â”€ deploy/                     # Standalone deployment assets
    â””â”€â”€ nginx.conf              # Production Nginx reverse proxy configuration
```

---

## 3. Remote Verification

Local Git Remote status verified via command:
```powershell
PS> git remote -v
origin  https://github.com/Vanshika6605/MedicalDeliveryPlatform.git (fetch)
origin  https://github.com/Vanshika6605/MedicalDeliveryPlatform.git (push)
```

Verification of the latest pushed commit on the branch:
```powershell
PS> git rev-parse HEAD
41b14047b79e0027af6688a7458bddd022e9d6e2
```

---

## 4. Visual Evidence

- **Repository Screenshot:** [github_repository_proof.png](file:///c:/Cloud%20Devops/output/Assessment_2_Docker_and_Kubernetes/03_GitHub_Repository/github_repository_proof.png)  
  *Captures the published GitHub branch `assignment-2-kubernetes`, commit history, file tree, and README instructions on GitHub web interface.*
