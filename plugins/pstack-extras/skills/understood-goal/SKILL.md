---
name: understood-goal
description: Use before coding a change from an issue or spec, and first when reviewing or critiquing a PR. The builder restates the goal with in-your-own-words and puts it at the top of the PR body under Understood goal; the reviewer checks that block first, and a mismatch or missing block blocks the PR.
---

# Understood goal

In autonomous runs nobody reads the restatement unless it lands somewhere a reviewer checks.

## Builder

1. Before coding, apply the `in-your-own-words` skill to the issue or spec.
2. Put the 2-3 line restatement at the very top of the PR body, under a heading named `Understood goal`.

## Reviewer or critic

1. Make your first check a comparison of the `Understood goal` block against the issue or spec.
2. A mismatch, or a missing block, is a blocking finding. Raise it before any code review.
