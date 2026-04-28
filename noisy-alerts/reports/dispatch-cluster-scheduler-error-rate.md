# Alert: dispatcher/dispatch_cluster_scheduler — High Error Rate (Staging)

## Summary

Monitor ID 180744168 tracks the ratio of failed `run_every` executions to started executions for `dispatch_cluster_scheduler` in staging. It has been firing repeatedly since at least **2026-03-05** — approximately 39 distinct firing episodes, each self-resolving within ~5 minutes, with no human action documented. The threshold was already raised from 0.01 → 0.03 on 2026-03-13 but the alert continued firing. The alert body contains a **typo** ("high a high error rate") and **references a playbook with no link** — two quick fixes that should be done immediately regardless of threshold decisions.

---

## Firing Frequency

| Period | Behaviour | Threshold |
|---|---|---|
| 2026-03-05 (earliest observed) | Multiple trigger/recover cycles per day | 0.01 (1%) |
| 2026-03-09 to 2026-03-13 | Continued heavy daily firing | 0.01 (1%) |
| 2026-03-13 15:17 UTC | Threshold raised 0.01 → 0.03 via Terraform/Hopper | change event |
| 2026-03-13 to 2026-03-16 | Continued firing, less frequently | 0.03 (3%) |
| 2026-03-16 02:35 UTC | Last observed recovery event | 0.03 (3%) |

- Total Datadog events in 90-day window: **~120** (triggered + recovered)
- Distinct trigger episodes: **~39**
- Every episode self-resolves in ~5 minutes with no human action

---

## Datadog Monitor

- **Monitor ID:** 180744168
- **Monitor URL:** https://app.datadoghq.com/monitors/180744168
- **Tags:** `service:dispatcher/dispatch_cluster_scheduler`, `env:staging`, `app:dispatcher`, `team:logistics-algorithms`
- **Managed by:** Terraform via Hopper (`origin_client: terraform-provider-datadog`)
- **Notification target:** `@slack-logistics-alerts-test` (test channel only — not production on-call)

**Monitor query (current, post-2026-03-13):**
```
sum(last_5m):(
  sum:dispatcher_dispatch_cluster_scheduler.cluster_scheduler.run_every.error{env:staging}
  /
  sum:dispatcher_dispatch_cluster_scheduler.cluster_scheduler.run_every.started{env:staging}
) > 0.03
```

**Thresholds:** Critical: `> 0.03` (previously `> 0.01`) | Recovery: `0.003` (previously `0.001`)

**Related monitors:**
- 173549290: ECS Service Crashing (staging)
- 173549298: ECS Service Out Of Memory (staging)
- 238658706: SQS `dispatch-cluster-jobs` queue growing (staging)
- 252672556: Unusually low number of clusters processed (staging) — anomaly-based, has proper PLAYBOOK.md link

---

## Root Cause / Signal Quality

**Signal quality: LOW — threshold is below the natural noise floor of staging.**

Every triggered event self-recovers within ~5 minutes, indicating **transient error spikes** rather than sustained degradation. The threshold has been raised once and the alert continues to fire — a strong signal that further raising is needed.

A related SQS event (monitor 238658706, 2026-02-11) shows the `dispatch-cluster-jobs` queue growing on staging at 61 messages/minute at peak. The `run_every.error` spikes may be downstream effects of queue backlogs or transient dependency failures (Redis/DynamoDB) rather than a code bug in the scheduler itself.

An S3 configuration sidecar latency event (2026-01-26) also affected this service, indicating sensitivity to platform-level staging disturbances.

---

## Code Analysis

Repository is private. From Datadog event payloads:

**Metrics emitted:**
- `dispatcher_dispatch_cluster_scheduler.cluster_scheduler.run_every.error` — incremented on failed scheduling cycle
- `dispatcher_dispatch_cluster_scheduler.cluster_scheduler.run_every.started` — incremented at cycle start
- `dispatcher_dispatch_cluster_scheduler.cluster_scheduler.clusters_processed` — used by companion anomaly monitor (252672556)

**Playbook:** Monitor body references a playbook but provides no link. Correct URL (confirmed from companion monitor 252672556):
`https://github.com/deliveroo/dispatcher/blob/master/PLAYBOOK.md`
Relevant section: `#issues-with-10s-dispatch-cycles`

---

## Recommendations

- [ ] **Fix steps:**
  - Check Sentry project 171807 (`https://sentry.io/organizations/deliveroo/issues/?project=171807`) for exception traces at timestamps when the monitor fired — identify what exception class is raised in `run_every`
  - Correlate `run_every.error` timestamps against SQS queue growth events (monitor 238658706) to determine if errors are caused by downstream worker saturation
  - If errors are expected in staging (missing test data, absent dependencies), add `rescue`/retry for known transient failure modes in the `run_every` implementation

- [ ] **Remove alert: No** — underlying signal is real. Redesign rather than delete.

- [ ] **Threshold change:** `0.03` → **`0.10` (10%) as interim** while root cause is investigated. The natural staging noise floor is above 3%. Alternatively: warn at 5%, critical at 20%.

- [ ] **Duration change:** `last_5m` → **`last_15m`.** A 5-minute window catches single-cycle transient failures with no operational impact. 15 minutes ensures only sustained degradation alerts.

- [ ] **Other improvements:**
  - **Fix typo in alert body (immediate):** "has high a high error rate" → "has a high error rate"
  - **Add playbook link (immediate):** `https://github.com/deliveroo/dispatcher/blob/master/PLAYBOOK.md` — the link exists (confirmed via monitor 252672556) but is missing from this monitor's message
  - Add `require_full_window: true` to avoid triggering on sparse data at startup
  - Move notification from `@slack-logistics-alerts-test` to real on-call channel, or explicitly document this is test-only
  - Add monitor description explaining what `run_every` does and the expected baseline error rate in staging
  - Cross-link with monitor 252672556 (unusually low clusters processed) in the message body

---

## Impact

| Dimension | Assessment |
|---|---|
| Customer-facing | No — staging only |
| Data loss risk | Low — errors are transient and self-resolving |
| Operational impact | High alert fatigue — 39+ episodes with zero human actions documented |
| Severity | Low operational, Medium maintenance priority |
| On-call training effect | Engineers are being trained to ignore this alert class — dangerous if a real sustained failure occurs |

**Urgency:** The playbook link fix and typo are a quick Terraform update and should be done immediately. Threshold/duration tuning should follow once the Sentry root cause is identified.