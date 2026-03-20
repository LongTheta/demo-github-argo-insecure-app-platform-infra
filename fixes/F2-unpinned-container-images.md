# You need to fix: Unpinned container images

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** CRITICAL | **Category:** security

## Summary

Dockerfile and deployment use mutable :latest tags; increases supply chain risk.

## Affected files

- `Dockerfile`
- `k8s/deployment.yaml`

## Remediation

1. Replace `python:latest` with `python:3.11-slim@sha256:<digest>` in Dockerfile
2. Use digest or immutable tag (e.g. git-sha) for app image in deployment.yaml
3. Add image digest verification in CI

## Full details

See `docs/assessment/review-report.json` — finding F2.
