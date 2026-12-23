<h1 align="center">Observability with Grafana Cloud and Grafana Alloy</h1>
<p align="center"><b>Metrics, logs, a dashboard and an email alert for an AWS EC2 Ubuntu server, built and debugged by hand.</b></p>

<p align="center">
<img src="https://img.shields.io/badge/Grafana%20Cloud-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana Cloud">
<img src="https://img.shields.io/badge/Grafana%20Alloy-1.22.1-E8590C?style=for-the-badge&logo=grafana&logoColor=white" alt="Alloy">
<img src="https://img.shields.io/badge/Prometheus-metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
<img src="https://img.shields.io/badge/Loki-logs-EAB308?style=for-the-badge&logo=grafana&logoColor=white" alt="Loki">
<img src="https://img.shields.io/badge/AWS%20EC2-ap--south--1-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900" alt="AWS EC2">
<img src="https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu">
<img src="https://img.shields.io/badge/status-complete-16A34A?style=for-the-badge" alt="status">
</p>

<p align="center">
<img src="assets/architecture.png" alt="Architecture diagram" width="100%">
</p>

> [!NOTE]
> Every step below has the exact commands I ran, the screenshot of the result, and the errors I hit with their fixes. Nothing here is copied from a tutorial without being run.

## Project at a glance

