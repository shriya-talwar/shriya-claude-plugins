# Alert: Downstream Plan Publisher — Latency Over 5s (Staging)

## Summary

This alert fires when the downstream plan publisher takes longer than 5 seconds to publish a consumer dispatch plan in staging. The plan publisher translates dispatch optimiser output into a format consumed by downstream riders and publishes it via event stream (per ADR-0005 "consumer plans rewire"). It has fired **13 times** over 10 weeks (2026-01-07 to 2026-03-10), averaging ~1.3 fires/week. The alert has a runbook and architecture doc link (good), but the 5s threshold is likely too tight for staging's under-resourced infrastructure.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total fires (last 3 months) | 13 |
| First seen | 2026-01-07 |
| Last seen | 2026-03-10 |
| Active span | ~10 weeks |
| Rate | ~1.3 fires/week |
| Pattern | Bursty/intermittent — not time-of-day or deployment correlated |

Consistent with staging resource constraints causing occasional threshold breaches unrelated to code regressions.

---

## Datadog Monitor

- **Monitor ID:** 173558919
- **Current threshold:** 5 seconds
- **Aggregation:** Unknown (p95/p99/avg — requires Datadog access)
- **Evaluation window:** Unknown — likely 5–10 minutes
- **Runbook:** `https://github.com/deliveroo/dispatcher/blob/master/PLAYBOOK.md#issues-with-rsr-load-management`
- **Architecture doc:** `https://github.com/deliveroo/dispatcher/blob/master/docs/architecture_decisions/0005-consumer-plans-rewire.md`
- **Link status:** Both URLs are private repo links — verify the playbook anchor `#issues-with-rsr-load-management` still resolves to an existing section

---

## Root Cause / Signal Quality

**Signal quality: LOW — staging resource constraints are the primary driver.**

The staging environment runs on significantly lower-tier infrastructure than production (smaller Redis instances, fewer service replicas, lower Hopper autoscaling limits — per IM-4703). The plan publisher involves network I/O (writing to Kafka or DynamoDB stream) that will be more latent on smaller staging instance types. The 5s threshold may be routinely breached in staging due to cold-start delays, reduced concurrency, or I/O contention that would not occur in production.

The 13 firings over 10 weeks with no associated incidents suggest the signal is not reaching production-equivalent severity. ADR-0005 (consumer plans rewire) may have introduced new latency in the publish path; the threshold may have been set conservatively at architecture time and never re-evaluated.

**Critical gap:** This latency monitor will go **green if plan publishing stops entirely** (zero invocations = no latency data). A separate throughput/invocation alert is needed to cover the total outage case (as demonstrated in IM-5080).

---

## Code Analysis

Repository is private. Based on ADR-0005 and post-mortems:
- Plan publisher writes to a downstream event stream (Kafka or DynamoDB) — network I/O is the primary latency source
- In IM-5080, the DynamoDB stream handler silently stopped publishing. A latency spike and a total publishing outage are different failure modes — this alert only catches latency, not zero-throughput.
- Any network I/O call in the publish path should have an explicit timeout in code; if absent, it could explain long-tail latency spikes.

**Items to verify with codebase access:**
- `app/services/plan_publisher.rb` or equivalent — locate the metric emission and any explicit timeouts
- Confirm whether publish path goes through DynamoDB stream handler (separate repo, known failure mode)

---

## Recommendations

- [ ] **Fix steps:**
  - Verify staging infrastructure provisioning for the plan publisher path. If latency is caused by under-resourced staging Redis/DynamoDB/Kafka, scale it or accept as known staging constraint and adjust threshold.
  - Add latency breakdown logging in the plan publisher (time-to-serialize + time-to-write) so future spikes are diagnosable from logs alone.
  - Verify the `PLAYBOOK.md` anchor `#issues-with-rsr-load-management` still exists. If renamed/removed, update the monitor description link.

- [ ] **Remove alert: No** — sustained plan publisher latency causes stale rider assignments. Keep, but tune.

- [ ] **Threshold change:** 5s → **10s for staging.** Staging is consistently under-resourced; 5s routinely fires due to infrastructure constraints. 10s still catches genuine failures (deadlock, infinite retry, network partition). Production should maintain a tighter threshold (5s or lower) as a separate monitor.

- [ ] **Duration change:** current unknown → suggested: **5 minutes for staging.** A single spike <5 minutes is likely a transient GC pause or cold-start, not systemic. 5 minutes ensures the alert only fires for sustained degradation.

- [ ] **Other improvements:**
  - **Split into two monitors:** staging (10s, 5-min window, low urgency/no page) and production (5s, short window, pages on-call). Prevents staging noise from contaminating on-call queues.
  - **Add companion alert:** "plan publisher not emitting" — monitor invocation count/throughput to catch total outages (zero-invocations scenario from IM-5080).
  - **Add `notify_no_data: true`** to catch the case where the publisher stops emitting metrics entirely.
  - **Add zone/region tag breakdown** to monitor query so alert message immediately identifies whether one zone or all zones are affected.
  - Architecture doc and runbook links in alert message are good practice — keep them and verify they're current.

---

## Impact

| Dimension | Assessment |
|---|---|
| Severity if real | High — delayed plan publishing causes stale rider assignments, increased time-to-pickup |
| Customer-facing | Yes (production) / No (staging) |
| Data integrity risk | Low for latency alone; High if symptomatic of deeper failure |
| Release pipeline impact | Yes — staging plan publisher issues can block Loris test gates |
| Recurrence risk | Medium — structural staging under-provisioning means this will keep firing |

In production, sustained plan publisher latency is a SEV-1/2 condition (consistent with IM-4703 and IM-5080 blast radius). The staging alert is noise at current threshold but the production equivalent is critical.