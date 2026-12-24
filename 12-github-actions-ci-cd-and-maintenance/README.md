<div align="center">

# `[12]` GitHub Actions, CI/CD and maintenance

**Automate builds and checks. Run and watch workflows, rerun failures, download artifacts, and manage caches and variables.**

![commands](https://img.shields.io/badge/commands-19-E8730C?style=flat-square&labelColor=0A0A0A)
![warnings](https://img.shields.io/badge/warnings-1-E8730C?style=flat-square&labelColor=0A0A0A)
![platforms](https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS-000000?style=flat-square&labelColor=0A0A0A)

[⬅ Previous](../11-releases-packages-of-work-and-artifacts/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../13-repository-security-access-and-governance/README.md)

</div>

---

**Main tools:** `gh workflow, gh run, gh cache`

## Commands

| Command | What it does and why it helps |
| :--- | :--- |
| `gh workflow list` | List configured workflows; inspect automation. |
| `gh workflow view build.yml` | Review a workflow's details and configuration. |
| `gh workflow run build.yml` | Manually trigger a workflow configured for workflow_dispatch. |
| `gh workflow disable build.yml` | Disable automation; pause a problematic workflow. |
| `gh workflow enable build.yml` | Re-enable a workflow; resume automation. |
| `gh run list` | List recent workflow executions; monitor CI. |
| `gh run view RUN_ID` | Inspect a run's conclusion and jobs. |
| `gh run view RUN_ID --log-failed` | Inspect failed steps; troubleshoot build problems. |
| `gh run watch RUN_ID` | Follow a run until completion. |
| `gh run rerun RUN_ID --failed` | Re-run failed jobs; retry transient failures. |
| `gh run cancel RUN_ID` | Cancel an active run; stop unnecessary compute. |
| `gh run download RUN_ID` | Download workflow artifacts; collect output files. |
| `gh run delete RUN_ID` | 🔶 **CAUTION** — Delete workflow run records and associated information. |
| `gh cache list` | Inspect Actions caches; evaluate cache usage. |
| `gh cache delete CACHE_ID` | Remove a selected cache; clear obsolete build inputs. |
| `gh variable list` | List Actions variables; audit reusable configuration. |
| `gh variable set BUILD_TYPE --body release` | Set non-secret build configuration. |
| `gh variable get BUILD_TYPE` | Retrieve a non-secret variable value. |
| `gh variable delete BUILD_TYPE` | Remove an unused variable. |

## Copy-paste block

Everything in this section as plain commands. Replace uppercase words such as `OWNER`, `REPO` and `FILE` with your own values first.

```text
gh workflow list
gh workflow view build.yml
gh workflow run build.yml
gh workflow disable build.yml
gh workflow enable build.yml
gh run list
gh run view RUN_ID
gh run view RUN_ID --log-failed
gh run watch RUN_ID
gh run rerun RUN_ID --failed
gh run cancel RUN_ID
gh run download RUN_ID
gh run delete RUN_ID
gh cache list
gh cache delete CACHE_ID
gh variable list
gh variable set BUILD_TYPE --body release
gh variable get BUILD_TYPE
gh variable delete BUILD_TYPE
```

## ⚠️ Handle with care

These commands can overwrite history, delete data or change access. Check `git status` and `git remote -v` first, and back up anything valuable.

- 🔶 **CAUTION** `gh run delete RUN_ID`

---

<div align="center">

[⬅ Previous](../11-releases-packages-of-work-and-artifacts/README.md) &nbsp;·&nbsp; [🏠 Index](../README.md) &nbsp;·&nbsp; [Next ➡](../13-repository-security-access-and-governance/README.md)

<sub>Deepak Nair's GitHub Handbook</sub>

</div>
