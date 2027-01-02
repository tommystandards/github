---
name: required-checks
description: "Use when adding, changing, renaming, removing or reviewing a CI job, changing a required workflow's on: triggers or which checks a ruleset requires, or making a workflow skip a job a change doesn't need."
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# Required checks

Owns the one job the ruleset requires, and which gates a change runs.

- Make one aggregate job, such as `ci-complete`, the only check the ruleset requires, by its `name`, the check's context. It runs `if: always()`, lists every gate in `needs:`, and fails unless each result is `success`, or `skipped` for a gate whose `changes` output is `false`.
- Trigger a workflow with a required check on every pull request to the protected branch, with no workflow-level `paths:` or `paths-ignore:`.
- To skip a gate a change doesn't need, decide in a `changes` job that the gate and the aggregate job both need, with one output named after each skippable gate's job id. In a `pull_request` or `merge_group` run, it lists every file changed between the run's head and its merge base with the protected branch, both paths of a rename included, and outputs `false` for a gate only when every listed file is in that gate's skip list. On any other event, or when the list is empty or may be incomplete, it outputs nothing. The gate runs under `if: needs.changes.outputs.<gate> != 'false'`.
- A gate's skip list holds only files that gate never reads, and nothing under `.github/`, no build or dependency file and no source code. A gate that needs another skippable gate has that gate's skip list.

## Check

Check that the workflow runs on every pull request with no path filter, and that the aggregate job runs `if: always()`, needs every gate and any `changes` job, fails on `failure` and `cancelled`, and accepts `skipped` only for a gate whose output is `false`. For each skip list, check that its gate never reads those files, that it holds no `.github/`, build, dependency or source file, and that a gate needing a skippable gate shares its list. Check that the `changes` job outputs `false` for a gate only when every file is in its skip list, and only in a pull request or merge group run whose list, taken against the protected branch, is complete, non-empty and counts both sides of a rename.
