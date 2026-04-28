# Investigation Notes: Load State Spikes in Cycle Runtime

**Reporter:** Shriya Talwar
**Date opened:** 2026-04-15
**Dashboard:** [6az-ts3-pq5 — Delivery Operational Excellence](https://app.datadoghq.com/dashboard/6az-ts3-pq5)
**Tile:** 7012768068410690
**Spike dates:** March 25 and March 31

---

## Phase 2: Dashboard & Metric Identification ✅

- Dashboard: **Delivery Operational Excellence** (`6az-ts3-pq5`)
- Metric: `max:dispatch.cycle.timings{tracker:cycle, env:production, service:dispatch_cluster_worker} by {section}`
- The `section=load_state` tag captures the sub-phase time within the full dispatch cycle
- Data source: `dispatch_cluster_worker` ECS service (production, 5120 millicores / 12 GB RAM)
- Related ML metric also on dashboard: `avg:logistics.argo_pipeline_metrics.training_rmse{model_name:dispatcher_load_time}`

---

## Phase 3: Spike Windows ✅

### March 25 spike

| UTC window              | load_state max (ms) | load_state avg (ms) |
|-------------------------|---------------------|---------------------|
| 05:46 – 11:45           | 1,640               | 625                 |
| 11:45 – 17:43           | 2,919               | 1,389               |
| **17:43 – 23:42**       | **6,140** ← PEAK    | **2,789**           |
| 23:42 – next day        | 1,263               | 350                 |

- Single-bucket spike during **peak evening ordering hours** (17:43 UTC = busiest ordering window for most EU markets)
- Max 6,140ms vs typical daytime peak of ~3,000ms — **~2× elevated**
- Returned to normal by the next measurement window

### March 31 spike

| UTC window              | load_state max (ms) | load_state avg (ms) |
|-------------------------|---------------------|---------------------|
| March 29 17:55          | 5,194               | 1,835               |
| March 29 23:54          | 5,051               | 764                 |
| March 30 05:52          | 5,265               | 1,264               |
| **March 31 05:46**      | **5,625** ← PEAK    | **1,091**           |
| March 31 11:45          | 2,619               | 1,313               |

- **Different pattern**: sustained multi-day elevation starting March 29 evening through March 31 morning
- Not a single-bucket spike — elevated across 4 consecutive measurement windows
- Peak 5,625ms at off-peak hours (05:46 UTC) — suggests infra-level issue, not pure load-driven

### Comparison

- Both spikes exceed ~5,000ms maximum
- March 25 = brief, load-driven (peak hours), one bucket
- March 31 = sustained, off-peak, multi-day — different root cause suspected

---

## Phase 4: Hopper Release Correlation ✅

### Hopper PRs around March 25 (March 23–27)
- **None found** — no hopper releases merged in this window

### Hopper PRs around March 31 (March 29–April 2)
- PR #3689 `RL-3001: Add DOCKERHUB_IMAGE_BYPASS_APPS hopper variable` — merged **March 31 08:32 UTC**
  - Merged ~2h45m AFTER the peak 05:46 spike — **not causal**
- PR #3688 `RL-3001: Block non-allowed image registries in ECS task definitions` — merged April 1
- PRs #3693, #3691 — merged April 1-2, unrelated to dispatcher data path

### Dispatcher PRs around March 25 (March 23–27)
- PR #5505 `Update roo-service version for synthetic-orders to 3.17.1` — merged March 25 10:25 UTC
  - Infrastructure-only (synthetic-orders Terraform), no dispatcher code change
- PR #5592 `LOG-12561: Exclude Potential actions from deferral scoring` — merged March 25 **19:17 UTC**
  - Merged **after** the spike peak (17:43 UTC), solver/scoring logic only, no DynamoDB path

### Dispatcher PRs around March 31 (March 29–April 2)
- PR #5570 `LOG-12502: Store start_dispatch_time and delay dispatch via gsi2_sk` — merged March 30 08:52 UTC
  - Adds DynamoDB GSI2_SK writes — but merged **after** March 29 evening degradation onset
- PR #5601 `[LOG-12543] Deserialize ML coefficients in Rust Frank solver` — March 30
- No PR clearly predates the March 29 evening onset of the sustained degradation

**Conclusion:** Neither spike correlates cleanly with a code deployment event.

---

## Phase 5: Code Investigation — Load State Cap ✅

### Answer: load_state is NOT explicitly capped

The dispatch cycle execution flow (in `dispatcher/src/cgo/lib.rs`):

```rust
// Step 1: load_state — NO timeout wrapper
let state = TOKIO_RUNTIME.block_on(async {
    context
        .async_time("cycle", "load_state", || DispatchState::fetch(&context))
        .attach(&traces_ctx)
        .await
})?;

// Step 2: solver/planner — HAS a 60s cap
let solver_result = TOKIO_RUNTIME.block_on(async {
    let max_interval = Duration::from_secs(MAX_DISPATCHER_TIMEOUT);  // = 60s
    tokio::time::timeout(max_interval, tokio::spawn(call_solver_future)).await
    ...
})?;
```

`DispatchState::fetch()` (`dispatcher/src/dispatch_state.rs`) executes these sub-steps sequentially:
1. `fetch_riders_and_orders` — DynamoDB batch reads (sharded)
2. `rider_locations_rust` — rider GPS location fetch
3. `retrieve_previous_plan_skeleton` — Redis read
4. `street_routes_rust` — street routing service

None of these sub-steps have a timeout wrapper at the `load_state` level.

### Implicit timeout bounds (from `dispatcher/src/config.rs`)

| Component | Env var | Default | Retries |
|-----------|---------|---------|---------|
| DynamoDB read | `AWS_DYNAMODB_HTTP_READ_TIMEOUT` | **3s** | `AWS_DYNAMODB_RETRY_LIMIT` = **5** |
| DynamoDB connect | `AWS_DYNAMODB_HTTP_OPEN_TIMEOUT` | 2s | — |
| DynamoDB idle | `AWS_DYNAMODB_HTTP_IDLE_TIMEOUT` | 5s | — |
| Redis pool | `Settings.redis.pool_connection_timeout` | 5s | — |
| Street routing | hardcoded in `crates/street-routing-service/src/client.rs` | **240s** | — |
| External HTTP | `EXTERNAL_HTTP_REQUEST_TIMEOUT` | 5s | — |

**Worst-case DynamoDB scenario:** 5 retries × 3s = up to **15s for a single DynamoDB call**. With 5 read shards queried, a throttling event could cascade to inflate load_state by several seconds.

**Street routing has a 240s timeout** — this is a cap but a very high one. If street routing becomes slow (e.g. due to downstream dependency), load_state could run for minutes.

### Is the cap configurable?

- `MAX_DISPATCHER_TIMEOUT = 60` (solver cap) is **hard-coded** in `dispatch_planner.rs` — not tunable via env var
- DynamoDB timeouts ARE configurable via `AWS_DYNAMODB_*` env vars (set in Hopper config)
- **No load_state-specific timeout exists** — adding one would require a code change

---

## Phase 6: Log Analysis

Historical logs for `service:dispatcher` and `service:dispatch_cluster_worker` on March 25 17:00–19:00 UTC returned **no results** via Datadog log search. Likely cause: log retention window or service name mismatch. Log investigation was not conclusive.

---

## Phase 7: APM Traces

APM span search for `service:dispatch_cluster_worker` on March 25 also returned **no results**. The service may emit spans under a different name in the APM backend, or trace data may not be retained for this window.

---

## Phase 8: Hypothesis & Root Cause

### March 25 spike (single-bucket, peak hours)

**Most likely: DynamoDB read latency/throttling during peak load**

- `fetch_riders_and_orders` reads active orders and available riders from DynamoDB at the start of every dispatch cycle
- During peak evening ordering (17:43 UTC), the number of active orders and riders is highest
- DynamoDB may throttle or experience hot-partition effects when throughput spikes
- With `AWS_DYNAMODB_RETRY_LIMIT=5` and `AWS_DYNAMODB_HTTP_READ_TIMEOUT=3s`, a throttled read can add 3–9s to load_state
- Self-healing: as peak subsides, DynamoDB normalises → spike lasts only one measurement window

### March 31 spike (sustained, off-peak)

**Most likely: DynamoDB infrastructure event or capacity adjustment**

- Sustained 4-bucket elevation (March 29 evening → March 31 morning) at off-peak hours points away from load-driven causes
- Could be: DynamoDB table capacity reduction, partition rebalancing, or cross-region latency event
- No code deployment found that predates the onset
- Requires DynamoDB CloudWatch metrics correlation to confirm (consumed capacity, throttled requests, latency percentiles)

### Is there a configurable cap on load state?

**No.** There is no load_state-specific timeout today. The only cycle-level timeout (`MAX_DISPATCHER_TIMEOUT = 60s`) applies only to the solver, not to load_state. DynamoDB and Redis component timeouts provide implicit upper bounds but are not tuned to protect load_state SLAs.

---

## Recommended Actions

1. **Add a load_state timeout** (code change): Wrap `DispatchState::fetch(&context)` in `tokio::time::timeout(Duration::from_secs(N))` — suggest N=10–15s based on observed baseline (max ~3s typical, 6s spike)
2. **Reduce DynamoDB retry limit** for the dispatcher table: `AWS_DYNAMODB_RETRY_LIMIT=2` to fail faster and allow the cycle to skip rather than block
3. **Check DynamoDB CloudWatch**: Query `ConsumedReadCapacityUnits`, `ThrottledRequests`, and `SuccessfulRequestLatency` for the `dispatcher` table on March 25 (17:00–19:00 UTC) and March 29–31
4. **Align street routing timeout**: 240s is too high for a real-time dispatch cycle; consider reducing to 5–10s
5. **Add load_state sub-step metrics**: The `section:load_state` metric is aggregated — adding per-step metrics (`fetch_riders_and_orders`, `street_routes_rust` etc.) would pinpoint exactly which sub-step spikes
