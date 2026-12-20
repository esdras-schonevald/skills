---
name: validate-early-context
description: Use when the validate-early orchestrator enters the context phase, or when the user explicitly requests that phase. Requires an agreed validation workspace; do not use for unrelated tasks. Applies only to unvalidated demands; valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early: Context

Define why the demand exists and what success means before any domain or code work.

## Applicability

- Use only when the `validate-early` orchestrator enters the context phase, or when the user explicitly requests this phase.
- Requires an agreed validation workspace and a new, unvalidated demand.
- Do not use as a general note-taking or unrelated documentation skill.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Inputs

- The user's demand description.
- Existing product or technical docs and metrics the user points to.
- Approved prior artifacts, if resuming.

## Procedure

1. Identify the problem, affected users, current workaround or pain, desired outcome, scope, non-goals, constraints, and success metrics.
2. Ask only material questions; if an ambiguity blocks the phase, ask one question at a time with bounded options.
3. Mark assumptions and unknowns explicitly instead of inventing facts.
4. Support each claimed outcome or constraint with a concrete example when possible.
5. Write `01-context.md` in the validation workspace using the template below.
6. Show the artifact path and a concise summary, then ask for review. Stop.

## Artifact template (`01-context.md`)

- Status: draft
- Approved by:
- Approved at:
- Demand: one-sentence statement
- Problem: current pain or opportunity
- Users/actors: who is affected
- Current alternative/workaround: concrete example
- Desired outcome: observable result
- Scope in: included items
- Scope out / non-goals: excluded items
- Constraints: technical, business, legal, deadline
- Success metrics: how success is measured
- Assumptions and unknowns: explicit list
- Open risks: list

## Stop condition

- The artifact is saved to disk and the user has reviewed it.
- Ask for explicit approval; if changes are requested, update and re-present.
- Mark `Status: approved`, `Approved by`, and `Approved at` only after explicit confirmation.
- Do not start the domain phase or write production code.
