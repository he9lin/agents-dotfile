# Agents Folder Upgrade Plan

A step-by-step plan for upgrading a generic, reusable `.agents/` folder, one session per phase.

## Two layers: generic skills, project facts

`.agents/` must work in **any** project, so it never contains a project name, a domain term, a hostname, a database size or project-specific commands. Anything specific to one project lives in that project's repo:

| Layer | Where | Contains |
|---|---|---|
| Generic (reusable) | `.agents/` | Workflow, principles, skills, and stack references (e.g. `references/elixir-ecto.md`, `references/typescript.md`) |
| Project facts | each repo: `docs/agents/PROJECT.md` | Stack, build/test/lint commands, migration tool, database size and hosting, feature-flag mechanism, tenancy model (what a "tenant" is and how queries are scoped), sensitive-data classes, deploy and rollback |
| Domain language | each repo: `CONTEXT.md` | Glossary of the project's domain terms |

The rule for every skill: **read `docs/agents/PROJECT.md` and `CONTEXT.md` for specifics. If they're missing, ask, or offer to create them.** Stack-specific advice goes in a skill's `references/<stack>.md`, chosen based on the stack listed in PROJECT.md.

Test for genericity: copy `.agents/` into an unrelated project (say, a Python API). Nothing in it should be wrong there; at most some references go unused.

## Folder model

`.agents/` is the single source of truth and is agent-agnostic. Each agent reads it through a symlink, for example `.claude -> .agents`. Rules that follow from this:

- Write everything into `.agents/`, never into an agent-specific folder.
- The top-level instruction file is `.agents/AGENTS.md`. Agent-specific entry files (e.g. `CLAUDE.md`) are symlinks to it, or one-line pointers to it.
- Skills live in `.agents/skills/<name>/SKILL.md`, using the open Agent Skills format: YAML frontmatter with `name` and `description`, plus an optional `references/` folder. Claude Code, Codex, Cursor and others read this format.
- No vendor-specific features (Claude-only hooks, slash-command syntax, plugin manifests) inside skills. If one is truly needed, keep it in a clearly named adapter file outside `skills/`.
- Docs the skills produce (specs, ADRs, reports, findings) live in the project repo under `docs/`, not inside `.agents/`.

## Using third-party skills

The general-practice skills (grill, TDD, debugging, plan writing) can come from Matt Pocock's skills or Superpowers instead of being written from scratch. Pick **one** set as your base, because the two overlap.

- Install as plain files, not through an agent's plugin system, so they end up in `.agents/skills/` and every agent sees them. For example: `npx skills@latest add mattpocock/skills`. If the installer writes somewhere else, move the skills into `.agents/skills/`.
- Treat installed skills as vendored: don't edit them. Put your additions in a separate companion skill, so pulling updates never overwrites your changes.
- When you reach a step in this plan whose skill you installed, replace its prompt with: *"I installed X at .agents/skills/X. Read it, compare it with my principles skills, and put only what's missing into a small companion skill. Don't edit X."*

## How to use this plan

- Work on **one branch** for the whole upgrade: `git checkout -b upgrade/agents`. Open a PR to `main` at the end.
- Run **one phase per agent session** (any coding agent). Fresh sessions keep the agent from drifting; the plan file and git history carry the context.
- Paste the **Prompt** block for a step into the session. Check the **Done when** list before moving on.
- Make **one commit per phase**, with a message starting with the phase, e.g. `Phase 1: scope contract, project profile`. The agent finds where to resume with `git log --oneline`. Don't commit in the middle of a phase.
- Optional: at the end of each phase, review the uncommitted diff with `requesting-code-review` before committing.
- Paste this preamble at the start of each session:

