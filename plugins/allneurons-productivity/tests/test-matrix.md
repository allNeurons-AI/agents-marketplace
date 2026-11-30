# Test matrix

Mark each row Pass or Fail with the date and tester. "Cowork" means desktop or web Cowork.

| # | Surface | Setup | Action | Expected |
|---|---|---|---|---|
| 1 | Claude Code (`--plugin-dir`) | Outlook, Outlook Calendar, SharePoint | `/allneurons-productivity:onboarding` | Tasks created or a clear scheduling message; final table printed |
| 2 | Claude Code | Gmail, Google Calendar, Drive | Run Daily Brief | One email with the whole brief, formatted (no visible tags) |
| 3 | Cowork | Microsoft stack, scheduling on | Onboarding | Four tasks, permissions note shown |
| 4 | Cowork | Google stack, scheduling on | Onboarding, then each skill once | All four skills complete |
| 5 | Cowork | Outlook mail + Google Calendar + Drive | Daily Brief | Mixed providers work; no provider question |
| 6 | claude.ai chat | Any connectors | Onboarding | Says recurring runs need Cowork and names the admin setting; on-demand skills still work |
| 7 | Cowork | Scheduled tasks disabled by admin | Onboarding | Plain message, no partial setup, on-demand fallback offered |
| 8 | Cowork | "Run Cowork in the cloud" off | Onboarding | Tasks created, local-run caveat shown |
| 9 | Any | Mail send blocked | Daily Brief | Brief shown in chat, error stated once |
| 10 | Any | File creation off | Call Prep | Prep block still books; briefing link missing and said so, no crash |
| 11 | Any | Drive write blocked | Call Prep | Exact error stated, summary in chat |
| 12 | Any | Mail connector missing | Any skill | Connect card, run stops, no question |
| 13 | Any | Slack connected | Daily Brief | Chat asks included |
| 14 | Any | Jira connected | Daily Brief | Tickets due or overdue included |
| 15 | Google Drive | Folder creation | Save a briefing | Works as a Google Doc, or fallback chosen; note the tenant |
| 16 | OneDrive | Upload | Save a briefing and read back | Works as a Markdown file, or fallback; note the tenant |
| 17 | Any | Skill run directly, no task exists | Daily Brief | Same checks as onboarding, then one schedule offer |
| 18 | Any | Saturday, scheduled run | Daily Brief | Stops, sends nothing |
| 19 | Any | Saturday, manual run | Daily Brief | Runs for today |
| 21 | Claude Code | Follow-Ups | Run | Drafts created in thread, none sent |
| 22 | Any | Competitive Insights, no profile | Run | Profile built, report saved and linked, one email |
