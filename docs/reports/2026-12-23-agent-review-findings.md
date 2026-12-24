# Agent instruction review fixes

## Summary and scope contract

TASK: "go!" — implement the agreed RD-01–RD-08 dispositions from the review of `main...upgrade/agents`.
IN SCOPE: instruction consistency, cleanup ownership, read-only follow-ups, project-local learning, tier authority, migration reference corrections, installation status and narrowed review coverage.
OUT OF SCOPE: RD-09, unrelated skill changes, live migrations, installation into the global checkout, commits and pushes.
DONE WHEN: the scenarios below have coherent prescribed actions, static checks pass, and an independent reviewer has inspected the repair diff.

Base: `31be3ed3a784e82cb83de490b69525390f2afa0f` (`upgrade/agents`).
Implementation branch: `fix-agent-review-findings`, in an isolated native Git worktree.

## Changes and decisions

| Finding | Disposition and evidence |
|---|---|
| RD-01 | Cleanup follows the user's requested scope, including explicit project-wide cleanup; only task-owned out-of-scope edits may be reverted. Preserve pre-existing edits and ask about conflicts. `AGENTS.md:84–85`, `skills/scope-contract/SKILL.md:26–41`. |
| RD-02 | Read-only reviews return proposed follow-ups instead of writing files. `AGENTS.md:87`, `skills/review-design/SKILL.md:16`. |
| RD-03 | Findings are recorded in the active project's worktree; global skill changes require separate approval/worktree. `skills/learn-from-review/SKILL.md:12,27`. |
| RD-04 | The existing feature-loop tier table remains authoritative and unchanged. All tiers retain applicable safety checks; Trivial evidence goes into the review packet and final handoff. `AGENTS.md:95`, `WORKFLOW.md:19–21`, `skills/feature-loop/SKILL.md:23`. |
| RD-05 | Advisory migration locking and a guaranteed single manual runner are alternatives, not a forced workflow change. `skills/migration-safety/references/ecto.md:3–8`. |
| RD-06 | Failed index builds require inspection before proposing operator-executed recovery; never automatically drop an index or rerun the migration. `skills/migration-safety/references/postgres.md:14–17`. |
| RD-07 | Replace the obsolete append block with installed-status documentation, retaining the existing path for links. `docs/agents/AGENTS-additions.md:1–5`, `docs/agents/INVENTORY.md:9,35,45`. |
| RD-08 | Narrowed repair passes explicitly override the default full single-seat checklist. `skills/requesting-code-review/SKILL.md:34`. |

USAGE.md and TRIGGERS.md reflect the revised behavior; no skills were added or removed. Removing the duplicate tier table prevents a second classification source. All decisions are reversible text edits. No deviations from the agreed scope.

## Verification evidence

- Before edits: a fresh scenario tester identified the mixed-ownership cleanup, read-only write, global-checkout learning, Trivial safety-evidence, Ecto-locking, index-recovery, duplicate-installation and narrowed-pass conflicts. It resolved DROP COLUMN to Big through WORKFLOW's existing authority clause, while noting the incomplete AGENTS summary.
- Temporary text-guard command: `python3 <session-temp>/check-agent-review-findings.py <worktree>` — **0/9 before edits; 9/9 after**. These guards check wording, not agent behavior.
- `git diff --check` — passed.
- Ruby `YAML.safe_load` of changed skill frontmatter — **5 passed**; required name/description fields present, descriptions within 1,024 characters.
- Python relative-link check — **6 passed**.
- `git diff --name-only -- skills/implementation-report/SKILL.md` — empty; RD-09 untouched.
- Original checkout status still contains only its pre-existing untracked skill; all edits are in the isolated worktree.
- Post-edit fresh-context scenario test — **10/10 coherent prescribed actions; no unresolved contradictions**. Trivial safety evidence and narrowed single-seat coverage were resolved through their explicit exceptions.
- Independent review: Claude Opus 5.5 through native Claude Code, read-only Rex pane, completed successfully. F-01 (Important) identified the missing mandatory alternative to Ecto's default table lock; corrected at `skills/migration-safety/references/ecto.md:8`. Its targeted text guard failed before that correction and passed afterwards; all nine original guards, five frontmatters, six relative links and the whitespace check also passed again. F-02's report citation and wording were corrected above.
- Review dispositions: U-01 (feature-local cleanup ambiguity) is not a blocker: every changed line must trace to the request and the existing adjacent-refactoring prohibition remains (`AGENTS.md:10,83`). U-02 (explicit safety-evidence review at Trivial tier) is deferred: the agreed evidence is delivered, and its correctness can be checked without adding a full safety-review lens. Optional heading, catalog-access wording and cross-project learning aggregation suggestions were not adopted; they are not required by this repair scope.
- Final Ecto clarification and report corrections are post-review edits, not independently re-reviewed.

### Scenario coverage

1. Feature cleanup with pre-existing user edits and task-introduced unrelated changes.
2. Explicit project-wide cleanup.
3. Read-only review discovers an unrelated defect.
4. Learning from an application feature while the global instruction checkout is on main.
5. One-line destructive migration classified by risk rather than size.
6. Trivial retryable-job change still supplies safety evidence without a standalone report.
7. Concurrent Ecto index with advisory locking versus a guaranteed single manual runner.
8. Index name collision leaves an existing valid index untouched.
9. Already-installed AGENTS sections must not be appended again.
10. One-seat Normal repair pass uses narrowed coverage with the full feature scope available.

## Risks and review here

- Check cleanup scope against both the original Working style rules and the new Scope section (`AGENTS.md:10,83–89`).
- Check Trivial safety-evidence routing against safety skills that still request report sections (`WORKFLOW.md:21`).
- Check migration reference wording without interpreting it as authorization to run production commands (`skills/migration-safety/references/ecto.md:8`, `skills/migration-safety/references/postgres.md:17`).
- Check project-local findings and read-only exceptions (`skills/learn-from-review/SKILL.md:12,27`).

No application test suite, formatter, linter, typechecker or PROJECT.md is configured in this instruction repository. No live database, installation script or end-to-end deployment workflow was run. Scenario tests are interpretation checks, not proof against every model or pressure condition.

Functional-core/domain-type principles, tenancy, idempotency and schema migration execution are n/a: this change edits instructions only. No runtime flag or diagram is needed. Rollback is to discard only this task's uncommitted edits; the active global instruction checkout has not been changed.
