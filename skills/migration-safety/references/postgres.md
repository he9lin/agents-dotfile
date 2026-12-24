# Postgres

| Goal | Safe way | Unsafe way |
|---|---|---|
| Add index | `CREATE INDEX CONCURRENTLY` (outside a transaction) | plain `CREATE INDEX` on a large table |
| Drop index | `DROP INDEX CONCURRENTLY` | plain `DROP INDEX` |
| Add NOT NULL | `ADD CONSTRAINT … CHECK (col IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT`, then `SET NOT NULL` (PG12+ uses the validated check, no full scan). Add the check only after deployed code writes the column and the backfill is done: `NOT VALID` skips existing rows but the check still rejects inserts that leave the column null, and any update to a row that is still null | `ALTER COLUMN … SET NOT NULL` directly on a large table |
| Add foreign key | `ADD CONSTRAINT … FOREIGN KEY … NOT VALID`, then `VALIDATE CONSTRAINT` separately | adding a validated FK in one step |
| Add column with default | constants and `now()` don't rewrite the table (PG11+) | volatile defaults (`clock_timestamp()`, `random()`, `gen_random_uuid()`) rewrite it; add the column without a default, set the default, then backfill in batches |
| Change column type | expand/contract with a new column | `ALTER COLUMN … TYPE` (usually rewrites the table) |
| Unique constraint | `CREATE UNIQUE INDEX CONCURRENTLY`, then `ADD CONSTRAINT … UNIQUE USING INDEX` | `ADD CONSTRAINT … UNIQUE` directly |

Also:
- Set a `lock_timeout` (e.g. a few seconds) for ordinary DDL so a blocked migration fails fast instead of queueing every query behind it. Don't set it for concurrent index builds: they wait by design, and a timeout can leave an INVALID index.
- `CREATE INDEX CONCURRENTLY` waits for older open transactions, including read-only ones on other tables. Check for any long-running transaction first.
- `VALIDATE CONSTRAINT` scans the table but doesn't block reads or writes, and ordinary open writes don't block it. It does conflict with other schema changes, `VACUUM` and concurrent index builds on the same table.
- A failed `CREATE INDEX CONCURRENTLY` can leave an INVALID index, but an early failure (such as a name collision) may leave an existing valid index untouched. Inspect the error and catalog state first: confirm the exact schema/table, index definition, validity and that it belongs to the failed attempt before proposing cleanup. An invalid unique index may still enforce uniqueness. Give the operator targeted recovery instructions for manual execution; never automatically drop an index or rerun the migration.
