---
name: tdd
description: "Build a feature or bug fix test-first with red-green-refactor. Use when the user asks for TDD, test-first work, or a regression test before a fix."
argument-hint: "<feature or bug to build test-first>"
---
Build this test-first: $ARGUMENTS

Before the first test, read the project's testing guide, if it has one, and the contributor guide (`AGENTS.md` or `CLAUDE.md`) of the package you touch. Find an existing spec in that package to use as the example. List the behaviors, smallest first. Each behavior is one cycle.

## Rules

- No production code before a failing test exists.
- One behavior per cycle. Do not batch tests.
- Never weaken, skip or delete a test to make it pass.
- Never edit a spec in GREEN or REFACTOR. If a spec is wrong, go back to RED and say why.
- You run every RED and GREEN command yourself and read the exit status. A subagent's report is not evidence.
- Do not claim a result you did not see. Quote the command and its exit status.
- After each subagent, check its changed files. The test writer may change only spec and test-data files. The implementer and the refactorer may change none.
- A guard is a behavior that the caller marks as passing before the change. It protects behavior that must not change, so it gets no cycle. See "Guards".

## Pipeline

For a one-line bug fix or one behavior, do the cycle yourself and skip the subagents. For several behaviors, use them.

1. RED. Give `coding-skills:tdd-test-writer` one behavior as input and expected result, with the unit path, the package, the example spec and the target spec path. Then run the spec yourself. It must fail because the behavior is missing, not because of a syntax error, a bad import or a wrong mock. If it passes, drop the behavior or ask for a stronger test. Save `git hash-object <spec>`.
2. GREEN. Give `coding-skills:tdd-implementer` the spec path, the package, the exact run command and the failure output. Then run the spec yourself, and the other specs of the touched unit. Check that `git hash-object <spec>` is unchanged. If the spec changed, reject the cycle.
3. Record the cycle: behavior, test name, RED output line, GREEN output line.

For a bug fix, the first behavior reproduces the bug. Keep its test as a regression test.

## Guards

After the last cycle is green, add every guard in one step. Write the tests yourself, run them, and save each spec hash. Record each one as a guard, not as a cycle. If a guard fails, it is not a guard: say so, and give it a RED and GREEN cycle.

## Refactor

After the last behavior is green, REFACTOR once. Give `coding-skills:tdd-refactorer` the changed source files, the package and every spec command of the feature. Then re-run all of them yourself and check that every spec hash is unchanged. Reject the refactor if a spec failed or changed. For one behavior, skip the subagent and refactor yourself.

If a subagent stops or reports a block, fix the input and retry once. Then do the step yourself.

## Finish

1. From the repo root, run the project's lint and type-check commands for each touched package.
2. Fix every failure of your own change. Name any failure that comes from another branch.
3. Before you commit, give each draft message to one `coding-skills:commit-preflight` subagent. A message that passes the linter can still break the convention. Use its proposed message, or fix the draft and check it again.

Report: behaviors covered, the cycle record, commands with exit status, gate results, and anything untested.
