<div align="center">

# `[01]` Initial setup and help

**Set up Git and the GitHub CLI before you start. Check versions, set your identity, sign in, and learn where to find help.**

![commands](https://img.shields.io/badge/commands-20-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-0-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Home](../README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../02-create-clone-and-organize-repositories/README.md)

</div>

---

**Main tools:** `git config, gh auth`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git --version` | Check the installed Git version; identifies available features. |
| `git help -a` | List installed Git commands; discover advanced tools. |
| `git help clone` | Read the manual for clone; verify syntax before running. |
| `git config --list` | Inspect Git settings; diagnose configuration problems. |
| `git config --global user.name "Your Name"` | Set your commit author name; makes contributions attributable. |
| `git config --global user.email "you@example.com"` | Set your commit email; associate work with the intended account. |
| `git config --global init.defaultBranch main` | Choose main as the initial branch for future repositories. |
| `git config --local user.email "work@example.com"` | Use a project-specific identity; separates work and personal commits. |
| `git config --show-origin --list` | Trace settings to their configuration files; troubleshoot conflicting values. |
| `git config --global core.editor "code --wait"` | Choose VS Code as Git's editor, if installed; simplifies commit messages. |
| `gh --version` | Check GitHub CLI version; verify support for features. |
| `gh auth login` | Authenticate with GitHub; enables authorized server operations. |
| `gh auth status` | Check the active account and login state. |
| `gh auth switch` | Select another authenticated account; avoid working under the wrong identity. |
| `gh auth setup-git` | Configure Git to use GitHub CLI credentials; simplify authenticated remote access. |
| `gh auth refresh` | Refresh authentication scopes when additional authorized access is needed. |
| `gh auth logout` | Sign out of GitHub CLI; helps protect shared terminals. |
| `gh help reference` | Display the CLI command reference; find commands and options. |
| `gh config list` | Inspect GitHub CLI preferences. |
| `gh config set editor "code --wait"` | Set the editor used by GitHub CLI, if installed. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git --version
git help -a
git help clone
git config --list
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --local user.email "work@example.com"
git config --show-origin --list
git config --global core.editor "code --wait"
gh --version
gh auth login
gh auth status
gh auth switch
gh auth setup-git
gh auth refresh
gh auth logout
gh help reference
gh config list
gh config set editor "code --wait"
```

---

<div align="center">

[⬅ Home](../README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../02-create-clone-and-organize-repositories/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
