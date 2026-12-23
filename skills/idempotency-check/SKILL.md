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
| External side effect (charge, SMS, email) | idempotency key sent to the provider; record the outcome before acknowledging |
| State transition | guard on current state ("only if pending") in the update itself, not a read-then-write |
| Concurrent runs | row lock, advisory lock, or a single-writer design |
| Out-of-order events | version or timestamp check; ignore stale events |
| Partial failure | make each step idempotent, or record progress so a retry resumes |

Keep the decision ("is this a duplicate / stale / allowed transition?") in the functional core as a pure function of the current state and the input; the shell only performs what the core decides (functional-design).

## Test

Add a test that runs the operation twice with the same input and asserts the result equals running it once. For state transitions, also test the stale/out-of-order case.