```
You are helping me upgrade my agent instructions folder at .agents/ (agent-agnostic;
.claude and other agent folders are symlinks to it). Rules for this session:
- Write only inside .agents/ (and docs/ for generated docs). Never write into a symlinked
  agent folder path or create agent-specific copies.
- Keep skills in the open Agent Skills format: .agents/skills/<name>/SKILL.md with
  name + description frontmatter. No vendor-specific features inside skills.
- Do not edit vendored third-party skills; add companion skills instead.
- Do not delete or rewrite existing skills unless the step says so. Prefer small edits.
- Keep my existing principles intact: functional domain design, trust the domain,
  guard the edges, functional core / effects on the edge.
- Each SKILL.md has YAML frontmatter (name, description) and stays under ~200 lines.
  Put long examples in a references/ subfolder next to it.
- The description field decides when a skill triggers: say WHEN to use it, concretely.
- Work through the steps of the current phase in order. After each step, check its "Done when"
  and tell me the result in one line. Don't commit between steps.
- Stop and ask only when a step needs my decision.
- At the end of the phase, show me the full diff and a summary, then make ONE commit
  "Phase N: <short summary>" after I approve. Then stop.
```

---

## Adjustments for your existing `~/.agents` (reviewed 2026-12-22)

Your folder already covers a lot of this plan. **Extend existing skills instead of creating parallel ones.** Where a step below says "Create skill X", follow this table instead.

### What you already have

| Existing skill | Covers plan step(s) | Action |
|---|---|---|
| `functional-design` (+ references) | Your principles (functional core, effects at the edge, real-world data as ADTs, no-mock core tests) | Keep. It's strong. Only add pointers (see below). |
| `domain-modeling` (CONTEXT.md, CONTEXT-MAP.md, ADR format) | 1.2A glossary, 1.3 ADRs | **Skip 1.2A and 1.3.** Already done, and better. |
| `codebase-design`, `improve-codebase-architecture` | Deep modules, architecture review (manual) | Keep as is. Not part of the per-change flow. |
| `feature-loop` | 0.2 workflow spine, parts of 1.4 planning, 4.2 review rounds (1–3 passes, default 2, early stop, dispositions, final-repair-not-re-reviewed) | **Make this the spine.** Extend it (scope contract, tiers, report, per-commit review) instead of creating `multi-lens-review`. |
| `requesting-code-review` + `review-design` | 4.2 cross-family independent review, adversarial checklist | **Extend**, don't replace: add the lens assignment, a Scope checklist item and shrinking later rounds. |
| `ub-mode` (vendored from unclebob/ub-mode) | TDD and "smallest edit" (parts of 2.1) | Keep, but **see the conflict below**. |
| `show-me`, `archify` | Diagrams (manual / rendering) | **Reuse** them in the implementation report (4.1) instead of inventing a diagram method. |
| `socratic-tutor`, `convert-documents-to-markdown`, `find-skills`, `rex`, `migrate-oxlint-config` | Not part of the coding flow | Leave alone. |

### Issues found

1. **`ub-mode` conflicts with "deploy as small as possible".** Its "Redesign From First Principles" section says not to bolt a new requirement onto the old design, but to work out what you would have built from the start. That is close to an instruction to do exactly the scope widening you want to stop (the gift card ID → scheduler redesign case). `review-design` item 5 ("Be bold about redesign opportunities") pushes the same way, though it does separate suggestions from defects. Resolve this in Step 1.5: the scope contract wins, and redesign ideas go to `FOLLOWUPS.md` unless the request can't be met without one. Don't edit the vendored `ub-mode`. State the precedence in `AGENTS.md`.
2. **`.skill-lock.json` doesn't match the folder.** It lists about 45 `backnotprop/pstack` skills (e.g. `tdd`, `blast-radius`, `principle-make-operations-idempotent`, `principle-prove-it-works`, `principle-sequence-verifiable-units`, `reflect`) and `stablyai/orca`'s `orchestration`, but none of these are in `skills/`. Either they were removed (clean the lock, e.g. `npx skills remove`), or they're installed somewhere else and still loading. Check in Phase 0; overlapping copies would compete with your skills.
3. **`.gitignore` treats vendored skills inconsistently.** `archify` and `find-skills` are gitignored as upstream installs, but `ub-mode`, `show-me` and `migrate-oxlint-config` (also upstream) are tracked. Pick one rule.
4. **`AGENTS.md` couldn't be read in this review** (permission error from the shared folder). Phase 0 still needs to check it for overlap with the skills.
5. **Not project-specific, but tool-specific:** `feature-loop` and `requesting-code-review` contain your model preferences (Grok 4.7 in Cursor, Sol, Opus, Astra) and Rex/Herdr routing. That's fine for a personal global folder and doesn't break "works on any project". If teammates ever use it, consider moving the model/harness preferences into one `references/models.md` that both skills read.

