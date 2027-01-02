---
name: style
description: "Use when writing, editing or reviewing any GitHub Actions workflow or action: naming workflows, jobs, steps, inputs or variables, or writing a run: block or YAML comment."
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# GitHub Actions style

Owns naming, formatting and comments in workflow files.

- Give a workflow a short Title Case `name:`, such as `PR`, `CI` or `Release (Production)`. Write job ids in kebab-case, and give every job a sentence-case `name:` saying what it proves or does. Name each step except a bare setup `uses:` or a self-evident one-line `run:`.
- Write the inputs and outputs of actions, reusable workflows and `workflow_dispatch` in kebab-case, and secrets and environment variables in SCREAMING_SNAKE_CASE.
- Start every multi-line bash `run:` block with `set -euo pipefail`.
- Comment YAML only for a reason the line can't show, such as an ordering constraint or a platform limit.

## Check

For each workflow, check the workflow, job and step names, the case of every input, output and variable, and the first line of each multi-line `run:`.
