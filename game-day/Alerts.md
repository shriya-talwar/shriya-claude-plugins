# Top Alerts Worth Replaying — Dispatcher Game Day

Monitors identified from incident post-mortems and repair items as highest-value signals to exercise during game day.

---

## Alert List

### 1. Dispatcher Cycle Interval > 60s
- **Source**: IM-4703 (core signal)
- **Status**: Exists — missing granular thresholds for 10s cycle regime
- **Why it matters**: Primary symptom of Redis throttling or service overload. Cycle times exceeding 60s indicate dispatch is functionally stopped.
- **Dashboard**: Dispatch Monitor (per-zone)
- **Game day scenario**: Scenario 1 (Redis I/O throttling)

### 2. Redis Network I/O Throttling
- **Source**: NEW — repair item LOG-12156 (IM-4703)
- **Status**: Did not exist before IM-4703; key leading indicator
- **Why it matters**: Redis I/O burst credit exhaustion precedes cycle time degradation by several minutes. Catching this early allows pre-emptive scaling.
- **Dashboard**: Dispatcher Service dashboard
- **Game day scenario**: Scenario 1

### 3. SQS Queue Size Buildup
- **Source**: NEW — repair items LOG-12150, LOG-12182 (IM-4703)
- **Status**: No alert existed; SQS autoscaling by queue size was a key repair item
- **Why it matters**: SQS messages accumulated faster than workers could process them during IM-4703. Queue depth is an independent signal from CPU-based autoscaling.
- **Dashboard**: Dispatcher Service dashboard
- **Game day scenario**: Scenario 1 / Scenario 3

### 4. Kafka Consumer Group Lag (rm-migration)
- **Source**: NEW — repair item from IM-4062
- **Status**: Orderweb/Loris consumer lag was completely unmonitored
- **Why it matters**: 30-hour detection gap in IM-4062 was directly caused by absence of this alert. Lag spike = duplicate processing or stale data.
- **Dashboard**: Kafka consumer dashboard
- **Game day scenario**: Scenario 2

### 5. Loris Test Pass Rate
- **Source**: IM-4062, IM-5080 (implicit)
- **Status**: Loris failures are the canonical signal that staging dispatch is broken
- **Why it matters**: Multiple incidents first surfaced via Loris failures. A Loris pass-rate drop is the earliest indicator of dispatch regression in staging.
- **Dashboard**: Loris test results dashboard
- **Game day scenario**: Scenario 2, Scenario 5

### 6. DynamoDB Stream Handler Health
- **Source**: IM-5080
- **Status**: Terraform module upgrades can silently break lambda publishing
- **Why it matters**: When the stream handler lambda fails, pickups/deliveries stop publishing entirely — no error is surfaced without explicit monitoring. Needs lambda error rate + invocation drop alerts.
- **Dashboard**: Dispatcher DynamoDB dashboard
- **Game day scenario**: Scenario 5

### 7. Dispatcher Deserialization Failure Rate
- **Source**: NEW — repair item from IM-3305
- **Status**: Rust load state bad-data handling was not monitored
- **Why it matters**: A single malformed order field stopped dispatch for 35 zones for 30 minutes. Deserialization failures should alert before an entire cluster stops dispatching.
- **Dashboard**: Dispatcher Service dashboard
- **Game day scenario**: Ideas.md #9 (Poison Pill Order)

### 8. Sidekiq Queue Disabled / Queue Size Spike
- **Source**: IM-5108
- **Status**: Queues were silently disabled; no alert fired
- **Why it matters**: Missing `SIDEKIQ_LICENSE_ID` disabled two queues with no notification. Queue depth + processed job rate together indicate unhealthy worker state.
- **Dashboard**: Sidekiq dashboard
- **Game day scenario**: Scenario 4 (Bad Deploy)

### 9. EOD Consistency / Experiment Assignment Integrity
- **Source**: IM-5087
- **Status**: Degraded metric took 9 days to surface
- **Why it matters**: A 5pp drop in EOD consistency over 9 days and 55k orders went undetected. Near-real-time consistency checks would have caught the `sticky_guid` propagation failure on day 1.
- **Dashboard**: EOD metrics dashboard
- **Game day scenario**: Ideas.md #7 (Feature Flag Rollback)

### 10. Dispatcher Service Auto-scaling (CPU vs I/O)
- **Source**: IM-4703
- **Status**: Workers scaled only on CPU; I/O throttling was the actual constraint
- **Why it matters**: CPU-based autoscaling gave a false sense of capacity. A composite scaling metric combining CPU + network I/O + SQS queue depth is needed to correctly represent load.
- **Dashboard**: Dispatcher Service dashboard
- **Game day scenario**: Scenario 1, Scenario 3

---

## Key Dashboards

| Dashboard | URL |
|-----------|-----|
| Dispatcher Service | https://app.datadoghq.com/dashboard/hkc-jd4-e6a/logistics-dispatcher-service |
| Plan Logging | https://app.datadoghq.com/dashboard/vh5-pa9-cbj/dispatcher-plan-logging |
| DynamoDB | https://app.datadoghq.com/dashboard/sey-fje-878/dispatcher-dynamodb |
| Dispatch Monitor (per zone) | https://app.datadoghq.com/dashboard/tyq-p35-v4i/logistics-dispatch-monitor |
