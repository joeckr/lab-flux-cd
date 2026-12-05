# Documentation

Detailed documentation for `lab-flux-cd` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Bootstrapping Flux Operator on Talos Kubernetes (`bootstrap/` and `clusters/homelab/`), deploying the Helm chart (`deploy/helm/`), and running locally via Compose (`compose.yml`).
- [GitOps (Flux CD & Cluster Reconciliation)](gitops.md) — Self-managing Flux Operator, Forgejo `GitRepository` sync, Longhorn `source-controller` storage, Traefik Gateway + Cloudflare Tunnel + Zitadel OIDC, and reconciling `HelmRelease` workloads.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) compliance matrix, `flux-system` namespace hardening, secret hygiene, and hardened local Podman setup.
- [Testing & Validation](testing.md) — End-to-end validation workflow across Compose, Podman Play Kube, live Kubernetes clusters, and Flux reconciliation verification.
