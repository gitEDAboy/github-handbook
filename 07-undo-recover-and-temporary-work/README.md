<div align="center">

# `[07]` Undo, recover and temporary work

**Fix mistakes safely. Stash unfinished work, recover lost commits, revert or reset history, and clean untracked files.**

![commands](https://img.shields.io/badge/commands-17-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-5-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../06-history-review-and-diagnosis/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../08-tags-versions-backups-and-submodules/README.md)

</div>

---

**Main tools:** `git stash, git reset, git reflog`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git stash push -m "WIP"` | Temporarily store tracked uncommitted changes. |
| `git stash push -u` | Also stash untracked files; clear the workspace. |
| `git stash list` | List saved work; locate a temporary snapshot. |
| `git stash show -p stash@{0}` | Inspect a stash patch; identify the correct work. |
| `git stash apply stash@{0}` | Restore a stash without removing it. |
| `git stash pop` | Apply and, if successful, remove the latest stash. |
| `git stash branch recovery stash@{0}` | Create a branch from the stash's original base; recover work. |
| `git stash drop stash@{0}` | 🔶 **CAUTION** — Delete a selected stash. |
| `git reflog` | Inspect local ref movements; find recently lost commit IDs. |
| `git branch recovery COMMIT` | Create a branch at a recovered commit; preserve it. |
| `git revert COMMIT` | Create a new inverse commit; safer for shared history. |
| `git reset --soft HEAD~1` | 🔶 **CAUTION** — Move branch back but keep changes staged. |
| `git reset --mixed HEAD~1` | 🔶 **CAUTION** — Move branch back; retain changes unstaged. |
| `git reset --hard HEAD~1` | 🟧 **DANGER** — Move branch back and discard tracked local changes. |
| `git clean -nd` | Preview untracked files/directories that would be removed. |
| `git clean -fd` | 🟧 **DANGER** — Delete untracked files/directories; preview first. |
| `git restore --source=COMMIT FILE` | Restore a file from a specific commit; review before staging. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git stash push -m "WIP"
git stash push -u
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git stash pop
git stash branch recovery stash@{0}
git stash drop stash@{0}
git reflog
git branch recovery COMMIT
git revert COMMIT
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git clean -nd
git clean -fd
git restore --source=COMMIT FILE
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `git stash drop stash@{0}`
- 🔶 **CAUTION** `git reset --soft HEAD~1`
- 🔶 **CAUTION** `git reset --mixed HEAD~1`
- 🟧 **DANGER** `git reset --hard HEAD~1`
- 🟧 **DANGER** `git clean -fd`

---

<div align="center">

[⬅ Previous](../06-history-review-and-diagnosis/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../08-tags-versions-backups-and-submodules/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
