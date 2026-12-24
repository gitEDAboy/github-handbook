<div align="center">

# `[06]` History, review and diagnosis

**Find out what happened and why. Read logs, compare branches, blame lines, search code, and bisect to locate a bug.**

![commands](https://img.shields.io/badge/commands-26-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-0-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../05-synchronization-and-collaboration/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../07-undo-recover-and-temporary-work/README.md)

</div>

---

**Main tools:** `git log, git diff, git bisect`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git log` | Show commit history; trace changes. |
| `git log --oneline` | Summarize commits compactly; navigate history. |
| `git log --graph --oneline --all` | Visualize branch and merge relationships. |
| `git log -n 5` | Inspect the five most recent commits. |
| `git log --author="Name"` | Find commits by author; review contributions. |
| `git log -- FILE` | Trace commits affecting a particular file. |
| `git show COMMIT` | Inspect a commit and its changes. |
| `git show HEAD:FILE` | Inspect committed version of a path without checking it out. |
| `git diff main...feature` | Compare feature against the merge base; review introduced changes. |
| `git diff --stat main feature` | Summarize changed files and line counts. |
| `git diff --name-only main feature` | List changed paths; scope reviews. |
| `git difftool` | Use a visual diff tool; inspect changes. |
| `git shortlog -sn --all` | Summarize commit counts by author across refs. |
| `git blame FILE` | Identify the most recent commit touching each line; investigate context. |
| `git grep -n "pattern"` | Search tracked files with line numbers; locate implementation. |
| `git log -S "symbol"` | Find changes in occurrence counts of a specific string. |
| `git log -G "regex"` | Find commits with matching changed lines. |
| `git describe --tags` | Describe a commit relative to reachable tags; identify builds. |
| `git rev-parse HEAD` | Print the current commit ID; pin builds and experiments. |
| `git merge-base main feature` | Find shared ancestry; reason about branch divergence. |
| `git bisect start` | Begin binary search for a regression. |
| `git bisect bad` | Mark the current test result as bad. |
| `git bisect good COMMIT` | Mark a known-good commit; narrow the suspected range. |
| `git bisect run ./test.sh` | Automate testing during bisect; identify a regression efficiently. |
| `git bisect reset` | Exit bisect and restore the original checkout. |
| `git range-diff OLD_RANGE NEW_RANGE` | Compare two commit series; review rebased patches. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git log
git log --oneline
git log --graph --oneline --all
git log -n 5
git log --author="Name"
git log -- FILE
git show COMMIT
git show HEAD:FILE
git diff main...feature
git diff --stat main feature
git diff --name-only main feature
git difftool
git shortlog -sn --all
git blame FILE
git grep -n "pattern"
git log -S "symbol"
git log -G "regex"
git describe --tags
git rev-parse HEAD
git merge-base main feature
git bisect start
git bisect bad
git bisect good COMMIT
git bisect run ./test.sh
git bisect reset
git range-diff OLD_RANGE NEW_RANGE
```

---

<div align="center">

[⬅ Previous](../05-synchronization-and-collaboration/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../07-undo-recover-and-temporary-work/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
