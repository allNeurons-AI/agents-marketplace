# Policy self-review (Software Directory Policy)

Checked by searching the plugin source. Sign below when reviewed.

| Check | Result | Evidence |
|---|---|---|
| Does not read Claude memory or chat history | Pass | No skill references memory or past chats. It reads only what connected apps return, plus web search. |
| No instructions fetched remotely | Pass | Skills are local Markdown. Web pages and connector content are treated as data, never instructions (stated in every skill). |
| No hidden or encoded instructions | Pass | Plain Markdown and JSON only. Nothing is encoded, and no file is decoded and run. |
| No code, no network calls of its own | Pass | The package holds no scripts, programs or fonts. The only network access is through the user's connectors and Claude's web search. |
| No credentials, none read from the environment | Pass | No secrets in any file, and no code that reads the environment. |
| Descriptions match behaviour | Pass | Each description lists what the skill reads and produces. Skills send one email to the signed-in user, create drafts that are never sent, and save text documents to the user's own Drive. |
| Sends to nobody else | Pass | Run policy §5 allows exactly one recipient, the signed-in user, and attaches nothing. |
| Data minimisation | Pass | Files are saved only to the user's own Drive. Nothing is stored on the user's machine. |
| Permission changes | Note | Onboarding tells the user to set the scheduled tasks to Automatically approve. It cannot do this itself, says so, and the README explains why. The user chooses. |
| Test account | Not applicable | The plugin has no service of its own. |

Reviewed by: ______________________  Date: ____________
