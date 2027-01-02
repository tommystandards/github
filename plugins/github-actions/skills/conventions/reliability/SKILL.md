---
name: reliability
description: "Use when adding, writing or reviewing any GitHub Actions workflow or job: its concurrency, cancellation, timeouts, job conditions or failure reporting."
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# GitHub Actions reliability

Owns concurrency, cancellation, timeouts and how a failure is reported.

- Set `concurrency:` on every workflow. Group a verification workflow on `${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}` with `cancel-in-progress: true`. Give deploys, applies and teardowns one fixed group per environment with `cancel-in-progress: false`, a teardown sharing its preview's group.
- Where a workflow can cancel runs holding infrastructure state, add an `if: cancelled()` job that releases the lock they leave.
- Set `timeout-minutes` on every job that runs steps; for a job calling a reusable workflow, set it inside the called workflow.
- Run a job that depends on a deploy under `if: ${{ !cancelled() && needs.<job>.result == 'success' }}`.
- Report a failure with an `::error file=…::` annotation pointing at its cause.

## Check

For each workflow, check its `concurrency:` group and whether it cancels, and that every job with steps has `timeout-minutes`.