### Step-by-step changes

| Plan step | Change |
|---|---|
| 0.1 Inventory | Mostly done above. Still run it to cover `AGENTS.md`, the lock file mismatch, and anything loaded from `~/.claude/skills`, `~/.codex`, `~/.cursor`, `~/.gemini`. |
| 0.2 Workflow | `feature-loop` is the spine. WORKFLOW.md maps the stages onto feature-loop's steps plus new skills. Note: `setup.sh` already links `AGENTS.md` into opencode, Claude, Cursor and Gemini, so skip the symlink part. |
| 1.1 Grill/spec | Optional. feature-loop step 1 already states assumptions and asks about ambiguities, and domain-modeling stress-tests scenarios. Add only if features still start fuzzy. |
| 1.2A Domain glossary | **Skip** (domain-modeling). |
| 1.2B Project profile | **Do.** Nothing covers `docs/agents/PROJECT.md` yet. feature-loop's "verification commands" should come from it. |
| 1.3 ADR | **Skip** (domain-modeling). |
| 1.4 Slice planner | Fold into feature-loop's "Plan and implement" step 2 rather than a new skill: after functional-design Planning Mode, split into vertical slices, one commit each. |
| 1.5 Scope contract | **Do, high priority.** New `scope-contract` skill + always-on rule in AGENTS.md. Also: feature-loop step 1 writes the contract; review-design gets a "Scope" checklist item (anything not required by the contract is at least Important); fix the ub-mode precedence (issue 1). |
| 2.1 Bug fix test first | Partly covered by ub-mode's TDD. Add a short bug-fix rule (reproduce with a failing test, show it failing) to AGENTS.md or a small skill. |
| 2.2 Property tests | Do as a reference in `functional-design/reference/` rather than a new skill, since it targets the functional core. |
| 2.3 Systematic debugging | Do (nothing covers it). |
| 2.4 Verify before done | feature-loop already refuses to label unverified work verified. Make it a standalone small skill so it also applies outside feature-loop, reading commands from PROJECT.md. |
| 3.x Shipping safety | **Do all** (nothing covers migrations, flags, idempotency or tenancy/PII). |
| 4.1 Implementation report | **Do.** feature-loop's "Deliver" step produces the report. Use show-me's views and archify (or Mermaid) for diagrams. |
| 4.2 Multi-lens review | **Extend instead of create:** lenses + tiers + per-commit light review go into requesting-code-review/review-design; shrinking later rounds and the 3/4 caps go into feature-loop's "Resolve and repeat" (it already has a 1–3 limit and early stop). |
| 4.3 Learn loop | Do. Feed findings from feature-loop's dispositions and your colleague's reviews into FINDINGS.md. |
| 5.x, 6.x | Unchanged. |

---

## Phase 0: Inventory (do this first)

### Step 0.1: Map what exists

**Prompt**
```
Inventory my .agents/ folder. Also check: which agent folders are symlinks to it
(ls -la .claude .codex .cursor etc.), any agent-specific instruction files that are NOT
symlinked (CLAUDE.md, AGENT.md, .cursorrules, copilot-instructions.md), and any skills
installed elsewhere (e.g. ~/.claude/skills, agent plugin folders) that duplicate .agents/.
Make a table with: skill name, path, source (mine / vendored from X), one-line purpose,
when it triggers (from description), line count, and overlaps with other skills. Then list:
1. Skills with vague descriptions that may never trigger or trigger too often
2. Duplicated rules across skills or across instruction files
3. Rules that contradict each other
4. Vendor-specific features inside skills that other agents can't use
Write the result to docs/agents/INVENTORY.md. Change nothing else.
```

**Done when**
- INVENTORY.md lists every skill and instruction file, and every symlink
- You've read the duplicates and contradictions list and decided what to do with each

### Step 0.2: Establish the workflow spine

