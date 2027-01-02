---
name: security
description: "Use when writing or reviewing any GitHub Actions workflow or action: permissions, uses: pinning, checkout, secrets, untrusted input or cloud sign-in."
metadata:
  covers-files: [".github/workflows/**", ".github/actions/**", "**/action.yml", "**/action.yaml"]
  loads-on: {write: .github/workflows/ci.yml}
  not-on: {write: src/export.rs}
---

# GitHub Actions security

Owns token permissions, action pinning, credentials, untrusted input and cloud sign-in.

- Set `permissions: contents: read` at the top of every workflow. A job that needs more restates its full list, `contents: read` included. An aggregate job sets `permissions: {}`. Review each exact list yourself beyond zizmor's `excessive-permissions`.
- Pin every `uses:` of a remote action or reusable workflow to a full commit SHA with a trailing `# vX.Y.Z` comment; local `./` actions are exempt. Dependabot's `github-actions` ecosystem moves the pins. Review the version comment yourself beyond zizmor's `unpinned-uses`.
- Set `persist-credentials: false` on every `actions/checkout` (zizmor `artipacked`).
- Pass an untrusted value (`github.event.*` text, `github.head_ref`, `inputs.*`) through `env:` and read it as an environment variable inside `run:` or `script:` (zizmor `template-injection`).
- Check out pull request code only from triggers that run without the base repository's secrets, such as `pull_request` rather than `pull_request_target` (zizmor `dangerous-triggers`).
- Put a secret in the step-level `env:` of the one step that uses it. Make a non-credential identifier, such as a tenant, subscription or client ID, a `vars` entry.
- Sign in to a cloud with OIDC federation and no stored credential, granting `id-token: write` only to the job that signs in.

## Check

For each workflow under `.github/`, check its permissions, every pin and its version comment, each `checkout`, each `${{ }}` inside a script, and where each secret is set.
