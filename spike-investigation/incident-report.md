# Incident Report: Load State Spikes in Dispatch Cycle Runtime

| Field | Value |
|-------|-------|
| **Severity** | P3 (performance degradation, no customer-facing outage confirmed) |
| **Status** | Resolved (historical spikes, not ongoing) |
| **Service** | `dispatch_cluster_worker` |
| **Reporter** | Shriya Talwar |
| **Investigation date** | 2026-04-15 |
| **Spike dates** | March 25, 2026 & March 31, 2026 |
| **Dashboard** | [6az-ts3-pq5](https://app.datadoghq.com/dashboard/6az-ts3-pq5) |

---

## What Happened

Two separate spikes were observed in the `load_state` section of the dispatcher cycle runtime metric (`dispatch.cycle.timings{section:load_state}`):

1. **March 25, 17:43 UTC**: Max load_state time reached **6,140ms** (~2× the typical evening peak of ~3,000ms). Brief, single measurement window. Occurred during peak ordering hours.

2. **March 31, 05:46 UTC**: Max load_state time reached **5,625ms** at off-peak hours. Preceded by a sustained 3-day elevated baseline starting March 29 evening (values of 5,051–5,265ms in consecutive windows).

Load state is a sub-phase of the dispatch cycle responsible for fetching all state needed by the solver: active orders and riders from DynamoDB, rider GPS locations, the previous plan skeleton from Redis, and street routing data. Spikes here inflate the total cycle runtime and reduce dispatch frequency.

---

## Timeline

### March 25 event
| UTC | Event |
|-----|-------|
| 11:45 | load_state elevated at ~2,919ms (within normal range) |
| 17:43 | **load_state peaks at 6,140ms** |
| 19:17 | Dispatcher PR #5592 merged (solver scoring logic — unrelated) |
| 23:42 | load_state returns to 1,263ms — resolved |

### March 29–31 event
| UTC | Event |
|-----|-------|
| March 29 17:55 | load_state begins sustained elevation at 5,194ms |
| March 29 23:54 | Continues at 5,051ms |
| March 30 05:52 | Continues at 5,265ms |
| March 30 08:52 | Dispatcher PR #5570 merged (GSI2_SK write — unrelated, onset predates this) |
| March 31 05:46 | **Peak at 5,625ms** |
| March 31 08:32 | Hopper PR #3689 merged (unrelated, after spike peak) |
| March 31 11:45 | Normalises to 2,619ms — resolved |

---

## Root Cause

### March 25: DynamoDB latency under peak load

`DispatchState::fetch()` reads riders and active orders from DynamoDB at the start of every dispatch cycle. During peak evening ordering hours (17:43 UTC), the number of items in-flight increases substantially. Combined with DynamoDB's retry configuration (`AWS_DYNAMODB_RETRY_LIMIT=5`, `AWS_DYNAMODB_HTTP_READ_TIMEOUT=3s`), a single throttled or latent DynamoDB read can add 3–9 seconds to load_state.

The spike duration (single ~6-minute window) is consistent with a brief DynamoDB hot-partition event that self-healed.

### March 31: DynamoDB infrastructure event (probable)

The sustained multi-day elevation at off-peak hours is inconsistent with a load-driven cause. The most probable explanation is a DynamoDB table-level event: partition rebalancing, provisioned throughput adjustment, or AZ-level latency degradation between March 29 evening and March 31 morning.

No code deployment was found that predates the March 29 onset.

> **Note:** DynamoDB CloudWatch metrics (throttled requests, consumed capacity) were not checked as part of this investigation and should be verified to confirm the hypothesis.

---

## Load State Cap Analysis

**Is load_state capped? No, not explicitly.**

The dispatch cycle code (`dispatcher/src/cgo/lib.rs:186`) calls `DispatchState::fetch()` without a timeout wrapper:

```rust
// No timeout here
context
    .async_time("cycle", "load_state", || DispatchState::fetch(&context))
    .attach(&traces_ctx)
    .await
```

By contrast, the solver phase (`dispatcher/src/dispatch_planner.rs:70-88`) has a hard 60-second cap:

```rust
let max_interval = Duration::from_secs(MAX_DISPATCHER_TIMEOUT); // = 60s
tokio::time::timeout(max_interval, tokio::spawn(call_solver_future)).await
```

Implicit upper bounds from component timeouts:
- DynamoDB: up to 5 × 3s = **15s per DynamoDB call** (configurable via env vars)
- Redis: **5s** pool connection timeout
- Street routing: **240s** (hardcoded — very high)
- External HTTP: **5s**

The street routing 240s timeout is a theoretical worst-case cap on load_state, but it is not a practical SLA guard.

**The 60-second solver timeout is NOT configurable** (hard-coded constant). DynamoDB timeouts are configurable via `AWS_DYNAMODB_*` env vars but are not currently tuned to protect load_state SLAs.

---

## Impact Assessment

- Both spikes resolved within one dispatch cycle measurement window (March 25) or over several hours (March 31)
- No correlated customer-facing metrics identified in this investigation (SLA breach, failed orders)
- Repeated load_state spikes during peak hours could cause dispatch cycles to be skipped or delayed, reducing assignment throughput

---

## Recommended Actions

| Priority | Action | Owner |
|----------|--------|-------|
| P1 | Verify DynamoDB CloudWatch: throttled requests and consumed capacity for dispatcher table, March 25 17:00–18:00 UTC and March 29–31 | On-call / Platform |
| P1 | Add `tokio::time::timeout` around `DispatchState::fetch()` (suggest 10–15s cap) | Dispatcher team |
| P2 | Reduce `AWS_DYNAMODB_RETRY_LIMIT` from 5 to 2 — fail fast, allow cycle to skip | Dispatcher team |
| P2 | Reduce street routing service timeout from 240s to 5–10s | Dispatcher team |
| P3 | Add per-sub-step timing metrics for `load_state` sub-steps (`fetch_riders_and_orders`, `street_routes_rust`, etc.) to pinpoint bottleneck | Dispatcher team |
| P3 | Investigate whether DynamoDB read shard count (`Settings.dynamodb.read_shards`, default 5) is correctly sized for current order volumes | Dispatcher team |

---

## Files

- `spike-investigation/investigation-notes.md` — full investigative detail
- `spike-investigation/slack-update.md` — channel-ready update
- `spike-investigation/incident-report.md` — this document

---

## Verification ✅

Re-queried `max:dispatch.cycle.timings{section:load_state}` for April 1–14 2026.

| April period | Max load_state (ms) |
|---|---|
| April 1–7 | ≤ 2,654ms |
| April 7–14 | ≤ 2,564ms |

**No recurrence.** All post-March 31 values remain below 3,000ms — well within normal range. The spikes on March 25 and March 31 were isolated events.
