# Game Day Scenario Ideas — Dispatcher Team

Ranked by difficulty. Ideas marked with a source incident or Confluence reference.

---

## Easy

### 1. Manual Service Scaling
- **Difficulty**: EASY
- **Description**: Simulate Hopper autoscaling hitting its max instance limit. The engineer must identify that scaling is capped and manually increase `max_count` via Hopper or AWS console.
- **Detection signal**: CPU/memory utilisation alerts; cycle interval degradation.
- **Source**: Game Day Dec 2023 (Confluence)

### 2. Bad Deploy — Missing Env Var
- **Difficulty**: EASY
- **Description**: Deploy a service version with `SIDEKIQ_LICENSE_ID` removed from the Hopper env config. Engineer detects via Sidekiq queue depth alert and Sidekiq UI showing workers failing to start.
- **Detection signal**: Sidekiq queue depth spike; no jobs processed; consumer lag grows.
- **Source**: IM-5108

---

## Medium

### 3. Redis I/O Throttling → Cycle Degradation
- **Difficulty**: MEDIUM
- **Description**: Reduce Redis instance capacity or inject artificial latency to simulate I/O burst credit exhaustion. Team must correlate Redis bandwidth metrics with cycle interval degradation.
- **Detection signal**: `Dispatcher cycle interval > 60s` monitor fires; Redis network I/O throttling alert.
- **Source**: IM-4703

### 4. Kafka Consumer Lag Injection
- **Difficulty**: MEDIUM
- **Description**: Pause or rate-limit the rider telemetry Kafka consumer in dispatcher-service. Watch stale rider location data impact dispatch quality and observe lag monitor fire.
- **Detection signal**: Consumer group lag monitor fires; stale rider location age increases.
- **Source**: Game Day Ideas (Confluence), IM-4062

### 5. SQS Queue Buildup
- **Difficulty**: MEDIUM
- **Description**: Under-provision JIT workers so SQS messages accumulate faster than they are consumed. Verify SQS queue size alert fires and team understands the autoscaling gap.
- **Detection signal**: SQS queue size alert; worker throughput drop.
- **Source**: IM-4703 repair items (LOG-12150, LOG-12182)

### 6. DynamoDB Stream Handler Lambda Failure
- **Difficulty**: MEDIUM
- **Description**: Disable or misconfigure the DynamoDB stream handler lambda. Verify that pickups and deliveries stop publishing, Loris tests fail, and the correct alerts fire.
- **Detection signal**: Lambda invocation count drops to 0; pickups/deliveries stop publishing; Loris tests fail.
- **Source**: IM-5080

### 7. Feature Flag Rollback Under Pressure
- **Difficulty**: MEDIUM
- **Description**: Activate a "broken" experiment config (e.g., bad `sticky_guid` propagation), then require the IC to identify the issue and disable it via feature flag within SLA. Tests speed of feature flag response.
- **Detection signal**: EOD consistency metric drop; experiment assignment mismatch.
- **Source**: IM-5087

---

## Hard

### 8. PG DB Outage and Restore
- **Difficulty**: HARD
- **Description**: Take the staging PostgreSQL DB down, affecting sequence IDs, cluster data, zone storage, and riders online state. Test the full restore path including data integrity checks.
- **Detection signal**: Widespread Dispatcher errors; all zone dispatch stops; DB connection failures.
- **Source**: Game Day Ideas (Confluence)

### 9. Deserialization Failure / Poison Pill Order
- **Difficulty**: HARD
- **Description**: Inject a malformed order with the `drn` field set to empty string (instead of NULL) to trigger Rust load state deserialization failure for an entire cluster. Tests edge-case handling and alerting for bad upstream data.
- **Detection signal**: Dispatcher deserialization failure rate alert; empty orders/riders returned for cluster; dispatch stops for zone group.
- **Source**: IM-3305

### 10. Full Dispatcher Cycle Stop (Multi-root Cause)
- **Difficulty**: HARD
- **Description**: Combine Redis I/O throttling + SQS queue buildup simultaneously to stop a zone's dispatch entirely. IC must isolate which layer is failing and address both root causes in sequence.
- **Detection signal**: Cycle interval > 60s; SQS queue size alert; Redis I/O alert all fire simultaneously.
- **Source**: Composite of IM-4703

---

## Bonus

### 11. Terraform Module Upgrade Gone Wrong
- **Difficulty**: BONUS
- **Description**: Simulate a broken Terraform upgrade for a lambda module (e.g., IAM role name too long, or missing permissions). Tests IaC awareness and recovery without a standard rollback path.
- **Detection signal**: IaC scanning policy violation; infrastructure deployment partially failed; lambda errors.
- **Source**: IM-5080, IM-5273

### 12. Upstream Service Disruption
- **Difficulty**: BONUS
- **Description**: Cut Rider-Domain's ability to publish rider status updates. Verify that Dispatcher correctly handles stale rider data and that the appropriate staleness alerts surface before dispatch quality degrades.
- **Detection signal**: Rider location age alerts; dispatch quality metrics drop; Kafka consumer lag (rider topic).
- **Source**: General resilience scenario; relates to IM-4062 monitoring gaps
