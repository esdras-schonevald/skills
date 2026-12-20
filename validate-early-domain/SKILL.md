---
name: validate-early-domain
description: Use when the validate-early orchestrator enters the domain phase, or when the user explicitly requests that phase. Requires an agreed validation workspace and approved prior phase artifacts; do not use for unrelated tasks. Applies only to unvalidated demands; valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early: Domain

Make the business domain explicit: terms, entities, rules, invariants, states, and exceptions, with a concrete example per rule.

## Applicability

- Use only when the `validate-early` orchestrator enters the domain phase, or when the user explicitly requests this phase.
- Requires approved `01-context.md` (or a recorded skip waiver) and an agreed validation workspace.
- Do not use for unrelated modeling tasks or without prior context.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Procedure

1. Read `01-context.md` and extract domain terms.
2. Build a glossary: term, definition, aliases, and ambiguities.
3. Identify entities or aggregates, attributes, identifiers, relationships, and ownership.
4. List business rules and invariants.
5. For every rule, include at least one concrete example (situation -> expected outcome) and at least one exception or error example, or state "no known exception".
6. Model key state transitions and invalid transitions.
7. Catalog exceptions and errors with trigger, detection point, and user or system outcome.
8. Record assumptions, unknowns, and conflicts with the context artifact; do not silently resolve contradictions.
9. Write `02-domain.md`, show its path and a summary, and ask for review. Stop.

## Artifact template (`02-domain.md`)

- Status: draft
- Approved by:
- Approved at:
- Glossary: term | definition
- Entities/aggregates: name, purpose, key attributes, identity
- Relationships: from -> to, cardinality, invariants
- Business rules: id | rule | concrete example | exceptions/errors
- Invariants: id | statement | enforced by | example
- State transitions: entity | from | event | to | guard | invalid transition behavior
- Exceptions/errors: id | condition | detection | expected response | example
- Assumptions and unknowns:
- Open risks:

## Stop condition

- `02-domain.md` is saved and presented.
- Mark approved only after explicit user confirmation; revise on request.
- Do not start the scenarios phase or write production code.
