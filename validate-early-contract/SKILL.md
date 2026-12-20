---
name: validate-early-contract
description: Use when the validate-early orchestrator enters the contract phase, or when the user explicitly requests that phase. Requires approved prior phase artifacts and an agreed validation workspace; do not use for unrelated tasks. Applies only to unvalidated demands; valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early: Contract

Define the behavior contract as the source of truth before implementation.

## Applicability

- Use only when the `validate-early` orchestrator enters the contract phase, or when the user explicitly requests this phase.
- Requires approved context, domain, and scenario artifacts (or recorded skip waivers) and an agreed validation workspace.
- Do not use for implementing endpoints, code generation, or unrelated API documentation.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Procedure

1. Read the approved artifacts; map each contract operation to scenarios and rules.
2. Define the interface surface: operations, endpoints, messages, or events; actors; preconditions; auth and permissions.
3. Specify inputs: fields, types, required or optional, validation rules, and defaults.
4. Specify outputs: shapes, examples, status or result codes, error envelope, and side effects.
5. Include concrete request, response, or event examples for the happy path and each error class.
6. Capture cross-cutting contract rules when relevant: idempotency, concurrency, pagination, rate limits, versioning, ordering, timeouts.
7. Record unresolved questions and inconsistencies instead of guessing.
8. Write `04-contract.md`, show its path and a summary, and ask for review. Stop.

## Artifact template (`04-contract.md`)

- Status: draft
- Approved by:
- Approved at:
- Scope and conventions:
- Operations/messages: name | purpose | actor | auth | input schema | output schema | errors | mapped scenarios/rules
- Examples: request, response, or event examples (happy path and errors)
- Error catalog: code/name | condition | response shape | example
- Cross-cutting rules:
- Traceability: rule/scenario -> contract operation(s)
- Open questions and assumptions:
- Open risks:

## Contract constraints

- The written contract is authoritative; later code must conform to it.
- Do not write production code in this phase; illustrative JSON, YAML, or IDL snippets are allowed as examples only.
- If a scenario or rule cannot be expressed, stop and return to the affected phase with the user instead of silently changing scope.

## Stop condition

- `04-contract.md` is saved and presented.
- Mark approved only after explicit user confirmation; revise on request.
- Do not start the prototype phase or write production code.
