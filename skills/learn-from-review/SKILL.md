---
name: learn-from-review
description: Turn review findings into lasting improvements to the skills. Use after a review round or feature-loop finishes, after a human reviewer (e.g. a colleague) finds something the agents missed, or when asked to "learn from this".
---

# Learn From Review

Reviews catch problems once. This skill makes the agents catch them by default next time.

## 1. Record

During authorized implementation or an explicit learning task, append each Critical or Important finding, and every finding a human caught that agent reviewers missed, to `docs/agents/FINDINGS.md` in the active project's worktree. Do not write to the global `~/.agents` checkout from another project's task. During a read-only review, return proposed entries in the review report instead of writing files.

```md
| Date | Project | Category | Caught by | Missed by | Summary | Where |
```

Categories: scope, correctness, edge case, domain/types, simplicity, security/data, migration, idempotency, tests, other. Write the summary generically (the pattern, not the project's domain), since the skills are generic.

## 2. Spot patterns

When a category or pattern appears twice or more, or a human caught something that no agent lens covers, propose a rule:
- which skill it belongs in (a checklist item in review-design, a step in a shipping-safety skill, a rule in scope-contract, a Common Mistake in functional-design, …),
- the exact wording, as a diff,
- the findings that motivate it.

Don't apply proposed rules without the user's OK. Global skill improvements are a separate change in an appropriate `.agents` worktree, not edits to its active global checkout from the project session.

## 3. Prune

Also flag rules that never fire or are routinely overridden as candidates for removal. Skills get worse when they only grow.
