# Critical review

Run every check that applies, fix what fails, and run the failed checks again. A check you could not run is named in the report, never skipped silently.

## Look at it

Screenshot the real thing: the canvas in its play or preview mode or the built page in a browser. Take a viewport every half to most of a screen and read them in order.

| Viewport | Why |
| --- | --- |
| 1440×900 | Desktop |
| 390×844 | Phone |
| 390×614 | Short phone viewport; sticky sections |
| 375×667 | Small phone; menus and pinned actions |

Each in light and dark when the design system has both.

## Measure it

- **Overflow:** on a phone, `document.documentElement.scrollWidth` equals the viewport width on every page.
- **One left edge:** the logo, the hero text and the content start at the same x. A `max-width` box with padding needs `box-sizing: border-box`.
- **Searchable tells:** search the text of every page for `·` and for "click" in the users' language.
- **Hit targets:** `elementFromPoint` at the centre of each control returns that control, also with menus and overlays open.
- **Hover intent:** menus survive a diagonal mouse move and work on a tap.
- **Reduced motion:** with `prefers-reduced-motion: reduce`, every page is complete and nothing stays blurred or hidden.
- **Fonts:** the computed font family is the design system's face, not a fallback.
- **Links:** every link resolves (crawl the built site).
- **Lighthouse** on built pages: performance, accessibility, SEO.
- **Swap the brand:** render the pages or blocks with a second project's `tokens.json`, or a second theme of the same design system. A colour, face or radius that stays the same was hardcoded; move it to a token.

## Read it

- Dump the rendered text of every page, and each heading with the paragraph under it. Read it against `exportdefault-open:say-it-once`: a paragraph that restates its heading goes.
- Every photo agrees with the words next to it: the right team, person and place.
- **One source for content.** Names, dates, prices, sizes and versions are the same on every page, artboard and screen. Keep sample data in one place (a seed file, or one data artboard) and draw every screen from it; when two places disagree, fix the source and every copy.
- Walk the page against `core.md`, the type file's slop list and the matching pairs in `examples.md`, item by item.
- Run the `design-critique` skill for hierarchy, usability and consistency (otherwise judge those three yourself, one finding per line).

## Walk it as the audience

Take each audience in the design system README, main one first, and walk the page's main flow as that person: on their device, with their comfort with technology, in their language. Note every place they would hesitate, misread a word or look for something that isn't there, and whether what makes them trust it is on screen. A design that only works for the people who built it fails this pass.

In every state shown, the screen offers only actions that state allows: nothing to send while there is nothing to send.

## Match it

When a canvas and code both exist, compare them screen by screen in the canvas's preview and in the browser, motion included. Report every difference and which side is right.

Compare the design system with the code too: every token the code uses exists in `tokens.json` with the same value, and every rule the README states still holds on the page. A difference is fixed in the design system before the review passes.

## Finish

Before calling the design done, show the evidence for every claim of done: the screenshot, the scan output, the check.