| | |
|---|---|
| **Goal** | Know whether a server is healthy after deployment: collect metrics and logs, see them on a dashboard, get an email when CPU is high |
| **Flow** | `EC2 -> Grafana Alloy -> Grafana Cloud (Prometheus + Loki) -> Explore / Dashboard / Email alert` |
| **Region** | AWS `ap-south-1` (Mumbai) |
| **Steps** | 9 (Step 0 to Step 8), each documented and pushed to GitHub |
| **Cost** | About 0 USD: EC2 free tier and Grafana Cloud Free plan |
| **Result** | Data path proven with real data, 15 real errors found and fixed ([troubleshooting log](#troubleshooting-log)) |

**Tech stack**

<p>
<img src="https://img.shields.io/badge/PromQL-E6522C?style=flat-square" alt="PromQL">
<img src="https://img.shields.io/badge/LogQL-EAB308?style=flat-square" alt="LogQL">
<img src="https://img.shields.io/badge/systemd-334155?style=flat-square&logo=linux&logoColor=white" alt="systemd">
<img src="https://img.shields.io/badge/SSH-0369A1?style=flat-square" alt="SSH">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/WSL-0EA5E9?style=flat-square&logo=windows&logoColor=white" alt="WSL">
</p>

## Contents

[What you will build](#what-you-will-build) | [Tools](#tools-used) | [Repo tree](#repository-structure) | [Prerequisites](#prerequisites) | [Step 0](#step-0-workspace-and-github-setup) | [Step 1](#step-1-create-the-grafana-cloud-account) | [Step 2](#step-2-launch-ec2-and-install-grafana-alloy) | [Step 3](#step-3-get-urls-user-ids-and-an-access-token) | [Step 4](#step-4-write-the-alloy-configuration) | [Step 5](#step-5-restart-alloy-and-check-it) | [Step 6](#step-6-verify-metrics-and-logs-in-explore) | [Step 7](#step-7-build-the-dashboard) | [Step 8](#step-8-create-the-cpu-alert) | [Config explained](#full-alloy-config-explained) | [Queries](#verification-queries) | [Troubleshooting](#troubleshooting-log) | [Security](#security-practices) | [Cost](#cost-control-and-cleanup) | [Learnings](#key-learnings) | [Reproduce](#reproduce-checklist) | [Next](#next-steps)

---

## What you will build

A small, real monitoring pipeline. Alloy runs on the server, collects metrics (CPU, memory, disk) and logs (`/var/log`), and pushes both out over HTTPS to Grafana Cloud. Grafana then shows them in Explore and on a dashboard, and emails me when CPU is high.

Alloy connects **outwards**, so only SSH (22, from My IP) is open on the server.

<p align="center"><img src="assets/roadmap.png" alt="Project roadmap" width="100%"></p>

### The same flow as a diagram that GitHub renders

```mermaid
flowchart LR
  subgraph LAPTOP["Laptop (WSL Ubuntu)"]
    W["Terminal, notes, git"]
  end
  subgraph EC2["AWS EC2 - Ubuntu 24.04"]
    direction TB
    subgraph ALLOY["Grafana Alloy 1.22.1"]
      direction LR
      A1["exporter.unix"] --> A2["relabel"] --> A3["scrape 60s"] --> A4["remote_write"]
      B1["file_match /var/log"] --> B2["source.file"] --> B3["loki.write"]
    end
    S[("/etc/default/alloy 600")]
  end
  subgraph GC["Grafana Cloud"]
    P[("Prometheus")]
    L[("Loki")]
    G["Grafana: Explore, Dashboard, Alerting"]
  end
  W -- "1 SSH 22" --> EC2
  W -- "git push" --> GH["GitHub repo"]
  S -. "sys.env" .-> ALLOY
  A4 -- "3 HTTPS /api/prom/push" --> P
  B3 -- "5 HTTPS /loki/api/v1/push" --> L
  P -- "6 PromQL" --> G
  L -- "6 LogQL" --> G
  G -- "7 alert rule, 8 email" --> M["Inbox"]

  classDef aws fill:#232F3E,stroke:#FF9900,color:#fff
  classDef alloy fill:#E8590C,stroke:#9A3412,color:#fff
  classDef prom fill:#E6522C,stroke:#9A3412,color:#fff
  classDef loki fill:#EAB308,stroke:#854D0E,color:#1f2937
  classDef graf fill:#1D4ED8,stroke:#1E3A8A,color:#fff
  classDef git fill:#24292F,stroke:#0F172A,color:#fff
  classDef ok fill:#16A34A,stroke:#166534,color:#fff
  classDef sec fill:#0F766E,stroke:#134E4A,color:#fff
  class A1,A2,A3,A4,B1,B2,B3 alloy
  class P prom
  class L loki
  class G graf
  class GH,W git
  class M ok
  class S sec
```

### Inside Alloy

<p align="center"><img src="assets/alloy-pipeline.png" alt="Alloy internal pipeline" width="100%"></p>

### What happens every 60 seconds

```mermaid
sequenceDiagram
  autonumber
  participant OS as EC2 server
  participant AL as Grafana Alloy
  participant ENV as /etc/default/alloy
  participant P as Prometheus
  participant L as Loki
  participant GF as Grafana
  participant ME as Email
  loop every 60 s
    AL->>OS: unix exporter reads CPU, memory, disk
    AL->>ENV: sys.env(PROM_URL, PROM_USER, GC_TOKEN)
    AL->>P: HTTPS POST /api/prom/push
    P-->>AL: 200 OK
  end
  loop continuously
    AL->>OS: tail /var/log/*.log and syslog
    AL->>L: HTTPS POST /loki/api/v1/push
  end
  GF->>P: PromQL (up, CPU, memory)
  GF->>L: LogQL ({job="varlogs"})
  GF-->>ME: [FIRING:1] high-cpu-alloy-server
```

## Tools used

| Tool | Version | Purpose |
|---|---|---|
| AWS EC2 | Ubuntu Server 24.04 LTS, t3.micro | The server being monitored (free tier) |
| Grafana Alloy | 1.22.1 (apt) | One agent for metrics and logs; outbound HTTPS only |
| Grafana Cloud | Free plan | Managed Grafana, Prometheus (metrics) and Loki (logs) |
| PromQL / LogQL | - | Query languages for Prometheus and Loki |
| systemd, journalctl | Ubuntu 24.04 | Run Alloy as a service and read its logs |
| OpenSSH + key pair `alloy-key` | - | Key-based login to EC2 |
| WSL Ubuntu, Git, GitHub | - | Terminal, notes and version control |

> [!TIP]
> Observability = metrics + logs + traces. Metrics say *something is wrong*, logs say *what happened*, traces say *where it is slow*. Grafana only visualises; Prometheus and Loki store the data. Each backend needs three things: a URL, a numeric user ID and an access token. Traces/Tempo were theory only here.

## Repository structure

```text
grafana-cloud-observability-alloy/
├── README.md
├── push-to-github.md
├── assets/                  # architecture, pipeline, roadmap and step banners
├── screenshots/             # 18 step screenshots
└── notes/                   # one note per step, pushed during the project
    ├── step-00-workspace-setup.md
    ├── step-01-grafana-cloud-account.md
    ├── step-02-install-alloy.md
    ├── step3-grafana-cloud-credentials.md
    ├── step-04-alloy-configuration.md
    ├── step-05-restart-and-check-alloy.md
    ├── step-06-verify-metrics-and-logs.md
    ├── step-07-grafana-dashboard.md
    └── step-08-cpu-alert-rule.md
```

## Prerequisites

| Need | Detail |
|---|---|
| AWS account | Free tier, permission to launch EC2 in `ap-south-1` |
| Grafana account | Free at <https://grafana.com>, no credit card |
| GitHub account | Repo plus a personal access token (classic, `repo`) |
| Laptop | Windows with WSL Ubuntu (or any Linux/macOS terminal), Git, SSH |
| Email | Any inbox for the alert contact point |

> [!NOTE]
> Placeholders: `<PUBLIC_IP>` is the EC2 public IP (it changes on every stop and start). `<PROM_URL>`, `<LOKI_URL>`, `<PROM_USER>`, `<LOKI_USER>` and `<TOKEN>` are private values. Real secrets are never in this repo. Public IPs, emails and personal details are hidden in the screenshots.

---

<p align="center"><img src="assets/step-0-banner.png" alt="Step 0" width="100%"></p>

**Goal:** a repo that holds the notes, so every step is documented and pushed.

### Commands used

```bash
mkdir -p ~/grafana-cloud-observability-alloy/notes ~/grafana-cloud-observability-alloy/screenshots
cd ~/grafana-cloud-observability-alloy
git init
git config --global user.name  "<Your Name>"
git config --global user.email "<your-github-email>"
git remote add origin https://github.com/Jhansi-112/grafana-cloud-observability-alloy.git
git branch -M main
echo "# Grafana Cloud Observability with Alloy" > README.md
git add . && git commit -m "Initial commit" && git push -u origin main
```

| Command | What it does |
|---|---|
| `git init` | Turns the folder into a Git repository |
| `git remote add origin ...` | Connects it to the empty public GitHub repo |
| `git branch -M main` | Names the branch `main` |
| `git push -u origin main` | First push, sets upstream |

<p align="center"><img src="screenshots/step-00-git-setup.jpg" alt="Step 0: git init, remote, first push and the Step 0 notes commit in WSL" width="100%"></p>
<p align="center"><em>Step 0: git init, remote, first push and the Step 0 notes commit in WSL</em></p>

> **What to notice:** `Initialized empty Git repository`, then `[main (root-commit) 45e29df]`, `* [new branch] main -> main`, and the second push `45e29df..65e10e7` with the Step 0 note.

**Expected output:** a root commit, a new `main` branch on GitHub, then the note commit.

### Errors we hit and how we fixed them

| Issue | Cause | Fix |
|---|---|---|
| GitHub asked for a password on `git push` | GitHub no longer accepts passwords | Personal access token (classic, `repo`) as the password |
| `notes/step-00-workspace-setup.md: No such file or directory` | Git does not keep empty folders | `mkdir -p notes screenshots`, write the file again |

---

<p align="center"><img src="assets/step-1-banner.png" alt="Step 1" width="100%"></p>

**Goal:** get a Grafana Cloud stack that stores metrics, logs and traces.

### Click path (web UI, no commands)

1. Sign up at <https://grafana.com> (I used my GitHub account) on the **Free** plan, no credit card.
2. **Org Settings**: change the organisation name to `jhansi112` and the slug to `jhansidevopspro`. The stack URL becomes `https://jhansidevopspro.grafana.net`.
3. On the portal, click **Launch** next to the stack. The Grafana home page opens.
4. Open **Plan details**: **Cloud Free** is the current plan (the 14-day trial sits on top of it). Nothing is charged.

<p align="center"><img src="screenshots/step-01-grafana-cloud-portal.jpg" alt="Step 1: Grafana Cloud Portal with the stack jhansidevopspro" width="100%"></p>
<p align="center"><em>Step 1: Grafana Cloud Portal with the stack jhansidevopspro</em></p>

> **What to notice:** the stack URL, the **Launch** button, the organisation `jhansi112` and the 14-day trial banner.

<p align="center"><img src="screenshots/step-01-grafana-home.jpg" alt="Step 1: Grafana home page after clicking Launch" width="100%"></p>
<p align="center"><em>Step 1: Grafana home page after clicking Launch</em></p>

> **What to notice:** the browser is on `jhansidevopspro.grafana.net` and both alert indicators read `All clear` (no rules yet).

### Errors we hit and how we fixed them

| Issue | Fix |
|---|---|
| Random organisation name (`microweevil2845`) | Changed Organisation Name and Slug in Org Settings; the stack URL followed |
| Unsure about the plan | Compared **Plan details** with **Compare plans**: Cloud Free was current, no upgrade needed |

---

<p align="center"><img src="assets/step-2-banner.png" alt="Step 2" width="100%"></p>

**Goal:** a server to monitor, with Alloy installed as a systemd service.

### Part A: launch the server (AWS Console)

| Setting | Value |
|---|---|
| Region | Asia Pacific (Mumbai) `ap-south-1` |
| Name | `alloy-server` |
| Image | Ubuntu Server 24.04 LTS (free tier eligible) |
| Instance type | t3.micro / t2.micro (free tier) |
| Key pair | `alloy-key` (RSA, `.pem`) |
| Network | Allow SSH, source **My IP** |
| Storage | 8 GB (default) |

<p align="center"><img src="screenshots/step-02-ec2-instance-running.jpg" alt="Step 2: EC2 instance alloy-server (t3.micro) running, 3/3 status checks passed" width="100%"></p>
<p align="center"><em>Step 2: EC2 instance alloy-server (t3.micro) running, 3/3 status checks passed</em></p>

> **What to notice:** state **Running**, type `t3.micro`, `3/3 checks passed`, region Mumbai.

### Part B: connect from WSL

```bash
mkdir -p ~/.ssh
cp "/mnt/c/Users/<windows-user>/Downloads/alloy-key.pem" ~/.ssh/   # quotes: the folder name has a space
chmod 400 ~/.ssh/alloy-key.pem
ls -l ~/.ssh/alloy-key.pem                                         # should show -r--------
ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>
```

| Command | Purpose |
|---|---|
| `chmod 400` | SSH refuses a key file that other users can read |
| `ssh -i <key> ubuntu@<ip>` | Remote terminal; `ubuntu` is the default user on Ubuntu EC2 |

<p align="center"><img src="screenshots/step-02-ssh-connect.jpg" alt="Step 2: first SSH login (public IP hidden)" width="100%"></p>
<p align="center"><em>Step 2: first SSH login (public IP hidden)</em></p>

> **What to notice:** `ls -l` shows `-r--------`, the host fingerprint question was answered `yes`, then `Welcome to Ubuntu 24.04.5 LTS`.

### Part C: install Alloy (on the server, one command at a time)

```bash
sudo apt-get update
sudo apt-get install -y gpg wget
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
cat /etc/apt/sources.list.d/grafana.list      # check the file exists
sudo apt-get update                           # should now list apt.grafana.com
sudo apt-get install -y alloy
sudo systemctl enable --now alloy
sudo systemctl status alloy
alloy --version
```

| Command | Purpose |
|---|---|
| `gpg --dearmor` + `tee keyrings/grafana.gpg` | Saves Grafana's signing key so apt can verify packages |
| `grafana.list` | Tells apt where Grafana's packages are |
| `systemctl enable --now` | Start now **and** on every reboot |

<p align="center"><img src="screenshots/step-02-alloy-install-status.jpg" alt="Step 2: apt install alloy 1.22.1-1, enable --now and active (running)" width="100%"></p>
<p align="center"><em>Step 2: apt install alloy 1.22.1-1, enable --now and active (running)</em></p>

> **What to notice:** `alloy amd64 1.22.1-1` downloaded from `apt.grafana.com`, then `Active: active (running)` and `Alloy starting in Default Engine mode`.

**Expected output:** Alloy **1.22.1** `active (running)`, enabled on boot. Config is `/etc/alloy/config.alloy`, secrets go in `/etc/default/alloy`.

### Errors we hit and how we fixed them

| Issue | Cause | Fix |
|---|---|---|
| Terminal would not paste | Terminal paste setting | Reconnected, right-click to paste, one command at a time |
| `ssh` hung (timeout) | Security group allowed SSH only from my old IP | Edited the inbound port-22 rule (Source: My IP). Use `ssh -o ConnectTimeout=10 ...` to fail fast |
| `E: Unable to locate package alloy` | Multi-line paste never created `grafana.list` | Redid the repo steps one by one, confirmed with `cat`, ran `apt-get update`, then installed |

---

<p align="center"><img src="assets/step-3-banner.png" alt="Step 3" width="100%"></p>

**Goal:** collect what Alloy needs to log in to Grafana Cloud. No server command changes here.

### Click path (grafana.com, no server commands)

1. Open the stack, **Details** on the **Prometheus** card: note the **Remote Write Endpoint** (ends `/api/prom/push`) and the numeric **user / instance ID**.
2. **Details** on the **Loki** card: note the **URL** and its own numeric **user ID**.
3. **Security -> Access Policies -> Create access policy**: name `alloy-agent`, realm = my stack, scopes **Read and Write** for metrics, logs and traces (no Delete).
4. **Add token** (`alloy-agent-token`), copy it immediately (starts with `glc_`, shown once).
5. Save the five values in a private file on the laptop, **outside** the Git repo:

```text
PROM_URL=...
PROM_USER=...
LOKI_URL=...
LOKI_USER=...
GC_TOKEN=...
```

### Commands used

```bash
grep -rn "glc_" . --exclude-dir=.git || echo "no token found, safe"
git add notes/step3-grafana-cloud-credentials.md
git commit -m "Add Step 3 notes for Grafana Cloud credentials"
git push
```

<p align="center"><img src="screenshots/step-03-git-commit-push-notes.jpg" alt="Step 3: notes committed and pushed, then reconnecting over SSH (public IP hidden)" width="100%"></p>
<p align="center"><em>Step 3: notes committed and pushed, then reconnecting over SSH (public IP hidden)</em></p>

> **What to notice:** `git status` shows the new note, commit `ad37e3a`, push `b52e11f..ad37e3a  main -> main`, then a later SSH login with the new public IP.

> [!WARNING]
> The token is shown only once. A wrong URL path gives 404, a wrong token 401, a missing scope 403. One token works for all signals, but each service has its own URL and user ID.

### Errors we hit and how we fixed them

| Issue | Fix |
|---|---|
| SSH hung when I came back later | The public IP changes after stop/start (no Elastic IP). Copied the new IP from the console, re-checked the security group |
| Wanted short names | Used `alloy-agent` (policy) and `alloy-agent-token` (token) |

---

<p align="center"><img src="assets/step-4-banner.png" alt="Step 4" width="100%"></p>

**Goal:** tell Alloy what to collect, where to send it and how to authenticate.

### 4a. Reconnect and add the secrets (on the server)

```bash
ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>
sudo systemctl status alloy
sudo nano /etc/default/alloy          # keep existing lines, add the five below at the end
```

```text
PROM_URL="<PROM_URL>"
PROM_USER="<PROM_USER>"
LOKI_URL="<LOKI_URL>"
LOKI_USER="<LOKI_USER>"
GC_TOKEN="<TOKEN>"
```

```bash
sudo chmod 600 /etc/default/alloy
sudo cut -d= -f1 /etc/default/alloy   # prints only the variable names, not the values
```

<p align="center"><img src="screenshots/step-04-secrets-file-permissions.jpg" alt="Step 4a: chmod 600 and cut -d= -f1 on /etc/default/alloy (client IP hidden)" width="100%"></p>
<p align="center"><em>Step 4a: chmod 600 and cut -d= -f1 on /etc/default/alloy (client IP hidden)</em></p>

> **What to notice:** `chmod 600` locks the file to root, and `cut -d= -f1` prints variable names only, so the token never appears. Some earlier lines are garbled by a bad paste.

### 4b. Back up and write the config

```bash
sudo cp /etc/alloy/config.alloy /etc/alloy/config.alloy.bak
sudo truncate -s 0 /etc/alloy/config.alloy
sudo nano /etc/alloy/config.alloy     # paste the config below, Ctrl+O, Enter, Ctrl+X
```

<details>
<summary><b>Full <code>/etc/alloy/config.alloy</code> (click to expand)</b></summary>

```alloy
prometheus.exporter.unix "host" { }

discovery.relabel "host" {
  targets = prometheus.exporter.unix.host.targets
  rule {
    target_label = "job"
    replacement  = "integrations/node_exporter"
  }
  rule {
    target_label = "instance"
    replacement  = constants.hostname
  }
}

prometheus.scrape "host" {
  targets         = discovery.relabel.host.output
  forward_to      = [prometheus.remote_write.grafana_cloud.receiver]
  scrape_interval = "60s"
}

prometheus.remote_write "grafana_cloud" {
  endpoint {
    url = sys.env("PROM_URL")
    basic_auth {
      username = sys.env("PROM_USER")
      password = sys.env("GC_TOKEN")
    }
  }
}

local.file_match "varlogs" {
  path_targets = [
    { "__path__" = "/var/log/*.log", "job" = "varlogs", "instance" = constants.hostname },
    { "__path__" = "/var/log/syslog", "job" = "varlogs", "instance" = constants.hostname },
  ]
}

loki.source.file "varlogs" {
  targets    = local.file_match.varlogs.targets
  forward_to = [loki.write.grafana_cloud.receiver]
}

loki.write "grafana_cloud" {
  endpoint {
    url = sys.env("LOKI_URL")
    basic_auth {
      username = sys.env("LOKI_USER")
      password = sys.env("GC_TOKEN")
    }
  }
}
```

</details>

### 4c. Validate and give Alloy permission to read logs

```bash
sudo grep -c "PROM_URL" /etc/alloy/config.alloy          # must print 1 (new config is saved)
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
sudo usermod -aG adm alloy                               # lets the alloy user read /var/log
```

| Command | What it does |
|---|---|
| `truncate -s 0` | Empties the old sample config |
| `grep -c "PROM_URL"` | Proves the new config (not the sample) is in the file |
| `alloy fmt ... && echo "syntax OK"` | Syntax check |
| `usermod -aG adm alloy` | Adds the `alloy` user to group `adm` so it can read `/var/log` |

<p align="center"><img src="screenshots/step-04-config-validate.jpg" alt="Step 4c: old sample config found, truncate, rewrite, PROM_URL count 1 and syntax OK" width="100%"></p>
<p align="center"><em>Step 4c: old sample config found, truncate, rewrite, PROM_URL count 1 and syntax OK</em></p>

> **What to notice:** the first `head -5` still shows `// Sample config for Alloy`, `PROM_URL` counts `0`, then `1` after `truncate` + rewrite, and `syntax OK`.

> [!WARNING]
> `syntax OK` alone does not prove the right file is there: it also printed `syntax OK` for the old sample config. Always count `PROM_URL` too. No restart yet (that is Step 5).

### Errors we hit and how we fixed them

| Issue | Cause | Fix |
|---|---|---|
| `head -5` still showed `// Sample config for Alloy` | Long heredoc paste did not save | `sudo truncate -s 0`, then `sudo nano`, Ctrl+O, Enter, Ctrl+X |
| `grep -c "prometheus.remote_write"` printed `1` on the sample file | The sample config contains that text too | Check `PROM_URL` instead (`0` on old file, `1` after fix) |

---

<p align="center"><img src="assets/step-5-banner.png" alt="Step 5" width="100%"></p>

**Goal:** make Alloy load the new config and secrets (it reads them only at start), then confirm it really sends data.

### Commands used

```bash
sudo systemctl restart alloy
sudo systemctl status alloy --no-pager
sudo journalctl -u alloy -n 20 --no-pager
# status was active (running) but the logs had errors: read the full line
sudo journalctl -u alloy -n 1 --no-pager -o cat | fold -w 90
```

```text
level=error msg="final error sending batch, no retries left, dropping data"
component_id=loki.write.grafana_cloud ... host=logs-prod-028.grafana.net status=405
error="server returned HTTP status 405 Method Not Allowed (405)"
```

**Root cause:** `LOKI_URL` in `/etc/default/alloy` did not end with `/loki/api/v1/push`.

```bash
sudo sed -i 's|^LOKI_URL=.*|LOKI_URL="https://logs-prod-028.grafana.net/loki/api/v1/push"|' /etc/default/alloy
sudo grep LOKI_URL /etc/default/alloy         # prints only the URL, not the token
sudo systemctl restart alloy
sleep 20
sudo journalctl -u alloy -n 3 --no-pager -o cat | fold -w 90
```

<p align="center"><img src="screenshots/step-05-loki-405-error-and-fix.jpg" alt="Step 5: the 405 Method Not Allowed error, the sed fix, restart and clean level=info logs" width="100%"></p>
<p align="center"><em>Step 5: the 405 Method Not Allowed error, the sed fix, restart and clean level=info logs</em></p>

> **What to notice:** the `status=405` line from `loki.write.grafana_cloud`, then after the fix only `level=info` lines and `start tailing file ... /var/log/dpkg.log` and `kern.log`.

> [!IMPORTANT]
> A service can be `active (running)` and still drop data. **Always read the logs after a restart.**

### Errors we hit and how we fixed them

| Issue | Cause | Fix |
|---|---|---|
| `405 Method Not Allowed` from `loki.write`, data dropped | `LOKI_URL` missing `/loki/api/v1/push` | `sed` fix in `/etc/default/alloy`, restart, check logs |

---

<p align="center"><img src="assets/step-6-banner.png" alt="Step 6" width="100%"></p>

**Goal:** prove the data really arrives in Grafana Cloud.

### Commands used

The server had been stopped overnight, so I reconnected with its new IP:

```bash
ssh -i ~/.ssh/alloy-key.pem ubuntu@<NEW_PUBLIC_IP>
sudo systemctl status alloy --no-pager
```

<p align="center"><img src="screenshots/step-05-alloy-running-no-errors.jpg" alt="Step 6: Alloy active (running) after reconnecting, only level=info lines (client IP hidden)" width="100%"></p>
<p align="center"><em>Step 6: Alloy active (running) after reconnecting, only level=info lines (client IP hidden)</em></p>

> **What to notice:** `Active: active (running)` (Alloy started by itself after the server restart), many `start tailing file` lines, and `Done replaying WAL` at the end.

### Queries in Grafana Explore (`jhansidevopspro.grafana.net` -> Explore)

| Check | Data source | Mode | Query | Result |
|---|---|---|---|---|
| Is the server reporting? | `grafanacloud-jhansidevopspro-prom` | Code | `up` | `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1` |
| CPU usage | `-prom` | Code | `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)` (last 30 min) | Live CPU graph |
| Server logs | `grafanacloud-jhansidevopspro-logs` | Code | `{job="varlogs"}` (last 1 hour) | Log lines from systemd, CRON, apt, sysstat |
| Hide noise | `-logs` | Code | `{job="varlogs"} != "ssm-agent"` | Same logs without ssm-agent lines |

Press **Shift + Enter** to run a query.

<p align="center"><img src="screenshots/step-06-explore-up-equals-1.jpg" alt="Step 6: up = 1 in Explore" width="100%"></p>
<p align="center"><em>Step 6: up = 1 in Explore</em></p>

> **What to notice:** the tooltip `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} 1`: **1 = the server is reporting**.

<p align="center"><img src="screenshots/step-06-explore-cpu-query.jpg" alt="Step 6: CPU query in Explore (-prom, Code mode, last 30 minutes)" width="100%"></p>
<p align="center"><em>Step 6: CPU query in Explore (-prom, Code mode, last 30 minutes)</em></p>

> **What to notice:** **Code** mode, time range `30m` and the PromQL CPU query on the `-prom` data source. The graph is only partly visible in this capture.

<p align="center"><img src="screenshots/step-06-explore-loki-logs.jpg" alt="Step 6: LogQL {job="varlogs"} in the -logs data source, with the log volume histogram" width="100%"></p>
<p align="center"><em>Step 6: LogQL {job="varlogs"} in the -logs data source, with the log volume histogram</em></p>

> **What to notice:** the **Logs volume** legend counts lines by level (`debug` 712, `error` 15, `info` 169, `trace` 2, `unknown` 1.86 K), so logs from the server reached Loki.

**Result:** pipeline proven end to end: EC2 -> Alloy -> Grafana Cloud (Prometheus and Loki) -> Explore.

### Errors we hit and how we fixed them

| Issue | Cause | Fix |
|---|---|---|
| "No data" / no **Run query** button | Query not run, range too wide, button hidden | **Shift + Enter**, range 5 to 30 min, auto-refresh 5s or 10s |
| Graph looked empty | Range too wide and CPU near 0 on an idle server | Last 30 minutes |
| `AccessDenied` from `amazon-ssm-agent` in logs | Pre-installed SSM agent has no IAM role. Not an Alloy problem (it proves Alloy ships every line) | Filter with `!= "ssm-agent"` |
| `fwupd` error about `/sys/power/mem_sleep` | EC2 has no sleep mode | Harmless, ignored |

---

<p align="center"><img src="assets/step-7-banner.png" alt="Step 7" width="100%"></p>

**Goal:** keep CPU, memory and logs on one page. Dashboard name: `alloy-server-health`.

### Click path (web UI, no server commands)

1. **Dashboards -> New -> New dashboard -> Add visualization**.
2. Add three panels with these values:

| Panel | Data source | Query | Visualization | Title |
|---|---|---|---|---|
| 1 | `-prom` | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Time series | `CPU usage %` |
| 2 | `-prom` | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` | Time series | `Memory usage %` |
| 3 | `-logs` | `{job="varlogs"}` | Logs | `Server logs` |

3. **Save**, title `alloy-server-health`, description `Monitors CPU, memory and logs of the EC2 server using Grafana Alloy`.

> [!TIP]
> Test the data source with a short query (`node_load1`) before a long one. To add a panel later: open the saved dashboard, **Edit -> Add -> Visualization**.

<p align="center"><img src="screenshots/step-07-dashboard-alloy-server-health.jpg" alt="Step 7: dashboard alloy-server-health with CPU usage %, Memory usage % and Server logs" width="100%"></p>
<p align="center"><em>Step 7: dashboard alloy-server-health with CPU usage %, Memory usage % and Server logs</em></p>

> **What to notice:** CPU below 1 %, memory about 38 to 40.5 %, systemd log lines. Data comes in bursts because the server was stopped between work sessions.

**Option:** import a ready-made dashboard (**Dashboards -> New -> Import**, ID `1860` Node Exporter Full). I built mine by hand first to understand the queries.

### Errors we hit and how we fixed them

| Issue | Cause | Fix |
|---|---|---|
| CPU panel "No data" | Data source not selected, query not run | Choose `-prom`, Shift + Enter |
| *a dashboard or a folder with the same name already exists* | Started a second new dashboard for Memory | Discard it, open `alloy-server-health`, **Edit -> Add -> Visualization** |
| `Server logs` panel red warning | Panel was on the Prometheus data source | Switch to `-logs` and use `{job="varlogs"}` |

---

<p align="center"><img src="assets/step-8-banner.png" alt="Step 8" width="100%"></p>

**Goal:** get an email automatically when CPU is high.

### Click path (web UI, no server commands)

1. **Alerts & IRM -> Alerting -> Contact points -> Add contact point**: name `my-email`, integration **Email**.
2. **Alert rules -> New alert rule** with these values:

| Section | Value |
|---|---|
| Rule name | `high-cpu-alloy-server` |
| Data source / query | `-prom`, `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Condition | IS ABOVE `80` |
| Folder | `alloy-alerts` (new) |
| Evaluation group | `cpu-checks`, every `1m` (new) |
| Pending period | `5m` (CPU must stay high 5 minutes, avoids false alarms from spikes) |
| Contact point | `my-email` |
| Summary | `CPU usage is above 80% on alloy-server` |

3. **Test:** temporarily set the threshold to `0.1` and pending period `None`. The rule goes Normal -> **Firing** and the email arrives. Then change back to `80` and `5m`.

<p align="center"><img src="screenshots/step-08-alert-rule-normal.jpg" alt="Step 8: rule high-cpu-alloy-server in state Normal" width="100%"></p>
<p align="center"><em>Step 8: rule high-cpu-alloy-server in state Normal</em></p>

> **What to notice:** state **Normal**, `Notifications are delivered to my-email`, `Evaluation interval: Every 1m`, last updated 16:26:32.

<p align="center"><img src="screenshots/step-08-alert-rule-firing.jpg" alt="Step 8: the same rule Firing during the low-threshold test" width="100%"></p>
<p align="center"><em>Step 8: the same rule Firing during the low-threshold test</em></p>

> **What to notice:** state **Firing**, same query, last updated 16:30:08 (saved with the low test threshold).

<p align="center"><img src="screenshots/step-08-alert-email-firing.jpg" alt="Step 8: email [FIRING:1] high-cpu-alloy-server alloy-alerts from Grafana" width="100%"></p>
<p align="center"><em>Step 8: email [FIRING:1] high-cpu-alloy-server alloy-alerts from Grafana</em></p>

> **What to notice:** subject `[FIRING:1] high-cpu-alloy-server alloy-alerts`, folder and rule `alloy-alerts > high-cpu-alloy-server`, `1 firing instances`.

### Errors we hit and how we fixed them

| Issue | Fix |
|---|---|
| **Contact point** box was empty | Create the contact point first (**View or create contact points -> Add contact point**), then select it |
| Test rule keeps firing while the threshold is low | Reset threshold to 80 and pending period to 5m after the test |
| State showed "Unknown" right after saving | Normal. It becomes Normal after the first evaluation (about 1 minute) |

---

## Full Alloy config explained

Alloy is built from **components** that pass data on with `forward_to`. The config contains no secret, so it is safe to share.

| Block / line | What it does |
|---|---|
| `prometheus.exporter.unix "host" { }` | Built-in node exporter: CPU, memory, disk, network |
| `discovery.relabel "host"` | Sets labels on the exporter's targets |
| `target_label = "job"`, `replacement = "integrations/node_exporter"` | The `job` name Grafana Cloud node dashboards expect |
| `target_label = "instance"`, `replacement = constants.hostname` | `instance` = server name (`ip-172-31-9-150`) |
| `prometheus.scrape "host"`, `scrape_interval = "60s"` | Collects metrics once a minute |
| `prometheus.remote_write "grafana_cloud"` | Pushes metrics to Grafana Cloud Prometheus |
| `sys.env("PROM_URL")`, `sys.env("PROM_USER")`, `sys.env("GC_TOKEN")` | URL, user ID and token via basic auth, read from the environment file |
| `local.file_match "varlogs"` | Finds `/var/log/*.log` and `/var/log/syslog`, with labels `job=varlogs`, `instance` |
| `loki.source.file "varlogs"` | Reads the files found above |
| `loki.write "grafana_cloud"` | Pushes logs to Loki; `LOKI_URL` must end with `/loki/api/v1/push` |

## Verification queries

| Purpose | Data source | Query | Expected |
|---|---|---|---|
| Target scraped? | `-prom` | `up` | `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1` |
| Quick connectivity | `-prom` | `node_load1` | A line graph |
| CPU % (Explore) | `-prom` | `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)` | Live CPU graph |
| CPU % (dashboard/alert) | `-prom` | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Single series |
| Memory % | `-prom` | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` | Live memory graph |
| All server logs | `-logs` | `{job="varlogs"}` | systemd, CRON, apt, sysstat lines |
| Logs without noise | `-logs` | `{job="varlogs"} != "ssm-agent"` | Same, minus AccessDenied lines |

On the server: `sudo journalctl -u alloy -n 20 --no-pager` should show only `level=info`.

## Troubleshooting log

<details>
<summary><b>All 15 errors in one table (click to expand)</b></summary>

| # | Step | Symptom | Root cause | Fix |
|---|---|---|---|---|
| 1 | 0 | Git push asked for a password | GitHub needs a token | Personal access token |
| 2 | 0 | `No such file or directory: notes/...` | Git drops empty folders | `mkdir -p notes screenshots` |
| 3 | 1 | Random org name | Auto-generated | Changed name and slug in Org Settings |
| 4 | 2 | Terminal would not paste | Terminal paste setting | Right-click paste, one command at a time |
| 5 | 2, 3, 6 | `ssh` hangs / times out | IP changed (my IP, or the server's public IP after stop/start) | Update the port-22 rule, use the new public IP |
| 6 | 2 | `E: Unable to locate package alloy` | `grafana.list` never created | Redo repo commands one by one, verify with `cat`, `apt-get update` |
| 7 | 4 | Old sample config still in file | Long paste did not save | `truncate -s 0` + `nano` |
| 8 | 4 | Check passed for the wrong reason | Sample config also contains `prometheus.remote_write` | Check `PROM_URL` |
| 9 | 5 | `405 Method Not Allowed` from `loki.write` | `LOKI_URL` missing `/loki/api/v1/push` | `sed` fix + restart |
| 10 | 6 | "No data" in Explore | Query not run or range too wide | Shift + Enter, 5 to 30 min |
| 11 | 6 | `ssm-agent AccessDenied` in logs | No IAM role for Systems Manager | Harmless, filter `!= "ssm-agent"` |
| 12 | 7 | CPU panel "No data" | No data source, query not run | Select `-prom`, Shift + Enter |
| 13 | 7 | Dashboard with the same name exists | Created a second dashboard | Add panels to the existing one |
| 14 | 7 | Logs panel red warning | Prometheus source for a Loki query | Switch to `-logs` |
| 15 | 8 | Contact point box empty | None created yet | Create `my-email` first |

</details>

**Handy diagnostic commands**

```bash
sudo systemctl status alloy --no-pager                         # is it running?
sudo journalctl -u alloy -n 20 --no-pager                      # last 20 log lines
sudo journalctl -u alloy -n 1 --no-pager -o cat | fold -w 90   # one full line, wrapped
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
sudo cut -d= -f1 /etc/default/alloy                            # variable names only
```

**Error codes seen here:** `401` bad or expired token, `403` token missing a scope, `404` wrong URL path, `405` method not allowed (Loki URL without its push path), `429` quota or rate limit.

## Security practices

- The access token never goes into Git. It lives only in `/etc/default/alloy` (mode `600`) and in a private file on the laptop.
- The config reads secrets with `sys.env("NAME")`, so `config.alloy` is safe to share.
- Before every push: `grep -rn "glc_" . --exclude-dir=.git`.
- The `.pem` key is `chmod 400` and never committed.
- SSH is limited to **My IP**; no other port is open.
- Token scopes are Read and Write only, with no Delete.
- Stayed on **Cloud Free**, no card added.

## Cost control and cleanup

- Free tier instance and free Grafana Cloud plan.
- When not working: **EC2 -> Instances -> Instance state -> Stop** (never *Terminate*). The public IP changes after a restart; Alloy starts by itself.
- While the server is stopped the alert may show *No data*; pause the rule if the emails bother you.
- When the project is finished: terminate the instance, delete the access policy and token, remove the security-group rule.

## Key learnings

- After a config change, restart and then check **status and logs**. `active (running)` is not proof that data arrives.
- The URL path decides success: `/api/prom/push` for Prometheus, `/loki/api/v1/push` for Loki.
- Verify with data (`up`), not only with service status.
- The data source decides the query language: PromQL for Prometheus, LogQL for Loki.
- Start with a short test query and short time ranges.
- Alerts need a query, a condition and a contact point. Test them, then restore the real values.
- Paste one command at a time into a remote terminal.

## Reproduce checklist

- [ ] Step 0: public GitHub repo, local folder with `notes/` and `screenshots/`, first push
- [ ] Step 1: Grafana Cloud Free account, rename org/slug, launch the stack
- [ ] Step 2: launch EC2 Ubuntu 24.04 (key pair, SSH from My IP), SSH in, add Grafana apt repo, install and enable Alloy
- [ ] Step 3: Prometheus URL + user ID, Loki URL + user ID, access policy `alloy-agent` and a token (copy once)
- [ ] Step 4: five variables in `/etc/default/alloy`, `chmod 600`, write `config.alloy`, `alloy fmt`, `usermod -aG adm alloy`
- [ ] Step 5: `systemctl restart alloy`, check status **and** `journalctl`, fix any 4xx/405
- [ ] Step 6: `up` = 1 and `{job="varlogs"}` in Explore
- [ ] Step 7: dashboard with CPU, memory and logs panels
- [ ] Step 8: contact point, CPU alert, test, restore values
- [ ] Before each push: `grep -rn "glc_" . --exclude-dir=.git`
- [ ] When done: stop or terminate the instance, delete the token

## Next steps

- More alerts: disk, memory, and an `up == 0` instance-down alert; import dashboard ID 1860.
- Study HTTP status codes (200, 401, 403, 404, 429, 500, 502, 503, 504).
- Learn traces and Grafana Tempo (OpenTelemetry/OTLP, an `otelcol` pipeline in Alloy).
- Automate the server setup with Terraform and Ansible.

---

**Author:** Jhansi ([GitHub: Jhansi-112](https://github.com/Jhansi-112))
