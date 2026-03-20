# Assessment Summary — demo-github-argo-insecure-app

## Verdict

| Field | Value |
|-------|-------|
| **Production readiness** | NOT_READY |
| **Letter grade** | D |
| **Weighted score** | 3.2 / 10 |
| **Confidence** | Strongly Inferred |

---

## Why NOT_READY

1. **No secrets management** — Credentials would be at risk.
2. **No IAM roles or pod security** — Least privilege cannot be assessed.
3. **No approval gate for production** — Argo CD auto-syncs with prune/selfHeal.
4. **No observability** — Logging, metrics, alerting missing.
5. **No cost allocation tags** — Governance and FinOps blocked.

---

## Top fixes (apply first)

| Priority | ID | Title | Effort |
|----------|----|-------|--------|
| 1 | F2 | Unpinned container images | low |
| 2 | F5 | No securityContext on deployment | low |
| 3 | F4 | Missing resource requests and limits | low |

**Score after top 3 fixes:** 5.0 / 10 (C)

---

## Remediation order

Apply in this order for maximum impact:

1. **F2** — Pin images by digest (Dockerfile, deployment)
2. **F5** — Add securityContext (runAsNonRoot, drop capabilities)
3. **F4** — Add resources.requests and limits
4. **F9** — Add liveness/readiness probes
5. **F3** — Disable Argo auto-sync; pin targetRevision
6. **F7** — Add approval gate for production
7. **F1** — Implement secrets management (Secrets Manager / Parameter Store)
8. **F6** — Pin GitHub Actions by SHA
9. **F8** — Add SBOM generation
10. **F10** — Add traceability labels
11. **F11** — Add observability (logging, metrics)
12. **F12** — Add cost allocation tags

---

## Full report

See `review-report.json` for the complete schema-compliant assessment.
