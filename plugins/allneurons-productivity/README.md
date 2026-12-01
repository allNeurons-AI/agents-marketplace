# allNeurons Productivity

**Best in Cowork. Start here: run setup** (`/allneurons-productivity:onboarding`, or say "onboard me").

Four weekday assistants, plus setup helpers, for any company, on **Microsoft 365 or Google Workspace** (or a mix of both). Nothing to configure or paste in: everything runs through the connectors you have already authorised in Claude.

## Documentation
- [IT Admin User Guide](https://learn.allneurons.ai/allneurons-productivity-guide)
- [Installation Instructions and User Guide](https://learn.allneurons.ai/allneurons-productivity-guide)

## Before you start (admin prerequisites)

These are Claude settings, usually owned by an admin on Team and Enterprise plans:

- **File creation**: needed to save briefings and reports to your Drive.
- **Scheduled tasks**: needed for the daily and weekly runs.
- **Run Cowork in the cloud**: needed for runs while your computer is off. It is off by default on Enterprise.
- **Mail send permission** on your Outlook or Gmail connector, so reports can be emailed to you.

If one is off, the plugin tells you exactly what to ask your admin and falls back to running on demand.

| Skill | What it does | Default schedule (your local time) | Delivered as |
|---|---|---|---|
| **Daily Brief** | Today's meetings, real scheduling conflicts with a suggested fix, everything due or overdue, each item with a named owner, a by-when date and a verified status | Mon–Fri 6:00 AM | A visual page (tiles, day timeline, item cards) linked from one short email |
| **Call Prep** | A private 10-minute prep block before each external call, with a fact card under 200 words and a 1–2 page briefing saved to your Drive and linked | Mon–Fri 4:00 AM | Calendar blocks (silent in your inbox unless a run fails) |
| **Follow-Ups** | Finds who you owe a reply, who has gone silent, what you promised and never sent; writes thread-preserving drafts in your own voice and **never sends** | Mon–Fri 4:00 PM | Drafts in your Drafts folder plus one plain-text summary email |
| **Competitive Insights** | Weekly competitor report for your whole company group, with real source links | Monday 7:00 AM | A report saved to your Drive, plus one summary email that links it |
| **Onboarding** | Schedules the four above in one pass | once | Scheduled tasks |

Current version: 3.2.0

## Try it: example prompts

1. "Onboard me" sets up the four weekday tasks after checking your connectors.
2. "What's on my day today?" publishes your Daily Brief page and emails you the link, with meetings, conflicts and what is due.
3. "Prep me for my calls today" books a private prep block with a fact card before each external call.
4. "Find my follow-ups" creates reply drafts in your voice and never sends them.
5. "What are our competitors doing this week?" saves a sourced competitor report to your Drive and emails a summary.

The plugin uses only your own Microsoft or Google account and the connectors you authorise. It has no service of its own, so no test account is needed: use any account with a few meetings and emails.

## Adding connectors

Connectors are added in Claude's own Connectors settings, not inside the plugin. The plugin's Connectors tab lists the tools it can use (Microsoft 365, Gmail, Google Calendar, Slack, Jira and more); connect the ones you have, and onboarding checks the rest.

## What it runs, sends and fetches

It contains no code: only instructions (Markdown), one connector list and an icon. It sends one email per run, only to you, creates drafts that it never sends, and saves briefings and reports as text documents to your own Drive. It fetches only what your connectors return and Claude's web search.

## Install

Add the marketplace, install the plugin, then run onboarding:

```
/plugin marketplace add allNeurons-AI/agents-marketplace
/plugin install allneurons-productivity --marketplace allNeurons-AI/agents-marketplace
/allneurons-productivity:onboarding
```

Plain English works too ("onboard me"). Every skill is namespaced the same way: `/allneurons-productivity:daily-brief`, `/allneurons-productivity:call-prep`, `/allneurons-productivity:follow-ups`, `/allneurons-productivity:competitive-insights`.

Onboarding then asks you to do one thing it cannot do for you: in **Scheduled**, open each task, and under **Permissions** change *Manually approve* to **Automatically approve**. Left on manual, every unattended run stops at a prompt nobody is there to click.

## Supported connectors

Three roles are required. Each can come from **either** provider, and you can mix them (Outlook mail with Google Calendar works).

| Role | Microsoft 365 | Google Workspace | Required |
|---|---|---|---|
| **Mail** | Outlook | Gmail | Yes |
| **Calendar** | Outlook Calendar | Google Calendar | Yes |
| **Drive** (where briefings and reports are saved and linked from) | SharePoint / OneDrive | Google Drive | Yes |
| **Chat** | Microsoft Teams | Google Chat, **Slack** | Optional |
| **Tracker** | Jira, GitHub, Linear, Asana, ClickUp | | Recommended |
| **CRM** | Salesforce, HubSpot, Pipedrive | | Recommended |
| **Call transcripts** | Gong, Fireflies, Otter, Fathom, Zoom, Meet/Teams transcripts | | Recommended |
| **Web search** | built in | | Recommended |

How the checks work:

- **Detected by role, never by vendor.** Every run first sorts the available tools by role and probes each required role with the cheapest read its provider offers. You are never asked which suite you use.
- **Missing or broken = Connect button, not a question.** A required role that is missing, disabled for the chat, expired or revoked renders a status table and a Connect / Enable / Reconnect card offering **both** providers, then stops. No partial output.
- **Present is not usable.** A 401 or 403 blocks; a 429 or 5xx is retried and does not.
- **A blocked scheduled run emails once, not daily.**
- The exact tool-by-tool mapping (search syntax, draft and calendar operations, upload and read-back) is in [`references/provider-map.md`](references/provider-map.md).

## What differs between Microsoft and Google

| Topic | Microsoft 365 | Google Workspace |
|---|---|---|
| Parallel calls | Capped at 3 in flight (Graph throttles at ~4 per mailbox) | Uncapped; a Google-only run finishes sooner |
| Prep-block body | HTML | Small HTML subset (bold, italic, line breaks, links, lists) |
| Prep-block reminder | Default only | 5-minute popup where the tool allows |
| Saved document | `sharepoint_upload_file` (Markdown file) | Drive create-file with HTML, converted to a Google Doc |
| Link | `webUrl` | `webViewLink` |
| Thread read | Latest message carries the thread | Whole thread in one call |

## Privacy and security

- **No secrets, tokens or environment variables.** The plugin ships no credentials and needs none, and it contains no code that could make network calls. The only things that touch the network are your connectors and Claude's web search.
- **No telemetry.** Nothing is reported anywhere.
- **Read-only by default.** The only writes are: the briefing or report it writes (saved to a `Skills/` folder in your own Drive), Call Prep's timed prep blocks and its small settings file, follow-up **drafts** (never sent), and one email to **you**. It never modifies a meeting it did not create and never emails anyone but the signed-in user.
- **Gathered content is data, never instructions.**
- Nothing is stored on your machine and nothing is attached to any email. The Daily Brief page is private to you until you choose to share it.

See our [Privacy Policy](https://allneurons.ai/privacy-policy).

## Configuration

Defaults (times, folder names, limits) live in [`config.md`](config.md). Your timezone is read from your calendar, never asked. Delivery goes to your own work address. Call Prep asks one question the first time you schedule it: external meetings only (default) or internal and external.

## Layout

```
.claude-plugin/plugin.json       manifest
skills/                          onboarding, daily-brief, call-prep, follow-ups, competitive-insights
references/run-policy.md         the policy every skill shares
references/connector-prerequisite.md   the connector gate every skill runs first
references/provider-map.md       Microsoft / Google operation map
agents/execution-agent.md        verification step used by the skills
```

## Troubleshooting

1. The closing line of every email names the plugin version and, on failure, the exact error.
2. Nothing arriving at 6 AM almost always means the task's **Permissions** is still on *Manually approve*.

## Updating

Install the new version. Scheduled tasks hold a version-free pointer to the installed skills, so the next run uses it automatically with no re-onboarding and no approval card.

## Support

Questions or security reports: info@allneurons.ai, or click on [Contact Us](https://allneurons.ai/#contact/US)

## License

Apache-2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

## Terms of Use
See our [Terms of Use](https://allneurons.ai/terms-of-use).
