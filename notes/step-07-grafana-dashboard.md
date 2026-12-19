# Step 7: Create a Grafana dashboard

## Goal
Put the CPU, memory and logs of the EC2 server on one Grafana dashboard.

## Theory
- Explore is for quick checks. A dashboard keeps queries as panels that can be saved and reused.
- One panel = one data source + one query + one visualization.
- Metrics panels use the -prom data source (PromQL). Logs panels use the -logs data source (LogQL).

## What I did
1. Opened https://jhansidevopspro.grafana.net, then Dashboards > New > New dashboard.
2. Panel 1, CPU:
   - Chose the data source grafanacloud-jhansidevopspro-prom.
   - Tested the connection first with the simple query: node_load1 (Shift+Enter ran it, graph appeared).
   - Replaced it with: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
   - Visualization: Time series. Title: CPU usage %
3. Saved the dashboard with the title alloy-server-health and a description.
4. Panel 2, Memory:
   - Data source: -prom
   - Query: 100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
   - Title: Memory usage %
5. Panel 3, Logs:
   - Data source: grafanacloud-jhansidevopspro-logs
   - Query: {job="varlogs"}
   - Visualization: Logs. Title: Server logs
6. Saved the dashboard again. It shows 3 panels with live data from ip-172-31-9-150.

## Issues faced and fixes
- "No data" in the CPU panel: the data source was not set and the query had not run. Fix: chose the -prom data source and pressed Shift+Enter.
- Error "A dashboard or a folder with the same name already exists": I had created a second dashboard by mistake. Fix: discarded it, opened the saved alloy-server-health dashboard and added the Memory panel there.
- Server logs panel showed a red warning and "No data": it used the wrong data source. Fix: changed it to the -logs data source and used the query {job="varlogs"}.

## Key learnings
- The data source decides which query language to use.
- Test with a short query first (node_load1, up) before a long one.
- A query runs only after Shift+Enter or the refresh button.
- One dashboard can hold metrics and logs panels together.
- A dashboard must be saved with Save, and a name can be used only once.

## Security
No token, password or key is stored in this file.
