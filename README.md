# demo-github-argo-insecure-app — Platform Assessment

**Negative test.** The app repo (`demo-github-argo-insecure-app`) is an intentional negative test for the [AWS Repo Well-Architected Advisor](https://github.com/LongTheta/aws-repo-well-architected-advisor) — it contains security and reliability gaps (unpinned images, no securityContext, no probes, etc.) to verify the advisor correctly flags NOT_READY and produces this "You need to fix these" structure.

---

## You need to fix these

This repository contains the **AWS Well-Architected assessment** for `demo-github-argo-insecure-app`. The app repo is **NOT_READY** for production. Apply fixes in the **app repo** (`demo-github-argo-insecure-app`), not here.

---

## How to read these reports

| Artifact | What it contains |
|----------|------------------|
| **README.md** (this file) | "You need to fix these" — findings table, verdict, where to apply |
| **docs/assessment/review-report.json** | Full schema-compliant assessment: scores, findings, remediation plans, DORA |
| **docs/assessment/README.md** | Summary, top 3 fixes, ordering |
| **fixes/F{n}-*.md** | One stub per finding: title, "apply in [path]", brief recommendation |

**Verdicts:** READY = production baseline met. CONDITIONAL = fix specific items for READY. NOT_READY = critical/high gaps; fix before production.

**Findings:** Each has severity (CRITICAL, HIGH, MEDIUM, LOW), affected_files, and recommendation. Apply fixes in the **app repo**; the stubs in `fixes/` point you there.

---

## Findings Summary

| ID | Title | Severity | Category | Blocking |
|----|-------|----------|----------|----------|
| F1 | Missing secrets management | CRITICAL | security | security_blocker |
| F2 | Unpinned container images | CRITICAL | security | security_blocker |
| F3 | Argo CD automated sync without safeguards | HIGH | security | security_blocker |
| F4 | Missing resource requests and limits | HIGH | reliability | deployment_blocker |
| F5 | No securityContext on deployment | HIGH | security | security_blocker |
| F6 | Unpinned GitHub Actions | HIGH | security | improvement |
| F7 | No approval gate for production deployment | HIGH | operational_excellence | deployment_blocker |
| F8 | No SBOM or provenance generation | MEDIUM | security | improvement |
| F9 | Missing liveness and readiness probes | MEDIUM | reliability | improvement |
| F10 | Minimal labels and traceability metadata | MEDIUM | operational_excellence | improvement |
| F11 | No observability (logging, metrics, alerting) | MEDIUM | observability | improvement |
| F12 | Missing cost allocation tags | LOW | cost_optimization | improvement |

---

## Verdict

- **Production readiness:** NOT_READY
- **Letter grade:** D
- **Weighted score:** 3.2 / 10

---

## Where to apply fixes

All fixes must be applied in the **app repository**:

```
C:\Users\Cathy\OneDrive\Documents\Coding Exercises\Learning_Path\New_Development\demo-github-argo-insecure-app
```

Each fix stub in `fixes/` describes what to change and which app-repo paths to modify.

---

## Contents

| Path | Purpose |
|------|---------|
| `docs/assessment/review-report.json` | Full schema-compliant assessment |
| `docs/assessment/README.md` | Summary and top fixes |
| `fixes/F{n}-*.md` | One stub per finding — apply in app repo |

---

## Next steps

1. Read `docs/assessment/README.md` for top fixes and ordering.
2. Apply fixes in order: F2 → F5 → F4 (first three).
3. Re-run assessment after changes.
