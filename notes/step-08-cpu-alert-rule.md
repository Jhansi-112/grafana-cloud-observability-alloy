# Step 8: Create a CPU alert rule in Grafana

## Goal
Get an email automatically when the CPU usage of the EC2 server is too high.

## Theory
- An alert rule runs a query on a schedule and checks a condition (threshold).
- Pending period: how long the condition must stay true before the alert fires.
- States: Normal, Pending, Firing.
- A contact point says where the notification goes (email, Slack and so on).

## What I did
1. Alerts & IRM > Alert rules > New alert rule.
2. Name: high-cpu-alloy-server. Data source: -prom.
3. Query: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
4. Condition: IS ABOVE 80.
5. Created the folder alloy-alerts and the evaluation group cpu-checks (interval 1m). Pending period 5m.
6. Created the contact point my-email (integration: Email) and selected it for the rule.
7. Summary: CPU usage is above 80% on alloy-server. Saved the rule.
8. Tested it: changed the threshold to 0.1 and the pending period to None. The state changed to Firing and an email [FIRING:1] arrived.
9. Changed the threshold back to 80 and the pending period back to 5m.

## Issues faced
- The Contact point box was empty at first. Fix: created a contact point first, then selected it.
- The test alert keeps firing while the threshold is low. Fix: reset the threshold and pending period after the test.

## Key learnings
- Alerts need three things: a query, a condition and a contact point.
- A pending period avoids false alarms from short spikes.
- Always test an alert, then restore the real values.

## Security
No token, password or key is stored in this file.
