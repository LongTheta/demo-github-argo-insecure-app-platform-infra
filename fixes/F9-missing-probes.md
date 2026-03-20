# You need to fix: Missing liveness and readiness probes

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** MEDIUM | **Category:** reliability

## Summary

Deployment has no livenessProbe or readinessProbe.

## Affected files

- `k8s/deployment.yaml`

## Remediation

1. Add livenessProbe: httpGet /health, initialDelaySeconds, periodSeconds
2. Add readinessProbe: httpGet /health
3. Tune delays based on app startup time

## Full details

See `docs/assessment/review-report.json` — finding F9.
