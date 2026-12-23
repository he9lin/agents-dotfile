# Edits to apply to AGENTS.md by hand

`AGENTS.md` is protected from automated sessions, so the upgrade can't edit it. Paste these sections into it, then delete each one from this file once applied.

## Phase 0: workflow pointer

```md
## Workflow
Non-trivial changes follow ~/.agents/WORKFLOW.md (clarify → scope → plan → implement → verify → ship safely → report → review → learn). Trivial changes (1–2 lines, renames, formatting, deps, copy, tests only) skip to implement → verify.
```

## Phase 1: scope (always on)

```md
## Scope
- Every changed line must trace to the request. Ship the smallest change that works.
- Don't refactor, redesign, rename or "improve" adjacent code, even if it looks wrong.
- No new abstractions, configurability, dependencies or error handling for cases that can't happen, unless the request needs them.
- Found a real problem outside scope? Add it to FOLLOWUPS.md at the repo root and keep going. Don't fix it.
- If the request can't be done without leaving scope, stop and ask.
- This rule takes precedence over advice to redesign or generalize (including ub-mode's "Redesign From First Principles" and reviewer redesign suggestions). See the scope-contract skill.

## Project facts
Project-specific facts (commands, database, flags, tenancy, sensitive data) live in each repo's docs/agents/PROJECT.md. Never assume them; read it, or create it with the project-profile skill.
```

## Phase 6: usage guide and upkeep

```md
## Skills guide
When and how to use each skill: ~/.agents/USAGE.md. When a skill is added, removed, renamed or its trigger changes, update USAGE.md and docs/agents/TRIGGERS.md in the same commit.
```
