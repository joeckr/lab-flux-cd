# Security & Hardened Architecture

Modern hardened Kubernetes and lab environments prioritize workload security and least privilege by enforcing strict runtime constraints. Both the `flux-system` namespace ([`bootstrap/namespace.yaml`](../bootstrap/namespace.yaml)) and the Helm chart ([`deploy/helm/`](../deploy/helm/)) are architected to run rootless, hardened workloads under Kubernetes Pod Security Admission `restricted` enforcement.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

Under the Kubernetes **Pod Security Admission (PSA)** `restricted` profile and modern hardened container runtimes:

- **Namespace Enforcement**: `bootstrap/namespace.yaml` labels `flux-system` with `enforce`, `audit`, and `warn` set to `restricted` (`enforce-version: latest`).
- **Must Run As Non-Root**: Pod specifications set `securityContext.runAsNonRoot: true` with a non-root UID (`runAsUser: 65532` for `cloudflared`, unprivileged image UID for `lab-service`).
- **Read-Only Root Filesystem**: Containers set `readOnlyRootFilesystem: true` and mount writable `emptyDir` volumes only where required (`/tmp`, `/var/cache/nginx`).
- **Drop All Capabilities**: Containers explicitly drop all Linux capabilities (`capabilities.drop: ["ALL"]`).
- **Disallow Privilege Escalation**: Containers enforce `securityContext.allowPrivilegeEscalation: false`.
- **RuntimeDefault Seccomp**: Workloads enforce `seccompProfile: { type: RuntimeDefault }`.
- **Credential Protection**: `deploy/helm/` sets `automountServiceAccountToken: false`; Flux runtime credentials (`forgejo-auth`, `zitadel-oidc`, `cloudflared-token`) are never committed to Git.
- **Network Policies**: `FluxInstance` enables `cluster.networkPolicy: true`.
- **Unprivileged Ports**: Containers listen on non-privileged ports (> 1024).

### Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Repo |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | Unprivileged images (`nginx-unprivileged`, `cloudflared` UID `65532`) + `runAsNonRoot: true` |
| **Read-Only Root FS** | Immutable container filesystem | `readOnlyRootFilesystem: true` with `emptyDir` mounts (`/tmp`, `/var/cache/nginx`) |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` in `deploy/helm/` and `cloudflared.yaml` |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | Configured in container `securityContext` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` in `deploy/helm/` pod spec |
| **Port Binding** | Unprivileged (> 1024) | Port `8080` (`lab-service`), port `2000` (`cloudflared` metrics) |
| **IaC Misconfig Scanning** | Static policy checks in CI & hooks | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |

---

## Local Environment & Podman Setup

To ensure containerized applications and Helm charts tested locally run cleanly when deployed to hardened Kubernetes environments, this repository is designed to be used alongside the Podman configuration in [joeckr/dotfiles](https://github.com/joeckr/dotfiles).

The dotfiles repository provides a centralized [`containers.conf`](https://github.com/joeckr/dotfiles/blob/main/containers/containers.conf) (deployed to `~/.config/containers/containers.conf`) that configures Podman to enforce rootless and hardened container runtime restrictions in testing:

| Security Rule | Podman Configuration | Description |
|---|---|---|
| **Random UID (`MustRunAsRange`)** | `userns = "auto"` | Allocates dynamic subordinate UID/GID ranges from `/etc/subuid` and `/etc/subgid`. Containers run unprivileged without mapping host root. |
| **Drop Capabilities** | `default_capabilities = ["NET_BIND_SERVICE"]` | Drops standard root capabilities (`CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETUID`, `SETGID`, `SYS_CHROOT`, etc.) and permits only `NET_BIND_SERVICE`. |
| **Disallow Privileged** | `privileged = false` | Disallows privileged container execution by default. |
| **Seccomp Profile** | `seccomp_profile = "/usr/share/containers/seccomp.json"` | Enforces the runtime default seccomp profile (`RuntimeDefault`). |
| **Namespace Isolation** | `cgroupns`, `ipcns`, `pidns`, `utsns = "private"` | Enforces private container namespaces (host namespaces are forbidden in restricted profiles). |

### macOS Podman Machine Integration

On macOS, the dotfiles installer script (`brew/podman.sh`) automates the machine lifecycle:

1. Deploys `containers/containers.conf` to `~/.config/containers/containers.conf` on the host.
2. Initializing `podman machine init` automatically mounts `~/.config/containers` into `/etc/containers` inside the Fedora CoreOS VM.
3. Automatically symlinks `/etc/containers/containers.conf` to the VM user's config (`~core/.config/containers/containers.conf`) and restarts the Podman API service so all container executions immediately enforce these constraints.
