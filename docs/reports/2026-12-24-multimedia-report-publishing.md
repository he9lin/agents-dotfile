# HTML reports with diagrams and verification recordings

## Scope

User requested testing and supporting HTML reports with embedded diagrams and
video-verification recordings, including optional S3 publication.
Extend the existing uncommitted report-publishing change. No Smiley app changes,
new services, customer data, generated video, audio generation, or new bucket
permissions. The test is a synthetic browser interaction, not app verification.
No unrelated cleanup or new FOLLOWUPS.

## Changes and decisions

- `skills/implementation-report/SKILL.md`, `USAGE.md`,
  `docs/agents/TRIGGERS.md`: include update/video reports and real-evidence rule.
- `skills/implementation-report/references/s3-publishing.md`: optional explicitly
  enumerated MP4/WebM assets, `media-src 'self'`, hashes, asset-first/HTML-last
  publication, partial-publication disclosure and headless playback checks.
- Companion smiley-home `docs/report-hosting.md`: same bundle contract.
- Companion `docs/examples/report_hosting_smoke.py`: headless Playwright
  record/package/verify fixture, using existing installed Chrome/Playwright.
- Static inline SVG, not a script-enabled diagram renderer. Reversible by
  changing the report renderer; no third-party requests required.
- Asset hash appears in HTML before HTML hashing. New media changes the report
  revision; old links are preserved. Workflow immutability, not Object Lock.
- No new flag: internal publishing remains explicitly opt-in.

## Flow and failure boundary

```text
Real recording -> inspect frames/audio -> hash approved media
 -> static HTML + relative hashed asset references -> hash HTML
 -> conditional asset PUTs + verification -> HTML PUT
 -> anonymous HTTP/byte/range checks -> headless render/play/seek assertions
```

Assets are public immediately after PUT. Failed publication can leave public
orphan assets; report exact keys and do not auto-delete. Deleting HTML alone
does not withdraw videos. Withdraw each approved key and verify denial.

## Verification

- Initial skill-contract assertions failed all four media requirements:
  CSP, asset-first order, playback check, partial-publication handling.
  After edits all four passed; these are documentation-presence checks, not
  runtime proof.
- Eleven tabletop cases: ten passed initially; clarified authorized recordings
  and no fetching/reconstruction of protected music after the remaining gap.
- YAML frontmatter and `git diff --check` passed.
- Headless Chrome preflight passed. Worker recorded a real counter click,
  asserted 0 → 1, then verified SVG visibility, metadata, playback advancement,
  seeking and no CSP/media errors against intercepted local package bytes.
- Live asset PUT then HTML PUT passed. Authenticated video HEAD reported
  video/webm, inline, no-store, AES256, 46824 bytes.
- Anonymous full GETs of HTML and WebM matched source bytes with `cmp`.
- Anonymous `Range: bytes=0-1023` returned 206, Content-Range
  `bytes 0-1023/46824`, and exactly matching first 1024 bytes.
- `python3 docs/examples/report_hosting_smoke.py verify <hosted-url>` passed:
  SVG visible, metadata ready, playback advances, seek completes, no CSP/media
  console errors. Tested installed headless Chrome, not all browsers/codecs.
- Revision: `99821f8e3029e39acd6fe4c676e5dc6bb95df6ec4cdb9012bce60a5f9230a993`.
  Asset: `65e9598d9e41d60c1c3c1721cba0f9476bfbc6190bf95eb9efe86086ed3125e6.webm`.
  Published beneath the approved prefix at `updates/multimedia-report-test/`.
- Recording saved in Downloads as
  `report-hosting-synthetic-demo-7f5ee1cfa727474ea231acef50122703.webm`;
  hosted screenshot: `report-hosting-smoke-0d54b29478b14e85855190e0a8ca9d8d.png`.
- This supersedes the original HTML-only report's browser-test limitation.
  No permission mutation, rollback or partial-upload failure was injected live;
  those paths remain instruction-level tests.

## Safety and review focus

Review tier: Big or risky, external publication. Scope limited to report tooling.
PII: synthetic payload contains none; future reports require all-frame/audio
inspection. Never treat a recording upload as authorization for unrelated files.
Account/owner checks and bucket permissions unchanged. Existing reports remain.
Review partial failure/retry behavior and that real hosted playback is asserted,
not inferred from HTTP 200. Local fixtures use browser interception without servers;
hosted mode does not intercept network requests.
No domain API or database changes: ADT/tenancy/migration checks n/a.

## Final project-neutral naming

The user approved one shared neutral bucket with `<project>/pr/`,
`<project>/features/`, and `<project>/updates/`, and explicitly waived further
reviews for this naming change. Created the dedicated shared bucket with the
same ACL/encryption/TLS protections; public GET is restricted to those three
report path categories, never public listing or writes.

Shared user defaults live outside Git in `~/.config/agent-reports/hosting.json`.
Project hosting docs override them. Repository owner/name provides the default
project slug; explicit project configuration may select an umbrella project.
No worktree branch names or Smiley-specific defaults in the global skill.
Existing Smiley bucket, objects and links were not deleted or changed.

Published the generic demo under `report-demo/updates/multimedia-report-test/`.
New HTML revision:
`6c499669deea8d9988c6e71b67defcb9067454c5fafb458f980cc9b4bd623820`.
New asset:
`474783839f5bf1d7fe277dbe02cb55b46438497b07959876dc585629642f2761.webm`.

Final live tests passed: full HTML/video byte comparisons, video HEAD
(video/webm, inline, no-store, AES256, 47849 bytes), 206 range bytes/headers,
and headless Chrome SVG visibility, metadata, advancing playback, seeking,
no CSP/media errors. Shared bucket anonymous listing returned 403.
Local JSON/config contract, YAML and diff checks passed.
No new reviews for this rename per user instruction.

Earlier multimedia reviews: Claude approved; Gemini requested home-doc
section/rollback clarity and removal of a private temp path. Those home-doc
changes were made, and template robots/MIME metadata aligned. Their runtime
limitations remain: this proves Chrome/WebM, not every browser/codec.
