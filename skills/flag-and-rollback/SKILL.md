---
name: flag-and-rollback
description: Ship user-visible or risky behaviour changes behind a feature flag with a written rollback plan. Use for new user-facing features, changes to existing behaviour users depend on, risky refactors of critical paths, and anything you would want to turn off without a deploy.
---

# Flag and Rollback

## Flag

- Use the feature-flag mechanism named in the project's `docs/agents/PROJECT.md`. If there is none, ask before adding one, and propose the simplest option that fits the stack.
- New behaviour defaults to **off**.
- Check the flag at the edge (controller, handler, job entry, UI), not deep in the functional core. The core receives the decision as a value (functional-design).
- Both paths must work and be tested: flag off (old behaviour unchanged) and flag on.
- Name the flag after the behaviour, not the ticket.

## Rollback plan

Write in the implementation report and PR:
- **How to turn it off:** the flag, or the revert, and whether it needs a deploy.
- **What is not undone by turning it off:** data already written, migrations, messages sent, external calls made.
- **How to clean up** anything the flag can't undo.

## Cleanup

Add a `FOLLOWUPS.md` entry to remove the flag and the old path once the rollout is complete.

## When not to flag

Pure refactors with no behaviour change, bug fixes restoring intended behaviour, and internal tooling. Say "no flag: <reason>" in the report.
