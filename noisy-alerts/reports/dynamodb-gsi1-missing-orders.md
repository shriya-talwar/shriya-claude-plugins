# Alert: [Dispatcher DynamoDB] — Unusual Increase of Missing Orders from GSI1 (Staging)

## Summary

This alert fires when the anomaly detector identifies an unusual rise in `dispatcher.dynamodb.gsi1.missing_order.count` on staging. A "missing order" in this context is **by design**: when a delivery in a stacked order completes, it is intentionally removed from GSI1. The Rust dispatcher detects the absence, increments this counter, and immediately falls back to a `BatchGetItem` on the main DynamoDB table to recover it. The fallback is reliable — **the order is never actually lost.**

**The alert is measuring a known, expected, self-healing code path, not a data-loss event.** It fired 13 times in 3 months. No runbook exists. The monitor should be removed from staging and redesigned for production to target only the actual failure mode: when the fallback itself fails.

---

## Firing Frequency

| Metric | Value |
|---|---|
| Total fires (last 3 months) | 13 |
| First seen | 2026-01-07 |
| Last seen | 2026-03-16 |
| Active span | ~10 weeks |
| Rate | ~1.3 fires/week |
| Pattern | Intermittent — correlates with Loris stacked-order test runs |

Weekly seasonality config makes the baseline unreliable for synthetic staging traffic that follows CI schedules, not weekly patterns.

---

## Datadog Monitor

- **Monitor ID:** 105936797
- **Type:** Anomaly detection (`query alert`)
- **Metric:** `sum:dispatcher.dynamodb.gsi1.missing_order.count{rooenvironment:staging}`
- **Query:**
  ```
  avg(last_2d):anomalies(
    sum:dispatcher.dynamodb.gsi1.missing_order.count{...},
    'agile', 4,
    direction='above', interval=600, alert_window='last_4h',
    count_default_zero='true', seasonality='weekly', timezone='Europe/London'
  ) >= 1
  ```
- **Evaluation:** 2-day lookback, 4-hour alert window, 4 standard deviations above baseline
- **`require_full_window`:** true (requires 48 hours of data before evaluating)
- **`count_default_zero`:** true — zero-anchors the baseline, making any burst appear anomalous
- **Notification:** `@slack-logistics-alerts-test` (non-paging)
- **Runbook:** **None**

---

## Root Cause / Signal Quality

**Signal quality: VERY LOW — this alert measures expected, self-healing behavior.**

**Why the counter fires (expected behavior):**
In `dispatcher/src/data/dynamodb.rs`, `dispatcher.dynamodb.gsi1.missing_order.count` is emitted when:
1. A delivery linked to an active rider is found in GSI1
2. The corresponding order is absent from GSI1's `active_orders` map
3. Code tries GSI2 `assignable_orders` as first fallback
4. If still not found, issues a `BatchGetItem` against the **main DynamoDB table** (strongly-consistent read)
5. On success: order recovered, dispatch continues normally

This is documented in source (`dynamodb.rs` lines 327–332):
> "Try to fetch all the missing in GSIs orders from the base table. This covers the case with stacked orders with active pickup and only one completed delivery. When one of stacked orders is delivered, but the other one has an active delivery, then the delivered order should be still considered as active. But in DynamoDB we remove delivered orders from GSI1..."

**Why orders are removed from GSI1 during active stacks:**
In `delivery.rb`, `remove_completed_deliveries_from_gsi1` is called when the last active delivery in an assignment completes. For in-flight stacked orders, one delivery can reach `completed` while the pickup still has a sibling delivery active. The Ruby `TransactionBuilder` issues `REMOVE gsi1_pk, gsi1_sk` as part of the completion transaction. The Rust dispatcher finds the order absent on the next cycle, increments the counter, and recovers it from the main table.

