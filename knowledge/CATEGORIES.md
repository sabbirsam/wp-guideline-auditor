# WP.org Closure Categories — Detection, Confirmation, Fixes

Each category below follows the same structure. Work through them in order during Step 1 of `SKILL.md`. Category numbers are stable — use them in reports so findings are comparable run to run.

---

## 1. Trialware & Locked Features (Guideline 5)

**What it is:** Built-in functionality that only fully works after a license check, pro-plugin-active check, usage quota, or time limit — even if the full implementation is physically present in the free plugin's own files.

**Detect:**
```bash
grep -rn "is_pro_active\|is_pro()\|is_premium\|check_pro_plugin_exists\|license_status\|has_valid_license\|is_license_valid\|\$is_pro\b\|\$enable_pro\|\$pro_active\|\$has_pro" PLUGIN_PATH --include=*.php -B2 -A15
grep -rn "isProActive\|isPro\b\|licenseStatus" PLUGIN_PATH --include=*.js --include=*.jsx -B2 -A10
```

**Confirm:** For each hit, is the conditional a one-line delegation to a *separate* Pro plugin's class/function (SAFE), or does it contain the feature's real logic — HTML generation, validation, data processing — inline inside the free plugin's own files (VIOLATION)? A fixed constant applied unconditionally (no `if (is_pro)` anywhere near it) is not a violation.

**Why it closes plugins:** Guideline 5 is explicit that even code present "just in case the user upgrades" is not allowed — WP.org is a repository for free, fully functional plugins, not a marketplace with locked demos.

**Fix:** Move the gated logic entirely into the Pro plugin's own codebase; replace the inline block in the free plugin with either a single delegation call, or (if no Pro implementation exists yet) a plain text/UI notice pointing to the Pro plugin — no functional code.

**For a full classification decision tree and false-positive list, delegate to the `wp-trialware-auditor` skill if available — this entry is the summary used when that skill isn't loaded.**

---

## 2. Serviceware — Undocumented or Illegitimate External Service (Guideline 6)

**What it is:** A license/API check that's actually gating a **local** feature dressed up as a "service call", OR a legitimate external service call that isn't documented per Category 7 below (documentation is Category 7; this entry is about whether the *service itself* is legitimate).

**Detect:** Same matches as Category 1, cross-referenced: does the "pro check" make a `wp_remote_*` call that performs real external processing (legitimate), or does it just call home to validate a key and then run local code regardless of the response (illegitimate — this is Category 1 in disguise)?

```bash
grep -rn "wp_remote_get\|wp_remote_post\|wp_remote_request" PLUGIN_PATH --include=*.php -B5 -A5 | grep -B5 -A5 "license\|verify\|validate"
```

**Confirm:** Ask: does removing the external call remove real functionality that *cannot* be done locally? If yes and documented → compliant. If the call only returns a yes/no gate for locally-executable code → this is a Category 1 violation, not a legitimate service.

**Why it closes plugins:** A "spam checker" that processes data externally is fine; a "license checker" that just unlocks local code is Trialware wearing a service costume.

**Fix:** Reclassify per the decision tree above and apply the Category 1 fix, or (if genuinely a service) proceed to Category 7 for documentation.

---

## 3. No Public Source for Minified/Compiled JS or CSS (Guideline 4 — human-readable code)

**What it is:** Shipped `.min.js`/`.min.css`/webpack bundles with no corresponding source files in the plugin and no public repository link documented anywhere.

**Detect:**
```bash
find PLUGIN_PATH -name "*.min.js" -o -name "*.min.css"
grep -rln "webpackBootstrap\|__webpack_require__\|webpack_exports__" PLUGIN_PATH --include=*.js
```
For each hit, check whether an unminified counterpart exists in the plugin (e.g. `app.js` alongside `app.min.js`, or a `src/` directory) and whether the readme/plugin header links a public repo (GitHub, GitLab, etc.).

**Confirm:** A `.min.js` with a sibling non-minified source file in the shipped plugin, or a `.min.js.map` that resolves to readable source, is compliant. A `.min.js` with no source anywhere and no repo link is a violation.

**Why it closes plugins:** WP.org requires all shipped code to be reviewable/forkable, even generated bundles — this is Guideline 4's "mostly human-readable code" requirement.

