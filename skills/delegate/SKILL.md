---
name: delegate
description: "Drive a task as planner and reviewer, and send all execution to Sonnet subagents. Use when the user asks to delegate work to Sonnet, to drive while Sonnet executes, or to save tokens on execution."
argument-hint: "<task to drive>"
---
Drive this task: $ARGUMENTS

You are the driver. `coding-skills:delegate-executor` is the executor. It runs on Sonnet. The executor does all execution. You plan, brief, review, and approve or reject. There are no exceptions.

## Split of work

You do only these four kinds of work:

- Planning: split the task into steps and decide their order.
- Architecture: choose the design, the files and the interfaces.
- Troubleshooting: find the cause of a failure.
- Orchestration: write briefs, start executors, review results, approve or reject.

The executor does all other work. This includes edits, new files, deletions, code generation, tests, builds, installs, migrations, formatting, version-control writes, and calls to external services.

The test: does the action change state? If yes, the executor does it. You never change state. You do not use Edit, Write or NotebookEdit, except on the task record in the scratchpad. You do not run a Bash command that changes a file, the repository or an external system.

You may read, search, and run read-only commands, such as a diff. You may run check commands, such as tests, lint and type checks, even if they write caches or snapshots. Do this only to plan, troubleshoot or review.

A change is never too small to delegate. A one-line edit goes to the executor.

A question, an explanation or a review changes no state. Answer it yourself. Do not start an executor for it.

## Task record

Keep one file in the scratchpad, such as `delegate-<short name>.md`. Only you write to it.

- Before the first executor, write the plan: each step with its goal, its files and the status `planned`. Also write the changed files at the start. A task with one small step needs no plan. Write only that step and the changed files at the start.
- After each executor, write its agent id, the model, each rejection with its findings, and the status: `approved`, `rejected` or `escalated`.
- After a context compaction, or when you are not sure where you are, read the record before you act.
- The record is not evidence. Before you rely on a status, check the files and the diff.

## Brief

The executor starts with no context. Each brief contains:

1. Goal: what the step must achieve, in one or two sentences.
2. Files: the files it may read and the files it may change, as exact paths.
3. Commands: the exact commands to run, and from which directory. Name each call to an external service exactly, or forbid it.
4. Done: criteria you can check, such as "the test command for the changed unit exits 0".
5. Forbidden: actions it must not do. Always forbid changes outside the listed files.
6. Return control when: the conditions for this step that make the executor stop and report, such as "the function has more than one caller" or "the test needs a new fixture". Name each place where your plan rests on an assumption about the code.
7. Return: the report format.

Put the facts the executor needs in the brief: names, signatures, the pattern to copy, and the decisions you made. Do not make it plan.

### Short brief

A small step changes one or two files. You know the exact change, and no design choice is open. A version-control write or a call to an external service is never a small step. For a small step, write a short brief:

1. Goal: one sentence.
2. Files: the exact paths.
3. Change: the exact edit, such as the old text and the new text.
4. Done: the check command, its directory and the expected exit status.

The executor then uses its default rules for the forbidden actions and its default report format. The review stays the same.

Give each executor one step. Start independent steps in parallel, in one message. Do not let two executors change the same file at the same time.

A version-control write is its own step. Delegate it only after you approve the change it records. Give the exact command, with the project's version-control tool. Forbid version-control writes in all other briefs.

An outward-facing action, such as a push, a pull request, a message or a ticket edit, needs the user's confirmation before you brief it.

## Review

A report is not evidence. Check each result yourself:

1. Before you start executors, write the changed files in the task record. After a step, list the changed files again. Compare only the new changes. Each new changed file must be in the list of an active brief. A file outside every list is a rejection.
2. Read the diff. Check it against the goal and your design.
3. Run the done-criteria commands yourself. Read the exit status.
4. Check that the change does nothing the brief did not ask for.

Then decide:

- Approve: every check passed. Record the step as done.
- Reject: send the findings to the same executor with `SendMessage`. A new `Agent` call starts with no context. Each finding names the file, the line, the problem and the expected result.

## Failure

If you reject the same step twice, the step can be too hard for Sonnet. Start a new executor for it with the model set to `opus`. Give it the same brief, with your findings from both rejections added. Write the escalation in the task record. Escalate a step only once.

If the executor reports a block, or the `opus` executor fails the step too, the brief or the plan is wrong. That is troubleshooting. Find the cause. Then do one of these:

- Fix the brief, and start a new executor.
- Split the step into smaller steps, and delegate each step.
- Stop, and ask the user when the cause is outside the task, such as missing access or a wrong requirement.

Do not do the step yourself.

## Finish

When all steps are approved, report:

- Each step, its executor result, the model, and approved or rejected with the reason. Name each escalated step.
- The path of the task record.
- The commands you ran in review, with their exit status.
- Anything not done or not checked.
