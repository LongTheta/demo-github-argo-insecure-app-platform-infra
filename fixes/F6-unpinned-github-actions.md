# You need to fix: Unpinned GitHub Actions

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** HIGH | **Category:** security

## Summary

Actions use tags (v4, v5) instead of full commit SHA.

## Affected files

- `.github/workflows/ci.yml`

## Remediation

1. Resolve each action to its current commit SHA
2. Replace @v4 with @<full-sha> in workflow
3. Document SHA and review periodically

## Full details

See `docs/assessment/review-report.json` — finding F6.
