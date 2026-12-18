# Step 4: Write the Alloy configuration on the server

## Goal
Tell Grafana Alloy what to collect, where to send it, and how to log in to Grafana Cloud.

## Theory
- Alloy is built from components that pass data on with forward_to.
- Metrics: prometheus.exporter.unix, then prometheus.scrape, then prometheus.remote_write (to Prometheus).
- Logs: local.file_match, then loki.source.file, then loki.write (to Loki).
- Secrets are kept out of the config. They live in /etc/default/alloy and the config reads them with sys.env("NAME").

## What I did
1. Connected to the EC2 server with SSH and checked Alloy: active (running).
2. Added PROM_URL, PROM_USER, LOKI_URL, LOKI_USER and GC_TOKEN to /etc/default/alloy with nano.
3. Locked the file: sudo chmod 600 /etc/default/alloy.
4. Backed up the original config: sudo cp /etc/alloy/config.alloy /etc/alloy/config.alloy.bak
5. Wrote the new config in /etc/alloy/config.alloy (metrics to Prometheus, /var/log files to Loki).
6. Checked the syntax: sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
7. Gave Alloy permission to read logs: sudo usermod -aG adm alloy

## Result
Config saved (sudo grep -c "PROM_URL" /etc/alloy/config.alloy printed 1) and syntax OK.

## Issues faced and fixes
- Pasting the long config with a heredoc did not save it. The old sample config was still in the file (grep count was 0).
- Fix: sudo truncate -s 0 /etc/alloy/config.alloy, then sudo nano /etc/alloy/config.alloy, paste the config, save with Ctrl+O, Enter, Ctrl+X.
- Checking only for "prometheus.remote_write" is not enough, because the sample config has it too. Check for PROM_URL instead.

## Security
The token is only on the server in /etc/default/alloy. It is not in this repo.

## Screenshots
To be added later in screenshots/.
