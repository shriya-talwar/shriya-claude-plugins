# Alert: dispatcher-lambdas-pedregal-plan-logger-dlq — Failed Messages (Staging)

## Summary

This alert fires when messages fail processing in the `pedregal-plan-logger` Lambda and are routed to its SQS Dead Letter Queue (DLQ) in staging. The Lambda logs dispatch plans — the structured output of each dispatcher optimisation cycle. **12 alert fires were recorded across just 2 days (March 10–11 2026)**, indicating a bursty failure event rather than chronic background noise. This is a **real signal** — DLQ accumulation means plan log records are being lost. No runbook exists.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total fires (last 3 months) | 12 |
| First seen | 2026-03-10 |
| Last seen | 2026-03-11 |
| Active firing window | 2 days |
| Average fires per active day | 6 |
| Pattern | Silent for weeks → burst → silent again |

The burst-then-silence pattern is characteristic of a **transient upstream failure** (bad deploy, schema change, or infrastructure breakage) rather than chronic threshold sensitivity. The alert abruptly stopping on March 11 is consistent with a revert or config fix.

---

## Datadog Monitor

- **Monitor ID:** Not visible in alert metadata
- **Trigger condition (inferred):** `sum(last_5m): aws.sqs.number_of_messages_sent{queuename:...-dlq, env:staging} > 0`
- **Threshold (inferred):** `> 0` — fires on any DLQ message
- **Evaluation window (inferred):** ~5 minutes
- **Runbook:** **None** — highest priority gap

A threshold of `> 0` explains the 12-fire burst: each Lambda retry-exhaustion cycle that routes a new batch to the DLQ re-triggers the alert within its evaluation window.

---

## Root Cause / Signal Quality

**Signal quality: REAL — DLQ alerts represent actual data loss.**

Most probable causes of March 10–11 failures:

1. **Schema / serialisation mismatch (highest probability)** — A deploy changed the message format and the Lambda's deserialiser failed on every message, exhausting retries for the entire in-flight queue. Consistent with IM-3305 (Rust deserialisation failure) and IM-5080 (broken Lambda Terraform upgrade) patterns.
2. **Downstream dependency outage** — The plan-log write target (database, S3, analytics sink) was transiently unavailable. All in-flight messages exhausted retries during the outage window.
3. **Lambda configuration breakage** — A Terraform module upgrade or IAM permission change (as in IM-5080, IM-5273) broke Lambda execution.

The abrupt stop on March 11 most strongly points to scenarios 1 or 3 — a deploy or infrastructure change on/before March 10, fixed by March 11.

---

## Code Analysis

Repository is private. Based on naming conventions and system documentation:
- Lambda defined in `dispatcher-lambdas` Terraform config, likely under `terraform/lambdas/plan-logger/`
- Standard DLQ wiring: source queue `dispatcher-lambdas-pedregal-plan-logger` → Lambda → on failure after `maxReceiveCount` retries → DLQ
- If `maxReceiveCount = 3` and a batch of 10 messages all fail, this generates 30 Lambda invocations before all 10 land in DLQ — consistent with 12 monitor fires from a modest volume of bad messages
- DLQ messages from March 10–11 may still be within retention window (typically 4–14 days) and recoverable for replay

**Items to verify:**
- `maxReceiveCount` setting on the event source mapping (if set to 1, transient errors immediately DLQ with no retry — generates false positives)
- Whether a DLQ `DestinationConfig` exists or messages are simply lost
- Hopper release history for `dispatcher-lambdas` on/before March 10

---

## Recommendations

- [ ] **Fix steps:**
  - Check Hopper release history for `dispatcher-lambdas` around March 10 — correlate with deployment
  - Check Terraform audit log for any runs touching the pedregal Lambda around that date
  - Inspect raw DLQ message bodies in AWS SQS console — will reveal whether failures are schema errors, permission errors, or dependency failures
  - If messages still within DLQ retention window: replay them after confirming the fix to recover missing plan logs

- [ ] **Remove alert: No** — DLQ alerts for plan-logging Lambdas represent genuine data loss. Silent DLQ accumulation without alerting (as seen with the DynamoDB stream handler in IM-5080) caused undetected data gaps. This alert fired on a real event and must be retained.

- [ ] **Threshold change:** Keep `> 0` as primary alert, but add a second higher-severity tier at **`> 20 messages in 30 minutes`** to distinguish transient isolated failures from sustained outages. Reduces per-fire noise without silencing the signal.

- [ ] **Duration change:** current ~5 min → suggested: **10–15 minutes with 2 consecutive breaching evaluation periods required.** Would still have caught the March 10–11 event (sustained multi-hour failure) while filtering ephemeral single-message failures from transient blips. Estimated reduction: 3–5 fewer fires per burst event.

- [ ] **Other improvements:**
  - **Add a runbook** (highest priority): (1) link to AWS SQS console for the staging DLQ, (2) steps to inspect DLQ message bodies, (3) steps to replay or purge messages, (4) escalation path if messages cannot be replayed
  - **Add DLQ depth widget** to the Plan Logging dashboard — currently likely shows plan quality metrics only; a DLQ depth time-series widget would make the dashboard actionable during investigation
  - **Review `maxReceiveCount`** — minimum recommended: 3 (prevents immediate DLQ routing on transient errors)
  - **Add companion Lambda error rate alert** — `aws.lambda.errors` on `pedregal-plan-logger` would fire before messages exhaust retries and reach DLQ, providing earlier warning

---

## Impact

| Downstream consumer | Impact of missing plan logs |
|--------------------|----------------------------|
| Dispatch plan analytics | Plan decisions for affected window not recorded; queries show gaps |
| EOD consistency tracking | Missing plan data degrades consistency signal (analogous to IM-5087 — 5pp drop went undetected for 9 days) |
| Experiment observability | Plan-level experiment assignment data missing for affected cycles; experiment analysis unreliable |
| Audit / compliance | Missing dispatch plan records may need to be flagged depending on retention requirements |

- **Staging vs production:** Staging-only event, no direct customer impact now. Same Lambda code reaching production without fixing root cause would cause production analytics data loss.
- **March 10–11 data gap:** 12 fires over 2 days could represent tens to hundreds of missing plan log records. Replay from DLQ if still within retention window.
- **Severity:** Medium (staging data loss) / High (if same issue reaches production)