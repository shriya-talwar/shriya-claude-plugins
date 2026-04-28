# Alert: dispatcher/internal-web — High Error Rate (Staging)

## Summary

The alert fired 10 times over a 12-day window (Jan 19–30 2026) and has not fired since. The service is an internal-only web interface with no direct customer-facing exposure. This has the hallmarks of a **transient staging noise event**: tight burst, stopped entirely, no corresponding incident or post-mortem filed.

Critically, the alert message instructs responders to "refer to the playbook" but **no playbook link is embedded** — an active on-call UX defect.

---

## Firing Frequency

| Metric | Value |
|--------|-------|
| Occurrences (last 3 months) | 10 |
| First seen | 2026-01-19 |
| Last seen | 2026-01-30 |
| Days active | 12 |
| Occurrences since Jan 30 | 0 (~47 days of silence) |
| Pattern | Burst then silence |

---

## Datadog Monitor

- **Monitor ID:** Not retrievable
- **Threshold:** Unknown
- **Evaluation window:** Unknown
- **Runbook:** Referenced in alert message but **no URL embedded** — misconfiguration
- **Alert text:** "dispatcher/internal-web service has a high error rate. Please refer to the playbook for this service and take any necessary mitigating actions."

---

## Root Cause / Signal Quality

**Signal quality: LOW — likely transient staging noise.**

1. **Tight cluster (Jan 19–30), silent for 47+ days** — consistent with a bad deploy that was rolled back or a one-off staging environment event, not a persistent code bug.
2. **No post-mortem or incident was filed** — all 8 team incidents involve core dispatch logic (Kafka, Sidekiq, DynamoDB, Redis). No `internal-web` entry exists.
3. **Not in the team's curated top-10 alerts catalogue** — all high-value alerts are tied to proven customer-impacting incidents.
4. **Loris (canonical staging health signal) did not correlate** — no Loris failure associated with Jan 19–30 in any post-mortem.

---

## Code Analysis

Direct codebase access unavailable. Inferred from service name:
- `dispatcher/internal-web` is the internal admin/tooling web layer — not on the critical path for order dispatch
- Typical routes: manual assignment overrides, zone config inspection, dispatch state debugging
- Common error causes: deploy-time startup errors, dependency failures (DB/Redis), malformed requests from internal tooling
- Playbook likely exists in Confluence or `PLAYBOOK.md` but URL not surfaced in monitor

---

## Recommendations

- [ ] **Fix steps:** Retrieve Datadog logs for Jan 19–30 for `dispatcher-internal-web` staging to identify error types (endpoints, HTTP status codes, root cause). Confirm whether a code fix is needed or if it was a one-off environment event.

- [ ] **Remove alert: Defer — re-evaluate in 90 days.** Do not remove without confirming root cause. If zero additional firings over next 90 days, archive the monitor.

- [ ] **Threshold change:** current unknown → suggest `> 5% error rate` over `5 min`. Staging monitors should use wider evaluation windows than production to account for lower traffic and environment variability.

- [ ] **Duration change:** current unknown → suggest minimum 2 consecutive evaluation periods above threshold before alerting. Filters deploy-time transients.

- [ ] **Other improvements:**
  - **Fix missing playbook link (high priority):** Embed runbook URL directly in Datadog monitor message. Audit all other dispatcher monitors for same issue.
  - **Correlate with Alert #10 (ALB error rate for same service):** Both fired Jan 19–30 — pull timestamps side-by-side to confirm if co-firing (points to infra-level failure vs. app code bug).
  - Tag monitor with `env:staging` and `team:<owner>`

---

## Impact

| Dimension | Assessment |
|---|---|
| Customer-facing impact | None — internal tooling only |
| Dispatch loop impact | None — internal-web is not on the critical path |
| Engineer/ops impact | Moderate during firing window (tooling unavailable) |
| On-call toil | 10 fires in 12 days, no playbook, no incident linkage — pure toil |
| Severity if real | Low |
| Recurrence risk | Low — silent 47+ days |

The core dispatch loop (cycle intervals, SQS workers, Kafka, DynamoDB stream handler) operates independently of internal-web. No customer orders are affected by errors here.