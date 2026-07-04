---
name: fable-debugging
description: Use when hitting any bug, test failure, crash, incident, flake, or unexpected behavior — before proposing or attempting a fix, especially under time pressure or when a fix looks obvious.
---

# Debugging

## The Rule

**No fix without a confirmed cause; no closed bug without a regression test.** Urgency changes neither — under "production is down" pressure, the most common failure is a correct fix with the bug path left permanently uncovered.

## Diagnose

**1. Reproduce first.** The exact trigger, reliably. Not reproducible → gather more data; don't guess.

**2. Read the whole error.** Full stack trace, line numbers, error codes. It often contains the answer.

**3. Confirm the code you're reading is the code that ran.** Stale bundle, cache, old deploy, wrong device or screen. When a shipped fix "still doesn't work," bisect delivery — did the fix reach the runtime? — before re-coding it.

**4. Check what changed.** `git log`/`diff`, dependencies, config, environment differences.

**5. Everything failing at once = environment.** Database container, Docker, a stopped service. Restore it and re-run before judging the code.

**6. Localize before theorizing.** On a multi-component path, instrument each boundary — log what enters and exits every layer — run once, and find WHERE it breaks before asking why. Rank the remaining hypotheses by likelihood; never promote a root cause from a single sample.

**7. Diff against a working example.** Find the nearest working equivalent in the codebase; list every difference; nothing "can't matter."

## Fix

**8. One variable per experiment.** The smallest change that tests the hypothesis. It failed → form a new hypothesis; never stack fix on fix.

**9. Fix the source, not the symptom.** A guard where the error *surfaces* hides the defect upstream. Trace the bad value to where it originates, fix there, and check the other callers of the thing you changed.

**10. Surface behavior decisions.** If the fix changes what a user experiences — invalid input now silently ignored instead of rejected — that is a product fork. Flag it; don't decide it alone under pressure.

**11. Prove the regression test.** Write the repro as a test, then prove the test: passes with the fix → revert the fix → it MUST fail → restore → passes. A regression test you never saw red proves nothing. In an emergency, fix-then-test-immediately is acceptable; closed-without-test is not.

**12. Three failed fixes = wrong frame.** Stop. Question the diagnosis or the architecture with your human partner. Do not attempt fix #4.

**13. Flake vs regression.** One test flips in an otherwise-green run: run it alone, re-run its group, try a clean tree — then name it flake or regression, with the reason.

Close with the causal chain: why it broke, why this fix addresses that cause, and what gate now proves it. Report via fable-reporting.

## Red Flags — you are rationalizing

| Thought | Reality |
|---|---|
| "Production is down — no time for a test" | The test is the proof it's fixed. Two minutes. |
| "It's probably X — just fix that" | "Probably" is a hypothesis. Confirm before changing code. |
| "One more fix attempt" (after 2+) | That's the wrong-frame signal. Stop and re-diagnose. |
| "The guard makes it safe" | The defect is still upstream, hitting every other caller. |
| "This behavior change is obviously right" | You just made a product decision alone. Flag it. |
| "I'll add the regression test later" | Later is never, and the bug path stays dark. |
