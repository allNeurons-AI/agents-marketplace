# Daily Brief — QA checklist

Run top to bottom before the email goes. Any unticked box is fixed first, or reported as a gap in the closing line. This is the same list as SKILL.md "Final check"

## Content
- [ ] Every meaningful open item, commitment and pending response found is in the brief, including undated tracker items.
- [ ] Every pending item traces to a message, ticket or event read this run.
- [ ] Already-done check: nothing is Open without looking at what the user sent themselves; otherwise it is tagged Needs confirmation.
- [ ] Every status reflects a check against the whole batch, not the first mention.
- [ ] Every actionable item names what, who owns it, and by when (no banned vague phrasing).
- [ ] Every claim's source is in the Sources list.
- [ ] Every meeting's start, end and duration match the event record, in the user's local timezone. All-day events say so.
- [ ] The brief says what needs attention and what to do next.

## Delivery
- [ ] The email goes to the user's own address only, exactly once, with nothing attached.
- [ ] The email carries the full brief: every section, every item, and a Sources list.
- [ ] The closing line reads `allNeurons Productivity v<installed version>`.
- [ ] Phase 2 (read phase) ran: shortlisted email threads (≤10) and chat messages (≤8) were opened with `read_resource`; the coverage note states *read N of M*, never a bare "no thread was read".
- [ ] The inbox was listed (no `?` query) and chat swept with `*`.

## Email format
- [ ] Sent with `bodyType: "html"`; the read-back shows formatted text, not visible tags.
- [ ] Today's meetings is first, with one row per meeting.
- [ ] Counts in each heading match the items under it; no placeholder text; no raw URLs.
