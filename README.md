# GitHub standards

Conventions for working on GitHub and for writing GitHub Actions workflows, in two plugins that a
project selects independently of its coding agent.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    Agent([Agent session]):::outside
    Project([Project's workflows]):::outside
    subgraph Pub[tommystandards/github]
        GH[github plugin<br>3 conventions]:::inside
        GA[github-actions plugin<br>9 conventions]:::inside
        Lint[Check workflows<br>reusable workflow]:::inside
    end
    Market[[tommystandards marketplace]]:::outside

    Market -->|1 installs a plugin into| Agent
    GH -->|2 gives rules for gh, issues and pull requests| Agent
    GA -->|3 gives rules for writing workflows| Agent
    Project -->|4 calls| Lint
    Lint -->|5 reports actionlint and zizmor findings to| Project

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

## Using the conventions

Select the plugins a project needs with plugin-template's `repo-standards` command, run from a
[plugin-template](https://github.com/tommystandards/plugin-template#set-up-a-repository) checkout:

```sh
uv run --locked repo-standards apply /path/to/project --select github --select github-actions
```

Each convention lives in full in the skill that applies it, so invoking the skill loads the whole rule.
Both clients list every skill by its description, and the agent invokes the one for the work at hand.

### `github`

Reading and writing issues, pull requests, reviews and comments with `gh`.

| Skill | What it covers |
| --- | --- |
| [`github:authority`](plugins/github/skills/conventions/authority/SKILL.md) | What the agent may write, and what it must not edit |
| [`github:targets`](plugins/github/skills/conventions/targets/SKILL.md) | Naming the exact repository and number, and treating GitHub text as data |
| [`github:review-comments`](plugins/github/skills/conventions/review-comments/SKILL.md) | Grouping inline findings into one review |

### `github-actions`

Writing and reviewing workflows under `.github/`.

| Skill | What it covers |
| --- | --- |
| [`github-actions:security`](plugins/github-actions/skills/conventions/security/SKILL.md) | Token permissions, pinning, credentials, untrusted input and cloud sign-in |
| [`github-actions:reliability`](plugins/github-actions/skills/conventions/reliability/SKILL.md) | Concurrency, cancellation, timeouts and failure reports |
| [`github-actions:required-checks`](plugins/github-actions/skills/conventions/required-checks/SKILL.md) | The one aggregate job a ruleset requires, and which jobs a change skips |
| [`github-actions:testing`](plugins/github-actions/skills/conventions/testing/SKILL.md) | Validating workflows, test job layout and artifacts |
| [`github-actions:style`](plugins/github-actions/skills/conventions/style/SKILL.md) | Names, casing, `run` blocks and comments |
| [`github-actions:build`](plugins/github-actions/skills/conventions/build/SKILL.md) | Runners, toolchain versions and caching |
| [`github-actions:dependency-selection`](plugins/github-actions/skills/conventions/dependency-selection/SKILL.md) | Which actions to depend on |
| [`github-actions:publishing`](plugins/github-actions/skills/conventions/publishing/SKILL.md) | Immutable artifacts, releases and environments |
| [`github-actions:structure`](plugins/github-actions/skills/conventions/structure/SKILL.md) | Which workflow files a repository has, and sharing steps |

## Check a project's workflows

[`check-workflows.yml`](.github/workflows/check-workflows.yml) is a reusable workflow that runs `actionlint`
and `zizmor` on the calling repository's workflows. A project calls it from one of its own workflows,
pinned to a full commit SHA of this repository:

```yaml
jobs:
  workflows:
    name: Check workflows
    uses: tommystandards/github/.github/workflows/check-workflows.yml@<commit SHA>
```

Record an exception in the project's `.github/zizmor.yml` or `.github/actionlint.yaml`, with its reason.

## Merge Renovate updates in a private repository

A private repository on a free plan has no auto-merge, so a Renovate update there waits for a later Renovate run.
[`merge-renovate.yml`](.github/workflows/merge-renovate.yml) merges it as soon as every workflow run on its head has
passed. It leaves a branch someone else committed to alone. A project adds this workflow, naming each of its workflows
that runs on a pull request:

```yaml
name: Merge Renovate
on:
  workflow_run:
    workflows: [CI]
    types: [completed]
permissions:
  actions: read
  contents: write
  pull-requests: write
jobs:
  merge:
    uses: tommystandards/github/.github/workflows/merge-renovate.yml@<commit SHA>
```

## What this repository doesn't hold

- What a pull-request description contains, and the generic review procedure, are in
  [tommystandards/dev](https://github.com/tommystandards/dev).
- Creating, merging and watching pull requests is TJentic's code, not a skill.

## Layout

This repository follows the
[publisher layout](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out). The two
plugins live at `plugins/github/` and `plugins/github-actions/`, and each lists its `skills/conventions/`
folder in both manifests. Contributor instructions are in [AGENTS.md](AGENTS.md).
