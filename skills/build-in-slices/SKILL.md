---
name: build-in-slices
description: |
  Build-phase discipline: implement in thin vertical slices, verify each slice with the
  repo's own test/build commands, commit, then take the next slice. Bug fixes start with
  a failing reproduction test. Use when implementing any feature or bug fix that touches
  more than one file, or when about to write a lot of code before running anything.
---

# Build in slices

Distilled from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT), mostly `incremental-implementation` and `test-driven-development`, cut down to a short loop.

Don't write the whole feature and test at the end. A bug in slice 1 makes slices 2–5 wrong, and in 500 changed lines you won't find it.

## Before the first slice

The loop is universal; the commands are not. Find how **this** repo tests and builds: `package.json` scripts, a Makefile or checked-in wrapper, CI workflows. Use those commands for every verify step. Never assume `npm test`.

Manual test steps in a ticket or story are for a human walkthrough, not your QA. Your proof is the repo's tests, type check, and build.

## The loop

Per slice:

1. **Implement** the smallest complete piece.
2. **Verify:** the repo's tests, type check and build. New logic gets its test in this slice, not "later".
3. **Commit** on the working branch, one message per slice. Stage the files the slice touched; never `git add -A` blindly.
4. Next slice. Everything compiles and passes between slices.

**Bug fix = prove it first.** Write the test that reproduces the bug; watch it fail; fix; watch it pass; run the full suite. Fix the shared root cause, not the one caller the report names.

Pushing, opening a PR and updating ticket status follow the project's rules; if none, ask first.

## Slicing

Vertical beats horizontal: one working path through the stack per slice ("create" end to end, then "list", then "edit"), not all models, then all endpoints, then all UI. When one piece is the real unknown (an external API, an auth flow), do that slice first, so a dead end costs one slice instead of the whole feature.

## Rules

- **Simplest thing that works.** Naive and obviously correct first; optimize after a test proves correctness. Three similar lines beat a premature abstraction.
- **Only what was asked.** No drive-by cleanup, no "while I'm here". Note out-of-scope findings; don't fix them.
- **One concern per commit.** A refactor never rides along with a feature.
- **Revertable.** Any slice can be reverted alone; migrations get a rollback.

## Red flags

- 100+ lines written without running anything
- "I'll test it all at the end"
- Build or tests broken between slices
- A fix without a reproduction test that failed first
- The diff touches files the request never mentioned
- An abstraction before the third use case

## Done

- Every slice committed and verified on its own
- Full suite and build pass with the repo's commands
- New behavior has a test; the bug has a test that failed before the fix
- No uncommitted leftovers
