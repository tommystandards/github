---
name: authority
description: Use when running gh or the GitHub API to create, comment on, review, label, edit, close, merge, delete or otherwise change anything on GitHub, to decide what you may write.
metadata:
  covers-commands: ["gh pr create", "gh pr edit", "gh pr comment", "gh pr review", "gh pr ready", "gh pr merge", "gh pr close", "gh pr reopen", "gh pr lock", "gh pr unlock", "gh pr update-branch", "gh pr revert", "gh issue create", "gh issue edit", "gh issue comment", "gh issue close", "gh issue reopen", "gh issue delete", "gh issue transfer", "gh issue lock", "gh issue unlock", "gh issue pin", "gh issue unpin", "gh issue develop", "gh release create", "gh release edit", "gh release delete", "gh release delete-asset", "gh release upload", "gh workflow run", "gh workflow enable", "gh workflow disable", "gh run rerun", "gh run cancel", "gh run delete", "gh repo create", "gh repo edit", "gh repo delete", "gh repo archive", "gh repo unarchive", "gh repo rename", "gh repo fork", "gh repo deploy-key", "gh label create", "gh label edit", "gh label delete", "gh label clone", "gh secret set", "gh secret delete", "gh variable set", "gh variable delete", "gh cache delete", "gh gist create", "gh gist edit", "gh gist delete", "gh gist rename", "gh project create", "gh project edit", "gh project delete", "gh project close", "gh project copy", "gh project link", "gh project unlink", "gh project item-add", "gh project item-edit", "gh project item-delete", "gh project item-archive", "gh project item-create", "gh project field-create", "gh project field-delete", "gh project mark-template", "gh repo sync", "gh api -X", "gh api --method", "gh api -f", "gh api -F", "gh api --field", "gh api --raw-field", "gh api --input"]
  loads-on: {run: gh api repos/acme/app/issues/5/comments -f body=x}
  not-on: {run: gh issue view 5}
---

# GitHub authority

Owns what the agent may write on GitHub.

- Read freely. Write a comment, review, label, close or anything else only with the current conversation's authority for that target and effect; a request to review authorizes the review, not posting it.
- Edit or delete an existing comment only when asked.

## Check

Before a write with `gh`, check that the conversation authorizes this target and this effect.
