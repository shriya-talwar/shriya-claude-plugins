# Game Day Scenario Playbook — Step-by-Step Instructions

Five scenarios with inject, detect, and mitigate steps for the Game Master and participants.

---

## Scenario 1: Dispatcher Cycle Interval Degradation
**Based on**: IM-4703
**Difficulty**: MEDIUM
**Estimated time**: 30 minutes

### Setup (T-1 day, Game Master only)
- In staging, confirm the Shorter Cycles feature flag is available in Confettura.
- Verify the staging Redis instance is at a lower tier (r4.xlarge or equivalent) — do not pre-upgrade it.
- Confirm the `Dispatcher cycle interval > 60s` monitor is active for the staging environment.

### Inject (Game Master, at T+0:15)
1. Use Hopper/Confettura to activate `shorter_cycle_interval = 10` (10-second intervals) in staging without a corresponding Redis upgrade.
2. Alternatively, use `saiyan-cli` to throttle Redis network bandwidth to simulate I/O burst credit exhaustion.
3. Start the Dispatcher Simulator to generate realistic order volume.

### Expected Alert
- `Dispatcher cycle interval > 60s` monitor fires within 5–10 minutes.
- Redis Network I/O Throttling alert fires (if repair item LOG-12156 has been implemented).
- SQS queue size begins climbing.

### Expected Investigation Path
1. IC checks Dispatch Monitor dashboard → `cycle_time` metric per zone shows degradation.
2. Responder checks Dispatcher Service dashboard → Redis bandwidth metrics show I/O throttling.
3. Responder checks SQS queue depth → messages accumulating.
4. IC correlates cycle degradation onset with `shorter_cycle_interval` config change timestamp.

### Mitigation
- Option A: Revert `shorter_cycle_interval` config in Confettura back to 30s.
- Option B: Scale Redis instance up in AWS (r5.2xlarge or higher) via Hopper/AWS console.
- Verify cycle times return to baseline on Dispatch Monitor dashboard.

### Reference
- IM-4703 post-mortem
- Shorter Cycle Runbook (Confluence)
- Alerts.md items 1, 2, 3, 10

---

## Scenario 2: Kafka Consumer Lag — Rider Telemetry
**Based on**: Game Day Ideas (Confluence), IM-4062
**Difficulty**: MEDIUM
**Estimated time**: 30 minutes

### Setup (T-1 day, Game Master only)
- Confirm `rm-migration` consumer group lag monitor is active in staging.
- Identify the rider telemetry Kafka consumer in dispatcher-service (consumer group name).
- Confirm Kafka admin access via `saiyan-cli` or Kafka admin UI.

### Inject (Game Master, at T+0:45)
1. Pause the rider telemetry Kafka consumer group via Kafka admin CLI:
   ```
   kafka-consumer-groups.sh --bootstrap-server <broker> \
     --group <rider-telemetry-consumer-group> --reset-offsets --to-current --execute
   ```
   Then set consumer concurrency to 0 to stop consumption.
2. Alternatively, rate-limit the consumer to 1 message per 60 seconds.

### Expected Alert
- Kafka consumer group lag monitor fires within 5 minutes.
- Rider location timestamps become stale (age > threshold).
- Dispatch plan quality metrics may degrade.

### Expected Investigation Path
1. IC checks Kafka consumer dashboard → `rm-migration` or rider telemetry consumer lag climbing.
2. Responder checks rider location age metric → timestamps are stale.
3. Responder checks Dispatcher plan quality metrics → dispatch plans degrading.
4. IC identifies consumer group is paused via Kafka admin.

### Mitigation
- Resume consumer group via Kafka admin.
- Verify consumer lag drains within 2–3 minutes.
- Confirm rider location timestamps return to fresh state.

### Reference
- Game Day Ideas Confluence page
- IM-4062 post-mortem
- Alerts.md item 4

---

## Scenario 3: Service Overload / Manual Scaling
**Based on**: Game Day Dec 2023 (Confluence)
**Difficulty**: EASY
**Estimated time**: 30 minutes

### Setup (T-1 day, Game Master only)
- In Hopper staging, cap `dispatcher-service` max instance count to 1.
- Do not activate the cap until the scenario starts.
- Confirm synthetic load generation via Dispatcher Simulator is available.