**Prompt**
```
Create docs/agents/WORKFLOW.md describing the lifecycle every non-trivial change follows,
and which skill handles each stage:
1. Clarify (grill / spec)
2. Plan (vertical slices)
3. Implement (TDD, principles skills)
4. Verify (evidence, not claims)
5. Report (implementation report)
6. Review (multi-model, multi-lens)
7. Learn (turn repeated findings into skill rules)
Also define "trivial change" (1-2 lines, renames, formatting, deps, copy) that skips stages 1, 2, 5.
Map my existing skills onto the stages; mark missing stages as TODO with the phase
number from this plan. Put WORKFLOW.md at .agents/WORKFLOW.md.
Consolidate the top-level instructions into .agents/AGENTS.md, with a short pointer to
WORKFLOW.md. Make agent-specific entry files (CLAUDE.md etc.) symlinks to AGENTS.md;
show me the symlink commands rather than running them.
```

**Done when**
- Every stage has a skill or a TODO
- There is one AGENTS.md, and it points to WORKFLOW.md in no more than 3 lines
- Every agent you use reads the same instructions (open a session in each and ask it what workflow it follows)

---

## Phase 1: Before coding

### Step 1.1: Grill / spec skill

**Prompt**
```
Create skill `grill-spec`. Trigger: before implementing any non-trivial feature or
when a request is ambiguous. Behavior:
- Interview me ONE question at a time, most important first, until edge cases,
  failure modes, tenancy (as defined in docs/agents/PROJECT.md), and data impact are clear.
- Max ~10 questions; stop early if clear.
- Output docs/specs/YYYY-MM-DD-<slug>.md with: goal, non-goals, domain rules/invariants,
  edge cases, acceptance criteria (as testable statements), open questions.
- Use domain terms from CONTEXT.md; propose additions if new terms appear.
```

**Done when**: you try it on a real upcoming feature and it asks questions you hadn't considered.

### Step 1.2: Domain glossary (CONTEXT.md)

**Prompt**
```
Two parts. Keep part A generic; part B is per project.

A) Create skill `domain-glossary` in .agents/skills/. Trigger: a project has no CONTEXT.md,
   or a change introduces a new domain concept. It builds or updates CONTEXT.md at the repo
   root: for each term, definition, the module/type that owns it, invariants, and synonyms
   to AVOID. It pulls terms from the codebase (schemas, types, modules) and asks about
   ambiguous ones. Update my principles skills to say: "Use CONTEXT.md terms in names;
   never invent synonyms." No project-specific terms inside .agents/.

B) Create skill `project-profile` in .agents/skills/. Trigger: docs/agents/PROJECT.md is
   missing or out of date. It inspects the repo and interviews me to fill in: stack and
   versions, build/test/lint/typecheck commands, migration tool, database size and hosting,
   feature-flag mechanism, tenancy model (what a tenant is, how queries are scoped),
   sensitive-data classes, deploy and rollback. Use a template in its references/.
   Then run both skills in each of my projects.
```

**Done when**: the terms match how you actually talk about the domain, and ambiguous ones are resolved.

### Step 1.3: ADR skill

**Prompt**
```
Create skill `write-adr`. Trigger: when a decision is hard to reverse (schema, boundaries,
external integration, library choice) or when I say "record this decision".
Output docs/adr/NNNN-<slug>.md: context, decision, alternatives rejected (with why),
consequences, reversibility. Keep under 40 lines. Also make the planning and report
skills check docs/adr/ before proposing something that contradicts an existing ADR.
```

### Step 1.4: Vertical-slice planner

**Prompt**
```
Create skill `slice-plan`. Trigger: after a spec exists, before coding.
Break the spec into vertical slices. Each slice is end-to-end, mergeable on its own,
ideally behind a feature flag, and < ~300 changed lines.
For each slice: goal, acceptance criteria (from the spec), files likely touched,
tests to write first, migration (if any), risk level.
Output into the spec file under "## Plan". Flag slices that need an ADR.
```

### Step 1.5: Surgical changes and scope contract (core rule)

Agents often widen the scope on their own, e.g. asked to add a tracking ID to an entity, they redesign an adjacent subsystem "to prevent future issues". Deploy as small as possible: anything not required by the request goes in a separate PR.

Optional base: install forrestchang/andrej-karpathy-skills (its "Surgical Changes" and "Simplicity First" principles) and add the rest below as a companion skill.

