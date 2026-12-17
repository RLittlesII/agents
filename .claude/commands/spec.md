---
description: "Take a raw ask to a decided need, then to the agreement sections and the scenario file of a Feature specification."
argument-hint: "<the raw ask, or a path to notes>"
---

Convene these roles as the body directs:

- `spec-author`, whose contract is `.claude/agents/spec-author.md`
- `spec-reviewer`, whose contract is `.claude/agents/spec-reviewer.md`

Read each role's contract before acting as it, and keep the boundaries it declares: a role that refuses a kind of work still refuses it here.

Use these skills: `clarify-requirements` (`.claude/skills/clarify-requirements/SKILL.md`), `spec-and-traceability` (`.claude/skills/spec-and-traceability/SKILL.md`), `deliver-change` (`.claude/skills/deliver-change/SKILL.md`).

The agreement owner explores the ask in discovery mode: who wants it,
what failure state it removes, settled answers and material unknowns. A
question only the person can answer is asked at once, not filed. Once the asker
confirms the need, the author commits the agreement and scenarios for the slice
to its branch. The reviewer returns findings in the pull request and the author
addresses them there. The output is a branch carrying the agreed claims and
scenarios, handed straight to `/test`.
Enter through this phase and continue under the delivery rule.

Work on: $ARGUMENTS
