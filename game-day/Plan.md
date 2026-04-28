# Execution Plan — Dispatcher Game Day (3 Hours)

---

## Roles

| Role | Responsibilities |
|------|-----------------|
| **Game Master** | Controls scenario injection, knows answers and expected paths, monitors team progress, injects hints if stuck >10 min |
| **Incident Commander (IC)** | On-call engineer running the exercise; declares incidents, drives investigation, assigns tasks |
| **Responders (2–3)** | Support IC with investigation; each takes ownership of one dashboard/tool domain |
| **Observer** | Silent note-taker; tracks detection times, mitigation steps, and debrief items |

---

## Pre-Game Setup (T-1 Day)

- [ ] Provision staging access via `/aws-access` or `saiyan-cli` with `apps-testing-admin-engineer` role
- [ ] Verify PagerDuty routing to test channel (not production)
- [ ] Pre-stage broken configs in Hopper (but do **not** activate until scenario start)
- [ ] Brief Game Master on all 5 scenarios and expected detection paths (see Gameday-plan.md)
- [ ] Share oncall readiness guide with all participants
- [ ] Confirm Loris, Sidekiq, and Kafka dashboards are accessible
- [ ] Seed staging with sufficient synthetic orders for realistic load

---

## Schedule

| Time | Duration | Activity |
|------|----------|----------|
| 0:00–0:15 | 15 min | **Kickoff**: objectives, rules, roles, tools walkthrough |
| 0:15–0:45 | 30 min | **Scenario 1**: Dispatcher cycle interval degradation (Redis throttling sim) |
| 0:45–1:15 | 30 min | **Scenario 2**: Kafka consumer lag (Rider telemetry staleness) |
| 1:15–1:30 | 15 min | **Break + debrief** on Scenarios 1–2 |
| 1:30–2:00 | 30 min | **Scenario 3**: Service overload + manual scaling |
| 2:00–2:30 | 30 min | **Scenario 4**: Bad deploy with missing env var |
| 2:30–2:50 | 20 min | **Scenario 5**: DynamoDB stream handler failure |
| 2:50–3:00 | 10 min | **Retrospective** + repair items identification |

**Total: 3 hours**

---

## Objectives Per Scenario

Each scenario is evaluated on four dimensions:

| Dimension | Passing Criteria |
|-----------|-----------------|
| **Detection** | Alert fires within expected window; IC acknowledges |
| **Investigation** | IC identifies root cause within 10 minutes |
| **Mitigation** | Correct runbook followed; service restored |
| **Communication** | Sev channel created; IC role formally assumed; status update posted |

---

## Kickoff Agenda (0:00–0:15)

1. Introduce roles and confirm assignments
2. Review game day rules: staging only, no production access, Game Master controls inject
3. Walk through key tools: Hopper, Confettura, Datadog dashboards, Sidekiq UI, PagerDuty
4. Confirm all participants have dashboard access (see Alerts.md for URLs)
5. Review how to declare an incident and create a Slack channel (see Instructions.md)

---

## Retrospective Agenda (2:50–3:00)

1. What went well? (Detection, tooling, communication)
2. What was missed or slow? (Gaps in alerting, runbook clarity)
3. New repair items to file
4. Who will own each repair item?
