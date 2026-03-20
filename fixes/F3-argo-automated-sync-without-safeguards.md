# You need to fix: Argo CD automated sync without safeguards

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** HIGH | **Category:** security

## Summary

Automated prune and selfHeal enabled; no sync windows or manual approval.

## Affected files

- `argo/application.yaml`

## Remediation

1. Set syncPolicy.automated to false for production app
2. Use targetRevision: refs/tags/v* or specific commit SHA
3. Add sync windows for production if automated sync required
4. Implement promotion path: dev → staging → prod with approval

## Full details

See `docs/assessment/review-report.json` — finding F3.
