# You need to fix: Missing cost allocation tags

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** LOW | **Category:** cost_optimization

## Summary

Namespace and resources lack environment, project, cost-center labels for FinOps.

## Affected files

- `k8s/namespace.yaml`
- `k8s/deployment.yaml`

## Remediation

1. Add labels to namespace: environment, project, cost-center
2. Add labels to deployment/pod template
3. Ensure labels propagate to cloud resources if applicable

## Full details

See `docs/assessment/review-report.json` — finding F12.