**Prompt**
```
Create skill `scope-contract` and add a short always-on rule to .agents/AGENTS.md.

Always-on rule (AGENTS.md, max ~6 lines):
- Every changed line must trace to the request. Smallest change that works.
- Don't refactor, redesign, rename or "improve" adjacent code, even if it looks wrong.
- No new abstractions, configurability, dependencies or error handling for cases
  that can't happen, unless the request needs them.
- Spotted a real problem outside scope? Write it to docs/agents/FOLLOWUPS.md
  (one line: what, where, why it matters, suggested separate PR). Don't fix it.
- If the request can't be done without going outside scope, stop and ask.

Skill `scope-contract` (trigger: before implementing any non-trivial change):
1. Write a scope contract at the top of the plan/spec:
   TASK (my request, verbatim), IN SCOPE (behaviour + files/modules expected to change),
   OUT OF SCOPE (adjacent things deliberately left alone), DONE WHEN (testable).
2. After implementing, compare the diff against IN SCOPE: list every file/hunk outside
   it and either revert it, or justify why the task can't work without it.
3. Move any revert-worthy idea into FOLLOWUPS.md.
Keep it generic: no project-specific examples inside .agents/.
```

**Done when**
- Re-run a past case where the agent over-reached (e.g. the "add an ID" task) and the diff stays in scope, with the extra idea landing in FOLLOWUPS.md instead
- The implementation report (Step 4.1) has a **Scope** section: the contract, files outside scope (should be none, or justified), and new FOLLOWUPS entries

---

## Phase 2: Proving it works

### Step 2.1: Failing test first (bug fixes)

**Prompt**
```
Create skill `bugfix-test-first`. Trigger: any bug fix.
Rules: 1) Write a test that reproduces the bug. 2) Run it and SHOW it failing.
3) Fix. 4) Show it passing plus the full related test file passing.
If the bug can't be reproduced in a test, stop and explain why before fixing.
Also add a short rule to my TDD/principles skill that points here.
```

### Step 2.2: Property-based tests for the core

**Prompt**
```
Create skill `property-tests`. Trigger: when adding or changing pure domain functions
(the functional core), especially parsers, calculations, and state transitions.
Pick the library from the stack in docs/agents/PROJECT.md. Put per-stack guidance in
references/ (e.g. elixir-streamdata.md, typescript-fast-check.md, python-hypothesis.md).
Include: how to build generators for domain types, common properties
(round-trip, invariants preserved, idempotence, ordering independence),
and how to shrink and debug failures. Keep example-based tests for documented cases.
```

### Step 2.3: Systematic debugging

**Prompt**
```
Create skill `systematic-debugging`. Trigger: test failure, production error, unexpected behavior.
Loop: observe (exact error, logs) → form hypotheses ranked by likelihood → gather evidence
to rule each in/out → fix only after root cause is confirmed.
Forbidden: guess-and-patch, changing multiple things at once, silencing errors.
After 3 failed hypotheses, stop and summarize what's known for me.
```

### Step 2.4: Verification before done

**Prompt**
```
Create skill `verify-before-done`. Trigger: before saying any task is complete.
Must run and paste real output of the format, compile/typecheck, lint and test commands
listed in docs/agents/PROJECT.md (relevant tests first, full suite if fast).
Never hard-code commands in the skill; if PROJECT.md lacks them, ask and offer to add them.
Never claim success without output.
If something can't be run, say so explicitly.
```

**Done when**: in a test session, the agent refuses to say "done" without pasting output.

---

## Phase 3: Shipping safely

### Step 3.1: Migration safety

**Prompt**
```
Create skill `migration-safety`. Trigger: any new database migration.
The SKILL.md holds database-agnostic rules; per-tool details go in references/
(e.g. ecto-postgres.md, prisma-postgres.md, django.md), chosen from docs/agents/PROJECT.md.
How careful to be depends on the database size and hosting listed in PROJECT.md.
Generic rules:
- Build indexes without locking writes (e.g. CONCURRENTLY on Postgres)
- Add constraints in two steps (add without checking existing rows, then validate)
- Never backfill data in the same migration as the schema change; backfill in batches
- No column renames/type changes in one step: expand → migrate → contract
- Every migration states: reversible? lock risk? estimated rows affected?
Add a checklist the agent fills in and pastes into the implementation report.
```

