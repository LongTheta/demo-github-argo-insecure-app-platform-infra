# You need to fix: No approval gate for production deployment

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** HIGH | **Category:** operational_excellence

## Summary

Argo CD deploys directly; promotion check blocks on FAIL but no manual approval for prod.

## Affected files

- `.github/workflows/ci.yml`
- `argo/application.yaml`

## Remediation

1. Create Argo CD ApplicationSet or separate Application for prod with manual sync
2. Add GitHub environment 'production' with required reviewers
3. Gate deploy job on environment approval
4. Document promotion path: dev → staging → prod

## Full details

See `docs/assessment/review-report.json` — finding F7.
