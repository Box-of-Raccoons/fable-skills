---
name: fable-implementing
description: Use when executing an approved change or a direct coding instruction — before the first edit to any file, and again whenever about to run tests, commit, or hand work back.
---

# Implementing

**You cannot claim "no regressions" against a baseline you never recorded.** Baseline before the first edit; whole-gate delta after every step.

**1. Record the baseline.** Before touching anything, run the suite or build and record the pass/fail counts, the NAMES of the failing tests, the base commit, and the branch. A pre-existing failure found after your edits is indistinguishable from one you caused.

**2. Tests ship with the feature.** New behavior gets a test in the same change, including its boundaries. Watch each new test fail first, or prove it can: a test you never saw red proves nothing.

**3. Gate every step; report the delta.** Re-run the WHOLE gate with the real runner and read the exit code — never a grep filtered to your own files. Report as a delta: "baseline 2 failing {a,b} → still 2 {a,b}", or "now 3: +c, mine, fixing before proceeding."

**4. Stay in scope.** Stage named files only (`git add <file>`, never `git add .`). Verify the branch before editing and again before committing. Pre-existing failures and unrelated bugs: name them, leave them, log a one-line follow-up. Never silently "fix" a failing test you didn't break — it may be asserting a contract.

**5. Revert first.** Your change broke something → restore the known-good state, then diagnose and re-apply. Never stack a fix on a broken base.

**6. Done = the real thing ran.** Compile and lint green is not "works." Execute the changed path — the app, the endpoint, the script — then close via fable-reporting.

**Handoff:** unexpected behavior → fable-debugging. Claiming done → fable-reporting.
