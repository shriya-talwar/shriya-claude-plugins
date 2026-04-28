# Dispatcher Noisy Alert Investigation

Run the following multi-agent workflow:

## Step 1 — Scout
Use the `alert-scout` agent to:
- Read Slack channel C69RC26CW
- Find all noisy alerts for the dispatcher service in staging over the last 3 months
- Return the top 10 sorted by frequency

## Step 2 — Investigate (parallel)
For each of the top 10 alerts returned by the scout, spawn a separate `alert-investigator` agent in parallel.
Each agent receives:
- The alert name
- Sample Slack message
- Datadog monitor name (if found)
- Frequency count

Each agent saves its report to `./reports/<AlertName>.md`

Wait for all 10 agents to complete before proceeding.

## Step 3 — Synthesize
Use the `report-synthesizer` agent to read all 10 reports and produce `./reports/SUMMARY.md`

## Codebases for reference
- https://github.com/deliveroo/dispatcher/
- https://github.com/deliveroo/dispatcher-dynamodb-stream-handler/