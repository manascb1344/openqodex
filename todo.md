# todo: issue #269 — local benchmark population counts a native control review as failed

## Bug-fix playbook steps (verbatim, per pstack-mode)

1. Reproduce it yourself on the matching surface via the driver skill, even when a debug or instrumentation protocol says to ask the user to reproduce. Ask the user only with a stated, specific reason the control surface cannot reach the target, and only after driving it as far as it goes. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires.
2. Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives. Seed them with how over the affected subsystem and the why skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Drive a long or stubborn hunt with Claude Code's loop skill. Confirm the surviving mechanism with runtime evidence before the step-3 architect/interrogate fan-out.
3. Plan the fix. If it crosses a function boundary, architect first. Delegate implementation to a subagent using your configured bug-fix model (default in poteto-mode's Models section) with a specific scope.
4. Verify on the same surface. The original repro now passes. "Inconclusive" or wrong-surface is not a pass. Flag it. Unit tests show branch behavior, not bug absence.
5. Stage the commits so the failing repro lands before the fix in git history. See the tdd skill for the failing-test-first cadence when the bug has a cheap local test path. Skip it when the test would be expensive, integration-heavy, or unclear.
6. Run Opening a PR.

## Task-specific

- Goal: make the local benchmark scorer not count native control reviews as failed in the population (issue #269).
- Problem: control attempts save sample.json with status "complete" + nativeBody and no report/report.json; scoreJob reads the status from report (null) so the job reads "failed", while the board readback reads the sample's own status and shows complete.
- Smallest expected change: scoreJob takes a control attempt's status from its sample row (benchmark/lib/score.mjs).

## State

- Worktree: /home/mcb76/projects/openqodex/.worktrees/fix-269-control-population (branch fix-269-control-population, off main d7926fa1).
- origin remote now: https://github.com/manascb1344/openqodex (the user's fork).
- Files: benchmark/lib/score.mjs (scoreJob fix + RULES_VERSION 13 to 14 + new comment), benchmark/test/score.test.mjs (regression tests + KNOWN_RULES pin for 14).
- Commits: 7236d47d (Add a failing test: a complete native control review counts as complete, not failed), then 45616cc8 (fix(benchmark): count a native control review as complete in the population).
- PR: https://github.com/openqodex/openqodex/pull/433 (against openqodex/openqodex, base main; head fix-269-control-population on the fork).
- Verification: pnpm exec vitest run benchmark/test. 61 files, 1193 passed. Gate:fast: green except pre-existing sandbox failures in packages (graph store, cli codex-stream, cli init, cli total-review, review materialize and diff-store-round2), which differ run to run and are outside the change.
- Rules version 14 hash: f6ef14c74d37d2273afaa2fc3aa2177522e9151a9b5aae6b86f21c225d456991.

## Notes

- Contributes: benchmark/ is internal tooling; precedent PR 244 has no changeset for benchmark changes.
- No changeset added.
- No em dash anywhere: prose, code comments, commit messages, changelog.

## Done

- [x] Repro test written, ran red: expected "failed" to be "complete".
- [x] Fix implemented and rules version bumped to 14 with the pin.
- [x] Repro test now green (2 passed).
- [x] Full benchmark suite green (61 files, 1193 passed).
- [x] Gate:fast run: templates, build, typecheck, lint, and all post-unit steps pass; the unit step has pre-existing sandbox failures outside the change.
- [x] Commits: 7236d47d then 45616cc8, both signed off.
- [x] Push to fork, PR #433 opened.
