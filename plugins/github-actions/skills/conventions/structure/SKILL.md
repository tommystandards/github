---
name: structure
description: Use when adding, renaming, splitting, removing or reviewing a workflow file in .github/workflows, or sharing steps as a composite action or reusable workflow.
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# Workflow structure

Owns which workflow files a repository has and how shared steps are reused.

- Give a library, tool or plugin `ci.yml`, and `release.yml` if it publishes.
- Share a step sequence repeated across jobs as a composite action at `.github/actions/<kebab-name>/action.yml`, and a whole job several callers reuse as a reusable workflow (`on: workflow_call`) named `<verb>-<object>.yml`.
- Use a composite action where the check must keep the caller's job name; a reusable workflow's check is named `<caller> / <called>`.

## Check

For a repeated step sequence or job, check that it is shared in the form that keeps the check names the ruleset requires.
