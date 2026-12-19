---
name: architecture
description: Lay out a project's architecture on a board before it is built: the stack, the data model, the main flows, how it runs and deploys, and sample code for the key pieces in the stack's own conventions. Use when starting a project or a large feature, when choosing a stack or hosting, when the user asks how something should be built or to put the architecture on a board or in a doc, or when a feature adds AI, background work or outside integrations.
---

# Architecture

One job: decide how a project is built, and show it where the team can read and argue with it. Stack and hosting are defaults, not mandates: keep what the project already uses, otherwise pick the boring option and record why. How it looks is `exportdefault-open:design`; building it is `exportdefault-open:build-in-slices`.

## 1. Know the project

Read the `Type:` line and stack in `CLAUDE.md`, the plan, and the code (`codegraph_explore` when indexed). An existing codebase is the strongest source: the architecture describes it and changes only what the task needs.

Done when you can name the stack, the hosting and what the code already decides.

## 2. Grill the decisions

Call the `grilling` skill when installed; otherwise ask in rounds, each question numbered with a recommended answer. Cover what the code doesn't answer:

- Who uses it, with which roles, and what each may see and do.
- The data: where it comes from, who owns it, what must never leak.
- What runs slowly or on a schedule, and what talks to outside systems.
- Where it runs, who deploys it and how it is backed up.
- Whether AI does part of the work. When it does, read [references/ai-features.md](references/ai-features.md), and [references/ai-features-code.md](references/ai-features-code.md) for the code shapes.

Done when each board in step 3 has its answers, or an explicit "decide for me".

## 3. Lay it out

Use whatever the team reads: a whiteboard or design canvas, Mermaid diagrams in a markdown file, or a doc. Add to the project's existing one before making a new one. One board (or section) per question a reader has:

| Board | Shows |
| --- | --- |
| Overview | The parts and how they talk: app, workers, database, cache, outside services. One diagram, each box named after what it does. |
| Stack | Each choice with its version and the reason for it, and what was dropped. |
| Data model | The main entities, their relations and who owns each. |
| Flows | The two or three flows that matter most, step by step, including where they can fail. |
| Run and deploy | Local setup, containers, environments, how a change reaches production, backups. |
| Sample code | One short example per key piece (step 4). |
| Decisions | Each decision with its date, the options and why this one won. |

Copy on the boards follows `exportdefault-open:say-it-once`.

Done when every board in the table exists or is named as not needed.

## 4. Sample code

Short examples of the pieces a developer copies from: a model and its policy, an action, a job, an endpoint or page, a test. Each one:

- follows the stack's own conventions and its best-known style guide (Spatie's guidelines for Laravel, the team's lint rules for TypeScript);
- uses names from this project's domain;
- is checked against the installed versions, not memory.

Done when each key piece has one example, checked against the installed version.

## The rules

They hold for every project. An architecture that breaks one says why on the Decisions board.

1. **One source per fact.** Every value lives in one place; everything else references it.
2. **Permissions in one layer.** Policies decide who may do what, and every entry point (page, API, job, tool) goes through them.
3. **Slow work is a job.** Anything that waits on a network or takes more than a moment runs in a queue, reports progress and can be retried.
4. **Configuration over code.** Providers, models, limits and keys are config, so swapping one changes no code.
5. **One adapter per outside system.** A change on their side touches one file.
6. **Important actions are recorded.** Who did what, when, with which input: enough to trace and re-run a bad result.
7. **The boring choice by default.** The stack's standard tools before a new dependency; a new one earns its place on the Decisions board.

## 5. Report

The board or doc link, the decisions still open, and what was guessed rather than sourced.
