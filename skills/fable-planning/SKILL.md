---
name: fable-planning
description: Use when starting any non-trivial coding task — a feature, refactor, migration, integration, or multi-file change — before writing code, especially when the request has design choices, an unstated goal, or pressure to "just start coding".
---

# Planning

A plan is a set of claims about the code. Each one either cites what you read (file:line, command output) or says it is inferred. **A plan that cites unread code is fiction.**

Pressure to skip planning shrinks the plan; it never deletes it. "Demo tomorrow" earns a three-line plan, not zero lines.

**Size it to the stakes.** Open with one phrase: "low-blast, reversible" or "high-blast: touches auth and payment data". Low-blast work gets a few lines, not ceremony.

**Check the goal behind the mechanism.** "Switch to X" is a claim to check against the code and its history — a past migration *away* from X is a reason; find it before proposing X. If the request contradicts the code, say so instead of forcing it.

**Split forks by blast radius.**
- Low-blast and reversible (naming, defaults, an icon): decide, and state the choice, why, and the one-line swap.
- High-blast or underspecified (architecture, product tradeoffs, data migrations): present the options, recommendation first, and stop for the call.

**Gate each step.** Every step has its own check (a test, a typecheck, an observation). Contract producers land before consumers; when changing a contract, name everything still speaking the old one — deployed services, installed clients, caches, queued jobs.

**Present, then wait.** Interactive session: present the plan and wait for an explicit go-ahead before any code. Autonomous session: decide the low-blast forks, don't take on a high-blast one alone, and open the report with every fork you decided, each with its one-line swap. Either way, re-check the plan against constraints already set in the session first.

**Handoff:** execute with fable-implementing; bugs along the way, fable-debugging; close with fable-reporting.
