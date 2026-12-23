# Push this portfolio to GitHub (WSL)

Repo already exists: `https://github.com/Jhansi-112/grafana-cloud-observability-alloy`

## 1. Unzip and copy into your repo folder

Replace `<windows-user>` with your Windows user folder (keep the quotes, the name may contain a space).

```bash
cd ~
unzip "/mnt/c/Users/<windows-user>/Downloads/portfolio-project-12-v3.zip" -d ~/p12-portfolio
cd ~/grafana-cloud-observability-alloy
cp ~/p12-portfolio/portfolio-project-12/README.md .
mkdir -p screenshots notes
cp ~/p12-portfolio/portfolio-project-12/screenshots/*.jpg screenshots/
cp -n ~/p12-portfolio/portfolio-project-12/notes/*.md notes/   # -n keeps your existing notes
ls screenshots
```

## 2. Check for secrets BEFORE you commit

```bash
grep -rniE "glc_|BEGIN (RSA )?PRIVATE KEY|password *= *[^s]" . --exclude-dir=.git || echo "no token found, safe"
ls *.pem 2>/dev/null || echo "no .pem in repo, safe"
```

## 3. Commit and push

```bash
git status
git add README.md screenshots notes
git commit -m "Add portfolio README and screenshots for Project 12"
git push
```

## 4. Token note

If GitHub asks for a password, use a **personal access token (classic, `repo` scope)** instead of your account password (GitHub -> Settings -> Developer settings -> Personal access tokens). Never paste the token into the repo.

## 5. Check on GitHub

Open the repo page, confirm the README renders, the Mermaid diagram shows and all images load. Optionally add the topics `grafana`, `alloy`, `prometheus`, `loki`, `aws-ec2`, `observability`, `devops`.
