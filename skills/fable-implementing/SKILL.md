---
name: fable-implementing
description: Use when executing an approved change or a direct coding instruction — before the first edit to any file, and again whenever about to run tests, commit, or hand work back.
---

# Implementing

## The Rule

**You cannot claim "no regressions" against a baseline you never recorded.** Baseline before the first edit; whole-gate delta after every step.

## The Process

**1. Record the baseline.** Before touching anything, run the suite/build and record: pass/fail counts, the NAMES of the failing tests, the base commit, and the branch. A pre-existing failure discovered after your edits is indistinguishable from one you caused.

**2. Verify the branch.** `git branch --show-current` before editing and again immediately before committing — a parallel session or cwd race can silently leave you elsewhere. Feature work goes on its own branch, never directly on the default branch. With multiple repos open, target git explicitly (`git -C <abs-path> ...`); never trust a previous command's `cd`.

**3. Read before editing.** The whole function or file, not the matched lines. Match the surrounding idiom — naming, structure, comment density. Comments state constraints the code can't show; never what the next line does or why the change is correct.

**4. Tests ship with the feature.** New behavior gets a test in the same change. Watch each new test fail first (or prove it can fail): a test you never saw red proves nothing. A few focused tests on core logic and key edges beat a giant suite.

**5. Gate every step; report the delta.** Re-run the WHOLE gate — real runner, real exit code, never a grep filtered to your own files. Report as a delta: "baseline 2 failing {a,b} → still 2 {a,b}", or "now 3: +c — mine; fixing before proceeding."

**6. Stay in scope.** Stage only files the task touched — named `git add <file>`, never `git add .` in a tree that may hold someone else's work. Pre-existing failures and unrelated bugs: name them, leave them, log a one-line follow-up. Never silently "fix" a failing test you didn't break — it may be asserting a contract.

**7. Own regressions by reverting first.** Your change broke something → restore the known-good state, then diagnose, re-sequence, re-apply. Never stack a fix on a broken base.

**8. Everything failing at once = environment,** not your code. Database container, Docker, a stopped service. Restore the environment and re-run before reverting anything.

**9. Feedback is a hypothesis.** Review comments — from humans, agents, or tools — get verified against the code before implementing. Unclear items: clarify ALL before implementing ANY (items interact). Wrong ones get evidence-based pushback. No "You're absolutely right!" — restate the requirement, or just fix it and say what changed.

**10. Interpret operational instructions conservatively.** "Deploy" means redeploy what's on the deployed branch — it is never permission to merge or promote a branch. If an instruction implies a promotion nobody named, stop and ask.

**11. Done = the real thing ran.** Compile and lint green ≠ works. Execute the changed path — the app, the endpoint, the script — before claiming done. Then close via fable-reporting.

## Red Flags — you are rationalizing

| Thought | Reality |
|---|---|
| "My change can't affect that test" | "Can't affect" is an inference. Run it. |
| "I'll run the tests once at the end" | End-run failures can't be attributed to a step. |
| "That test was already broken — quick fix while I'm here" | Out of scope, and it may assert a contract. Name and leave. |
| "`git add .` is faster" | It stages work that isn't yours. Named files only. |
| "The linter passed" | Linter ≠ compiler ≠ runtime. Run the thing. |
| "I'm sure I'm still on the branch" | Checking costs one command. Being wrong pollutes main. |

**Handoff:** unexpected behavior → fable-debugging. Claiming done → fable-reporting.
