# On-Call Engineer Instructions — Dispatcher Game Day

Step-by-step guide for engineers participating in or preparing for on-call rotation.
Based on: Dispatcher Oncall Readiness Guide (doc ID: 14Q3SmaGyA1GTBJ5Xx6WZhdlkNuvdA4juxiv3YpQfwWk)

---

## Part 1: How to Create an Incident

### Step-by-step

1. **Go to PagerDuty** → navigate to **Incidents** → click **Create Incident**.
2. **Set severity** using the SEV guidelines:
   - **SEV-1**: Major customer impact; orders lost or service down for significant population.
   - **SEV-2**: Degraded service; staging blocked; significant risk of escalation.
   - **SEV-3**: Minor degradation; workaround available; no immediate customer impact.
   - **SEV-4**: Low-impact issue; can be addressed during business hours.
   - **SEV-5**: Informational; no action required immediately.
3. **Fill in the incident details**:
   - **Title**: Short, factual description (e.g., "Dispatcher cycle intervals degraded in staging")
   - **Description**: What is affected, when it started, what is the current impact
   - **Affected service**: Select the relevant service (e.g., `dispatcher-service`, `rider-domain`)
4. **Create the Slack incident channel**:
   - Naming convention: `#im-XXXX-<short-description>` (e.g., `#im-4703-redis-throttling`)
   - Invite IC, responders, relevant on-call engineers, and stakeholders
5. **Assign the Incident Commander role** — the IC owns the incident until resolution.
6. **Post an initial comms update** in the incident channel:
   ```
   [INCIDENT DECLARED] SEV-X: <title>
   IC: @<name>
   Status: Investigating
   Impact: <brief description>
   Next update: T+15 min
   ```

---

## Part 2: How to Page

### Option A: PagerDuty App (manual page)
1. Open PagerDuty app or web UI.
2. Navigate to **Incidents** → **Create Incident** → select the **Dispatcher** escalation policy.
3. Fill in title, description, urgency.
4. Submit — this pages the on-call engineer immediately.

### Option B: Slack command
- In any Slack channel, run: `!page dispatcher`
- This triggers PagerDuty and pages the Dispatcher on-call rotation.
- Use for urgent situations where you need a human response fast.

### Option C: From a Datadog alert
1. Open the firing alert in Datadog.
2. Click **Acknowledge** if you are taking ownership.
3. If you need to escalate: click **Page** → select the Dispatcher escalation policy.
4. If the alert is not resolving and you cannot mitigate alone, use Option A or B above.

### Option D: Jira Emergency ticket
1. Create a Jira ticket in the Dispatcher project.
2. Add the **Emergency** label to the ticket.
3. PagerDuty will auto-create an incident from the labelled ticket.

---

## Part 3: What to Do When Paged

Work through this checklist in order. Do not skip steps.

### Immediate (first 5 minutes)
- [ ] Acknowledge the PagerDuty alert.
- [ ] Open the relevant Datadog dashboard (see Alerts.md for URLs).
- [ ] Identify the scope: which service, which zone, which environment (staging vs. production).
- [ ] Declare incident severity and create Slack channel if not already done (see Part 1).

### Check for recent changes
- [ ] **Hopper**: Check for recent releases in the last 2 hours. If a bad deploy, roll back immediately.
- [ ] **Confettura**: Check for recent one-off config changes. If a suspect change, revert it.
- [ ] **Terraform**: Check for recent infra changes via the Terraform audit log.

### Investigate using dashboards
- [ ] **Dispatcher Service** dashboard: CPU, memory, instance count, error rates.
- [ ] **Plan Logging** dashboard: Dispatch plan quality, planning errors.
- [ ] **DynamoDB** dashboard: Lambda invocation count, stream handler health.
- [ ] **Dispatch Monitor (per zone)**: Cycle interval per zone — identify which zones are affected.
- [ ] **Sidekiq dashboard**: Queue depth, worker count, job processing rate.
- [ ] **Kafka consumer dashboard**: Consumer group lag for `rm-migration` and rider telemetry topics.

### Mitigation options (by symptom)
| Symptom | First action |
|---------|-------------|
| Cycle interval > 60s | Check Redis I/O; revert shorter_cycle_interval config in Confettura |
| SQS queue growing | Check worker count; manually scale dispatcher-service in Hopper |
| Sidekiq queues disabled | Check recent deploy; add missing env var or roll back release |
| Lambda invocations = 0 | Check EventBridge rule; re-enable trigger if disabled |
| Consumer lag growing | Check Kafka admin; resume paused consumer group |
| Service max instances hit | Increase max_count in Hopper |

### Communication cadence
- Post a status update in the incident Slack channel every **15 minutes** until resolved.
- When mitigated (but not yet resolved): update status to "Mitigated" and post ETA for resolution.
- When resolved: post final update with timeline and close the PagerDuty incident.

---

## Part 4: Prerequisites to Join On-Call

Complete all of the following before going live on the rota:

### Access
- [ ] **Google Account**: Request membership in the `production-oncall` Google group.
- [ ] **PagerDuty**: Confirm you have an active account and are added to the Dispatcher on-call rotation.
- [ ] **AWS (Staging)**: Request `apps-testing-admin-engineer` IAM role via `/aws-access` or `saiyan-cli`.
- [ ] **AWS (Production)**: Request production access via `saiyan-cli` (requires manager approval).
- [ ] **Datadog**: Confirm view access to all Dispatcher dashboards (see Alerts.md for URLs).
- [ ] **Hopper**: Confirm ability to view and deploy services in staging and production.
- [ ] **Confettura**: Confirm ability to read and revert config changes.

### Process
- [ ] Completed the **probation period** on the on-call rota (shadow shifts before going live).
- [ ] Read the **Dispatcher Oncall Readiness Guide** (full document, not just this summary).
- [ ] Attended at least one **game day** or completed a dry run with a senior on-call engineer.
- [ ] Know how to declare a SEV-1 and page the escalation chain within 5 minutes.
- [ ] Familiar with rollback procedures in Hopper for dispatcher-service and rider-domain.
