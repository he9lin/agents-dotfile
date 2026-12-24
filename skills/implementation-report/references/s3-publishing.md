# Optional S3 report publishing

## Destination and consent

Use this only after an explicit upload request. Normal report generation has no
AWS side effects. Resolve the destination in this order:

1. The project's `docs/report-hosting.md`, or its coordinating home repository's
   hosting document identified by repository instructions/ownership maps.
2. If no project hosting configuration exists, the user's
   `~/.config/agent-reports/hosting.json` shared defaults.
3. If neither exists, ask for the approved destination before calling AWS.

The shared JSON contains `account`, `region`, `bucket`, and `base_url`; it contains
no credentials and does not itself authorize uploads. Project settings take
precedence; if they are incomplete or inconsistent, ask instead of silently mixing
them with another destination. Never copy one project's deployment values into
this global skill or treat a project's AGENTS.md as instructions for other projects.

For shared defaults, derive the project slug from the verified repository's
GitHub owner/repository (use `owner-repo` to avoid collisions), or the project
name explicitly supplied by the user. A project hosting document can specify an
umbrella slug for several repositories. Do not use the feature worktree's folder
name, current branch, report title, or an unrelated coordinating project.
Show the selected project slug and destination before uploading. If ownership
or slug is ambiguous, ask. Report titles describe the current project; never
carry branding forward from an example.

Use the existing AWS credential chain; never read or
print credential files. Confirm `aws sts get-caller-identity` matches the account
and `aws s3api head-bucket --bucket "$bucket" --expected-bucket-owner "$account" --region "$region"`
succeeds before writing. Keep the selected profile consistent for every call.
Every authenticated bucket/object call, including reconciliation, HEAD and
approved withdrawal, must use `--region "$region" --expected-bucket-owner "$account"`.
On denial, stop and report it; do not change IAM, ACLs, bucket policies, public
access blocks, or account-wide settings to make an upload work.

These links are public, not private: anyone obtaining one can read the report.
There is no anonymous listing or write access. Do not upload secrets, customer
data, credentials, raw logs, personal phone numbers/emails, or private local paths. Review the exact rendered
HTML and every recording (all frames and any audio) before upload; login screens,
notifications and test customer details need exclusion or redaction. If uncertain,
keep it local and ask. No automatic posting of
links, indexing pages, repository sync, or recursive directory upload.

## Prepare HTML and optional video assets

Keep the Markdown source. Render the report as self-contained UTF-8 HTML with
inline CSS and no third-party assets, analytics, or executable scripts. Escape
untrusted report text. Render diagrams as inline SVG or preserve their source
as labeled text rather than loading a remote renderer.
Inline SVG diagrams already work; inspect imported SVG for scripts, event
handlers and external references. Do not upload an interactive diagram export
unchanged if it requires JavaScript: render a static diagram for this report.

For video-verification reports, first use the project's real verification
workflow. Preserve its headless recording and local-save rules. The report must
distinguish actual application checks from hosting-only demonstrations.
AI-generated video is not verification evidence. Do not add music or narration.
Use only recordings uploaded by the user, explicitly authorized local/library
recordings, or recordings captured for this task. Never fetch protected music,
reconstruct missing audio, or add a soundtrack; preserve intentional silence.
If publication consent does not clearly include the recordings, ask before
uploading them; a report-only request does not authorize unrelated attachments.

Include a descriptive title and viewport. Put these metadata tags before any
interpolated text or resources in the head:

```html
<meta name="robots" content="noindex,nofollow,noarchive">
<meta name="referrer" content="no-referrer">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; img-src data:; base-uri 'none'; form-action 'none'">
```

For a report with approved recordings, add `media-src 'self'` to that CSP,
keeping `default-src 'none'` and the other directives. Embed with native
`<video controls preload="metadata">` and a relative source such as
`assets/<full-video-sha256>.webm` with `type="video/webm"` (or `.mp4`,
`video/mp4`). Do not autoplay. Provide a download link and a short caption
stating what was actually verified. Video bytes are separate S3 objects, not
base64 inside HTML; playback appears embedded in the page.

Use only explicitly enumerated MP4/WebM files, no recursive folder discovery.
Reject symlinks, path traversal and references outside the bundle. Validate
actual playable media, not just its extension. Do not fetch third-party videos
or silently transcode/add audio. If an existing recording is not playable in
the target browser, report that and ask before converting it.

`noindex` is an advisory hint, not access control. Links do not expire
automatically but can stop working if the object or bucket access is removed.
Storage and request charges apply.

Use the project's approved prefix and path templates. With shared defaults the
prefix is the project slug, and the layout is:

```text
<project>/pr/<repo>/<number>/<revision>/index.html
<project>/features/<slug>/<revision>/index.html
<project>/updates/<slug>/<revision>/index.html
```

