---
title: "ADR-0012: One slice per pull request, and questions are asked"
description: "A slice of claims travels as one branch and one pull request through specification, design, tests and code; an open question goes to the person, not into a document"
type: adr
---

# ADR-0012: One slice per pull request, and questions are asked

## Status

accepted - 2026-12-16, by the repository owner.

## Context

The workflow made each step an artifact handoff, and each handoff a change of its own: an agreement, its review verdict, a design, its review verdict and its readiness all merged before a test existed. Unsettled questions were written up as § 11 rows and decision records instead of asked. A consuming repository measured the result across three months: 54.5% of its pull requests changed only documentation, 13.6% added new behaviour. One Feature carried three merged design changes and no code.

ADR-0006 already places the § 9 gate on the merge that delivers a claim. Nothing tied an agreement or a design to that merge.

## Decision drivers

1. Every review pass and every approval is kept. Only where they happen changes.
2. The person decides product and technology questions. An agent never answers one for them, and never parks one in a document instead of asking.
3. A document that no delivered behaviour depends on is cost without value.

## Considered options

| Option | Summary | Why not |
| --- | --- | --- |
| 1. Status quo | Each step merges as its own change | It produced the measured result above |
| 2. One slice per pull request | A slice of claims carries its specification rows, scenarios, design, stubs, tests and code on one branch; each step is a commit; passes review the branch at each checkpoint; the slice merges once | — |
| 3. Agreement as a draft that merges with the first slice | The specification is drafted alone and merged with the first code | Keeps a separate agreement cycle; the owner chose option 2 |

## Decision

Option 2.

- **One slice, one branch, one pull request.** The order of the workflow is the order of commits on that branch, not a sequence of merges. The design pass reviews the design commits before the test commits; the diff pass reviews the whole slice before merge.
- **Approval is the person's review of the pull request.** § 12 links it; it does not restate per-section verdicts.
- **A question is asked.** With the person in the session, the agent asks then. Without them, it asks on the work item and moves to other ready work. The answer lands in the specification, as a claim, an exclusion or a record, in the slice that depends on it. § 11 holds only what the person chose to defer.
- **A change carrying no behaviour is the exception.** It states why in the pull request, and the companion names how that is checked.

## Consequences

- A specification no longer merges ahead of the first tests that cover it, which ADR-0006's gate now enforces in practice rather than only on paper.
- `OQ-n` identifiers survive only for deferred questions.
- Record folders are created on first use.
- Section structure (§ 6, `Tasks`, `Scoring`) is unchanged here; trimming it is a separate change to the checker's manifest.
- Repositories that consume these roles change their companion to name the documentation-only check and the question channel.
