---
name: publishing
description: Use when writing or reviewing a GitHub Actions workflow that publishes a package or image, deploys, releases from a tag, or pushes to a protected default branch.
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# Publishing from GitHub Actions

Owns what a workflow publishes or deploys, what it releases from, and which credentials and environments it uses.

- Publish or deploy an immutable artifact that CI built and verified, such as an image digest (`repo@sha256:…`) or a versioned package, with any mutable tag only as a label.
- Release production by pushing a semver tag (`v[0-9]+.[0-9]+.[0-9]+`). The release workflow's first job asserts that the tag's commit is the latest green `ci.yml` run on `main`.
- Give each deploy target its own protected environment holding its `vars`, secrets and protection rules. Allow production deployments from `v*` tags only.
- Give a job that pushes to a protected default branch its credential from an environment limited to that branch.

## Check

For each publish or deploy job, check what it publishes, that its commit passed CI, and which environment supplies its credential.
