# Daily Brief visual page: design spec

The full brief is one self-contained web page published with the Artifact tool, then linked from the short email. This file says what the page looks like. The facts, the section order and the item rules come from `SKILL.md`; this file only decides how they are drawn.

## 1. How to publish it

1. Load the artifact design guidance if the session offers it (the `artifact-design` skill), then follow it for the page contract.
2. Write the page as one HTML file in the working folder. Everything is inline: styles in one style block, no scripts, no outside fonts or images, nothing fetched. Counts and bars are drawn with plain shapes, not a chart library.
3. Publish it with the Artifact tool as a new page titled `Daily Brief <Mon D>` (for example `Daily Brief Nov 30`), icon `calendar`, with one sentence of description. A new page each day keeps every past brief reachable from its own email.
4. The page is private to the user until they share it. Say that once in the final reply. Never share it with anyone else on the user's behalf.
5. Use the link the publish call returns, exactly as given. If the tool is missing or the publish fails, do not retry more than once: fall back to the full HTML email in `daily-brief-email-format.md` and say so in the final reply.

## 2. Look and feel

A clean report page that reads like the former PDF: a coloured header band, a row of count tiles, then one card per item.

- **Palette**: deep navy `#0B2A5B` for the header band and headings, a bright accent blue `#2F6FDE` for links and tile numbers, soft grey `#F4F6FA` for the page behind the cards, white cards with a 1px `#E2E6EE` border and 12px corners. Status colours: green `#1E8E5A` Resolved or Completed, amber `#B7791F` Needs confirmation or due today, red `#C23A3A` Overdue or a hard conflict, blue `#2F6FDE` Open.
- **Type**: the system font stack, body 15px, card titles 16px bold, section headings 13px uppercase with letter spacing in the navy colour, small print 12px grey.
- **Width**: a centred column no wider than 860px with 16px side gutters, so it reads well on a phone. Everything stacks to one column on a narrow screen.
- **Colour is never the only signal**: every status chip also carries its word (Open, Overdue, Resolved, Needs confirmation, Hard conflict).
- Light and dark: define the colours once as named values at the top, give them a dark version under the dark colour preference, and give the page body an explicit background.

## 3. Page layout, top to bottom

1. **Header band** (navy, white text): the headline on the first line, large. Under it, the weekday and date and `allNeurons Productivity v<X.Y.Z>` in small print.
2. **Count tiles**: four tiles in one row, each a large number over a small label: Meetings, Needs attention, Conflicts, Due or overdue. A fifth tile, Resolved, is added when there is one. A tile at zero is drawn in grey, a tile with something in it in its status colour.
3. **Today's day line**: a thin horizontal strip from 7 am to 7 pm with each meeting drawn as a small bar at its real start and end, conflicts drawn in red and overlapping where they overlap. Meetings outside those hours are listed under the strip, not clipped. All-day events sit above the strip as chips.
4. **Today's meetings**: one row per meeting, time range in bold on the left, then title, then attendees and virtual or in-person in grey. Upcoming first, then passed, then canceled in grey with a strikethrough.
5. **Needs attention**: one card per item.
6. **Conflicts**: one card per conflict, with the suggested fix in a tinted box inside the card.
7. **Due today and overdue**: one card per item, with how late it is as a red chip.
8. **Worth double-checking**: cards in amber, and the coverage note as one italic grey line with no owner, date or status.
9. **Resolved**: compact single lines with a green tick, no owner or status.
10. **Sources**: a numbered list at the bottom, each entry a label with a real link where the connector gave one.

Each section keeps its heading and a one-line empty state when it has nothing. The section order never changes.

## 4. Item card

Every actionable card has, in this order: a status chip and the title on one line; the action as one bold imperative sentence; one detail line in normal weight; then a footer row with three labelled fields, Owner (a named person), By when (a real date or `no stated deadline — flag today`) and Source (the label from Sources, linked). The wording rules in `SKILL.md` apply unchanged: a named owner, a date and a verified status on every item, and none of the banned vague phrases.

## 5. Email that links to it

The email is short and sent as in `daily-brief-email-format.md`: the headline, the stat line, a single line `Open the full brief` linked to the page, and the closing footer with the version. It never repeats the cards. See `SKILL.md` Delivery.

## 6. Check before publishing

- Every section is present in the fixed order and every count tile equals the number of cards beneath it.
- The page has no script, no outside request and no raw URL printed as text.
- Times on the day line match the event records, in the user's local timezone.
- No private content is printed that the brief does not already cite.