### Step 3.2: Feature flags and rollback

**Prompt**
```
Create skill `flag-and-rollback`. Trigger: new user-visible feature or risky behavior change.
Use the flag mechanism named in docs/agents/PROJECT.md; if none, ask me and propose
an option that suits the stack.
Rules: new behavior behind a flag, default off; flag checked at the edge, not deep in the core;
a one-line rollback plan in the PR; a TODO to remove the flag after rollout.
```

### Step 3.3: Idempotency at the edges

**Prompt**
```
Create skill `idempotency-check`. Trigger: new/changed background job, webhook handler,
external API call, or anything retried.
Checklist: what happens if it runs twice? concurrently? partially fails midway?
Patterns: unique jobs, idempotency keys, upserts, state-transition guards,
"already processed" checks. Require a test that runs the operation twice.
```

### Step 3.4: Tenancy and PII guard

**Prompt**
```
Create skill `tenancy-pii-guard`. Trigger: new queries, endpoints, exports, or anything
touching user/customer data. Read the tenancy model and sensitive-data classes from
docs/agents/PROJECT.md (if the project isn't multi-tenant, skip the tenancy checks).
Checks: every query scoped to the right tenant;
no cross-tenant joins without explicit reason; PII never logged or sent to third parties/AI;
exports and admin actions audit-logged. Require a test proving another tenant can't access the data.
```

---

## Phase 4: Review

### Step 4.1: Implementation report

**Prompt**
```
Create skill `implementation-report` from the draft I'll paste below. Adjust paths and
commands to this repo. Trigger after implementation + verification, non-trivial changes only.
[PASTE the implementation-report SKILL.md from my chat]
Make it generic before saving: replace project-specific terms (Oban, store/chain,
appointments/campaigns/payments, specific commands) with "background jobs",
"the tenancy model in docs/agents/PROJECT.md", and "the commands in PROJECT.md".
Add a "Scope" section right after the summary: the scope contract, any files/hunks
outside it (with justification), and new FOLLOWUPS.md entries.
```

**Done when**: on a real feature PR, the report's "Review here" list takes you to the parts you'd actually want to check, and the diagrams render on GitHub.

### Step 4.2: Multi-lens, multi-round review

Why one review isn't enough: each run samples differently, attention thins out on large diffs, and same-prompt reviewers share blind spots. The fix is smaller diffs, distinct lenses, fresh context, and rounds that repeat until they stop finding things, not a fixed count.

**Prompt**
```
Refactor my multi-model review setup into skill `multi-lens-review`.

Lenses (each reviewer gets ONE, in a fresh context, ideally a different model per lens):
1. Scope: anything not required by the scope contract is a blocker
2. Domain correctness: invariants, CONTEXT.md terms, principles skills
3. Edge cases & failure modes: nulls, concurrency, retries, time zones, partial failure,
   rollback; "what happens when this runs twice / halfway / out of order?"
4. Security & data: tenancy (per PROJECT.md), PII, auth, injection, secrets
5. Simplicity: unnecessary abstraction, dead code, could this be smaller?
6. Integration (PR level only): how slices/commits interact; cross-cutting issues no
   single commit shows; behaviour across module boundaries
Each reviewer gets: the scope contract/spec, the implementation report, and the diff.
Each must flag anything the code does that the report doesn't mention.
Output: findings with severity (blocker / should-fix / nit), file:line, concrete fix.
Merge duplicates across reviewers; mark findings 2+ reviewers agree on.

Tiers (choose from the change; I can override):
- Trivial (1–2 lines): one quick review, scope + correctness. No rounds.
- Normal: per-commit light review (scope + correctness) as commits land, then one PR
  review with lenses 1–5, repeated in rounds until clean.
- Big or risky (schema, money, auth, tenancy, new integration, many slices):
  review the PLAN first (domain + simplicity + edge cases); per-commit light review;
  PR review with all 6 lenses, in rounds until clean; then a human reads the 🔴 items
  in the implementation report.

Rounds:
- A round = all lenses for that tier, each in a fresh context, after fixing the previous
  round's blockers and should-fixes. Rotate models between lenses across rounds.
- Stop when a round finds no new blocker or should-fix ("converged").
- Nits never trigger another round; list them once and move on.
- Later rounds shrink: re-run only the lenses that found blockers/should-fixes last round,
  only on the hunks changed by the fixes (plus their direct callers). Round 1 is the only
  full sweep.
- A finding that repeats a rejected one (same issue, I already said "won't fix") is not new.
- Hard cap: 3 rounds for normal, 4 for big. If still finding serious issues at the cap,
  don't keep reviewing: report that the change is probably too big or the design is
  unsettled, and propose how to split it.
- Log every round's findings so learn-from-review can see what each lens catches.
```

