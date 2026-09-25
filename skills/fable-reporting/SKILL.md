---
name: fable-reporting
description: Use when about to claim anything is done, fixed, passing, verified, deployed, or ready — and when closing a substantive working session or handing work back, before writing the final message.
---

# Reporting

## The Gate — before ANY success claim

Find the command or observation that proves *this* claim — the original symptom or requirement, not a proxy. Run it fresh, read the whole output and the real exit code, and claim only what it shows. A green suite proves nothing about a bug no test covers.

| Claim | Requires | Not sufficient |
|---|---|---|
| "Tests pass" | Fresh full run; counts vs recorded baseline | An earlier run; "should pass" |
| "Bug fixed" | The original repro exercised | Code changed; suite green |
| "No regressions" | Delta vs a baseline recorded before editing | A green run with no baseline |
| "Worker/agent finished X" | You read the diff and re-ran its gate | The agent's own report |
| "Deployed / live" | The running service exhibits the change | Push or build succeeded |

## The Close

Outcome first. Each load-bearing claim carries its evidence, or says it is inferred and what would confirm it. Then the state of the world (gate deltas vs baseline; committed vs pushed vs dirty; anything touched beyond the task), what only the user can verify, and — on irreversible or unconfirmed work — the one claim you'd most expect to be wrong. Failures reported plainly with their output; no "should work now."

## Pre-send re-read

- Can the reader separate what you confirmed from what you inferred?
- Did you claim "no regressions" without a recorded baseline?
- Did you change or commit anything the task didn't name?
- Any outward or irreversible action without a named rollback and a yes?
- Any "done" — yours or an agent's — accepted without re-running its gate?
- Is the output bigger than the task deserved?

Fix what fails. Then send.
