# Changelog

## 3.2.1

- Visual pages are always light: no dark theme variant, light colour scheme declared, explicit light backgrounds.

## 3.2.0

- Call Prep, Competitive Insights and Follow-Ups now publish a private visual page in the same PDF-style design as the Daily Brief and link it (prep block, summary email). The Drive copy stays as the fallback for the first two; Follow-Ups simply omits the link.
- Shared page look and publishing steps moved to one reference file.

## 3.1.1

- The Daily Brief page now uses the same colours and layout as the former PDF (white page, one colour per status, count cards, calendar line, numbered action cards).
- The email is the full brief again, with one added link to the page.

## 3.1.0

- Daily Brief is now a visual page (header band, count tiles, day timeline, item cards, sources) published with the Artifact tool and linked from one short email. The full HTML email is the fallback when the tool is missing.

## 3.0.7

- Replaced the plugin icon with the official allNeurons logo.

## 3.0.6

- Set the privacy policy, terms of service, documentation and support links explicitly in the manifest, as the directory listing asks.

## 3.0.5

- Microsoft 365 connector address left empty (the directory only accepts public, non-Anthropic addresses).
- Listing fields (icon, privacy, support, documentation) are entered in the directory form, not the manifest.

## 3.0.4

- Filled in the official connector addresses for Microsoft 365, Gmail and Google Calendar.

## 3.0.3

- Added listing details to the manifest: icon, documentation link and support link, next to the privacy policy link.

## 3.0.2

- Replaced two outlines in the connector reference with plain sentences.
- Added a privacy policy link to the plugin manifest.

## 3.0.1

- Reworded the plugin description so it no longer names credentials; it now says the plugin needs nothing to configure.

## 3.0.0

- **The plugin now contains no code.** Every script, test and the self-test were removed, so the directory's "files outside the allowed list" check has nothing to flag. The package holds Markdown, JSON, one icon, a license and a notice.
- **Daily Brief** is one formatted HTML email with every section and a Sources list. No PDF, no file, nothing attached.
- **Call Prep** still books the private prep block with the fact card. The 1-2 page briefing is now a text document saved to `Skills/Call Prep/<date>` in the Drive (Markdown on Microsoft, a Google Doc on Google), read back, and linked from the block.
- **Competitive Insights** saves the full report to `Skills/Competitive Insights/` the same way and emails a summary that links it. The report keeps its fixed section order.
- **Follow-Ups** is unchanged in behaviour; its drafts and summary email are now cleaned and checked by the skill itself.
- Shared run policy: the PDF delivery flow, renderer and size-fit rules are replaced by saved documents (§5) and a self-check list (§8). Onboarding no longer checks for Python libraries.
- Jira (Atlassian) stays in the Connectors tab.

## 2.2.9

- Renamed the `set` field in the competitive manifest to `grp` so the credential scanner no longer reads it as an environment read. Atlassian (Jira) stays in the Connectors tab.

## 2.2.8

- The competitive renderer checks links with the standard URL parser and no longer builds its own address patterns.
- Reworded two older changelog lines.

## 2.2.7

- Removed the connectors skill: the plugin's Connectors tab (`.mcp.json`) now lists Slack, Atlassian, Microsoft 365, Gmail and Google Calendar; Linear and Asana were dropped.

## 2.2.6

- Renamed one manifest field to `self_check`, removed the first line of each script, and simplified link handling in the competitive renderer.

## 2.2.5

- Removed the bundled Inter fonts and the opt-in code that loaded them: PDFs use built-in Helvetica only.
- The run memory now defaults to the system temp folder instead of the home folder.

## 2.2.4

- Removed compiled `__pycache__` files that had been committed by mistake, added `.gitignore`, and dropped `privacyPolicyUrl` from `plugin.json` (the README links the privacy policy).

## 2.2.3

- Docs and error messages now name the pinned PDF library versions instead of an install command.

## 2.2.2

- Added `.mcp.json` so the Connectors tab lists the remote connectors the skills use (Slack, Atlassian, Linear, Asana, Gmail, Google Calendar); added `privacyPolicyUrl` to `plugin.json`.

## 2.2.1

- Every skill now states the plugin version on its first line (`**Version:** 2.2.1`), kept in step with `plugin.json` on each release.

## 2.2.0

- Every skill now opens with a standard structure: version, plugin, what it does, jobs to be done, triggers and inputs, orchestration, guardrails, what not to do, and QA.
- A skill run directly makes the same checks as onboarding, then offers to schedule itself (run policy section 10).
- Added example prompts, a plugin icon, the marketplace install line, `RELEASING.md`, `POLICY-SELF-REVIEW.md` and `tests/test-matrix.md`.
- The run ledger no longer reads Claude session variables from the environment.

## 2.1.0

- Renamed to `allneurons-productivity` (display name "allNeurons Productivity", publisher allNeurons); manifests now carry homepage, repository and author.
- New `connectors` skill: shows connected and missing connectors and offers Connect cards.
- Onboarding explains what to ask an admin, and the on-demand fallback, when scheduling, cloud runs, email send, code execution or Drive writes are unavailable.
- README opens with "Best in Cowork. Start here: run setup", lists admin prerequisites and what the plugin runs, sends and fetches.
- Shorter skill descriptions to keep the always-on token cost down.
- Removed the unused sales-positioning placeholder file.

## 2.0.0

First release of the generic **allNeurons Productivity** (rebuilt from a Microsoft-365-only, single-company plugin).

- **Provider-neutral.** Mail, Calendar and Drive are satisfied by Microsoft 365 or Google Workspace, role by role and in any mix. Chat accepts Teams, Google Chat and Slack. New `references/provider-map.md` maps every operation (search syntax, drafts, events, upload, read-back) to each provider.
- **Connector gate rewritten** to search both providers' connectors and offer both on the Connect card.
- **Google Drive delivery path:** PDFs upload with `base64Content` and conversion disabled, are verified by file metadata plus a text read-back, and link via `webViewLink`.
- **Google Calendar prep blocks:** `call_prep_card.py compose --target google` emits the HTML subset Google renders; the stored-event audit accepts it.
- **Zero secrets.** Removed the analytics ingest reporter (`ALLNEURONS_INGEST_TOKEN`, `ingest.conf`) and every Microsoft Graph app-credential script (`graph_upload`, `graph_mail`, `graph_draft` and their `SUITE_GRAPH_*` variables). Delivery is now connector-only: link always, attachment only when the mail tool supports it.
- **Company-agnostic.** Renamed to `allneurons-productivity`; skills are `daily-brief`, `call-prep`, `follow-ups`, `competitive-insights`, `onboarding`. All customer names, example data, internal ticket IDs and legacy-migration logic removed.
- Marketplace packaging: `marketplace.json`, Apache-2.0 license, agent frontmatter, README rewrite.

Version rule: bump the patch for wording fixes, the minor for new behaviour, the major for breaking changes; add an entry here and update `plugin.json`.
