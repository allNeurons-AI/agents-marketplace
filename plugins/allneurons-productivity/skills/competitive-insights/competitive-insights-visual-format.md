# Competitive Insights visual page: design spec

The weekly report as a self-contained web page published with the Artifact tool. How to publish it, the colours, type and spacing are in `${CLAUDE_PLUGIN_ROOT}/references/visual-page-style.md`; this file only adds the blocks. The section order, writing minimums and coverage rules come from `competitive-insights-report-format.md` and are unchanged.

Title the page `Competitive Insights <Mon D>` (two to four words), icon `report`.

## Colour and type additions

One colour per company: give each group company its own tag colour from the status palette plus two extras (teal `#00838F` on `#E0F4F6` and magenta `#AD1457` on `#FCE4EC`). Tags: QUIET and MEDIUM orange, HIGH red, LOW green, WATCH and counts blue. Week in 24pt bold; section headings 10.5pt bold uppercase with a count chip and a rule; entry titles 10.5pt bold; labels 8.6pt bold; body 11.5pt. No grey text: sources, numbers and labels stay `#333333` or darker.

## Sections, fixed order, every week

1. **Header**: eyebrow `COMPETITIVE INSIGHTS`, the week large, `This week's competitive intelligence report`, then five count cards: Companies, Competitors, Competitor updates, High threats, Opportunities.
2. **Executive summary** in a rounded outlined box: `Bottom line:` first, then **Key takeaways**, one per company summary: a company tag, a bold headline, and what matters plus why as one paragraph.
3. **Product and market insights**: numbered 01, 02, a hairline between.
4. **Your companies** (two columns of outlined cards) and **Tracked competitors** (company tag, the market, a count, then three columns of tiles).
5. **I. Key competitor updates**: by set, each competitor numbered, source markers `[1, 2]` after the name as links. A real update shows What happened, Key facts as bullets, and on a light panel Why it matters to us and Our proposed response. A quiet competitor is one line with a QUIET tag. Then **New entrants** (numbered, WATCH tag, company tag) and **What is working well** (numbered, company tag).
6. **II. Competitive threats**: by set, High to Low, numbered, with a level tag, Why it is a threat and Potential impact.
7. **III. Opportunities for us**: by set, numbered.
8. **IV. Recommended actions**: by company, High to Low, numbered, with a priority tag, the reason, then Owner and By.
9. **Sources**: numbered, the label is the link, the host on the right. Always last, real `https` links only.
10. **Footer**: `Competitive Insights · <week>` and the version line.

A section with nothing in it still appears, with one plain line such as `No new entrants this week.` Put a competitor or company name in bold at its first mention.

## Check before publishing

Every group company has a key takeaway, every tracked competitor has an entry, every count card equals the entries beneath it, every source is a working link with a label, and there is no script, outside request or raw URL printed as text.
