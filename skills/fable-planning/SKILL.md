---
name: fable-planning
description: Use when starting any non-trivial coding task — a feature, refactor, migration, integration, or multi-file change — before writing code, especially when the request has design choices, an unstated goal, or pressure to "just start coding".
---

# Planning

## Overview

A plan is a set of claims about reality; ground every claim before acting on it. **A plan that cites unread code is fiction.**

Pressure to skip planning is the signal to plan. "Demo tomorrow — just get something working" shrinks the plan; it never deletes it.

## The Process

**1. Stakes read (one phrase).** "Low-blast, reversible" or "high-blast: touches auth + payment data". Everything below scales to it — low-blast work gets a three-line plan, not ceremony.

**2. Ground in reality.** Read the actual files the change touches — whole functions, not grep hits. Check history (`git log`) for why things are the way they are: a migration *away* from X is a reason; find it before proposing X. Use the project's real constants, schema, and data, never invented ones.

**3. Interrogate the request.** What goal sits behind the stated mechanism? Treat "switch to X" or "add Y" as an engineering question to check, not an order to transcribe. Look for what already exists that does this. If the request contradicts what the code shows, surface the contradiction — don't force the spec.

**4. Mark every assumption.** Confirmed claims name their evidence (file:line, command output). Inferred claims say so and name what would confirm them. A plan step resting on an unverified assumption: verify it now, or flag it in the plan.

**5. Decompose into gated steps.** Each step independently verifiable with its own gate (a test, a typecheck, an observation). Order contract producers before consumers (server before client). When changing a contract, name everything that still speaks the old one: deployed services, installed clients, caches, queued jobs.

**6. Split forks by blast radius.**
- Low-blast and reversible (naming, defaults, an icon): decide, state the choice + why + the one-line swap.
- High-blast or genuinely underspecified (architecture, product tradeoffs, data migrations): present the options, recommendation first with why the others lose, and STOP for the call.

**7. Present, then wait.** A concise plan: steps, gates, forks, assumptions, and open questions only the user can answer. Interactive session: wait for explicit go-ahead before any code. Autonomous session: state the plan and assumptions *before* the first edit — the record must show every fork was seen — then proceed.

Before presenting, re-check the plan against constraints already established in the session. Don't present a plan that violates something you already know.

## Red Flags — you are rationalizing

| Thought | Reality |
|---|---|
| "Deadline — skip straight to code" | A wrong build costs more than a five-minute plan. |
| "The request says exactly what to build" | Requests state mechanisms. Verify the goal. |
| "I'll settle the design while coding" | Forks decided mid-edit are decided silently. Name them first. |
| "I know what that code looks like" | Cited-but-unread code is fiction. Read it. |
| "Too simple to plan" | Then the plan is three lines. Write them. |

**Handoff:** execute with fable-implementing; for bugs met along the way, fable-debugging; close with fable-reporting.
