# Ask Renovate to run

The hosted Renovate app can take hours to run again.
[`ask-renovate-to-run.yml`](../../.github/workflows/ask-renovate-to-run.yml) asks for a run now, by ticking the box on
the repository's Dependency Dashboard. It merges nothing: Renovate does, by its own settings.

A scheduled or manually started workflow can call it whenever it finds something to update, as
[tommystandards/marketplace](https://github.com/tommystandards/marketplace/tree/main/docs/pins) does for its pins. The
caller decides when to ask, so give its job the permissions shown below and its own `if:`.

## Merge updates in a private repository

A free private repository has no auto-merge, so a passing Renovate update waits for Renovate's next run. Ask for that run
as soon as a workflow passes on an update.

### Before you start

- The Renovate app (`renovate[bot]`) covers the repository, and its settings merge updates automatically.
- The repository has Renovate's open issue titled `Dependency Dashboard`, with its box to run again.
- Renovate's branches start with `renovate/`, its default `branchPrefix`.

### Add the workflow

Add `.github/workflows/ask-renovate-to-run.yml` to the repository, naming each workflow that runs on an update:

```yaml
name: Ask Renovate to Run

on:
  workflow_run: # zizmor: ignore[dangerous-triggers] checks out nothing and runs nothing from the branch
    workflows: [CI]
    types: [completed]
    branches: ['renovate/**']

permissions:
  contents: read

# A failed run queues apart, so it cannot cancel a passing run that is waiting.
concurrency:
  group: ${{ github.workflow }}-${{ github.event.workflow_run.conclusion }}
  cancel-in-progress: false

jobs:
  ask:
    name: Ask Renovate to run
    permissions:
      contents: read
      issues: write # the dashboard's checkbox
    uses: tommystandards/github/.github/workflows/ask-renovate-to-run.yml@<commit SHA>
```

GitHub starts it only once the file is on the default branch.

### Check that it works

The next update whose workflow passes starts an `Ask Renovate to Run` run, the dashboard's box clears as Renovate runs,
and the update merges within a few minutes.

### When an update stays open

- The run failed with `no open Dependency Dashboard`: turn on `dependencyDashboard` and keep its default title.
- The run failed with `no run-again box to tick`: someone edited the box out. Renovate writes it back on its next run.
- No run started: name every pull-request workflow under `workflows`, as each appears in its own `name`, and check that
  `branchPrefix` is still `renovate/`.
- The run passed and nothing merged: check that every workflow on the update passed, and that Renovate's settings merge
  that kind of update.
