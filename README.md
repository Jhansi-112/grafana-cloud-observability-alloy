# Observability with Grafana Cloud: Metrics, Logs and Alerts using Grafana Alloy

> **One-line pitch:** a working observability pipeline, built and debugged by hand, from an AWS EC2 server to dashboards and email alerts in Grafana Cloud.
>
> Monitoring an AWS EC2 Ubuntu server end to end: **Grafana Alloy** collects metrics and logs, pushes them to **Grafana Cloud** (Prometheus + Loki), and I visualise them on a dashboard and get an **email alert** when CPU is high.

![Grafana Cloud](https://img.shields.io/badge/Grafana%20Cloud-F46800?logo=grafana&logoColor=white)
![Alloy](https://img.shields.io/badge/Grafana%20Alloy-1.22.1-orange)
![Prometheus](https://img.shields.io/badge/Prometheus-metrics-E6522C?logo=prometheus&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-logs-F5A800)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)
![AWS EC2](https://img.shields.io/badge/AWS-EC2%20Ubuntu%2024.04-232F3E?logo=amazonaws&logoColor=white)

---

## Project at a glance

| | |
|---|---|
| **Goal** | Know whether a server is healthy *after* deployment: collect metrics and logs, see them on a dashboard, get an email when CPU is high |
| **Stack** | AWS EC2 (Ubuntu 24.04), Grafana Alloy 1.22.1, Grafana Cloud (Prometheus + Loki + Grafana), PromQL, LogQL, Git/GitHub |
| **Region** | AWS `ap-south-1` (Mumbai) |
| **Duration** | 9 steps (0 to 8), done one step at a time, each one documented and pushed to GitHub |
| **Cost** | About 0 USD: EC2 free tier + Grafana Cloud Free plan, no credit card on Grafana |
| **Outcome** | `EC2 -> Alloy -> Grafana Cloud -> Explore / Dashboard / Email alert` proven with real data; 15 real errors found and fixed (see [Troubleshooting](#7-troubleshooting-log-all-errors-in-one-place)) |

---

## Table of contents

1. [Project overview](#1-project-overview)
2. [Architecture](#2-architecture) (ASCII, Mermaid flowchart, request-flow sequence diagram)
3. [End-to-end flow](#3-end-to-end-flow)
4. [Tools used](#4-tools-used)
5. [Repository structure and prerequisites](#5-repository-structure-and-prerequisites)
6. [Step-by-step implementation (Steps 0 to 8)](#6-step-by-step-implementation)
7. [Troubleshooting log](#7-troubleshooting-log-all-errors-in-one-place)
8. [Full Alloy config, line by line](#8-full-alloy-config-line-by-line)
9. [Verification queries (PromQL and LogQL)](#9-verification-queries-promql-and-logql)
10. [Alert rule details](#10-alert-rule-details)
11. [Security practices](#11-security-practices)
12. [Cost control and clean-up](#12-cost-control-and-clean-up)
13. [Key learnings](#13-key-learnings)
14. [How to reproduce this project (checklist)](#14-how-to-reproduce-this-project-checklist)
15. [Next steps](#15-next-steps)

---

## 1. Project overview

A DevOps engineer has to know that an application is healthy after it is deployed. This project builds a small but real monitoring pipeline:

| Goal | How it was done |
|---|---|
| Collect server metrics (CPU, memory, disk) | Alloy's built-in unix exporter, scraped every 60 s |
| Collect server logs | Alloy tails files in `/var/log` |
| Store and query them | Grafana Cloud Prometheus (PromQL) and Loki (LogQL) |
| See them | A Grafana dashboard `alloy-server-health` with CPU, memory and logs panels |
| Get warned | Alert rule `high-cpu-alloy-server` that sends an email |

**What I proved:** the full path `EC2 server -> Alloy -> Grafana Cloud -> Explore / Dashboard / Alert` works, and I fixed every error I hit on the way (they are listed with their fixes below).

### Workflow

Each step was documented in `notes/` and pushed to GitHub as its own commit, so the repo history follows the project from Step 0 to Step 8.

### What this project proves

- I can **install and run a production-style agent** (Grafana Alloy) on a cloud Linux server with systemd.
- I can **collect metrics and logs** and ship them to a managed backend (Prometheus and Loki in Grafana Cloud).
- I keep **secrets out of config and Git** (`/etc/default/alloy` with mode 600, read through `sys.env`).
- I can **verify with data**, not only with service status (`up = 1`, LogQL in Explore).
- I can **debug from logs**: I found a `405 Method Not Allowed` on Loki and fixed it by reading the full journal line.
- I can **visualise and alert**: a three-panel dashboard and an email alert that I tested until it fired.
- I **document** my work: each step has its own note in `notes/`, pushed to GitHub as its own commit.

## 2. Architecture

```
 AWS EC2 (Ubuntu 24.04, ap-south-1)                    Grafana Cloud (stack: jhansidevopspro)
┌──────────────────────────────────────┐   HTTPS push   ┌──────────────────────────────────────┐
│ Grafana Alloy 1.22.1                  │ ─────────────► │ Prometheus  (metrics, PromQL)        │
│  prometheus.exporter.unix             │  /api/prom/push│                                      │
│   -> discovery.relabel                │                │ Loki        (logs, LogQL)            │
│   -> prometheus.scrape (60s)          │                │                                      │
│   -> prometheus.remote_write          │ ─────────────► │ Grafana     (Explore, dashboard,     │
│  local.file_match /var/log            │  /loki/api/v1/ │              alert rules, email)     │
│   -> loki.source.file -> loki.write   │      push      └──────────────────────────────────────┘
│ Secrets in /etc/default/alloy (600)   │
└──────────────────────────────────────┘
          ▲  SSH (key pair, port 22)
          │
   My laptop: WSL Ubuntu  ->  notes + git push -> GitHub repo
```

Alloy connects **outwards** to Grafana Cloud, so no inbound port is needed for it. Only SSH (22) is open on the server, for me.

```mermaid
flowchart LR
  subgraph LAPTOP[Laptop: WSL Ubuntu]
    W[Terminal + notes + git]
  end
  subgraph EC2[AWS EC2 Ubuntu 24.04]
    A1[prometheus.exporter.unix] --> A2[discovery.relabel] --> A3[prometheus.scrape 60s] --> A4[prometheus.remote_write]
    B1[local.file_match /var/log] --> B2[loki.source.file] --> B3[loki.write]
    S[(/etc/default/alloy 600)] -.sys.env.-> A4
    S -.sys.env.-> B3
  end
  subgraph GC[Grafana Cloud]
    P[(Prometheus)]
    L[(Loki)]
    G[Grafana: Explore, Dashboard, Alerts]
  end
  W -- SSH 22 --> EC2
  W -- git push --> GH[GitHub repo]
  A4 -- HTTPS /api/prom/push --> P
  B3 -- HTTPS /loki/api/v1/push --> L
  P --> G
  L --> G
  G -- email --> M[Inbox]
```

### Request flow (what happens every 60 seconds)

```mermaid
sequenceDiagram
  autonumber
  participant OS as EC2 server (CPU, RAM, disk, /var/log)
  participant AL as Grafana Alloy
  participant ENV as /etc/default/alloy (secrets, mode 600)
  participant P as Grafana Cloud Prometheus
  participant L as Grafana Cloud Loki
  participant GF as Grafana (Explore, Dashboard, Alerts)
  participant ME as Me (email)
  loop every 60 s
    AL->>OS: unix exporter reads CPU, memory, disk
    AL->>ENV: sys.env(PROM_URL, PROM_USER, GC_TOKEN)
    AL->>P: HTTPS POST /api/prom/push (basic auth)
    P-->>AL: 200 OK
  end
  loop continuously
    AL->>OS: tail /var/log/*.log and syslog
    AL->>L: HTTPS POST /loki/api/v1/push (basic auth)
    L-->>AL: 204 (or 405 if the URL path is wrong)
  end
  GF->>P: PromQL (up, CPU %, memory %)
  GF->>L: LogQL ({job="varlogs"})
  GF->>GF: alert rule evaluates CPU every 1m
  GF-->>ME: [FIRING:1] high-cpu-alloy-server email
```

## 3. End-to-end flow

1. The unix exporter inside Alloy reads CPU, memory and disk from the EC2 server.
2. `discovery.relabel` sets the labels `job` and `instance`.
3. `prometheus.scrape` collects them every 60 seconds and `prometheus.remote_write` pushes them to Grafana Cloud Prometheus.
4. In parallel, `local.file_match` finds files in `/var/log`, `loki.source.file` reads them and `loki.write` pushes them to Loki.
5. Both writers log in with a user ID and an access token read from `/etc/default/alloy`.
6. In Grafana, **Explore** proves the data arrived (`up`, `{job="varlogs"}`).
7. The dashboard `alloy-server-health` shows CPU, memory and logs.
8. The alert rule `high-cpu-alloy-server` evaluates CPU every minute and emails me when it is above 80%.

## 4. Tools used

| Tool | Version | Purpose | Why chosen |
|---|---|---|---|
| AWS EC2 | Ubuntu Server 24.04 LTS, t3.micro / t2.micro | The server being monitored | Free tier; a real server gives real metrics and logs |
| Grafana Alloy | 1.22.1 (apt) | One agent that collects metrics and logs and pushes them out | Replaces Node Exporter + Promtail; outbound HTTPS only, no inbound port |
| Grafana Cloud (Free plan) | Managed | Hosts Grafana, Prometheus (metrics), Loki (logs) | No backend to run or pay for |
| Prometheus / PromQL | Managed | Metric storage and query language | Industry standard for metrics |
| Loki / LogQL | Managed | Log storage and query language | Same label model as Prometheus |
| Grafana Explore, Dashboards, Alerting | Managed | Query, visualise, alert | One place for all three |
| systemd (`systemctl`, `journalctl`) | Ubuntu 24.04 | Run Alloy as a service, read its logs | Standard on Linux servers |
| SSH + key pair `alloy-key` | OpenSSH | Remote login to EC2 | Key-based, port 22 limited to My IP |
| Windows + WSL Ubuntu, Git, GitHub | - | Terminal, notes, version control | Everyday DevOps workstation |

**Theory in short**

- **Observability = metrics + logs + traces.** Metrics say *something is wrong*, logs say *what happened*, traces say *where it is slow* (Prometheus, Loki, Tempo). Grafana only visualises; it stores nothing.
- **Each backend needs three things:** a URL, a numeric user ID and an access token.
- **Rule from class:** after every config change, restart the service and then check status **and** logs.
- Traces/Tempo and HTTP status codes were covered as theory only (see [Next steps](#15-next-steps)).

---

## 5. Repository structure and prerequisites

```
grafana-cloud-observability-alloy/
├── README.md                              # this portfolio
├── push-to-github.md                      # how to publish it
├── screenshots/                           # 18 redacted and annotated step screenshots (red boxes mark the key lines)
└── notes/                                 # one note per step, pushed during the project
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

**Prerequisites**

| Need | Detail |
|---|---|
| AWS account | Free tier, permission to launch EC2 in `ap-south-1` |
| Grafana account | Free at <https://grafana.com> (no credit card) |
| GitHub account | For the repo and a personal access token (classic, `repo`) |
| Laptop | Windows with WSL Ubuntu (or any Linux/macOS terminal), Git, SSH |
| Email | Any inbox, for the alert contact point |
| Basics | Linux shell, `nano`, `systemctl`, reading logs |

---

## 6. Step-by-step implementation

> **How to read the screenshots:** the **red boxes with numbers** mark the important command or result in each image. Under every screenshot, *What the screenshot shows* explains box 1, 2, 3 in the same order. Black bars hide private values (email, public IPs, token-related and personal details).
>
> Placeholders: `<PUBLIC_IP>` is the EC2 public IP (it changes on every stop and start), `<PROM_URL>`, `<LOKI_URL>`, `<PROM_USER>`, `<LOKI_USER>` and `<TOKEN>` are my private values. Real secrets are never in this repo.

### Step 0: Workspace and GitHub setup

**Goal:** a repo to hold notes, so every step is documented and pushed.

**What we did:** created a local folder with `notes/` and `screenshots/`, turned it into a Git repository, connected it to the empty GitHub repo, made the first commit, then wrote the Step 0 note and pushed it.

**Commands**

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

GitHub repo: `grafana-cloud-observability-alloy` (public, created with no README, `.gitignore` or licence).

![Step 0: `git init`, remote, first push and the Step 0 notes commit in WSL (email line hidden)](screenshots/step-00-git-setup.jpg)
*Step 0: `git init`, remote, first push and the Step 0 notes commit in WSL (email line hidden)*

**What the screenshot shows**

1. `git init` creates the empty repository (`Initialized empty Git repository`). The `git config --global user.email` line is hidden with a black bar.
2. `git remote add origin https://github.com/Jhansi-112/grafana-cloud-observability-alloy.git` connects the folder to the GitHub repo (`git remote -v` below it confirms fetch and push URLs).
3. `git add . && git commit -m "Initial commit" && git push -u origin main` makes the first commit (`[main (root-commit) 45e29df]`) and pushes it.
4. `* [new branch] main -> main`: the first push created the `main` branch on GitHub.
5. `git commit -m "Step 0: workspace setup notes"` commits the first note, `notes/step-00-workspace-setup.md` (commit `65e10e7`).
6. `45e29df..65e10e7  main -> main`: the second push succeeded, so the note is on GitHub.


**Errors we hit and how we fixed them**

| Issue | Cause | Fix |
|---|---|---|
| GitHub asked for a password on `git push` | GitHub no longer accepts passwords | Used a **personal access token** (classic, `repo` scope) as the password |
| `notes/step-00-workspace-setup.md: No such file or directory` after removing a notes file with `git rm` | Git does not keep empty folders, so removing the only file in `notes/` made the folder disappear | `mkdir -p notes screenshots`, then wrote the file again |

---

### Step 1: Create the Grafana Cloud account

**Goal:** get a stack that stores metrics, logs and traces.

**What we did:** signed up, fixed the organisation name, opened the stack and checked that the account is on the free plan.

**Commands:** none, everything in this step was done in the Grafana web UI.

1. Signed up at <https://grafana.com> with my GitHub account (`Jhansi-112`) on the **Free** plan, with no credit card.
2. Renamed the organisation to `jhansi112` with slug `jhansidevopspro` (**Org Settings**). The stack URL became `https://jhansidevopspro.grafana.net`.
3. Clicked **Launch** next to the stack and confirmed the Grafana home page opened.
4. Checked **Plan details**: it showed *Cloud Trial* (14 days) and **Cloud Free** as the current plan. Nothing was charged.

![Step 1: Grafana Cloud Portal with the stack `jhansidevopspro`](screenshots/step-01-grafana-cloud-portal.jpg)
*Step 1: Grafana Cloud Portal with the stack `jhansidevopspro`*

**What the screenshot shows**

1. The stack `jhansidevopspro` and its URL `https://jhansidevopspro.grafana.net` in the portal.
2. The **Launch** button that opens the Grafana instance.
3. The organisation selector now shows `jhansi112` (renamed from the random name).
4. The blue banner `You have 14 days with unlimited usage`, the trial that sits on top of the Free plan.


![Step 1: Grafana home page after clicking Launch](screenshots/step-01-grafana-home.jpg)
*Step 1: Grafana home page after clicking Launch*

**What the screenshot shows**

1. The browser is on `jhansidevopspro.grafana.net`, so the stack is live.
2. `Welcome to Grafana Cloud.` home page.
3. Both alert indicators read `All clear` (no alert rules exist yet).


**Errors we hit and how we fixed them**

| Issue | Fix |
|---|---|
| The account was created with a random organisation name (`microweevil2845`) | Changed Organisation Name and Slug in Org Settings. The stack URL followed. |
| Unsure whether the account was on a paid plan | Compared **Plan details** with **Compare plans**. Cloud Free was the current plan, so no upgrade was needed. |


---

### Step 2: Launch EC2 and install Grafana Alloy

**Goal:** a server to monitor, with Alloy installed on it.

**What we did:** launched an Ubuntu EC2 instance, fixed the key-file permission, logged in over SSH, added Grafana's apt repository and installed Alloy as a systemd service.

**Part A: Launch the server in the AWS Console**

| Setting | Value |
|---|---|
| Region | Asia Pacific (Mumbai) `ap-south-1` |
| Name | `alloy-server` |
| Image | Ubuntu Server 24.04 LTS (free tier eligible) |
| Instance type | Free-tier eligible (t3.micro / t2.micro) |
| Key pair | `alloy-key` (RSA, `.pem`) |
| Network | Allow SSH, source **My IP** |
| Storage | 8 GB (default) |

**Part B: Connect from WSL**

**Commands**

```bash
mkdir -p ~/.ssh
cp "/mnt/c/Users/<windows-user>/Downloads/alloy-key.pem" ~/.ssh/   # quotes needed: the folder name has a space
chmod 400 ~/.ssh/alloy-key.pem
ls -l ~/.ssh/alloy-key.pem                                         # should show -r--------
ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>
```

Prompt changed to `ubuntu@ip-172-31-9-150:~$`, so I was inside the server.

![Step 2: EC2 instance `alloy-server` (t3.micro) running, 3/3 status checks passed](screenshots/step-02-ec2-instance-running.jpg)
*Step 2: EC2 instance `alloy-server` (t3.micro) running, 3/3 status checks passed*

**What the screenshot shows**

1. Row `alloy-server`: instance state **Running**, type `t3.micro`, status check `3/3 checks passed`.
2. Region selector `Asia Pacific (Mumbai)`, matching `ap-south-1`.
3. The detail pane for the same instance (`alloy-server`). The public IP is hidden with a black bar.


![Step 2: first SSH login to the server (Windows folder path and public IP hidden)](screenshots/step-02-ssh-connect.jpg)
*Step 2: first SSH login to the server (Windows folder path and public IP hidden)*

**What the screenshot shows**

1. `chmod 400 ~/.ssh/alloy-key.pem` makes the key readable only by me. (The black bar above it hides the `cp` command with a Windows path.)
2. `ls -l` shows `-r--------`, so the permission is correct.
3. `ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>` (IP hidden). The first-time fingerprint question was answered `yes`, then the host was added to known hosts.
4. `Welcome to Ubuntu 24.04.5 LTS`: the login worked and the server runs Ubuntu 24.04.
5. The terminal title changed to `ubuntu@ip-172-31-9-150`, so I am now inside the server.


**Part C: Install Alloy (run on the server, one command at a time)**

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

**Result:** Alloy **1.22.1** `active (running)` and enabled on boot. Config lives in `/etc/alloy/config.alloy`, secrets go in `/etc/default/alloy`.

![Step 2: `apt-get install alloy` (1.22.1-1), `systemctl enable --now alloy` and `active (running)`](screenshots/step-02-alloy-install-status.jpg)
*Step 2: `apt-get install alloy` (1.22.1-1), `systemctl enable --now alloy` and `active (running)`*

**What the screenshot shows**

1. apt downloads `alloy amd64 1.22.1-1` (179 MB) from `apt.grafana.com`: the Grafana repository works.
2. `sudo systemctl enable --now alloy` creates the symlink that starts Alloy now and on every boot.
3. `sudo systemctl status alloy`: `Loaded ... enabled` and `Active: active (running)`. The log ends with `Alloy starting in Default Engine mode`.


**What each command does**

| Command | Purpose |
|---|---|
| `chmod 400` | SSH refuses a key file that other users can read |
| `ssh -i <key> ubuntu@<ip>` | Remote terminal; `ubuntu` is the default user on Ubuntu EC2 |
| `gpg --dearmor` + `tee keyrings/grafana.gpg` | Saves Grafana's signing key so apt can verify the package |
| `grafana.list` | Tells apt where Grafana's packages are |
| `systemctl enable --now` | Start now **and** on every reboot |

**Errors we hit and how we fixed them**

| Issue | Cause | Fix |
|---|---|---|
| Terminal would not paste (Ctrl+Shift+V did nothing) | Terminal window paste settings | Closed the window, reconnected with `ssh`, used right-click to paste, and ran commands one at a time |
| `ssh` hung (timeout) | The security group allowed SSH only from the old IP after my network changed | Edited the **inbound rule for port 22** in the instance's security group (Source: My IP) and retried. Used `ssh -o ConnectTimeout=10 ...` so it fails fast instead of hanging. |
| `E: Unable to locate package alloy` | A multi-line paste ran the repo commands but the repo file was never created (`cat /etc/apt/sources.list.d/grafana.list` said *No such file*) | Redid the repository steps **one command at a time**, confirmed the file with `cat`, ran `apt-get update`, then installed |
| Windows folder name showed in the `cp` command | Only a path on my laptop | Not a problem. Used `clear` before screenshots. The name never appears on the server, Grafana or GitHub. |


---

### Step 3: Get the Prometheus and Loki URLs, user IDs and token

**Goal:** collect what Alloy needs to log in to Grafana Cloud. No server command changes here.

**What we did:** copied the URLs and user IDs from the Grafana Cloud portal, created an access policy and a token, saved them in a private file outside Git, then committed and pushed the Step 3 note.

1. On grafana.com, opened the stack, **Details** on the **Prometheus** card, and noted the **Remote Write Endpoint** (ends `/api/prom/push`) and the numeric **user / instance ID**.
2. **Details** on the **Loki** card: noted the **URL** and its own numeric **user ID**.
3. **Security -> Access Policies -> Create access policy**: name `alloy-agent`, realm = my stack, scopes **Read and Write** for metrics, logs and traces (no Delete).
4. **Add token** on the policy, copied it immediately (starts with `glc_`, shown once).
5. Saved the five values in a private file on my laptop, **outside** the Git repo:

```
PROM_URL=...
PROM_USER=...
LOKI_URL=...
LOKI_USER=...
GC_TOKEN=...
```

Checked the repo has no token before pushing:

```bash
grep -rn "glc_" . --exclude-dir=.git || echo "no token found, safe"
```

**Errors we hit and how we fixed them**

| Issue | Fix |
|---|---|
| SSH hung when I came back later | EC2's public IP changes after stop/start (no Elastic IP). Copied the new IP from the console and re-checked the security group. |
| Wanted short DevOps-style names | Used `alloy-agent` for the policy and `alloy-agent-token` for the token |

**Lessons:** the token is shown only once (create a new one if lost). Wrong URL path gives 404, wrong token 401, missing scope 403. One token works for all signals, but each service has its own URL and user ID.

**Commit and push the Step 3 notes:**

```bash
git add notes/step3-grafana-cloud-credentials.md
git commit -m "Add Step 3 notes for Grafana Cloud credentials"
git push
```

![Step 3: notes committed and pushed to GitHub, then reconnecting to the server over SSH (public IP and ticket label hidden)](screenshots/step-03-git-commit-push-notes.jpg)
*Step 3: notes committed and pushed to GitHub, then reconnecting to the server over SSH (public IP and ticket label hidden)*

**What the screenshot shows**

1. `git add notes/step3-grafana-cloud-credentials.md` stages the note (`git status` below shows `new file`).
2. `git commit -m "... Add Step 3 notes for Grafana Cloud credentials"` creates commit `ad37e3a` with 1 file changed. A leftover ticket label was hidden with a black bar.
3. `git push` uploads the commit.
4. `b52e11f..ad37e3a  main -> main`: GitHub accepted the push.
5. `ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>` (IP hidden): reconnecting to the server on a later day with the new public IP (login banner shows `Fri Dec 18`).



---

### Step 4: Write the Alloy configuration

**Goal:** tell Alloy what to collect, where to send it, and how to authenticate.

**What we did:** (a) stored the secrets in `/etc/default/alloy` and locked the file, (b) wrote the Alloy config, (c) checked the syntax and gave the `alloy` user permission to read `/var/log`.

**Commands** are in the three blocks below (4a, 4b, 4c).

**4a. Reconnect and add the secrets (on the server)**

```bash
ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>
sudo systemctl status alloy
sudo nano /etc/default/alloy          # keep existing lines, add the five below at the end
```

```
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

![Step 4a: `chmod 600` and `cut -d= -f1` on `/etc/default/alloy` (variable names only; client IP in the login banner hidden)](screenshots/step-04-secrets-file-permissions.jpg)
*Step 4a: `chmod 600` and `cut -d= -f1` on `/etc/default/alloy` (variable names only; client IP in the login banner hidden)*

**What the screenshot shows**

1. `systemctl status alloy` before changing anything: `active (running)`.
2. `sudo nano /etc/default/alloy` opens the environment file to add the five variables.
3. `sudo chmod 600 /etc/default/alloy` makes the file readable only by root. (A few earlier lines are garbled by a bad paste; the box marks the command that was run correctly.)
4. `sudo cut -d= -f1 /etc/default/alloy` prints only the variable names, never the values, so the token stays hidden. The top of the output is the file's own comments.


**4b. Back up and write `/etc/alloy/config.alloy`**

```bash
sudo cp /etc/alloy/config.alloy /etc/alloy/config.alloy.bak
sudo truncate -s 0 /etc/alloy/config.alloy
sudo nano /etc/alloy/config.alloy     # paste the config below, Ctrl+O, Enter, Ctrl+X
```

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

**4c. Validate and give Alloy permission to read logs**

```bash
sudo grep -c "PROM_URL" /etc/alloy/config.alloy          # must print 1 (new config is saved)
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
sudo usermod -aG adm alloy                               # lets the alloy user read /var/log
```

**How the config works**

| Pipeline | Components |
|---|---|
| Metrics | `prometheus.exporter.unix` (CPU, memory, disk) -> `discovery.relabel` (sets `job` and `instance`) -> `prometheus.scrape` (60 s) -> `prometheus.remote_write` |
| Logs | `local.file_match` (finds files) -> `loki.source.file` (reads them) -> `loki.write` |
| Secrets | Not in the config. Read from `/etc/default/alloy` with `sys.env("NAME")` |

**Errors we hit and how we fixed them**

| Issue | Cause | Fix |
|---|---|---|
| After pasting the config, `head -5` still showed `// Sample config for Alloy` | The long heredoc paste did not save; the old sample config was still in the file | `sudo truncate -s 0 /etc/alloy/config.alloy`, then edited with `sudo nano` and saved with Ctrl+O, Enter, Ctrl+X |
| `grep -c "prometheus.remote_write"` printed `1` even though the file was the sample | The sample config also contains `prometheus.remote_write`, so it is a bad check | Checked for `PROM_URL` instead. It printed `0` (old file), then `1` after the fix. |

**Result:** `PROM_URL` count `1` and `syntax OK`. No restart yet (that is Step 5).

![Step 4c: old sample config found, `truncate`, rewrite, `PROM_URL` count `1` and `syntax OK`](screenshots/step-04-config-validate.jpg)
*Step 4c: old sample config found, `truncate`, rewrite, `PROM_URL` count `1` and `syntax OK`*

**What the screenshot shows**

1. `sudo cat /etc/alloy/config.alloy | head -5` still shows `// Sample config for Alloy.`: my pasted config was **not** saved.
2. `grep -c "prometheus.remote_write"` prints `1`, but this is a misleading check because the sample file also contains that text.
3. `grep -c "PROM_URL"` prints `0` (twice): the new config is definitely not in the file.
4. `sudo truncate -s 0 /etc/alloy/config.alloy` empties the file, then it was rewritten with `sudo nano`.
5. `grep -c "PROM_URL"` now prints `1`: the new config is saved.
6. `sudo alloy fmt ... && echo "syntax OK"` prints `syntax OK`. (Note: the same check also said `syntax OK` earlier on the old sample file, so syntax OK alone does not prove the right file is there.)



---

### Step 5: Restart Alloy and check it

**Goal:** make Alloy load the new config and secrets (it reads them only at start), then confirm it really sends data.

**What we did:** restarted Alloy, found a `405` error in the journal although the service was `active (running)`, corrected `LOKI_URL`, restarted again and confirmed clean logs.

**Commands**

```bash
sudo systemctl restart alloy
sudo systemctl status alloy --no-pager
sudo journalctl -u alloy -n 20 --no-pager
```

The status was `active (running)`, but the logs had errors. Read the full line:

```bash
sudo journalctl -u alloy -n 1 --no-pager -o cat | fold -w 90
```

```
level=error msg="final error sending batch, no retries left, dropping data"
component_id=loki.write.grafana_cloud ... host=logs-prod-028.grafana.net status=405
error="server returned HTTP status 405 Method Not Allowed (405)"
```

**Root cause:** `LOKI_URL` in `/etc/default/alloy` did not end with `/loki/api/v1/push`, so Loki rejected the request.

**Fix:**

```bash
sudo sed -i 's|^LOKI_URL=.*|LOKI_URL="https://logs-prod-028.grafana.net/loki/api/v1/push"|' /etc/default/alloy
sudo grep LOKI_URL /etc/default/alloy         # prints only the URL, not the token
sudo systemctl restart alloy
sleep 20
sudo journalctl -u alloy -n 3 --no-pager -o cat | fold -w 90
```

**Result:** only `level=info` lines, and Alloy began tailing files (`start tailing file ... /var/log/dpkg.log`, `/var/log/kern.log`).

![Step 5: the `405 Method Not Allowed` error, the `sed` fix, restart and clean `level=info` logs](screenshots/step-05-loki-405-error-and-fix.jpg)
*Step 5: the `405 Method Not Allowed` error, the `sed` fix, restart and clean `level=info` logs*

**What the screenshot shows**

1. `journalctl -u alloy -n 1 -o cat | fold -w 90` shows `level=error msg="final error sending batch, no retries left, dropping data"` from `loki.write.grafana_cloud`, `host=logs-prod-028.grafana.net status=405` (`405 Method Not Allowed`).
2. `sudo sed -i 's|^LOKI_URL=.*|LOKI_URL="https://logs-prod-028.grafana.net/loki/api/v1/push"|' /etc/default/alloy` rewrites the URL with the full push path.
3. `sudo grep LOKI_URL /etc/default/alloy` confirms the new value ends with `/loki/api/v1/push` (only that line is printed, not the token).
4. `sudo systemctl restart alloy` (the first attempt was garbled by a paste and was typed again), then `sleep 20` to give Alloy time to start.
5. The last 3 log lines are all `level=info`: `peers changed`, then `start tailing file ... /var/log/dpkg.log` and `/var/log/kern.log`. The error is gone.


**Errors we hit and how we fixed them:** the `405` above (cause: `LOKI_URL` had no `/loki/api/v1/push`; fix: `sed` + restart). See also [Troubleshooting #9](#7-troubleshooting-log-all-errors-in-one-place).

**Lesson:** a service can be `active (running)` and still drop data. **Always read the logs after a restart.**


---

### Step 6: Verify metrics and logs in Grafana Explore

**Goal:** prove the data really arrives in Grafana Cloud.

**What we did:** started the server again, reconnected, checked Alloy, then ran PromQL and LogQL queries in Grafana Explore.

**Commands**

The server had been stopped overnight, so I reconnected with its new IP:

```bash
ssh -i ~/.ssh/alloy-key.pem ubuntu@<NEW_PUBLIC_IP>
sudo systemctl status alloy --no-pager
```

Alloy status after the next day's reconnect (`active (running)`, tailing `/var/log` files, WAL replayed):

![Alloy `active (running)` after reconnecting, with only `level=info` lines (client IP in the login banner hidden)](screenshots/step-05-alloy-running-no-errors.jpg)
*Alloy `active (running)` after reconnecting, with only `level=info` lines (client IP in the login banner hidden)*

**What the screenshot shows**

1. `sudo systemctl status alloy --no-pager` after reconnecting on the next day (`Sat Dec 19`).
2. `Loaded ... enabled` and `Active: active (running) since Sat 2026-12-19 08:25:21 UTC`: Alloy started by itself after the server was started again.
3. Every log line is `level=info`: `now listening for http traffic` and many `start tailing file` lines for `/var/log` files.
4. The last line is `Done replaying WAL`: the metrics write-ahead log was replayed, so metrics sending resumed.


Then in `https://jhansidevopspro.grafana.net` -> **Explore**:

| Check | Data source | Mode | Query | Result |
|---|---|---|---|---|
| Is the server reporting? | `grafanacloud-jhansidevopspro-prom` | Code | `up` | `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1` |
| CPU usage | `-prom` | Code | `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)` (range: last 30 min) | Live CPU graph |
| Server logs | `grafanacloud-jhansidevopspro-logs` | Code | `{job="varlogs"}` (range: last 1 hour) | Log lines from systemd, CRON, apt, sysstat with labels `instance` and `job` |
| Hide noise | `-logs` | Code | `{job="varlogs"} != "ssm-agent"` | Same logs without ssm-agent lines |

Press **Shift + Enter** to run a query.

![Step 6: CPU query in Explore (`-prom`, Code mode, last 30 minutes)](screenshots/step-06-explore-cpu-query.jpg)
*Step 6: CPU query in Explore (`-prom`, Code mode, last 30 minutes)*

**What the screenshot shows**

1. The PromQL query `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)`.
2. Time range set to `30m`.
3. **Code** mode is selected (the query is typed, not built with the Builder).
4. Data source `grafanacloud-jhansidevopspro-prom` (Prometheus). The graph is only partly visible in this screenshot.


![Step 6: `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1`](screenshots/step-06-explore-up-equals-1.jpg)
*Step 6: `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1`*

**What the screenshot shows**

1. The tooltip at `2026-12-19 14:08:00` shows `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} 1`: the server is reporting (**1 = up**).
2. Time range `15m`.
3. Data source `grafanacloud-jhansidevopspro-prom`.


![Step 6: LogQL `{job="varlogs"}` in the `-logs` data source, with the log volume histogram](screenshots/step-06-explore-loki-logs.jpg)
*Step 6: LogQL `{job="varlogs"}` in the `-logs` data source, with the log volume histogram*

**What the screenshot shows**

1. The LogQL query `{job="varlogs"}`.
2. Time range `1h`.
3. The **Logs volume** legend counts lines by level (`debug` 712, `error` 15, `info` 169, `trace` 2, `unknown` 1.86 K): logs from the server reached Loki. The individual log lines are below the visible area.
4. Data source `grafanacloud-jhansidevopspro-logs` (Loki).


**Errors we hit and how we fixed them**

| Issue | Cause | Fix |
|---|---|---|
| "No data" / no **Run query** button | Query had not run, time range too wide, button hidden in this Grafana version | Used **Shift + Enter** or the refresh icon, set range to 5 to 30 minutes, set auto-refresh to 5s or 10s |
| Graph looked empty at first | Range 08:30 to 14:00 was too wide and CPU is almost 0 on an idle server | Changed the range to **Last 30 minutes** |
| Log lines with `AccessDenied` from `amazon-ssm-agent` | The pre-installed AWS Systems Manager agent has no IAM role. **Not an Alloy problem.** It also proves Alloy ships every line in `/var/log`. | Ignored it and filtered with `!= "ssm-agent"` |
| `fwupd` error about `/sys/power/mem_sleep` | EC2 has no sleep mode | Harmless, ignored |

**Result:** pipeline proven end to end: **EC2 -> Alloy -> Grafana Cloud (Prometheus and Loki) -> Explore.**


---

### Step 7: Build the dashboard

**Goal:** keep CPU, memory and logs on one page. Dashboard name: **`alloy-server-health`**.

**What we did:** built a dashboard with three panels (CPU, memory, logs) from the same queries used in Explore.

**Commands:** none on the server. The queries are in the table below.

Path: **Dashboards -> New -> New dashboard -> Add visualization**.

| Panel | Data source | Query | Visualization | Title |
|---|---|---|---|---|
| 1 | `-prom` | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Time series | `CPU usage %` |
| 2 | `-prom` | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` | Time series | `Memory usage %` |
| 3 | `-logs` | `{job="varlogs"}` | Logs | `Server logs` |

Tips I used: test the data source first with a short query (`node_load1`) before a long one, then press **Save**, give the title `alloy-server-health` and a description (`Monitors CPU, memory and logs of the EC2 server using Grafana Alloy`).

**Errors we hit and how we fixed them**

| Issue | Cause | Fix |
|---|---|---|
| CPU panel showed "No data" | Data source not selected and query not run | Chose the `-prom` data source and pressed Shift + Enter |
| Save error: *a dashboard or a folder with the same name already exists* | I had started a second new dashboard for the Memory panel and tried to save it under the same name | Cancelled and discarded it, opened the saved `alloy-server-health` dashboard, then **Edit -> Add -> Visualization** to add Memory there |
| `Server logs` panel had a red warning and "No data" | The panel was still on the Prometheus data source | Switched it to the `-logs` data source and used the LogQL query `{job="varlogs"}` |

**Result:** one dashboard with three live panels from `ip-172-31-9-150`.

![Step 7: dashboard `alloy-server-health` with CPU usage %, Memory usage % and Server logs panels](screenshots/step-07-dashboard-alloy-server-health.jpg)
*Step 7: dashboard `alloy-server-health` with CPU usage %, Memory usage % and Server logs panels*

**What the screenshot shows**

1. Panel **CPU usage %** with the query `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`; values are below 1 % (the axis runs about 0.5 to 0.75).
2. Panel **Memory usage %** for `instance="ip-172-31-9-150", job="integrations/node_exporter"`; values are about 38 to 40.5 %.
3. Panel **Server logs** with `systemd` log lines from `ip-172-31-9-150`.
4. Dashboard `alloy-server-health`, shown over 2026-12-15 to 2026-12-23. The graphs only have data in short bursts, which matches the server being stopped between work sessions.


**Option:** many teams import a ready-made dashboard instead: **Dashboards -> New -> Import**, ID `1860` (Node Exporter Full). I built mine by hand first to understand the queries.


---

### Step 8: Create the CPU alert

**Goal:** get an email automatically when CPU is high. Path: **Alerts & IRM -> Alert rules -> New alert rule**.

**What we did:** created a contact point, built the alert rule on the CPU query, then lowered the threshold on purpose to make it fire and checked the email.

**Commands:** none on the server. The rule settings are in the table below.

| Section | Value |
|---|---|
| Rule name | `high-cpu-alloy-server` |
| Data source / query | `-prom`, `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Condition | IS ABOVE `80` |
| Folder | `alloy-alerts` (new) |
| Evaluation group | `cpu-checks`, every `1m` (new) |
| Pending period | `5m` (CPU must stay high for 5 minutes, which avoids false alarms from short spikes) |
| Contact point | `my-email` (integration: Email), created first |
| Summary | `CPU usage is above 80% on alloy-server` |

**Test:** I temporarily changed the threshold to `0.1` with pending period `None`. The rule went from Normal to **Firing** and the email `[FIRING:1] high-cpu-alloy-server` arrived. Then I changed it back to `80` and `5m`.

![Step 8: rule `high-cpu-alloy-server` in state Normal (contact point `my-email`, evaluated every 1m)](screenshots/step-08-alert-rule-normal.jpg)
*Step 8: rule `high-cpu-alloy-server` in state Normal (contact point `my-email`, evaluated every 1m)*

**What the screenshot shows**

1. Rule `high-cpu-alloy-server` with state **Normal** (green).
2. `Notifications are delivered to my-email` and `Evaluation interval: Every 1m`.
3. Query A on `grafanacloud-jhansidevopspro-prom`: `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`.
4. `Last updated at 2026-12-19 16:26:32`: the time of the last save, for comparison with the next screenshot.


![Step 8: the same rule Firing during the low-threshold test](screenshots/step-08-alert-rule-firing.jpg)
*Step 8: the same rule Firing during the low-threshold test*

**What the screenshot shows**

1. The same rule is now **Firing** (red).
2. The same CPU query, unchanged.
3. `Last updated at 2026-12-19 16:30:08`: saved with the low test threshold about four minutes after the Normal screenshot.


![Step 8: email `[FIRING:1] high-cpu-alloy-server alloy-alerts` received from Grafana](screenshots/step-08-alert-email-firing.jpg)
*Step 8: email `[FIRING:1] high-cpu-alloy-server alloy-alerts` received from Grafana*

**What the screenshot shows**

1. Gmail subject: `[FIRING:1] high-cpu-alloy-server alloy-alerts`, received at 16:31.
2. Grafana email header: folder and rule `alloy-alerts > high-cpu-alloy-server`.
3. `1 firing instances`, with a **Firing** badge and a **View alert** button.


**Errors we hit and how we fixed them**

| Issue | Fix |
|---|---|
| The **Contact point** box was empty | Created the contact point first (**View or create contact points -> Add contact point**), then selected it |
| The test rule keeps firing while the threshold is low | Reset threshold to 80 and pending period to 5m after the test |
| State showed "Unknown" right after saving | Normal. It becomes Normal after the first evaluation (about 1 minute). |


---

## 7. Troubleshooting log (all errors in one place)

| # | Step | Symptom | Root cause | Fix |
|---|---|---|---|---|
| 1 | 0 | Git push asked for a password | GitHub needs a token | Personal access token |
| 2 | 0 | `No such file or directory: notes/...` | Git drops empty folders | `mkdir -p notes screenshots` |
| 3 | 1 | Random org name | Auto-generated | Changed name and slug in Org Settings |
| 4 | 2 | Terminal would not paste | Terminal paste setting | Reopened, right-click paste, one command at a time |
| 5 | 2, 3, 6 | `ssh` hangs / times out | IP changed (my IP, or the server's public IP after stop/start) | Update the security-group rule for port 22 and use the new public IP |
| 6 | 2 | `E: Unable to locate package alloy` | Repo file `grafana.list` never created | Redo repo commands one by one, verify with `cat`, `apt-get update` |
| 7 | 4 | Old sample config still in file | Long heredoc paste did not save | `truncate -s 0` + `nano` |
| 8 | 4 | Check passed for the wrong reason | Sample config also contains `prometheus.remote_write` | Check for `PROM_URL` |
| 9 | 5 | `405 Method Not Allowed` from `loki.write`, data dropped | `LOKI_URL` missing `/loki/api/v1/push` | `sed` fix in `/etc/default/alloy` + restart |
| 10 | 6 | "No data" in Explore | Query not run or range too wide | Shift + Enter, 5 to 30 min range |
| 11 | 6 | `ssm-agent AccessDenied` in logs | No IAM role for Systems Manager | Harmless, filter with `!= "ssm-agent"` |
| 12 | 7 | CPU panel "No data" | Wrong or no data source, query not run | Select `-prom`, Shift + Enter |
| 13 | 7 | "Dashboard with the same name already exists" | Created a second dashboard | Add panels to the existing one |
| 14 | 7 | Logs panel red warning | Prometheus source used for a Loki query | Switch to `-logs` |
| 15 | 8 | Contact point box empty | None created yet | Create `my-email` first |

**Handy diagnostic commands**

```bash
sudo systemctl status alloy --no-pager                         # is it running?
sudo journalctl -u alloy -n 20 --no-pager                      # last 20 log lines
sudo journalctl -u alloy -n 1 --no-pager -o cat | fold -w 90   # one full line, wrapped
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
sudo cut -d= -f1 /etc/default/alloy                            # variable names only
```

**Error code cheat sheet used here:** `401` bad or expired token, `403` token missing a scope, `404` wrong URL path, `405` method not allowed (here, a Loki URL without its push path), `429` quota or rate limit.

## 8. Full Alloy config, line by line

File: `/etc/alloy/config.alloy` (the full file is in [Step 4b](#step-4-write-the-alloy-configuration)). Alloy is built from **components** that pass data on with `forward_to`.

| Block / line | What it does |
|---|---|
| `prometheus.exporter.unix "host" { }` | Built-in node exporter: reads CPU, memory, disk, network of the server |
| `discovery.relabel "host"` | Takes the exporter's targets and sets labels |
| `target_label = "job"`, `replacement = "integrations/node_exporter"` | Label `job`, same name the Grafana Cloud node dashboards expect |
| `target_label = "instance"`, `replacement = constants.hostname` | Label `instance` = server name (`ip-172-31-9-150`) |
| `prometheus.scrape "host"` | Collects metrics from the relabelled targets |
| `forward_to = [prometheus.remote_write.grafana_cloud.receiver]` | Hands the samples to the remote-write component |
| `scrape_interval = "60s"` | One sample per minute |
| `prometheus.remote_write "grafana_cloud"` | Pushes metrics to Grafana Cloud Prometheus |
| `url = sys.env("PROM_URL")` | URL read from the environment file (ends `/api/prom/push`) |
| `username = sys.env("PROM_USER")`, `password = sys.env("GC_TOKEN")` | Numeric user ID and access token via basic auth, never written in the config |
| `local.file_match "varlogs"` | Finds log files to read |
| `"__path__" = "/var/log/*.log"` and `"/var/log/syslog"` | Which files to tail |
| `"job" = "varlogs"`, `"instance" = constants.hostname` | Labels used later in LogQL |
| `loki.source.file "varlogs"` | Reads the files found above |
| `loki.write "grafana_cloud"` | Pushes logs to Loki; `LOKI_URL` must end with `/loki/api/v1/push` (see the 405 error) |

Why this design: the config contains **no secret**, so it is safe to share and commit. Outbound HTTPS only means no inbound firewall port for Alloy.

---

## 9. Verification queries (PromQL and LogQL)

| Purpose | Data source | Query | Expected |
|---|---|---|---|
| Is the target scraped? | `-prom` | `up` | `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1` |
| Short connectivity test | `-prom` | `node_load1` | A line graph appears |
| CPU % (Explore) | `-prom` | `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)` | Live CPU graph |
| CPU % (dashboard/alert) | `-prom` | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Single series |
| Memory % | `-prom` | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` | Live memory graph |
| All server logs | `-logs` | `{job="varlogs"}` | systemd, CRON, apt, sysstat lines |
| Logs without noise | `-logs` | `{job="varlogs"} != "ssm-agent"` | Same, minus the AccessDenied lines |

Run a query with **Shift + Enter**. On the server: `sudo journalctl -u alloy -n 20 --no-pager` should show only `level=info`.

---

## 10. Alert rule details

| Field | Value |
|---|---|
| Rule | `high-cpu-alloy-server` |
| Query | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Condition | IS ABOVE `80` |
| Folder / group | `alloy-alerts` / `cpu-checks` |
| Evaluation interval | `1m` |
| Pending period | `5m` |
| Contact point | `my-email` (Email) |
| States | Normal -> Pending -> Firing |
| Test | Threshold `0.1`, pending `None` -> Firing + email `[FIRING:1]`; then restored to `80` / `5m` |

---

## 11. Security practices

- The **access token never goes into Git**. It lives only in `/etc/default/alloy` on the server, and in a private file on my laptop.
- `/etc/default/alloy` has permission `600`.
- The config reads secrets with `sys.env("NAME")`, so `config.alloy` is safe to share.
- Before every push: `grep -rn "glc_" . --exclude-dir=.git`.
- The `.pem` key is `chmod 400` and never committed.
- SSH is limited to **My IP**. No other port is open.
- Token scopes are Read and Write only, with **no Delete**.
- I checked the plan page and stayed on **Cloud Free**, with no card added.

## 12. Cost control and clean-up

- Free tier instance, free Grafana Cloud plan.
- When not working: **EC2 -> Instances -> Instance state -> Stop** (never *Terminate*). After a restart the public IP changes, and Alloy starts by itself.
- While the server is stopped the alert may show *No data*. Pause the rule if the emails bother you.
- When the project is fully finished: terminate the instance, delete the access policy and token, and remove the security-group rule.

## 13. Key learnings

- Config changes need a restart, and then **status and logs both** must be checked. `active (running)` is not proof that data is arriving.
- The URL path decides success: `/api/prom/push` for Prometheus and `/loki/api/v1/push` for Loki.
- Verify with a data check such as `up`, not only with a service status.
- The data source decides the query language: Prometheus uses PromQL and Loki uses LogQL.
- Start with a short test query before a long one, and use short time ranges for recent data.
- Alerts need a query, a condition and a contact point. Test them, then restore the real values.
- Do one command at a time when pasting into a remote terminal.

## 14. How to reproduce this project (checklist)

- [ ] Step 0: create the public GitHub repo, local folder with `notes/` and `screenshots/`, first push
- [ ] Step 1: Grafana Cloud Free account, rename org/slug, launch the stack
- [ ] Step 2: launch EC2 Ubuntu 24.04 (key pair, SSH from My IP only), SSH in, add the Grafana apt repo, install and enable Alloy
- [ ] Step 3: collect Prometheus URL + user ID, Loki URL + user ID, create access policy `alloy-agent` and a token (copy once)
- [ ] Step 4: add the 5 variables to `/etc/default/alloy`, `chmod 600`, write `config.alloy`, `alloy fmt`, `usermod -aG adm alloy`
- [ ] Step 5: `systemctl restart alloy`, check status **and** `journalctl`, fix any 4xx/405
- [ ] Step 6: `up` = 1 in Explore, logs with `{job="varlogs"}`
- [ ] Step 7: dashboard with CPU, memory and logs panels
- [ ] Step 8: CPU alert + email contact point, test, restore values
- [ ] Before each push: `grep -rn "glc_" . --exclude-dir=.git`
- [ ] When done: stop (or terminate) the instance, delete the token

---

## 15. Next steps

- Add screenshots for: Step 3 access policy page (token hidden), the security-group rule, `alloy --version`, Plan details, and the GitHub repo page.
- Study **HTTP status codes and error codes** (200, 401, 403, 404, 429, 500, 502, 503, 504).
- Learn **application traces and Grafana Tempo**: trace, span, OpenTelemetry/OTLP, and an `otelcol` pipeline in Alloy.
- More alerts: disk, memory, and an `up == 0` instance-down alert; import dashboard ID 1860 (Node Exporter Full).
- Automate the server setup with Terraform and Ansible.

---

**Author:** Jhansi ([GitHub: Jhansi-112](https://github.com/Jhansi-112))
