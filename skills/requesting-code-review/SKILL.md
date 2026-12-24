---
name: requesting-code-review
description: Use when the user asks to review code, requests one or two reviewers, names Claude, Codex or Agy for review, or an implementation workflow requires independent review.
---

# Requesting an adversarial review

Coordinate reviews; do not self-review as a substitute. This local skill replaces the cached Superpowers requesting-code-review dispatch procedure. The sibling `review-design/SKILL.md` owns the checklist. Use `receiving-code-review`, if it is installed, when evaluating returned findings.

## Select reviewers

Identify the implementer's actual model family and harness from session metadata. Discover available models and installed/authenticated harnesses; never guess model IDs, CLI flags, or authentication. A binary on PATH alone is not proof it can run the selected model.

Honor explicit model/harness choices first. Otherwise use this preference order, skipping unavailable candidates:

| Implementer family | Reviewer family preference |
| --- | --- |
| OpenAI (GPT/Codex) | Claude, then Gemini |
| Anthropic Claude | OpenAI, then Gemini |
| Google Gemini | Claude, then OpenAI |
| Other | Claude, OpenAI, Gemini, excluding the implementer's family |

Default to one reviewer. "Two reviewers" means two fresh contexts reviewing the same scope independently, not two sequential repair passes. Select distinct reviewer families, preferably both different from the implementer. Announce each selected model, harness, and fallback before launch. Unknown implementer/model identity requires clarification, not a claim of independence.

## Lenses

A lens is a focused part of the review-design checklist. Use lenses when the coordinating workflow asks for more than one reviewer seat (feature-loop's Big tier), so seats don't duplicate each other's blind spots.

| Seat | Lenses |
|---|---|
| A: behaviour | Scope (checklist 1), requirements and correctness (2), edge cases and failure modes (retries, concurrency, partial failure, out-of-order events, time zones, rollback), integration across slices, modules and repositories |
| B: design and safety | Types and boundaries via functional-design (4), simplicity (3), performance (5), architecture (6), tests (7), production safety (8) |

Tell each reviewer its seat and lenses. Each still reports anything serious it notices outside its lenses, marked as such. With one seat, the reviewer applies the whole checklist, scope first. For a light per-slice review or a Trivial-tier review, ask only for scope and correctness. For a narrowed repair pass requested by feature-loop, follow its "Resolve and repeat" coverage instead, including when only one seat remains: verify dispositions, inspect repairs and direct callers, and focus on lenses that produced material findings. Still provide the whole feature scope.

Every reviewer gets the implementation report when one exists, and must flag anything the change does that the report doesn't mention.

## Cross-model reviews: dedicated Rex pane + native CLI

For a requested cross-model review, or any review assigned to a different model
family from the implementer, always use a dedicated new Rex pane and that
provider's native CLI. This overrides the outside-Rex fallback below, regardless
of whether the coordinator runs in OpenCode, a cloud agent, or another harness.
It does not change research, implementation, or other non-review delegation.

1. Load `rex` and discover the live target. Unset `REX_SESSION`/`REX_BLOCK` does
   not prove Rex is unavailable: run `rex whoami --json` and verify the returned
   pane's process/context. If identity is missing or ambiguous, use `rex ls --json`,
   inspect candidate sessions, and ask for the target;
   do not choose an unrelated pane based only on focus.
2. Verify model support and authentication through the provider's native CLI,
   not the coordinator's model catalog. Claude uses `claude`; OpenAI uses
   `codex`; Gemini follows the native harness selection below.
3. Launch a dedicated pane using the pane-safety rules below. Preserve permission
   and sandbox controls. Retain output and verify the actual model/provider in
   the completed result; a catalog listing or requested alias is not proof.
4. If Rex, target identity, native CLI, model, or authentication fails, report the
   exact blocker and ask (in non-interactive runs, report it and end).
   Do not substitute built-in subagents, same-model review,
   another terminal manager, or hosted APIs such as Bedrock. Only an explicit
   user instruction for this task can authorize a different route.

## Route by environment

**Inside Rex (also the pane rules for cross-model reviews):** load the `rex` skill and verify the current pane/session; stale `REX_BLOCK` or an installed Rex binary is insufficient. Each reviewer must use a different family from the implementer, and two reviewers must differ from each other. Launch each through its provider-native harness in a separate new pane in the main agent's tab (or the user's explicitly selected target), with explicit checkout, label, and focus preserved. Preserve session names and existing panes. Inspect layout first; split below when another column would exceed three. Record returned pane IDs.

Claude uses Claude Code (`claude`); OpenAI uses Codex CLI (`codex`). For Gemini, prefer Agy when its installed configuration/help verifies Gemini support; otherwise use Gemini CLI. Agy/Antigravity is a harness, not a model family: verify the actual selected model. Never substitute OpenCode running another provider for that provider's native harness.

Use Agy's verified underlying family to assess independence, not its product name. Agy running Claude does not qualify as Gemini or as the native Claude harness. If an explicit model or harness choice conflicts with the distinct-family or native-harness requirements, ask for clarification rather than silently overriding either rule.

Inspect native CLI help/configuration for model selection and read-only/permission controls. Do not disable safety controls. If there are insufficient distinct families for the requested seats, or pane creation, authentication, a required model, or a native harness is unavailable or fails, stop and ask (in non-interactive runs, report the blocker and end). Once running in a verified Rex pane, neither a failed pre-check nor a failed launch permits the outside-Rex fallback.

**Outside Rex, only when the cross-model rule above does not apply:** use fresh reviewer subagents through the available delegation mechanism. If only the implementer's family is available, two fresh same-model agents are allowed. Disclose reduced model independence. Honor explicit named selections: if unavailable, ask before replacing them. If delegation itself is unavailable, report the blocker instead of silently self-reviewing. Selecting a different model family activates the Rex/native-CLI rule above.

For this non-cross-model fallback, availability means models selectable through the host's subagent mechanism; an installed external CLI alone does not count. Herdr and other non-Rex environments follow the same distinction.

## Dispatch and collect

Give each reviewer original requirements, applicable instructions, absolute checkout paths, and the sibling review-design file path. Specify the baseline and full change scope: committed changes when requested, plus staged, unstaged, and untracked files as applicable. Default to all uncommitted changes. Do not create commits merely for review.

Include the implementation report when one exists, and actual verification results and limitations, but not the implementer's conversation, desired verdict, or the other reviewer's findings. Freeze edits while reviewers inspect the same snapshot. Run two reviews concurrently when supported; otherwise sequential fresh contexts without sharing findings.

Require the review-design report. Reviewers must not edit or recursively launch reviewers. For terminal workers, retain output in a task-specific temporary report or captured transcript and verify process completion; partial output is not a completed review.

Collect all requested reports before synthesizing. Deduplicate findings, retain reviewer attribution, and highlight disagreements rather than voting them away. Report missing/failed reviewers, actual model/harness identities, and checks not run. A zero-finding report is valid; it is not proof of correctness. Give each finding an evidence-based disposition (receiving-code-review, if installed). For a standalone review, request authorization before fixes. When feature-loop or systematic-debugging requested the review, fixes within the agreed scope are already authorized; feature-loop's "Resolve and repeat" applies.
