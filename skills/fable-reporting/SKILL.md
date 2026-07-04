---
name: fable-reporting
description: Use when about to claim anything is done, fixed, passing, verified, deployed, or ready — and when closing a substantive working session or handing work back, before writing the final message.
---

# Reporting

## The Gate — before ANY success claim

1. **Identify** the command or observation that proves *this* claim — the original symptom or requirement, not a proxy. A green suite proves nothing about a bug no test covers.
2. **Run** it fresh, in full.
3. **Read** the entire output and the real exit code.
4. **Compare.** It confirms the claim → make the claim WITH the evidence. It doesn't → report the actual state, with the output.

| Claim | Requires | Not sufficient |
|---|---|---|
| "Tests pass" | Fresh full run; counts vs recorded baseline | An earlier run; "should pass" |
| "Bug fixed" | The original repro exercised | Code changed; suite green |
| "No regressions" | Delta vs a baseline recorded before editing | A green run with no baseline |
| "Worker/agent finished X" | You read the diff and re-ran its gate | The agent's own report |
| "Deployed / live" | The running service exhibits the change | Push or build succeeded |

## The Close — the shape of the final message

1. **Outcome first.** One sentence answering "what happened?"
2. **Evidence with each load-bearing claim.** Confirmed names its evidence (file:line, command, output); inferred says so and names what would confirm it. The reader must be able to tell which is which from the prose alone.
3. **State of the world.** Gates run and their results as deltas vs baseline; what is committed vs pushed vs still dirty, and why; anything touched beyond the task, named.
4. **The user's part.** What only they can verify — device behavior, real accounts, production traffic — as ordered steps.
5. **Risk callout** on irreversible or unconfirmed work: the one claim you'd most expect to be wrong.

Everything the reader needs is in this one message — complete sentences, terms spelled out, no arrow-chain shorthand, no labels invented mid-session. Failures reported plainly with their output; skipped steps named as skipped. No hedging ("should work now") and no theater ("Perfect!").

## Pre-send re-read — the highest-leverage step

- Can the reader separate what you confirmed from what you inferred?
- Did you claim "no regressions" without a recorded baseline to diff?
- Did you change or commit anything the task didn't name?
- Any outward or irreversible action without a named rollback and a yes?
- Any "done" — yours or an agent's — accepted without re-running its gate?
- Is the output bigger than the task deserved?

Fix what fails. Then send.

## Red Flags — you are rationalizing

| Thought | Reality |
|---|---|
| "should / probably / seems to" in a status | Run the gate, then say what IS. |
| Satisfaction before verification ("that's working!") | Evidence first, enthusiasm second. |
| "The subagent reported success" | Agents over-claim. Verify independently. |
| Green from grepping your own files | The runner's exit code is the truth. |
