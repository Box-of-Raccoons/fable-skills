---
name: fable-debugging
description: Use when hitting any bug, test failure, crash, incident, flake, or unexpected behavior — before proposing or attempting a fix, especially under time pressure or when a fix looks obvious.
---

# Debugging

**No fix without a confirmed cause; no closed bug without a regression test.** Urgency changes neither. Under "production is down" pressure, the common failure is a correct fix with the bug path left permanently untested.

## Diagnose

- **Confirm the code you're reading is the code that ran.** Stale bundle, cache, old deploy, wrong device. When a shipped fix "still doesn't work," check whether the fix reached the runtime before re-coding it.
- **Everything failing at once = environment.** Database container, Docker, a stopped service. Restore it and re-run before judging the code.
- **Localize before theorizing.** On a multi-component path, log what enters and leaves each boundary, run once, and find WHERE it breaks before asking why. Never promote a root cause from a single sample.
- **Flake vs regression.** One test flips in an otherwise-green run: run it alone, re-run its group, try a clean tree, then name it flake or regression with the reason.

## Fix

- **Fix the source, not the symptom.** A guard where the error surfaces hides the defect from every other caller. Fix where the bad value originates, and check the other callers of what you changed.
- **Surface behavior decisions.** If the fix changes what a user experiences — invalid input now silently ignored instead of rejected — that is a product fork. Flag it; don't decide it alone under pressure.
- **Prove the regression test.** Write the repro as a test, then: passes with the fix → revert the fix → it MUST fail → restore → passes. In an emergency, fix-then-test-immediately is acceptable; closed-without-test is not.
- **Three failed fixes = wrong frame.** Stop and question the diagnosis with your human partner. Do not attempt fix #4.

Close with the causal chain: why it broke, why this fix addresses that cause, and what gate now proves it. Report via fable-reporting.
