---
name: authority
description: Use when running gh or the GitHub API to create, comment on, review, label, edit, close, merge, delete or otherwise change anything on GitHub, to decide what you may write.
metadata:
  covers-commands: ["gh pr create", "gh pr edit", "gh pr comment", "gh pr review", "gh pr ready", "gh pr merge", "gh pr close", "gh pr reopen", "gh issue create", "gh issue edit", "gh issue comment", "gh issue close", "gh issue reopen", "gh issue delete", "gh issue transfer", "gh release create", "gh release edit", "gh release delete", "gh release upload", "gh workflow run", "gh run rerun", "gh run cancel", "gh repo edit", "gh repo delete", "gh secret set", "gh secret delete", "gh variable set", "gh variable delete", "gh api -X", "gh api --method", "gh api -f", "gh api -F", "gh api --field", "gh api --raw-field", "gh api --input"]
  loads-on: {run: gh issue close 5}
  not-on: {run: gh issue view 5}
---

# GitHub authority

Owns what the agent may write on GitHub.

- Read freely. Write a comment, review, label, close or anything else only with the current conversation's authority for that target and effect; a request to review authorizes the review, not posting it.
- Edit or delete an existing comment only when asked.

## Check

Before a write with `gh`, check that the conversation authorizes this target and this effect.
