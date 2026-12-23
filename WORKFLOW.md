# Workflow

Every non-trivial code change follows these stages. Each stage names the skill that owns it.

| # | Stage | Owner | Status |
|---|---|---|---|
| 1 | Clarify: assumptions, acceptance criteria, exclusions, open questions | feature-loop (Plan step 1), domain-modeling for terms | exists |
| 2 | Scope: write the scope contract; out-of-scope ideas go to FOLLOWUPS.md | scope-contract | TODO Phase 1 |
| 3 | Plan: functional-design Planning Mode, then vertical slices | feature-loop + functional-design | exists; slicing TODO Phase 1 |
| 4 | Implement: test first, smallest change, principles | functional-design, ub-mode (TDD), bug fixes: systematic-debugging | debugging TODO Phase 2 |
| 5 | Verify: real check output, never claims | verify-before-done (commands from docs/agents/PROJECT.md) | TODO Phase 2 |
| 6 | Ship safely: migrations, flags, idempotency, tenancy/PII | shipping-safety skills | TODO Phase 3 |
| 7 | Report: key decisions, scope, diagrams, risks, where to look | implementation-report | TODO Phase 4 |
| 8 | Review: cross-model, lensed, in bounded rounds | requesting-code-review + review-design, looped by feature-loop | exists; lenses/tiers TODO Phase 4 |
| 9 | Learn: repeated findings become rules | learn-from-review | TODO Phase 4 |

## Trivial changes

A trivial change is 1–2 lines, a rename, formatting, a dependency bump, copy/text, or test-only. It skips stages 1–3 and 7, and gets one quick review (scope + correctness).

## Per-project facts

Skills read project specifics from the project's own repo, never from this folder:
- `docs/agents/PROJECT.md`: stack, commands, migration tool, database, flags, tenancy model, sensitive data, deploy/rollback
- `CONTEXT.md` (or `CONTEXT-MAP.md`): domain glossary, owned by domain-modeling
- `docs/adr/`: decisions, owned by domain-modeling

See `USAGE.md` (Phase 6) for when and how to invoke each skill.
