# Alert: ALB Error Rate — dispatcher-internal-web (Staging)

## Summary

This alert fires when the ALB HTTP 5xx error rate for `dispatcher-internal-web` in staging exceeds its threshold. It fired 10 times in a narrow 9-day window (2026-01-19 to 2026-01-28) and has not been seen since. The timing overlaps closely with IM-5080 (Dispatcher order consumption break + DynamoDB stream handler failure) and IM-5087 (EOD Ranges experiment). This alert is almost certainly a **downstream symptom of those incidents** rather than a standalone root cause.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total occurrences (last 3 months) | 10 |
| First seen | 2026-01-19 |
| Last seen | 2026-01-28 |
| Active firing window | 9 days |
| Occurrences since 2026-01-28 | 0 |
| Pattern | Burst correlated with IM-5080 / IM-5087 |

The burst-then-silence pattern strongly suggests this co-fired with known incidents rather than representing an independently recurring condition.

---

## Datadog Monitor

- **Monitor ID:** Not visible in alert metadata
- **Metric (inferred):** `aws.applicationelb.httpcode_target_5xx_count` scoped to `dispatcher-internal-web` target group in staging
- **Threshold (inferred):** >5% error rate — exact value requires Datadog access
- **Evaluation window (inferred):** ~5 minutes — can cause repeated flapping during sustained failures
- **Runbook:** None configured

---

## Root Cause / Signal Quality

**Signal quality: Low-to-medium — likely co-fires with Alert #9 for the same event.**

1. **Lagging aggregate indicator** — ALB 5xx surfaces after an application-level failure has already occurred. Root cause (bad deploy, config error, dependency outage) cannot be determined from this alert alone.
2. **Likely duplicate of Alert #9** — if `dispatcher/internal-web` service error rate monitor (Alert #9) exists, both monitors fire simultaneously for the same event, creating alert fatigue without diagnostic value.
3. **ALB vs application 5xx distinction is missing:**
   - ELB 5xx (502/503/504) = infrastructure issue (target unreachable, health check failure)
   - Target 5xx = application returned the error
   Without distinguishing these, responders cannot determine correct remediation.
4. **Staging-only, internal service** — no customer impact. Impact limited to internal workflows and release pipelines.
5. **No firing since 2026-01-28** — sustained silence after IM-5080 resolved confirms this was a symptom, not an independent recurring condition.

---

## Code Analysis

Repository is private. Inferred from incident context:
- `dispatcher-internal-web` is the internal admin/tooling web layer (not on the critical dispatch path)
- In IM-5080, `Errno::EACCES` cache permission errors caused widespread service failures — if internal-web shares the same cache layer, it would have returned 5xx for any request hitting the affected code path
- ALB health-check misconfiguration (wrong path, too-tight timeout) can cause cascade of 5xx even after app recovers

**Items to verify with codebase access:**
- ALB target group health check path, interval, and healthy/unhealthy threshold in Terraform config
- Whether `dispatcher-internal-web` shares the cache config that caused `Errno::EACCES` in IM-5080
- Whether Alert #9 (service-level error rate) already covers this failure mode (confirms duplicate hypothesis)

---

## Recommendations

- [ ] **Fix steps:**
  - Verify ALB health check configuration for `dispatcher-internal-web` target group. Recommended: 3 consecutive failures, 10-second interval.
  - Split monitor query by 5xx type: separate `httpcode_elb_5xx_count` (infrastructure) from `httpcode_target_5xx_count` (application) so responders are directed to correct remediation path.
  - Add a runbook with: (1) check recent deploys, (2) check ALB target health in AWS console, (3) check application logs for error type, (4) check for concurrent incidents on dependent services.

- [ ] **Remove alert: No — consolidate with Alert #9.**
  - ALB-level 5xx is a real signal worth tracking. However, if Alert #9 covers the same failure mode, this monitor is redundant as a notification alert.
  - Downgrade to Datadog-only (no PagerDuty) or implement a composite monitor that fires a single page. Keep as a dashboard metric.

- [ ] **Threshold change:** current unknown (likely >5%) → suggested: **>10% error rate with minimum request count of 50 in evaluation window.** Prevents firing on low-traffic staging periods where a single 5xx produces a high percentage spike.

- [ ] **Duration change:** current unknown (likely 5 min) → suggested: **10 minutes.** Reduces false positives from rolling restarts or brief health check failures during deploys.

- [ ] **Other improvements:**
  - Add a runbook (highest priority gap)
  - Correlate with Alert #9 — if both fired Jan 19–28, add composite monitor to prevent dual paging
  - Tag monitor with `env:staging` and `team:<owner>`
  - Schedule 90-day review: if still no new firings, convert to dashboard-only widget

---

## Impact

| Dimension | Assessment |
|---|---|
| Customer-facing impact | None — internal tooling only |
| Dispatch loop impact | None — internal-web not on critical path |
| Engineering/deploy impact | Moderate — if internal-web is in Loris verification path, 5xx can block releases |
| On-call toil | 10 fires in 9 days, no runbook, likely duplicate of Alert #9 |
| Severity if real | Low |
| Recurrence risk | Low — silent since IM-5080 resolved |