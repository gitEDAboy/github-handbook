<div align="center">

# `[15]` Advanced Git internals, integrations and patches

**Go under the hood. Inspect Git objects and refs, use low-level plumbing, and work with patches and email-based workflows.**

![commands](https://img.shields.io/badge/commands-27-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-0-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../14-search-snippets-and-discussions/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../16-cloud-development-and-command-line-customization/README.md)

</div>

---

**Main tools:** `git cat-file, git format-patch, git am`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `git cat-file -p OBJECT` | Inspect an object's content; debug Git storage. |
| `git cat-file -t OBJECT` | Determine the object type; understand internal metadata. |
| `git hash-object FILE` | Calculate Git's object ID for a file. |
| `git ls-tree HEAD` | List tree entries for a commit; inspect committed structure. |
| `git rev-list --all` | Enumerate reachable commit IDs; support scripts and audits. |
| `git show-ref` | List refs and IDs; inspect repository references. |
| `git for-each-ref` | Enumerate ref metadata; automate repository reports. |
| `git symbolic-ref HEAD` | Show HEAD's symbolic target when on a branch. |
| `git update-ref --help` | Study low-level ref manipulation before making changes. |
| `git read-tree --help` | Study index population; use only for advanced workflows. |
| `git write-tree` | Write the index as a tree object; useful in Git internals. |
| `git commit-tree --help` | Study low-level commit construction for custom tooling. |
| `git checkout-index --help` | Study index-to-worktree export operations. |
| `git diff-index HEAD` | Compare index or worktree against a tree; useful in scripts. |
| `git update-index --help` | Study advanced index manipulation before use. |
| `git verify-pack --help` | Inspect documentation for validating pack files. |
| `git format-patch -1 HEAD` | Export the latest commit as an email-compatible patch. |
| `git apply --check PATCH` | Check whether a patch applies without altering files. |
| `git apply PATCH` | Apply file changes from a patch without creating a commit. |
| `git am PATCH` | Apply a mailbox patch as commits; preserve author information. |
| `git am --abort` | Cancel a patch application session. |
| `git request-pull START URL END` | Generate a summary asking maintainers to pull changes. |
| `git send-email --help` | Read email-based patch submission documentation. |
| `git svn --help` | Read Git-to-Subversion interoperability help, if installed. |
| `git fast-import --help` | Read high-speed import format for repository migration. |
| `git daemon --help` | Read Git server daemon documentation before hosting repositories. |
| `git update-server-info` | Update auxiliary metadata for dumb-server repository access. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
git cat-file -p OBJECT
git cat-file -t OBJECT
git hash-object FILE
git ls-tree HEAD
git rev-list --all
git show-ref
git for-each-ref
git symbolic-ref HEAD
git update-ref --help
git read-tree --help
git write-tree
git commit-tree --help
git checkout-index --help
git diff-index HEAD
git update-index --help
git verify-pack --help
git format-patch -1 HEAD
git apply --check PATCH
git apply PATCH
git am PATCH
git am --abort
git request-pull START URL END
git send-email --help
git svn --help
git fast-import --help
git daemon --help
git update-server-info
```

---

<div align="center">

[⬅ Previous](../14-search-snippets-and-discussions/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../16-cloud-development-and-command-line-customization/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