**Done when**
- On a real big PR, the rounds converge within the cap, and your colleague's review afterwards finds fewer serious issues than before
- Findings your colleague still catches get fed into learn-from-review (Step 4.3) as a new lens rule or checklist item, so the agents learn what humans catch that they don't

### Step 4.3: Learn loop (findings → skill rules)

**Prompt**
```
Create skill `learn-from-review`. Trigger: after a review round, or when I say "learn from this".
Append findings to docs/agents/FINDINGS.md (date, category, one-line summary, file).
If a category appears 2+ times, propose a concrete rule for the relevant skill
(show the diff; don't apply it without my OK). Also flag rules that are never triggered or
are always ignored, as candidates for removal.
```

---

## Phase 5: Tighten and test the folder

### Step 5.1: Trigger tuning

**Prompt**
```
For every skill, write 3 example requests that SHOULD trigger it and 2 that should NOT.
Check each description against them and rewrite descriptions that are vague or overlap.
Save the examples in docs/agents/TRIGGERS.md.
```

### Step 5.2: Dry run on a real feature

**Prompt**
```
Walk through WORKFLOW.md end to end on [small real feature]. At each stage, note:
which skill triggered, anything that didn't trigger but should have, wasted steps,
and contradictions. Report the friction points; don't fix yet.
```

Fix the friction points in a follow-up session, then repeat the dry run once on a bug fix.

### Step 5.3: Slim down

**Prompt**
```
Review .agents/AGENTS.md and all skills for length. Anything loaded every session
(AGENTS.md) should be < ~100 lines: move details into skills or references/.
Remove rules duplicated across files, keeping one source of truth with pointers.
Confirm there are no agent-specific copies left outside .agents/.
```

### Step 5.4: Genericity audit

**Prompt**
```
Audit .agents/ for anything specific to one project: project or company names,
domain terms, hostnames, database sizes, hard-coded commands, library choices that
aren't inside a references/<stack>.md file. Move each to the project's
docs/agents/PROJECT.md or CONTEXT.md, or into a stack reference, and replace it with
"read from PROJECT.md". Then simulate using the skills in a project with a different
stack (e.g. a Python API) and list anything that would be wrong there.
```

---

## Phase 6: Usage guide (after the upgrade)

### Step 6.1: Write the usage guide

**Prompt**
```
Create .agents/USAGE.md, a guide for humans on how and when to use the skills.
Build it from the ACTUAL skills in .agents/skills/ (read every SKILL.md); use the
draft cheat sheet in the appendix of my plan as a starting point, and correct it
where the real skills differ. Include:
1. "Which flow am I in?": a decision guide by situation (new feature, bug fix,
   small change, migration, integration/webhook, refactor, production incident)
2. Per skill: what triggers it automatically, the phrase to invoke it by hand,
   what it produces and where, and when to skip it
3. Typical session scripts: the exact messages I send, in order, for a new
   feature and for a bug fix
4. A "skill didn't trigger" troubleshooting section: invoke by name, then fix
   the description, then add an example to docs/agents/TRIGGERS.md
Keep it to ~2 pages. Add a one-line pointer to USAGE.md in AGENTS.md.
```

**Done when**
- A teammate can follow USAGE.md for a new feature without asking you anything
- Every skill in `.agents/skills/` appears in it, and nothing in it refers to a skill that doesn't exist

### Step 6.2: Keep it current

**Prompt**
```
Add a rule to AGENTS.md: whenever a skill is added, removed, renamed or its trigger
changes, update .agents/USAGE.md and docs/agents/TRIGGERS.md in the same commit.
```

