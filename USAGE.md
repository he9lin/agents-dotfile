# Using the skills

How and when to use the coding skills in `~/.agents`. Stages are defined in [WORKFLOW.md](WORKFLOW.md).

## Which flow am I in?

| Situation | Say | What runs |
|---|---|---|
| New feature, non-trivial | "Implement <feature> with feature-loop." | feature-loop: clarify + scope contract → functional-design plan → slices, test first (light review between slices) → safety skills → verify → implementation report → review passes by tier → deliver |
| Bug fix | "Bug: <symptom, error, how to reproduce>. Debug it systematically." | systematic-debugging (failing test first) → safety skills → verify-before-done → report unless trivial → review by tier |
| Trivial change (per feature-loop's risk-first tier table) | "Small change: <what>. Verify and do a quick review." | implement → applicable safety skills → verify-before-done → one quick review (scope and correctness); safety evidence in the review packet and final handoff |
| Touches the schema | (add to any flow) "Check migration safety." | migration-safety |
| Job, webhook, scheduled task, external call | "Check idempotency." | idempotency-check |
| Customer data, queries, exports, logging, AI calls | "Check tenancy and PII." | tenancy-pii-guard |
| User-visible or risky behaviour change | "Put it behind a flag." | flag-and-rollback |
| Pure domain logic | "Add property tests." | functional-design + reference/property-testing.md |
| Naming, glossary, a hard-to-reverse decision | "Let's pin down the terms." / "Record this decision." | domain-modeling |
| New repo, or first time in one | "Profile this project." | project-profile → docs/agents/PROJECT.md |
| After reviews, or a colleague caught something | "Learn from this review." | learn-from-review |

feature-loop applies the safety skills the change needs, and reviewers check for skipped ones. Outside feature-loop they rely on triggering, so say the phrase.

## Cross-model review launch route

Cross-model reviews always use **a dedicated new Rex pane + the provider's native CLI**.
Claude uses `claude`, OpenAI uses `codex`, and Gemini uses `gemini` (or verified Agy
for reviews). This applies regardless of the coordinator's harness.
Unset Rex environment variables require discovery with the `rex` skill, not a
fallback. If Rex or the native CLI/model/authentication is unavailable, stop and
ask; never silently use built-in subagents or hosted APIs such as Bedrock.
See AGENTS.md and requesting-code-review for verification and pane-safety details.
This does not change research, implementation, repair, or other non-review delegation.

## Skills

| Skill | Triggers on its own when | Say | Produces |
|---|---|---|---|
| scope-contract | non-trivial change; tempted to touch adjacent code | "Scope this." / "Check scope." | contract in the plan, diff check, FOLLOWUPS.md |
| project-profile | PROJECT.md out of date | "Profile this project." | docs/agents/PROJECT.md |
| feature-loop | feature implementation with a review loop | "Implement X with feature-loop." | the whole feature flow |
| functional-design | planning or reviewing domain code | "Apply functional design." | candidate domains, plan or findings |
| domain-modeling | terminology, CONTEXT.md, ADRs | "Pin down the terms." | CONTEXT.md, docs/adr/ |
| systematic-debugging | bug, failure, error | "Debug this systematically." | root cause, failing → passing test, fix |
| verify-before-done | before "done", review or report | "Verify." | pasted check output |
| migration-safety | new migration or schema change | "Check migration safety." | checklist for the report |
| flag-and-rollback | user-visible or risky change | "Put it behind a flag." | flag, rollback plan, cleanup follow-up |
| idempotency-check | jobs, webhooks, retries, external calls | "Check idempotency." | answers + run-twice test |
| tenancy-pii-guard | queries, endpoints, exports, logging over user data | "Check tenancy and PII." | checklist + cross-tenant test |
| implementation-report | after verifying, before the first review; explicit PR/feature/update/video-verification report upload | "Write the report." / "Upload this HTML verification report with diagrams and recordings to AWS." | docs/reports/…md, PR description; opt-in public HTML with approved video assets on S3 |
| requesting-code-review + review-design | review requests; feature-loop passes | "Review this." / "Two reviewers." | findings by severity, verdict |
| learn-from-review | after reviews; human caught a miss | "Learn from this." | project-local docs/agents/FINDINGS.md entries, proposed rule diffs; read-only reviews return proposals without writing |
| codebase-design | designing or reshaping a module's interface | "Use codebase-design." | interface options, deep-module vocabulary |
| improve-codebase-architecture | manual only | "/improve-codebase-architecture" | HTML report of deepening opportunities |
| show-me | manual only | "/show-me" | small visual explanation |
| ub-mode | meant for "/ub-mode", but can trigger on its own when writing code | "/ub-mode" | work → right → practice discipline. scope-contract wins on redesigns; your push rules win over its "push to the main line" |

### Optional report uploads

`implementation-report` works across projects. On an explicit upload request,
project hosting documentation overrides the user's shared
`~/.config/agent-reports/hosting.json` defaults (account, region, bucket, base_url;
never credentials). Shared uploads use a verified project slug as their top-level
folder, followed by `pr/`, `features/`, or `updates/`. Videos can be embedded in
the HTML report with explicitly approved companion assets. Local reports remain
the default; shared hosting configuration is not automatic publication consent.

## Review tiers (features and bug fixes)

Use [feature-loop's review-tier table](skills/feature-loop/SKILL.md#setup), first matching row wins: risk outranks size. It is authoritative for features, bug fixes and cleanup. Applicable safety checks are never skipped for size; Trivial changes put safety evidence in the review packet and final handoff rather than a separate report.

- Features with several slices also get a light review after each slice except the last.
- Big changes with several slices or a one-way decision get a plan review first.
- Big changes always get a second pass with the two reviewers' lenses swapped. Beyond that, only Critical/Important findings trigger another pass, and it covers less.
- When a slice has to be deployed before the next is safe, the loop ends there and the rest become follow-up PRs.
- Serious findings still appearing at the limit means: split the change.

## Session scripts

**New feature**
1. "Implement <one paragraph> with feature-loop." Answer its clarifying questions; check the scope contract.
2. Let it run. Step in when it asks for a decision.
3. Read the implementation report's "Review here" items and the 🔴 files.
4. "Learn from this review." Add anything your own or a colleague's review caught.

**Bug fix**
1. "Bug: <symptom, error, repro>. Debug it systematically."
2. Check the failing test reproduces the bug before the fix lands.
3. It verifies and reviews by the same tiers as features. If it stops at the fix, say "Verify and review this."

## When a skill doesn't trigger

1. Call it by name ("use scope-contract").
2. If it keeps not triggering, sharpen its `description` (it decides triggering).
3. Add the missed request to [docs/agents/TRIGGERS.md](docs/agents/TRIGGERS.md).

If a skill triggers when it shouldn't, narrow its description rather than telling the agent to ignore it.

## Keeping this current

When a skill is added, removed, renamed or its trigger changes, update this file and TRIGGERS.md in the same commit.
