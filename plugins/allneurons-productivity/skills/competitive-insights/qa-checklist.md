# Competitive Insights QA checklist

- [ ] Connector gate passed before anything else; weekday guard applied to a scheduled run only.
- [ ] Profile read (or rebuilt, with no question asked) from `Skills/Competitive Insights/profile.md`; nothing hard-coded.
- [ ] **Group discovery ran:** tenant directory domains, 60-day domain census and web verification; the group lists the user's own company, the parent and every sibling / subsidiary / brand found; each has its own competitor set; the coverage note says which were found and how.
- [ ] **No question or pop-up of any kind** was shown to the user, on a manual or a scheduled run.
- [ ] One batched research pass; dates verified; every claim sourced from this run.
- [ ] One entry per tracked competitor (quiet allowed); new entrants listed, not silently tracked.
- [ ] Report saved to the Drive and read back (first heading and last line present); the email carries the verified link only.
- [ ] Email written in the fixed shape, sent once with `bodyType: "html"` and nothing attached, then read back (no visible tags).
- [ ] Closing line names the plugin version and the address.
- [ ] Failure path: any unfinished run sent `[Failed] Competitive insights — ...` with the verbatim error.

- [ ] **Depth and clarity.** Every update says who did what and when, with at least one date, price, number or named customer. A reader who has never heard of the company understands each paragraph on its own. No abstract filler words; any term of art is explained in the same sentence.
- [ ] Executive summary opens with a bottom line in one or two sentences, then full-sentence takeaways that each name a company and a fact.
- [ ] Every update with real news has key facts and a proposed response; every action has an owner and a date where one is clear.

- [ ] **Order and look.** Header and stat line → Executive summary (bottom line, then key takeaways each tagged with its company) → Product and market insights (01, 02 ...) → Your companies → Tracked competitors → I. Key competitor updates (with New entrants and What is working well) → II. Competitive threats → III. Opportunities for us → IV. Recommended actions → Sources last. Entries are numbered, statuses are tags, a quiet competitor is one line, every label is bold, no grey text.
- [ ] **The email opens with where the report is** (link and folder), then Executive summary and Competitive threats only; nothing is attached.

