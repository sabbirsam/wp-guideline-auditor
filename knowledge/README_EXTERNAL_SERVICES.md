# `== External services ==` — readme.txt Template & Known Service Reference

Use this whenever Category 7 (Undocumented Use of a Third-Party / External Service) produces a finding. WP.org requires this section in plain, specific language — not a generic privacy disclaimer.

---

## Required section format

Add this section to `readme.txt`, after `== Description ==` (or wherever the plugin's other `==` sections live — keep it a top-level section, not nested):

```
== External services ==

This plugin connects to [SERVICE NAME] to [WHAT IT DOES / WHY IT'S NEEDED].

It sends [EXACTLY WHAT DATA] [WHEN THIS HAPPENS — e.g. "every time X happens", "only when the user clicks Y", "once on plugin activation"].

This service is provided by "[LEGAL/COMPANY NAME]": [Terms of Use URL], [Privacy Policy URL].
```

**One block per distinct external service.** Don't merge multiple services into one paragraph — reviewers check each one individually against the actual code.

### Rules for filling this in
- Name the *specific* data sent — "the site's admin email and plugin version" is acceptable; "some data" or "necessary information" is not.
- State the trigger precisely — "on every page load", "only when the export button is clicked", "once per day via WP-Cron" are all fine; vague timing ("periodically") should be tightened to the actual interval/trigger in code.
- Both links must be live, correct, and specific to that service (not a generic parent-company privacy page if the service has its own).
- If the same vendor is called from multiple places in the code for different purposes (e.g. Appsero for both telemetry and update checks), document each purpose as its own sentence within that vendor's block, or as separate blocks if the purposes are unrelated enough to confuse a reader.
- If a call turns out to be a disguised license check gating local functionality (no real external processing) — don't document it here. Reclassify it as Category 1/2 in `CATEGORIES.md` and fix the code instead; documenting a Trialware gate as a "service" does not make it compliant.

---

## Known service reference

Recurring hosts seen across real WP.org closure reports — use this to save time identifying what a given endpoint is and what it's typically used for. Always verify against the actual code path; don't assume purpose from hostname alone.

| Host / Pattern | Typical purpose in these codebases | Notes |
|---|---|---|
| `cdn.headwayapp.co` | Changelog/announcement widget loaded in wp-admin | Frequently loaded **unconditionally** with no opt-in — this is also a Category 10 (phoning home) finding, not just undocumented. |
| `api.ipify.org`, `icanhazip.com` | Visitor/site IP address lookup, usually feeding telemetry (Appsero) | Almost always paired with a Category 10 finding — check whether it's gated by real consent. |
| `api.appsero.com` | Appsero analytics/telemetry SDK | Check the opt-in/opt-out flow per Category 10 before treating as merely undocumented. |
| `sheets.googleapis.com` | Google Sheets API — read/write spreadsheet data | Legitimate service if the plugin's stated purpose is Sheets sync; still needs disclosure + Google's Terms/Privacy links. |
| `generativelanguage.googleapis.com` | Google Gemini API — AI text generation | Document what user/site content is sent to the model. |
| `api.openai.com` | OpenAI API — AI text generation | Same as above. |
| `api.twilio.com` | SMS/WhatsApp messaging | Document what recipient/message data is sent. |
| `api.ultramsg.com`, `api.chat-api.com` | WhatsApp messaging via third-party gateway | Same as Twilio entry. |
| `noembed.com` | oEmbed-style embed metadata lookup | Generally a legitimate, low-risk service call; still needs the disclosure block. |
| `unpkg.com`, other JS CDNs | Remote script loading | This is usually a **Category 9** (calling files remotely) finding first — fix by bundling locally; only add a services disclosure if the plugin has a genuine reason to keep it remote (rare). |
| `*.wppool.dev`, other developer-owned endpoints | Internal CRM/lead sync, cross-plugin promo data | Still needs disclosure even though the developer controls both ends — it's still data leaving the user's site to a third-party-facing server. |
| `8x8.vc`, video/meeting SDKs (Jitsi, Zoom, etc.) | Third-party video conferencing platform embed | Document the platform's own Terms/Privacy, not just the plugin developer's. |

If you encounter a host not in this table, identify its owning company/service via a web search before writing the readme entry — don't guess.
