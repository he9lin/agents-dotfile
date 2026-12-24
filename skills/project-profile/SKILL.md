---
name: project-profile
description: Create or update a project's docs/agents/PROJECT.md, the per-project facts that generic skills read (stack, commands, migration tool, database, feature flags, tenancy model, sensitive data, deploy and rollback). Use when asked to profile a project, or when PROJECT.md is out of date. Not for the middle of a feature, where the agent infers what the change needs and suggests this skill afterwards.
---

# Project Profile

Skills in `~/.agents` are generic. Anything specific to one project lives in that project's `docs/agents/PROJECT.md`. This skill creates and maintains it.

## Process

1. Inspect the repo first. Infer what you can from manifests (`mix.exs`, `package.json`, `pyproject.toml`, `Cargo.toml`, …), CI config, Makefile/justfile, Procfile, Dockerfiles, migration folders, existing docs and `AGENTS.md`/`CLAUDE.md`.
2. Fill in the template in [references/PROJECT-TEMPLATE.md](references/PROJECT-TEMPLATE.md). Mark every inferred value with `(inferred)`.
3. Ask the user only about what you could not infer or are unsure of, one question at a time, most important first. Typical gaps: the tenancy model, sensitive-data classes, the feature-flag mechanism, database size, the rollback procedure.
4. Run each command you list (format, compile/typecheck, lint, test) once to confirm it works. Note any that fail or are too slow for routine use.
5. Write `docs/agents/PROJECT.md`. Remove `(inferred)` markers the user confirmed.

## Rules

- Facts only. No principles or preferences; those belong in the generic skills.
- Keep it under ~80 lines.
- Keep PROJECT.md edits out of feature diffs. When another skill finds a fact missing or wrong, use the correct value, tell the user, and update PROJECT.md as its own change (or add it to `FOLLOWUPS.md`).
