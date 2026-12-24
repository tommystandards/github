# Ask Renovate to run

The hosted Renovate app can take hours to run again. The
[`ask-renovate-to-run`](../../.github/actions/ask-renovate-to-run/action.yml) action asks for a run now, by ticking the
box on the repository's Dependency Dashboard. It merges nothing: Renovate does, by its own settings.

Both uses need the Renovate app (`renovate[bot]`) on the repository and Renovate's open issue titled
`Dependency Dashboard`, with its box to run again.

- **Pins that wait:** call the
  [pin watcher](https://github.com/tommystandards/renovate-config/tree/main/docs/watch-pins), which asks whenever a
  publisher has merged something the repository doesn't have yet.
- **Updates that wait to merge in a private repository:** follow the steps below.

Name the action and the workflow here at `main`, not at a commit. A pin that is wrong would break the thing that
repairs pins, and Renovate's preset leaves these references alone.

## Merge updates in a private repository

A free private repository has no auto-merge, so a passing Renovate update waits for Renovate's next run. Ask for that run
as soon as a workflow passes on an update.

### Before you start

- Renovate's settings merge updates automatically.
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
    uses: tommystandards/github/.github/workflows/ask-renovate-to-run.yml@main # zizmor: ignore[unpinned-uses] pinned, a bad pin would break what repairs pins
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
