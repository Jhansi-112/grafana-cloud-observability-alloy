<p align="center"><img src="assets/hero-banner.png" alt="Observability with Grafana Cloud and Grafana Alloy" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Grafana%20Cloud-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana%20Cloud">
<img src="https://img.shields.io/badge/Grafana%20Alloy-1.22.1-E8590C?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana%20Alloy-1.22.1">
<img src="https://img.shields.io/badge/Prometheus-metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus-metrics">
<img src="https://img.shields.io/badge/Loki-logs-C99700?style=for-the-badge&logo=grafana&logoColor=white" alt="Loki-logs">
<img src="https://img.shields.io/badge/AWS%20EC2-ap--south--1-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS%20EC2-ap--south--1">
<img src="https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu-24.04%20LTS">
<img src="https://img.shields.io/badge/status-complete-16A34A?style=for-the-badge" alt="status-complete">
</p>

<p align="center"><b>A server that reports on itself: Alloy ships metrics and logs from an AWS EC2 instance to Grafana Cloud, a dashboard shows them, and an email arrives when CPU is high.</b></p>

<p align="center"><img src="assets/roadmap.png" alt="Roadmap Step 0 to Step 8" width="100%"></p>

> [!NOTE]
> Every step has the exact commands I ran, in order, the screenshots of the result and the errors I hit with their fixes. Public IPs, e-mail addresses, the AWS account number and tokens are blacked out in the screenshots.

## Table of contents

