<div align="center">

# `[14]` Search, snippets and discussions

**Find and share. Search GitHub, share snippets as gists, join discussions, and open the repository in your browser.**

![commands](https://img.shields.io/badge/commands-19-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-1-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../13-repository-security-access-and-governance/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../15-advanced-git-internals-integrations-and-patches/README.md)

</div>

---

**Main tools:** `gh search, gh gist, gh discussion`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh search repos "FPGA floorplanning"` | Discover repositories relevant to FPGA research. |
| `gh search code "module" --repo OWNER/REPO` | Search code in a chosen repository. |
| `gh search commits "fix"` | Find matching commit messages. |
| `gh search issues "timing violation"` | Find relevant issue discussions. |
| `gh search prs "partitioning"` | Find relevant pull requests. |
| `gh gist create FILE` | Share a code snippet as a gist; avoid confidential material. |
| `gh gist list` | List your gists; locate saved snippets. |
| `gh gist view GIST_ID` | Read a gist's contents. |
| `gh gist clone GIST_ID` | Download a gist and its history. |
| `gh gist edit GIST_ID` | Update a snippet; maintain examples. |
| `gh gist rename GIST_ID OLD NEW` | Rename a file within a gist. |
| `gh gist delete GIST_ID` | 🔶 **CAUTION** — Delete a gist; may remove shared material. |
| `gh discussion list` | List repository discussions; discover community topics. |
| `gh discussion view NUMBER` | Read a discussion; gather project context. |
| `gh discussion create` | Start a discussion on design or community questions. |
| `gh discussion comment NUMBER` | Contribute feedback to a discussion. |
| `gh discussion edit NUMBER` | Update discussion metadata or content. |
| `gh browse` | Open the current repository in the browser. |
| `gh status` | Show relevant GitHub activity; locate items needing attention. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh search repos "FPGA floorplanning"
gh search code "module" --repo OWNER/REPO
gh search commits "fix"
gh search issues "timing violation"
gh search prs "partitioning"
gh gist create FILE
gh gist list
gh gist view GIST_ID
gh gist clone GIST_ID
gh gist edit GIST_ID
gh gist rename GIST_ID OLD NEW
gh gist delete GIST_ID
gh discussion list
gh discussion view NUMBER
gh discussion create
gh discussion comment NUMBER
gh discussion edit NUMBER
gh browse
gh status
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh gist delete GIST_ID`

---

<div align="center">

[⬅ Previous](../13-repository-security-access-and-governance/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../15-advanced-git-internals-integrations-and-patches/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
