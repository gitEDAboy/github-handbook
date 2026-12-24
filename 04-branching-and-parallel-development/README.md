<div align="center">

# `[04]` Branching and parallel development

**Work on several things at once. Create, switch, rename and delete branches, and use worktrees for parallel checkouts.**

![commands](https://img.shields.io/badge/commands-17-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-1-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../03-stage-commit-and-manage-files/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../05-synchronization-and-collaboration/README.md)

</div>

---

**Main tools:** `git branch, git switch, git worktree`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git branch` | List local branches; see available work streams. |
| `git branch -a` | List local and remote-tracking branches. |
| `git branch -r` | List remote-tracking branches; discover server branches after fetching. |
| `git branch -vv` | Show upstream and tracking information for local branches. |
| `git branch feature` | Create a new branch without switching. |
| `git switch feature` | Switch to an existing local branch. |
| `git switch -c feature` | Create and switch to a branch; isolate a task. |
| `git checkout main` | Switch using the older, widely supported command. |
| `git checkout -b feature` | Create and check out a branch using legacy syntax. |
| `git switch -` | Return to the previously checked-out branch. |
| `git branch -m NEWNAME` | Rename the current branch locally. |
| `git branch -d feature` | Delete a local branch only if safely merged. |
| `git branch -D feature` | 🔶 **CAUTION** — Force-delete a local branch; check for unmerged commits. |
| `git branch --set-upstream-to=origin/main main` | Assign tracking to main; simplifies pull and push. |
| `git worktree list` | List linked working directories; inspect parallel checkouts. |
| `git worktree add ../feature -b feature` | Create a separate checkout and branch; work on multiple tasks. |
| `git worktree remove ../feature` | Remove a linked checkout; clean up finished work. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git branch
git branch -a
git branch -r
git branch -vv
git branch feature
git switch feature
git switch -c feature
git checkout main
git checkout -b feature
git switch -
git branch -m NEWNAME
git branch -d feature
git branch -D feature
git branch --set-upstream-to=origin/main main
git worktree list
git worktree add ../feature -b feature
git worktree remove ../feature
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `git branch -D feature`

---

<div align="center">

[⬅ Previous](../03-stage-commit-and-manage-files/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../05-synchronization-and-collaboration/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
