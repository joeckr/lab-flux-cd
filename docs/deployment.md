# Deployment Methods

This repository combines **Flux CD homelab cluster manifests** (`bootstrap/` and `clusters/homelab/flux-system/`) with a Kubernetes **Helm chart** ([`deploy/helm/`](../deploy/helm/)) and a root [`compose.yml`](../compose.yml) for fast local iteration.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Flux CD Bootstrap & Cluster** | [`bootstrap/`](../bootstrap/), [`clusters/homelab/`](../clusters/homelab/) | Talos Kubernetes cluster (`flux-system`) |
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Kubernetes clusters (PSS `restricted` defaults) |
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local workstation / container runtime |

---

## 1. Flux CD Cluster Bootstrap (`bootstrap/` & `clusters/homelab/`)

### Prerequisites

- Talos Kubernetes cluster
- Longhorn (`longhorn` `StorageClass`)
- Traefik with Kubernetes Gateway API enabled (`GatewayClass` `traefik`)
- A Forgejo repository mirroring this repo (e.g., `https://forgejo.joeckr.dev/joeckr/lab-flux-cd.git`)

### One-Time Manual Bootstrap

See [`bootstrap/README.md`](../bootstrap/README.md) for the quick reference. Apply the `restricted` `flux-system` namespace, create the required runtime secrets out-of-band, install `flux-operator`, and apply `FluxInstance`:

```sh
kubectl apply -f bootstrap/namespace.yaml

# Secrets are never committed; create them out-of-band (or manage via External Secrets / SOPS).
kubectl -n flux-system create secret generic forgejo-auth \
  --from-literal=username=<forgejo-user> --from-literal=password=<forgejo-token>
kubectl -n flux-system create secret generic zitadel-oidc \
  --from-literal=clientID=<client-id> --from-literal=clientSecret=<client-secret>
kubectl -n flux-system create secret generic cloudflared-token \
  --from-literal=token=<tunnel-token>

helm install flux-operator oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator \
  -n flux-system
kubectl apply -f clusters/homelab/flux-system/flux-instance.yaml
```

After the first sync, Flux manages itself via [`clusters/homelab/flux-system/kustomization.yaml`](../clusters/homelab/flux-system/kustomization.yaml) (`flux-instance.yaml`, `source-controller-pvc.yaml`, `flux-operator.yaml`, `gateway.yaml`, and `cloudflared.yaml`).

### Placeholders & External Configuration

- **Forgejo URL**: Update `spec.sync.url` in [`clusters/homelab/flux-system/flux-instance.yaml`](../clusters/homelab/flux-system/flux-instance.yaml) if needed.
- **Zitadel OIDC Issuer**: Replace `REPLACE_ME` in [`clusters/homelab/flux-system/flux-operator.yaml`](../clusters/homelab/flux-system/flux-operator.yaml).
  - Zitadel redirect URI: `https://flux.joeckr.dev/oauth2/callback`
  - Verify the Flux Operator web UI OIDC values schema against the installed operator chart version.
- **Cloudflare Tunnel**: Point public hostname `flux.joeckr.dev` to the Traefik web entrypoint service (e.g., `http://traefik.traefik.svc:80`).

---

## 2. Kubernetes via Helm (`deploy/helm/`)

The Helm chart under [`deploy/helm/`](../deploy/helm/) provides hardened defaults for Kubernetes clusters enforcing the `restricted` Pod Security Standard:

- Parameterized upstream container image (`image:tag`), replica count, and ports.
- Standard Kubernetes Ingress (`networking.k8s.io/v1`).
- Non-root execution (`runAsNonRoot: true`), `readOnlyRootFilesystem: true` (with `emptyDir` mounts for `/tmp` and `/var/cache/nginx`), `RuntimeDefault` seccomp profile, and `ALL` capabilities dropped.
- Control-plane / master node tolerations for compact lab clusters.

```sh
# Lint and render templates
mise run helm-l
mise run helm-t

# Install to current kubectl context
mise run helm-i

# Uninstall release
mise run helm-u
```

For full cluster validation steps, see [Testing & Validation](testing.md).

---

## 3. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) for rapid local prototyping without a cluster:

```sh
# Start container in detached mode
mise run compose

# Follow logs
mise run logs

# Stop and remove container
mise run down
```
