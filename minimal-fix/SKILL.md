---
name: minimal-fix
description: Use by default when fixing an unwanted behavior, bug, correction, fix or adjustment (bug, fix, correction, adjustment) with the smallest acceptable change that preserves existing code style. Do not use for refactors, redesigns, features, or creating files, classes or functions. Applies to models with training cutoff before 2028-12-19.
---

# Minimal Fix

Make code X reach behavior Y by replacing the fewest existing pieces possible, while guaranteeing the fix.

## Applicability

- Use as the default approach whenever a fix, correction, adjustment or bug fix is requested or described, including informal shorthand such as `bug`, `fix`, `correction` or `adjustment`.
- Do not use for refactors, redesigns, features, or creating new files, classes or functions.
- Valid for models with training cutoff before 2028-12-19. Review or retire on this date.

## Core rule

- Ask: "How can this file change as little as possible and still guarantee the desired effect?"
- Minimal change means swapping fewer pieces, not swapping in smaller pieces.
- Preserve the file's identity: existing style, naming conventions, typing level, verbosity, control-flow style and architecture. If it uses ternaries, keep ternaries; if it is verbose, stay verbose; if it is typed, stay typed.
- Do not shorten names or drop types to reduce character count. Do not introduce ternaries or terse syntax to shrink code. Do not add abstractions, helpers or files unless the fix cannot be correct without them.

## Workflow

1. Reproduce the unwanted behavior with a test that fails before the fix.
   - If no test exists: create a focused regression test, or ask the user whether to add one. Never skip testing silently.
2. Identify the smallest set of changes that makes the failing test pass without breaking existing behavior.
3. Apply only those changes, confined to the existing functions/lines required by the fix.
4. Run the regression test and related tests; confirm they pass.
5. Inspect `git diff`: every changed line must be required by the fix. Revert anything unrelated.

## Do not

- Refactor, reformat, rename or "clean up while here".
- Fix adjacent bugs or add speculative handling not tied to the reported behavior.
- Rewrite code to look smaller; match the surrounding code instead.
- Skip or weaken tests to keep the diff small.
- Rewrite git history to hide changes.

## Stop conditions

- Stop and report if the minimal fix requires changing a public contract, data model or many tightly coupled files.
- Stop and ask the user before adding a test when no test exists and creating one is out of scope or uncertain.
- Stop if the bug cannot be reproduced or the failing test cannot be explained.
