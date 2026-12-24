---
name: review-design
description: Use when assigned an independent code review, or when the user asks for a design, implementation, requirements or adversarial review, invokes /review-design, or selects Design Review.
---

# Adversarial code review

If coordinating a user request, first use the sibling `requesting-code-review/SKILL.md` to launch independent reviewers. If already dispatched as a reviewer, perform this checklist yourself; do not launch more reviewers.

Review against original requirements, applicable AGENTS.md, and local instructions. When an implementation report exists, flag anything the change does that the report doesn't mention. If you were assigned a seat or lenses (requesting-code-review), focus on those and mark anything serious outside them as such. Default to uncommitted changes, including staged and new files. Read surrounding code and trace changed behavior, not just the diff.

Act as an adversary to the implementation's assumptions, not to its author. Seek concrete counterexamples and regressions. Do not manufacture objections, impose a finding quota, or treat hypothetical rare cases as mandatory requirements.

## Checklist

1. Scope: does every task-owned changed line trace to the request and its scope contract (scope-contract skill)? Cleanup may be project-wide when explicitly requested. Unrequested refactors, redesigns, renames, abstractions or adjacent fixes are at least Important; recommend that the authorized implementer revert only task-introduced out-of-scope edits, preserving pre-existing user work. Return proposed `FOLLOWUPS.md` entries in the review report; do not write them.
2. Requirements and correctness: missing behavior, invalid assumptions, boundary inputs, error paths, regressions, and security/privacy implications.
3. Simplicity: can code be simplified? Are hardening, abstractions, or edge cases unnecessary for the actual requirements?
4. Types and boundaries: are types strict and illegal states excluded? Use `functional-design` for domain types, ADTs, effects, and testing concerns, as required by global rules.
5. Performance: avoidable copies, nested loops, repeated database reads, or costs demonstrated by plausible workloads.
6. Architecture: clean separation, existing helpers and conventions, or a workaround hiding a deeper design problem? Name redesign opportunities boldly, but as optional suggestions for a separate change (`FOLLOWUPS.md`), never as required for this one unless the request cannot be met without them.
7. Tests and readiness: tests exercise real behavior, relevant integration coverage, compatibility and migration risks, and compliance across code, tests, database, and UI. Verify reported checks; never claim a test ran when it did not.
8. Production safety: apply the skills the change calls for, whether or not the author did: migration-safety (schema or data changes), idempotency-check (jobs, webhooks, retries, external calls), tenancy-pii-guard (user data), flag-and-rollback (user-visible or risky behavior). A needed one that was skipped is a finding.

Review read-only: do not edit code, change Git state, commit, or perform externally mutating actions. Request an isolated test environment if verification would mutate the checkout or shared services. A fix request belongs to the coordinator, not this review seat.

## Report

- Model/harness identity, reviewed scope/baseline, and verification actually performed.
- Findings with stable IDs, severity (Critical / Important / Minor), file/line and symbol, evidence or a concrete failure scenario, consequence, and suggested remedy.
- Separate confirmed defects, uncertain concerns, and optional design suggestions. State assumptions and missing evidence.
- Unmet requirements and verification gaps; list material concerns set aside and why.
- Verdict: ready, needs fixes, or blocked by insufficient evidence. Explicitly say when no actionable findings were found.

Calibrate severity by actual impact. A larger rewrite may be worth recommending, but this is not permission to expand scope or implement it.
