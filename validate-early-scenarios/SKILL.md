---
name: validate-early-scenarios
description: Use when the validate-early orchestrator enters the scenarios phase, or when the user explicitly requests that phase. Requires approved prior phase artifacts and an agreed validation workspace; do not use for unrelated tasks. Applies only to unvalidated demands; valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early: Scenarios

Turn domain rules into concrete end-to-end scenarios covering happy paths, edge cases, exceptions, and permissions.

## Applicability

- Use only when the `validate-early` orchestrator enters the scenarios phase, or when the user explicitly requests this phase.
- Requires approved `01-context.md` and `02-domain.md` (or recorded skip waivers) and an agreed validation workspace.
- Do not use for unrelated test planning or without the domain artifact.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Procedure

1. Read the context and domain artifacts.
2. Define scenarios with actor, preconditions, trigger, steps, expected outcome, and priority.
3. Cover happy paths, boundary and edge cases, invalid inputs, permission or auth cases, concurrency or idempotency when relevant, and failure or recovery paths.
4. Ensure every business rule from `02-domain.md` has at least one scenario; list uncovered rules explicitly.
5. Include concrete example data for each scenario.
6. Record assumptions, unknowns, and contradictions.
7. Write `03-scenarios.md`, show its path and a summary, and ask for review. Stop.

## Artifact template (`03-scenarios.md`)

- Status: draft
- Approved by:
- Approved at:
- Coverage summary: rules covered | rules uncovered with reason
- Scenarios: id | name | actor | preconditions | steps (Given/When/Then or numbered) | expected result | errors/exceptions | covered rules | priority
- Edge cases:
- Permissions/security scenarios:
- Failure/recovery scenarios:
- Assumptions and unknowns:
- Open risks:

## Stop condition

- `03-scenarios.md` is saved and presented.
- Mark approved only after explicit user confirmation; revise on request.
- Do not start the contract phase or write production code.
