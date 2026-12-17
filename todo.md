# todo: issue #267 — benchmark score records F1 1.0 for a run with nothing to score

## Bug-fix playbook steps (verbatim, per pstack-mode)

1. Reproduce it yourself on the matching surface via the driver skill, even when a debug or instrumentation protocol says to ask the user to reproduce. Ask the user only with a stated, specific reason the control surface cannot reach the target, and only after driving it as far as it goes. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires.
2. Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives. Seed them with how over the affected subsystem and the why skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Drive a long or stubborn hunt with Claude Code's loop skill. Confirm the surviving mechanism with runtime evidence before the step-3 architect/interrogate fan-out.
3. Plan the fix. If it crosses a function boundary, architect first. Delegate implementation to a subagent using your configured bug-fix model (default in poteto-mode's Models section) with a specific scope.
4. Verify on the same surface. The original repro now passes. "Inconclusive" or wrong-surface is not a pass. Flag it. Unit tests show branch behavior, not bug absence.
5. Stage the commits so the failing repro lands before the fix in git history. See the ttd skill for the failing-test-first cadence when the bug has a cheap local test path. Skip it when the test would be expensive, integration-heavy, or unclear.
6. Run Opening a PR.

## Task-specific

- Goal: make the local benchmark scorer not record f1 1 for a run that scores nothing.
- Problem: benchmark/lib/score.mjs:80 value() returns 1 when a ratio is 0 of 0, so precision and recall of 0 of 0 feed f1 1 at summarizeJobs (line 1106); benchmark/lib/index.mjs:189 copies it into the index entry.
- Smallest expected change: summarizeJobs records f1 null when precision or recall has a zero denominator (benchmark/lib/score.mjs:1107).

## State

- Worktree: /home/mcb76/projects/openqodex/.worktrees/fix-267-f1-null (branch fix-267-f1-null, off main d7926fa1).
- origin remote: https://github.com/manascb1344/openqodex.
- Files: benchmark/lib/score.mjs (f1 null + RULES_VERSION 13 to 14 + comment), benchmark/score.mjs:440 (renderV3 renders null f1 as n/a), benchmark/test/score.test.mjs (regression test + KNOWN_RULES pin 14). The four affected entries in benchmark/index/runs keep their recorded f1 1: a published entry's numbers never change (index.test.mjs: the committed accepted pointer test says so).
- Commits: c0fdc2fc (Add a failing test: a run that scores nothing has no f1), then the fix commit 37c8d0f3.
- PR: https://github.com/openqodex/openqodex/pull/435 (against openqodex/openqodex, base main, head fix-267-f1-null on the fork).
- Rules version 14 hash: f2644a3b484fc7e96ffea723de597b40acd59b5d0f6e52b84db2bc6cea4b28b8.
- Verification: pnpm exec vitest run benchmark/test.

## Notes

- The f1 consumers: benchmark/score.mjs:440 renderV3 (now null-safe), benchmark/lib/index.mjs:189 (copies null), benchmark/lib/scan-score.mjs:307 (separate scanner F1, not changed).
- No changeset: benchmark/ is internal tooling, precedent PR 244.
- No em dash anywhere: prose, code comments, commit messages, changelog.

## Done

- [x] Repro test written, ran red (f1 was 1).
- [x] Fix: f1 null when precision or recall has a zero denominator.
- [x] Rules version 14 + KNOWN_RULES pin.
- [x] renderV3 null-safe for the null f1.
- [x] The four affected entries left as recorded (repo rule: published entries never change).
- [x] Repro test green (1 passed).
- [x] Full benchmark suite green (61 files, 1192 passed).
- [x] Gate:fast run: templates, build, typecheck, lint, post-steps pass; unit step has 4 pre-existing environment-dependent failures in packages (graph store, cli codex-stream, review materialize, review diff-store-round2), which differ run to run and are outside the change.
- [x] Commits + sign-off: c0fdc2fc then 37c8d0f3.
- [x] Push to fork, PR #435 opened.
