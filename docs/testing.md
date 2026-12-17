# Testing & Validation Process

This repository defines a 3-tier testing process for container and Kubernetes workloads, alongside Flux reconciliation and static IaC validation checks.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Container │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Fast local prototyping  │     │ Validate K8s manifests  │     │ Live Helm / Flux check  │
│ (compose.yml)           │     │ (podman play kube)      │     │ (helm install / flux)   │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Static Checks (`hk` & Trivy)

Run all linters, secret scans, Helm lint, and Trivy IaC misconfiguration checks locally:

```sh
mise run hk
mise run trivy-config
```

---

## Tier 1: Local Container Validation (`compose.yml`)

The [`compose.yml`](../compose.yml) configuration runs the service container locally using Podman Compose:

```sh
# Start container in detached mode
mise run compose
# or: podman compose up -d

# View container logs
mise run logs
# or: podman compose logs -f

# Verify connectivity
curl http://localhost:8080

# Stop container
mise run down
# or: podman compose down
```

**What this verifies:**
- Unprivileged user execution without host root privileges.
- Unprivileged port binding on port `8080`.
- Health check verification and local volume mount handling.

---

## Tier 2: Local Kubernetes Manifest Testing (`mise run play`)

Before deploying to an actual Kubernetes cluster, test the rendered Kubernetes manifests locally using Podman's built-in `play kube` feature:

```sh
# Render templates and play Kubernetes manifests locally
mise run play

# Teardown the played pod and resources
mise run play-d
```

**How `mise run play` works:**
1. Triggers the dependent task `mise run helm-t`, which executes:
   ```sh
   helm dependency build deploy/helm/
   helm template test deploy/helm/ > rendered.yaml
   ```
2. Executes `podman play kube rendered.yaml --publish-all`, which:
   - Reads the multi-document Kubernetes YAML (`Deployment`, `Service`).
   - Creates a local Podman pod matching the Kubernetes `Deployment` specification.
   - Applies the pod's `securityContext` (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, capabilities drop, seccomp profile).
   - Exposes container port `8080`.

**Inspecting the local play deployment:**
```sh
# View running pods created by play kube
podman pod ps

# View container status within the pod
podman ps --filter "pod=lab-service"

# Verify service response
curl http://localhost:8080

# Check container logs within the pod
podman logs -f lab-service-pod-lab-service
```

**Teardown:**
```sh
mise run play-d
# or: podman play kube rendered.yaml --down
```

---

## Tier 3: Cluster Deployment & Verification on Kubernetes

### A. Helm Chart (`mise run helm-i`)

1. Ensure your `kubectl` context points to your Kubernetes cluster and verify `restricted` PSS labels:
   ```sh
   kubectl config current-context
   kubectl get ns default --show-labels
   ```
2. Lint, render, and install the Helm chart release:
   ```sh
   mise run helm-l
   mise run helm-t
   mise run helm-i
   ```
3. Verify PSS compliance, logs, and connectivity:
   ```sh
   kubectl get pods -l app=lab-service
   kubectl describe pod -l app=lab-service
   kubectl logs -l app=lab-service -f
   kubectl port-forward svc/lab-service 8080:8080
   curl http://localhost:8080
   ```
4. Uninstall when finished:
   ```sh
   mise run helm-u
   ```

### B. Flux CD Homelab Cluster (`clusters/homelab/flux-system/`)

Verify Kustomize rendering locally and check Flux reconciliation on the cluster:

```sh
# Validate Kustomize manifests locally
kubectl kustomize clusters/homelab/flux-system/

# Check Flux namespace, pods, PVC, Gateway, and FluxInstance status
kubectl get ns flux-system --show-labels
kubectl -n flux-system get pods,pvc,gateway,httproute
kubectl -n flux-system get fluxinstance,gitrepository,kustomization,helmrelease
```
