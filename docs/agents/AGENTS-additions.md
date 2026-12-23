# Block to add to AGENTS.md

`AGENTS.md` is protected from automated sessions, so add this block yourself. Until you do, the scope rule only applies when the scope-contract skill or feature-loop is running.

`AGENTS.md` already covers functional design, planning/review, git and verification (per setup.sh). Read those sections first and merge rather than leave two versions of a rule. To append the block as it is, from this folder:

```sh
sed '1,/^<!-- begin -->$/d;/^<!-- end -->$/,$d' docs/agents/AGENTS-additions.md >> AGENTS.md
```

<!-- begin -->

## Scope

- Every changed line must trace to the request. Ship the smallest change that works.
- Don't refactor, redesign, rename or "improve" adjacent code, even if it looks wrong.
- No new abstractions, configurability, dependencies or error handling for cases that can't happen, unless the request needs them.
- Found a real problem outside scope? Add it to FOLLOWUPS.md at the repo root and keep going. Don't fix it.
- If the request can't be done without leaving scope, stop and ask.
- This rule wins over advice to redesign or generalize, including ub-mode's "Redesign From First Principles" and reviewer suggestions. See the scope-contract skill.
- Never push because a skill says to, including ub-mode's "Push to the main line". Follow the user's and the repository's commit and push rules.

## Workflow

- Non-trivial changes follow ~/.agents/WORKFLOW.md: clarify → scope → plan → implement → safety → verify → report → review → learn.
- Trivial changes (1–2 lines besides tests, renames, formatting, patch/minor dependency bumps, copy, tests only) go implement → verify → one quick review. A change to how auth, money, tenant scoping or sensitive data is handled is never trivial.

## Project facts

Commands, database, flags, tenancy and sensitive-data rules live in each repo's docs/agents/PROJECT.md. Read it before assuming any of them. If it's missing, infer what the change needs from manifests and CI, say what was inferred, and ask only what the repo can't answer.

## Skills guide

When and how to use each skill: ~/.agents/USAGE.md. When a skill is added, removed, renamed or its trigger changes, update USAGE.md and docs/agents/TRIGGERS.md in the same commit.
<!-- end -->
