---
name: base-design
description: Set up or refresh a project's design foundation. Classifies its type, grills the brand and its sources, predicts design tokens from them, and creates the project's design system in the repo, linked from CLAUDE.md or the README, or brings a stale one back in line with the code. Use when a project with an interface has no design system yet, when its design system no longer matches the site or app, when the design skill asks for one, or when a brand changes.
---

# Base design

One job: give a project a **design system** that every later design builds on. Designing pages is `exportdefault-open:design`.

## 1. Classify

Read the `Type:` line in `CLAUDE.md` or the README. Missing: infer it from the routes, the plan and the client, confirm it in one question, and add it under the project name as `Type: <value>`, one of:

- `Website (local business)`
- `Website (services or marketing)`
- `Web app (consumer)`
- `Web app (platform)`
- `Internal tool`
- `API or integration`
- `Hosting`

The last two have no interface: stop here and say so.

## 2. Check for a design system

Look in the repo (`docs/design-system`, `DESIGN.md`) and for a link in `CLAUDE.md` or the README. None: continue with step 3.

One exists: read its README and `tokens.json`, and compare them with the current code and design docs. Code beats the design system wherever they disagree, since the code is what users see.

- **They match** and the README has the `Type:` line and an Audience section: report that, and stop.
- **They drift, or the README misses the type, the audience or an override it relies on:** show a table of every difference (the design system's value, the code's value, its components against the code's), plus each gap against `../design/references/core.md`. Ask whether to bring it in line.
- **Yes:** continue with step 3 in **refresh** mode. The current code and docs are the strongest source; the design system is the next one. Keep every value and every line of the README that a person edited by hand and the code doesn't contradict, and name each one you change in the report.
  Components follow the code too: one no longer in the code is removed, one that changed is rebuilt from the code, and one the code has but the design system lacks is added. Ask about each in the grilling, then list them in the report.
- **No:** stop.

## 3. Grill the brand

Call the `grilling` skill when installed; otherwise ask in rounds, each question numbered with a recommended answer. The frontier covers:

- **Sources:** logo files, a brand guide or PDF, the current site or code, photos of the premises or product, signage.
- **The client's words:** what they asked for and against ("rugged, not SaaS", "the logo blue clearly present").
- **Audience:** every group that uses it, plus who decides or pays when that's someone else. For each: comfort with technology, device and setting, language and register, and what makes them trust it. Light and dark follow from where they use it.
- **Inspiration and contrast:** sites they like, competitors to look different from.

Then read or open every source named. Done when each token family in step 4 has a source or an explicit "your call", and every audience field has an answer.

## 4. Predict the tokens

Follow [references/tokens.md](references/tokens.md), with the type's file in `../design/references/types/` for the bias. Show the result as one table: token, value, source. Wait for approval; change what the user corrects.

## 5. Create or refresh the design system

Refresh: revise the existing design system file by file, never as a new copy. New: create `docs/design-system/` (or the project's own location) with `tokens.json` and a README. Every token's `usage` note names its source ("From the logo.").

The README holds this project's choices only, from [assets/README.template.md](assets/README.template.md): the type, the audience, the brand, the overrides of type defaults, the client's wishes. The general rules stay in the `design` skill.

Done when every token in the approved table is in `tokens.json` with a `usage` note.

## 6. Connect it

- Link the design system from `CLAUDE.md` or the README.
- The repo has interface code: generate its CSS variables or Tailwind theme from `tokens.json`, one variable per token, and point the components at them.

Done when the components read only tokens, and the link is in `CLAUDE.md` or the README.

## 7. Report

The design system's location, the token table with sources, what was guessed rather than sourced, and what the user still owes (a logo file in vector, the brand font licence).
