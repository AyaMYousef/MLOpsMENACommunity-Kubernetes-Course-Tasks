# Task 5 — GitOps with Argo CD

## Overview

This task implements a GitOps deployment workflow using Helm, Argo CD, and Kubernetes.

The application is managed through a GitHub repository, with Argo CD continuously reconciling the cluster against the desired state stored in Git.

## Repositories

**GitOps Repository:**  
https://github.com/AyaMYousef/webapp-gitops

**Course Repository:**  
https://github.com/MLOpsMENACommunity/MLOpsMENACommunity-Kubernetes-Course-Tasks

## Architecture

![Architecture](images/architecture.png)

## Implementation

### 1. GitOps Repository
- Created a public GitHub repository.
- Organized the Helm chart, environment-specific values, and Argo CD Application manifest.
- Used Git commits to manage deployment changes.
- Kept credentials out of Git.

### 2. Argo CD Installation
- Installed Argo CD using Helm.
- Pinned chart version 10.20.9.
- Configured the webapp Application to track the main branch.
- Deployed the application into the webapp-stack namespace.

### 3. Automated Deployment
- Configured automated synchronization.
- Enabled self-healing and pruning.
- Used Helm release name webapp.

### 4. Task 5 Release
Updated the development environment values:

- Image tag: task5
- Readiness probe: /ready

Committed and pushed the changes to GitHub. Argo CD detected the updated revision and performed a rolling deployment.

### 5. Zero-Downtime Release
Used continuous API requests to observe the transition from task3 to task5.

Verified that requests continued succeeding during the observed rollout, with both versions appearing during the transition.

### 6. Self-Healing
Manually scaled the API Deployment to five replicas.

Argo CD detected the configuration drift and restored the desired replica count of two.

### 7. Git-Based Rollback
Used git revert to roll back the Task 5 release.

Verified that the API returned to task3, then reverted the rollback and deployed task5 again.

### 8. Node Drain and PDB
- Verified the API PodDisruptionBudget.
- Confirmed one allowed disruption.
- Drained task3-calico-m03.
- Verified that the API replicas were rescheduled.
- Confirmed that MySQL remained on its designated storage node.
- Verified Argo CD recovered successfully.
- Uncordoned the node.

The cluster returned to a healthy state with all three nodes Ready.

## Screenshots

### 1. Argo CD Application

![Argo CD Healthy](screenshots/01-argocd-healthy.png)

### 2. Zero-Downtime Release

![Rolling Release](screenshots/02-zero-downtime-release.png)

### 3. Self-Healing

![Self Healing](screenshots/03-self-healing.png)

### 4. Node Drain

![Node Drain](screenshots/04-node-drain.png)

## Final Validation

| Component | Final Status |
|---|---|
| Argo CD Application | Synced / Healthy |
| API image | task5 |
| API replicas | 2/2 |
| MySQL write | Running |
| MySQL read replicas | 2 Running |
| Kubernetes nodes | 3 Ready |
| Node scheduling | Restored |

## Technologies

- Kubernetes
- Minikube
- Helm
- Argo CD
- Git and GitHub
- Docker
- NGINX Ingress
- Calico
- MySQL
- FastAPI

