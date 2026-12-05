# lab-flux-cd

Kubernetes-native GitOps lab repository for bootstrapping and self-managing **Flux CD** (via Flux Operator) on a hardened Talos homelab cluster, alongside a PSS `restricted` Helm chart (`deploy/helm/`) and local Compose environment (`compose.yml`).

> **Note**: This repository intentionally **does NOT include a Dockerfile**. If a custom image build is required, use an OCI image repository (such as `skeleton-oci`). Lab repositories focus on configuring, deploying, and testing upstream or pre-built services.

---

## Features

- **Flux CD Homelab Cluster (`bootstrap/` & `clusters/homelab/`)**:
  - One-time bootstrap namespace (`bootstrap/namespace.yaml`) with `restricted` Pod Security Admission labels (`enforce`, `audit`, `warn`).
  - Self-managed `FluxInstance` syncing `clusters/homelab` from Forgejo (`forgejo-auth` secret) with `source-controller` artifact persistence on Longhorn (`5Gi` PVC).
  - Self-managed Flux Operator `HelmRelease` with Web UI authenticated via Zitadel OIDC (`https://flux.joeckr.dev`) and exposed through a Traefik `Gateway`/`HTTPRoute` fronted by a hardened `cloudflared` Deployment.
- **Helm Chart (`deploy/helm/`)**:
  - Single source of truth for Kubernetes lab workloads with PSS `restricted` defaults (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `RuntimeDefault` seccomp, `ALL` capabilities dropped).
- **Local Compose (`compose.yml`)**:
  - Spin up and test the lab service locally in seconds without requiring a cluster.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment guides, GitOps architecture, security standards, and testing workflows outside of the root README.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting (`deploy/helm/`), IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Flux CD cluster bootstrap ([`bootstrap/README.md`](bootstrap/README.md)), Helm on Kubernetes, and Local Compose.
- [GitOps (Flux CD & Cluster Reconciliation)](docs/gitops.md) — Self-managing Flux Operator, Forgejo sync, Longhorn PVC, Traefik Gateway + Cloudflare Tunnel, and `HelmRelease` reconciliation.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix, `flux-system` hardening, and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — 3-tier container/Kubernetes validation workflow and Flux verification.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Secret scanning, Trivy config scan, and workflow audits
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── bootstrap/
│   ├── namespace.yaml               # Restricted PSA flux-system namespace
│   └── README.md                    # One-time manual Flux bootstrap commands
├── clusters/
│   └── homelab/
│       └── flux-system/             # Self-managed FluxInstance, Operator, PVC, Gateway, cloudflared
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart definition
│       ├── values.yaml              # Default configuration values
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/               # Kubernetes manifests (Deployment, Service, Ingress)
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Flux bootstrap, Helm, and Compose deployment guides
│   ├── gitops.md                    # Flux CD GitOps architecture and secret management
│   ├── security.md                  # Hardened container, Podman, and PSS restricted security
│   └── testing.md                   # Validation and testing tiers
├── scripts/
│   └── template.sh                  # Helper script placeholder
├── compose.yml                      # Local lab service definition
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `compose` | Start local container stack with Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Test Helm chart manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and runs a Helm packaging dry-run.

> [!IMPORTANT]
> **Helm Dry-Run Enabled**: Because `deploy/helm/` currently holds the placeholder `lab-service` chart (this repository's live cluster assets are in `bootstrap/` and `clusters/`), the `helm` job in [`.github/workflows/release.yml`](.github/workflows/release.yml) has `dry-run: true` so placeholder charts are not published to GHCR. Remove `dry-run: true` if you replace `deploy/helm/` with a publishable chart.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
