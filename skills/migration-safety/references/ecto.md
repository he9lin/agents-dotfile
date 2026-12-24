# Ecto on Postgres

- Concurrent index operations need DDL transactions disabled in the migration module:
  ```elixir
  @disable_ddl_transaction true
  ```
  and `create index(:table, [:col], concurrently: true)`. Keep these migrations to the index only. For uniqueness, `create unique_index(..., concurrently: true)` is enough: `unique_constraint/3` works from the index, with no separate constraint.
- Ecto's default `:table_lock` migration lock is not suitable for concurrent indexes. In addition to disabling the DDL transaction, each concurrent index migration requires one of: PostgreSQL advisory migration locking (`migration_lock: :pg_advisory_lock`), or `@disable_migration_lock true` with a guaranteed single runner, including a manual run with no competing runner. If neither condition holds, ask before writing the migration. Do not change a project's manual migration workflow merely to adopt advisory locks.
- Constraints: `create constraint(:table, :name, check: "...", validate: false)` and later, in a separate migration, `execute "ALTER TABLE table VALIDATE CONSTRAINT name"`. For foreign keys, `references(..., validate: false)` then validate separately.
- Never call schema modules or `Repo` data functions inside schema migrations; their code changes over time. Backfill in a separate data migration (or a release task / background job) using plain queries, in batches by primary key, with a throttle.
- Use `def change` only when Ecto can reverse it; otherwise write `up` and `down` explicitly, or document a one-way migration.
- `mix ecto.migrate` runs migrations in a transaction per migration by default; a long data change inside it holds locks for its whole duration.
