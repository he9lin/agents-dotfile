---
name: migration-safety
description: Make database migrations safe to run on a live production database. Use whenever a change adds or edits a migration, alters a schema, adds an index or constraint, or backfills or rewrites data.
---

# Migration Safety

A migration runs against production data while the old code is still serving traffic. Assume tables are large and writes never stop, unless the project's `docs/agents/PROJECT.md` says otherwise. Read its database, size and migration-tool entries first, then load the matching reference:

- Postgres (any tool): [references/postgres.md](references/postgres.md)
- Ecto (Elixir) on Postgres: also [references/ecto.md](references/ecto.md)
- Other databases or tools: apply the rules below and look up the tool's equivalent mechanisms; add a reference here when you learn them.

## Rules

1. **Never block writes for long.** Build indexes without a write lock. Avoid table rewrites on large tables.
2. **Check and foreign-key constraints in two steps.** Add the constraint without checking existing rows, then validate in a separate migration. For uniqueness, build a unique index without a write lock.
3. **Schema and data separately.** A migration changes the schema or backfills data, never both. Backfill in batches, resumable, outside a single transaction.
4. **Expand → migrate → contract.** Never rename or change a column's type in one step. Add the new shape, write to both, backfill, switch reads, then remove the old shape in a later deploy.
5. **Old code must keep working.** The deploy runs migrations before or alongside new code; the previous release must still work against the migrated schema. Dropping a column the old code reads is a later, separate change.
6. **Reversible or explicitly one-way.** Provide a working `down`, or state in the migration and report that it is one-way and what rollback means instead.
7. **Small.** One concern per migration.

## Checklist (fill in and paste into the implementation report)

```md
| Migration | Reversible? | Lock risk (table, lock type, expected duration) | Rows affected | Old code compatible? | Batched backfill? |
|---|---|---|---|---|---|
```

Flag any "no" or "unknown" as a risk in the report, and ask before shipping anything that can block writes on a large table.
