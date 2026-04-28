# Dispatcher Staging Alert Audit — Summary

**Date**: 2026-03-18
**Alerts Analyzed**: 10
**Environment**: Staging
**Total fires (last 3 months)**: 315 (128 + 44 + 39 + 32 + 14 + 13 + 13 + 12 + 10 + 10)

---

## Quick Stats
- Alerts to remove/replace: 1
- Alerts needing threshold/duration changes: 7
- Alerts with missing runbooks: 8
- Alerts with actionable code fixes: 3
- Alerts that are fine as-is: 0

---

## Priority Action Items

### P1 — Real Signal, Fix Immediately (keep alert, fix underlying issue)

| Alert | Issue | Action |
|-------|-------|--------|
| DynamoDB Stream Handler Error Rate | Lambda errors stop pickup/delivery event publishing silently. Proven SEV-2 in IM-5080. No runbook. EventBridge-disabled failure mode not detected by this alert (zero invocations = no errors). | (1) Verify DLQ/DestinationConfig on event source mapping. (2) Add companion alert: invocation count drops to 0. (3) Add post-deploy smoke check after any Terraform apply touching this Lambda. (4) Write runbook referencing IM-5080. |
| Pedregal Plan Logger DLQ | 12 fires in 2 days (Mar 10–11) represent real data loss — plan log records are missing. DLQ messages may still be within retention window and replayable. No runbook. | (1) Inspect DLQ message bodies in SQS console to identify root cause (schema change, IAM, dependency). (2) Check Hopper release history around Mar 10. (3) Replay DLQ messages if still within retention. (4) Write runbook. Review maxReceiveCount setting. |
| DynamoDB GSI1 Missing Orders | Alert fires on the healthy self-healing fallback code path, not on the actual failure. If the BatchGetItem fallback itself fails, orders are silently dropped from the dispatch cycle — and there is no alert for this. | Add dispatcher.dynamodb.gsi1.fallback_main_table_failed.count metric + log monitor on "Failed to fetch missing orders from DynamoDB". This is an unmonitored silent failure mode. |

### P2 — Threshold / Duration Tweaks (alert is valid, config needs tuning)

| Alert | Current | Suggested | Reason |
|-------|---------|-----------|--------|
| Auto-Unassignment Failures | Unknown threshold, unknown evaluation window (~5 min assumed) | Raise to 3–5x observed P95 baseline; extend window to 15–30 min | 128 fires in 50 days with no linked incident = threshold is below staging noise floor. Steady near-daily pattern, not bursty. |
| Dispatch Cluster Scheduler Error Rate | >3% over last_5m (raised from 1% on Mar 13, still firing) | >10% interim threshold; extend to last_15m | Every episode self-resolves in ~5 min. Threshold raised once and alert continued; noise floor is above 3%. Errors are downstream of SQS backlogs/transient dependency failures. |
| ML Metadata Refresh Service Error Rate | min(last_5m) > 5% failure ratio | avg(last_30m) > 20%; add minimum start-count guard (>5 starts in window) | min() aggregation fires on a single bad evaluation point. 5% threshold too sensitive for a low-volume scheduled job. 1 failure/1 start = 100% ratio; trivially fires at startup. |
| DynamoDB Stream Handler Error Rate | Unknown (likely 5 min, percentage-based) | Absolute count: errors > 5 in 10 min; extend window to 10–15 min | Low invocation volume in staging makes percentage thresholds disproportionately sensitive. Terraform-apply transient errors typically self-resolve in <5 min. |
| Downstream Plan Publisher Latency | 5s threshold, unknown window | 10s for staging; 5-min sustained window | Staging runs on lower-tier infrastructure (smaller Redis/DynamoDB). 5s is routinely breached by resource constraints, not code regressions. Add companion no-emission alert. |
| ALB Error Rate — Internal Web | Unknown (inferred >5%), ~5-min window | >10% with minimum 50 requests in window; 10-min window | Fires simultaneously with Alert #9 (internal-web error rate) — likely duplicate paging for same event. Consolidate into a composite monitor. |
| Synthetic Order Plan Validator | ≥1 cluster missing | Staging: >50–80% of clusters missing, 15 min sustained | 44 fires in 2 days from a staging cluster reset that self-resolved. One-missing-cluster threshold is too sensitive for staging infrastructure churn. |

### P3 — Remove or Replace (measuring wrong thing / pure noise)

| Alert | Reason | Replacement |
|-------|--------|-------------|
| DynamoDB GSI1 Missing Orders (staging instance) | Fires on the self-healing expected code path (stacked-order delivery completion + GSI1 intentional removal + BatchGetItem fallback). 13 fires, zero actionable outcomes. Anomaly detector with count_default_zero='true' and weekly seasonality is poorly calibrated for CI-schedule synthetic traffic. | Replace with: (1) absolute threshold alert on dispatcher.dynamodb.gsi1.fallback_main_table_failed.count, (2) log monitor on "Failed to fetch missing orders from DynamoDB". Remove staging instance entirely; redesign production instance to target the actual failure mode. |

### P4 — Quick Wins (typos, missing runbooks, broken links — fix in <1 hour)

