# You need to fix: Missing resource requests and limits

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** HIGH | **Category:** reliability

## Summary

Deployment has no resources.requests or resources.limits.

## Affected files

- `k8s/deployment.yaml`

## Remediation

1. Add resources.requests: cpu, memory based on app profile
2. Add resources.limits: memory (required for QoS); cpu optional
3. Example: requests: {cpu: 100m, memory: 128Mi}, limits: {memory: 256Mi}

## Full details

See `docs/assessment/review-report.json` — finding F4.