**Additional noise sources:**
- GSI1 uses **eventual consistency** (asynchronous replication, documented in `docs/DynamoDB/global-secondary-indexes.md`) — transient replication lag also triggers the counter independently of stacked-order behavior
- `count_default_zero='true'` zero-anchors the baseline, making any Loris test run with stacked orders appear anomalous
- `seasonality='weekly'` is inappropriate for synthetic staging traffic following CI schedules

**The true failure mode (not currently alerted):**
If the fallback `BatchGetItem` fails, `unwrap_or_else` returns an empty map — affected orders are **silently dropped** from that dispatch cycle. This is not monitored.

---

## Code Analysis

Key files reviewed:
- `dispatcher/src/data/dynamodb.rs` — metric emission (lines 51–52), fallback `BatchGetItem` logic (lines 282–358)
- `dispatcher/src/data/dynamodb/queries.rs` — `get_gsi1_for_shard` GSI1 query
- `app/models/dynamo_db/delivery.rb` — `remove_from_gsi1`, `build_gsi1_removal`, `remove_completed_deliveries_from_gsi1`
- `app/models/dynamo_db/order.rb` — GSI1 removal after order reaches final state
- `infrastructure/dynamodb.tf` — Terraform monitor definition (lines 406–424)
- `docs/DynamoDB/global-secondary-indexes.md` — confirms GSI1 eventual consistency

**Fallback robustness:** The `BatchGetItem` fallback uses the primary key for a strongly-consistent read. If it fails, `unwrap_or_else` returns an empty map — orders are silently dropped from that cycle. **This failure mode is not monitored.**

---

## Recommendations

- [ ] **Fix steps:** No code fix required — the counter is working as designed. Add `dispatcher.dynamodb.gsi1.fallback_main_table_failed.count` to detect when the `BatchGetItem` fallback itself fails. Alert only on that counter.

- [ ] **Remove alert: Yes (staging) / Convert (production).**
  - **Staging:** Remove entirely — 13 firings with no actionable outcome, measuring expected behavior.
  - **Production:** Replace with an absolute threshold on `fallback_main_table_failed.count` correlated with cycle latency — this catches the actual failure mode.

- [ ] **Threshold change:** current `anomalies(...) >= 1` with `count_default_zero='true'` → absolute count floor (e.g., `sum > 50 per 10 min`) or anchor baseline at rolling 7-day p75 to eliminate zero-anchoring.

- [ ] **Duration change:** current 2-day lookback, 4-hour alert window → 4-hour lookback, 30-minute alert window, remove `require_full_window`.

- [ ] **Other improvements:**
  - **Add a runbook:** Explain the counter is measuring expected stacked-order behavior, confirm the fallback is self-healing, describe how to verify fallback success (search logs for `"Failed to fetch missing orders from DynamoDB"`), and define escalation criteria.
  - **Separate staging/production monitor parameters** — `${var.env_name}` deploys identical anomaly config to both, but they have fundamentally different traffic shapes.
  - **Add a log monitor** on `"Failed to fetch missing orders from DynamoDB"` — detects the actual failure case with zero false positives.
  - **Add composite condition** for production: require both elevated `missing_order.count` AND elevated cycle latency before paging.

---

## Impact

| Dimension | Assessment |
|---|---|
| Staging impact | None — fallback is functioning correctly |
| Customer-facing | No |
| Cycle latency impact | Low — one additional `BatchGetItem` per affected order, sub-millisecond, bounded |
| True failure scenario | If fallback `BatchGetItem` fails, orders silently dropped from dispatch cycle — **not currently alerted** |
| On-call burden | Low absolute volume (13 fires), but misleading — trains engineers to dismiss DynamoDB data integrity alerts |
| Recurrence risk | High if unchanged — Loris stacked-order test runs will continue triggering this |

The current alert fires on the **healthy code path** and is silent on the **actual failure**. This is an inversion that should be corrected by replacing the alert with a monitor on `fallback_main_table_failed.count`.
