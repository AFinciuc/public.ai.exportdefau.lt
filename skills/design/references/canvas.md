# Working on a design canvas

The canvas is Figma, an HTML prototype or any tool that shows the design before code. These lessons hold for all of them; the gotchas are for HTML-based canvases.

## Process

- **Canvas first, then code.** The canvas is the design source. After a change lands in code, update the canvas to match in the same task.
- **A Brief artboard** holds the sitemap, the proposition and the design language agreed in grilling.
- **Alternatives get their own artboards** (a Compare board, "Home v2"); the approved artboard stays as it is until the user picks.
- **Forced-dark copies** of key pages (HomeDark, PricingDark) make the dark theme reviewable side by side.

## Gotchas

- To screenshot an HTML canvas, serve its folder and use headless Chrome. Chrome won't go narrower than 500px, so load phone artboards in a 390px iframe.
- Some canvases freeze animation while editing. Judge motion in the tool's play or preview mode.
- Prefix CSS classes in imported components; two components with a `.card` class collide.
- A `:root` rule inside a `:where()` scope never matches.
- When content grows, resize its board.
- Before republishing, diff against the live copy to catch hand edits.
- Short phone viewports (about 614px tall) need a plain-list fallback for sticky scroll sections.
- Safari can leave a blur unresolved; every blur keyframe gets an explicit end frame.
- `@property` counters show "0" on iPhone; animate numbers another way.
- A previewer may fall back to system fonts when the font file isn't uploaded, and may lack WebGL.

## Porting to code

Rebuild each artboard as real components from the design system tokens. A mechanical converter produces code nobody maintains. Port the motion too: compare the canvas in its preview with the built page, screen by screen.