---

## Appendix: Draft trigger cheat sheet

Starting point for USAGE.md. Step 6.1 corrects it against the real skills.

### Which flow am I in?

| Situation | Flow |
|---|---|
| New feature, non-trivial | grill-spec → slice-plan + scope-contract → (write-adr if needed) → implement slice by slice, light review per commit → verify-before-done → implementation-report → multi-lens-review in rounds until clean → learn-from-review |
| Bug fix | systematic-debugging → bugfix-test-first → verify-before-done → report only if non-trivial |
| Small change (1–2 lines, rename, copy, deps) | implement → verify-before-done. Nothing else |
| Touches the schema | add migration-safety to whichever flow you're in |
| Job, webhook, external API, retries | add idempotency-check |
| Customer data, queries, exports, endpoints | add tenancy-pii-guard |
| User-visible or risky behavior change | add flag-and-rollback |
| Pure domain logic changed | add property-tests |
| Production incident | systematic-debugging first; fix with bugfix-test-first; then write-adr or learn-from-review if it exposed a gap |

### Per skill

| Skill | Triggers automatically when | Invoke by hand | Produces |
|---|---|---|---|
| grill-spec | non-trivial feature, ambiguous request | "grill me on this" | docs/specs/…md |
| slice-plan | a spec exists, before coding | "plan this in slices" | Plan section in the spec |
| scope-contract | before any non-trivial change; diff check after | "scope this" / "check scope" | contract + out-of-scope list + FOLLOWUPS.md |
| write-adr | hard-to-reverse decision | "record this decision" | docs/adr/NNNN-…md |
| principles skills | any code change | (always on) | code that follows them |
| bugfix-test-first | any bug fix | "test first" | failing → passing test |
| property-tests | pure domain function added/changed | "add property tests" | property tests in the project's library |
| domain-glossary | no CONTEXT.md, or new domain concept | "update the glossary" | CONTEXT.md |
| project-profile | no PROJECT.md, or it's stale | "profile this project" | docs/agents/PROJECT.md |
| systematic-debugging | failure, error, unexpected behavior | "debug this systematically" | root cause + evidence |
| verify-before-done | before claiming done | "verify" | pasted check output |
| migration-safety | new migration | "check migration safety" | safety checklist |
| flag-and-rollback | user-visible / risky change | "put this behind a flag" | flag + rollback note |
| idempotency-check | jobs, webhooks, retries | "check idempotency" | checklist + run-twice test |
| tenancy-pii-guard | customer data, queries, exports | "check tenancy" | checklist + cross-tenant test |
| implementation-report | after verify, non-trivial change | "write the report" | docs/reports/…md + PR description |
| multi-lens-review | each commit (light), PR ready (rounds), large plan | "review this commit" / "review this PR until clean" | findings by severity, per round |
| learn-from-review | after a review round | "learn from this" | FINDINGS.md + proposed rule diffs |

### Session scripts

**New feature**
1. "New feature: [one paragraph]. Grill me first."
2. Answer the questions. Then: "Plan it in slices."
3. "Implement slice 1, then review this commit." (repeat per slice)
4. "Verify and write the report."
5. Open the PR, then: "Review this PR until clean." (lenses in rounds, capped)
6. After fixes: "Learn from this review."

**Bug fix**
1. "Bug: [symptom, error, how to reproduce]. Debug systematically."
2. "Write the failing test, then fix."
3. "Verify." Ask for the report only if the fix touched more than a couple of lines.

### Rules of thumb
- Auto-triggering is a convenience, not a guarantee. For important stages (grill, verify, report), say the phrase.
- If you skipped a stage on purpose, say so ("small change, skip the report") so the agent doesn't add it.
- If a skill keeps triggering when it shouldn't, narrow its description instead of telling the agent to ignore it.

---

## Suggested order if time is short

1. Phase 0 (inventory + workflow), including the lock-file cleanup
2. Step 1.5 surgical changes / scope contract, including the ub-mode precedence fix
3. Step 2.1 failing test first
3. Step 3.1 migration safety
4. Step 4.1 implementation report
5. Step 4.2 multi-lens review
6. Everything else as features come up
