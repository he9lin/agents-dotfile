---
name: verify-before-done
description: Prove a change works before calling it done. Use before saying any task, fix, slice or feature is complete, before requesting review, and before writing an implementation report. Requires real command output; never claims.
---

# Verify Before Done

"Done" means the checks ran and passed, and you can show the output.

## Process

1. Read the commands from the project's `docs/agents/PROJECT.md` (format check, compile/typecheck with warnings as errors, lint, tests, other checks). If PROJECT.md is missing or lacks a command, use what the repo's manifests, CI config or Makefile run, and say the command was inferred. Ask only when nothing in the repo settles it. Never make up a command.
2. Run, in order: the tests closest to the change, then format, compile/typecheck, lint, then the full test suite if it is reasonably fast (otherwise the affected test directories, and say so).
3. Paste the relevant output: the command and its pass/fail summary. For failures, the failing test names and messages.
4. Fix failures caused by the change. For failures that existed before the change, show they also fail on the base commit, and report them separately instead of fixing them (scope-contract).

## Never

- Say "should pass", "tests pass" or "verified" without output from this session.
- Skip a check silently. If something can't run (missing service, credentials, too slow), say exactly what wasn't verified.
- Weaken, skip or delete a test to get green.
