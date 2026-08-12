# wp-guideline-auditor

A portable AI-agent skill that audits a WordPress plugin codebase against the ~26 recurring WordPress.org Plugin Directory **closure** categories — built from real "your plugin has been closed" review emails, not a generic best-practices list.

It produces two files every run — `issues-found.md` and `how-to-fix.md` — and can re-run in verify mode to confirm fixes actually landed.

Every command in this skill is plain `grep`/`find` — no PHP, Node, or WordPress install required for the base audit, so it runs identically across agentic coding tools.

## Install

**Claude (claude.ai / Claude Code):** drop this folder in your skills directory (e.g. `/mnt/skills/user/wp-guideline-auditor/` or your project's `.claude/skills/` folder). Claude will auto-trigger it on relevant requests, or invoke by name: "use wp-guideline-auditor on `<plugin-path>`".

**Kiro IDE:** copy this folder into your workspace's `.kiro/steering/` (as a steering doc) or `.kiro/skills/` if your Kiro version supports skill folders directly. Reference `SKILL.md` at the top of a spec/task when you want Kiro to run the audit.

**Cursor / Windsurf / other agentic tools:** paste `SKILL.md` into a custom mode/rule, or `@`-mention the file in a chat and ask the agent to follow it against a given plugin path. `knowledge/CATEGORIES.md` can be referenced the same way for a narrower single-category check.

**Any tool with terminal access:** the skill only needs `grep`/`rg`, `find`, and a file writer — there's no dependency on a specific agent framework's tool-calling API.

## Usage

```
audit my plugin at <path> for wordpress.org guidelines     → full audit, writes issues-found.md + how-to-fix.md
--verify                                                    → re-scan after fixes, writes verification-report.md
--category=<name>                                           → re-run a single category from knowledge/CATEGORIES.md
```

You can also paste a WordPress.org closure email directly — the skill extracts the confirmed findings from the email and still runs a full scan, since WP.org's own emails note there may be additional issues beyond what's called out.

## Files

- `SKILL.md` — the orchestrator; read this first.
- `knowledge/CATEGORIES.md` — the 26 categories: detect commands, false-positive checks, rationale, fix pattern.
- `knowledge/README_EXTERNAL_SERVICES.md` — `readme.txt` disclosure template + known third-party service reference table.
- `knowledge/REPORT_FORMAT.md` — worked example of the output format.
- `templates/` — blank templates for the three output files.

## Related skills

Pairs well with `wp-standards-checker` (WPCS/PHPCS/PCP mechanical checks) and `wp-trialware-auditor` (deep Guideline 5/6 classification) if you have those installed — this skill defers to them for their specialties and covers the other ~24 closure categories itself.
# wp-guideline-auditor
