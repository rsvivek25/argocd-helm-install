# ArgoCD Helm Installation

This repository contains the configuration files for installing ArgoCD using Helm.

## Prerequisites

- Kubernetes cluster up and running
- `kubectl` configured to access your cluster
- Helm 3.x installed
- ArgoCD Helm repository added:
  ```bash
  helm repo add argo https://argoproj.github.io/argo-helm
  helm repo update
  ```

## Installation Steps

### 1. Create the ArgoCD namespace

```bash
kubectl create namespace argocd
```

### 2. Install ArgoCD using Helm

```bash
helm install argocd argo/argo-cd --namespace argocd --version 8.0.0 -f nonprod/values.yaml
```

### 3. Create Network Load Balancer Service

Apply the NLB service configuration to expose ArgoCD:

```bash
kubectl apply -f nonprod/nlb-service.yaml -n argocd
```

Get the NLB endpoint:

```bash
kubectl get svc argocd-server-nlb -n argocd
```

**Note:** It may take a few minutes for the NLB to be provisioned and the EXTERNAL-IP to be available.

## Verify Installation

Check if ArgoCD pods are running:

```bash
kubectl get pods -n argocd
```

Check the ArgoCD services:

```bash
kubectl get svc -n argocd
```

## Access ArgoCD UI

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Note:** The default username is `admin`.

Access the UI using the NLB endpoint from step 3.

## Uninstall

To uninstall ArgoCD:

```bash
kubectl delete -f nonprod/nlb-service.yaml -n argocd
helm uninstall argocd -n argocd
kubectl delete namespace argocd
```

## Configuration

The installation uses the values file located at `nonprod/values.yaml`. Modify this file to customize your ArgoCD installation.

The NLB service configuration is located at `nonprod/nlb-service.yaml`.