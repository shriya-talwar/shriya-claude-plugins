# Alert: Synthetic Order Plan Validator — Clusters Missing Validation Data (Staging)

## Summary

This alert fires when the Synthetic Order Plan Validator Lambda cannot obtain validation data for one or more clusters on the **staging** environment. The alert fired **44 times** across a compressed two-day window (2026-01-13 to 2026-01-15), then went silent for the remainder of the three-month observation period. This pattern is strongly indicative of a **transient infrastructure or data-seeding issue on staging**, not a persistent code defect or production risk.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total occurrences (3 months) | 44 |
| First seen | 2026-01-13 |
| Last seen | 2026-01-15 |
| Duration of firing window | ~2 days |
| Silent since | 2026-01-15 (>60 days ago) |
| Environment | Staging only |

The 44 firings are **clustered entirely within a 2-day window**. After 2026-01-15, the alert did not fire again. Burst-then-silence pattern, not a recurring chronic issue.

---

## Datadog Monitor

- **Monitor ID:** Not visible in alert metadata
- **Query:** Unable to retrieve
- **Threshold:** Unknown — inferred to be sensitive (fires when ≥1 cluster missing)
- **Evaluation window:** Unknown
- **Environment:** Staging
- **Runbook:** None configured

---

## Root Cause / Signal Quality

**Signal quality: LOW — likely noise.**

Most probable root causes:
1. **Staging cluster reset/re-provisioning (highest probability):** One or more staging clusters were reset or newly added on ~2026-01-13. Validation data (cluster-level config or seed data in DynamoDB) was not re-populated, causing the Lambda to find empty records. Once restored by 2026-01-15, the alert stopped.
2. **DynamoDB stream handler backfill gap:** Brief gap in stream processing or a table re-creation caused validation records to be absent.
3. **Staging environment flakiness:** Staging tables get wiped or seeds expire without full data migration.

---

## Code Analysis

Both GitHub repositories are private. With access, the following should be investigated:
- Lambda handler location and the specific check/metric emitted when validation data is missing
- How clusters are enumerated — a hardcoded or stale list would explain why added/removed staging clusters trigger the alert
- Whether there is a missing-data tolerance before alerting (e.g., 1 missing cluster vs. all missing)
- Staging-specific seeding issues or known TODOs

---

## Recommendations

- [ ] **Fix steps:**
  - Investigate what changed in staging on 2026-01-13 (cluster additions, DynamoDB table wipes, re-deployments)
  - Add a runbook step to re-seed validation data after any staging cluster reset
  - If clusters are enumerated from a hardcoded list, ensure it stays in sync with actual staging clusters — consider deriving dynamically from live infrastructure state
  - Add a staging-specific seeding script or IaC hook that auto-populates validation data when a new cluster is provisioned

- [ ] **Remove alert: No — but demote and suppress for staging**
  - The underlying check is legitimate for production. Do not remove entirely.
  - For staging: suppress this alert, raise threshold significantly, or route to a low-priority channel. Staging churn is expected.
  - Consider removing the staging monitor instance and keeping only a production-scoped monitor.

- [ ] **Threshold change:** current (≥1 cluster missing) → suggested staging: >50–80% of clusters missing; production: ≥1 cluster missing for >5 min sustained

- [ ] **Duration change:** current unknown → suggested staging: **15 min** sustained breach; production: **5 min**. Would likely have suppressed the entire 44-firing burst.

- [ ] **Other improvements:**
  - Add a runbook covering: (1) how to identify which clusters are missing data, (2) how to re-seed validation data, (3) how to verify Lambda health
  - Add monitor description documenting what "validation data" means, where it lives (DynamoDB table name, S3 path, etc.), and expected cluster count
  - Tag monitor with `env:staging` and `team:<owner>`
  - Route staging alerts to a low-priority Slack channel (e.g. `#dispatcher-staging-noise`); reserve PagerDuty for production
  - Add a dashboard showing per-cluster validation data freshness over time

---

## Impact

| Dimension | Assessment |
|---|---|
| Customer-facing impact | None — staging only |
| Data loss | None identified |
| Production impact | None |
| On-call burden | Medium — 44 noisy firings in 2 days causes alert fatigue |
| Severity if real | Low (staging); would be High in production |
| Recurrence risk | Low — silent for >60 days |

**Primary cost is alert fatigue:** 44 firings in two days from a staging environment with no runbook trains responders to dismiss this alert class — which becomes dangerous if an equivalent production monitor is later dismissed reflexively.
