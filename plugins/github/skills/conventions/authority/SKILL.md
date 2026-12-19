---
name: authority
description: Use when running gh or the GitHub API to create, comment on, review, label, edit, close, merge, delete or otherwise change anything on GitHub, to decide what you may write.
metadata:
  always-on: true
---

# GitHub authority

Owns what the agent may write on GitHub.

- Read freely. Write a comment, review, label, close or anything else only with the current conversation's authority for that target and effect; a request to review authorizes the review, not posting it.
- Edit or delete an existing comment only when asked.

## Check

Before a write with `gh`, check that the conversation authorizes this target and this effect.
