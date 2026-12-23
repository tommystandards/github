# Merge Renovate updates in a private repository

A private repository on a free plan has no auto-merge, so a passing Renovate update there waits for Renovate's next run,
which can be hours or days away. [`ask-renovate-to-run.yml`](../../.github/workflows/ask-renovate-to-run.yml) asks for
that run when one of the repository's workflows passes on an update. It merges nothing itself: Renovate does, by its own
settings.

Add `.github/workflows/ask-renovate-to-run.yml` to the repository, naming each workflow that runs on an update:

```yaml
name: Ask Renovate to run

on:
  workflow_run: # zizmor: ignore[dangerous-triggers] checks out nothing and runs nothing from the branch
    workflows: [CI]
    types: [completed]
    branches: ['renovate/**']

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}
  cancel-in-progress: false

jobs:
  ask:
    name: Ask Renovate to run
    permissions:
      issues: write # the dashboard's checkbox
    uses: tommystandards/github/.github/workflows/ask-renovate-to-run.yml@<commit SHA>
```

GitHub starts it only once the file is on the default branch.
