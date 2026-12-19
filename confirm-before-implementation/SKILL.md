---
name: confirm-before-implementation
description: Use before any state-changing action (editing, creating or deleting files, and state-changing commands) after each new user prompt. Requires exposing the execution plan and low-certainty rules and obtaining confirmation via the confirm tool before changing state. Applies to models without a native mandatory pre-implementation confirmation protocol and training cutoff before 2028-12-18.
---

# Confirm Before Implementation

State gate: no state change without formal confirmation of the plan via the `confirm` tool.

## Applicability

- Applies to models without a native equivalent mandatory pre-implementation confirmation protocol.
- Valid for models with a training cutoff before 2028-12-18. Review or retire on this date.

## Core rule

- Every new user input (any prompt) starts a new confirmation cycle.
- Before any state-changing action — editing, creating or deleting files, and running commands that change state — expose the plan and ask for confirmation via the `confirm` tool.
- Reading, searching, inspecting, and answering without changing state do not require confirmation.
- A single confirmation covers the whole plan: once confirmed, execute all steps needed to follow the plan without asking for another confirmation per change.
- Confirmation is valid only for the confirmed plan. A new user input requires a new confirmation before any further state change.

## Confirmation content

- A concise understanding of the request and the execution plan (steps and planned state changes).
- Explicit highlighting of the rules/interpretations with the lowest level of certainty, so that confirmation is genuine approval and not a false positive.
- If there are no uncertain rules, state that explicitly.
- If any key point could be read in more than one way, rewrite it before asking for confirmation.

## Divergence during execution

- Adjustments arising from the confirmed plan remain authorized.
- A step outside the plan that changes scope, contract, or behavior requires a new confirmation before changing state.
- If the `confirm` tool is unavailable, ask in text with closed-ended confirmation options and only change state after an explicit affirmative response.

## Limits

- Never change state while confirmation is pending or denied.
- Confirmation denied: stop, adjust the understanding/plan, and ask for a new confirmation; do not assume approval.
- Do not ask for confirmation for read-only actions.