| Alert | Issue | Fix |
|-------|-------|-----|
| Dispatch Cluster Scheduler Error Rate | Typo in alert body: "has high a high error rate" | Fix to "has a high error rate" — single Terraform/Hopper string change |
| Dispatch Cluster Scheduler Error Rate | Alert body references a playbook with no link | Add: https://github.com/deliveroo/dispatcher/blob/master/PLAYBOOK.md#issues-with-10s-dispatch-cycles (URL confirmed from companion monitor 252672556) |
| ML Metadata Refresh Service Error Rate | Same typo: "has high a high error rate" | Fix to "has a high error rate" |
| ML Metadata Refresh Service Error Rate | No runbook | Add runbook: (1) check Sentry project 171807, (2) check application logs via linked Datadog query, (3) verify upstream ML metadata dependency health |
| Internal Web Error Rate | Alert message says "refer to the playbook" but no URL is embedded | Embed runbook URL in monitor message. Audit all other dispatcher monitors for same pattern. |
| ALB Error Rate — Internal Web | No runbook | Add runbook: (1) check recent deploys, (2) check ALB target health in AWS console, (3) check application logs, (4) check for concurrent incidents on dependent services |
| Auto-Unassignment Failures | No runbook — 128 fires with no guided investigation path | Write runbook: explain what auto-unassignment is, which dashboards to open (Sidekiq, DynamoDB), what a high count means operationally, mitigation steps |
| Synthetic Order Plan Validator | No runbook | Add runbook: how to identify missing clusters, how to re-seed validation data, how to verify Lambda health |
| DynamoDB Stream Handler Error Rate | No runbook | Add runbook referencing IM-5080: check Lambda invocation count, CloudWatch logs, EventBridge rule status, recent Terraform applies |
| Pedregal Plan Logger DLQ | No runbook | Add runbook: link to SQS console, steps to inspect DLQ bodies, steps to replay/purge, escalation path |

---

## Cross-cutting Themes

- **Staging is structurally under-provisioned and over-alerted.** Seven of ten alerts fire primarily because staging uses lower-tier infrastructure, synthetic test traffic (Loris/CI schedules), and more frequent Terraform churn than production. Thresholds calibrated for production are routinely breached by staging noise with no customer impact.

- **Missing runbooks are the most widespread defect.** Eight of ten alerts have no runbook. Several explicitly reference a playbook in their alert body without embedding a URL. Every alert firing without a runbook trains on-call engineers to dismiss it rather than investigate — compounding alert fatigue and increasing MTTR for real failures.

- **Alert fatigue is creating dangerous dismissal habits.** The top three noisiest alerts (Auto-Unassignment: 128 fires; Cluster Scheduler: ~39 episodes; ML Metadata: 32 fires) have collectively generated ~200 alert events with zero linked incidents. Engineers are being conditioned to ignore these alert classes — which becomes acutely dangerous if a real production-equivalent failure fires and is reflexively dismissed.

- **Silent failure modes are worse than the noisy alerts.** Two critical unmonitored gaps exist: (1) the DynamoDB stream handler stops receiving invocations entirely (EventBridge rule disabled) — the error-rate alert goes green; (2) the GSI1 BatchGetItem fallback fails — orders are silently dropped from dispatch cycles with no alert. Both are more dangerous than the 315 noisy fires that did fire.

- **Staging and production monitors share configuration that should be environment-specific.** Multiple monitors use identical thresholds and evaluation windows for both staging and production (via Terraform variable interpolation). Staging-appropriate thresholds (wider windows, higher absolute counts, lower urgency routing) should be decoupled from production-appropriate thresholds to reduce noise without compromising production coverage.

---

## Risk Summary

The two highest-impact gaps are not the noisiest alerts — they are the silent ones. The DynamoDB stream handler (14 fires, real signal) has a known failure mode where the EventBridge trigger is disabled, causing zero invocations and a false green on the error-rate alert; this exact scenario blocked OW production releases for over a day in IM-5080. The GSI1 missing orders alert is inverted — it fires on the healthy self-healing path and is completely silent when the BatchGetItem fallback fails and orders are silently dropped. Both need companion monitors before the next Terraform apply touching those resources.

The Auto-Unassignment Failures alert (128 fires, #1 noisiest) poses a secondary risk of a different kind: sustained exposure to an alert that fires 1.4 times per day with no runbook and no linked incident is actively degrading the on-call rotation's response discipline. If a real auto-unassignment outage occurs in production, it may be reflexively dismissed as staging noise.

Left unaddressed, the combination of missing runbooks, uncalibrated thresholds, and unmonitored silent failure modes is likely to extend MTTR on the next real incident by 30–60 minutes and increase the probability that a genuine failure goes undetected entirely.

---

## Alert Fatigue Score

Total fires in 3 months: **315**
Fires attributed to misconfiguration/noise: **266** (85%)
- Auto-Unassignment Failures (threshold below noise floor): 128
- Synthetic Order Plan Validator (staging infra churn): 44
- Dispatch Cluster Scheduler (threshold below noise floor): 39
- ML Metadata Refresh Service (min() aggregation + low volume): 32
- Internal Web Error Rate (transient staging event): 10
- ALB Error Rate Internal Web (co-fires with Alert #9, likely duplicate): ~13 attributable to duplication/miscalibration

Fires from real issues: **49** (15%)
- DynamoDB Stream Handler (real, IaC-correlated): 14
- DynamoDB GSI1 Missing Orders (measures wrong thing but fires real events): 13
- Downstream Plan Publisher Latency (real signal, miscalibrated threshold): 13
- Pedregal Plan Logger DLQ (real data loss event): 12

> Note: The "fires from real issues" category reflects alerts that fired on genuine system events, even where the alert configuration needs improvement. The GSI1 alert is counted here because it fires on real stacked-order activity, even though it is measuring the wrong failure mode. The noise percentage would be higher if GSI1 is reclassified as pure noise (measuring expected behavior), bringing the noise total to 279 (89%) and real-signal fires to 36 (11%).
