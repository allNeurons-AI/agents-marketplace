# Daily Brief visual page: design spec

The full brief is one self-contained web page published with the Artifact tool, then linked from the short email. This file says what the page looks like. The facts, the section order and the item rules come from `SKILL.md`; this file only decides how they are drawn.

## 1 and 2. Publishing and look

How to publish the page and the colours, type, spacing and width are in `${CLAUDE_PLUGIN_ROOT}/references/visual-page-style.md`, shared by every skill. This file adds the Daily Brief's own blocks. If the publish fails, send the full email without the link line.

## 3. Page layout, top to bottom

1. **Masthead**: the eyebrow `DAILY BRIEF`, then the date large, then the headline sentence, with `allNeurons Productivity v<X.Y.Z>` in the footer line. No "generated at" time anywhere: the clock the page is built on is not reliably the user's local time.
2. **Count row**: four equal cards, 8 apart, 6 radius, in this order: Needs attention, Conflicts, Due today and overdue, Resolved. A count above 0 takes its status colour (tinted background, number and label in the colour). A zero stays neutral: grey card, grey number.
3. **Today's meetings, first after the counts**: under the section label sits the **calendar line**, a compact day strip with hour ticks and one block per meeting, stacked in lanes where meetings overlap. Upcoming blocks are blue, passed and canceled are grey, overlapping or conflicting meetings are red. The strip spans the earliest start minus an hour to the latest end plus an hour, at least six hours; an all-day event has no place on the strip and appears only in the rows. Then one compact row per meeting: time in a fixed-width column, bold title with the details inline and dimmer, a status chip on the right, a hairline between rows. Order: upcoming, passed, canceled.
4. **Needs attention**: a red dot, the label, a small count pill and a hairline to the right edge, then the cards.
5. **Conflicts and Due today**: same card style, blue edge for conflicts and orange for due. When both are empty, show one quiet line instead: *No scheduling conflicts today · Nothing due today and nothing overdue.*
6. **Worth double-checking**: purple dot and purple card edge. Notes that are not tasks go on white cards with a hairline border, a grey edge bar and italic text.
7. **Resolved**: green edge cards, title and one line. Leave the section out when there is nothing.
8. **Sources**: a numbered list, links in blue.
9. **Footer**: a hairline, then `Daily Brief · <date>` and the version line.

## 4. Action card

Background `#F6F8FA`, 5 radius, a 3 wide coloured bar on the left edge. In order: `01`, `02` and so on in quiet grey before the action; the action as one bold imperative sentence with the status pill at the top right (Open red, Needs confirmation orange, Waiting on grey, Completed green); the topic lead-in in bold and one detail sentence; then OWNER (a named person) and DUE (a real date, or `no stated deadline — flag today`); then SOURCE on its own line, linked, so it never wraps mid-phrase. The wording rules in `SKILL.md` apply unchanged, with no banned vague phrases.

## 5. Email that links to it

The email is the full brief, as before, in `daily-brief-email-format.md`, with one extra line right after the stat line: `Open the full brief with the day timeline` linked to the page. The page is the richer view; the email still holds every section, item and source.

## 6. Check before publishing

- Every section is present in the fixed order and every count tile equals the number of cards beneath it.
- The page has no script, no outside request and no raw URL printed as text.
- Times on the day line match the event records, in the user's local timezone.
- No private content is printed that the brief does not already cite.
