# Publish this handbook to your GitHub account

Run these from inside the `github-handbook` folder. Replace `YOUR-USERNAME` with your GitHub username.

## Option A: GitHub CLI (easiest)

```text
gh auth login
git init -b main
git add .
git commit -m "Add Git and GitHub command handbook"
gh repo create github-handbook --public --source=. --push
```

Use `--private` instead of `--public` if you want it private.

## Option B: plain Git

Create an empty repository named `github-handbook` on github.com first, then:

```text
git init -b main
git add .
git commit -m "Add Git and GitHub command handbook"
git remote add origin https://github.com/YOUR-USERNAME/github-handbook.git
git push -u origin main
```

## After pushing

Open the repository page. The banner, badges and tables show on the main page, and each category folder has its own page. In Settings, add a short description and topics such as `git`, `github`, `cli`, `cheatsheet`.
