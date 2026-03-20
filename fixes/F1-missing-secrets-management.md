# You need to fix: Missing secrets management

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** CRITICAL | **Category:** security

## Summary

No evidence of Secrets Manager, Parameter Store, or external vault. If app needs API keys or credentials, they would be at risk.

## Affected files

- `k8s/deployment.yaml`
- `.github/workflows/ci.yml`

## Remediation

1. Create secret in AWS Secrets Manager or Parameter Store
2. Add ExternalSecret or init container to sync secret into K8s Secret
3. Reference secret via secretKeyRef in deployment env
4. Remove any placeholder or hardcoded credentials

## Full details

See `docs/assessment/review-report.json` — finding F1.
