# Core design rules

These hold for every type. Worked before-and-after pairs are in [examples.md](examples.md). A project's design system or `docs/design-rules.md` can override a **default** further down, by saying so explicitly; nothing overrides the rules in this first section.

## Always

- **Design for the audience.** The people who use it, or who pay for it, as the design system README describes them. Their comfort with technology sets the look: technical style (mono, terminal looks, developer words) appears only when the audience is technical.
- **Every element earns its place.** Each colour, border, shadow and movement tells the reader where they are, what is happening or what to do. "It looked too plain without it" is the signal to leave it out.
- **Proof is real.** Numbers, quotes, logos, reviews and screenshots come from the client. Anything illustrative is labelled "Example".
- **One primary action per view.** A second, quieter one at most.
- **Say it once.** Text never repeats the heading, button, number or picture next to it. Copy follows `exportdefault-open:say-it-once`.
- **Complete in every mode.**
  - Light and dark, when the design system has both: every page and component, and no page switches theme on its own.
  - Phone: no horizontal overflow at 375 and 390 wide; every scroll effect has a phone version.
  - Reduced motion: the static design is complete. Every blur or opacity animation ends on an explicit end frame, so nothing stays blurred.
- **Accessible as drawn.** Text 4.5:1 (3:1 from 24px), visible focus, touch targets of 44px (40px for header items with hover intent), real buttons and links.
- **Fonts load.** Check the rendered face; a fallback font reads as "low quality".
- **Consistent.** A motif, pattern or entrance motion applies everywhere it belongs, or nowhere.
- **Proportion.** Only the hero fills the viewport. Sections get room to breathe, never an empty screen.
- **Sequences vary.** Three slides or cards in a row each show something different.
- **Edges fade.** Content cut off at a scroll edge fades out instead of stopping hard.
- **Interfaces explain themselves.** A label, a visible state or fewer choices does the explaining; text that says "click", "tap" or "scroll" means the control needs work.
- **Built from the design system.** Buttons, inputs and menus are styled from its tokens, so the kit's stock look (shadcn, default Tailwind) never shows.
- **Alternatives sit side by side.** A new direction goes on its own artboard or branch; approved work stays as it is.

## Defaults a design system may override

These are AI tells in most projects. Each has a target to reach for instead; a design system that wants the tell back names it as an override ("eyebrows: mono, uppercase, in `live`").

| Default target | The tell it replaces |
| --- | --- |
| A plain heading in sentence case | Eyebrow labels above headings, numbered labels ("01 / 04"), numbered step buttons, a short accent bar under a heading |
| Progress as small, tight dots, the active one a dash | Numbered progress, widely spaced dots |
| One proportional face; mono only for code or a wordmark | Mono eyebrows, labels and numbers |
| Flat, confident colour from the brand or the work | Purple or blue glow washes, mesh gradients, glassmorphism |
| Structure from whitespace, hairlines and type | Cards inside cards, borders and shadows on everything, a coloured accent on one edge of a card |
| Icons from one set, only where they clarify | Emoji or icons as decoration |
| A badge only for an unusual or live state | Status pills, pulsing dots and fake telemetry on static things |
| The whole card is the link | An arrow button inside a card that is already a link |
| Metadata on separate lines or with commas | Middle-dot chains ("Client · 2026 · App") |
| A face chosen for the brand and type | Inter by default; the second AI look (cream ground, serif display, terracotta) |
| What the reader gets | Leaked build context ("built with Next.js", "100% client-side") |
