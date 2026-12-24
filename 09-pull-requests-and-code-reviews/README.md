<div align="center">

# `[09]` Pull requests and code reviews

**Propose and review changes on GitHub. Create, inspect, review, update and merge pull requests from the terminal.**

![commands](https://img.shields.io/badge/commands-22-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-0-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../08-tags-versions-backups-and-submodules/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../10-issues-labels-and-project-planning/README.md)

</div>

---

**Main tools:** `gh pr`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh pr create` | Interactively create a pull request; propose code changes. |
| `gh pr create --draft` | Create a draft pull request; invite early feedback. |
| `gh pr list` | List pull requests; discover active work. |
| `gh pr view 123` | Inspect a pull request; read its context. |
| `gh pr checkout 123` | Check out PR code locally; test proposed changes. |
| `gh pr diff 123` | Review changes proposed by a pull request. |
| `gh pr checks 123` | Inspect automated checks; evaluate merge readiness. |
| `gh pr status` | See your relevant pull requests. |
| `gh pr comment 123 --body "Looks good"` | Post feedback; communicate review findings. |
| `gh pr review 123 --approve` | Approve a pull request when authorized. |
| `gh pr review 123 --request-changes --body "Fix tests"` | Request revisions; prevent premature integration. |
| `gh pr edit 123` | Modify pull request metadata; clarify context. |
| `gh pr ready 123` | Mark a draft ready for review. |
| `gh pr update-branch 123` | Update the pull request branch with its base. |
| `gh pr merge 123 --merge` | Merge using a merge commit when repository rules permit. |
| `gh pr merge 123 --squash` | Combine submitted commits into one; simplify main history. |
| `gh pr merge 123 --rebase` | Rebase and merge when the repository allows it. |
| `gh pr close 123` | Close without merging; decline or postpone proposed changes. |
| `gh pr reopen 123` | Restore a closed pull request to review. |
| `gh pr revert 123` | Create a revert pull request for a merged PR. |
| `gh pr lock 123` | Limit conversation activity when moderation is needed. |
| `gh pr unlock 123` | Reopen a locked conversation. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh pr create
gh pr create --draft
gh pr list
gh pr view 123
gh pr checkout 123
gh pr diff 123
gh pr checks 123
gh pr status
gh pr comment 123 --body "Looks good"
gh pr review 123 --approve
gh pr review 123 --request-changes --body "Fix tests"
gh pr edit 123
gh pr ready 123
gh pr update-branch 123
gh pr merge 123 --merge
gh pr merge 123 --squash
gh pr merge 123 --rebase
gh pr close 123
gh pr reopen 123
gh pr revert 123
gh pr lock 123
gh pr unlock 123
```

---

<div align="center">

[⬅ Previous](../08-tags-versions-backups-and-submodules/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../10-issues-labels-and-project-planning/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
