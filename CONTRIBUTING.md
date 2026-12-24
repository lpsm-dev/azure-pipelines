# Contributing to azure-pipelines

Include a minimal consumer YAML example when changing a template. Explain the required agent, parameters and any change to defaults.

## Local checks

Use yamllint, actionlint, Task v3, Lefthook v2 and Gitleaks v8.30 or newer. Review `lefthook.yml` before installing hooks. If you already manage Git hooks, check your existing setup first. Running `task check` manually does not require hook installation.

| Command | When to use it |
| --- | --- |
| `task hooks` | Install the repository hooks once per checkout |
| `task staged` | Before committing, check staged whitespace and scan the index for secrets |
| `task test` | Check YAML syntax and duplicate keys across the templates. Azure expressions and hosted jobs still need a pipeline run. |
| `task check` | Before pushing, check unstaged whitespace, staged changes and project tests |

The staged scan covers only the index. Review the full diff before opening a pull request.

## Check a change to the Silver selector

Run `yamllint -c .github/config/template-lint.yaml templates` from the root. A clean run prints no errors. Then preview the [README example](README.md#1-choose-a-template) in Azure DevOps. Check the expanded job names before queuing a build.

| Selection | Expected job |
| --- | --- |
| `gitleaks` | `SecretDetection` |
| `commitlint` | `CommitLint` |

For a change to history scanning, record the checkout depth and which commits the agent can see. Share job names and outcomes without scanner output.

## Pull requests

1. Branch from the latest main. Keep each change focused.
2. Use a Conventional Commit subject such as `docs: clarify local setup`.
3. Include the motivation, expected behavior, checks run and any untested paths. Use sanitized examples.
4. Request review before merging. English and Portuguese contributions are welcome.

## Security reports

Use the repository’s [private reporting page](https://github.com/lpsm-dev/azure-pipelines/security/advisories/new) if enabled. Otherwise ask the maintainer for a private channel without posting sensitive details. If a credential was exposed, revoke it before sharing a redacted report.
