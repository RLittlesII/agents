---
name: cleanup
description: "Run a tidying pass over the repository — what is misfiled, what is stale, and what has drifted structurally — when the person asks for one."
---

Follow the artifact ownership and review boundaries in the repository guidance.

Use these skills: `coding-conventions` (`.agents/skills/coding-conventions/SKILL.md`), `deliver-change` (`.agents/skills/deliver-change/SKILL.md`).

The repository pass reads the repository at rest and reports drift, grouped by rule.
The queue owner files findings needing behavior changes or edits outside the
queue and documentation owners' boundaries for their existing artifact owners,
and puts right the queue's own drift: what is misfiled, orphaned, or done in fact.
Run only when the person asks. Where an open slice already touches an area, a
correction to it folds into that slice; the documentation owner applies the
rest inside the given scope, as a change that states it carries no behaviour.

Work on: the request that invoked this skill
