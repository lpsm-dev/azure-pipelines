<!-- BEGIN_DOCS -->
<a name="readme-top"></a>

# Azure Pipelines templates

Reuse build, scan and deployment steps across Azure DevOps projects.

[Leia em português](README.pt-BR.md)

[![CI](https://github.com/lpsm-dev/azure-pipelines/actions/workflows/_task-check.yaml/badge.svg)](https://github.com/lpsm-dev/azure-pipelines/actions/workflows/_task-check.yaml)

<!-- START_TABLE_OF_CONTENTS -->

[1. Choose a template](#1-choose-a-template)<br>
[2. Local development](#2-local-development)<br>

<!-- END_TABLE_OF_CONTENTS -->

## 1. Choose a template

[Bronze](templates/Bronze) contains standalone jobs. [Silver](templates/Silver) separates reusable steps from jobs. For example, include this file from a pipeline in the same repository on a macOS agent with Homebrew.

```yaml
pool:
  vmImage: macOS-latest
jobs:
  - template: templates/Silver/Static-Tests/jobs.yml
    parameters:
      autoDevOpsStaticTestTools: gitleaks
```

The Silver scan uses local or built-in Gitleaks rules. Set `SECRET_DETECTION_CONFIG_FILE` to a reviewed file to override them. The previous automatic download is removed. Use `SECRET_DETECTION_MODE=git` to inspect available history and configure checkout depth accordingly. The Bronze scan checks HEAD when enabled on develop.

With `gitleaks` as the only selection, the [job selector](templates/Silver/Static-Tests/jobs.yml) includes `SecretDetection`. Its [scan step](templates/Silver/Static-Tests/Steps/secret-detection.yml) scans the directory by default. A file removed in an earlier commit is outside that scan.

## 2. Local development

Install yamllint, [Task](https://taskfile.dev/), [Lefthook](https://lefthook.dev/), [Gitleaks](https://github.com/gitleaks/gitleaks) and [actionlint](https://github.com/rhysd/actionlint).

```sh
task hooks
task check
```

Check YAML syntax and duplicate keys across the templates. Azure expressions and hosted jobs still need a pipeline run. See the [contribution guide](CONTRIBUTING.md) for details.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- END_DOCS -->
