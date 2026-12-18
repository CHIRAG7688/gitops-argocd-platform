# Rollout, Promotion & Rollback Runbook

## Environment Promotion Flow

1. **dev** (`automated: prune + selfHeal`): Updated automatically by `devsecops-cicd-platform` GitHub Actions after unit tests, SonarQube, Trivy scan, and ACR push.
2. **staging** (`automated: prune + selfHeal`): Promoted via Pull Request updating `apps/sample-api/overlays/staging/kustomization.yaml`.
3. **prod** (`manual sync`): Promoted via reviewed Pull Request updating `apps/sample-api/overlays/prod/kustomization.yaml`, then synced explicitly in Argo CD after verification.

## Rollback Procedure (GitOps-First)

Never run `kubectl edit` against Argo CD-managed resources (`selfHeal: true` will revert manual edits). Instead, revert the commit in Git:

```bash
git log --oneline -n 5
git revert <bad-commit-sha>
git push origin main
```

For `prod` (manual sync), trigger sync after the revert commit lands:

```bash
argocd app sync sample-api-prod
argocd app wait sample-api-prod --health --timeout 180
```

## Pre-Deployment Checklist

- [ ] `kubectl kustomize apps/sample-api/overlays/<env>` succeeds cleanly.
- [ ] Container image tag is immutable (`sha-<short>`), never `:latest`.
- [ ] `readOnlyRootFilesystem: true`, `runAsNonRoot: true`, `capabilities.drop: ["ALL"]` preserved.
- [ ] Resource requests/limits and `NetworkPolicy` verified.
