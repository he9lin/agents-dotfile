---
name: scope-contract
description: Keep a change exactly as big as the request. Use before implementing any non-trivial change (write the contract), after implementing (check the diff against it), and whenever you are tempted to refactor, redesign, rename or "improve" code the request did not ask for. Out-of-scope ideas go to FOLLOWUPS.md, not into the diff.
---

# Scope Contract

Ship the smallest change that does what was asked. Every changed line must trace to the request. Anything else, however good, is a separate change.

This skill takes precedence over advice to redesign, deepen or generalize (for example ub-mode's "Redesign From First Principles", or a reviewer's redesign suggestion). Those ideas are welcome, but they go to `FOLLOWUPS.md` unless the request cannot be met without them.

## 1. Write the contract (before coding)

Put it at the top of the plan or spec:

```md
## Scope contract
TASK: <the request, quoted verbatim>
IN SCOPE: <behaviour to add or change; modules/files expected to change>
OUT OF SCOPE: <adjacent things deliberately left alone, and why>
DONE WHEN: <testable statements>
```

Keep IN SCOPE as narrow as the request allows. When the request is ambiguous about scope, ask; do not pick the bigger reading.

Cleanup follows the request: a feature request permits feature-local cleanup; an explicit project-wide cleanup request permits project-wide cleanup. Record the starting state, including pre-existing tracked and untracked changes, so task changes can be distinguished from user work.

## 2. While implementing

- Don't refactor, rename, reformat, redesign or "fix" code outside the requested scope, even if it looks wrong.
- Don't add abstractions, configurability, dependencies, or handling for cases that cannot happen, unless the request needs them.
- Match the existing style of the code you touch. New domain concepts you add still follow functional-design.
- Spotted a real problem outside scope during authorized implementation? Append it to `FOLLOWUPS.md` (format below) and keep going. In read-only reviews, return proposed follow-ups in the review report instead; do not write files.
- If the request cannot be done without leaving scope (the code you must change is broken in a way that blocks the task), stop and say so: what is blocking, the smallest change that unblocks it, and whether it should be a separate change first.

## 3. Check the diff (after implementing)

Compare task changes against the recorded starting state, including new files. Preserve pre-existing user changes; ask if they conflict with the requested cleanup or ownership is unclear. List each task-owned changed file and hunk. For each one outside IN SCOPE:
- revert only the changes introduced by this task, or
- justify it in one line: why the task cannot work without it.

Work an applicable safety skill requires (a flag, a backfill, an idempotency guard, a cross-tenant test) is in scope: list it in IN SCOPE when planning. Records this workflow asks for are not scope violations either: `FOLLOWUPS.md` entries, the implementation report, and `CONTEXT.md` or ADR updates for terms and decisions in this change. Corrections to `docs/agents/PROJECT.md` are a separate change.

Move every reverted idea into `FOLLOWUPS.md`. Report the result in the scope section of the implementation report.

## FOLLOWUPS.md

At the repository root. Create it lazily. One entry per idea:

```md
- [ ] <what> — <where (file/module)> — <why it matters> — suggested as its own PR (found while: <task>)
```

Do not act on FOLLOWUPS entries unless asked. They are input for future planning, not a to-do list for the current change.

## Red flags

Stop and re-read the contract if you notice yourself:
- touching a module the contract doesn't mention
- writing "while I'm here", "to prevent future issues", "for consistency", "might as well"
- creating new files, types or layers the request didn't imply
- rewriting a file instead of editing it
