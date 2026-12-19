# Step 6: Verify metrics and logs in Grafana Explore

## Goal
Prove that Grafana Alloy on the EC2 server sends metrics and logs to Grafana Cloud, by seeing the data in Grafana.

## Theory
- Explore is the Grafana page where we run queries on a data source.
- Metrics are stored in Prometheus (data source ending -prom) and queried with PromQL.
- Logs are stored in Loki (data source ending -logs) and queried with LogQL.
- A DevOps engineer always verifies the data after a setup, not only the service status.

## What I did
1. Reconnected to the EC2 server with its new public IP, because the IP changes after stop/start:
   ssh -i ~/.ssh/alloy-key.pem ubuntu@<new-public-ip>
2. Opened https://jhansidevopspro.grafana.net and went to Explore.
3. Metrics check:
   - Chose the -prom data source and switched to Code mode.
   - Ran: up   (Shift+Enter runs the query)
   - Result: up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1
4. CPU usage check:
   - Ran: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)
   - Set the time range to the last 30 minutes.
   - Result: graph with live CPU usage of the server.
5. Logs check:
   - Chose the -logs data source and Code mode.
   - Ran: {job="varlogs"}   with time range Last 1 hour.
   - Result: log lines from systemd, CRON, apt and sysstat, with labels instance and job.
6. Filtered noise: {job="varlogs"} != "ssm-agent"

## Issues faced
- "No data" at first: the query had not run or the time range was wrong.
  Fix: use a short time range and press Shift+Enter or the refresh button.
- ssm-agent AccessDenied errors in the logs: the instance has no IAM role for AWS Systems Manager.
  Harmless and unrelated to Alloy. Hidden with != "ssm-agent".
- fwupd error about /sys/power/mem_sleep: harmless, EC2 has no sleep mode.

## Key learnings
- up = 1 means the target is scraped and the data reached Grafana Cloud.
- Short time ranges (5 to 30 minutes) show recent data clearly.
- Alloy sends everything in /var/log, so logs of other services appear too.
- Pipeline proven: EC2 server -> Alloy -> Grafana Cloud (Prometheus and Loki) -> Explore.

## Security
No token, password or key is stored in this file.
