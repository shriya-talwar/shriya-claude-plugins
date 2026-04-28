# Slack Update — Load State Spike Investigation

> **Channel:** #dispatcher-alerts-production
> **Author:** Shriya Talwar
> **Status:** Investigation complete — no active incident, no deploy correlation

---

:mag: *Load state spike investigation — March 25 & March 31*

We investigated two load state spikes visible on the Delivery OpEx dashboard (`6az-ts3-pq5`):

*Metric:* `dispatch.cycle.timings{section:load_state}` on `dispatch_cluster_worker`

*Findings:*

:one: *March 25 spike* — single bucket, peak ordering hours (17:43 UTC), max `6,140ms` vs ~3,000ms normal peak. No code deploy found before the spike. Pattern consistent with *DynamoDB throttling under high load*. Self-resolved within one cycle window.

:two: *March 31 spike* — multi-day sustained elevation (March 29 evening → March 31 morning), max `5,625ms` at off-peak hours. No hopper/dispatcher release predates onset. Pattern suggests an *infra-level DynamoDB event* (partition rebalance or capacity change) rather than code.

*Key question answered — is load state capped?*
:x: *No explicit cap exists.* The 60-second `MAX_DISPATCHER_TIMEOUT` only applies to the solver, not load_state. DynamoDB retries (5×, 3s each) provide implicit bounds but are not tuned for cycle SLAs.

*Recommended next steps:*
• Add a `tokio::time::timeout` around `DispatchState::fetch()` (suggest 10–15s)
• Check DynamoDB CloudWatch for throttled requests on March 25 & March 29–31
• Reduce `AWS_DYNAMODB_RETRY_LIMIT` from 5→2 to fail fast and skip rather than block
• Reduce street routing service timeout from 240s → 5–10s (currently a very high implicit cap)

:link: Full notes: `spike-investigation/investigation-notes.md`
