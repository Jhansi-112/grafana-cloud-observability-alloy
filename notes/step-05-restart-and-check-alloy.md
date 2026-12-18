# Step 5: Restart Alloy and check it is working

## Goal
Make Alloy load the new config and secrets, and confirm it runs and sends data to Grafana Cloud.

## Theory
- Alloy reads its config and environment file only when it starts, so after every change it must be restarted.
- DevOps rule: after a change, restart the service, then check its status and logs.

## What I did
1. Connected to the server: ssh -i ~/.ssh/alloy-key.pem ubuntu@<public-ip>
2. Restarted Alloy: sudo systemctl restart alloy
3. Checked status: sudo systemctl status alloy --no-pager (active (running))
4. Checked logs: sudo journalctl -u alloy -n 20 --no-pager
5. Found errors in the logs and read the full error line:
   sudo journalctl -u alloy -n 1 --no-pager -o cat | fold -w 90
6. Fixed the Loki URL in /etc/default/alloy so it ends with /loki/api/v1/push.
7. Restarted Alloy again and checked the logs: only level=info lines.

## Issues faced and fixes
- Error: component_id=loki.write.grafana_cloud ... status=405 Method Not Allowed, "final error sending batch, dropping data".
- Cause: LOKI_URL was missing the path /loki/api/v1/push.
- Fix: corrected the URL in /etc/default/alloy, then restarted Alloy.
- Lesson: the service can be active (running) and still fail to send data. Always read the logs after a restart.

## Result
Alloy is running with no errors and is tailing /var/log files (dpkg.log, kern.log).

## Security
The token is only on the server. It is not in this repo.

## Screenshots
To be added later in screenshots/.
