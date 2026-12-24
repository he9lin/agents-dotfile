---
name: implementation-report
description: After implementing and verifying a non-trivial change, write a review report with the scope, key decisions, diagrams, risks and the few places a human should look, so reviewers don't have to read every line. Use after verification and before requesting review (feature-loop does this before its first pass), when asked for "the report", or when explicitly asked to publish or upload a PR, feature, update, or video-verification report to AWS S3.
---

# Implementation Report

The reader is a busy engineer who will not read every line. Tell them what changed, which decisions they never explicitly made, and where their judgment is needed.

## When

Run after verify-before-done and before the first review, so reviewers can check the change against it. Update it after each round of repairs. Write one for every change in feature-loop's Normal and Big or risky tiers. Skip it for the Trivial tier and say "Report skipped: trivial change".

## Gather

1. The full diff against the base (`git diff --stat` and the diff), including staged, unstaged and new files.
2. The request, scope contract, spec or plan.
3. Verification output from this session.
4. Callers of changed public functions, for blast radius.

## Write

Save to `docs/reports/YYYY-MM-DD-<slug>.md` in the project repo and use the same content as the PR description. Keep the main sections to about two screens; put the safety checklists and the full file triage in a collapsed appendix at the end. Link every claim to `path:line`.

### 1. Summary
Three lines at most: what, why, user-visible effect.

### 2. Scope
- The scope contract (or a link to it).
- Files or hunks outside IN SCOPE, each with its one-line justification. Ideally none.
- New `FOLLOWUPS.md` entries.

### 3. Key decisions
Every choice made that the request did not specify. For each: the decision; alternatives rejected and why (one line); reversibility (easy / costly / one-way); where (`path:line`).
List **deviations from the spec or plan** separately, even small ones.

### 4. Diagrams
Only the ones this change needs, usually one to three. Use Mermaid (renders on GitHub and most viewers); use archify when a standalone, polished diagram is wanted, and show-me's text views (call trees, file trees) when a diagram would be overkill.

| Change involves | Draw |
|---|---|
| New or changed request, job or integration flow | sequence diagram from entry point to effects |
| Schema or data-model change | ER diagram before and after, changed fields highlighted |
| Status or lifecycle change | state diagram with every transition, failure paths included |
| New modules or moved responsibilities | boundary flowchart: functional core vs imperative shell |

The boundary diagram marks where effects happen (database, HTTP, clock, randomness, messaging). Highlight any effect inside the functional core (e.g. `classDef effect fill:#fdd`). That is a finding, not decoration.

### 5. Principles check
One line each, with `path:line` evidence or "n/a": functional core / effects at the edge; real-world data as domain types (no raw primitives, no status-plus-optional-fields); validation at the edges only; names match CONTEXT.md.

### 6. Risk and blast radius
One line per safety skill that applied, naming any risk or unknown, plus the rollback plan. Full checklists go in the appendix (migration-safety, idempotency-check, tenancy-pii-guard, flag-and-rollback). List affected callers.

### 7. Test evidence
Commands and pass/fail summaries from verify-before-done. Behaviours covered, one line each, and **behaviours not covered**, stated plainly. For bug fixes, the test that failed before the fix.

### 8. Review here
Three to five spots that need human judgment, ranked, each as `path:line` plus the question to answer. List the 🔴 files to read carefully. The appendix triages the rest: 🟡 skim, ⚪ mechanical (generated, renames, formatting).

## Optional HTML publishing

Default to the local Markdown report above. Only when the user explicitly asks
to upload or publish, read [S3 publishing](references/s3-publishing.md).
HTML can contain inline diagrams and embedded playback of explicitly approved
verification recordings. Use the publishing reference's asset-bundle procedure
for videos; capture real evidence with the project's verification workflow first.
Never substitute generated video for witnessed application verification.
Keep the local report even if publishing fails. Uploading is not permission to
post a GitHub comment, change bucket permissions, or publish unrelated files.

## Rules

- State assumptions and uncertainty plainly ("I assumed X because the spec didn't say").
- No praise ("robust", "clean", "well-structured").
- If you find a real problem while writing, put it at the top under **⚠️ Found while reporting** and don't paper over it.
