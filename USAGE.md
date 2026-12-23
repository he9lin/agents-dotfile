# Using the skills

How and when to use the coding skills in `~/.agents`. Stages are defined in [WORKFLOW.md](WORKFLOW.md).

## Which flow am I in?

| Situation | Say | What runs |
|---|---|---|
| New feature, non-trivial | "Implement <feature> with feature-loop." | feature-loop: clarify + scope contract → functional-design plan → slices (light review each) → verify → implementation report → review passes by tier → deliver |
| Bug fix | "Bug: <symptom, error, how to reproduce>. Debug it systematically." | systematic-debugging (failing test first) → verify-before-done → report only if non-trivial |
| Small change (1–2 lines, rename, copy, deps) | "Small change: <what>. Just verify." | scope-contract rule → implement → verify-before-done → one quick review if wanted |
| Touches the schema | (add to any flow) "Check migration safety." | migration-safety |
| Job, webhook, scheduled task, external call | "Check idempotency." | idempotency-check |
| Customer data, queries, exports, logging, AI calls | "Check tenancy and PII." | tenancy-pii-guard |
| User-visible or risky behaviour change | "Put it behind a flag." | flag-and-rollback |
| Pure domain logic | "Add property tests." | functional-design + reference/property-testing.md |
| Naming, glossary, a hard-to-reverse decision | "Let's pin down the terms." / "Record this decision." | domain-modeling |
| New repo, or first time in one | "Profile this project." | project-profile → docs/agents/PROJECT.md |
| After reviews, or a colleague caught something | "Learn from this review." | learn-from-review |

Safety skills usually trigger on their own when the change matches. For the important stages (scope, verify, report, review), say the phrase anyway.

## Skills

| Skill | Triggers on its own when | Say | Produces |
|---|---|---|---|
| scope-contract | non-trivial change; tempted to touch adjacent code | "Scope this." / "Check scope." | contract in the plan, diff check, FOLLOWUPS.md |
| project-profile | PROJECT.md missing or stale | "Profile this project." | docs/agents/PROJECT.md |
| feature-loop | feature implementation with a review loop | "Implement X with feature-loop." | the whole feature flow |
| functional-design | planning or reviewing domain code | "Apply functional design." | candidate domains, plan or findings |
| domain-modeling | terminology, CONTEXT.md, ADRs | "Pin down the terms." | CONTEXT.md, docs/adr/ |
| systematic-debugging | bug, failure, error | "Debug this systematically." | root cause, failing → passing test, fix |
| verify-before-done | before "done", review or report | "Verify." | pasted check output |
| migration-safety | new migration or schema change | "Check migration safety." | checklist for the report |
| flag-and-rollback | user-visible or risky change | "Put it behind a flag." | flag, rollback plan, cleanup follow-up |
| idempotency-check | jobs, webhooks, retries, external calls | "Check idempotency." | answers + run-twice test |
| tenancy-pii-guard | queries, endpoints, exports, logging over user data | "Check tenancy and PII." | checklist + cross-tenant test |
| implementation-report | end of non-trivial work | "Write the report." | docs/reports/…md, PR description |
| requesting-code-review + review-design | review requests; feature-loop passes | "Review this." / "Two reviewers." | findings by severity, verdict |
| learn-from-review | after reviews; human caught a miss | "Learn from this." | FINDINGS.md entries, proposed rule diffs |
| improve-codebase-architecture | manual only | "/improve-codebase-architecture" | HTML report of deepening opportunities |
| show-me | manual only | "/show-me" | small visual explanation |
| ub-mode | manual only | "/ub-mode" | work → right → practice discipline (scope-contract wins on redesigns) |

## Review tiers (feature-loop)

| Tier | When | Review |
|---|---|---|
| Trivial | 1–2 lines, rename, formatting, deps, copy, tests only | one pass, one reviewer, scope + correctness, no report |
| Normal | most features and fixes | light review per slice; 2 passes (max 3), one reviewer each |
| Big or risky | schema, money, auth, tenancy, sensitive data, new integration, many slices | plan review first; light review per slice; 3 passes (max 4), two seats split by lens |

Only Critical/Important findings trigger another pass. Later passes narrow to prior findings, repair changes and the lenses that found problems. Hitting the cap with serious findings still appearing means: split the change.

## Session scripts

**New feature**
1. "Implement <one paragraph> with feature-loop." Answer its clarifying questions; check the scope contract.
2. Let it run. Step in when it asks for a decision.
3. Read the implementation report's "Review here" items and the 🔴 files.
4. "Learn from this review." Add anything your own or a colleague's review caught.

**Bug fix**
1. "Bug: <symptom, error, repro>. Debug it systematically."
2. Check the failing test reproduces the bug before the fix lands.
3. "Verify." Ask for a review if the fix touched more than a couple of lines.

## When a skill doesn't trigger

1. Call it by name ("use scope-contract").
2. If it keeps not triggering, sharpen its `description` (it decides triggering).
3. Add the missed request to [docs/agents/TRIGGERS.md](docs/agents/TRIGGERS.md).

If a skill triggers when it shouldn't, narrow its description rather than telling the agent to ignore it.

## Keeping this current

When a skill is added, removed, renamed or its trigger changes, update this file and TRIGGERS.md in the same commit.
