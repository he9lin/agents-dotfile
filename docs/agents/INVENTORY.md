# Agents folder inventory

Skills that existed before the upgrade (docs/upgrade-plan.md), with their line counts at that time. The upgrade added scope-contract, project-profile, systematic-debugging, verify-before-done, migration-safety, flag-and-rollback, idempotency-check, tenancy-pii-guard, implementation-report and learn-from-review. USAGE.md is the current list of coding skills.

## Instruction files

| File | Status |
|---|---|
| `AGENTS.md` | Canonical global rules. Linked by `setup.sh` into `~/.config/opencode/AGENTS.md`, `~/.claude/CLAUDE.md` and a Cursor rule; by `setup-gemini.sh` into `~/.gemini/`. The Scope, Workflow, Project facts and Skills guide sections are installed; `docs/agents/AGENTS-additions.md` records that status. Maintain the rules in AGENTS.md. |
| `setup.sh`, `setup-gemini.sh` | Symlink wiring for opencode, Claude Code, Cursor, Gemini/Antigravity. Already agent-agnostic. |

## Skills

| Skill | Source | Purpose | Triggers | Lines | Overlaps / notes |
|---|---|---|---|---|---|
| functional-design | mine | Functional domains, functional core / imperative shell, ADTs, test rules | Auto: planning or reviewing domain code; many code smells | 199 + 4 refs | Core principles skill. |
| domain-modeling | based on mattpocock/skills@3216582, with local edits to SKILL.md and CONTEXT-FORMAT.md | CONTEXT.md glossary, CONTEXT-MAP.md, ADRs | Auto: terminology, CONTEXT.md, ADRs | 84 + 2 formats | Covers glossary and ADR steps of the plan. |
| codebase-design | unmodified copy of mattpocock/skills@3216582 | Deep-module vocabulary | Auto: module/interface design | 114 + 2 refs | Used by improve-codebase-architecture. |
| improve-codebase-architecture | unmodified copy of mattpocock/skills@3216582 | Architecture scan + HTML report | Manual only | 71 + 1 ref | Not part of the per-change flow. |
| feature-loop | mine | Plan → implement → cross-model review loop (1–3 passes) | Auto: feature implementation with review loop | 120 | Workflow spine. Contains personal model/harness preferences and Rex/Herdr routing. |
| requesting-code-review | mine | Reviewer selection and dispatch (cross-family, Rex) | Auto: review requests | 47 | Pairs with review-design. |
| review-design | mine | Adversarial review checklist and report | Auto: assigned review | 33 | Redesign ideas are suggestions for a separate change. |
| ub-mode | vendored: unclebob/ub-mode | Make it work → right → practice; TDD; smallest edit | Meant for /ub-mode, but nothing blocks auto-triggering | 152 | "Redesign From First Principles" conflicts with small, scoped changes; "Push to the main line" conflicts with feature-loop's no-push rule. |
| show-me | vendored: humanlayer/skills | Small visual explanations | Manual only | 128 | Reused for implementation-report diagrams. |
| archify | vendored: tt-a1i/archify | Validated diagrams as HTML/SVG | Auto: diagram requests | 130 + tooling | Gitignored as upstream. |
| find-skills | vendored: vercel-labs/skills | Find/install skills | Auto | 141 | Gitignored as upstream. |
| socratic-tutor | mine | Tutoring | Auto: "teach me" etc. | 102 | Not coding flow. |
| convert-documents-to-markdown | vendored: firecrawl | Office/PDF → Markdown | Auto | 26 | Not coding flow. Not in lock file. |
| migrate-oxlint-config | vendored: cloudflare/oxlint-config | One-off lint migration | Auto | 54 | Not coding flow. |
| rex | rex CLI stub | Rex terminal control | Auto | 13 | Used by feature-loop routing. |

## Findings

1. **Lock entries removed.** Phase 0 removed 48 entries from `.skill-lock.json` for skills that aren't in `skills/`: 47 from `backnotprop/pstack` and `stablyai/orca`'s `orchestration`. Keep them out: with those entries present, `npx skills update -g` (tested with 1.12.2) reinstalls the missing skills into `skills/`. pstack is also in Cursor's plugin cache, which the lock file doesn't control, so its redesign principle may still load in Cursor.
2. **Conflict: scope.** ub-mode's "Redesign From First Principles" pushes toward widening a change. The installed AGENTS.md scope rule and scope-contract take precedence, including outside feature-loop. review-design's similar line was reworded.
3. **Inconsistent vendoring.** `.gitignore` ignores archify and find-skills as upstream, while ub-mode, show-me, migrate-oxlint-config, convert-documents-to-markdown and the Matt Pocock skills are tracked. Pick one rule.
4. **Vague or overlapping triggers.** None severe. feature-loop and requesting-code-review both describe reviewer selection, but feature-loop defers to requesting-code-review explicitly, which is fine.
5. **No vendor-specific skill features** beyond `agents/openai.yaml` metadata (harmless for other agents) and `disable-model-invocation` (ignored by agents that don't support it).
6. **Not checked:** `~/.claude/skills` and `~/.gemini`. `setup.sh` links only AGENTS.md, so confirm each agent actually sees the new skills. If the Superpowers plugin is installed, its `systematic-debugging` has the same name as the one here.

## Phase 5 audit

- **Genericity:** no project names, hosts, database sizes or hard-coded commands in the skills. Domain examples in functional-design's references (appointments, invoices, payments) are generic illustrations, not project facts. Stack-specific advice lives only in `references/` files (migration-safety: postgres, ecto; functional-design: property-testing library table).
- **Triggers:** examples for every coding-flow skill are in `docs/agents/TRIGGERS.md`.
- **Not done here:** a dry run on a real feature (needs a project session) and slimming `AGENTS.md`. The additions are installed; neither remaining task is part of that installation.
