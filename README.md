<div align="center">

<img src="assets/banner.svg" alt="Deepak Nair's GitHub Handbook" width="100%"/>

![commands](https://img.shields.io/badge/commands-345-E8730C?style=for-the-badge&labelColor=0A0A0A)
![categories](https://img.shields.io/badge/categories-16-E8730C?style=for-the-badge&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=for-the-badge&labelColor=0A0A0A)

**A practical, categorized catalog of Git and GitHub CLI commands.**
Every command is the same on Windows, Linux and macOS.

</div>

---

> ⚡ **In a hurry?** The [one-page cheat sheet](CHEATSHEET.md) has the commands you use every day.

## What this is

Git manages local version history and remote synchronization. The GitHub CLI (`gh`) manages GitHub features such as pull requests, issues, repositories, workflows and access. This handbook lists **345 commands in 16 categories**, each with a plain explanation of what it does and why it helps.

## Quick start

Install the tools, then sign in once.

| System | Install Git | Install GitHub CLI |
| :--- | :--- | :--- |
| **macOS** | `brew install git` | `brew install gh` |
| **Windows** | `winget install --id Git.Git -e` | `winget install --id GitHub.cli` |
| **Linux (Debian/Ubuntu)** | `sudo apt install git` | `sudo apt install gh` |
| **Linux (Fedora)** | `sudo dnf install git` | `sudo dnf install gh` |

```text
gh auth login
git --version
gh --version
```

## Quick daily workflow

Clone, branch for an experiment, record changes and open a pull request. This keeps `main` stable and your experiments reproducible.

```text
git clone URL
cd REPO
git switch -c experiment
git status
git add FILE
git commit -m "Record experiment changes"
git push -u origin experiment
gh pr create
```

> Never commit passwords, access tokens, proprietary assets or oversized generated outputs unless you are authorized to.

## How to read the commands

| Style | Meaning |
| :--- | :--- |
| `git` / `gh` | Git handles local history. `gh` handles GitHub features. |
| `UPPERCASE` words | Placeholders such as `OWNER`, `REPO`, `FILE`, `URL`. Replace them with real values. |
| 🔶 **CAUTION** | Can overwrite history, remove data or change access. Check first. |
| 🟧 **DANGER** | Discards work or deletes files. Preview, back up, then run. |

**Windows, Linux and macOS:** the commands are identical in PowerShell, Command Prompt, Git Bash, Terminal and any Linux shell. Only file paths and quote style can differ. If a quoted message misbehaves in Command Prompt, use double quotes.

## Task index

| # | Category | Commands |
| :-: | :--- | :-: |
| **01** | [Initial setup and help](01-initial-setup-and-help/README.md) | 20 |
| **02** | [Create, clone and organize repositories](02-create-clone-and-organize-repositories/README.md) | 29 |
| **03** | [Stage, commit and manage files](03-stage-commit-and-manage-files/README.md) | 21 |
| **04** | [Branching and parallel development](04-branching-and-parallel-development/README.md) | 17 |
| **05** | [Synchronization and collaboration](05-synchronization-and-collaboration/README.md) | 24 |
| **06** | [History, review and diagnosis](06-history-review-and-diagnosis/README.md) | 26 |
| **07** | [Undo, recover and temporary work](07-undo-recover-and-temporary-work/README.md) | 17 |
| **08** | [Tags, versions, backups and submodules](08-tags-versions-backups-and-submodules/README.md) | 21 |
| **09** | [Pull requests and code reviews](09-pull-requests-and-code-reviews/README.md) | 22 |
| **10** | [Issues, labels and project planning](10-issues-labels-and-project-planning/README.md) | 29 |
| **11** | [Releases, packages of work and artifacts](11-releases-packages-of-work-and-artifacts/README.md) | 11 |
| **12** | [GitHub Actions, CI/CD and maintenance](12-github-actions-ci-cd-and-maintenance/README.md) | 19 |
| **13** | [Repository security, access and governance](13-repository-security-access-and-governance/README.md) | 19 |
| **14** | [Search, snippets and discussions](14-search-snippets-and-discussions/README.md) | 19 |
| **15** | [Advanced Git internals, integrations and patches](15-advanced-git-internals-integrations-and-patches/README.md) | 27 |
| **16** | [Cloud development and command-line customization](16-cloud-development-and-command-line-customization/README.md) | 24 |

## Repository layout

```text
github-handbook/
├── README.md
├── CHEATSHEET.md
├── SAFETY.md
├── PUBLISH.md
├── LICENSE
├── .gitignore
├── assets/
│   └── banner.svg
├── 01-initial-setup-and-help/
│   └── README.md
├── 02-create-clone-and-organize-repositories/
│   └── README.md
├── 03-stage-commit-and-manage-files/
│   └── README.md
├── 04-branching-and-parallel-development/
│   └── README.md
├── 05-synchronization-and-collaboration/
│   └── README.md
├── 06-history-review-and-diagnosis/
│   └── README.md
├── 07-undo-recover-and-temporary-work/
│   └── README.md
├── 08-tags-versions-backups-and-submodules/
│   └── README.md
├── 09-pull-requests-and-code-reviews/
│   └── README.md
├── 10-issues-labels-and-project-planning/
│   └── README.md
├── 11-releases-packages-of-work-and-artifacts/
│   └── README.md
├── 12-github-actions-ci-cd-and-maintenance/
│   └── README.md
├── 13-repository-security-access-and-governance/
│   └── README.md
├── 14-search-snippets-and-discussions/
│   └── README.md
├── 15-advanced-git-internals-integrations-and-patches/
│   └── README.md
├── 16-cloud-development-and-command-line-customization/
│   └── README.md
```

## Official references

| Reference | What it covers |
| :--- | :--- |
| [Git command reference](https://git-scm.com/docs) | Official Git manual with a complete command index |
| [GitHub CLI manual](https://cli.github.com/manual/gh) | Every `gh` command family, option and example |
| [GitHub Git cheat sheet](https://docs.github.com/en/get-started/git-basics/git-cheatsheet) | GitHub's quick reference for common operations |
| [Pro Git book](https://git-scm.com/book/en/v2) | Free, detailed guide to Git concepts and workflows |
| [GitHub CLI install and auth](https://cli.github.com/manual/) | Official setup and sign-in guidance |
| [Repository visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility) | Visibility rules, including public forks |
| [Complete Git command index](https://git-scm.com/docs/git#_git_commands) | Every documented Git command |
| [GitHub REST API](https://docs.github.com/en/rest) | More operations through `gh api` |

For any command you don't recognise, run `git help COMMAND` or `gh COMMAND --help`.

---

<div align="center">

**New here? Start with the [one-page CHEATSHEET](CHEATSHEET.md). Before a destructive command, read [SAFETY.md](SAFETY.md).**

<sub>Deepak Nair's GitHub Handbook · MIT License</sub>

</div>
