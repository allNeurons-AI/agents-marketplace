# Visual page style: shared by every skill's published page

Each skill that publishes a visual page (Daily Brief, Call Prep, Competitive Insights, Follow-Ups) uses this file for how to publish and for the look, and its own `*-visual-format.md` for the blocks. The look is the same as the former PDFs: clean, black on white, colour only where it means something.

## 1. How to publish it

1. Load the artifact design guidance if the session offers it (the `artifact-design` skill), then follow it for the page contract.
2. Write the page as one HTML file in the working folder. Everything is inline: styles in one style block, no scripts, no outside fonts or images, nothing fetched. Counts and bars are drawn with plain shapes, not a chart library.
3. Publish it with the Artifact tool as a new page titled with the skill's own title pattern (for example `Daily Brief Nov 30`, `Call Prep Acme`, `Competitive Insights Nov 30`, `Follow-Ups Nov 30`; two to four words), a plain icon word such as `calendar`, `report` or `mail`, and one sentence of description. A new page per run keeps every past page reachable from its own email or calendar block.
4. The page is private to the user until they share it. Say that once in the final reply. Never share it with anyone else on the user's behalf.
5. Use the link the publish call returns, exactly as given. If the tool is missing or the publish fails, do not retry more than once: use the skill's own fallback and say so in the final reply.

## 2. Look and feel: the same as the former PDF

Clean, black on white, big clear type, generous spacing, colour only where it means something. No logos, emoji, gradients, shadows or header art, and no coloured header band. No full boxes around sections: hairlines and card backgrounds only.

- **Neutrals**: text `#000000` for titles, headline, actions and meeting times; body `#111111`; secondary `#333333` for labels, owner and due values and sources; quiet `#555555` for small labels and the footer, never lighter; hairlines `#EAECEF`; card background `#F6F8FA`; page background `#FFFFFF`. No grey body text.
- **One colour per status, everywhere**: Needs attention and Open are red `#D32F2F` on `#FDECEC`; Conflicts, upcoming meetings and links are blue `#1976D2` on `#E8F1FB`; Due today and Needs confirmation are orange `#E8590C` on `#FFF0E5`; Worth double-checking is purple `#7B3FC4` on `#F3EDFB`; Resolved and Completed are green `#388E3C` on `#EAF4EB`; Waiting, passed and canceled are grey `#9E9E9E` on `#F1F2F4`. The count card, the section dot and the card edge bar for a status always use the same colour. Colour shows only in status pills, card edge bars and the count cards.
- **Type**: Helvetica or the system sans-serif stack. Eyebrow 8.5pt bold uppercase with wide letter spacing in `#333333`; date 30pt bold; headline 16pt regular, no wider than 86%; count numbers 28pt bold with 8pt bold uppercase labels; section labels 10pt bold uppercase; card action 13pt bold; card detail 11.5pt with the topic lead-in in bold; card meta 10pt with the keys OWNER, DUE and SOURCE in 8pt bold uppercase `#555555`; pills 8pt bold uppercase; meeting time 11.5pt bold, title 12pt bold (regular once passed or canceled), details 10pt `#555555`; sources 10pt; footer 8.5pt.
- **Spacing**: use only 4, 8, 12, 16, 24, 32 and 48 units. Eyebrow to date 6, date to headline 8, headline to counts 16, before a section 28, label to first card 12, between cards 8, inside a card 14.
- **Width**: one column, centred, no wider than 720px with 16px side gutters, so it reads on a phone. The four count cards wrap to two by two on a narrow screen.
- **Colour is never the only signal**: every pill carries its word (Open, Needs confirmation, Waiting on, Completed).
- **Light only, always**: the page never switches to a dark theme, whatever the reader's device or viewer is set to. Declare the light colour scheme on the page, give the page, its body and every card explicit light backgrounds and dark text, and write no dark colour variant at all. The white page above is the only look.

