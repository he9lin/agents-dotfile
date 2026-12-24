# Trigger examples

For each skill in the coding flow: requests that should trigger it, and similar ones that shouldn't. Use these to check skill descriptions when adding or changing skills.

| Skill | Should trigger | Should not trigger |
|---|---|---|
| scope-contract | "Add a tracking ID to gift cards"; "Implement CSV export for invoices"; "Clean up the whole project" (project-wide scope); agent about to refactor a neighbouring module | "Rename this variable"; "What does this function do?" |
| project-profile | "Profile this project"; PROJECT.md no longer matches the repo | In the middle of a feature because PROJECT.md is missing (infer, then suggest it) |
| feature-loop | "Implement this feature with review"; "build X and have another model review it" | "Explain this code"; one-line fixes |
| functional-design | Planning a scheduler, parser, rules engine, workflow; reviewing domain code; `DateTime.utc_now` in domain logic | Pure UI styling; dependency bumps |
| domain-modeling | "What should we call this?"; editing CONTEXT.md; recording an ADR | Implementing a feature whose terms are already settled |
| codebase-design | "Design the interface for this module"; deciding where a seam goes | Adding a function to an existing module |
| systematic-debugging | "This test fails"; "users see a 500 on checkout"; "fix this bug" | "Add a new endpoint"; flaky CI caused by infrastructure the user is already handling |
| verify-before-done | About to say "done"; before requesting review; before the report | Answering a question with no code change |
| migration-safety | Any new migration; "add an index on orders.customer_id"; backfills | Changing a query without schema changes |
| flag-and-rollback | New user-facing feature; changing pricing or notification behaviour | Pure refactor; restoring intended behaviour in a bug fix |
| idempotency-check | New background job, webhook handler, scheduled task, payment or SMS call; one-line retryable job change (safety evidence still required) | Read-only endpoint; pure function |
| tenancy-pii-guard | New query/endpoint/export over customer data; adding logging around user records; sending data to an AI API | Internal tooling with no user data; single-tenant project with no sensitive data |
| implementation-report | Non-trivial change verified and about to be reviewed; "write the report"; "upload this PR/feature/update report to AWS"; "generate an HTML video-verification report and upload the recordings" | Trivial change; generic file backups; work still failing verification; writing a report alone does not authorize uploading |
| requesting-code-review / review-design | "Review this"; "cross-model review"; "have Claude review this"; feature-loop review passes; per-slice light review — cross-model reviews always use a dedicated Rex pane + native CLI, even with unset Rex variables | Self-check while still implementing |
| learn-from-review | After review passes finish; "my colleague found X the agents missed"; "learn from this" (write in the active project's worktree; read-only reviews return proposed entries) | Mid-review, before findings are dispositioned |

## Routing regression scenarios

- OpenCode coordinator, unset `REX_BLOCK`, user requests Claude: discover and verify
  the Rex target, then launch native `claude` in a new pane. Do not use a Bedrock
  model from the coordinator's catalog.
- Rex is unreachable or several targets are ambiguous: report the blocker and
  ask. Do not fall back to built-in subagents or select a pane by focus alone.
- Required native CLI/model/authentication fails: retain the error and ask; do
  not substitute another provider/harness or bypass permissions.
- Feature-loop delegates research or implementation: this cross-model **review**
  rule does not change their existing delegation routes.
- User requests two cross-model reviewers: use separate panes and distinct native model
  families; if unavailable, ask rather than silently using same-model agents.
