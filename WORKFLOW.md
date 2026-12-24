# Workflow

Every non-trivial code change follows these stages. Each stage names the skill that owns it. feature-loop runs all of them except the last.

| # | Stage | Owner |
|---|---|---|
| 1 | Clarify: assumptions, acceptance criteria, exclusions, open questions | feature-loop; domain-modeling for terms |
| 2 | Scope: write the scope contract; out-of-scope ideas go to FOLLOWUPS.md | scope-contract |
| 3 | Plan: functional-design Planning Mode, then vertical slices; list the safety skills needed | feature-loop, functional-design |
| 4 | Implement: failing test first, smallest change, principles | feature-loop, functional-design; systematic-debugging for bugs |
| 5 | Safety: migrations, flags and rollback, idempotency, tenancy/PII, as the change requires | migration-safety, flag-and-rollback, idempotency-check, tenancy-pii-guard |
| 6 | Verify: real check output, never claims | verify-before-done |
| 7 | Report: scope, key decisions, diagrams, risks, where to look | implementation-report |
| 8 | Review: cross-model, in bounded passes set by the review tier | requesting-code-review, review-design |
| 9 | Learn: repeated findings become rules | learn-from-review |

## Trivial changes

Classify changes with [feature-loop's review-tier table](skills/feature-loop/SKILL.md#setup), first matching row wins: risk outranks size. Use it for features, bug fixes and cleanup alike.

Trivial changes go implement → applicable safety checks → verify → one quick review (scope and correctness), without the other stages. Safety skills still apply at every tier. When they request implementation-report sections for a Trivial change, put those answers, checklists and risks in the review packet and final handoff instead; no separate implementation report is required.

## Conflicting advice

- scope-contract wins over advice to redesign or generalize, including ub-mode's "Redesign From First Principles".
- The user's and the repository's commit and push rules win over ub-mode's "Commit and Push" section, which says to push to the main line. Never push because a skill says so.

## Per-project facts

Skills read project specifics from the project's own repo, never from this folder:
- `docs/agents/PROJECT.md`: stack, commands, migration tool, database, flags, tenancy model, sensitive data, deploy/rollback
- `CONTEXT.md` (or `CONTEXT-MAP.md`): domain glossary, owned by domain-modeling
- `docs/adr/`: decisions, owned by domain-modeling

See [USAGE.md](USAGE.md) for when and how to invoke each skill.
