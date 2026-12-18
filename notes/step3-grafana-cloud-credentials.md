# Step 3: Get Grafana Cloud URLs, user IDs and access token

## Goal
Collect the details Grafana Alloy needs to push metrics and logs to Grafana Cloud.

## What I did
1. Reconnected to the EC2 server (public IP changes after stop/start):
   ssh -i ~/.ssh/alloy-key.pem ubuntu@<new-public-ip>
   If SSH hangs, set the security group port 22 source to "My IP".
2. Checked Alloy: sudo systemctl status alloy (active/running).
3. Prometheus: noted the Remote Write Endpoint (ends /api/prom/push) and the numeric user ID.
4. Loki: noted the push URL (ends /loki/api/v1/push) and its own numeric user ID.
5. Access policy: Security > Access Policies > Create. Read and write for metrics, logs, traces. No delete.
   Added a token and copied it once (starts with glc_).
6. Saved the 5 values in a private local file.

## Variables for Step 4
PROM_URL, PROM_USER, LOKI_URL, LOKI_USER, GC_TOKEN

## Key learnings
- One token works for Prometheus, Loki and Tempo; each has its own URL and user ID.
- The token is shown once. If lost, create a new one.
- Wrong URL path gives 404, wrong token gives 401, missing scope gives 403.
- The EC2 public IP changes on every stop/start without an Elastic IP.

## Security
Never commit the token or secrets file to GitHub.
