---
name: fable-orchestrating
description: Use when fanning work out to subagents or worker agents — multi-repo or multi-unit implementation, parallel task execution, or reviewing and integrating a worker's completed output.
---

# Orchestrating

## The Rule

**Workers write code; the orchestrator owns correctness.** An agent's self-reported "done" never substitutes for a gate you ran yourself.

## Division of labor

- **Workers run their own task-level gates.** Have each worker run its task's targeted checks (typecheck, focused tests) and report the real output — a worker that ran its checks reports far more usefully than one desk-checking from memory. Probe once rather than assuming shell is denied; a stale "workers can't run shell" belief needlessly serializes every gate through the orchestrator. Where shell truly is denied, say so in the prompt ("file edits and desk-check only; the orchestrator runs all verification").
- **Orchestrator owns git — policy, not capability.** Workers can usually run git, which is exactly why the rule must be stated: parallel agents in one tree trample each other, and branch discipline needs one owner. Create branches BEFORE dispatch, write every commit, perform every merge.

## Scheduling

- One agent per working tree. Two agents in one checkout trample each other — serialize same-repo work; parallelize across repos.
- Cross-repo contract changes land producer-first: the server (and its tests) merges before the consumer, even when both were built in parallel.
- While a worker owns a repo, don't touch that repo yourself.
- Dispatch in the background and keep orchestrating while workers run — review a finished worker, prep the next spec; don't idle on the slowest. If the harness over-delegates, cap it deterministically (e.g. `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`).

## The worker prompt — self-contained, every time

- Absolute repo path, the pre-created branch, the tech stack.
- The exact spec: files and line ranges, the approach, and the WHY — workers make better local decisions when they know the invariant being protected.
- Hard constraints restated even if they live in project docs: test policies (e.g. "additive assertions only"), commit-message rules, "read X fully before editing", "don't touch Y".
- An escape hatch: "if the code contradicts this spec, STOP that item and report — don't force the change."
- Review workers get a coverage charter: "report every issue you find, including low-confidence and low-severity ones, each with a confidence and severity attached — filtering happens downstream." Current models follow "only report high-severity issues" literally and silently drop real findings.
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
| "The worker says its tests pass" | Good evidence — and you still re-run the gate before integrating. |
| "Its tests all pass — ship it" | Its tests can dodge the spec (a boundary written `>` with tests that avoid the boundary). Diff against the SPEC. |
| "I'll review all the workers at the end" | Defects compound across tasks. Review at completion. |
| "Same repo, different files — safe to parallelize" | Same tree = trampling. Serialize. |
| "The report says 'deviations: none'" | That's a claim. The diff is the record. |
