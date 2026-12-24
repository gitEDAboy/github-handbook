<div align="center">

# `[11]` Releases, packages of work and artifacts

**Publish versions of your software. Create releases, attach files, download assets and verify their integrity.**

![commands](https://img.shields.io/badge/commands-11-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-2-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../10-issues-labels-and-project-planning/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../12-github-actions-ci-cd-and-maintenance/README.md)

</div>

---

**Main tools:** `gh release`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh release create v1.0 --generate-notes` | Publish a release with generated notes; requires appropriate access. |
| `gh release create v1.1 --draft` | Prepare a release without publishing immediately. |
| `gh release list` | List releases; identify available versions. |
| `gh release view v1.0` | Inspect release notes and assets. |
| `gh release download v1.0` | Download release assets; obtain versioned deliverables. |
| `gh release upload v1.0 source.zip` | Attach an asset to a release; distribute artifacts. |
| `gh release edit v1.0` | Update release metadata and notes. |
| `gh release delete-asset v1.0 source.zip` | 🔶 **CAUTION** — Remove a release asset. |
| `gh release delete v1.0` | 🔶 **CAUTION** — Delete release record; check dependent users and tags. |
| `gh release verify v1.0` | Verify a supported release's integrity information. |
| `gh release verify-asset v1.0 source.zip` | Verify a local asset against release attestation information. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh release create v1.0 --generate-notes
gh release create v1.1 --draft
gh release list
gh release view v1.0
gh release download v1.0
gh release upload v1.0 source.zip
gh release edit v1.0
gh release delete-asset v1.0 source.zip
gh release delete v1.0
gh release verify v1.0
gh release verify-asset v1.0 source.zip
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh release delete-asset v1.0 source.zip`
- 🔶 **CAUTION** `gh release delete v1.0`

---

<div align="center">

[⬅ Previous](../10-issues-labels-and-project-planning/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../12-github-actions-ci-cd-and-maintenance/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
