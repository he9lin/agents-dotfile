# Postgres

| Goal | Safe way | Unsafe way |
|---|---|---|
| Add index | `CREATE INDEX CONCURRENTLY` (outside a transaction) | plain `CREATE INDEX` on a large table |
| Drop index | `DROP INDEX CONCURRENTLY` | plain `DROP INDEX` |
| Add NOT NULL | `ADD CONSTRAINT … CHECK (col IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT`, then `SET NOT NULL` (PG12+ uses the validated check, no full scan) | `ALTER COLUMN … SET NOT NULL` directly on a large table |
| Add foreign key | `ADD CONSTRAINT … FOREIGN KEY … NOT VALID`, then `VALIDATE CONSTRAINT` separately | adding a validated FK in one step |
| Add column with default | constants and `now()` don't rewrite the table (PG11+) | volatile defaults (`clock_timestamp()`, `random()`, `gen_random_uuid()`) rewrite it; add the column without a default, set the default, then backfill in batches |
| Change column type | expand/contract with a new column | `ALTER COLUMN … TYPE` (usually rewrites the table) |
| Unique constraint | `CREATE UNIQUE INDEX CONCURRENTLY`, then `ADD CONSTRAINT … UNIQUE USING INDEX` | `ADD CONSTRAINT … UNIQUE` directly |

Also:
- Set a `lock_timeout` (e.g. a few seconds) for DDL so a blocked migration fails fast instead of queueing every query behind it.
- Any open transaction that has written to the table blocks `CREATE INDEX CONCURRENTLY` until it ends; check for long-running ones first.
- `VALIDATE CONSTRAINT` scans the table but doesn't block reads or writes, and ordinary open writes don't block it. It does conflict with other schema changes, `VACUUM` and concurrent index builds on the same table.
- A failed `CREATE INDEX CONCURRENTLY` leaves an INVALID index; drop it and retry.