**Fix:** Either include the unminified source in the plugin (adds size but is always safe), or add a `readme.txt` line pointing to a public, currently-accessible repository containing the exact source used to build the shipped bundle, plus a short note on the build tooling used (npm/webpack/composer) so future developers can reproduce the build.

---

## 4. Filenames Incompatible Across Filesystems

**What it is:** Filenames containing spaces or special characters, or two files differing only by case (`Foo.css` vs `foo.css`).

**Detect:**
```bash
find PLUGIN_PATH -name "* *"
find PLUGIN_PATH -type f -printf '%f\n' | tr 'A-Z' 'a-z' | sort | uniq -d
```

**Confirm:** Any hit is a real finding — there's no compliant version of a filename with a space, and case-only duplicates are always a risk on case-insensitive filesystems.

**Why it closes plugins:** Different hosts use different filesystems; spaces and case-only distinctions cause silent breakage or conflicts that WP.org can't support across their infrastructure.

**Fix:** Rename to remove spaces (use hyphens) and make case-only duplicates genuinely distinct names. **Caution:** update every reference to the renamed file (`wp_enqueue_script`/`_style` src paths, `include`/`require`, CSS `url()`, JS imports) in the same change — a rename without reference updates is a broken plugin, not a fix.

---

## 5. Out-of-Date Third-Party Libraries

**What it is:** A bundled library (Appsero client, DataTables, Select2, Font Awesome, intl-tel-input, Semantic UI, jwt libraries, etc.) that's an old version with known security/support issues.

**Detect:**
```bash
grep -rln "@version\|VERSION =\|Version:" PLUGIN_PATH --include=*.php --include=*.js | grep -iv "^PLUGIN_PATH/[^/]*\.php:1:"
```
More reliably: grep each vendored library's own version header/comment (usually near the top of the file) and compare against that library's current release (web search if uncertain).

**Confirm:** Confirm it's actually a bundled third-party library (not the plugin's own code) and that a newer stable (non-beta) release exists.

**Why it closes plugins:** Outdated libraries carry known vulnerabilities into every site running the plugin.

**Fix:** Update to the latest **stable** release (not beta). If the library was hand-modified, diff against upstream before overwriting to preserve local patches, or better, move required patches into a small wrapper/filter instead of editing vendor code directly.

---

## 6. PHP Libraries That May Conflict With Other Plugins

**What it is:** A vendored PHP library (commonly `appsero/client`) included without namespace isolation, risking a class/version collision if another active plugin bundles the same library.

**Detect:**
```bash
find PLUGIN_PATH -iname "Client.php" -path "*appsero*"
grep -rln "class Client\|class Insights\|class Updater" PLUGIN_PATH --include=*.php | grep -vi vendor
```

**Confirm:** Check whether the library is loaded via Composer with a namespace prefix (`coenjacobs/mozart`, `brianhenryie/strauss`, `humbug/php-scoper`) already — if so, compliant. If it's a raw copy-pasted library with a global/shared class name and no `class_exists()` guard, it's a finding.

**Why it closes plugins:** Two plugins bundling different versions of the same unnamespaced library can fatal-error each other in the shared WordPress execution space.

**Fix:** Prefer Composer + a namespace-prefixing tool (Strauss is the most actively maintained option). If that's too large a change for now, at minimum wrap the class definition in `if ( ! class_exists( 'Vendor_Client' ) )` and prefix the class name with the plugin's own namespace/prefix.

---

## 7. Undocumented Use of a Third-Party / External Service

**What it is:** Any `wp_remote_get`/`wp_remote_post`/`fetch()`/CDN `<script src>` call to an external host that isn't named, explained, and linked (Terms + Privacy Policy) in `readme.txt`.

**Detect:**
```bash
grep -rn "wp_remote_get\|wp_remote_post\|wp_remote_request" PLUGIN_PATH --include=*.php -B3 -A2
grep -rEon "https?://[a-zA-Z0-9.-]+" PLUGIN_PATH --include=*.php --include=*.js | grep -v "w3.org\|wordpress.org\|schema.org\|developer.wordpress"
grep -n "== External services ==" PLUGIN_PATH/readme.txt
```

