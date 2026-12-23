---
name: systematic-debugging
description: Find the root cause before fixing anything. Use for any bug fix, failing test, production error, crash, or unexpected behaviour. Every bug fix starts with a test that reproduces the bug and is shown failing.
---

# Systematic Debugging

No guess-and-patch. Find the cause, prove it with a failing test, then make the smallest fix.

## 1. Observe

- Get the exact symptom: error message, stack trace, logs, input, expected vs actual output, when it started, how often.
- Note what changed recently (`git log`, deploys, dependency bumps, data changes).
- Reproduce it. If you can't reproduce it, say so and list what you'd need.

## 2. Hypothesize

List 2–4 candidate causes, ranked by likelihood, each with the evidence that would confirm or rule it out.

## 3. Gather evidence

Test one hypothesis at a time: read the code path, add temporary logging, run with the failing input, bisect with `git bisect` if it's a regression. Change one thing at a time. Remove temporary instrumentation afterwards.

After 3 rejected hypotheses, stop and summarize for the user: what is known, what was ruled out, and what you'd try next.

## 4. Reproduce with a failing test

Before changing the code:
1. Write the smallest test that reproduces the bug through a real interface. For a bug in pure domain logic, a functional-core unit test with no mocks (functional-design).
2. Run it and **show it failing** for the reason you expect. A test that fails for another reason doesn't count.
3. If an honest test isn't practical (timing, infrastructure), explain why and describe how you verified the cause instead.

## 5. Fix

- Make the smallest change that fixes the root cause, inside the scope of the bug (scope-contract). Related problems you found go to `FOLLOWUPS.md`.
- Fix the cause, not the symptom: no silencing errors, no special-casing the failing input, no retries hiding a race.
- Run the new test (now passing) and the related test file.

## 6. Check and review

- Apply the safety skills the fix calls for (table in feature-loop, "Plan and implement" step 2).
- Run verify-before-done.
- Pick a tier from feature-loop's table. Unless it is Trivial, write the implementation report (implementation-report) and include the root cause below.
- Review with that tier's reviewers and pass limits. When feature-loop started this fix, it handles the review.

## Report

Root cause (one or two sentences), the evidence, the failing-then-passing test, the fix, and anything ruled out along the way that a reviewer would otherwise wonder about.
