# Before and after

Corrections collected from real projects. Each pair shows what was built, why it failed, and what replaced it. A pair that starts with **The trap** comes from a project's written rules rather than a correction seen happen: the trap it guards against, and the rule. Read the section for the project's type and **Any type**; when the user corrects something that isn't here yet, add the pair as step 6 of [SKILL.md](../SKILL.md) says.

## Any type

**Numbered progress**
- Before: numbered step buttons ("1 2 3 4") under a showcase, with wide gaps between the dots that replaced them.
- After: small, tight dots; the active one is a short dash.
- Why: numbers turn progress into a form to fill in, and wide gaps read as separate controls.

**Stock component kit**
- Before: buttons and inputs straight from shadcn.
- After: a custom kit drawn from the design system's tokens.
- Why: the stock look says "template" before anyone reads a word.

**Monospace as decoration**
- Before: mono eyebrows, labels and numbers across the site.
- After: one proportional face everywhere; mono only in the wordmark.
- Why: mono on labels is a developer look the buyers don't share.

**Explaining with buttons**
- Before: a "something broke" demo made of a row of toggle buttons.
- After: a block that shows the situation and its outcome directly.
- Why: when buttons have to explain a concept, the reader does the work.

**The arrow button**
- Before: an arrow button inside a case card that was already a link.
- After: the whole card is the link; no extra button.
- Why: two targets for one destination, and the arrow is filler.

**The same slide three times**
- Before: three showcase slides with the same layout and the same kind of visual.
- After: each slide shows something different about its case.
- Why: repetition reads as a template, and the third slide gets skipped.

**A motif applied halfway**
- Before: a diagonal-line motif on some of a case's visuals and not others.
- After: on every visual of that case, or none.
- Why: an inconsistent motif looks like a mistake.

**Blur that never ends**
- Before: a fade-in with blur that stayed blurred in Safari.
- After: the same fade-in, with an explicit end frame at `blur(0)` and full opacity.
- Why: a missing end frame leaves the content unreadable on one browser.

**A fallback font**
- Before: the lockup rendered in a fallback face and looked "very low quality".
- After: the font file loads, checked in the rendered page.
- Why: one missing font file changes the whole impression.

**Overwriting approved work**
- Before: a pasted design suggestion about to replace approved work.
- After: the suggestion on its own Compare artboard, next to the approved one.
- Why: the user decides by comparing; an overwrite removes the choice.

**A design system left behind**
- Before: a design system written months before the redesign merged: a different form of address, primary colour, heading weight, body size and radius.
- After: the design system refreshed from the code, and every later design change updates it in the same task.
- Why: a design built on a stale design system brings the old site back.

**Sloppy direction sketches**
- Before: three directions with grey boxes for photos, a headline running into the image, slants at three different angles, cards with a coloured bottom edge and dividers that didn't line up.
- After: the project's own photos, one angle, the headline clear of the image, plain cards, aligned columns.
- Why: the user picks a direction from the sketch; a sloppy one reads as AI-made and can't be judged.

**The signature on everything**
- Before: the brand's slant under every card and section.
- After: on the hero, one section change and the featured cards; everything else straight.
- Why: a signature on every element stops meaning anything and reads as decoration.

**Initials among photos**
- Before: two people shown as initials in a row of photo cards.
- After: a photo on every card in the row.
- Why: the initials read as unfinished.

**Tiles for single digits**
- Before: three large tiles on a dashboard reading 1, 4 and 3.
- After: one line of text with three links.
- Why: huge numbers in boxes are dashboard filler and push the real work down.

**Facts that drift between screens**
- Before: the same date, version or figure differing from one screen to the next.
- After: every screen drawn from one set of sample data, and each mismatch fixed at the source.
- Why: a reviewer who spots one wrong fact stops trusting the rest of the design.

**Examples shrunk to fit**
- Before: full pages scaled down to fit a board, too small to read.
- After: the pages at full size, on a board as wide as they need.
- Why: a design judged at thumbnail size can't be judged at all.

