# Public feedback for websites, PWAs, and UX projects

## Organization recommendation

Website, progressive web app (PWA), and UX projects should include a visible
**Send feedback** button in the shared footer or equivalent persistent
navigation. Keep it discoverable without opening settings or a menu and
available across routes. Use an accessible native button with a clear name,
keyboard focus, and a touch target of at least 44 by 44 CSS pixels. Open a
native modal `<dialog>` with labeled fields, a clear close/cancel action,
keyboard navigation, and focus restored to the trigger when closed.

Use an in-app form that creates a **public GitHub issue** in the project's
fixed repository. This is a recommendation for user-facing projects, not
backend-only repositories. Spellbook is the reference implementation; its
optional video feature is not part of the baseline.

## Baseline feedback requirements

- **Fields and validation:** Offer `Bug`, `Feature`, and `General`; default to
  `Bug`. Require a title of 3-120 characters and details of 10-4,000
  characters after trimming. Enforce limits in the UI and on the server;
  disable submission until valid and explicitly consented to.
- **Public consent:** Explain before submission that the report becomes a
  public GitHub issue. Require a separate, explicit checkbox confirming the
  user reviewed the text and understands it will be public. Warn against
  including private data or credentials; never pre-check consent.
- **Verification and issue creation:** Require a single-use Cloudflare
  Turnstile token verified server-side for the expected hostname and action
  before writing attachments or calling GitHub. Keep Turnstile secrets and
  a repo-scoped GitHub Issues-write credential server-side only; never expose
  them to the browser. Create issues only in the fixed project repository,
  never a caller-provided repository, and return only its expected issue URL.
- **Request boundaries:** Allow only the configured same-origin submission;
  deny unapproved preview origins. Accept only the expected content types
  (`application/json` or `multipart/form-data`), with streaming byte limits:
  32 KiB for JSON and 10 MiB plus 64 KiB overhead for multipart (Spellbook's
  optional video cap plus overhead). Reject oversized requests before external
  calls. Apply both client and server validation.
- **Privacy:** Send only explicitly entered text and, if opted in, an
  explicitly selected attachment. Never automatically include trip data,
  decks, device details, browser storage, logs, telemetry, filenames, photos,
  screenshots, or videos. No automatic capture or upload; remind users that
  anything they type or attach may be public.
- **Failure and fallback:** Show generic, actionable errors without exposing
  secrets or raw upstream errors. Preserve entered text for retry; never claim
  success if issue creation is unconfirmed. When in-app submission is
  unavailable, show a direct link to the fixed repository's GitHub
  **New issue** page (for example, `/issues/new`); text-only feedback must
  not depend on optional media storage.

## Optional: user-selected video attachments

Video is **optional**, not required for a feedback button or text-only
reports. Only enable it if the project opts in and configures media storage.
The user must explicitly select a clip, preview/review it, and separately
consent to its public sharing before submission. Provide replace/remove
controls and keep the clip on the device until submission; nothing uploads
automatically. Strip the original filename, use opaque storage keys, and link
the video in the public GitHub issue. If storage is unavailable, explain that
and keep text-only feedback working.

Spellbook's reference limits are MP4 (`video/mp4`), MOV (`video/quicktime`),
and WebM (`video/webm`); **10 MiB** per clip and **60 seconds** maximum.
Validate MIME type and file signatures (magic bytes) and verify duration from
container metadata server-side, not just a caller-supplied value. Its
Cloudflare R2 setup uses a **30-day** lifecycle deletion rule for `fv-`
objects and a hard aggregate budget of **8 GiB** (optionally lower) and
**800 objects**, enforced before and after writes, with rollback if exceeded.
This stays below R2's 10 GB-month free-tier storage allowance; configure
retention and usage alerts before enabling it in production.

## Spellbook references

- [Feedback contract and configuration](https://github.com/Jamula/Spellbook/blob/main/docs/feedback.md)
- [Shared footer](https://github.com/Jamula/Spellbook/blob/main/Spellbook/Layout/MainLayout.razor) and [native dialog/button](https://github.com/Jamula/Spellbook/blob/main/Spellbook/Layout/FeedbackLink.razor)
- [Browser behavior and privacy](https://github.com/Jamula/Spellbook/blob/main/Spellbook/wwwroot/js/feedback.js)
- [Feedback API](https://github.com/Jamula/Spellbook/blob/main/functions/api/feedback.js) and [optional R2 video policy](https://github.com/Jamula/Spellbook/blob/main/functions/_lib/feedback-video.js)
- [Worker and R2 boundary tests](https://github.com/Jamula/Spellbook/blob/main/tests/feedback-worker.test.mjs)
