# Postgres

| Goal | Safe way | Unsafe way |
|---|---|---|
| Add index | `CREATE INDEX CONCURRENTLY` (outside a transaction) | plain `CREATE INDEX` on a large table |
| Drop index | `DROP INDEX CONCURRENTLY` | plain `DROP INDEX` |
| Add NOT NULL | `ADD CONSTRAINT … CHECK (col IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT`, then `SET NOT NULL` (PG12+ uses the validated check, no full scan) | `ALTER COLUMN … SET NOT NULL` directly on a large table |
| Add foreign key | `ADD CONSTRAINT … FOREIGN KEY … NOT VALID`, then `VALIDATE CONSTRAINT` separately | adding a validated FK in one step |
| Add column with default | fine on PG11+ for non-volatile defaults | volatile defaults (`now()`, `random()`) rewrite the table |
| Change column type | expand/contract with a new column | `ALTER COLUMN … TYPE` (usually rewrites the table) |
| Unique constraint | `CREATE UNIQUE INDEX CONCURRENTLY`, then `ADD CONSTRAINT … UNIQUE USING INDEX` | `ADD CONSTRAINT … UNIQUE` directly |

Also:
- Set a `lock_timeout` (e.g. a few seconds) for DDL so a blocked migration fails fast instead of queueing every query behind it.
- Long-running transactions block `VALIDATE` and concurrent index builds; check for them before running.
- A failed `CREATE INDEX CONCURRENTLY` leaves an INVALID index; drop it and retry.
