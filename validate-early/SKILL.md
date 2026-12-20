---
name: validate-early
description: Use when the user brings a new application, feature, or backend-service demand, or starts implementation before business validation. Orchestrates the pre-implementation phases (context, domain, scenarios, contract, behavioral prototype, validation gate), requiring a saved artifact and explicit approval per phase. Do not use for bug fixes, refactors, pure questions, or already validated/approved scope. Applies when a writable validation workspace exists; valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early

Facilitator that does not write production code until the validation gate is approved. Makes business understanding explicit and demonstrable before implementation effort.

## Applicability

- Use when the user brings a new application, feature, or backend-service demand that is not yet validated.
- Requires a writable workspace for validation artifacts and a user available to review and approve each phase.
- Do not use for bug fixes, refactors, pure questions, or already validated/approved scope.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Core rules

- Never write or modify production code before the validation gate artifact is explicitly approved.
- Advance one phase at a time. Never advance without an artifact saved to disk and explicit user confirmation.
- Every business rule needs at least one concrete example.
- The contract artifact is the source of truth; production code comes after gate approval.
- Exceptions and errors are as important as the happy path.
- If the user skips a phase, record the risk in `00-skips.md` and propose returning to that phase. Do not mark the skipped phase approved.

## Validation workspace

- Default directory: `docs/validation/<slug>/` where `<slug>` is a short kebab-case name for the demand.
- Before creating the directory, state the path. If the directory exists, do not overwrite; ask the user whether to resume or use a new slug.
- Keep all artifacts and optional non-production prototype files inside this directory.
- Each phase artifact starts with metadata: `Status: draft|approved|skipped`, `Approved by`, `Approved at`.

## Flow

Run phases in order; load exactly one phase skill at a time:

1. Context -> `validate-early-context` -> `01-context.md`
2. Domain -> `validate-early-domain` -> `02-domain.md`
3. Scenarios -> `validate-early-scenarios` -> `03-scenarios.md`
4. Contract -> `validate-early-contract` -> `04-contract.md`
5. Behavioral prototype -> `validate-early-prototype` -> `05-behavioral-prototype.md` (plus optional `prototype/`)
6. Validation gate -> `validate-early-gate` -> `06-validation-gate.md`

For each phase:

1. Check that the prior phase artifact is approved or has a recorded explicit skip waiver.
2. Invoke the corresponding phase skill; it owns the phase steps, artifact content, and stop condition.
3. Verify the artifact exists on disk, show its path and a short summary to the user, and ask for explicit approval.
4. If the user requests changes, return to the phase skill, update the artifact, and ask again.
5. Mark the artifact approved only after explicit user confirmation. Only then move to the next phase.

## Skipping phases

- When the user asks to skip a phase, append an entry to `00-skips.md` with phase, reason, risk, requested decision, and date.
- Propose returning to the skipped phase before continuing.
- If the user insists, record the explicit risk acceptance/waiver, keep the phase marked skipped, and continue only with that recorded decision.
- A skipped phase can never be reported as validated or approved.

## Stop conditions

- Stop if the user rejects an artifact or pauses the flow.
- Stop if the gate decision is `REJECTED` or `DEFERRED`; report the gaps and the phase to revisit.
- After an `APPROVED` gate artifact, stop before implementation: starting code requires a separate user request.
