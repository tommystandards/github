---
name: build
description: Use when writing, changing or reviewing a GitHub Actions job's runs-on, setup actions, toolchain versions or caching.
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# GitHub Actions build

Owns runners, toolchain versions and caching.

- Run jobs on GitHub-hosted `ubuntu-latest` by default. Add `windows-latest` in a matrix only for a cross-platform product.
- Read toolchain versions from the repository's own files, through options such as `global-json-file`, `node-version-file` or `packageManager`, so the YAML holds no version number. Pin Terraform's version exactly.
- Cache dependencies with the setup action's built-in `cache:`, and with `actions/cache` only what the setup actions can't cache.

## Check

For each job, check its runner, that no version is repeated from a repository file, and that caching uses the setup action's option.
