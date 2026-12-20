# Skills

Personal, harness-agnostic skill library maintained by Esdras Schonevald.

This repository contains my reusable instructions in the portable `SKILL.md`
format. It is intentionally independent from any agent harness or tool: the
skills are developer identity and workflow preferences, not a built-in
component of open-warden or any other runtime.

## Layout

Each skill lives in its own directory with a `SKILL.md` file:

```text
.
├── LICENSE
├── README.md
├── clarify-one-at-a-time/
│   └── SKILL.md
├── confirm-before-implementation/
│   └── SKILL.md
├── minimal-fix/
│   └── SKILL.md
├── skill-authoring-guardrails/
│   └── SKILL.md
├── validate-early/
│   └── SKILL.md
├── validate-early-context/
│   └── SKILL.md
├── validate-early-contract/
│   └── SKILL.md
├── validate-early-domain/
│   └── SKILL.md
├── validate-early-gate/
│   └── SKILL.md
├── validate-early-prototype/
│   └── SKILL.md
└── validate-early-scenarios/
    └── SKILL.md
```

A skill uses YAML frontmatter with at least `name` and `description`, followed
by the instructions body:

```markdown
---
name: example-skill
description: Use when the task matches this skill's trigger.
---
# Example Skill

Instructions for applying this skill.
```

## Current skills

| Skill | Purpose |
| --- | --- |
| `clarify-one-at-a-time` | Ask one bounded question at a time when a material ambiguity blocks the task. |
| `confirm-before-implementation` | Present a plan and get confirmation before changing state. |
| `minimal-fix` | Fix bugs with the smallest acceptable change and avoid unrelated churn. |
| `skill-authoring-guardrails` | Author and review `SKILL.md` files without unnecessary or premature skills. |
| `validate-early` | Orchestrate pre-implementation product validation and block production code until the validation gate is approved. |
| `validate-early-context` | Capture problem, users, scope, constraints, and success metrics for a new demand. |
| `validate-early-domain` | Make domain terms, entities, rules, invariants, and exceptions explicit with concrete examples. |
| `validate-early-scenarios` | Turn domain rules into end-to-end happy-path, edge, permission, and failure scenarios. |
| `validate-early-contract` | Define the behavior contract as the source of truth before implementation. |
| `validate-early-prototype` | Demonstrate intended and error behavior with a non-production behavioral prototype. |
| `validate-early-gate` | Record the explicit go/no-go validation decision before implementation starts. |

## Using this repository

Point any `SKILL.md`-compatible harness at this directory. Do not copy the
skills into a harness-specific default directory unless that harness requires
it.

For local open-warden, keep the path in `~/.config/open-warden/warden.yaml`
and export `WARDEN_CONFIG`:

```yaml
skills:
  paths:
    - /home/esdras/src/esdras-schonevald/skills
```

```bash
export WARDEN_CONFIG="$HOME/.config/open-warden/warden.yaml"
warden skills list
warden skills validate
```

The path can also be passed explicitly when needed:

```bash
warden skills list --config ~/.config/open-warden/warden.yaml
```

## Authoring conventions

- Write skills, documentation, branches and commits in English.
- Use lowercase letters, digits and single hyphens for skill names.
- Write descriptions as triggers starting with "Use when ...".
- Keep each skill independent from a specific harness or model provider.
- Do not add secrets, credentials or machine-specific paths to a skill.
- Validate the catalog before committing:

```bash
warden skills validate --config ~/.config/open-warden/warden.yaml
```

## Versioning

- The main branch is `master`.
- Every merge into `master` receives a new lightweight SemVer tag.
- Changes follow Semantic Versioning:
  - **PATCH** (`v1.0.0` → `v1.0.1`): change to an existing skill.
  - **MINOR** (`v1.0.0` → `v1.1.0`): add a new skill.
  - **MAJOR** (`v1.0.0` → `v2.0.0`): compatibility break, such as newer
    models no longer accepting the older skill format.
- Tags are created manually after each merge, following this policy.

## License

GPL-3.0. See [LICENSE](LICENSE).
