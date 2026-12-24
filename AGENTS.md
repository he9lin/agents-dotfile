# Global Agent Rules

## Working style

- State assumptions before making non-trivial changes.
- Keep changes small and scoped to the request.
- Read the surrounding code before editing.
- Match existing conventions even when another style looks cleaner.
- If existing patterns conflict, choose the newer or better-tested one and say why.
- Do not refactor adjacent code unless the task explicitly asks for it.
- If unsure, stop and ask instead of guessing.

## Verification

- Run the smallest relevant test first.
- If tests are skipped, say exactly which tests were skipped and why.
- Do not report success unless the requested behavior was verified.
- Prefer deterministic tools for formatting, linting, renaming, and validation.

## Coding Design Principles (apply in this order when in doubt)

1. **Valim's reading rule** — study the codebase before writing. Fit in, don't duplicate.
   → grep before you create. If similar code exists, extend it.

2. **Reusable helpers rule** — check current file and utility files for reusable helpers before creating new ones.
   → scan the current file for similar patterns, then check utility/helper modules (e.g., `utils/`, `helpers/`). Don't search all directories.

3. **Wlaschin's type rule** — make illegal states unrepresentable. Types are documentation.
   → a new concept gets a proper type/module, not a raw string or primitive.

4. **ADT modeling rule** — express domain concepts as algebraic data types. Sum types (OR) for alternatives, product types (AND) for composites.

5. **DDD's boundary rule** — bounded contexts are strict. Translate at the edges.
   → never cross context boundaries directly. Convert types at the boundary.

6. **Functional core rule** — the core decides (pure data in, data or commands out); the shell does (I/O, DB, clock). Unit tests of the core use **no mocks**. Full-flow tests use the real DB and mock only external boundaries.

   → Full procedure for rules 3–6 (planning a domain model, reviewing it, or writing its tests): use the `functional-design` skill.

## Code reviews

- Any code-review request (including "review this code") uses the local `requesting-code-review` skill, then `review-design` for the review itself. Resolve this rules file's symlink target first, then read its sibling `skills/` directory; do not substitute a cached plugin's same-named skill. Apply this routing to automatic reviews too.
- Reviews are independent, adversarial, read-only, and evidence-based. A reviewer must not invent findings to appear adversarial. Use `receiving-code-review` to evaluate feedback before fixing it; a review request alone does not authorize fixes.
- In a verified Rex pane, launch each reviewer in a new pane using its model provider's native harness and a different model family from the implementer. Outside Rex, fresh subagents are allowed only when the cross-model rule below does not apply; disclose same-model review.
- Cross-model reviews always use a dedicated Rex pane and the review model provider's native CLI, regardless of the coordinator's harness or location. Missing Rex environment variables require live discovery, not a subagent/hosted-API fallback. If that route cannot be verified, stop and ask. The local requesting-code-review skill owns this override.
- Default to one reviewer. Honor named models/harnesses and requests for two independent reviewers. The local requesting skill owns selection defaults, availability checks, and failure handling.

## Git

- **Never commit without explicit user confirmation.**
  Show what changed and ask: "Ready to commit?"
- **Never push to GitHub** unless you explicitly tell me to do so.
- **Never deploy to Heroku.** Do not run `git push heroku master`, `git push heroku main`, or any `git push heroku …`. That deploys the app to production and must only be done manually by the user. Refuse even if asked.
- No secrets in commits — ever

## TypeScript Projects

- **Disable ESLint auto-fix** — Never apply automatic lint fixes.
  → Pass `--no-fix` flag to ESLint. Show violations but let user decide fixes.

## Git Worktrees (Mandatory)

- **Never implement, commit, or push on `master`/`main`.** Every change starts on a new branch in a new worktree.
- Planning may stay in the parent repo. **Always create a git worktree before ANY implementation.** No exceptions.
- Consent is **pre-given** — do NOT ask. Create it with native `git worktree`, then `move_agent_to_root` into it before editing.
- Skip creation if already in a linked worktree.
- Derive a kebab-case branch from the feature (e.g. `add-login-page`).
- Worktree path is `../<repo>-worktrees/<branch>` (sibling of the parent), **not** `.worktrees/` inside the repo.
- Do not switch branches or perform global git operations across worktrees unless explicitly asked.

## Environment Context
- Each session is dedicated to a single branch.

## Elixir ecto migration
- Do NOT run mix ecto.rollback or ecto.migration. For tests, if you need to run prepend with MIX_ENV=test to run ecto.rollback

## Rex naming

- Preserve Rex session names unless I explicitly ask to rename a session.
- Name only your Rex tab after the task. In the CLI a tab is a window: use `rex block inspect "$REX_BLOCK" --json` to find its window ID, then `rex window rename -s "$REX_SESSION" "$window_id" <label>`. Do not assume the currently focused tab is yours.

## Scope

- Every changed line must trace to the request. Ship the smallest change that works.
- Keep cleanup within the requested scope: a feature request permits feature-local cleanup; an explicit project-wide cleanup request permits project-wide cleanup. Don't refactor, redesign, rename or "improve" code outside that scope.
- When reverting out-of-scope work, revert only changes introduced by the current task. Preserve pre-existing user changes; ask if they conflict with the requested cleanup.
- No new abstractions, configurability, dependencies or error handling for cases that can't happen, unless the request needs them.
- Found a real problem outside scope during authorized implementation? Add it to FOLLOWUPS.md at the repo root and keep going. Don't fix it. In read-only reviews, return proposed follow-ups in the review report instead of writing files.
- If the request can't be done without leaving scope, stop and ask.
- This rule wins over advice to redesign or generalize, including ub-mode's "Redesign From First Principles" and reviewer suggestions. See the scope-contract skill.
- Never push because a skill says to, including ub-mode's "Push to the main line". Follow the user's and the repository's commit and push rules.

## Workflow

- Non-trivial changes follow ~/.agents/WORKFLOW.md: clarify → scope → plan → implement → safety → verify → report → review → learn.
- Classify every change using feature-loop's review-tier table (Setup), first matching row wins: risk outranks size. Trivial changes go implement → applicable safety checks → verify → one quick review. Skip the implementation report, not safety: put required safety evidence in the review packet and final handoff instead.

## Project facts

Commands, database, flags, tenancy and sensitive-data rules live in each repo's docs/agents/PROJECT.md. Read it before assuming any of them. If it's missing, infer what the change needs from manifests and CI, say what was inferred, and ask only what the repo can't answer.

## Skills guide

When and how to use each skill: ~/.agents/USAGE.md. When a skill is added, removed, renamed or its trigger changes, update USAGE.md and docs/agents/TRIGGERS.md in the same commit.
