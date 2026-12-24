<div align="center">

# `[10]` Issues, labels and project planning

**Plan and track work. Manage issues, labels and project boards without leaving the command line.**

![commands](https://img.shields.io/badge/commands-29-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-2-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../09-pull-requests-and-code-reviews/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../11-releases-packages-of-work-and-artifacts/README.md)

</div>

---

**Main tools:** `gh issue, gh label, gh project`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh issue create` | Report a bug or task; capture actionable work. |
| `gh issue list` | List issues; prioritize open work. |
| `gh issue view 12` | Read issue details; understand requirements. |
| `gh issue edit 12` | Update title, labels or other issue metadata. |
| `gh issue comment 12 --body "Reproduced"` | Add evidence and status updates. |
| `gh issue close 12` | Close a resolved or obsolete issue. |
| `gh issue reopen 12` | Reopen unresolved work. |
| `gh issue develop 12 --checkout` | Create and check out a linked development branch. |
| `gh issue pin 12` | Highlight a high-priority issue. |
| `gh issue unpin 12` | Remove issue prominence. |
| `gh issue transfer 12 OWNER/REPO` | Move an issue to another repository with permission. |
| `gh issue lock 12` | Moderate an issue conversation. |
| `gh issue unlock 12` | Allow conversation again. |
| `gh issue delete 12` | 🔶 **CAUTION** — Delete an issue; prefer closing if history matters. |
| `gh issue status` | Review issues relevant to your account. |
| `gh label list` | Inspect labels; organize triage. |
| `gh label create bug --color d73a4a` | Create a label for categorizing defects. |
| `gh label edit bug` | Update a label; standardize classifications. |
| `gh label clone OWNER/SOURCE` | Copy labels from a source repository; normalize workflows. |
| `gh label delete bug` | 🔶 **CAUTION** — Delete a label; may remove classification from issues. |
| `gh project list --owner OWNER` | List project boards; find work plans. |
| `gh project create --owner OWNER --title "Roadmap"` | Create a project for tracking work. |
| `gh project view 1 --owner OWNER` | Inspect project details. |
| `gh project item-list 1 --owner OWNER` | List project items; review tracked work. |
| `gh project field-list 1 --owner OWNER` | Inspect project fields; understand workflow metadata. |
| `gh project item-add 1 --owner OWNER --url ISSUE_URL` | Add a GitHub issue or PR to the project. |
| `gh project item-create 1 --owner OWNER --title "Task"` | Add a draft task directly to the board. |
| `gh project field-create 1 --owner OWNER --name Priority --data-type TEXT` | Create a custom tracking field. |
| `gh project close 1 --owner OWNER` | Close a completed project board. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh issue create
gh issue list
gh issue view 12
gh issue edit 12
gh issue comment 12 --body "Reproduced"
gh issue close 12
gh issue reopen 12
gh issue develop 12 --checkout
gh issue pin 12
gh issue unpin 12
gh issue transfer 12 OWNER/REPO
gh issue lock 12
gh issue unlock 12
gh issue delete 12
gh issue status
gh label list
gh label create bug --color d73a4a
gh label edit bug
gh label clone OWNER/SOURCE
gh label delete bug
gh project list --owner OWNER
gh project create --owner OWNER --title "Roadmap"
gh project view 1 --owner OWNER
gh project item-list 1 --owner OWNER
gh project field-list 1 --owner OWNER
gh project item-add 1 --owner OWNER --url ISSUE_URL
gh project item-create 1 --owner OWNER --title "Task"
gh project field-create 1 --owner OWNER --name Priority --data-type TEXT
gh project close 1 --owner OWNER
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh issue delete 12`
- 🔶 **CAUTION** `gh label delete bug`

---

<div align="center">

[⬅ Previous](../09-pull-requests-and-code-reviews/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../11-releases-packages-of-work-and-artifacts/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
