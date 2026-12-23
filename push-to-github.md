# Push this portfolio to GitHub (WSL)

Repo: `https://github.com/Jhansi-112/grafana-cloud-observability-alloy`

## 1. Unzip into a temporary folder

Keep the quotes: the Windows folder name has a space.

```bash
cd ~
rm -rf ~/p12-portfolio && mkdir ~/p12-portfolio
unzip "/mnt/c/Users/Deviant Neotic/Downloads/portfolio-project-12-v5.zip" -d ~/p12-portfolio
ls ~/p12-portfolio/portfolio-project-12
```

## 2. Remove the old screenshots and assets from the repo

The new screenshots have new names, so delete the old ones in Git first (before copying the new folders):

```bash
cd ~/grafana-cloud-observability-alloy
git rm -r --ignore-unmatch screenshots assets
git status --short | head
```

## 3. Copy the new files in

```bash
mkdir -p assets screenshots notes
cp ~/p12-portfolio/portfolio-project-12/README.md .
cp ~/p12-portfolio/portfolio-project-12/push-to-github.md .
cp ~/p12-portfolio/portfolio-project-12/assets/*.png assets/
cp ~/p12-portfolio/portfolio-project-12/screenshots/*.jpg screenshots/
cp -n ~/p12-portfolio/portfolio-project-12/notes/*.md notes/     # -n keeps your existing notes
ls screenshots | wc -l       # expect 43
```

## 4. Check for secrets BEFORE you commit

```bash
grep -rniE "glc_[A-Za-z0-9]{10,}|BEGIN (RSA )?PRIVATE KEY|@gmail\.com" . --exclude-dir=.git || echo "no token or email found, safe"
git ls-files | grep -iE "\.(pem|csv)$" || echo "no .pem/.csv tracked, safe"
```

> **Warning:** never copy `alloy-key.pem`, any `*_accessKeys.csv` or a password `.txt` into the repo. Do not use `git add .`.

## 5. Commit and push (specific paths only)

```bash
git status
git add README.md push-to-github.md assets screenshots notes
git commit -m "Rebuild Project 12 portfolio v5: hero, diagrams, 43 step screenshots"
git push
```

If GitHub asks for a password, use a personal access token (classic, `repo` scope), never your account password.
