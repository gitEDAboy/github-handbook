<div align="center">

# `[16]` Cloud development and command-line customization

**Work in the cloud and make the CLI yours. Manage Codespaces, aliases, extensions, completions and configuration.**

![commands](https://img.shields.io/badge/commands-24-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-1-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../15-advanced-git-internals-integrations-and-patches/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Safety ➡](../SAFETY.md)

</div>

---

**Main tools:** `gh codespace, gh alias, gh extension`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh codespace list` | List remote development environments; manage workspaces. |
| `gh codespace create` | Create a Codespace interactively; develop in a cloud environment. |
| `gh codespace ssh` | Connect to a Codespace shell; work remotely. |
| `gh codespace code` | Open a Codespace in VS Code; continue development. |
| `gh codespace view` | Inspect a Codespace's details. |
| `gh codespace logs` | Inspect environment logs; diagnose setup problems. |
| `gh codespace rebuild` | Rebuild a Codespace container; apply development environment changes. |
| `gh codespace stop` | Stop an environment; reduce unnecessary resource consumption. |
| `gh codespace delete` | 🔶 **CAUTION** — Delete a Codespace; save unpushed work first. |
| `gh codespace ports` | List forwarded ports; understand exposure. |
| `gh codespace cp --help` | Learn to copy files between local and remote workspaces. |
| `gh alias list` | List CLI aliases; discover shortcuts. |
| `gh alias set prs "pr list"` | Create a reusable shortcut; simplify routine work. |
| `gh alias delete prs` | Remove an obsolete shortcut. |
| `gh extension list` | List installed CLI extensions; audit added capabilities. |
| `gh extension search TOPIC` | Discover community extensions; evaluate their trustworthiness. |
| `gh extension install OWNER/REPO` | Install a reviewed extension; add CLI capabilities. |
| `gh extension upgrade --all` | Update extensions; review changes and trust before upgrading. |
| `gh extension remove NAME` | Remove an extension; minimize unused tooling. |
| `gh completion --shell bash` | Generate Bash completions; discover commands faster. |
| `gh config get editor` | Inspect one CLI preference. |
| `gh config clear-cache` | Clear GitHub CLI's cache; troubleshoot stale responses. |
| `gh api --help` | Inspect REST/GraphQL request syntax; automate authorized operations. |
| `gh licenses` | Show licensing information for CLI software. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh codespace list
gh codespace create
gh codespace ssh
gh codespace code
gh codespace view
gh codespace logs
gh codespace rebuild
gh codespace stop
gh codespace delete
gh codespace ports
gh codespace cp --help
gh alias list
gh alias set prs "pr list"
gh alias delete prs
gh extension list
gh extension search TOPIC
gh extension install OWNER/REPO
gh extension upgrade --all
gh extension remove NAME
gh completion --shell bash
gh config get editor
gh config clear-cache
gh api --help
gh licenses
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh codespace delete`

---

<div align="center">

[⬅ Previous](../15-advanced-git-internals-integrations-and-patches/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Safety ➡](../SAFETY.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
