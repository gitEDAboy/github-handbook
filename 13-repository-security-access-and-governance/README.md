<div align="center">

# `[13]` Repository security, access and governance

**Control who can do what. Manage secrets, SSH and GPG keys, deploy keys, rulesets and collaborators, and verify artifacts.**

![commands](https://img.shields.io/badge/commands-19-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-1-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../12-github-actions-ci-cd-and-maintenance/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../14-search-snippets-and-discussions/README.md)

</div>

---

**Main tools:** `gh secret, gh ssh-key, gh ruleset`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh secret list` | List secret names; audit configured credentials without showing values. |
| `gh secret set API_KEY` | Interactively set an encrypted secret; avoid exposing credentials. |
| `gh secret delete API_KEY` | Remove a repository secret; revoke use in workflows. |
| `gh ssh-key list` | List SSH keys registered to your account. |
| `gh ssh-key add ~/.ssh/id_ed25519.pub --title "Workstation"` | Register a public SSH key for authenticated Git operations. |
| `gh ssh-key delete KEY_ID` | 🔶 **CAUTION** — Remove a registered key; revoke its GitHub access. |
| `gh gpg-key list` | List GPG public keys; audit commit-signing identity. |
| `gh gpg-key add PUBLIC_KEY_FILE` | Register a GPG public key; enable verification of signed commits. |
| `gh gpg-key delete KEY_ID` | Remove an outdated GPG key. |
| `gh repo deploy-key list` | List repository deployment keys; audit automation access. |
| `gh repo deploy-key add PUBLIC_KEY_FILE` | Add a repository deploy key; provide scoped deployment access. |
| `gh repo deploy-key delete KEY_ID` | Revoke the selected deploy key. |
| `gh ruleset list` | Inspect rulesets; understand repository protections. |
| `gh ruleset view RULESET_ID` | Review the requirements of a particular ruleset. |
| `gh ruleset check main` | Check rules applicable to the main branch. |
| `gh api repos/OWNER/REPO/collaborators` | List repository collaborators with appropriate permissions. |
| `gh api repos/OWNER/REPO` | Read repository metadata through GitHub's API. |
| `gh org list` | List organizations for the authenticated user; identify work contexts. |
| `gh attestation verify ARTIFACT --repo OWNER/REPO` | Verify artifact provenance; check a supported build artifact. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh secret list
gh secret set API_KEY
gh secret delete API_KEY
gh ssh-key list
gh ssh-key add ~/.ssh/id_ed25519.pub --title "Workstation"
gh ssh-key delete KEY_ID
gh gpg-key list
gh gpg-key add PUBLIC_KEY_FILE
gh gpg-key delete KEY_ID
gh repo deploy-key list
gh repo deploy-key add PUBLIC_KEY_FILE
gh repo deploy-key delete KEY_ID
gh ruleset list
gh ruleset view RULESET_ID
gh ruleset check main
gh api repos/OWNER/REPO/collaborators
gh api repos/OWNER/REPO
gh org list
gh attestation verify ARTIFACT --repo OWNER/REPO
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh ssh-key delete KEY_ID`

---

<div align="center">

[⬅ Previous](../12-github-actions-ci-cd-and-maintenance/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../14-search-snippets-and-discussions/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
