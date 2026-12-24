<div align="center">

# `[08]` Tags, versions, backups and submodules

**Mark versions and protect your work. Create and verify tags, export or bundle backups, manage submodules, and check repository health.**

![commands](https://img.shields.io/badge/commands-21-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-1-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../07-undo-recover-and-temporary-work/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../09-pull-requests-and-code-reviews/README.md)

</div>

---

**Main tools:** `git tag, git bundle, git submodule`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git tag` | List tags; identify known versions. |
| `git tag v1.0` | Create a lightweight version pointer. |
| `git tag -a v1.0 -m "Version 1.0"` | Create an annotated tag; document a release. |
| `git tag -s v1.0 -m "Version 1.0"` | Create a signed tag with configured signing keys. |
| `git tag -v v1.0` | Verify a signed tag; establish provenance. |
| `git tag -d v1.0` | Delete a local tag; correct an unpublished marker. |
| `git push origin v1.0` | Publish a chosen tag; share a release version. |
| `git push origin --delete v1.0` | 🔶 **CAUTION** — Delete a remote tag; may affect releases. |
| `git archive --format=zip -o source.zip HEAD` | Export tracked source at HEAD without Git metadata. |
| `git bundle create backup.bundle --all` | Create a portable all-ref backup of Git history. |
| `git bundle verify backup.bundle` | Verify a bundle and its prerequisites. |
| `git clone backup.bundle restored` | Restore a repository from a suitable bundle. |
| `git submodule add URL deps/library` | Register an external Git repository as a dependency. |
| `git submodule status` | Show submodule revisions and status; confirm dependency pins. |
| `git submodule update --init --recursive` | Initialize and check out pinned nested dependencies. |
| `git submodule update --remote` | Fetch and update submodule worktrees to configured remote branches. |
| `git fsck --full` | Check object integrity; diagnose repository corruption. |
| `git gc` | Optimize local object storage; maintain performance. |
| `git count-objects -vH` | Report object storage usage; inspect repository size. |
| `git maintenance run` | Run Git maintenance tasks; optimize repository operations. |
| `git filter-branch --help` | Read history-rewrite documentation; prefer modern alternatives for new work. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git tag
git tag v1.0
git tag -a v1.0 -m "Version 1.0"
git tag -s v1.0 -m "Version 1.0"
git tag -v v1.0
git tag -d v1.0
git push origin v1.0
git push origin --delete v1.0
git archive --format=zip -o source.zip HEAD
git bundle create backup.bundle --all
git bundle verify backup.bundle
git clone backup.bundle restored
git submodule add URL deps/library
git submodule status
git submodule update --init --recursive
git submodule update --remote
git fsck --full
git gc
git count-objects -vH
git maintenance run
git filter-branch --help
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `git push origin --delete v1.0`

---

<div align="center">

[⬅ Previous](../07-undo-recover-and-temporary-work/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../09-pull-requests-and-code-reviews/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