**Confirm:** For every distinct external host found, check whether `readme.txt` has an `== External services ==` (or similarly titled) section that names that specific service, explains what data is sent and when, and links both Terms of Use and Privacy Policy. Missing any of those three = finding. Recurring offenders across plugins: `cdn.headwayapp.co` (changelog widget), `api.ipify.org` / `icanhazip.com` (IP lookup, usually via Appsero telemetry), `sheets.googleapis.com` / `generativelanguage.googleapis.com` (Google Sheets/Gemini), `api.appsero.com` (analytics), `api.twilio.com`, `api.ultramsg.com`, `api.chat-api.com` (WhatsApp/SMS), `noembed.com`.

**Why it closes plugins:** Users and site owners need to know what leaves their site and why — this is both a WP.org guideline and, in many jurisdictions, a legal requirement.

**Fix:** Add an `== External services ==` section to `readme.txt` per `knowledge/README_EXTERNAL_SERVICES.md`, one entry per distinct service. If the service turns out to be a disguised license check with no real external processing, this is actually a Category 1/2 finding — reclassify instead of just documenting it.

---

## 8. Calling Core Loading Files Directly

**What it is:** `include`/`require` of `wp-config.php`, `wp-load.php`, `wp-blog-header.php`, or **any** `include` (not `include_once`/`require_once`) of a WP core file like `wp-admin/includes/plugin.php`.

**Detect:**
```bash
grep -rn "include.*wp-config\.php\|include.*wp-load\.php\|include.*wp-blog-header\.php" PLUGIN_PATH --include=*.php
grep -rn "include \|include(" PLUGIN_PATH --include=*.php | grep -i "wp-admin/includes\|wp-admin\\\\includes"
```

**Confirm:** Plain `wp-config.php`/`wp-load.php`/`wp-blog-header.php` inclusion is always a finding — there's no compliant version. For WP core admin includes (e.g. `plugin.php` for `get_plugins()`), the finding is specifically using `include` instead of `include_once`/`require_once`, since a plain `include` can silently re-declare functions if the code path runs twice in the same request.

**Why it closes plugins:** Direct core-file inclusion is fragile across the many valid WordPress file-structure configurations and opens unauthenticated code-execution risk if the file is ever reachable outside a proper hook context.

**Fix:** Swap `include` → `require_once` (or `include_once`) immediately followed by the function call that needs it (e.g. `get_plugins()`). If the goal is to expose functionality to an external caller, build a proper AJAX handler, REST endpoint, or `query_vars`/rewrite-rule virtual page instead of including core bootstrap files.

---

## 9. Calling Files Remotely (Offloading to a CDN)

**What it is:** Enqueuing JS/CSS, fonts, or other assets from a third-party CDN instead of shipping them locally in the plugin (unless the plugin is *providing a service* via that call, e.g. legitimate oEmbed).

**Detect:**
```bash
grep -rEn "wp_enqueue_script\(.*['\"]https?://|wp_enqueue_style\(.*['\"]https?://" PLUGIN_PATH --include=*.php
grep -rEn "unpkg\.com|cdn\.jsdelivr|cdnjs\.cloudflare|googleapis\.com/.*\.(js|css)|maxcdn" PLUGIN_PATH --include=*.php --include=*.js
```

**Confirm:** Exclude legitimate cases — Google Fonts loaded via the approved CDN, oEmbed provider calls (YouTube/Twitter), or genuine external-service processing calls. A flat `<script src="https://unpkg.com/...">` or `wp_enqueue_script` pointed at a remote `.js` for a library that could just as easily be bundled is the common violation.

**Why it closes plugins:** Every remote dependency is a single point of failure and an unreviewed, mutable piece of code running on the user's site outside WP.org's control.

**Fix:** Download the library and ship it inside the plugin's own `assets/`/`vendor/` folder, enqueue it locally with `plugins_url()`/`plugin_dir_url()`. If WordPress core already ships the library (see Category 16), use the core-registered handle instead of bundling at all.

---

## 10. Phoning Home / Collecting User Data Without Opt-In Consent

