---
name: dependency-selection
description: "Use when adding, changing or reviewing a uses: line in a GitHub Actions workflow or action, choosing which action or reusable workflow to depend on."
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# Choosing actions

Owns which actions and reusable workflows a workflow depends on.

- Prefer a first-party `actions/*` action, then the vendor's own, such as `azure/*`, `docker/*` or `hashicorp/*`. Record a reason for a community action.
- Write a short script in place of an action that does one small thing, and use `actions/github-script` for GitHub API calls.

## Check

For each `uses:` that isn't first-party or the vendor's, check that a reason is recorded and no short script would do.
