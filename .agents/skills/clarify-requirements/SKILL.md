---
name: clarify-requirements
description: Resolve genuinely material requirement ambiguity in a specification-driven repository. Use when two plausible readings would change user-visible behaviour, the data shape, a public surface, or a provider's terms.
---

# Clarify requirements

**Project rules.** This skill is portable. The method's shared facts — id
schemes, section ownership, spec layout — are in
[`sdd-conventions`](../sdd-conventions/SKILL.md). The consuming repository's
companion skill, `<project>-conventions` § "Questions", names where this rule
lands there. Read all three.

## First, look

The specification, the scenarios, the sibling Features' scope sections, the
decision records, the lessons, the code, and the tests. Most questions are already
answered there. A question the person chose to defer sits in § 11; do not
re-ask it unless the work now depends on it.

## Decide or ask

For project technology choices, use
[`technology-decisions`](../technology-decisions/SKILL.md) for evaluation and
human authorization; this skill governs the questions and requirement answers.

- **Reversible, with no behavioural change?** Decide it, and state the
  assumption in the commit or pull request. Folder names, class structure, the order of two independent
  operations — those are yours.
- **Ask one concise question** when the answer cannot be found and the choice
  materially changes user-visible behaviour, the data shape, a public surface,
  credential handling, a provider's terms, or a guarantee the design makes.
  Include: the evidence you already have, two concrete readings, what each costs,
  and the smallest decision that unblocks you.
- **Ask what rule the answer follows**, not only which option wins. A ruling
  without its rule cannot be checked later, and a standing convention will
  eventually contradict it once code is built on both.
- **Never resolve material ambiguity by assumption** — not under a spike framing,
  not under a prototype framing, not because the session is nearly over.

Weigh how hard the action is to undo against how ambiguous it is:

|                  | Reversible            | Hard to reverse       | Irreversible |
| ---------------- | --------------------- | --------------------- | ------------ |
| Low ambiguity    | proceed, state it     | proceed, state it     | ask          |
| Medium ambiguity | proceed, state it     | ask                   | ask          |
| High ambiguity   | ask                   | ask                   | ask          |

An irreversible action always stops for an answer. A reversible one with little
ambiguity never does: asking there is indecision, and it teaches the person to
stop trusting the judgement. A standing instruction or an earlier authorization
already answers what it covers; within its scope, do not ask again.

## Present one decision at a time

A question is asked, not filed.
The current lead puts it to the person at once — in the session when they are
present, on the work item when they are not — including questions returned by
contributors. Queue the remaining questions in the session, not in § 11 and not
in a bulleted or numbered questionnaire. § 11 holds only what the person chose to
defer.

Ask one actionable question, then wait for its answer before presenting the
next. Resolve prerequisites first; use each answer to revise or remove the
remaining questions. Independent authorized work may continue while waiting.

Cite records by qualified key under `sdd-conventions` § "ID schemes". In the
decision prompt, explain the relevant behavior and evidence, why the choice
matters now, and what the answer unblocks. Context belongs in the question;
record references remain key-based.

Offer concrete options with their consequences and a recommendation with its
reason. Options may be a list within that single question; do not hide several
decisions inside one prompt. Ask for the smallest choice and its governing rule.
Use a structured question control when available, with one question per call.

When an answer comes back, say whether it resolves the decision, write it back,
and then present the next question. An incomplete answer gets one focused
follow-up; silence is not a choice.

## When nobody can answer

A halt is a return, not a wait. Post the current contextualized question on
the work item with the work finished so far and the questions still queued, and
move to other ready work. Never pick a default, and never produce output that
assumes the answer.

## An exploratory comment is not a decision

"What if we…", "another thought…", a reference to how a previous project did it —
these are substantive enough to change direction and carry none of the structure
of a decision: no explicit choice and no rejected alternative. **Escalate
before allocating work against one.** "This sounds like it could be a direction
change — is it exploratory, or a decision?" is a cheap question that
prevents a day of wasted design.

A choice that moves a load-bearing boundary is asked, always, whatever the
table above says.

## A pullback scopes only what was withdrawn

The opposite error costs as much and is harder to catch. When someone pulls back
from a direction, they withdrew **what they named**, not everything adjacent to
it — and "we deferred that" reads as caution rather than as a claim needing
evidence, so nobody checks it.

**Before recording that something is undesigned, open the specification and read
the section.** When a design genuinely is superseded, ask the person, and land the
answer **on the specification that owns it** — never a contradicting note in a
third document that points at neither.

The incident behind both halves: a "what if we…" about a load-bearing boundary
was relayed as a decision and design started toward it; the pullback that
followed was then read as withdrawing more than it named.

## Write the answer back

In the slice that depends on it, so the next session starts from the answer:

- The answer becomes a claim, a scenario, a specification edit, or an
  out-of-scope row. **The specification is where it lands first.**
- A product or scope call the person made also gets a decision record: what
  was chosen, and what was rejected when the person named it. The specification
  edit is the record of everything else.
- A design change updates the section it affects and the item's acceptance
  criteria.

An answer that exists only in conversation was never written back.

## Never add

- An assumption standing in for a material decision.
- An irreversible action taken on an assumption.
- A question asked that a standing instruction already answers.
- A question asked that the specification already answers.
- A question filed in a document instead of asked.
- An exploratory comment treated as ratified.
- A note in a third document contradicting a specification it does not cite.
- A ruling that names the winning option but not the rule it follows.
- A default picked, or output produced, while a blocking question is unanswered.
