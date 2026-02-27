# Ingress POC: HAProxy vs F5 NGINX Gateway Fabric

This repository contains a production-grade Proof of Concept (POC) for migrating from community `ingress-nginx` to **HAProxy Ingress** and **F5 NGINX Gateway Fabric**.

## Architecture
We use **Kustomize** to manage environment-specific configurations.

### Directory Structure
- `base/`: Common resources (Namespace, Demo App)
- `controllers/`: Deployment manifests for the controllers
  - `haproxy/`: HAProxy Kubernetes Ingress Controller
  - `f5-nginx/`: F5 NGINX Gateway Fabric (Gateway API)
- `overlays/`: Environment-specific patches (production vs staging)

## Setup Instructions

### 1. Prerequisites
- Kubernetes cluster v1.26+
- Helm (for initial chart extraction if needed)
- kubectl

### 2. Deploy HAProxy POC
```bash
kubectl apply -k overlays/production/haproxy
```

### 3. Deploy F5 NGINX POC (Gateway API)
```bash
kubectl apply -k overlays/production/f5-nginx
```
