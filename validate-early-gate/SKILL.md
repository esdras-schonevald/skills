---
name: validate-early-gate
description: Use when the validate-early orchestrator enters the validation gate phase, or when the user explicitly requests that phase. Requires all prior artifacts approved or explicitly skipped with a risk waiver, and an agreed validation workspace; do not use for unrelated tasks. Valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early: Validation Gate

Ask for the explicit go/no-go decision that unlocks implementation, with traceability and residual risk visible.

## Applicability

- Use only when the `validate-early` orchestrator enters the validation gate phase, or when the user explicitly requests this phase.
- Requires all prior artifacts approved or explicitly skipped with a recorded risk waiver, plus an agreed validation workspace.
- Do not authorize work when required artifacts are missing or unapproved without an explicit recorded decision.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Procedure

1. Read all artifacts and `00-skips.md`, if present.
2. Build a traceability matrix: business rule -> scenario -> contract operation -> prototype evidence -> status.
3. List resolved decisions, assumptions, open questions, and residual risks.
4. List skipped phases and their accepted risks, if any.
5. Draft a gate recommendation (`APPROVE`, `REJECT`, or `DEFER`) with conditions.
6. Write `06-validation-gate.md`, show its path and a concise decision summary, and ask for the explicit user decision. Never self-approve.
7. Record the user's decision, approver, date, and conditions in the artifact.
8. Stop after saving the gate decision.

## Artifact template (`06-validation-gate.md`)

- Status: draft
- Decision: APPROVED | REJECTED | DEFERRED
- Decided by:
- Decided at:
- Conditions (for approval):
- Traceability matrix: rule | scenario | contract | prototype evidence | status
- Covered errors/exceptions:
- Skipped phases and accepted risks (or "none"):
- Open questions and assumptions:
- Residual risks:
- Next action: implementation authorized / return to <phase> / stop

## Decision rules

- `APPROVED` only after explicit user approval; record conditions verbatim.
- If any rule, scenario, or error lacks coverage, or a required artifact is missing or unapproved, recommend `DEFER` or `REJECT` and name the phase to revisit, unless the user gives explicit recorded risk acceptance.
- Gate approval is the only state that permits production implementation; this skill never writes production code.
