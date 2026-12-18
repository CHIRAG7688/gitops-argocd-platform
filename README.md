# gitops-argocd-platform

[![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps_App--of--Apps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Kustomize_Overlays-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Manifest_Validation-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Trivy](https://img.shields.io/badge/Trivy-K8s_Misconfig_Scan-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)](https://trivy.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

Declarative **GitOps** repository powered by **Argo CD** and **Kustomize** managing application workloads (from **[devsecops-cicd-platform](https://github.com/CHIRAG7688/devsecops-cicd-platform)**) and platform observability manifests (from **[observability-prometheus-grafana-loki](https://github.com/CHIRAG7688/observability-prometheus-grafana-loki)**) across `dev`, `staging`, and `prod` on **Kubernetes / AKS**.

---

## GitOps App-of-Apps Architecture

```mermaid
flowchart TB
    GIT["Git Repository (Single Source of Truth)"] --> ROOT["Argo CD Root App (platform-root)"]
    ROOT -->|"Sync Wave 1"| OBS["observability-manifests (monitoring ns)"]
    ROOT -->|"Sync Wave 2 (Auto)"| DEV["sample-api-dev (overlays/dev)"]
    ROOT -->|"Sync Wave 3 (Auto)"| STG["sample-api-staging (overlays/staging)"]
    ROOT -->|"Sync Wave 4 (Manual Gate)"| PROD["sample-api-prod (overlays/prod)"]
    OBS --> OBS_REPO["observability-prometheus-grafana-loki"]
    DEV --> K8S["Kubernetes / AKS Cluster"]
    STG --> K8S
    PROD --> K8S
```

---

## Sync Strategy Matrix

| Application | Namespace | Sync Wave | Sync Mode | Reason |
| :--- | :--- | :---: | :--- | :--- |
| `observability-manifests` | `monitoring` | `1` | Automated (`prune` + `selfHeal`) | Ensures metrics/alert rules exist before workloads |
| `sample-api-dev` | `sample-api-dev` | `2` | Automated (`prune` + `selfHeal`) | Fast continuous delivery from CI SHA updates |
| `sample-api-staging` | `sample-api-staging` | `3` | Automated (`prune` + `selfHeal`) | Pre-production verification via PR promotion |
| `sample-api-prod` | `sample-api-prod` | `4` | **Manual Approval** | Prevents accidental unreviewed production rollouts |

---

## Kubernetes Hardening Controls

- **Pod Security Standards (`restricted`)** enforced at the Namespace level.
- **Non-root container execution** (`runAsNonRoot: true`, `runAsUser: 10001`, `seccompProfile: RuntimeDefault`).
- **Immutable runtime** (`readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `automountServiceAccountToken: false`).
- **Default-deny `NetworkPolicy`** restricting ingress to `monitoring` & `ingress-nginx` namespaces only.
- **Resilience controls**: `RollingUpdate` (`maxUnavailable: 0`), `livenessProbe`, `readinessProbe`, `HPA`, and `PodDisruptionBudget`.

---

## Repository Structure

```text
gitops-argocd-platform/
├── .github/workflows/gitops-validate.yml   # Kustomize build + Trivy K8s scan
├── bootstrap/
│   ├── projects.yaml                       # RBAC AppProjects (workloads, platform)
│   └── app-of-apps.yaml                    # Root Argo CD Application
├── argocd-apps/
│   ├── observability-stack.yaml            # Links Repo 4 monitoring manifests
│   ├── sample-api-dev.yaml                 # Dev automated sync
│   └── sample-api-staging-prod.yaml        # Staging auto + Prod manual sync
├── apps/sample-api/
│   ├── base/                               # Namespace, Deployment, Service, NetPol, HPA, PDB
│   └── overlays/{dev,staging,prod}/        # Environment Kustomize overlays
├── docs/rollout-and-rollback-runbook.md    # Promotion & Git-revert rollback guide
├── LICENSE
└── README.md
```

---

## Local Verification ($0 Cost)

```bash
# Render Kustomize manifests without a cluster
kubectl kustomize apps/sample-api/overlays/dev
kubectl kustomize apps/sample-api/overlays/staging
kubectl kustomize apps/sample-api/overlays/prod
```

For full promotion and rollback procedures, see [docs/rollout-and-rollback-runbook.md](./docs/rollout-and-rollback-runbook.md).
