# Step 0: Workspace setup

## Goal
Prepare a GitHub repo and a local folder to store notes and screenshots for the Grafana Cloud observability project.

## Why
Every step is documented and pushed to GitHub, so the work is traceable and becomes a portfolio at the end.

## What I did
1. Created the GitHub repo grafana-cloud-observability-alloy (Public).
2. Created the local folder with notes/ and screenshots/ in WSL Ubuntu.
3. Ran git init, added the remote origin and renamed the branch to main.
4. Set git user.name and user.email.
5. Made the first commit and pushed README.md.

## Commands used
mkdir -p ~/grafana-cloud-observability-alloy/notes ~/grafana-cloud-observability-alloy/screenshots
cd ~/grafana-cloud-observability-alloy
git init
git remote add origin https://github.com/<username>/grafana-cloud-observability-alloy.git
git branch -M main
git add . && git commit -m "Initial commit" && git push -u origin main

## Result
README.md is visible on GitHub.

## Screenshots
- screenshots/step0-1-github-repo.png
- screenshots/step0-2-wsl-git-remote.png

## Issues faced and fixes
(write anything that went wrong, for example GitHub asked for a token instead of a password)
