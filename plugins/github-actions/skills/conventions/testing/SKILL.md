---
name: testing
description: Use when writing, editing or reviewing any GitHub Actions workflow, its test jobs or uploaded artifacts, or the linting of workflow files with actionlint or zizmor.
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# GitHub Actions testing

Owns validating workflow files, the layout of test jobs and the artifacts they upload.

- Validate every workflow in CI with `actionlint` and `zizmor`, as this repository's [reusable workflow](https://github.com/tommystandards/github/blob/main/.github/workflows/check-workflows.yml) does, and run both locally after editing a workflow.
- Split test jobs by layer, so a red check names the layer. Run unit and container-backed integration tests on the pull request, and end-to-end tests against a deployed environment.
- Set `if-no-files-found` on every uploaded artifact, `error` for evidence and `warn` for diagnostics, and an explicit `retention-days`.
- Record an exception to a check, with its reason, where the tool reads it: `.github/zizmor.yml` or `.github/actionlint.yaml`.

```sh
uvx --from actionlint-py==1.7.12.25 actionlint
uvx zizmor==1.34.0 --persona pedantic .
```

## Check

After a workflow edit, check that both commands pass and each test job names its layer.
