<div align="center">

# `[05]` Synchronization and collaboration

**Share work with others. Fetch, pull, push, merge, rebase and cherry-pick changes between branches and remotes.**

![commands](https://img.shields.io/badge/commands-24-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-3-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../04-branching-and-parallel-development/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../06-history-review-and-diagnosis/README.md)

</div>

---

**Main tools:** `git fetch, git push, git merge`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git fetch origin` | Download remote changes without integrating into the current branch. |
| `git fetch --all` | Fetch configured remotes; synchronize remote-tracking references. |
| `git fetch --prune` | Remove obsolete remote-tracking branches; keep the view current. |
| `git pull` | Fetch and integrate upstream changes according to configuration. |
| `git pull --ff-only` | Update only by fast-forward; prevent an unintended merge commit. |
| `git pull --rebase` | Replay local commits on updated upstream; keep a linear history. |
| `git push` | Upload commits according to tracking and push configuration. |
| `git push -u origin main` | Publish main and set upstream; simplify later pushes. |
| `git push origin feature` | Publish a particular branch; share feature development. |
| `git push --all origin` | Push all local branches to the remote; useful for migrations. |
| `git push origin --tags` | Publish all local tags; share release markers. |
| `git push origin --delete feature` | 🔶 **CAUTION** — Delete a remote branch; coordinate with teammates. |
| `git push --force-with-lease origin feature` | 🔶 **CAUTION** — Rewrite remote history only if the expected remote state matches. |
| `git merge origin/main` | Integrate fetched upstream main into current branch. |
| `git merge feature` | Combine feature commits with current branch. |
| `git merge --no-ff feature` | Require a merge commit; preserve explicit feature integration history. |
| `git merge --abort` | Attempt to cancel an in-progress merge; return to pre-merge state. |
| `git mergetool` | Open configured merge tools; resolve conflicts. |
| `git rebase main` | Replay current commits onto main; avoid rebasing shared history. |
| `git rebase -i HEAD~3` | 🔶 **CAUTION** — Interactively edit recent commits; use on unpublished history. |
| `git rebase --continue` | Resume after resolving rebase conflicts. |
| `git rebase --abort` | Cancel the in-progress rebase. |
| `git cherry-pick COMMIT` | Apply a specific commit to the current branch; useful for targeted fixes. |
| `git cherry-pick --abort` | Cancel an in-progress cherry-pick. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git fetch origin
git fetch --all
git fetch --prune
git pull
git pull --ff-only
git pull --rebase
git push
git push -u origin main
git push origin feature
git push --all origin
git push origin --tags
git push origin --delete feature
git push --force-with-lease origin feature
git merge origin/main
git merge feature
git merge --no-ff feature
git merge --abort
git mergetool
git rebase main
git rebase -i HEAD~3
git rebase --continue
git rebase --abort
git cherry-pick COMMIT
git cherry-pick --abort
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `git push origin --delete feature`
- 🔶 **CAUTION** `git push --force-with-lease origin feature`
- 🔶 **CAUTION** `git rebase -i HEAD~3`

---

<div align="center">

[⬅ Previous](../04-branching-and-parallel-development/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../06-history-review-and-diagnosis/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
