---
name: review-comments
description: Use when posting review findings as inline comments on a pull request.
metadata:
  covers-commands: ["gh pr review", "gh api -X", "gh api --method", "gh api -f", "gh api -F", "gh api --field", "gh api --raw-field", "gh api --input"]
  loads-on: {run: gh pr review 12 --comment}
  not-on: {run: gh pr view 12}
---

# Review comments

Owns how findings are grouped when posted on a pull request; what a finding says and its severity belong to review.

Post related inline findings as one review, and a single finding with the same call and one comment.

## Check

Before posting, check that findings about the same change are in one review.
