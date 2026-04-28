# Alert: Dispatcher — Auto-Unassignment Failures High (Staging)

## Summary

This is the **#1 noisiest alert** with 128 fires over ~50 days (Jan 23 – Mar 13 2026), averaging 1.4 fires/day. The alert fires when auto-unassignment failures in the Dispatcher staging environment exceed its threshold. Auto-unassignment is the mechanism by which Dispatcher releases a rider from an order (e.g., at timeout, on cancellation, or after failed pickup). Sustained failure leaves riders "stuck" on orders, blocking reassignment.

Despite 128 fires, **no linked incident or post-mortem exists** across all 8 Dispatcher incidents (IM-3305, IM-4062, IM-4703, IM-5080, IM-5087, IM-5088, IM-5108, IM-5273). No runbook exists. This alert is generating significant on-call burden with no demonstrated value.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total fires (last 3 months) | **128** — highest of all 10 alerts |
| First seen | 2026-01-23 |
| Last seen | 2026-03-13 |
| Active span | ~50 days |
| Average rate | ~1.4 fires/day |
| Pattern | Steady near-daily — not bursty, not deployment-correlated |

A near-daily steady pattern across 50 days with no linked incidents is a **strong indicator the threshold is set below the baseline noise level** of the staging environment, not that a real bug is firing this frequently.

---

## Datadog Monitor

- **Monitor name:** `Dispatcher: The number of auto-unassignment failures is high (staging)`
- **Tags:** `app:dispatcher`, `team:logistics-algorithms`, `env:staging`
- **Current threshold:** Unknown — requires direct Datadog access
- **Evaluation window:** Unknown — assumed short (5 min) given firing frequency
- **Query:** Likely `sum(last_5m):sum:dispatcher.auto_unassignment.failures{env:staging}.as_count() > <N>`
- **Runbook:** **None** — no runbook referenced in alert message
- **Alert description:** Minimal — names the symptom but provides no context, no dashboard links, no mitigation steps

---

## Root Cause / Signal Quality

**Signal quality: LOW — likely staging baseline noise, not a production-threatening defect.**

1. **Staging environment fidelity:** Staging uses synthetic orders and simulated riders via Loris test harnesses. Auto-unassignment failures in staging are frequently caused by test-data edge cases — orders placed without valid rider lifecycle, synthetic cancellations arriving out of sequence, or Loris tests intentionally putting orders into terminal states before Dispatcher cleanly releases the rider.

2. **Steady firing pattern across 50 days** with no clear start/resolution event suggests the alert tracks baseline staging noise rather than an acute regression.

3. **No linked incident:** None of the 8 Dispatcher post-mortems reference auto-unassignment failures as a root cause, contributing factor, or detection signal. This strongly suggests the alert has not provided actionable signal to the on-call rotation.

**Known related failure patterns from post-mortems:**
- **IM-5080 (cache `Errno::EACCES`):** If the auto-unassignment path reads cached rider/order state, a cache error could cause counter increments that are not genuine rider-release failures.
- **IM-5080 (DynamoDB stream handler):** If failure counter is incremented when the event publish fails (rather than DB write fails), the metric may be a publishing-layer false positive.
- **IM-3305 (Rust deserialization):** Malformed order fields could leave rider-order links in ambiguous state, triggering auto-unassignment retry loops.

---

## Code Analysis

Repository is private. Based on available context:
- Most likely emitted in a Sidekiq background job (`AutoUnassignmentJob` or equivalent) or a Rust async task incrementing a DogStatsD counter on each failure branch of the rider-release logic
- `generic_failure` catch-all counters are common in the dispatcher framework — may not distinguish failure types
- No hardcoded thresholds visible without codebase access

**With codebase access, investigate:**
- Locate where `dispatcher.auto_unassignment.failures` (or equivalent) is emitted — which error conditions increment it
- Check git log for changes around 2026-01-23 (first firing date), particularly Confettura config changes or IM-5080-adjacent changes
- Check whether Loris test flows intentionally cancel orders in ways that trigger this counter
- Determine if counter increments on expected terminal-state transitions vs. actual failures

---

## Recommendations

- [ ] **Fix steps:**
  - Pull monitor config (query, threshold, evaluation window) from Datadog — prerequisite for all other threshold recommendations
  - Check whether `dispatcher.auto_unassignment.failures` also exists in production and compare baseline rates. Near-zero production + consistently elevated staging = staging-specific noise confirmed.
  - Review metric emission point — determine whether any branches that increment the counter represent expected terminal-state transitions in Loris/synthetic test flows; if so, add a tag or conditional to exclude test-origin events.
  - Cross-reference alert start date (2026-01-23) with IM-5080 timeline and any Confettura config changes.
  - Add structured logging at the failure site (order ID, rider ID, error type, stack trace) to make future investigations actionable.

- [ ] **Remove alert: No — but mute in staging immediately.** The rider-release mechanism is worth monitoring. However, 1.4 pages/day with no runbook and no linked incident is pure on-call burden. Mute it in staging, calibrate threshold, write runbook, then re-enable.

- [ ] **Threshold change:** current unknown → **raise to 3–5× the observed P95 baseline rate over a 30-day quiet period.** Heuristic: if the metric typically shows 0–2 failures per 5-minute window during stable test runs, set threshold at ≥10 failures in a 15-minute window.

- [ ] **Duration change:** current unknown → **extend evaluation window to 15–30 minutes.** A short window on a staging metric with synthetic-test noise is the most common cause of alert over-firing.

- [ ] **Other improvements:**
  - **Add a runbook (highest priority):** Explain what auto-unassignment is, which dashboard to open first (Sidekiq dashboard, DynamoDB dashboard), what a "high" count means operationally, and mitigation options.
  - **Improve alert description:** Add dashboard link, whether this fires in production, and oncall readiness guide link.
  - **Add a production monitor:** If this alert exists only in staging, it provides no direct customer-impact signal. A production-environment version with calibrated threshold is the genuinely high-value version.
  - **Add priority tag:** `priority:P3` or `severity:low` to communicate to on-call this does not require a SEV-1 response.
  - **Consider metric sub-typing:** Breaking the metric by failure reason (DB error, API timeout, cache miss) would allow per-cause thresholds and dramatically improve actionability.

---

## Impact

| Dimension | Assessment |
|---|---|
| Severity if real (staging) | Low–Medium — SEV-4 in isolation; SEV-3 if it blocks Loris tests and production releases |
| Severity if real (production at scale) | Medium–High — SEV-2 if widespread: riders locked, fill rate degrades, order latency increases |
| Customer-facing | No — staging only |
| Release-blocking | Potentially — if failures cause Loris tests to fail (riders not released between test scenarios) |
| Data integrity risk | Low — auto-unassignment failures are typically idempotent; retry recovers cleanly |
| On-call burden | **Very high** — 128 fires in 3 months with no runbook; each requires manual investigation with no guided path |

**Note:** Sustained dismissal of this alert due to noise is training the on-call rotation to ignore auto-unassignment failures — which becomes dangerous if a real production-equivalent issue occurs and is reflexively dismissed.
