<div align="center">

# `[02]` Create, clone and organize repositories

**Start a project or copy one. Create repositories, clone them in different ways, manage remotes, and handle repositories on GitHub.**

![commands](https://img.shields.io/badge/commands-29-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-2-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../01-initial-setup-and-help/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../03-stage-commit-and-manage-files/README.md)

</div>

---

**Main tools:** `git init, git clone, gh repo`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git init` | Initialize a local repository; start tracking a project. |
| `git init -b main` | Initialize with main as the initial branch. |
| `git clone URL` | Download a repository and its history; start local development. |
| `git clone URL project` | Clone into a chosen directory; organize local workspaces. |
| `git clone --branch dev URL` | Check out the selected branch after cloning; start work on dev. |
| `git clone --single-branch --branch main URL` | Fetch only main's history by default; reduce transfer size. |
| `git clone --depth 1 URL` | Create a shallow clone; save time and space with limited history. |
| `git clone --recurse-submodules URL` | Clone nested dependencies too; prepare a complete checkout. |
| `git clone --mirror URL` | Copy all refs into a bare mirror; useful for authorized migrations and backup. |
| `git remote -v` | List remote URLs; check which repositories are connected. |
| `git remote add origin URL` | Connect a new remote; enable pushing or fetching. |
| `git remote set-url origin URL` | Change a remote's destination; useful after migration. |
| `git remote rename origin upstream` | Rename a remote; distinguish original and fork. |
| `git remote remove upstream` | Remove a connection locally; does not delete the remote repository. |
| `git remote show origin` | Inspect tracking and remote branch information. |
| `gh repo create my-project --private` | Create a private GitHub repository; restrict access. |
| `gh repo create my-project --public` | Create a public repository; share open work. |
| `gh repo create my-project --private --source=. --push` | Publish an existing local repository privately; uploads local commits. |
| `gh repo clone OWNER/REPO` | Clone from GitHub using its owner/name shortcut. |
| `gh repo fork OWNER/REPO --clone` | Create a permitted fork and clone it. |
| `gh repo list OWNER` | List an owner's repositories; locate projects. |
| `gh repo view OWNER/REPO` | Inspect a repository's details; verify identity and visibility. |
| `gh repo rename NEWNAME` | Rename the current repository; update project identity. |
| `gh repo set-default OWNER/REPO` | Choose the default repo for CLI operations from a local checkout. |
| `gh repo sync OWNER/FORK` | Sync a fork with its upstream; reduce divergence. |
| `gh repo archive OWNER/REPO` | Make a repository read-only; preserve inactive projects. |
| `gh repo unarchive OWNER/REPO` | Restore an archived repository to active use. |
| `gh repo delete OWNER/REPO` | 🔶 **CAUTION** — Delete a GitHub repository with suitable authorization; removes server-side project data. |
| `gh repo edit OWNER/REPO --visibility private --accept-visibility-change-consequences` | 🔶 **CAUTION** — Change a standalone repository to private; existing public copies/forks remain public. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git init
git init -b main
git clone URL
git clone URL project
git clone --branch dev URL
git clone --single-branch --branch main URL
git clone --depth 1 URL
git clone --recurse-submodules URL
git clone --mirror URL
git remote -v
git remote add origin URL
git remote set-url origin URL
git remote rename origin upstream
git remote remove upstream
git remote show origin
gh repo create my-project --private
gh repo create my-project --public
gh repo create my-project --private --source=. --push
gh repo clone OWNER/REPO
gh repo fork OWNER/REPO --clone
gh repo list OWNER
gh repo view OWNER/REPO
gh repo rename NEWNAME
gh repo set-default OWNER/REPO
gh repo sync OWNER/FORK
gh repo archive OWNER/REPO
gh repo unarchive OWNER/REPO
gh repo delete OWNER/REPO
gh repo edit OWNER/REPO --visibility private --accept-visibility-change-consequences
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh repo delete OWNER/REPO`
- 🔶 **CAUTION** `gh repo edit OWNER/REPO --visibility private --accept-visibility-change-consequences`

---

<div align="center">

[⬅ Previous](../01-initial-setup-and-help/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../03-stage-commit-and-manage-files/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
