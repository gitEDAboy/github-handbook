<div align="center">

<img src="assets/banner.svg" alt="Deepak Nair's GitHub Handbook" width="100%"/>

# `CHEATSHEET`  The commands you use every day

**One page. The essentials only. Same on Windows, Linux and macOS.**

[🏠 Full handbook](README.md) &nbsp;·&nbsp; [🟧 Safety](SAFETY.md)

</div>

---

> Replace uppercase words such as `URL`, `REPO`, `FILE`, `BRANCH` and `OWNER` with your own values.

## 1. First-time setup

```text
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
gh auth login
```

## 2. Start a project

| I want to... | Command |
| :--- | :--- |
| Create a new local repository | `git init -b main` |
| Copy a repository to my computer | `git clone URL` |
| Publish my local repository to GitHub | `gh repo create REPO --public --source=. --push` |
| Fork someone's repository and clone it | `gh repo fork OWNER/REPO --clone` |

## 3. The everyday loop

| I want to... | Command |
| :--- | :--- |
| See what changed | `git status` |
| Stage one file | `git add FILE` |
| Stage everything | `git add .` |
| See my unstaged changes | `git diff` |
| See my staged changes | `git diff --staged` |
| Save a snapshot | `git commit -m "Message"` |
| Upload my commits | `git push` |
| Download and merge others' changes | `git pull` |

## 4. Branches

| I want to... | Command |
| :--- | :--- |
| List branches | `git branch` |
| Create and switch to a branch | `git switch -c BRANCH` |
| Switch to an existing branch | `git switch BRANCH` |
| Merge a branch into the current one | `git merge BRANCH` |
| Delete a merged branch | `git branch -d BRANCH` |
| Publish a new branch | `git push -u origin BRANCH` |

## 5. Pull requests

| I want to... | Command |
| :--- | :--- |
| Open a pull request | `gh pr create` |
| List pull requests | `gh pr list` |
| Check out a pull request locally | `gh pr checkout 123` |
| See its automated checks | `gh pr checks 123` |
| Merge it | `gh pr merge 123 --squash` |

## 6. Look back at history

| I want to... | Command |
| :--- | :--- |
| Compact history | `git log --oneline` |
| History with branches drawn | `git log --graph --oneline --all` |
| Show one commit | `git show COMMIT` |
| Who changed each line | `git blame FILE` |
| Search the code | `git grep -n "pattern"` |

## 7. Undo and recover

| I want to... | Command |
| :--- | :--- |
| Unstage a file, keep my edits | `git restore --staged FILE` |
| Save unfinished work for later | `git stash push -m "WIP"` |
| Bring that work back | `git stash pop` |
| Undo a shared commit safely | `git revert COMMIT` |
| Find a commit I lost | `git reflog` |
| 🔶 **CAUTION** Discard edits in a file | `git restore FILE` |
| 🔶 **CAUTION** Rewrite the last commit | `git commit --amend` |
| 🟧 **DANGER** Throw away the last commit and its changes | `git reset --hard HEAD~1` |
| 🟧 **DANGER** Delete untracked files (preview first with `git clean -nd`) | `git clean -fd` |

## 8. Issues, releases and automation

| I want to... | Command |
| :--- | :--- |
| Create an issue | `gh issue create` |
| List issues | `gh issue list` |
| Publish a release | `gh release create v1.0 --generate-notes` |
| List workflow runs | `gh run list` |
| Show only the failed steps | `gh run view RUN_ID --log-failed` |
| Re-run failed jobs | `gh run rerun RUN_ID --failed` |

## 9. When you're stuck

```text
git help COMMAND
gh COMMAND --help
git status
git remote -v
```

---

<div align="center">

**Need the full list?** Open the [complete handbook](README.md), 345 commands in 16 categories.

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
