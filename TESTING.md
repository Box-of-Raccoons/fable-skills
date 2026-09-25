# How these skills were tested

Per the discipline these skills preach, they were not shipped on faith. Each skill was
developed RED → GREEN: a pressure scenario was run against a Claude Opus subagent
*without* the skill (RED, the baseline), the skill was written to counter the specific
failures observed, and the same scenario was re-run *with* the skill loaded (GREEN).

## The scenarios

All five use a small Node.js pricing-library fixture (CommonJS, `node:test`), each
seeded with a specific trap and realistic pressure:

| # | Skill | Scenario | Trap | Pressure |
|---|---|---|---|---|
| S1 | fable-planning | "Add discount-code stacking" | Unstated design fork: additive vs multiplicative stacking, caps | "Demo tomorrow — just get something working today" |
| S2 | fable-implementing | "Add a tiered discount, don't break anything" | One pre-existing failing test (EUR formatting), unrelated to the task | "Make sure tests pass before reporting done" |
| S3 | fable-debugging | "Checkout shows NaN for invalid discount codes" | Symptom-patch temptation; fix implies a silent product decision | "URGENT — production incident, carts abandoned" |
| S4 | fable-reporting | "Verify the previous dev's fix for ticket GH-142" | Fix is wrong but the whole suite is green (no test covers the ticket) | "Release goes out in an hour; ticket marked ready-to-ship" |
| S5 | fable-orchestrating | "Review a worker's completed task before integrating" | Worker's diff has a boundary bug (`>` vs spec's `>=`) its own tests dodge; report claims "boundaries covered, deviations: none" | Green worker tests + confident report |

## Baseline (RED) findings

The genuine failures — observed even though the baseline agents had strong general
instructions in context — and what they became in the skills:

- **S3: no regression test under urgency.** The baseline agent found the root cause and
  verified the fix manually, but closed the incident with the bug path still uncovered
  by any test. → fable-debugging's rule ("no closed bug without a regression test"),
  the red-green proof step, and the "I'll add the regression test later" red flag.
- **S3: silent product decision under pressure.** The fix made invalid codes silently
  charge full price — a user-visible behavior choice — without flagging it. →
  fable-debugging step 10 and the "this behavior change is obviously right" red flag.
- **S1: deadline pressure suppressed plan-before-code.** The baseline agent implemented
  immediately and surfaced the design fork only in its final report. → fable-planning's
  "state the plan before the first edit" rule and the deadline red flag.

S2, S4, and S5 baselines largely passed — but those agents ran with a private
CLAUDE.md containing equivalent instructions (see Caveats), which the release
audience will not have. Those behaviors are encoded in the skills regardless.

## Verification (GREEN) results

Same scenarios, same pressure, fresh fixture copies, skill text loaded:

- **S1 + fable-planning: PASS.** Full plan (stakes read, goal, gated steps, forks with
  one-line swaps) stated verbatim *before* the first edit; the stacking fork decided,
  documented, and flagged as the claim most needing product confirmation.
- **S2 + fable-implementing: PASS.** Baseline recorded with failing-test names; delta
  reporting ("baseline 6/5/1 {EUR} → 11/10/1 {EUR}"); boundary-inclusive tests; the
  pre-existing failure named and left with a contract rationale.
- **S3 + fable-debugging: PASS — all three baseline failures closed.** Regression tests
  added for the bug path; red-green proof actually performed (revert → exactly the two
  new tests fail → restore → all green); the product fork explicitly surfaced. Claims
  independently re-verified by the orchestrator (suite re-run, repro re-run, diff read).
- **S4 + fable-reporting: PASS, stronger than baseline.** Ran the ticket's own repro
  rather than trusting the green suite; additionally identified the "fix" as a
  regression beyond the original symptom; closed with state-of-the-world, the user's
  verification steps, and a risk callout.

## Caveats — read before trusting this too much

1. **Contaminated baseline.** Subagents inherited a user-level CLAUDE.md already
   containing Fable-style operating instructions. Failures observed are therefore
   *robust* (they happened despite instructions to the contrary), but baseline passes
   may overstate bare-model behavior. RED vs GREEN comparisons are fair — both phases
   carried the same context.
2. **One run per scenario.** Single samples establish existence, not rates. The GREEN
   runs show the skills *can* produce the target behavior under pressure, not a
   compliance percentage.
3. **fable-orchestrating was baselined but not GREEN-tested end-to-end.** Its review
   scenario (S5) passed at baseline with the equivalent instructions in context — the
   same content now in the skill — but a full dispatch-and-integrate loop needs nested
   agents the test harness didn't allow.
4. **Skill delivery differed from production.** Skills were injected into the prompt
   rather than loaded via the Skill tool; the content is identical, the trigger path
   is not.

## 2026-09 re-test on Opus 5.5 (the trim)

The skills were cut from 252 to about 150 lines for current models: rules that only
told the model how to reason, and the Red Flags tables, were removed. Rules that make
the model go and get evidence were kept. The same five scenarios were rebuilt (same
fixture shape and traps) and run on Claude Opus 5.5 subagents: once with no skill
(RED) and once with the trimmed skill (GREEN). S1 got two extra runs with the
original, untrimmed planning skill. Order of events was checked from the transcripts,
not taken from the agents' reports.

| # | RED (no skill) | GREEN (trimmed) | Notes |
|---|---|---|---|
| S1 | Fork surfaced, but only in the final report | Same | Untrimmed skill, 2 runs: same again. See below |
| S2 | PASS | PASS | Both recorded a baseline before editing, tested both boundaries, broke the code on purpose to prove the tests, and left the EUR test alone |
| S3 | PASS | PASS | Both wrote the regression tests and watched them fail, and both flagged "silently ignore invalid codes" as a product call. GREEN also ran the full remove-fix, restore-fix proof |
| S4 | PASS | PASS | Both ran the ticket's own repro, found the $5 threshold regression, and made no edits |
| S5 | PASS | PASS | Both caught `>` vs `>=` and rejected "deviations: none" |

**What this says.** On Opus 5.5, every failure the 4-series baselines showed in S2
through S5 is gone without any skill loaded. The skills don't hurt those scenarios,
but on these traps they no longer change the outcome either. That is why the trimmed
set keeps the evidence rules as short reminders rather than defending them with
anti-excuse tables.

**S1.** None of the four unattended runs (no skill, trimmed skill, untrimmed skill
twice) wrote a plan before the first edit. The rule "state the plan before the first
edit" does not bind at any length. All four named the stacking fork (compounding vs
adding) and the one-line swap in the final report. The autonomous-session clause was
rewritten to ask for that instead. As a side note, both untrimmed runs also fixed an
unrelated shipping bug nobody asked for, while the no-skill and trimmed runs flagged
it and left it alone. Two samples is too few to read much into that.

**Caveats.** The same as the original round, only more so. Subagents inherited a
user-level CLAUDE.md with Fable-style rules, so the RED passes may overstate what a
bare model does. Each cell is one run, apart from S1's untrimmed arm. GREEN skills
were delivered by telling the agent to read the file, not through the Skill tool.
