# Push this portfolio to GitHub (WSL)

Repo: `https://github.com/Jhansi-112/grafana-cloud-observability-alloy`

## 1. Unzip into a temporary folder

Keep the quotes: the Windows folder name has a space.

```bash
cd ~
rm -rf ~/p12-portfolio && mkdir ~/p12-portfolio
unzip "/mnt/c/Users/Deviant Neotic/Downloads/portfolio-project-12-v4.zip" -d ~/p12-portfolio
ls ~/p12-portfolio/portfolio-project-12
```

## 2. Copy into your repo folder

```bash
cd ~/grafana-cloud-observability-alloy
mkdir -p assets screenshots notes
cp ~/p12-portfolio/portfolio-project-12/README.md .
cp ~/p12-portfolio/portfolio-project-12/push-to-github.md .
cp ~/p12-portfolio/portfolio-project-12/assets/*.png assets/
cp ~/p12-portfolio/portfolio-project-12/screenshots/*.jpg screenshots/    # overwrites the old screenshots with the clean ones
cp -n ~/p12-portfolio/portfolio-project-12/notes/*.md notes/              # -n keeps your existing notes
```

## 3. Clean up old files the new README replaces

The screenshot file names are the same as before, so nothing needs deleting. If an older version of the repo has other images, list them first:

```bash
git ls-files screenshots assets
```

Remove only files that the new `README.md` no longer uses (replace the names), for example:

```bash
# git rm screenshots/<old-name-not-in-README>.jpg
```

## 4. Check for secrets BEFORE you commit

```bash
grep -rniE "glc_|BEGIN (RSA )?PRIVATE KEY" . --exclude-dir=.git || echo "no token found, safe"
git ls-files | grep -iE "\.(pem|csv)$" || echo "no .pem/.csv tracked, safe"
```

> **Warning:** never copy `alloy-key.pem`, `ansible-key.pem`, any `*_accessKeys.csv` or the password `.txt` from your Desktop into the repo. Do not use `git add .`.

## 5. Commit and push (specific paths only)

```bash
git status
git add README.md push-to-github.md assets screenshots notes
git commit -m "Rebuild Project 12 portfolio: architecture diagrams, step banners and clean screenshots"
git push
```

If GitHub asks for a password, use a personal access token (classic, `repo` scope), never your account password.

## 6. Check on GitHub

Open the repo page and confirm the README renders, the Mermaid diagrams show and every image loads. Optional topics: `grafana`, `alloy`, `prometheus`, `loki`, `aws-ec2`, `observability`, `devops`.
