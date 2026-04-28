# Alert: dispatcher-dynamodb-stream-handler Lambda — High Error Rate (Staging)

## Summary

This alert fires when the `dispatcher-dynamodb-stream-handler` Lambda in staging exceeds its error rate threshold. The Lambda consumes DynamoDB stream events to publish pickup and delivery events downstream; failures mean those events go unpublished — silently breaking Loris tests and blocking OW production releases (as demonstrated in IM-5080, SEV-2). It has fired **14 times** in the last 3 months. No runbook exists. This is a **real signal** that must be retained, but the threshold and duration need tuning to reduce false positives from staging infrastructure churn.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total fires (last 3 months) | 14 |
| First seen | 2026-01-07 |
| Last seen | 2026-03-16 |
| Rate | ~1 fire/week |
| Pattern | Intermittent — correlates with Terraform/IaC churn |

Several firings likely correlate with:
- **IM-5080 (Jan 2026):** Terraform Lambda upgrade partially failed, silently stopping pickup/delivery event publishing
- **IM-5273:** Failed Terraform run for dispatcher infrastructure
- Staging IaC churn — staging receives more frequent deploys and config changes than production

---

## Datadog Monitor

- **Monitor ID:** 51348969
- **Threshold:** Unknown — requires direct Datadog access
- **Evaluation window:** Unknown — likely 5 minutes
- **Query (inferred):** `aws.lambda.errors{functionname:dispatcher-dynamodb-stream-handler,env:staging}.as_rate() / aws.lambda.invocations{...}.as_rate()`
- **Lambda dashboard:** https://app.datadoghq.com/dashboard/4e3-6ai-bjk
- **Hopper:** https://hopper-staging.deliveroo.net/lambdas/dispatcher-dynamodb-stream-handler
- **DynamoDB dashboard:** https://app.datadoghq.com/dashboard/sey-fje-878/dispatcher-dynamodb
- **Runbook:** **None** — highest priority gap

---

## Root Cause / Signal Quality

**Signal quality: REAL but miscalibrated for staging.**

The failure mode is proven: IM-5080 (SEV-2) showed a partially-failed Terraform Lambda upgrade left pickups/deliveries completely unpublished — Loris tests failed and OW production releases were blocked for over a day.

However, staging inflates the false positive rate via:
1. **Terraform/IaC churn** — Lambda configs are frequently modified. Errors during Terraform applies can briefly spike error rate before the Lambda stabilises.
2. **EventBridge rule instability** — The EventBridge trigger rule can be inadvertently disabled during infra runs, causing invocations to drop to 0. **This failure mode is NOT caught by an error-rate alert** (no invocations = no errors). A companion invocation count alert is critical.
3. **Low invocation volume in staging** — A small absolute error count (e.g., 2 errors on 15 invocations) produces a disproportionately high percentage, making percentage-based thresholds over-sensitive.

---

## Code Analysis

Repository is private. From post-mortem analysis:
- `aws.lambda.errors` and `aws.lambda.invocations` are CloudWatch metrics — no custom instrumentation needed
- **IM-5080 failure mode:** Terraform upgrade partially failed, Lambda stopped publishing pickup/delivery events silently. The error rate alert is necessary to detect this but insufficient alone.
- **EventBridge-disabled failure mode (game-day Scenario 5):** Lambda stops being invoked entirely — error-rate alert goes green (silent failure). Companion invocation count alert essential.
- **DLQ/retry config:** If no DLQ is configured on the DynamoDB event source mapping, persistent errors will block the stream shard and cause lag on pickup/delivery state changes.

**Items to verify with codebase/Terraform access:**
- DLQ or `DestinationConfig` on-failure configuration for the event source mapping
- EventBridge rule configuration and whether it can be accidentally disabled
- `maxReceiveCount` on SQS/stream event source mapping

---

## Recommendations

- [ ] **Fix steps:**
  - Verify DLQ or `DestinationConfig` is configured for the Lambda's DynamoDB event source mapping. If not, add one to prevent stream shard blocking.
  - Add a post-deploy smoke check (synthetic invocation or Loris test gate) after any Terraform apply touching this Lambda or its event source mapping.
  - Correlate the 14 historical firings against Terraform/Hopper change history for staging — if they align, the fix is upstream (better Terraform verification), not a threshold tweak.

- [ ] **Remove alert: No** — The failure mode (Lambda errors → pickups/deliveries unpublished → Loris failure → OW release blocked) is real and was demonstrated in IM-5080.

- [ ] **Threshold change:** Switch from percentage-based to **absolute count: `errors > 5 in 10 minutes`.** In staging with low invocation volume, percentage thresholds are disproportionately sensitive. If percentage must be retained, raise to `>10%` over 15 minutes.

- [ ] **Duration change:** current unknown (likely 5 min) → **extend to 10–15 minutes.** Transient Terraform-apply errors typically self-resolve within 5 minutes; a longer window filters these while still catching sustained failures.

- [ ] **Other improvements:**
  - **Add a runbook (highest priority):** (1) Check Lambda invocation count on DynamoDB dashboard, (2) Check CloudWatch Lambda logs for error messages, (3) Check EventBridge rule enabled/disabled status, (4) Check recent Terraform applies / Hopper deploys. Reference: IM-5080 post-mortem.
  - **Add companion alert: invocation count drops to 0** — covers the EventBridge-disabled failure mode. Suggested: `aws.lambda.invocations{functionname:dispatcher-dynamodb-stream-handler,env:staging} < 1` over 10 minutes.
  - **Improve monitor description** — add one-line explanation that this Lambda publishes pickup/delivery events and failures silently break Loris tests and block OW releases.
  - Lambda dashboard link in alert message is good — keep it.

---

## Impact

| Dimension | Assessment |
|---|---|
| Severity if real | High (SEV-2 equivalent — demonstrated in IM-5080) |
| Customer-facing | Indirect in staging; direct in production (orders not dispatched) |
| Data integrity risk | Yes — stream events failing without DLQ are lost; pickup/delivery state unpublished |
| Release pipeline impact | Yes — Loris test failures block OW production releases (demonstrated in IM-5080) |
| Recurrence risk | Medium — Terraform/IaC churn in staging is ongoing |

In production the same failure would stop dispatch event propagation — high-severity customer impact. No runbook means MTTR is longer than necessary and unfamiliar engineers have no documented investigation path.