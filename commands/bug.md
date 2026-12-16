---
name: bug
description: Reproduce a failure and prove its cause, pin it with a failing test, then fix it and record the lesson the fix reveals.
roles: [bug-finder, test-writer, implementer, database]
skills: [test-from-scenarios, spec-and-traceability, deliver-change]
argument-hint: "<the report, or a path to it>"
---

The diagnostic pass reproduces the failure with steps anyone can run, classifies it,
and traces the cause back from the symptom. Given several reports, it ranks
them and asks the reporter or the person, on the work item, for what an
unattributed report is missing.
When the report
carries a log, the diagnostic pass reads it first for the sequence and the decisive line. The test owner turns the reproduction into a test that
fails for that cause. The implementation lead makes it pass and commits the fix with its
lesson when the fix changes a claim or a skill; a fix that reveals nothing writes none.

When persistence is affected, the storage specialist supplies read-only
investigation evidence, then bounded persistence changes only against the
cause the failing test shows, the design on this branch and the failing tests. The implementation lead
integrates the correction.

Work on: $ARGUMENTS
