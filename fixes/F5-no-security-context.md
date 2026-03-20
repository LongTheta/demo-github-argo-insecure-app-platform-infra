# You need to fix: No securityContext on deployment

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** HIGH | **Category:** security

## Summary

Pod and container lack runAsNonRoot, readOnlyRootFilesystem, drop capabilities.

## Affected files

- `k8s/deployment.yaml`

## Remediation

1. Add pod-level securityContext: runAsNonRoot: true, runAsUser: 1000
2. Add container securityContext: allowPrivilegeEscalation: false, readOnlyRootFilesystem: true (if app supports), capabilities: drop: [ALL]
3. Use tmpfs for writable dirs if readOnlyRootFilesystem enabled

## Full details

See `docs/assessment/review-report.json` — finding F5.
