# RCA: Zero invocations for dispatcher-dynamodb-stream-handler lambda on staging

**Date:** 2026-03-24
**Investigator:** noisy-alert-rca skill

## Monitor Configuration

| Field | Value |
|-------|-------|
| Monitor ID | 257401786 |
| Type | query alert |
| Query | `sum(last_15m):default_zero(sum:aws.lambda.invocations{functionname:dispatcher-dynamodb-stream-handler,rooenvironment:staging}.as_count()) < 1` |
| Evaluation function | sum |
| Evaluation window | last_15m |
| Critical threshold | < 1 (fires when 0 invocations in 15 min) |
| Recovery threshold | Not set |
| Tags | env:staging, rooenvironment:staging, functionname:dispatcher-dynamodb-stream-handler, app:dispatcher, application_name:dispatcher, team:logistics-algorithms, non_urgent:true, pagerduty_schedule:ptfiq7s |

## 30-Day Alert History

| Metric | Value |
|--------|-------|
| Total alerts (est.) | ~118 incidents over 30 days (from ~236 events; 374 total events returned for service, ~63% attributed to this monitor) |
| Alerts/week | ~27.6 per week |
| Median alert duration | ~5 minutes (observed: 21, 16, 5, 5, 4, 4 min for 6 incidents on 2026-03-24) |
| Flapping events | At least 1 confirmed (ALERT 07:25Z → OK 07:29Z → ALERT 07:56Z, gap = 27 min; ALERT 07:06Z → OK 07:11Z → ALERT 07:25Z, gap = 14 min — within 15 min window) |
| Time-of-day clustering | All sampled incidents occurred between 04:56–08:00 UTC (early morning / off-peak), consistent with reduced staging DynamoDB write activity |

**Observed 2026-03-24 alert sequence (6 incidents):**

| # | Fired | Recovered | Duration |
|---|-------|-----------|----------|
| 1 | 04:56:46Z | 05:17:46Z | 21 min |
| 2 | 05:32:46Z | 05:48:46Z | 16 min |
| 3 | 06:40:46Z | 06:45:46Z | 5 min |
| 4 | 07:06:46Z | 07:11:46Z | 5 min |
| 5 | 07:25:46Z | 07:29:46Z | 4 min |
| 6 | 07:56:46Z | 08:00:46Z | 4 min |

## Metric Analysis (30 days)

**Raw data (30-day binned avg per ~1.5-day bin):**
1154, 1149, 1034, 1173, 1225, 1258, 661, 978, 233, 295, 610, 1146, 1121, 1035, 965, 921, 954, 911, 807, 537

| Metric | Value |
|--------|-------|
| Baseline (median of bin avgs) | ~972 invocations per ~1.5-day bin (~6–7 invocations per 15-min window at average activity) |
| Threshold proximity | N/A (monitor fires on absence of data — 0 invocations vs threshold of 1; off-peak raw data shows 1–4 invocations per 17-min window, meaning some 15-min windows are naturally empty) |
| Spike amplitude | N/A (inverted threshold — "less than" monitor) |
| Trend direction | **Declining** — first-third bin mean: ~1093, last-third bin mean: ~876 (-20%). Not monotonically decreasing; notable dip around 2026-03-06 to 2026-03-08 (avg ~233–295) with subsequent recovery. Overall suggests declining staging traffic over the period. |
| Volatility (CV) | **~0.57** — (max_bin 1258 − min_bin 233) / (2 × mean 908) = 1025/1816 ≈ 0.56. Exceeds 0.5 threshold. |

**Off-peak raw metric (2026-03-23 19:01–22:12 UTC, 13 points @ 17-min intervals):**
Values: 1, 4, 1, 4, 1, 4, 1, 1, 3, 1, 1, 4, 1 → avg ≈ 2.0 invocations per 17-min window.
At this rate, roughly half of all 15-min windows would have 0 invocations, explaining the monitor's firing pattern.

## Log Correlation (3 most recent firings)

