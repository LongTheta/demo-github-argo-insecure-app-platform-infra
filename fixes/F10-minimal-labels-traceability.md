# You need to fix: Minimal labels and traceability metadata

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** MEDIUM | **Category:** operational_excellence

## Summary

Deployment and namespace have minimal labels; no version, git-sha, or component metadata.

## Affected files

- `k8s/deployment.yaml`
- `k8s/namespace.yaml`

## Remediation

1. Add labels: app.kubernetes.io/version, app.kubernetes.io/component
2. Inject git-sha from CI (e.g. GITHUB_SHA) into pod template
3. Add environment label to namespace

## Full details

See `docs/assessment/review-report.json` — finding F10.
