---
name: design
description: Design, redesign or review a site, app screen or internal tool by the project's type. Grills the brief, brainstorms directions, designs on a canvas the user approves before any code, then reviews critically. Use when asked to design something, make it look better or less AI-made, build interface code from a design, or review a design.
---

# Design

Every design starts from the project's **type** and its **design system**, gets challenged, is shown on a **canvas** before it is built, and gets reviewed critically after. The rules live in `references/`; the project's own choices live in its design system.

## 1. Know the project

- Read the `Type:` line in the project's `CLAUDE.md` or README (Website, Web app or Internal tool, with a variant). Missing: infer it from the routes and the plan, confirm it in one question, and add the line.
- Find the design system: it lives in the repo (`docs/design-system`, `DESIGN.md`) or is linked from `CLAUDE.md` or the README. If the type has an interface and there is no design system, or it disagrees with the current code, run `exportdefault-open:base-design` first (it creates or refreshes one), then continue here.
- Read, in this order, each later one winning where it says so:
  1. [references/core.md](references/core.md)
  2. the type file: [websites](references/types/websites.md), [web apps](references/types/web-apps.md) or [internal tools](references/types/internal-tools.md), the variant's section plus the shared one
  3. for a website, or the public pages of a platform: [references/blocks.md](references/blocks.md)
  4. the design system's README (its audiences, brand and overrides)
  5. `docs/design-rules.md` in the repo, when it exists

Done when you can name the type, the audience from the design system README, the design system and every override it declares.

## 2. Grill the brief

Use a grilling skill if installed; otherwise ask in rounds yourself, each question numbered with a recommended answer. The frontier covers: which of the README's audiences this page or screen serves (a new one goes into the README), the one job of this page or screen, the real content and proof that exist, what is out, and references the user likes (inspiration to learn from, never to copy).

Done when every topic has an answer or an explicit "decide for me". A small change to an existing design (one component, one fix) skips to step 5, and so does building from a canvas the user already approved. A review of an existing design skips to step 6.

## 3. Pick a direction

Use a brainstorming skill if installed; otherwise present the directions yourself and wait for a pick. Two or three directions, each named after its signature move, with trade-offs and a recommendation. The user picks; record the choice in the project's design doc.

A sketch of a direction is judged as a design, so draw it as one: the project's own photos and content, [references/core.md](references/core.md) applied, and a look at the rendered sketch for collisions and misalignment before the user sees it.

Done when the user has picked one. Continue with step 4, even when the brainstorming skill points on to a plan.

## 4. Canvas

Every new design and redesign goes on a canvas first, also when the site already runs: the live code is the source for content and flows, the canvas is where the new look is decided. The canvas is any design canvas: Figma, an HTML prototype, a sketch. Read [references/canvas.md](references/canvas.md), create the canvas in the tool the project uses (an existing one is revised, never replaced), and install the project's design system on it. A redesign of many screens gets an artboard for each distinct layout, per role.

Run "Look at it" and "Read it" from [references/review.md](references/review.md) on the canvas and fix what fails. Then give the user the link and ask for approval.

Done when the user has approved the canvas. Until then, the repo's code and the design system stay as they are.

## 5. Build

Build real components from the design system's tokens, following the canvas, motion included. When the change lands, update the canvas to match.

**Keep the design system current.** A change that adds or alters a token, a component or a project rule (a new colour, a radius, "no monospace", a client wish) updates the design system in the same task: `tokens.json`, the README and any generated files. The design system always describes what users see today.

Copy on canvas and in code follows `exportdefault-open:say-it-once`.

## 6. Review

Work through [references/review.md](references/review.md): look, measure, read, match. Fix what fails and check again.

Done when every applicable check passes or is named as not run, and the evidence for each claim of done is shown.

A correction the user made during this design that [references/examples.md](references/examples.md) doesn't hold yet goes in as a new pair: before, after, why. Write it under the right heading in `examples.md` when this skill runs from a checkout you commit to. When the skill's folder is inside `~/.claude/plugins/`, a plugin update overwrites `examples.md`, so write the pair to the project's `docs/design-rules.md` instead.

## 7. Report

The link or the files, the direction chosen, the checks that ran and what they found, any check not run, and whether canvas and code match.