| Firing timestamp | Error classification | Notable patterns |
|-----------------|---------------------|-----------------|
| 2026-03-24T07:56:46Z | No meaningful errors **during** firing | Lambda fully idle (no logs) during the 15-min gap. At recovery (08:00:54Z), INIT_START cold start with Kafka SASL auth errors (`SaslAuthenticateRequest failed: Local: Broker transport failure`, `Connection setup timed out after 146079ms in state AUTH_REQ`). Errors appeared **after** recovery, not causal. |
| 2026-03-24T07:25:46Z | No meaningful errors | Lambda idle during gap. At 07:28:00Z, INIT_START cold start with all-INFO logs. Normal startup. No errors. |
| 2026-03-24T07:06:46Z | No meaningful errors | Lambda idle during gap. At 07:10:23Z, INIT_START cold start with all-INFO logs. Normal startup. No errors. |

**Key observation:** Every firing ends with a Lambda cold start (`INIT_START`), confirming the Lambda was truly idle (no container warm). The monitor fires because AWS Lambda stops emitting invocation metrics when idle, and `default_zero()` converts the absence of data to 0, triggering the `< 1` condition. This is expected behavior on staging where DynamoDB stream writes are intermittent.

---

## Verdict

**NOISE** — 3 of 5 noise rules triggered (HIGH confidence)

| # | Rule | Triggered? | Evidence |
|---|------|-----------|----------|
| 1 | >3 alerts/week AND median duration <10 min | ✅ YES | ~27.6 alerts/week, median ~5 min |
| 2 | Metric spends >25% of time within 20% of threshold | N/A | Inverted (< threshold) monitor — not applicable |
| 3 | No new error types in logs during all 3 sampled firings | ✅ YES | All firing windows show Lambda idle (no logs); recovery shows only INFO cold starts |
| 4 | Spike amplitude <1.5× threshold AND resolves within evaluation window | N/A | Inverted monitor |
| 5 | Metric CV >0.5 | ✅ YES | CV ≈ 0.57 — high variance between peak and off-peak activity on staging |

**Real signal override check:**
- New/escalating error types during firings? **NO** — Kafka auth errors appear only *after* Lambda recovers, not causing zero invocations
- 30-day metric monotonically worsening? **NO** — declining but oscillating, with recovery after the 2026-03-06 dip
- Consistent alert durations >30 min? **NO** — median 5 min, all incidents resolve quickly
- Upstream dependency errors correlate with firings? **NO** — Kafka errors correlate with recovery (Lambda startup), not with the firing itself

**Root cause:** The `last_15m` evaluation window is shorter than the natural gap between DynamoDB stream events on staging during off-peak hours. The Lambda correctly receives no invocations during these quiet periods — this is expected staging behavior, not an outage.

---

## Recommended Terraform Changes

**Primary recommendation — extend evaluation window (addresses rules 1, 5):**

This is a custom "zero invocations" monitor (not a standard error-rate or latency monitor). The fix is to widen the evaluation window from `last_15m` to `last_1h` so that brief quiet periods don't trigger alerts. Even at off-peak rates of ~2 invocations per 17 minutes, a 1-hour window would almost always capture at least 1 invocation.

> **Note:** If this monitor uses a Terraform module variable, look for `zero_invocations_window` or similar. If it's a raw `resource "datadog_monitor"` block, edit the query string directly.

| Variable/Field | Current Value | Proposed Value | File |
|---------------|---------------|----------------|------|
| Evaluation window in query | `last_15m` | `last_1h` | TBD in Phase 4 (app.tf or custom monitor .tf) |

**Secondary recommendation — re-evaluate staging necessity:**
Given this is a staging environment with inherently low and intermittent traffic, consider whether this monitor should be entirely disabled on staging (or use a much longer window). Staging is not production — brief Lambda idle periods are expected and do not represent operational risk.

**If Kafka auth errors are a concern (separate issue):**
The `Connection setup timed out in state AUTH_REQ (after 146079ms)` error on Kafka suggests a separate connectivity issue worth investigating. This appears to be a known intermittent issue on staging (`franz-global-stg-0` Kafka cluster), not related to the zero-invocations alerts.
