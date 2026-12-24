# Optional S3 report publishing

Historical initial setup: the user subsequently approved shared, project-neutral
hosting. The original bucket/links remain intact; current shared defaults are
in the user's local hosting configuration. See the multimedia report below for
the final naming change and verification.

## Summary and scope

Explicitly requested report uploads now have instructions in implementation-report.
Local Markdown remains the default. Added a harmless self-contained HTML sample;
updated USAGE and trigger examples. Companion smiley-home documentation records
the destination. No application changes, automatic PR comments, commits or pushes.

Review tier: Big or risky (new external integration).
Changed files:
- `skills/implementation-report/SKILL.md`: appended upload trigger and opt-in section.
- `skills/implementation-report/references/s3-publishing.md`: generic publishing procedure.
- `USAGE.md`, `docs/agents/TRIGGERS.md`: opt-in examples, existing exclusions retained.
- This report.
- Companion `smiley-home/README.md`: hosting documentation link.
- Companion `smiley-home/docs/report-hosting.md`: authoritative deployment settings.
- Companion `smiley-home/docs/examples/report-hosting-test.html`: harmless live test source.

## Decisions

- Dedicated bucket `smiley-reports-484574014678` in `us-east-2`.
- Public GET only under `smiley-issues/`; anonymous listing/writes denied.
- BucketOwnerEnforced, SSE-S3, public ACLs blocked/ignored, TLS required.
- Full content digest in each key plus conditional PUT preserves prior revisions.
  This is workflow non-overwrite protection, not bucket-wide object locking.
- No dependencies or uploader abstraction: documented AWS CLI procedure.
- Project-specific destination and example live in smiley-home, not the global skill.
- No flag: internal tooling, explicit request is the publishing gate.
- Sensitive report content stays local. No multi-tenant application data touched.

## Flow

```text
Verified report -> local Markdown
                      |
              explicit upload request
                      v
 review self-contained HTML -> verify account/destination -> conditional PUT
                      -> HEAD + anonymous GET/byte comparison + listing denial
                      -> share observed URL, or report failure and retain local file
```

## Verification

- Baseline tabletop found no publishing, retry, destination or delivery checks.
- Updated tabletop: seven of seven passed (local-only, Smiley PR, timeout retry,
  AccessDenied, unrelated project, sensitive content, changed HTML).
- Live sample PUT succeeded; HEAD returned HTML UTF-8, inline, no-store, AES256.
- Anonymous HTTPS GET returned 200; downloaded bytes matched using `cmp`.
- Anonymous bucket listing and anonymous PUT probe both returned 403.
- Repeated conditional PUT returned PreconditionFailed; subsequent GET matched.
- `git diff --check` passed in both worktrees.
- Skill quick_validate.py could not run: Python environment lacks PyYAML.
  Ruby `YAML.safe_load` fallback passed (name/description and size checked).
  No dependencies installed. No project application test/lint/typecheck scripts
  exist for this documentation-only change. Browser rendering not tested:
  browser tool discovery returned no tools.

Observed command/output summaries (bucket/account flags supplied on AWS calls):

```text
aws s3api put-object --if-none-match '*' ... -> AES256, successful PUT
aws s3api head-object ... -> ContentLength 1971; text/html; charset=utf-8;
                            ContentDisposition inline; CacheControl no-store; AES256
curl --fail <https-object-url> ; cmp <source> <download> -> 200; cmp exit 0
curl <bucket-url>/?list-type=2 -> 403
curl <bucket-url>/?list-type=2&prefix=smiley-issues%2F -> 403
curl -X PUT --data-binary <harmless-probe> <new-probe-key> -> 403
aws s3api put-object --if-none-match '*' ... (repeat) -> PreconditionFailed
curl --fail <https-object-url> ; cmp <source> <download> -> cmp exit 0
curl <http-object-url> -> 403
aws s3api get-public-access-block ... -> BlockPublicAcls/IgnorePublicAcls true;
                                        BlockPublicPolicy/RestrictPublicBuckets false
aws s3api get-bucket-ownership-controls ... -> BucketOwnerEnforced
aws s3api get-bucket-encryption ... -> AES256 default
aws s3api get-bucket-versioning ... -> no versioning configuration
aws s3api get-bucket-policy ... -> Allow GetObject on smiley-issues/* only;
                                  Deny s3:* on bucket/objects when SecureTransport=false
ruby -ryaml <frontmatter assertions> -> PASS: YAML frontmatter
git diff --check (both worktrees) -> exit 0
```

Sample key:
`smiley-issues/updates/report-hosting-test/65026efd4e5da83f8624b37c7fbb3feb3c3bfbc08da7bca79c8323151bbb8af4/index.html`

## Retry, risks and rollback

Twice/concurrent: conditional create, then reconcile identical bytes on 412.
Halfway: single object, reconcile unknown outcome before retry.
Out of order: changed bytes have distinct keys, no mutable latest alias.
Failure guidance tested as tabletop, not by changing live IAM permissions.

Unlisted is not private; noindex is advisory. AWS storage/request charges apply.
Stopping uploads doesn't retract published content or downloaded copies.
With approval, withdraw one exact object or restrict public access for all reports.
No account-level policies or existing buckets were changed.

## Review here

- `skills/implementation-report/SKILL.md:61`: opt-in boundary.
- `skills/implementation-report/references/s3-publishing.md:3`: destination,
  consent and sensitive-data checks.
- `skills/implementation-report/references/s3-publishing.md:64`: conditional
  upload and retry behavior.
- Companion `smiley-home/docs/report-hosting.md`: cross-repository contract.

## Safety and review dispositions

- PII: PASS for uploaded sample (no personal data, secrets, or local paths).
  Future report content still requires manual scrutiny; public hosting is a risk.
- Tenant isolation: n/a, no application queries or customer data used.
- Encryption: PASS, explicit upload encryption and verified bucket AES256 default.
- Opt-in: PASS in tabletop; local-only remains default.
- Two independent families reviewed: Claude Opus 5.5 and Gemini Neon.
  Gemini's first pass could read files but not Git administrative directories;
  follow-up receives coordinator-produced diff/status rather than broadening its sandbox.
- Accepted: restore prior trigger wording/exclusions, use project-owned destination,
  clarify header-aware reconciliation and rollback verification, make evidence explicit.
- Qualified: omitted region does not establish a universal AWS CLI failure
  (S3 supports region redirects); explicit region/owner on all calls is still clearer.
- Rejected as unnecessary scope: bucket-wide object locking and new CI tooling.
- No secrets or credentials were added. No application functionality claimed tested.
- Final second pass: Claude Opus 5.5 approved with only minor documentation
  suggestions; Gemini Neon approved with no confirmed defects and all seven
  scenarios passing. Neither independently re-executed live AWS operations.
  App-repository discovery may require asking for the coordinating home
  document; intentionally fails safe rather than guessing a destination.
- Final network recheck: Python urllib failed local CA verification
  (`CERTIFICATE_VERIFY_FAILED`, unable to get local issuer certificate).
  Retested successfully with curl's normal certificate validation and `cmp`;
  certificate verification was not disabled. YAML and both diff checks passed.

Skill changes remain in the feature worktree; the globally installed main
checkout is not modified. Commit/integration needs user approval.