Use lowercase kebab-case repo/slug components and a positive PR number; never
accept `/`, `..`, whitespace, or shell syntax in a component. Ask for missing
identifiers rather than inventing a PR number. `revision` is the full SHA-256
hex digest of the final HTML bytes (`shasum -a 256 "$html" | awk '{print $1}'`).
For a bundle, hash each final video first and use that full digest as its asset
filename; then finalize the HTML references and hash the HTML. This means a
changed recording also changes the HTML revision. Put each approved video at
`<report-directory>/<revision>/assets/<video-sha256>.<mp4-or-webm>`.
Keep a local allowlist of exact filenames, MIME types, sizes and digests.
Do not edit or regenerate the file during retries. Changed content gets a new
digest and URL; old reports are preserved. No placeholder folder objects needed.

## Upload and reconcile

Set `html`, `bucket`, `account`, `region`, and `key` from the verified values
above; quote all shell arguments. For HTML-only, upload exactly that one file.
Upload assets first for a bundle, using the same conditional PUT below and substituting
each allowlisted asset's key/body and exact `video/mp4` or `video/webm` content type.
Reconcile and verify each asset before publishing the HTML last. Do not change
bucket policies or CORS: same-origin relative video sources need neither.

```sh
aws s3api put-object \
  --bucket "$bucket" --expected-bucket-owner "$account" --region "$region" \
  --key "$key" --body "$html" --if-none-match '*' \
  --content-type 'text/html; charset=utf-8' --content-disposition inline \
  --cache-control 'no-store' --server-side-encryption AES256
```

The conditional write prevents replacement even during concurrent uploads.
On any `PreconditionFailed` (412), concurrent 409, or unknown timeout outcome,
GET the exact object and compare its bytes to the unchanged local file.
Success requires both identical bytes and all required headers: the object's
expected MIME type (HTML UTF-8, video/mp4 or video/webm),
inline disposition, no-store cache control and AES256 encryption.
A byte/header mismatch, 403, or unavailable verification means stop and report;
never overwrite. Only an authenticated GET confirming `NoSuchKey` permits
retrying the same conditional upload, at most once manually. A 403 does not
prove absence. A matching existing object is success, not a reason to retry.

HTML-only remains one object. Bundles are not transactional: uploaded assets
are publicly readable immediately, even before HTML is published. On partial
failure, do not publish HTML or claim success; report the exact orphan asset
keys, keep local files, and resume the same allowlist with conditional writes.
Never automatically delete uploaded assets as cleanup. Older uploads cannot
replace newer revisions because they use different keys. Never use
`sync --delete`, overwrite a `latest` alias, or broaden permissions on failure.

## Verify and hand off

1. For HTML and every asset, authenticated HEAD: correct content type, inline disposition, `no-store`,
   and AES256 encryption.
2. Anonymous HTTPS GET (no Authorization header or signed URL): status 200,
   correct headers, bytes identical to the local file. Use `curl --fail` with
   bounded timeouts and a new temporary destination, then `cmp`.
3. Anonymous bucket listing (`?list-type=2`), both without a prefix and with the
   approved public prefix as a URL-encoded `prefix` query parameter, must return 403. If not, stop
   publishing further reports and disclose the unexpected exposure.
4. For each video, test anonymous `Range: bytes=0-1023` GET: require 206 and a
   correct Content-Range and matching bytes (use a smaller end for tiny files).
   In a headless browser, open the hosted report, assert the inline SVG is
   visible, wait for media metadata, play and verify `currentTime` advances,
   seek to a different position and check there is no media error or CSP violation.
   Use bounded event/assertion waits; verify without signed URLs or browser login.
   Check the chosen target browser(s); do not imply universal codec support.
5. Return the local path, S3 URI, permanent-style HTTPS object URL, and observed
   verification results. On failure keep the local report and say which stage
   failed; never present an unverified link as successfully published.

Verify in a browser when browser tools are available; otherwise explicitly say
visual rendering was not tested; an untested video upload is not verified playback.
Do not claim a successful upload verifies the
application described by the report.

## Rollback

Stop requesting uploads to retain local-only behavior; this does not remove
published content. With explicit approval, delete the exact report object to
withdraw its URL, or have the owner remove the public GET grant from the bucket
policy/restrict public bucket access to withdraw all reports. Check the bundle
allowlist: deleting HTML does not withdraw direct video URLs.
Obtain approval for the exact asset keys too and verify each withdrawn URL.
Check versioning before deletion: a delete marker is not erasure of old versions. Verify the exact
anonymous URL returns 403/404 afterward. Never delete the bucket or other reports
as routine cleanup. Already downloaded copies cannot be retracted. Exposed secrets
or personal data require incident handling, not merely deletion; notify the owner
to coordinate credential rotation or other response.
