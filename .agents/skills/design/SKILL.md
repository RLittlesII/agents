---
name: design
description: "Design the technical solution for an agreed Feature, then have the design critiqued before any test or code is written against it."
---

Follow the artifact ownership and review boundaries in the repository guidance.

Use these skills: `spec-and-traceability` (`.agents/skills/spec-and-traceability/SKILL.md`), `coding-conventions` (`.agents/skills/coding-conventions/SKILL.md`), `test-from-scenarios` (`.agents/skills/test-from-scenarios/SKILL.md`), `technology-decisions` (`.agents/skills/technology-decisions/SKILL.md`), `deliver-change` (`.agents/skills/deliver-change/SKILL.md`).

The design owner commits the concern separation and the technical design to the
slice's branch, with a diagram only where prose cannot carry the point. When the claims carry business rules, the
business-rule owner advises where each invariant belongs. When persistence is
affected, the storage specialist supplies storage, transaction and migration
advice for the design owner to record. When the optional observability subsection
exists, the signal owner authors its declarations; absence does not require
creating it or invoking a specialist. The test owner reads the design for
testability and reports in the pull request, before any test depends on it. When the
design states a cost, the performance owner measures the available code or records
why it is not yet measurable in the performance strategy. The independent reviewer then
reads the design commits and returns findings in the pull request; the design
owner answers each there or in the design, and the reviewer re-reads what
changed. Interface scaffolding stays with the design owner. The design is
complete when its stubs and the failing tests against them exist on the same
branch.
Enter through this phase and continue under the delivery rule.

Work on: the request that invoked this skill
