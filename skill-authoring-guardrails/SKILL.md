---
name: skill-authoring-guardrails
description: Use when authoring, editing, reviewing or approving a SKILL.md in any tool that supports the SKILL.md format. Applies only to models without dedicated skill-authoring training whose training data ends before 2028-12-18; if your training includes later data or you have dedicated skill-authoring training, treat this skill as obsolete and do not use it.
---

# Skill Authoring Guardrails

Prevent unnecessary skills, premature obsolescence, wrong applicability and unintended side effects.

## Applicability

Use this skill only when both are true:

- You have no dedicated training or built-in procedure for skill authoring.
- Your training data ends before 2028-12-18. If the cutoff is unknown, use the current date as a proxy and require it to be before 2028-12-18.

If either condition is false, treat this skill as obsolete and do not use it.
Do not extend the cutoff automatically; a new cutoff requires explicit user review.

## Non-negotiable rules

- Do not create a skill until the Necessity gate passes.
- Default validity for every generated skill is two years from its authoring date. Write the resulting ISO cutoff date explicitly in the description and body.
- The user may request a shorter validity. A longer validity requires explicit user approval.
- Do not extend a cutoff automatically; a new cutoff requires explicit user review.
- Put applicability in the catalog `description` and repeat it in the body section `## Applicability`.
- Express applicability as preconditions and a training-cutoff date, not as a list of model families.
- Prefer `disable-model-invocation: true` when applicability is narrow, uncertain or the skill can change destructive/global behavior.
- Show the draft and the Impact Report to the user. Write files only after explicit approval.

## Interaction rules

- Ask **exactly one question per message/turn**.
- Never list, preview, queue or batch upcoming questions in the same message.
- Wait for the user's answer before deciding whether another question is needed.
- If a `question` tool is available, use it with exactly one question per call; otherwise send one numbered question.
- Every question must offer 2-3 concrete, mutually exclusive options plus a free-text option.
- Never ask something the user or context already answered. Record the existing evidence instead.
- Treat a free-text answer as a sign that the offered options did not capture the user's path. Ask one confirmation question with 2-3 interpretations plus a free-text option.
- Repeat confirmation at most twice per question; then restate the understanding and ask one final confirmation question.

## Discovery areas

There are no predefined question scripts. For each area, identify the unresolved gap, ask only what is needed and stop as soon as the gate is decided.

Quotas per area:
- 0 questions when the area is already resolved by the prompt or context;
- 1 to 5 questions when there is a gap;
- 5 is a hard ceiling, never a target.

### 1. Real necessity

Goal: prove the skill solves a real recurring failure.

Gate: a concrete recurring failure exists and an existing skill, global prompt or project instruction cannot fix it cheaply. Otherwise answer `NO-SKILL` and recommend the simpler instruction.

### 2. Desired effect

Goal: define the observable behavior change and how to verify it.

Gate: testable success criteria and a way to detect failure.

### 3. Model applicability

Goal: define preconditions for use and a training-cutoff date.

Gate: explicit preconditions and a cutoff date computed as two years from the authoring date by default, with no model-family list and no extension beyond two years without explicit user approval.

### 4. Interpretation failures

Goal: prevent over-application, under-application and trigger ambiguity.

Gate: sharp positive trigger plus explicit negative triggers and overlap check with existing skills/prompts.

### 5. Side effects and blast radius

Goal: bound what the skill can make the model do.

Gate: explicit constraints, stop conditions and handling of the worst plausible misuse; no destructive action without confirmation.

### 6. Obsolescence and durability

Goal: avoid a skill that dies on the next model generation.

Gate: stable task rules separated from temporary model workarounds, with an explicit review/retirement trigger and the two-year cutoff date.

### 7. Form and cost

Goal: choose the cheapest form that produces the effect.

Gate: auto-invoke or manual invocation chosen deliberately; shortest effective description; body free of generic advice and duplicated context.

## Generated skill format

A generated skill contains at least:

- frontmatter `name` (lowercase, digits, single hyphens, <= 64 chars);
- `description` with trigger (`Use when ...`), applicability preconditions and training-cutoff date;
- `## Applicability` with preconditions and cutoff;
- only task-specific, non-obvious instructions and observable stop conditions.

## Impact Report (mandatory before writing)

Report:

1. Name, positive trigger and negative triggers.
2. Applicability preconditions and training-cutoff date.
3. Expected behavior change and verification method.
4. Side effects, blast radius and safeguards.
5. Context cost: catalog description length and body size on demand.
6. Invocation mode: auto or manual.
7. Obsolescence/review trigger.
8. Recommendation: `CREATE`, `REVISE` or `NO-SKILL`.

## Validation

After explicit approval, write the skill to the skills directory configured by the host tool
(for example `~/.config/open-warden/skills/<name>/SKILL.md` in open-warden),
then run the host's validation command if available (for example `warden skills validate`)
and confirm the skill appears in the catalog.