**A vendor where a role is meant**
- Before: copy naming one vendor's product where any product of that kind works.
- After: the role in the copy, and the user's own name for their choice wherever it shows.
- Why: naming one vendor excludes the rest; the user's own label keeps it concrete.

## Websites

**Too techy for the buyer** (services site)
- Before: a first version that spoke to developers: technical look, build details up front.
- After: the work and its outcomes first, plain language, technical details in one marked place.
- Why: the people who hire a services company are business owners, not engineers.

**A tool in a services hero** (services site)
- Before: a scope calculator in the homepage hero, making it feel like a SaaS product.
- After: the hero says what the company does and shows the work.
- Why: a services company sells people and proof, not a widget.

**Nine tiles** (services site)
- Before: an estimate tool with nine tiles to choose from.
- After: two small steps, then the result.
- Why: nine choices at once overwhelm the buyer; one question at a time doesn't.

**Case card with a story** (services site)
- Before: a case card with client, year, title, a paragraph retelling the title, and a figure.
- After: who, the title and one outcome; the story lives on the case page.
- Why: the paragraph said the title a second time.

**Build facts as results** (services site)
- Before: case figures like "5 account types" and "1 content source".
- After: "10+ hours of office admin saved, every week".
- Why: buyers care what they get, not how it was made.

**Price in the hero** (services site)
- Before: what a project costs, shown right in the hero.
- After: the hero sells the work; prices on the pricing page and one section further down.
- Why: a price before the proof makes the price the subject.

**Vertical space everywhere** (services site)
- Before: several sections as tall as the viewport.
- After: only the hero fills the screen; the rest get room, not a screen each.
- Why: the visitor scrolls through emptiness and stops.

**A basic closing call** (services site)
- Before: a footer call to action as a plain strip with a button.
- After: a designed closing moment that asks about the reader's project.
- Why: the last block decides whether someone gets in touch.

**A short phone menu** (all websites)
- Before: a phone menu with four page names and the call button scrolled out of view on small phones.
- After: each page with its cases or services under it, the list scrolling inside the menu, and language, email and the call button pinned at the bottom.
- Why: on a phone the menu is the sitemap, and the main action must stay in view.

**Metadata on share images** (all websites)
- Before: Open Graph images with the URL, a category and the year.
- After: the title and the brand, nothing else.
- Why: the platform already shows the URL; the rest is noise at thumbnail size.

**A SaaS look on a local shop** (local business)
- The trap: card grids, gradients and badges borrowed from software sites.
- Rule: the logo's navy clearly present, real photos of the shop, the phone number in reach.
- Why: locals choose a shop on trust in the place, not on a product feel.

**A big phone number** (local business)
- Before: a large phone number in the hero.
- After: a smaller number, still one tap away.
- Why: the client found the size pushy; reach matters more than size.

## Web apps

**A fourth button** (platform landing)
- The trap: a hero with the three path buttons plus a generic "Get started".
- Rule: the three path buttons only, no tagline under them.
- Why: a fourth action makes the reader choose between choosing.

**The brand card everywhere** (platform)
- The trap: a slanted signature card style spreading to tables and forms.
- Rule: the signature card only on the surfaces the design system names; admin tables share one plain table system.
- Why: a strong brand element loses its meaning, and the app its clarity, when it's everywhere.

**A hint that repeats the control** (consumer)
- The trap: a sublabel under each option restating what the button already says.
- Rule: two or three words, or a visual, only where options need telling apart.
- Why: repeated text slows every tap.

**AI that looks like the rest of the app** (any app with AI)
- Before: generating a page showed the same spinner and grey skeleton as loading a list, and the result simply appeared.
- After: the AI moment gets its own treatment: a colour sweep or shimmer across the part being made, text and fields filling in as they arrive, and a short settle when it's done. Everything else stays plain.
- Why: the AI moment is what people pay for; when it looks like any other wait it feels slow, and when everything sparkles nothing does.

## Internal tools

**A price in the payload**
- The trap: amounts hidden from a timesheet filler with CSS, while the response still carried them.
- Rule: the query doesn't select rate or amount columns for that role.
- Why: what a role may not see must not reach the browser at all.