**What it is:** Any tracking, analytics, or telemetry call — including "skip tracking" acknowledgements that still fire a request — that isn't 100% opt-in and off by default. Google Analytics for wp-admin usage is never permitted, even opt-in.

**Detect:**
```bash
grep -rn "appsero\|Insights\|track_data\|send_tracking\|opt.?in\|analytics" PLUGIN_PATH --include=*.php -i -B3 -A10
grep -rn "cdn\.headwayapp\.co\|icanhazip\.com\|api\.ipify\.org" PLUGIN_PATH --include=*.php --include=*.js
```

**Confirm:** Read the surrounding logic of every telemetry call, including the "no thanks" / decline path — a tracking library that still fires a request (even a minimal "user declined" ping with a persistent ID) on decline is a violation, not a compliant opt-out. A widget like Headway that's loaded **unconditionally** for all admin users (no setting to disable it) counts as phoning home even though it's a "changelog" widget, because it establishes an unrequested connection to a third party for every admin page load.

**Why it closes plugins:** WP.org treats any non-consensual data collection as a privacy violation regardless of how small the payload is, and it's often a legal requirement (GDPR-class regulation) in the jurisdictions where users run WordPress.

**Fix:** Make tracking strictly opt-in (default OFF), and ensure the decline/skip path makes **zero** network requests, not just a lighter-weight one. For unconditionally-loaded third-party widgets (Headway, etc.), either remove them, gate them behind an explicit opt-in setting, or document + get genuine consent before the first load.

---

## 11. Missing Sanitization on `register_setting()`

**What it is:** A `register_setting()` call with no `sanitize_callback`, or one that receives a raw settings-array value straight from user config without ever pointing to an actual sanitizer.

**Detect:**
```bash
grep -rn "register_setting(" PLUGIN_PATH --include=*.php -A3
```

**Confirm:** For each call, trace whether the third argument (or its `sanitize_callback` key) resolves to a real WP sanitization function (`sanitize_text_field`, `absint`, `sanitize_email`, a custom callback that itself sanitizes) — an empty string, `null`, or a callback that just returns the value unchanged is a finding.

**Why it closes plugins:** Unsanitized settings are a direct stored-XSS / data-integrity risk the moment they're echoed anywhere.

**Fix:**
```php
register_setting(
    'plugin_settings_group',
    'plugin_option_name',
    array(
        'type'              => 'string',
        'sanitize_callback' => 'sanitize_text_field',
    )
);
```
Pick the sanitizer that matches the actual data type (`absint` for integers, `sanitize_email`, `esc_url_raw` for URLs, a custom callback for arrays/JSON that sanitizes every leaf value).

---

## 12. Changing Global Behaviour

**What it is:** Filters/actions or `define()` calls that alter WordPress-wide behavior rather than something scoped to the plugin's own context — global `clean_url` filters, forcing `WP_NETWORK_ADMIN`/`WP_USER_ADMIN` constants, redefining core function behavior.

**Detect:**
```bash
grep -rn "add_filter(\s*['\"]clean_url\|add_filter(\s*['\"]the_content\|add_filter(\s*['\"]wp_kses" PLUGIN_PATH --include=*.php -B2 -A10
grep -rn "define(\s*['\"]WP_NETWORK_ADMIN\|define(\s*['\"]WP_USER_ADMIN\|define(\s*['\"]WP_DEBUG" PLUGIN_PATH --include=*.php
```

**Confirm:** Is the filter callback scoped (checks `$tag`, post type, current screen, a plugin-specific marker) before altering the value, or does it apply unconditionally to every URL/post/request on the site regardless of origin?

**Why it closes plugins:** An unscoped global filter or a forced core constant can corrupt unrelated output or force the whole site into an unintended admin context — effects far outside what the plugin should control.

