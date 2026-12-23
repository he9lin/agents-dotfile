# Agents folder inventory

Snapshot taken for the upgrade (docs/upgrade-plan.md, Phase 0). Update it when skills are added or removed.

## Instruction files

| File | Status |
|---|---|
| `AGENTS.md` | Canonical global rules. Linked by `setup.sh` into `~/.config/opencode/AGENTS.md`, `~/.claude/CLAUDE.md` and a Cursor rule; by `setup-gemini.sh` into `~/.gemini/`. Not reviewed in this inventory (it is protected from automated sessions). Edits to it are listed in `docs/agents/AGENTS-additions.md` for manual application. |
| `setup.sh`, `setup-gemini.sh` | Symlink wiring for opencode, Claude Code, Cursor, Gemini/Antigravity. Already agent-agnostic. |

## Skills

| Skill | Source | Purpose | Triggers | Lines | Overlaps / notes |
|---|---|---|---|---|---|
| functional-design | mine | Functional domains, functional core / imperative shell, ADTs, test rules | Auto: planning or reviewing domain code; many code smells | 199 + 4 refs | Core principles skill. |
| domain-modeling | mine | CONTEXT.md glossary, CONTEXT-MAP.md, ADRs | Auto: terminology, CONTEXT.md, ADRs | 84 + 2 formats | Covers glossary and ADR steps of the plan. |
| codebase-design | mine | Deep-module vocabulary | Auto: module/interface design | 114 + 2 refs | Used by improve-codebase-architecture. |
| improve-codebase-architecture | mine | Architecture scan + HTML report | Manual only | 71 + 1 ref | Not part of the per-change flow. |
| feature-loop | mine | Plan → implement → cross-model review loop (1–3 passes) | Auto: feature implementation with review loop | 120 | Workflow spine. Contains personal model/harness preferences and Rex/Herdr routing. |
| requesting-code-review | mine | Reviewer selection and dispatch (cross-family, Rex) | Auto: review requests | 47 | Pairs with review-design. |
| review-design | mine | Adversarial review checklist and report | Auto: assigned review | 33 | Item 5 encourages bold redesign suggestions (see conflicts). |
| ub-mode | vendored: unclebob/ub-mode | Make it work → right → practice; TDD; smallest edit | Manual (/ub-mode) | 152 | "Redesign From First Principles" conflicts with small, scoped changes. |
| show-me | vendored: humanlayer/skills | Small visual explanations | Manual only | 128 | Reused for implementation-report diagrams. |
| archify | vendored: tt-a1i/archify | Validated diagrams as HTML/SVG | Auto: diagram requests | 130 + tooling | Gitignored as upstream. |
| find-skills | vendored: vercel-labs/skills | Find/install skills | Auto | 141 | Gitignored as upstream. |
| socratic-tutor | mine | Tutoring | Auto: "teach me" etc. | 102 | Not coding flow. |
| convert-documents-to-markdown | vendored: firecrawl | Office/PDF → Markdown | Auto | 26 | Not coding flow. Not in lock file. |
| migrate-oxlint-config | vendored: cloudflare/oxlint-config | One-off lint migration | Auto | 54 | Not coding flow. |
| rex | rex CLI stub | Rex terminal control | Auto | 13 | Used by feature-loop routing. |

## Findings

1. **Stale lock entries (fixed).** `.skill-lock.json` listed ~45 `backnotprop/pstack` skills and `stablyai/orca`'s `orchestration` that were never present under `skills/`. Removed in Phase 0.
2. **Conflict: scope.** ub-mode's "Redesign From First Principles" and review-design item 5 ("be bold about redesign") push toward widening a change. Resolved in Phase 1 by the scope-contract rule taking precedence (see AGENTS-additions.md).
3. **Inconsistent vendoring.** `.gitignore` ignores archify and find-skills as upstream, while ub-mode, show-me, migrate-oxlint-config and convert-documents-to-markdown are tracked. Pick one rule.
4. **Vague or overlapping triggers.** None severe. feature-loop and requesting-code-review both describe reviewer selection, but feature-loop defers to requesting-code-review explicitly, which is fine.
5. **No vendor-specific skill features** beyond `agents/openai.yaml` metadata (harmless for other agents) and `disable-model-invocation` (ignored by agents that don't support it).
6. **Not checked:** skills loaded from other locations (`~/.claude/skills`, `~/.codex`, `~/.cursor`, `~/.gemini`), because those folders weren't available to this session. Check them manually for duplicates of these skills.

## Phase 5 audit

- **Genericity:** no project names, hosts, database sizes or hard-coded commands in the skills. Domain examples in functional-design's references (appointments, invoices, payments) are generic illustrations, not project facts. Stack-specific advice lives only in `references/` files (migration-safety: postgres, ecto; functional-design: property-testing library table).
- **Triggers:** examples for every coding-flow skill are in `docs/agents/TRIGGERS.md`.
- **Not done here:** a dry run on a real feature (needs a project session) and slimming `AGENTS.md` (protected; see AGENTS-additions.md). Do both by hand.
