# GitOps with Flux CD

This repository implements a self-managing **Flux Operator** GitOps setup for the homelab Kubernetes cluster under [`clusters/homelab/flux-system/`](../clusters/homelab/flux-system/), alongside a GHCR-published OCI Helm chart from [`deploy/helm/`](../deploy/helm/).

```text
Forgejo Mirror (https://forgejo.joeckr.dev/joeckr/lab-flux-cd.git, branch: main)
  │
  ▼  FluxInstance (clusters/homelab/flux-system/flux-instance.yaml)
Flux Controllers (source, kustomize, helm, notification)
  ├── source-controller-pvc.yaml ──> Longhorn PVC (5Gi) for source-controller artifacts
  ├── flux-operator.yaml         ──> Self-managed Flux Operator HelmRelease + Zitadel OIDC Web UI
  ├── gateway.yaml               ──> Traefik Gateway (port 8000) + HTTPRoute (flux.joeckr.dev -> :9080)
  └── cloudflared.yaml           ──> Hardened cloudflared Deployment (2 replicas, PSS restricted)
```

---

## 1. Self-Managed Cluster Components (`clusters/homelab/flux-system/`)

[`clusters/homelab/flux-system/kustomization.yaml`](../clusters/homelab/flux-system/kustomization.yaml) reconciles the core GitOps stack:

- **`flux-instance.yaml`**: Declares a `FluxInstance` (`distribution.version: "2.x"`, `registry: ghcr.io/fluxcd`) running `source-controller`, `kustomize-controller`, `helm-controller`, and `notification-controller` with `networkPolicy: true`. Includes a Kustomize JSON patch replacing `source-controller`'s ephemeral volume with the `source-controller-data` PVC.
- **`source-controller-pvc.yaml`**: Provisions a `5Gi` `ReadWriteOnce` `PersistentVolumeClaim` on the `longhorn` `StorageClass` so artifact storage persists across restarts.
- **`flux-operator.yaml`**: Reconciles `oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator` via `OCIRepository` + `HelmRelease` and configures the Web UI at `https://flux.joeckr.dev` with Zitadel OIDC (`zitadel-oidc` secret).
- **`gateway.yaml`**: Exposes the Flux Operator Web UI (port `9080`) on `flux.joeckr.dev` through a Traefik `Gateway` (HTTP listener on port `8000`; TLS terminates at Cloudflare) and `HTTPRoute`.
- **`cloudflared.yaml`**: Runs 2 replicas of `cloudflare/cloudflared` under the `restricted` PSS (`runAsNonRoot: true`, `runAsUser: 65532`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, `RuntimeDefault` seccomp) authenticated via the `cloudflared-token` secret.

---

## 2. Out-of-Band Secrets & External Secrets Operator (ESO)

Secrets are **never committed to Git**. During bootstrap they are created out-of-band in `flux-system` (and can later be managed with External Secrets Operator or SOPS):

| Secret Name | Keys | Consumer |
|---|---|---|
| `forgejo-auth` | `username`, `password` | `FluxInstance` `spec.sync.pullSecret` |
| `zitadel-oidc` | `clientID`, `clientSecret` | `flux-operator` `HelmRelease` OAuth2/OIDC config |
| `cloudflared-token` | `token` | `cloudflared` Deployment (`TUNNEL_TOKEN`) |

---

## 3. Reconciling Kubernetes Workloads via Flux `HelmRelease`

For charts published to GHCR as OCI artifacts (such as [`deploy/helm/`](../deploy/helm/)), point a Flux `OCIRepository` and `HelmRelease` at the chart:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: lab-service
  namespace: flux-system
spec:
  interval: 15m
  url: oci://ghcr.io/joeckr/charts/lab-service
  ref:
    semver: ">=0.1.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: lab-service
  namespace: default
spec:
  interval: 15m
  chartRef:
    kind: OCIRepository
    name: lab-service
    namespace: flux-system
```
