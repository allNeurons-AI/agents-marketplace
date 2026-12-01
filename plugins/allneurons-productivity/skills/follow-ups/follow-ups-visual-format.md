# Follow-Ups visual page: design spec

A self-contained web page published with the Artifact tool that shows the same summary as the email, drawn as cards. How to publish it, the colours, type and spacing are in `${CLAUDE_PLUGIN_ROOT}/references/visual-page-style.md`. The wording, counts and ordering come from `follow-ups-email-format.md` and are unchanged: never rewrite content, only arrange it.

Title the page `Follow-Ups <Mon D>` (two to four words), icon `mail`.

## Blocks, top to bottom

1. **Masthead**: eyebrow `FOLLOW-UPS`, the date large, then the coverage line as one sentence.
2. **Count row**: three cards in this order: New drafts, Still open, Flagged (everything not drafted this run). A count above 0 takes its colour (New drafts blue, Still open red, Flagged orange); a zero stays grey. The numbers equal the subject's counts.
3. **Still open**, oldest first: red edge cards. Each shows `01`, `02`, the contact and topic in bold, one reason line with a real date, then DRAFTED date, `still unsent`, the business days and the priority. Anything unsent 5 or more business days is at the top of the whole page.
4. **New drafts**: blue edge cards, High, then Medium, then Low, every item listed. A cap-overflow item shows `not drafted this run, draft cap reached` instead of the draft line.
5. **Needs your input**: orange edge cards with the one-sentence what happened, the Next line, and the reason and status. Leave out any empty section.
6. **Footer**: a quiet line `Nothing has been sent. Review, edit and send the drafts from your Drafts folder.`, then the version line.

## Rules

Same card style as the Daily Brief: `#F6F8FA` background, 5 radius, a 3 wide coloured edge bar, status pill at the top right. Only drafted items carry the `→` marker. No raw URLs, no attachments, no draft text copied onto the page.
