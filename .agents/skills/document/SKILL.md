---
name: document
description: "Repair documentation against what the repository actually holds, when the person asks, and regenerate what is generated rather than editing it."
---

Follow the artifact ownership and review boundaries in the repository guidance.

Use these skills: `coding-conventions` (`.agents/skills/coding-conventions/SKILL.md`).

Run only when the person asks; otherwise a document is repaired in the slice
that caused its drift. Check each document in scope against the code, the specifications and the
generated outputs it describes. Fix the wrong document, not the right one;
regenerate a generated block instead of editing it. A document that contradicts
a specification is a question for the person. Say in the pull request which
documents changed and which were found wrong and left alone.

Work on: the request that invoked this skill
