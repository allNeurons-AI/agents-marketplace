# Call Prep visual page: design spec

A 1 to 2 page executive briefing, opened from the prep block before a call. It is a self-contained web page published with the Artifact tool. How to publish it, the colours, type and spacing are in `${CLAUDE_PLUGIN_ROOT}/references/visual-page-style.md`; this file only adds the blocks. The facts, limits and section rules come from `SKILL.md` Part 5 and are unchanged.

Title the page `Call Prep <Account>` (two to four words), icon `calendar`. The link goes into the prep block body in place of the Drive link.

## Extra styles

Title 30pt bold, `<Person> · <Meeting>`. Context sentence 16pt. Glance cells on `#F6F8FA`, 6 radius, 12 padding, label 8pt bold uppercase `#333333`, value 11pt bold. The outcome box is `#E8F1FB` with a 3 wide `#1976D2` left bar, label 8pt bold uppercase blue, text 13pt bold. Person name 12pt bold with role and company under it in 10pt `#555555`, the reason on the right in 11pt. A `FIRST TIME` tag in 7.5pt bold blue. Bullets 11.5pt with a 2.4 dot and a small source tag in 9pt `#555555` on the same line. Question numbers `01`, `02` in 11pt bold `#555555`.

## Blocks, top to bottom

1. **Masthead**: eyebrow `CALL PREP`, the title, then one sentence on why this call is happening. No "generated at" time.
2. **Call at a glance**: a row of cells, at most three per row on a narrow screen: When, Length, Format, Owner, Last contact. Empty facts are left out. Every basic fact appears here once and never again below.
3. **Desired outcome**: the blue box holding the one outcome in bold.
4. **Who you'll be speaking with**: one row per person, name in bold with role and company under it and one line on why they matter on the right, a hairline between rows, a `FIRST TIME` tag next to anyone new. A decision-maker missing from the invite goes on one line under the list.
5. **What you need to know**: up to 4 bullets with a blue dot, each ending in its source tag.
6. **What you should accomplish**: one bold sentence with a name and a date.
7. **Questions to ask**: 4 to 6 numbered lines.
8. **Risks to watch**: up to 3 bullets with orange dots. Leave the section out when there is nothing real.
9. **Actions and owners**: the same numbered action cards as the Daily Brief (red edge bar, number, action, status pill, OWNER and DUE, SOURCE on its own line). Anything the user still owes goes first.
10. **Sources**: a numbered list, links in blue.
11. **Footer**: a hairline, then `Call Prep · <person> · <time>` and the version line.

## Rules

Two pages at most: cut lines, never shrink type. Never announce a missing fact; leave it out. Never print raw system values; write "still unanswered" or "hasn't confirmed". No logos, emoji, gradients or shadows, and no grey body text.
