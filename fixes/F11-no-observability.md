# You need to fix: No observability (logging, metrics, alerting)

**Apply in:** `demo-github-argo-insecure-app`

**Severity:** MEDIUM | **Category:** observability

## Summary

App has no structured logging; no metrics or alerting configuration.

## Affected files

- `app/app.py`
- `k8s/deployment.yaml`

## Remediation

1. Add structlog or python-json-logger for structured logs
2. Expose /metrics with prometheus_client if applicable
3. Add Prometheus annotations to Service
4. Document log/metric collection for platform team

## Full details

See `docs/assessment/review-report.json` — finding F11.
