# You need to fix: No SBOM or provenance generation

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** MEDIUM | **Category:** security

## Summary

Pipeline does not generate Software Bill of Materials or build attestations.

## Affected files

- `.github/workflows/ci.yml`

## Remediation

1. Add job or step to generate SBOM (e.g. syft -o cyclonedx-json)
2. Store SBOM as artifact
3. Optionally add cosign attestation for container image

## Full details

See `docs/assessment/review-report.json` — finding F8.
