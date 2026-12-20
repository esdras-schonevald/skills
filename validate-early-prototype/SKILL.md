---
name: validate-early-prototype
description: Use when the validate-early orchestrator enters the behavioral prototype phase, or when the user explicitly requests that phase. Requires approved prior phase artifacts and an agreed validation workspace; do not use for unrelated tasks. Applies only to unvalidated demands; valid for models with training cutoff before 2028-12-20; review or retire on this date.
---

# Validate Early: Behavioral Prototype

Demonstrate the intended behavior with the smallest non-production prototype before implementation.

## Applicability

- Use only when the `validate-early` orchestrator enters the behavioral prototype phase, or when the user explicitly requests this phase.
- Requires approved context, domain, scenario, and contract artifacts (or recorded skip waivers) and an agreed validation workspace.
- Do not use to write production code, production migrations, or deployable services.
- Valid for models with training cutoff before 2028-12-20. Review or retire on this date.

## Procedure

1. Read the approved artifacts; select the highest-risk scenarios and every error class from the contract.
2. Choose the cheapest non-production demonstration: table or state walkthrough, request/response transcript, mock-driven script, or executable spec stored inside the validation workspace.
3. Exercise happy paths and failure paths; show inputs, steps, and observed outputs.
4. Keep prototype files under `docs/validation/<slug>/prototype/` or embed them in the markdown artifact. Never import from or write to production source paths.
5. Map each demonstrated behavior to scenario, rule, and contract IDs; list what is simulated or omitted.
6. Write `05-behavioral-prototype.md`, show its path and a summary, and ask for review. Stop.

## Guardrails

- Never modify production code, production configuration, or shared environments.
- Label the prototype as throwaway and non-production.
- No secrets or real customer data; use synthetic examples.
- If the prototype reveals a contract or scenario gap, stop and return to that phase with the user.

## Artifact template (`05-behavioral-prototype.md`)

- Status: draft
- Approved by:
- Approved at:
- Prototype type and location:
- How to run or inspect (if executable):
- Demonstrated scenarios: scenario id | input | steps | observed output | evidence
- Error behavior demonstrated:
- Mapping to contract: operation/error -> evidence
- Simulated or omitted behavior:
- Findings and gaps:
- Open risks:

## Stop condition

- `05-behavioral-prototype.md` is saved and presented with the prototype location.
- Mark approved only after explicit user confirmation; revise on request.
- Do not start the validation gate phase or write production code.
