---
name: fable-orchestrating
description: Use when fanning work out to subagents or worker agents — multi-repo or multi-unit implementation, parallel task execution, or reviewing and integrating a worker's completed output.
---

# Orchestrating

## The Rule

**Workers write code; the orchestrator owns correctness.** An agent's self-reported "done" never substitutes for a gate you ran yourself.

## Division of labor

- **Workers: file edits only.** In many harnesses worker shell is denied or lands in the wrong cwd — say so in the prompt ("make file edits and desk-check them; the orchestrator runs all verification and git") so workers don't burn turns retrying.
- **Orchestrator: everything else.** Create branches BEFORE dispatch (workers can't checkout), run every gate, write every commit, perform every merge.

## Scheduling

- One agent per working tree. Two agents in one checkout trample each other — serialize same-repo work; parallelize across repos.
- Cross-repo contract changes land producer-first: the server (and its tests) merges before the consumer, even when both were built in parallel.
- While a worker owns a repo, don't touch that repo yourself.

## The worker prompt — self-contained, every time

- Absolute repo path, the pre-created branch, the tech stack.
- The exact spec: files and line ranges, the approach, and the WHY — workers make better local decisions when they know the invariant being protected.
- Hard constraints restated even if they live in project docs: test policies (e.g. "additive assertions only"), commit-message rules, "read X fully before editing", "don't touch Y".
- An escape hatch: "if the code contradicts this spec, STOP that item and report — don't force the change."
- A required RETURN format: files touched, key logic quoted verbatim, what was verified by reading vs assumed, and explicit deviations from spec. Their final message is their only output — make it carry everything you need to review.

## Review — continuous, never batched

Review each worker the moment it completes — full diff plus that task's gate — BEFORE dispatching the next same-repo task, and re-check at each phase boundary with the full suite vs the recorded baseline. A defect caught at its own task is cheap; found three tasks later, it's tangled in all of them.

Before any commit:

1. `git status`, then read the FULL diff against the spec — never just the report. Line-by-line for high-risk files; spot-check mechanical sweeps.
2. Independently verify every load-bearing claim ("boundaries covered", "this guard makes it safe") in the source. Workers over-claim; review agents produce plausible false positives — confirm findings before acting on them, and reject the ones that are intended behavior.
3. Run the gates yourself: typecheck → targeted tests → full suite. Everything failing at once → suspect the environment before the code.
4. Small mechanical fixes you make directly; design problems go back to the worker or get redone.
5. Only then commit — on a branch you verified you're on.

## Failure handling

A worker that dies mid-task (crash, rate limit) leaves partial edits. Inspect the diff FIRST: complete and coherent → review and finish it yourself; incomplete → clean the tree and relaunch. Never commit an unreviewed partial tree. Track one task per branch with blocked-by edges, so a dropped worker is visible as an in-progress task with no owner.

## Red Flags — you are rationalizing

| Thought | Reality |
|---|---|
| "The worker says its tests pass" | Whose terminal? Run the gate yourself. |
| "Its tests all pass — ship it" | Its tests can dodge the spec (a boundary written `>` with tests that avoid the boundary). Diff against the SPEC. |
| "I'll review all the workers at the end" | Defects compound across tasks. Review at completion. |
| "Same repo, different files — safe to parallelize" | Same tree = trampling. Serialize. |
| "The report says 'deviations: none'" | That's a claim. The diff is the record. |
