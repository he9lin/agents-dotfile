---
name: idempotency-check
description: Make retried, repeated or concurrent operations safe. Use when adding or changing background jobs, queue consumers, webhook handlers, scheduled tasks, external API calls, payment or messaging side effects, or anything that can be retried.
---

# Idempotency Check

Anything that can run twice will. Jobs retry, webhooks are redelivered, users double-click, deploys restart workers mid-run.

## Ask these questions for every such operation

1. **Twice:** what happens if it runs again with the same input after succeeding?
2. **Concurrently:** what if two copies run at the same moment?
3. **Halfway:** what if it fails after some side effects but before others? Is a retry safe from that state?
4. **Out of order:** what if an older event arrives after a newer one?

Answer each in the implementation report. "Unknown" is a risk.

## Patterns

| Problem | Pattern |
|---|---|
| Duplicate job enqueued | unique jobs / dedupe key in the queue |
| Duplicate webhook delivery | store the provider's event ID with a unique constraint; skip if seen |
| Repeated write | upsert, or a unique constraint plus "already done" handling |
| External side effect, provider accepts an idempotency key | send a key derived from the operation, not from the attempt; record the outcome before acknowledging |
| External side effect, no key support (many SMS and email APIs) | claim a row under a unique constraint before sending, then record the outcome. A crash in between leaves the result unknown: choose per message whether to risk losing it or sending it twice, and say which in the report |
| State transition | guard on current state ("only if pending") in the update itself, not a read-then-write |
| Concurrent runs | row lock, advisory lock, or a single-writer design |
| Out-of-order events | version or timestamp check; ignore stale events |
| Partial failure | make each step idempotent, or record progress so a retry resumes |

Keep the decision ("is this a duplicate / stale / allowed transition?") in the functional core as a pure function of the current state and the input. The state may change between reading and writing, so the shell enforces the decision atomically (conditional update, unique constraint or lock) and returns "lost the race" as data for the core to handle. That guard repeats the core's precondition; it is not a business rule leaking into the edge (functional-design).

## Test

Add a test that runs the operation twice with the same input and asserts the result equals running it once. For state transitions, also test the stale/out-of-order case. A sequential run-twice test doesn't prove safety under concurrency or a crash: test two overlapping runs where practical, otherwise explain what guarantees it.
