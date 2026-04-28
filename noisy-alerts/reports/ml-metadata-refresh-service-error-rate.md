# Alert: dispatcher/ml_metadata_refresh_service — High Error Rate (Staging)

## Summary

Monitor 142923546 watches the ratio of `generic_failure` to `start` events for `ml_metadata_refresh_service` in staging. It fired exclusively in a **21-day window (2026-01-06 to 2026-01-26)** — ~32 triggered events — then went completely silent. The dominant pattern is rapid trigger/recover cycling (multiple times per hour), where short-lived error bursts push the ratio above 5% for a few minutes before self-resolving. The monitor configuration is poorly calibrated: `min(last_5m)` aggregation is the most sensitive possible option, making it fire on a single bad evaluation point. The alert is noisy and unactionable in its current form, but the underlying signal is worth preserving.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total "Triggered" events | 32 |
| Total Datadog events (triggered + recovered) | ~151 |
| Active window | 2026-01-06 to 2026-01-26 only |
| Typical cycle duration | 5–9 minutes (self-resolves) |
| Silent since | 2026-01-26 (~7 weeks) |
| Pattern | Rapid trigger/recover cycling during active window |

Busiest days: Jan 7 (~10 cycles overnight), Jan 20 (~5 cycles in an afternoon), Jan 26 (~6 cycles in a morning). Several clusters at overnight UK hours suggest a **scheduled job** rather than continuous traffic. Zero events before or after the 21-day window — the root cause was likely a code change deployed ~Jan 6 that was fixed or rolled back by Jan 26.

---

## Datadog Monitor

- **Monitor ID:** 142923546
- **Query:**
  ```
  min(last_5m):(
    sum:dispatcher_ml_metadata_refresh_service.version.generic_failure{env:staging}
    /
    sum:dispatcher_ml_metadata_refresh_service.version.start{env:staging}
  ) > 0.05
  ```
- **Threshold:** >5% failure ratio
- **Evaluation window:** last 5 minutes — `min` aggregation (most sensitive, picks worst point)
- **Notification channel:** `@slack-logistics-alerts-test` (staging/test channel)
- **Runbook:** None
- **Sentry project:** 171807
- **Alert body typo:** "has high a high error rate" (duplicate word)

**Configuration concerns:**
- `min(last_5m)` fires on a single evaluation point above threshold — far too sensitive for a scheduled low-volume job
- 5% threshold: 1 failure out of 20 starts = 5% → immediate fire
- No minimum execution count guard: 1 failure out of 1 start = 100% → trivially fires during service startup

---

## Root Cause / Signal Quality

**Signal quality: LOW — monitor configuration amplifies low-volume job noise into unactionable alerts.**

`ml_metadata_refresh_service` is a background/scheduled service that refreshes ML metadata. The `version.start` / `version.generic_failure` metric pattern follows the standard dispatcher service framework. A scheduled job running at low throughput means a small absolute number of failures creates a high ratio that immediately exceeds 5%.

The trigger/recover cycling every 5–9 minutes is consistent with: one scheduled execution fails → ratio spikes in the 5-minute window → next window has no failures → ratio drops → alert recovers.

**Why Jan 6–26 specifically?** The bounded window strongly suggests:
1. A code change deployed around Jan 6 introduced a bug, fixed/rolled back by Jan 26
2. A staging dependency (ML metadata store, feature store) was degraded during this period
3. The service was being actively exercised during this sprint with expected staging instability

**No incident was declared, no production impact occurred.** Every firing self-resolved within minutes.

---

## Code Analysis

Repository is private. Based on metric naming and dispatcher framework patterns:
- `generic_failure` is a catch-all failure counter — tells you *that* something failed but not *what*
- The Sentry link in the alert (`https://sentry.io/organizations/deliveroo/issues/?project=171807`) is the correct first stop for specific exception types and stack traces
- The Datadog log query linked in the alert is correct: `service:dispatcher-ml_metadata_refresh_service @environment:staging`

**With codebase access, investigate:**
- Where `generic_failure` is emitted — which exceptions or failure conditions increment it
- Git log for changes around 2026-01-06 (first firing) and 2026-01-26 (last firing)
- Whether retry logic exists — if absent, adding retries before emitting `generic_failure` would reduce transient noise
- Whether the service is still active or has been deprecated (7 weeks of silence)

---

## Recommendations

- [ ] **Fix steps:**
  - Review Sentry project 171807 for exception types occurring Jan 6–26 to confirm root cause. Document even if already resolved, to prevent recurrence.
  - Add retry logic if not present — transient failures should not immediately increment `generic_failure`.
  - Fix alert body typo: "has high a high error rate" → "has a high error rate"
  - Confirm with logistics-algorithms team whether this service is still active or deprecated.

- [ ] **Remove alert: No** — the signal is worth preserving (sustained ML metadata refresh failures could affect model quality). Reconfigure rather than delete.

- [ ] **Threshold change:** 5% → **20%** (or switch to absolute count: ≥5 failures in 30 minutes). The 5% ratio threshold is calibrated for high-throughput services and is far too sensitive for a low-volume scheduled job.

- [ ] **Duration change:** `min(last_5m)` → **`avg(last_30m)`** — switch aggregation from `min` to `avg` and extend window to 30 minutes. This requires the elevated error rate to be sustained rather than firing on a single bad evaluation point. Revised query: `avg(last_30m):(sum:..generic_failure / sum:..start) > 0.20`

- [ ] **Other improvements:**
  - **Add a runbook:** (1) check Sentry 171807 for exception type, (2) check application logs via the linked Datadog query, (3) verify upstream ML metadata dependency health, (4) check if any downstream consumer is blocked
  - Add `require_full_window: true` to suppress alerts during service startup or after metric gaps
  - Add a minimum `start` count guard (composite monitor) — only fire if `version.start > 5` in the window to suppress division-by-small-numbers false positives
  - Confirm `@slack-logistics-alerts-test` is the intended channel and is not treated as production on-call

---

## Impact

| Dimension | Assessment |
|---|---|
| Customer-facing impact | None — staging only |
| Data/model quality impact | Low — stale ML metadata in staging affects dev testing only |
| On-call burden | Medium-high — 32+ firings in 21 days, all self-resolving in <10 min, zero actionable incidents |
| Severity | Low — silent for 7 weeks, no production impact |
| Recurrence risk | Low if root cause was a code change since resolved |

Primary concern is **alert fatigue**: 32 firings with no runbook trains on-call engineers to dismiss this alert class, which becomes dangerous if a sustained real failure occurs in the future.