1. [Project at a glance](#project-at-a-glance)
2. [Why this project](#why-this-project)
3. [Architecture](#architecture)
4. [Tech stack and purpose](#tech-stack-and-purpose)
5. [Repository structure](#repository-structure)
6. [Prerequisites](#prerequisites)
7. [Quick start summary](#quick-start-summary)
8. [Step-by-step implementation](#step-by-step-implementation)
9. [Alloy configuration explained](#alloy-configuration-explained)
10. [Verification queries](#verification-queries)
11. [Troubleshooting log](#troubleshooting-log)
12. [Security](#security)
13. [Cost control and cleanup](#cost-control-and-cleanup)
14. [Key learnings](#key-learnings)
15. [Results](#results)
16. [Reproduce checklist](#reproduce-checklist)
17. [Next steps](#next-steps)

Steps: [0](#step-0--workspace-and-github-setup) · [1](#step-1--create-the-grafana-cloud-account) · [2](#step-2--launch-ec2-and-install-grafana-alloy) · [3](#step-3--get-urls-user-ids-and-an-access-token) · [4](#step-4--write-the-alloy-configuration) · [5](#step-5--restart-alloy-and-check-it) · [6](#step-6--verify-metrics-and-logs-in-explore) · [7](#step-7--build-the-dashboard) · [8](#step-8--create-the-cpu-alert)

## Project at a glance

| | |
|---|---|
| **Goal** | Know whether a server is healthy after deployment: collect metrics and logs, see them on a dashboard, get an email when CPU is high |
| **Data path** | `EC2 -> Grafana Alloy -> Grafana Cloud (Prometheus + Loki) -> Explore / Dashboard / Email alert` |
| **Server** | AWS EC2 `alloy-server`, Ubuntu 24.04 LTS, t3.micro, region `ap-south-1` (Mumbai) |
| **Agent** | Grafana Alloy 1.22.1, installed from the Grafana apt repository, run by systemd |
| **Backend** | Grafana Cloud Free plan, stack `jhansidevopspro` |
| **Steps** | 9 (Step 0 to Step 8), notes pushed to GitHub after each one |
| **Screenshots** | 43 real captures from the build, in step order |
| **Errors fixed** | 15, listed in the [troubleshooting log](#troubleshooting-log) |
| **Cost** | About 0 USD (free tier EC2, Grafana Cloud Free) |

## Why this project

After a deployment the question is always the same: *is the server healthy?* Logging in over SSH and running `top` does not scale and nobody is watching at 3 a.m. This project builds the smallest real answer:

- **Metrics** (CPU, memory, disk) tell you *something is wrong*.
- **Logs** (`/var/log`) tell you *what happened*.
- A **dashboard** keeps both on one page.
- An **alert** tells you without you having to look.

One agent, Grafana Alloy, collects both signals and pushes them out over HTTPS, so the server needs no inbound port except SSH.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture diagram" width="100%"></p>

Numbered arrows: **1** SSH from WSL, **2** Alloy scrapes the exporter every 60 s, **3** `remote_write` to Prometheus, **4** Alloy tails `/var/log`, **5** `loki.write` to Loki, **6** Grafana queries both (PromQL, LogQL), **7** the alert rule is evaluated every minute, **8** an email is sent.

<p align="center"><img src="assets/alloy-pipeline.png" alt="Alloy pipeline" width="100%"></p>

<details><summary><b>Same flow as a Mermaid diagram (rendered by GitHub)</b></summary>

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
  end
  loop continuously
    AL->>OS: tail /var/log/*.log and syslog
    AL->>L: HTTPS POST /loki/api/v1/push
  end
  GF->>P: PromQL (up, CPU, memory)
  GF->>L: LogQL ({job="varlogs"})
  GF-->>ME: [FIRING:1] high-cpu-alloy-server
```

</details>

## Tech stack and purpose

| Tool | Version | Purpose |
|---|---|---|
| AWS EC2 | Ubuntu 24.04 LTS, t3.micro | The server being monitored |
| Grafana Alloy | 1.22.1 (apt) | One agent for metrics and logs; outbound HTTPS only |
| Grafana Cloud | Free plan | Managed Grafana, Prometheus (metrics) and Loki (logs) |
| PromQL / LogQL | - | Query languages for Prometheus and Loki |
| systemd, journalctl | Ubuntu 24.04 | Run Alloy as a service and read its logs |
| OpenSSH, key pair `alloy-key` | - | Key-based login to EC2 |
| WSL Ubuntu, Git, GitHub | - | Terminal, notes and version control |

> [!TIP]
> Grafana only *visualises*; Prometheus and Loki *store*. Each backend needs three values: a URL, a numeric user ID and an access token.

## Repository structure

```text
grafana-cloud-observability-alloy/
├── README.md
├── push-to-github.md
├── assets/        # hero, architecture, pipeline, roadmap, step banners, results
├── screenshots/   # 43 step screenshots (step-NN-description.jpg)
└── notes/         # one note per step, pushed during the project
```

## Prerequisites

| Need | Detail |
|---|---|
| AWS account | Free tier, permission to launch EC2 in `ap-south-1` |
| Grafana account | Free at <https://grafana.com>, no credit card |
| GitHub | Public repo and a personal access token (classic, `repo`) |
| Laptop | Windows with WSL Ubuntu (or any Linux/macOS terminal), Git, SSH |
| Email | Any inbox for the alert contact point |

> [!NOTE]
> Placeholders: `<PUBLIC_IP>` is the EC2 public IP (it changes after every stop and start). `<PROM_URL>`, `<LOKI_URL>`, `<PROM_USER>`, `<LOKI_USER>` and `<TOKEN>` are private values and never appear in this repo.

## Quick start summary

The whole project in one place. Details and screenshots follow in each step.

```bash
# Step 0  (laptop, WSL)
mkdir -p ~/grafana-cloud-observability-alloy/{notes,screenshots} && cd ~/grafana-cloud-observability-alloy
git init && git branch -M main
git remote add origin https://github.com/Jhansi-112/grafana-cloud-observability-alloy.git
echo "# Grafana Cloud Observability with Alloy" > README.md
git add . && git commit -m "Initial commit" && git push -u origin main

# Step 2  (laptop -> server)
mkdir -p ~/.ssh && cp "/mnt/c/Users/<windows-user>/Downloads/alloy-key.pem" ~/.ssh/
chmod 400 ~/.ssh/alloy-key.pem
ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>

# Step 2  (server)
sudo apt-get update && sudo apt-get install -y gpg wget
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update && sudo apt-get install -y alloy
sudo systemctl enable --now alloy

# Step 4  (server)
sudo nano /etc/default/alloy            # add PROM_URL, PROM_USER, LOKI_URL, LOKI_USER, GC_TOKEN
sudo chmod 600 /etc/default/alloy
sudo cp /etc/alloy/config.alloy /etc/alloy/config.alloy.bak
sudo truncate -s 0 /etc/alloy/config.alloy && sudo nano /etc/alloy/config.alloy   # paste the config
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
sudo usermod -aG adm alloy

# Step 5  (server)
sudo systemctl restart alloy
sudo systemctl status alloy --no-pager
sudo journalctl -u alloy -n 20 --no-pager

# Steps 6-8 (browser): Explore  up  and  {job="varlogs"} -> dashboard alloy-server-health -> alert high-cpu-alloy-server
```

---

## Step-by-step implementation

### Step 0 · Workspace and GitHub setup

<p align="center"><img src="assets/step-0-banner.png" alt="Step 0" width="100%"></p>

**Goal:** a repo that holds notes and screenshots, so every step is documented and pushed.

**Why:** a project is only portfolio material if the work is traceable. Pushing a note after each step gives a history of what was done and when.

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
nano notes/step-00-workspace-setup.md
git add . && git commit -m "Step 0: workspace setup notes" && git push
```

| Command | What it does |
|---|---|
| `git init` | Turns the folder into a Git repository |
| `git remote add origin ...` | Connects it to the empty public GitHub repo |
| `git branch -M main` | Names the branch `main` |
| `git push -u origin main` | First push, sets the upstream branch |

<p align="center"><img src="screenshots/step-00-git-init-remote-first-push.jpg" alt="git init, user config, remote, first commit and push from WSL" width="100%"></p>
<p align="center"><sub><b>Figure 0.1</b> · git init, user config, remote, first commit and push from WSL</sub></p>

> **What to notice:** `Initialized empty Git repository`, `git remote -v` listing origin for fetch and push, `[main (root-commit) 45e29df] Initial commit` and `* [new branch] main -> main`. The e-mail on the `user.email` line is blacked out.

<p align="center"><img src="screenshots/step-00-notes-commit-push.jpg" alt="the Step 0 note committed and pushed" width="100%"></p>
<p align="center"><sub><b>Figure 0.2</b> · the Step 0 note committed and pushed</sub></p>

> **What to notice:** `Step 0: workspace setup notes` commit and the push `45e29df..65e10e7 main -> main`.

**Expected output:** a root commit, a new `main` branch on GitHub and a second commit with the Step 0 note.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| GitHub asked for a password on `git push` | Passwords are no longer accepted | Personal access token (classic, `repo`) as the password |
| `notes/step-00-workspace-setup.md: No such file or directory` | Git does not keep empty folders | `mkdir -p notes screenshots`, write the file again |

---

### Step 1 · Create the Grafana Cloud account

<p align="center"><img src="assets/step-1-banner.png" alt="Step 1" width="100%"></p>

**Goal:** a Grafana Cloud stack that stores metrics, logs and traces.

**Why:** Grafana Cloud hosts Grafana, Prometheus and Loki for us, so nothing has to be installed or kept running by hand.

**Click path (web UI, no commands)**

1. Sign up at <https://grafana.com> on the **Free** plan, no credit card.
2. **Org Settings**: change the organisation name to `jhansi112` and the slug to `jhansidevopspro`. The stack URL becomes `https://jhansidevopspro.grafana.net`.
3. On the portal click **Launch** next to the stack. The Grafana home page opens.
4. **Plan details**: **Cloud Free** is the current plan (a 14-day trial sits on top). Nothing is charged.

<p align="center"><img src="screenshots/step-01-grafana-cloud-portal-stack.jpg" alt="Grafana Cloud Portal with the stack `jhansidevopspro`" width="100%"></p>
<p align="center"><sub><b>Figure 1.1</b> · Grafana Cloud Portal with the stack `jhansidevopspro`</sub></p>

> **What to notice:** the stack URL `https://jhansidevopspro.grafana.net`, the **Launch** button, the organisation name in the selector and the banner about 14 days of unlimited usage.

<p align="center"><img src="screenshots/step-01-grafana-home-after-launch.jpg" alt="Grafana home page after clicking Launch" width="100%"></p>
<p align="center"><sub><b>Figure 1.2</b> · Grafana home page after clicking Launch</sub></p>

> **What to notice:** the browser is on `jhansidevopspro.grafana.net`, the greeting page is shown and **Firing alerts** reads `0` with `All clear`: no alert rules exist yet.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| Random organisation name (`microweevil2845`) | Auto-generated at sign-up | Changed Organisation Name and Slug in Org Settings; the stack URL followed |
| Unsure about the plan | Trial banner is confusing | **Plan details** and **Compare plans**: Cloud Free is the current plan, no upgrade needed |

---

### Step 2 · Launch EC2 and install Grafana Alloy

<p align="center"><img src="assets/step-2-banner.png" alt="Step 2" width="100%"></p>

**Goal:** a server to monitor, with Alloy installed as a systemd service.

**Why:** Grafana Cloud only stores and shows data. Something must collect it on the real machine and send it. That is Alloy, so we need a machine first.

**Part A: launch the server (AWS Console)**

| Setting | Value |
|---|---|
| Region | Asia Pacific (Mumbai) `ap-south-1` |
| Name | `alloy-server` |
| Image | Ubuntu Server 24.04 LTS (free tier eligible) |
| Instance type | t3.micro (free tier) |
| Key pair | `alloy-key` (RSA, `.pem`) |
| Network | Allow SSH, source **My IP** |
| Storage | 8 GB (default) |

<p align="center"><img src="screenshots/step-02-ec2-instance-running.jpg" alt="EC2 instance `alloy-server` running in ap-south-1" width="100%"></p>
<p align="center"><sub><b>Figure 2.1</b> · EC2 instance `alloy-server` running in ap-south-1</sub></p>

> **What to notice:** state **Running**, type `t3.micro`, `3/3 checks passed` and the region **Asia Pacific (Mumbai)**. The account number, user name and public IP are blacked out.

**Part B: connect from WSL**

```bash
mkdir -p ~/.ssh
cp "/mnt/c/Users/<windows-user>/Downloads/alloy-key.pem" ~/.ssh/   # quotes: the Windows folder name has a space
chmod 400 ~/.ssh/alloy-key.pem
ls -l ~/.ssh/alloy-key.pem                                         # should show -r--------
ssh -i ~/.ssh/alloy-key.pem ubuntu@<PUBLIC_IP>
```

| Command | Purpose |
|---|---|
| `chmod 400` | SSH refuses a key file that other users can read |
| `ssh -i <key> ubuntu@<ip>` | Remote terminal; `ubuntu` is the default user on Ubuntu EC2 |

<p align="center"><img src="screenshots/step-02-ssh-key-permissions-first-login.jpg" alt="copy of the key, `chmod 400`, first SSH login" width="100%"></p>
<p align="center"><sub><b>Figure 2.2</b> · copy of the key, `chmod 400`, first SSH login</sub></p>

> **What to notice:** `ls -l` shows `-r--------`, the host-key question was answered `yes`, then `Welcome to Ubuntu 24.04.5 LTS`. The Windows user folder, the public IP and the host fingerprint are blacked out.

**Part C: install Alloy (on the server, one command at a time)**

```bash
sudo apt-get update
sudo apt-get install -y gpg wget
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install -y alloy
sudo systemctl enable --now alloy
sudo systemctl status alloy
```

| Command | Purpose |
|---|---|
| `gpg --dearmor` + `tee keyrings/grafana.gpg` | Saves Grafana's signing key so apt can verify packages |
| `grafana.list` | Tells apt where Grafana's packages are |
| `systemctl enable --now` | Start now **and** on every reboot |

<p align="center"><img src="screenshots/step-02-grafana-apt-repo-and-key.jpg" alt="adding the Grafana apt key and repository" width="100%"></p>
<p align="center"><sub><b>Figure 2.3</b> · adding the Grafana apt key and repository</sub></p>

> **What to notice:** `mkdir -p /etc/apt/keyrings`, the `wget ... | gpg --dearmor | sudo tee` line, the `deb [signed-by=...] https://apt.grafana.com stable main` line and `apt-get update` fetching `apt.grafana.com`. The last-login IP is blacked out.

<p align="center"><img src="screenshots/step-02-apt-install-alloy.jpg" alt="`apt-get install -y alloy`" width="100%"></p>
<p align="center"><sub><b>Figure 2.4</b> · `apt-get install -y alloy`</sub></p>

> **What to notice:** `The following NEW packages will be installed: alloy`, `Get:1 https://apt.grafana.com stable/main amd64 alloy amd64 1.22.1-1 [179 MB]` and `Setting up alloy (1.22.1-1)`.

<p align="center"><img src="screenshots/step-02-enable-alloy-service-active.jpg" alt="`systemctl enable --now alloy` and status" width="100%"></p>
<p align="center"><sub><b>Figure 2.5</b> · `systemctl enable --now alloy` and status</sub></p>

> **What to notice:** `Created symlink ... alloy.service`, then `Active: active (running)`, `enabled` and the log line `Alloy starting in Default Engine mode`.

**Expected output:** Alloy **1.22.1** `active (running)`, enabled on boot. The config is `/etc/alloy/config.alloy`; secrets will go in `/etc/default/alloy`.

**Write the note and push it (laptop)**

```bash
git add . && git commit -m "Step 2 detailed notes with command explanations" && git push
```

<p align="center"><img src="screenshots/step-02-notes-issues-commit-push.jpg" alt="the Step 2 note with its "Issues and fixes" section, committed and pushed" width="100%"></p>
<p align="center"><sub><b>Figure 2.6</b> · the Step 2 note with its "Issues and fixes" section, committed and pushed</sub></p>

> **What to notice:** the note text lists the SSH timeout, the missing package and the key path with a space, then `git commit` creates `notes/step-02-install-alloy.md` and `git push` succeeds. The commit prefix is blacked out.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| Terminal would not paste | Terminal paste setting | Reconnected, right-click to paste, one command at a time |
| `ssh` hung (timeout) | Security group allowed SSH only from my old IP | Edited the inbound port-22 rule (Source: My IP). `ssh -o ConnectTimeout=10 ...` fails fast |
| `E: Unable to locate package alloy` | Multi-line paste never created `grafana.list` | Redid the repo steps one by one, confirmed with `cat`, ran `apt-get update`, then installed |

---

### Step 3 · Get URLs, user IDs and an access token

<p align="center"><img src="assets/step-3-banner.png" alt="Step 3" width="100%"></p>

**Goal:** collect what Alloy needs to log in to Grafana Cloud. No server command changes in this step.

**Why:** the agent runs on your server, the data goes to Grafana Cloud. Each backend needs a URL, a numeric user ID and a token to accept it.

**Click path (grafana.com)**

1. Open the stack, **Details** on the **Prometheus** card: note the **Remote Write Endpoint** (ends `/api/prom/push`) and the numeric **user / instance ID**.
2. **Details** on the **Loki** card: note the **URL** and its own numeric **user ID**.
3. **Security -> Access Policies -> Create access policy**: name `alloy-agent`, realm = my stack, scopes **Read and Write** for metrics, logs and traces (no Delete).
4. **Add token** (`alloy-agent-token`), copy it immediately (starts with `glc_`, shown once).
5. Save the five values in a private file on the laptop, **outside** the Git repo.

```text
PROM_URL=...
PROM_USER=...
LOKI_URL=...
LOKI_USER=...
GC_TOKEN=...
```

**Commands (laptop): commit the note, check for secrets, reconnect**

```bash
grep -rn "glc_" . --exclude-dir=.git || echo "no token found, safe"
git add notes/step3-grafana-cloud-credentials.md
git status
git commit -m "Add Step 3 notes for Grafana Cloud credentials"
git push
ssh -i ~/.ssh/alloy-key.pem ubuntu@<NEW_PUBLIC_IP>
```

<p align="center"><img src="screenshots/step-03-notes-commit-push-reconnect.jpg" alt="Step 3 note committed and pushed, then reconnecting to the server" width="100%"></p>
<p align="center"><sub><b>Figure 3.1</b> · Step 3 note committed and pushed, then reconnecting to the server</sub></p>

> **What to notice:** `git status` lists the new file `notes/step3-grafana-cloud-credentials.md`, the commit is `ad37e3a`, the push is `b52e11f..ad37e3a  main -> main`, and the next command is the SSH login with the new public IP (blacked out).

> [!WARNING]
> The token is shown only once. A wrong URL path gives 404, a wrong token 401 and a missing scope 403. One token works for all signals, but each service has its own URL and user ID.

> [!NOTE]
> No screenshot of the access-policy or token pages is included on purpose: they show secrets.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| SSH hung when I came back later | The public IP changes after stop/start (no Elastic IP) | Copied the new IP from the console, re-checked the security group |
| Wanted short names | - | Used `alloy-agent` (policy) and `alloy-agent-token` (token) |

---

### Step 4 · Write the Alloy configuration

<p align="center"><img src="assets/step-4-banner.png" alt="Step 4" width="100%"></p>

**Goal:** tell Alloy what to collect, where to send it and how to authenticate.

**Why:** Alloy is installed but does nothing until the config says *what* (metrics, logs), *where* (the two URLs) and *who* (user ID and token).

**4a. Secrets file (on the server)**

```bash
sudo systemctl status alloy
sudo nano /etc/default/alloy          # keep existing lines, add the five below at the end
sudo chmod 600 /etc/default/alloy
ls
sudo cut -d= -f1 /etc/default/alloy   # prints only the variable names, not the values
```

```text
PROM_URL="<PROM_URL>"
PROM_USER="<PROM_USER>"
LOKI_URL="<LOKI_URL>"
LOKI_USER="<LOKI_USER>"
GC_TOKEN="<TOKEN>"
```

<p align="center"><img src="screenshots/step-04-secrets-file-chmod-600.jpg" alt="status check, editing `/etc/default/alloy`, `chmod 600` and `cut -d= -f1`" width="100%"></p>
<p align="center"><sub><b>Figure 4.1</b> · status check, editing `/etc/default/alloy`, `chmod 600` and `cut -d= -f1`</sub></p>

> **What to notice:** `Active: active (running)` before the change, then `sudo chmod 600 /etc/default/alloy`, and `cut -d= -f1` printing the file header and variable names only, so the token never appears. A few lines are garbled by a bad paste; the last-login IP is blacked out.

**4b. Back up and write the config**

```bash
sudo cp /etc/alloy/config.alloy /etc/alloy/config.alloy.bak
sudo tee /etc/alloy/config.alloy > /dev/null <<'EOF'
... (full config in "Alloy configuration explained" below) ...
EOF
```

<p align="center"><img src="screenshots/step-04-config-backup-and-write.jpg" alt="backup of the sample config and the heredoc that writes the new one" width="100%"></p>
<p align="center"><sub><b>Figure 4.2</b> · backup of the sample config and the heredoc that writes the new one</sub></p>

> **What to notice:** `sudo cp ... config.alloy.bak`, `sudo tee /etc/alloy/config.alloy > /dev/null <<'EOF'` followed by `prometheus.exporter.unix "host" { }`, the `discovery.relabel` rules and `prometheus.scrape "host"` with `scrape_interval = "60s"`. Above it, the end of the `/etc/default/alloy` listing with the variable names.

**4c. Validate and give Alloy permission to read logs**

```bash
sudo cat /etc/alloy/config.alloy | head -5                 # still the sample config?
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
sudo usermod -aG adm alloy                                 # lets the alloy user read /var/log
sudo grep -c "prometheus.remote_write" /etc/alloy/config.alloy   # misleading: sample has it too
sudo grep -c "PROM_URL" /etc/alloy/config.alloy            # 0 = old sample, 1 = new config
sudo truncate -s 0 /etc/alloy/config.alloy
sudo nano /etc/alloy/config.alloy                          # paste the config, Ctrl+O, Enter, Ctrl+X
sudo grep -c "PROM_URL" /etc/alloy/config.alloy            # must print 1
sudo alloy fmt /etc/alloy/config.alloy > /dev/null && echo "syntax OK"
```

| Command | What it does |
|---|---|
| `truncate -s 0` | Empties the old sample config |
| `grep -c "PROM_URL"` | Proves the new config (not the sample) is in the file |
| `alloy fmt ... && echo "syntax OK"` | Syntax check |
| `usermod -aG adm alloy` | Adds the `alloy` user to group `adm` so it can read `/var/log` |

<p align="center"><img src="screenshots/step-04-config-validate-syntax-ok.jpg" alt="`head -5`, `alloy fmt`, `usermod`, `grep -c` and the truncate and rewrite" width="100%"></p>
<p align="center"><sub><b>Figure 4.3</b> · `head -5`, `alloy fmt`, `usermod`, `grep -c` and the truncate and rewrite</sub></p>

> **What to notice:** `head -5` still shows `// Sample config for Alloy`, `syntax OK` appears for the sample too, `grep -c "prometheus.remote_write"` prints `1` and `grep -c "PROM_URL"` prints `0`; after `truncate` and the rewrite `PROM_URL` counts `1` and `syntax OK` is printed.

> [!WARNING]
> `syntax OK` alone does not prove the right file is there: it also printed `syntax OK` for the old sample config. Always count `PROM_URL` too. No restart yet (that is Step 5).

**Commit the note (laptop)**

```bash
grep -rn "glc_" . --exclude-dir=.git || echo "no token found, safe"
git add .
git commit -m "Step 4 Alloy configuration notes"
git push
```

<p align="center"><img src="screenshots/step-04-notes-commit-token-check.jpg" alt="secret scan, commit and push of the Step 4 note" width="100%"></p>
<p align="center"><sub><b>Figure 4.4</b> · secret scan, commit and push of the Step 4 note</sub></p>

> **What to notice:** the `grep -rn "glc_"` command only matches the *description* of a token in an older note (`starts with glc_`), not a real token; then `[main 8f8fbfc]`, `1 file changed, 33 insertions(+)` and `ad37e3a..8f8fbfc  main -> main`.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| `head -5` still showed `// Sample config for Alloy` | Long heredoc paste did not save | `sudo truncate -s 0`, then `sudo nano`, Ctrl+O, Enter, Ctrl+X |
| `grep -c "prometheus.remote_write"` printed `1` on the sample file | The sample config contains that text too | Check `PROM_URL` instead (`0` on the old file, `1` after the fix) |

---

### Step 5 · Restart Alloy and check it

<p align="center"><img src="assets/step-5-banner.png" alt="Step 5" width="100%"></p>

**Goal:** make Alloy load the new config and secrets (it reads them only at start), then confirm it really sends data.

**Why:** a service can be `active (running)` and still drop every batch. Status alone is not proof.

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

**Root cause:** `LOKI_URL` in `/etc/default/alloy` did not end with `/loki/api/v1/push`. Fix:

```bash
sudo sed -i 's|^LOKI_URL=.*|LOKI_URL="https://logs-prod-028.grafana.net/loki/api/v1/push"|' /etc/default/alloy
sudo grep LOKI_URL /etc/default/alloy         # prints only the URL, not the token
sudo systemctl restart alloy
sleep 20
sudo journalctl -u alloy -n 3 --no-pager -o cat | fold -w 90
```

<p align="center"><img src="screenshots/step-05-loki-405-error-and-sed-fix.jpg" alt="the 405 error, the `sed` fix, restart and clean `level=info` logs" width="100%"></p>
<p align="center"><sub><b>Figure 5.1</b> · the 405 error, the `sed` fix, restart and clean `level=info` logs</sub></p>

> **What to notice:** the `status=405` line from `loki.write.grafana_cloud`, then `LOKI_URL="https://logs-prod-028.grafana.net/loki/api/v1/push"`, and after the restart only `level=info` lines and `start tailing file ... /var/log/dpkg.log` and `kern.log`.

After the fix, the server was left running. On the next session I reconnected (new public IP) and checked again:

```bash
ssh -i ~/.ssh/alloy-key.pem ubuntu@<NEW_PUBLIC_IP>
sudo systemctl status alloy --no-pager
```

<p align="center"><img src="screenshots/step-05-alloy-active-running-clean-logs.jpg" alt="Alloy `active (running)` with only info-level logs" width="100%"></p>
<p align="center"><sub><b>Figure 5.2</b> · Alloy `active (running)` with only info-level logs</sub></p>

> **What to notice:** `Active: active (running)`, many `start tailing file` lines from `loki.source.file` for `/var/log/syslog`, `auth.log`, `dpkg.log` and `kern.log`, and `Done replaying WAL` at the end. The last-login IP is blacked out.

**Commit the note (laptop)**

```bash
grep -rn "glc_" . --exclude-dir=.git || echo "no token found, safe"
git add .
git commit -m "Step 5 restart and check Alloy notes"
git push
```

<p align="center"><img src="screenshots/step-05-notes-commit-push.jpg" alt="Step 5 note committed and pushed" width="100%"></p>
<p align="center"><sub><b>Figure 5.3</b> · Step 5 note committed and pushed</sub></p>

> **What to notice:** the note ends with the *Result* and *Security* sections (`The token is only on the server. It is not in this repo.`), then `[main 24d4dfb]` and `8f8fbfc..24d4dfb  main -> main`.

> [!IMPORTANT]
> A service can be `active (running)` and still drop data. **Always read the logs after a restart.**

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| `405 Method Not Allowed` from `loki.write`, data dropped | `LOKI_URL` missing `/loki/api/v1/push` | `sed` fix in `/etc/default/alloy`, restart, check logs |

---

### Step 6 · Verify metrics and logs in Explore

<p align="center"><img src="assets/step-6-banner.png" alt="Step 6" width="100%"></p>

**Goal:** prove the data really arrives in Grafana Cloud.

**Why:** Alloy saying "running" is not enough. Explore is where you ask Grafana questions; we check metrics first, then logs.

**Queries in Explore (`jhansidevopspro.grafana.net` -> Explore)**

| Check | Data source | Mode | Query | Result |
|---|---|---|---|---|
| Is the server reporting? | `grafanacloud-jhansidevopspro-prom` | Code | `up` | `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} = 1` |
| CPU usage | `-prom` | Code | `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)` (last 30 min) | Live CPU graph |
| Server logs | `grafanacloud-jhansidevopspro-logs` | Code | `{job="varlogs"}` (last 1 hour) | Log lines from systemd, CRON, apt, sysstat |
| Hide noise | `-logs` | Code | `{job="varlogs"} != "ssm-agent"` | Same logs without ssm-agent lines |

Press **Shift + Enter** to run a query.

<p align="center"><img src="screenshots/step-06-explore-up-equals-1.jpg" alt="`up` in Explore on the `-prom` data source" width="100%"></p>
<p align="center"><sub><b>Figure 6.1</b> · `up` in Explore on the `-prom` data source</sub></p>

> **What to notice:** the tooltip `up{instance="ip-172-31-9-150", job="integrations/node_exporter"} 1`: **1 = the server is reporting**.

<p align="center"><img src="screenshots/step-06-explore-cpu-query.jpg" alt="the CPU query in Code mode, last 30 minutes" width="100%"></p>
<p align="center"><sub><b>Figure 6.2</b> · the CPU query in Code mode, last 30 minutes</sub></p>

> **What to notice:** **Code** mode, the `-prom` data source, the time range `30m` and the PromQL `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[4m])) * 100)`.

<p align="center"><img src="screenshots/step-06-explore-cpu-graph.jpg" alt="CPU graph with a tooltip" width="100%"></p>
<p align="center"><sub><b>Figure 6.3</b> · CPU graph with a tooltip</sub></p>

> **What to notice:** a point of `48.8` for `{instance="ip-172-31-9-150"}` at `2026-12-18 23:26:00`, and a short spike around 14:00: an idle server sits near 0 %.

<p align="center"><img src="screenshots/step-06-explore-loki-varlogs-query.jpg" alt="LogQL `{job="varlogs"}` on the `-logs` data source" width="100%"></p>
<p align="center"><sub><b>Figure 6.4</b> · LogQL `{job="varlogs"}` on the `-logs` data source</sub></p>

> **What to notice:** the query box with `{job="varlogs"}`, Line limit 1000, and the **Logs volume** histogram with a block of lines around 14:00.

<p align="center"><img src="screenshots/step-06-explore-loki-log-lines.jpg" alt="log lines returned by `{job="varlogs"}`" width="100%"></p>
<p align="center"><sub><b>Figure 6.5</b> · log lines returned by `{job="varlogs"}`</sub></p>

> **What to notice:** `Common labels: instance=ip-172-31-9-150 job=varlogs service_name=varlogs` and `systemd[1]` lines from `apt-daily-upgrade.service`. The volume legend counts lines by level (`debug`, `error`, `info`, `trace`, `unknown`, `warning`).

<p align="center"><img src="screenshots/step-06-explore-ssm-agent-noise.jpg" alt="`amazon-ssm-agent` lines in the logs" width="100%"></p>
<p align="center"><sub><b>Figure 6.6</b> · `amazon-ssm-agent` lines in the logs</sub></p>

> **What to notice:** `INFO [CredentialRefresher] Sleeping for ... before retrying retrieve credentials` and a `status code: 400` line from `amazon-ssm-agent`.

<p align="center"><img src="screenshots/step-06-explore-ssm-agent-404-lines.jpg" alt="more `amazon-ssm-agent` output: HTML of a 404 page" width="100%"></p>
<p align="center"><sub><b>Figure 6.7</b> · more `amazon-ssm-agent` output: HTML of a 404 page</sub></p>

> **What to notice:** lines like `<title>404 - Not Found</title>` and `<h1>404 - Not Found</h1>` from `amazon-ssm-agent[528]`; the field list shows `detected_level`, `filename`, `instance`, `job`, `service_name`.

<p align="center"><img src="screenshots/step-06-explore-filter-ssm-agent.jpg" alt="`{job="varlogs"} != "ssm-agent"`" width="100%"></p>
<p align="center"><sub><b>Figure 6.8</b> · `{job="varlogs"} != "ssm-agent"`</sub></p>

> **What to notice:** the query `{job="varlogs"} != "ssm-agent"` in the query box. The logs volume still shows `error` and `warning` levels from other services.

<p align="center"><img src="screenshots/step-06-explore-fwupd-harmless-error.jpg" alt="an `ERROR` line from `fwupd`" width="100%"></p>
<p align="center"><sub><b>Figure 6.9</b> · an `ERROR` line from `fwupd`</sub></p>

> **What to notice:** `FuPluginLinuxSleep could not open /sys/power/mem_sleep: No such file or directory`: an EC2 instance has no sleep mode, so this is harmless.

**Result:** pipeline proven end to end: EC2 -> Alloy -> Grafana Cloud (Prometheus and Loki) -> Explore.

**Commit the note (laptop)**

```bash
git add notes
git commit -m "Add step 6 notes: verify metrics and logs in Grafana Explore"
git push
```

<p align="center"><img src="screenshots/step-06-notes-commit-push.jpg" alt="Step 6 note committed and pushed" width="100%"></p>
<p align="center"><sub><b>Figure 6.10</b> · Step 6 note committed and pushed</sub></p>

> **What to notice:** the note's *Issues faced*, *Key learnings* and *Security* sections, then `[main f6435e7]`, `create mode 100644 notes/step-06-verify-metrics-and-logs.md` and `24d4dfb..f6435e7  main -> main`.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| "No data" / no **Run query** button | Query not run, range too wide, button hidden | **Shift + Enter**, range 5 to 30 min, auto-refresh 5s or 10s |
| Graph looked empty | Range too wide and CPU near 0 on an idle server | Last 30 minutes |
| `AccessDenied` from `amazon-ssm-agent` in logs | Pre-installed SSM agent has no IAM role. Not an Alloy problem (it proves Alloy ships every line) | Filter with `!= "ssm-agent"` |
| `fwupd` error about `/sys/power/mem_sleep` | EC2 has no sleep mode | Harmless, ignored |

---

### Step 7 · Build the dashboard

<p align="center"><img src="assets/step-7-banner.png" alt="Step 7" width="100%"></p>

**Goal:** keep CPU, memory and logs on one page. Dashboard name: `alloy-server-health`.

**Why:** Explore is for quick checks. A dashboard is what a team looks at every day.

**Click path (web UI, no server commands)**

1. **Dashboards -> New -> New dashboard -> Add visualization**.
2. Add three panels:

| Panel | Data source | Query | Visualization | Title |
|---|---|---|---|---|
| 1 | `-prom` | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Time series | `CPU usage %` |
| 2 | `-prom` | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` | Time series | `Memory usage %` |
| 3 | `-logs` | `{job="varlogs"}` | Logs | `Server logs` |

3. **Save**, title `alloy-server-health`, description `Monitors CPU, memory and logs of the EC2 server using Grafana Alloy`.

> [!TIP]
> Test the data source with a short query (`node_load1`) before a long one. To add a panel later: open the saved dashboard, **Edit -> Add -> Visualization**.

<p align="center"><img src="screenshots/step-07-new-panel-node-load1-test.jpg" alt="a new panel tested with `node_load1`" width="100%"></p>
<p align="center"><sub><b>Figure 7.1</b> · a new panel tested with `node_load1`</sub></p>

> **What to notice:** the query `node_load1` returns a series `{__name__="node_load1", ..., instance="ip-172-31-9-150", job="integrations/node_exporter"}`: the data source works before the long CPU query is typed.

<p align="center"><img src="screenshots/step-07-cpu-usage-panel.jpg" alt="the `CPU usage %` panel" width="100%"></p>
<p align="center"><sub><b>Figure 7.2</b> · the `CPU usage %` panel</sub></p>

> **What to notice:** the CPU panel with a spike near 14:00 and the legend `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`.

<p align="center"><img src="screenshots/step-07-memory-usage-panel.jpg" alt="the `Memory usage %` panel while editing" width="100%"></p>
<p align="center"><sub><b>Figure 7.3</b> · the `Memory usage %` panel while editing</sub></p>

> **What to notice:** memory between about 37.5 and 50 % with one spike, legend `{asserts_env="unknown", instance="ip-172-31-9-150", job="integrations/node_exporter"}`; the dashboard is still named `New dashboard` and in *Editing* mode.

<p align="center"><img src="screenshots/step-07-dashboard-memory-view.jpg" alt="the saved dashboard `alloy-server-health` in viewing mode" width="100%"></p>
<p align="center"><sub><b>Figure 7.4</b> · the saved dashboard `alloy-server-health` in viewing mode</sub></p>

> **What to notice:** the breadcrumb `Dashboards > alloy-server-health`, the end of the CPU panel and the full **Memory usage %** panel.

<p align="center"><img src="screenshots/step-07-server-logs-panel.jpg" alt="the `Server logs` panel" width="100%"></p>
<p align="center"><sub><b>Figure 7.5</b> · the `Server logs` panel</sub></p>

> **What to notice:** `UNK` lines from `ip-172-31-9-150 systemd[1]`, `CRON` and `sysstat-collect.service`: the logs panel uses the `-logs` data source.

<p align="center"><img src="screenshots/step-07-dashboard-8-day-range.jpg" alt="the dashboard over 8 days (15 to 23 Dec)" width="100%"></p>
<p align="center"><sub><b>Figure 7.6</b> · the dashboard over 8 days (15 to 23 Dec)</sub></p>

> **What to notice:** **CPU usage %** and **Memory usage %** side by side with data only in bursts, because the server was stopped between work sessions, and **Server logs** below.

**Option:** import a ready-made dashboard (**Dashboards -> New -> Import**, ID `1860` Node Exporter Full). I built mine by hand first to understand the queries.

**Commit the note (laptop)**

```bash
git add notes
git commit -m "Add step 7 notes: Grafana dashboard"
git push
```

<p align="center"><img src="screenshots/step-07-notes-commit-push.jpg" alt="Step 7 note committed and pushed" width="100%"></p>
<p align="center"><sub><b>Figure 7.7</b> · Step 7 note committed and pushed</sub></p>

> **What to notice:** the *Issues faced and fixes* list (no data, duplicate dashboard name, red warning on the logs panel), then `[main 917629c]` and `f6435e7..917629c  main -> main`.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| CPU panel "No data" | Data source not chosen, query not run | Select the `-prom` data source, press Shift + Enter |
| "A dashboard or a folder with the same name already exists" | I had created a second dashboard by mistake | Discarded it, opened the saved `alloy-server-health`, **Edit -> Add -> Visualization** |
| `Server logs` panel red warning and "No data" | Panel was on the Prometheus data source | Switch to `-logs` and use `{job="varlogs"}` |

---

### Step 8 · Create the CPU alert

<p align="center"><img src="assets/step-8-banner.png" alt="Step 8" width="100%"></p>

**Goal:** get an email automatically when CPU is high.

**Why:** a dashboard needs someone to look at it. An alert rule watches a metric and warns you when it crosses a limit.

**Click path (web UI, no server commands)**

1. **Alerts & IRM -> Alerting**, start from the overview page.
2. **Contact points -> Add contact point**: name `my-email`, integration **Email**.
3. **Alert rules -> New alert rule**:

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

4. **Test:** temporarily set the threshold to `0.1` and the pending period to `None`. The rule goes Normal -> **Firing** and the email arrives. Then change back to `80` and `5m`.

<p align="center"><img src="screenshots/step-08-alerting-landing.jpg" alt="the Alerting overview page" width="100%"></p>
<p align="center"><sub><b>Figure 8.1</b> · the Alerting overview page</sub></p>

> **What to notice:** the four starting points **Alert activity**, **Alert rules**, **Contact points** and **Notification policies**, and the left menu with **Alerting** expanded.

<p align="center"><img src="screenshots/step-08-rule-normal-overview.jpg" alt="rule `high-cpu-alloy-server` in state Normal" width="100%"></p>
<p align="center"><sub><b>Figure 8.2</b> · rule `high-cpu-alloy-server` in state Normal</sub></p>

> **What to notice:** state **Normal**, `Notifications are delivered to my-email`, `Evaluation interval: Every 1m`, the summary `CPU usage is above 80% on alloy-server`, rule type **Grafana-managed alert rule** and the query on `grafanacloud-jhansidevopspro-prom`.

<p align="center"><img src="screenshots/step-08-rule-threshold-80-normal.jpg" alt="the threshold block: `Is above 80`, Series 1 = `0`, Normal" width="100%"></p>
<p align="center"><sub><b>Figure 8.3</b> · the threshold block: `Is above 80`, Series 1 = `0`, Normal</sub></p>

> **What to notice:** the **Threshold** expression `Is above 80`, the query graph around 0.6 % CPU and `Series 1  0  Normal`: CPU is far below the limit. Contact point `my-email`, pending period `5m`.

<p align="center"><img src="screenshots/step-08-rule-instances-normal.jpg" alt="the **Instances** tab" width="100%"></p>
<p align="center"><sub><b>Figure 8.4</b> · the **Instances** tab</sub></p>

> **What to notice:** one instance, state **Normal**, labels `alertname` and `grafana_folder alloy-alerts`, destination `my-email`.

<p align="center"><img src="screenshots/step-08-rule-firing.jpg" alt="the same rule Firing during the low-threshold test" width="100%"></p>
<p align="center"><sub><b>Figure 8.5</b> · the same rule Firing during the low-threshold test</sub></p>

> **What to notice:** state **Firing** next to the rule name, same query, last updated 16:30:08: the rule was saved with the low test threshold.

<p align="center"><img src="screenshots/step-08-rule-threshold-0-1-firing.jpg" alt="threshold `Is above 0.1`, Series 1 = `1`, Firing" width="100%"></p>
<p align="center"><sub><b>Figure 8.6</b> · threshold `Is above 0.1`, Series 1 = `1`, Firing</sub></p>

> **What to notice:** `Is above 0.1` with `Series 1  1  Firing`: the CPU of about 0.6 % is above the temporary threshold, so the rule fires.

<p align="center"><img src="screenshots/step-08-email-firing-subject.jpg" alt="the alert email in Gmail" width="100%"></p>
<p align="center"><sub><b>Figure 8.7</b> · the alert email in Gmail</sub></p>

> **What to notice:** subject `[FIRING:1] high-cpu-alloy-server alloy-alerts`, sender Grafana, folder and rule `alloy-alerts > high-cpu-alloy-server` and `1 firing instances`. The recipient line is blanked.

<p align="center"><img src="screenshots/step-08-email-firing-details.jpg" alt="the details of the alert email" width="100%"></p>
<p align="center"><sub><b>Figure 8.8</b> · the details of the alert email</sub></p>

> **What to notice:** the **Firing** badge with a **View alert** button, summary `CPU usage is above 80% on alloy-server`, values `A=0.633333333333141  C=1` and labels `alertname high-cpu-alloy-server`, `grafana_folder alloy-alerts`.

> [!WARNING]
> After the test, reset the threshold to `80` and the pending period to `5m`, or the rule keeps firing.

**Errors and fixes**

| Issue | Cause | Fix |
|---|---|---|
| **Contact point** box was empty | No contact point existed | Create it first (**View or create contact points -> Add contact point**), then select it |
| Test rule keeps firing while the threshold is low | Threshold left at 0.1 | Reset threshold to 80 and pending period to 5m after the test |
| State showed "Unknown" right after saving | No evaluation yet | Normal. It becomes Normal after the first evaluation (about 1 minute) |

> [!NOTE]
> No screenshots of the rule-creation form itself (name, folder, evaluation group, contact point) are included yet; the values are in the table above. See [Next steps](#next-steps).

---

## Alloy configuration explained

Alloy is built from **components** that pass data on with `forward_to`. The config contains no secret, so it is safe to share.

<details><summary><b>Full <code>/etc/alloy/config.alloy</code> (click to expand)</b></summary>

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
| CPU % (dashboard, alert) | `-prom` | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Single series |
| Memory % | `-prom` | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` | Live memory graph |
| All server logs | `-logs` | `{job="varlogs"}` | systemd, CRON, apt, sysstat lines |
| Logs without noise | `-logs` | `{job="varlogs"} != "ssm-agent"` | Same, minus AccessDenied lines |

On the server: `sudo journalctl -u alloy -n 20 --no-pager` should show only `level=info`.

## Troubleshooting log

<details><summary><b>All 15 errors in one table (click to expand)</b></summary>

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

## Security

- The access token never goes into Git. It lives only in `/etc/default/alloy` (mode `600`) and in a private file on the laptop.
- The config reads secrets with `sys.env("NAME")`, so `config.alloy` is safe to share.
- Before every push: `grep -rn "glc_" . --exclude-dir=.git`.
- The `.pem` key is `chmod 400` and never committed.
- SSH is limited to **My IP**; no other port is open.
- Token scopes are Read and Write only, with no Delete.
- Stayed on **Cloud Free**, no card added.
- Screenshots are published only after blacking out public IPs, e-mail addresses, the AWS account number and local user folders.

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

## Results

<p align="center"><img src="assets/results.png" alt="Dashboard and alert email" width="100%"></p>

- Metrics and logs from the EC2 server arrive in Grafana Cloud (`up = 1`, `{job="varlogs"}`).
- Dashboard `alloy-server-health` shows CPU, memory and server logs.
- Alert `high-cpu-alloy-server` was tested end to end: Normal, Firing and an email `[FIRING:1]`.
- 15 real errors found and fixed.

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
- Learn traces and Grafana Tempo (OpenTelemetry/OTLP, an `otelcol` pipeline in Alloy).
- Automate the server setup with Terraform and Ansible.
- **Screenshots still to add:** the EC2 launch wizard, the Prometheus and Loki details pages (URLs hidden), the alert-rule creation form (name, folder, evaluation group, contact point) and the contact-point page.

---

**Author:** Jhansi ([GitHub: Jhansi-112](https://github.com/Jhansi-112))

_Tracked in Jira as GCO-1._