### Inject (Game Master, at T+1:30)
1. Use Hopper to set `max_count = 1` for `dispatcher-service` in staging.
2. Run the Dispatcher Simulator to generate a sustained order load (aim for 2× normal volume).

### Expected Alert
- CPU/memory utilisation alerts fire as the single instance is saturated.
- Cycle interval degradation alert fires.
- SQS queue depth rises as worker capacity is exhausted.

### Expected Investigation Path
1. IC checks Dispatcher Service dashboard → CPU/memory at 100% on single instance.
2. Responder checks Hopper → `max_count = 1` is visible as the constraint.
3. IC decides to manually scale: increase `max_count` to normal value (e.g., 10).
4. Verify autoscaling resumes and CPU drops.

### Mitigation
- Use Hopper to increase `max_count` for `dispatcher-service` in staging.
- Verify new instances spin up and autoscaling behaviour resumes.
- Confirm cycle intervals return to baseline.

### Reference
- Game Day 01/12/2023 Confluence page
- Dispatcher Oncall Readiness Guide (Overload section)
- Alerts.md items 3, 10

---

## Scenario 4: Bad Deploy — Missing Env Var
**Based on**: IM-5108
**Difficulty**: EASY
**Estimated time**: 30 minutes

### Setup (T-1 day, Game Master only)
- In Hopper staging config for `rider-domain` (or `dispatcher-service`), create a release with `SIDEKIQ_LICENSE_ID` removed from the environment variables.
- Save the config but do not deploy until the scenario starts.
- Confirm Sidekiq queue depth monitor is active for staging.

### Inject (Game Master, at T+2:00)
1. Deploy the pre-staged release (missing `SIDEKIQ_LICENSE_ID`) via Hopper to staging.
2. Wait for Sidekiq workers to attempt to start and fail.

### Expected Alert
- Sidekiq queue depth spike (jobs queueing, not being processed).
- No Sidekiq jobs processed — worker count drops to 0.
- Consumer lag may grow if delivery events go unprocessed.

### Expected Investigation Path
1. IC checks Sidekiq dashboard → workers failing to start; queues disabled.
2. Responder checks Hopper recent releases → identifies the deploy that just happened.
3. Responder checks Hopper env config for the deployed service → `SIDEKIQ_LICENSE_ID` is missing.
4. IC decides: rollback release OR add missing env var and re-release.

### Mitigation
- Option A: Roll back to the previous working release in Hopper.
- Option B: Add `SIDEKIQ_LICENSE_ID` to the env config in Hopper → create new release → deploy.
- Verify Sidekiq workers start successfully and queue depth drains.

### Reference
- IM-5108 post-mortem
- Alerts.md item 8

---

## Scenario 5: DynamoDB Stream Handler Failure
**Based on**: IM-5080
**Difficulty**: MEDIUM
**Estimated time**: 20 minutes

### Setup (T-1 day, Game Master only)
- Identify the EventBridge rule for the `dispatcher-dynamodb-stream-handler` lambda in the staging AWS account.
- Confirm lambda invocation count monitor and Loris test monitors are active.
- Do not disable the EventBridge rule until the scenario starts.

### Inject (Game Master, at T+2:30)
1. Via AWS console or CLI, disable the EventBridge rule that triggers the DynamoDB stream handler lambda:
   ```
   aws events disable-rule --name <dispatcher-dynamodb-stream-handler-rule> \
     --region <region>
   ```
2. Wait 2–3 minutes for Loris tests to start failing.

### Expected Alert
- Lambda invocation count drops to 0 (CloudWatch / Datadog alert).
- Pickups and deliveries stop publishing.
- Loris test pass rate drops.

### Expected Investigation Path
1. IC checks Dispatcher DynamoDB dashboard → lambda invocation metrics show 0 invocations.
2. Responder checks CloudWatch lambda logs → no recent log entries (lambda not being triggered).
3. Responder checks EventBridge → rule is disabled.
4. IC identifies this matches the IM-5080 pattern and re-enables the trigger.

### Mitigation
- Re-enable the EventBridge rule via AWS console or CLI:
  ```
  aws events enable-rule --name <dispatcher-dynamodb-stream-handler-rule> \
    --region <region>
  ```
- Verify lambda invocations resume on the DynamoDB dashboard.
- Confirm pickups/deliveries resume publishing and Loris tests pass.

### Reference
- IM-5080 post-mortem
- `dispatcher-dynamodb-stream-handler` repository
- Alerts.md item 6
