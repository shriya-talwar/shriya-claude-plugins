# Post-Mortems — Dispatcher Game Day

Compiled incident summaries for game day scenario design and oncall readiness.

| # | Incident | Severity | Summary |
|---|----------|----------|---------|
| 1 | IM-4703 | SEV-1 | Dispatcher cycle intervals ballooned to ~40 minutes during Nov 14 2025 peak load. Root cause: Redis r4.xlarge exhausted network I/O burst credits after "Shorter Cycles" global rollout reduced dispatch intervals from 30s → 10s (3× load spike). ~55k orders delayed, +2.4 min AOD. Mitigated by restarting dispatcher services + reverting shorter cycles. Fix: Redis upgraded to r5.2xlarge, SQS-based autoscaling added. |
| 2 | IM-4062 | SEV-2 | A bug in the `franz_consumer-rb` Ruby Kafka library caused duplicate message processing after an Orderweb (Staging) upgrade. Loris tests started failing within minutes, and because no active monitoring existed for Loris or the rm-migration consumer group lag, the issue went undetected for ~30 hours. Production releases were blocked for over 1 day 6 hours. Mitigated by reverting the bad commit and increasing Loris retry cap from 3 → 10. |
| 3 | IM-5087 | SEV-2 | EOD Ranges experiment launched globally on 14 Jan 2026 but the `sticky_guid` identifier used for randomisation was not propagated through the placed_orders pipeline. This meant different EOD models were applied pre- and post-checkout, degrading EOD consistency by −5pp (79% → 74%) and impacting ~55k orders over 9 days. Disabled via feature flag within 5 minutes of declaration. |
| 4 | IM-5080 | SEV-2 | Two simultaneous issues: (1) Dispatcher order consumption broke due to cache permission errors (Errno::EACCES) from a brand dispatch settings change; (2) a partially-failed Terraform upgrade of the DynamoDB stream handler lambda left pickups/deliveries unpublished. Combined, all Loris tests relying on driver assignment failed, blocking OW production releases. No production customer impact; mitigated by reverting both changes. |
| 5 | IM-5108 | SEV-3 | A bad deploy to Rider-Domain missed the required `SIDEKIQ_LICENSE_ID` environment variable needed for a Sidekiq Enterprise gem upgrade. Sidekiq workers could not not start, pausing delivery event consumption for ~2 minutes and disabling two Sidekiq queues. Fixed by adding the env var in Hopper and re-releasing. |
| 6 | IM-3305 | SEV-1 | During Rebounds testing, a Go service set the `drn` field to empty string instead of NULL, causing deserialization failures in Dispatcher's Rust load state. The unhandled edge case returned empty orders and riders, stopping all dispatch for Dubai's largest cluster (35 zones) for 30 minutes. ~1.2k orders lost (~£30k value). Auto-mitigated when problematic order reached terminal state. |
| 7 | IM-5088 | SEV-2 | A redeliveries rollout in Orders Publisher caused 50 redelivery orders to become undeliverable, resulting in cancellations and manual compensation (up to £10 credit) for impacted customers. Mitigated by rolling back the deployment. |
| 8 | IM-5273 | SEV-? | A Terraform run for dispatcher-production triggered an IaC scanning policy violation, which omitted the `max_batch_order_price` configuration. Infrastructure deployment partially failed. |

---

## Notes

- **SEV-1 incidents** (IM-4703, IM-3305): Direct customer impact, orders lost or significantly delayed. Priority scenarios for game day simulation.
- **SEV-2 incidents** (IM-4062, IM-5087, IM-5080, IM-5088): Staging/release blockage or degraded metrics. Good medium-complexity scenarios.
- **IM-5273**: Severity not declared; included as Terraform/IaC scenario.
- All 8 incidents are sourced from Dispatcher team post-mortems and are suitable for game day replay in staging.
