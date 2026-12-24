<div align="center">

# `[03]` Stage, commit and manage files

**The everyday loop. Check status, stage changes, review diffs, commit, and rename or remove tracked files.**

![commands](https://img.shields.io/badge/commands-21-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-2-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../02-create-clone-and-organize-repositories/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../04-branching-and-parallel-development/README.md)

</div>

---

**Main tools:** `git add, git commit, git diff`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git status` | Inspect modified, staged and untracked files; check what will be committed. |
| `git status --short` | Get a compact status view; useful in daily work. |
| `git add FILE` | Stage a selected file; control the next commit. |
| `git add .` | Stage changes under the current directory; review before committing. |
| `git add -A` | Stage all tracked changes and untracked files across the repo. |
| `git add -p` | Interactively stage selected hunks; create focused commits. |
| `git diff` | Show unstaged tracked changes; review edits before staging. |
| `git diff --staged` | Show staged changes; check the intended commit. |
| `git diff HEAD` | Compare working tree changes to the latest commit. |
| `git commit -m "Message"` | Record staged changes; preserve an understandable history. |
| `git commit -a -m "Message"` | Commit tracked modifications/deletions; does not add untracked files. |
| `git commit --amend` | 🔶 **CAUTION** — Replace the last commit; fix an unpublished commit. |
| `git commit --allow-empty -m "Trigger"` | Create an empty commit; useful for intentional workflow triggers. |
| `git restore FILE` | 🔶 **CAUTION** — Discard unstaged tracked edits in FILE. |
| `git restore --staged FILE` | Unstage a file while retaining working-tree edits. |
| `git rm FILE` | Remove a tracked file and stage deletion. |
| `git rm --cached FILE` | Stop tracking a file while keeping the local copy. |
| `git mv OLD NEW` | Rename a tracked path and stage the change. |
| `git ls-files` | List tracked paths in the index; audit repository contents. |
| `git check-ignore -v FILE` | Explain why a path is ignored; troubleshoot .gitignore. |
| `git notes add -m "Note" COMMIT` | Attach metadata without changing the commit itself. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git status
git status --short
git add FILE
git add .
git add -A
git add -p
git diff
git diff --staged
git diff HEAD
git commit -m "Message"
git commit -a -m "Message"
git commit --amend
git commit --allow-empty -m "Trigger"
git restore FILE
git restore --staged FILE
git rm FILE
git rm --cached FILE
git mv OLD NEW
git ls-files
git check-ignore -v FILE
git notes add -m "Note" COMMIT
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `git commit --amend`
- 🔶 **CAUTION** `git restore FILE`

---

<div align="center">

[⬅ Previous](../02-create-clone-and-organize-repositories/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../04-branching-and-parallel-development/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