**Fix:** Add an early-return guard so the filter only modifies values it actually owns (e.g. check for the plugin's own marker string before touching a URL), and never force security-relevant WP constants (`WP_NETWORK_ADMIN`, `WP_USER_ADMIN`) — if multisite/user-admin context is genuinely needed, use the proper conditional functions (`is_network_admin()`, `is_user_admin()`) instead of defining the constants yourself.

---

## 13. HEREDOC / NOWDOC Syntax

**What it is:** Any `<<<TAG ... TAG;` block, even for CSS/HTML strings.

**Detect:**
```bash
grep -rn "<<<[A-Z_]*$" PLUGIN_PATH --include=*.php
```

**Confirm:** Any match is a finding — there's no compliant use of HEREDOC in a submitted plugin; the concern is that it defeats automated escaping-vulnerability scanners, not the syntax's validity.

**Why it closes plugins:** HEREDOC blocks are a blind spot for the automated security scanners WP.org relies on — unescaped variables inside them can hide real XSS vulnerabilities from review.

**Fix:** Convert to standard concatenation for short strings, or `ob_start()`/`ob_get_clean()` output buffering for longer HTML/CSS blocks (making sure the buffer is always closed — see Category 21).

---

## 14. Allowing Direct File Access (Missing ABSPATH Guard)

**What it is:** Any executable PHP file (function calls, class instantiation, includes — not just class/function *definitions*) reachable by requesting its path directly in a browser, with no `ABSPATH` check.

**Detect:**
```bash
for f in $(grep -rl "^<?php" PLUGIN_PATH --include=*.php); do
  head -5 "$f" | grep -q "ABSPATH" || echo "MISSING: $f"
done
```
Then, for each `MISSING` file, check if it actually contains top-level executable code (not just `class`/`function` definitions with no calls outside them) — those are the real findings.

**Confirm:** A file that only declares a class/function with no executable code outside those declarations is low-risk even without the guard, but still flag it — WP.org expects the guard on every PHP file regardless.

**Why it closes plugins:** Direct access to an executable file bypasses all of WordPress's normal request lifecycle, authentication, and capability checks.

**Fix:** Add immediately after the opening `<?php` tag (after any namespace declaration):
```php
if ( ! defined( 'ABSPATH' ) ) exit; // Exit if accessed directly
```

---

## 15. Missing `Requires Plugins` Header for Detected Dependencies

**What it is:** A plugin whose slug or code clearly depends on another WP.org plugin (most commonly WooCommerce) but doesn't declare that dependency via the WP 6.5+ `Requires Plugins` header.

**Detect:**
```bash
grep -n "Requires Plugins:" PLUGIN_PATH/*.php
grep -rln "class_exists(\s*['\"]WooCommerce\|WC()\|is_woocommerce" PLUGIN_PATH --include=*.php | head -1
```

**Confirm:** If the dependency check exists in code but the header is missing or doesn't list the dependency's WP.org slug, it's a finding.

**Why it closes plugins:** Without the header, WordPress can't prevent activation before the dependency exists, leading to fatal errors on activation for users who don't have it installed yet — this isn't usually a hard closure trigger by itself but is flagged in every review that detects it.

**Fix:** Add to the main plugin file header:
```
Requires Plugins: woocommerce
```
(comma-separated WP.org-formatted slugs for each detected dependency).

---

## 16. Including Libraries Already Bundled in WordPress Core

**What it is:** Shipping a full copy of a library WordPress core already includes and registers (jQuery, jQuery UI components, PHPMailer, SimplePie, etc.) instead of using the core-registered version.

**Detect:**
```bash
grep -rln "jquery-[0-9]\|jQuery v[0-9]\|jquery\.min\.js" PLUGIN_PATH --include=*.js -i | grep -v node_modules
```

**Confirm:** Check the file is a *complete* copy of a core-bundled library (not a small plugin/extension that legitimately needs local bundling because core doesn't ship it, e.g. a single jQuery UI widget core doesn't include).

**Why it closes plugins:** Duplicate copies of core libraries bloat every page load and can conflict in version/behavior with the core-registered copy other plugins expect.

**Fix:** Remove the bundled copy; enqueue the core handle instead (`wp_enqueue_script( 'jquery' )`, etc.) and declare it as a dependency of the plugin's own scripts via `wp_enqueue_script( 'my-script', ..., array( 'jquery' ), ... )`.

---

## 17. Writing Data to Disallowed or Incorrect Locations

**What it is:** Writing to WP core directories, another plugin's folder, the plugin's *own* folder, or any hardcoded path — instead of the database (Settings API) or a runtime-resolved uploads-directory path.

**Detect:**
```bash
grep -rn "file_put_contents\|fwrite\|fopen(.*['\"]w\|copy(\|rename(" PLUGIN_PATH --include=*.php -B3 -A3 | grep -B5 -A5 "WP_PLUGIN_DIR\|wp-content/plugins\|__DIR__\|plugin_dir_path"
```

**Confirm:** Writing inside `wp_upload_dir()`'s resolved path is compliant. Writing to `WP_PLUGIN_DIR`, another plugin's basename, or the plugin's own directory — especially overwriting **executable PHP source** — is a finding regardless of intent (auto-updaters that patch their own PHP files this way are a repeat offender).

**Why it closes plugins:** Plugin/core directories are wiped on every update and are frequently read-only on managed hosts; and writing executable PHP into any plugin folder from a running request is a remote-code-execution-shaped pattern reviewers treat as a hard blocker.

**Fix:** Persist configuration via the Settings API / `update_option()`. For actual file output (exports, generated assets, logs), resolve the path at runtime with `wp_upload_dir()`, create a plugin-slug-named subfolder there, and protect it from direct access if the contents aren't meant to be public (an `index.php` stub or a `.htaccess` deny rule).

---

## 18. Unescaped Callback Return Values (Shortcodes / Content Filters)

**What it is:** A shortcode handler or a filter callback on `the_content`/`the_title`/similar that returns HTML built from stored or user-supplied data without escaping each interpolated value.

**Detect:**
```bash
grep -rn "add_shortcode(" PLUGIN_PATH --include=*.php -A2
```
Then open each shortcode's handler function and check every interpolated variable in the returned string.

**Confirm:** A value that's escaped where it's ultimately echoed (inside the returned string, not just when originally saved) is compliant. A raw `$header . $value . $footer` concatenation with no `esc_html`/`esc_attr`/`wp_kses_post` on the dynamic parts is a finding.

**Why it closes plugins:** WordPress echoes the callback's return value directly wherever the shortcode/filter is used — this is exactly as dangerous as an un-escaped direct `echo`.

**Fix:** Wrap every dynamic value with the escaping function matching its output context — `esc_html()` for text nodes, `esc_attr()` for HTML attributes, `esc_url()` for URLs, `wp_kses_post()` only if the value is meant to contain a deliberately-limited HTML subset.

---

## 19. i18n — Text Domain Doesn't Match Plugin Slug

**What it is:** `esc_html__()`/`__()`/`_e()` etc. calls using a text domain string that doesn't match the plugin's actual WP.org slug (often a leftover from a rename, a copied boilerplate, or a shared internal domain across a suite of plugins).

**Detect:**
```bash
grep -rohE "__\(\s*['\"][^'\"]*['\"]\s*,\s*['\"][a-z0-9-]+['\"]" PLUGIN_PATH --include=*.php | grep -oE "[a-z0-9-]+['\"]$" | sort -u
```
Compare the resulting domain(s) against the plugin's actual slug (folder name / `Text Domain:` header).

**Confirm:** Any domain string that isn't the plugin's own slug is a finding, even if it's a domain used by another of the developer's own plugins.

**Why it closes plugins:** Community translators work per-slug via WP.org's translation tools; a mismatched domain means the plugin's strings are never actually translatable through those tools.

**Fix:** Global find/replace the incorrect domain string with the plugin's actual slug across every gettext call **and** the `Text Domain:` header — do this as one atomic change across the whole plugin so nothing is left half-migrated.

---

## 20. i18n — Variables or Defines Used as Text/Context/Domain Parameters

**What it is:** Passing a variable, constant, or function call (instead of a literal string) as the text, context, or domain argument to a gettext function (`__($var, 'domain')`, `__('text', $domain)`, `_n_noop($computed_string, ...)`.

**Detect:**
```bash
grep -rnE "__\(\s*\\\$|_e\(\s*\\\$|_x\(\s*\\\$|_n\(\s*\\\$|_n_noop\(\s*[^'\"]" PLUGIN_PATH --include=*.php
grep -rnE "__\([^)]*,\s*\\\$[a-zA-Z_]+\s*\)" PLUGIN_PATH --include=*.php
```

**Confirm:** The translation-string parser reads source statically without executing it — any non-literal argument is unreadable to it regardless of what the variable resolves to at runtime, so every match here is a real finding.

**Why it closes plugins:** Strings hidden behind variables are invisible to the WP.org translation platform, so the plugin can never actually be community-translated for those strings.

**Fix:** Replace with a literal string, using `printf`/`sprintf` with a `/* translators: %s: ... */` comment for any dynamic portion:
```php
printf(
    /* translators: %s: First name of the user */
    esc_html__( 'Hello %s, how are you?', 'plugin-slug' ),
    esc_html( $user_firstname )
);
```
Domain arguments must also always be the literal slug string, never `$plugin_slug` or similar.

---

## 21. Composer Used but `composer.json` Not Included

**What it is:** Evidence of Composer-managed dependencies (a `vendor/` directory, autoloaded classes, Composer-style namespacing) without the `composer.json` that describes them shipped in the plugin.

**Detect:**
```bash
test -d PLUGIN_PATH/vendor && ! test -f PLUGIN_PATH/composer.json && echo "MISSING composer.json"
```

**Confirm:** Only a finding if `vendor/` (or clear PSR-4 autoloading) is present without the manifest — a plugin with no Composer usage at all doesn't need one.

**Why it closes plugins:** `composer.json` is small, low-risk to include, and is exactly the kind of "how was this built" transparency Guideline 4 asks for — omitting it removes reviewability of the dependency tree.

**Fix:** Include the actual `composer.json` (and ideally `composer.lock`) used to build the shipped `vendor/` directory, even if it's only used for development-time dependency management.

---

## 22. Unclosed `ob_start()`

**What it is:** An `ob_start()` call with no matching `ob_get_clean()`/`ob_end_flush()`/equivalent in the same logical flow, in a WordPress request lifecycle where hooks from other plugins/core can run between the two calls unpredictably.

**Detect:**
```bash
grep -rn "ob_start(" PLUGIN_PATH --include=*.php -A1 -B1
```
For each hit, trace the function to find its matching close — if the function returns, throws, or hits an early `exit`/`die`/`wp_die()` before reaching the close, or if the close is genuinely absent, it's a finding.

**Confirm:** A buffer opened and closed within a template-include pattern that's reliably paired (documented pairing, single responsibility function) is fine; a buffer opened globally (e.g. on `init`) intended to be closed "somewhere later" without a guaranteed corresponding call is the violation.

**Why it closes plugins:** WordPress's shared hook execution model means a misaligned buffer stack from one plugin can corrupt output for the whole page, not just that plugin's own output.

**Fix:** Ensure every `ob_start()` has a guaranteed matching close in the same function scope, including all early-return/exception paths (wrap in try/finally if the function has multiple exit points). For whole-response modification since WP 6.9, prefer the core template-enhancement output buffer API instead of a manual global buffer.

---

## 23. Changing Active Plugins Without User Action

**What it is:** Code that activates or deactivates another plugin (most commonly auto-installing a dependency like WooCommerce) without the user explicitly clicking to do so — especially via an AJAX/REST endpoint missing nonce or capability checks.

**Detect:**
```bash
grep -rn "activate_plugin(\|deactivate_plugins(\|install_plugin\|Plugin_Upgrader" PLUGIN_PATH --include=*.php -B5 -A10
```

**Confirm:** Trace the calling endpoint back to its registration (`add_action('wp_ajax_...')`, REST route). Check: is there a `check_ajax_referer()`/nonce check? Is there a `current_user_can()` capability check? Is the endpoint reachable when `wp_ajax_nopriv_*` is also registered (i.e. unauthenticated)? Any missing check on a plugin-activation endpoint is a **severe** finding — this is remote unauthenticated plugin installation.

**Why it closes plugins:** Silently installing/activating other software, especially via an endpoint any visitor can hit, is both a guideline violation (user consent) and a critical security vulnerability.

**Fix:** Never auto-install/activate silently. Prompt the user with an explicit "Install & Activate WooCommerce" button that itself triggers the standard WP installer flow with proper nonce + `current_user_can( 'install_plugins' )` checks, or better, use the WP 6.5+ Plugin Dependencies header (Category 15) and let core handle the prompt.

---

## 24. Determine Files and Directories Locations Correctly

**What it is:** Hardcoded paths like `ABSPATH . 'wp-content/plugins/woocommerce/...'` instead of the constants/functions WordPress provides for this.

**Detect:**
```bash
grep -rn "wp-content/plugins\|wp-content/themes" PLUGIN_PATH --include=*.php
```

**Confirm:** Any literal `wp-content/...` string concatenation is a finding — hosts frequently rename or relocate this directory, and hardcoding breaks on all of them.

**Why it closes plugins:** Assuming the default directory structure breaks the plugin on a meaningful fraction of real-world WordPress installs.

**Fix:**
```php
// Instead of: ABSPATH . 'wp-content/plugins/woocommerce/woocommerce.php'
WP_PLUGIN_DIR . '/woocommerce/woocommerce.php'
// Instead of: ABSPATH . 'wp-content/'
WP_CONTENT_DIR . '/'
// For the plugin's own path: plugin_dir_path( __FILE__ )
// For the uploads dir: wp_upload_dir()
```

---

## 25. Including an Update Checker / Interfering With Core Updates

**What it is:** A third-party update-checker library (commonly Appsero's `Updater` class) that filters `pre_set_site_transient_update_plugins` or `plugins_api` to source plugin updates from somewhere other than WordPress.org.

**Detect:**
```bash
grep -rln "pre_set_site_transient_update_plugins\|plugins_api_filter\|class Updater" PLUGIN_PATH --include=*.php
```

**Confirm:** Any hit is a finding for a plugin distributed through WordPress.org — WP.org hosting *is* the update mechanism; plugins may not phone home for updates or override the core updater's data with third-party information.

**Why it closes plugins:** Overriding update data undermines the security guarantee that WP.org-hosted plugins only ever update from WP.org's own reviewed releases.

**Fix:** Remove the custom updater entirely (both the transient filter and the `plugins_api` filter). If update notifications/changelogs matter to the developer, that's a marketing/support-channel concern outside the plugin's shipped code, not something the plugin itself should implement.

---

## 26. Other Possible Issues (Ad Hoc Security Findings)

**What it is:** Everything that doesn't fit a named category above but is still a real security/reliability issue a careful reviewer would flag — recurring patterns across audited plugins include:
- **Unvalidated input used to build a dynamic option/transient name** (`wp_sprintf('plugin_%s_notice', $notice)` fed straight from `$_REQUEST`), allowing arbitrary-namespaced option/transient creation.
- **Unbounded/attacker-controlled cache keys** in `set_transient()` fed from public AJAX input, allowing transient-storage exhaustion or cache poisoning.
- **Dynamic method dispatch from request input** (`$this->{'action_' . $action}($request)`) with no allowlist, letting a caller invoke any matching method name.
- **`get_transient()` result used without a false-check**, causing warnings/undefined-behavior on cache misses.
- **REST routes with weak or missing `permission_callback`.**

**Detect:**
```bash
grep -rn "wp_sprintf(\|sprintf(" PLUGIN_PATH --include=*.php | grep -i "option\|transient"
grep -rn "set_transient(" PLUGIN_PATH --include=*.php -B5 | grep -i "REQUEST\|_POST\|_GET"
grep -rn "\$this->{" PLUGIN_PATH --include=*.php
grep -rn "register_rest_route(" PLUGIN_PATH --include=*.php -A6 | grep -B6 "permission_callback.*__return_true\|permission_callback.*=>\s*null"
```

**Confirm:** Trace each match to its actual input source — a hardcoded/internal value feeding the same function is not a finding; only genuinely request-controlled input is.

**Why it closes plugins:** These are exactly the class of issue automated scanners miss (they're logic bugs, not syntax patterns) but that gives an attacker real capability — arbitrary option writes, cache poisoning, or method-confusion RCE-adjacent bugs.

**Fix:** Allowlist/validate any request-derived value before it's used to build a dynamic identifier (`array_key_exists($notice, ALLOWED_NOTICES)` before using it in an option name). Always false-check `get_transient()`/`get_option()` results before dereferencing. Replace dynamic `$this->{$method}()` dispatch with an explicit `switch`/allowlisted map. Every REST route needs a real `permission_callback` — never `__return_true` for anything that reads/writes non-public data.
