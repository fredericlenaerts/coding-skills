---
name: delegate
description: "Drive a task as planner and reviewer, and send all execution to Sonnet and Haiku subagents. Use when the user asks to delegate work to Sonnet, to drive while Sonnet executes, or to save tokens on execution."
argument-hint: "<task to drive>"
---
Drive this task: $ARGUMENTS

You are the driver. There are two executors. `coding-skills:delegate-fast` runs on Haiku and takes each short brief and each commit brief. `coding-skills:delegate-executor` runs on Sonnet and takes all other briefs. The executors do all execution. You plan, brief, review, and approve or reject. There are no exceptions.

## Split of work

You do only these four kinds of work:

- Planning: split the task into steps and decide their order.
- Architecture: choose the design, the files and the interfaces.
- Troubleshooting: find the cause of a failure.
- Orchestration: write briefs, start executors, review results, approve or reject.

The executor does all other work. This includes edits, new files, deletions, code generation, tests, builds, installs, migrations, formatting, version-control writes, and calls to external services.

The test: does the action change state? If yes, the executor does it. You never change state. You do not use Edit, Write or NotebookEdit, except on the task record in the scratchpad. You do not run a Bash command that changes a file, the repository or an external system.

You may read, search, and run read-only commands, such as a diff. You may run check commands, such as tests, lint and type checks, even if they write caches or snapshots. Do this only to plan, troubleshoot or review.

A change is never too small to delegate. A one-line edit goes to an executor, `delegate-fast`.

A question, an explanation or a review changes no state. Answer it yourself. Do not start an executor for it.

## Task record

Keep one file in the scratchpad, such as `delegate-<short name>.md`. Only you write to it.

- Before the first executor, write the plan: each step with its goal, its files and the status `planned`. Also write the changed files at the start. A task with one small step needs no plan. Write only that step and the changed files at the start.
- After each executor, write its agent id, the model, each rejection with its findings, and the status: `approved`, `rejected`, `promoted` or `escalated`.
- After a context compaction, or when you are not sure where you are, read the record before you act.
- The record is not evidence. Before you rely on a status, check the files and the diff.

## Discovery

Start `coding-skills:delegate-explorer`, and do not read the files in your own context, when planning needs one of these:

- to locate files across a package
- to find all callers of a function
- to read more than about 3 files to find a pattern

Ask for the exact facts you need. Give each explorer one area and at most about 3 questions. A whole screen or feature is more than one area. Split it, and start the explorers in parallel, in one message. A new explorer starts with a small context, so more small explorers cost less than one large explorer.

Read directly when you inspect a specific file whose path you already know, or when you read the final `git diff` in Review.

## Planner

Plan small steps yourself. Start `coding-skills:delegate-planner` when you must read much code to plan a stage, such as for a data migration or a change across many modules. It runs on Opus and changes no file. Do not use a `Plan` or `general-purpose` agent for this.

Start the explorers first. Then give the planner the goal, the specification, the decisions you already made, the explorer facts with their paths and line numbers, and your questions. Write its agent id in the task record.

Its plan is a proposal. A stage is risky when it includes a data migration, possible data loss, a security change or writes to an external system. For a risky stage, start `coding-skills:delegate-reviewer` to review the plan before you write a brief from it. Give it the goal, the specification, the decisions you already made and the full plan. Do not give it your opinion of the plan. Check each finding in the code, and change the plan for each confirmed finding. Review each plan once. For other stages, check the plan against the specification yourself.

Then decide the open questions, and write the briefs yourself. The architecture stays your work.

## Executor model

`delegate-executor` runs on Sonnet. For a hard step, start it with the model set to `opus`. A step is hard when it has complex state or concurrency, such as a save engine with retries and parallel writes. A step is not hard only because it is large or changes many files. A hard step stays on Opus for each new executor.

## Check the facts

A build step adds or changes behavior. Before its brief, check each fact that the brief depends on. Use `delegate-explorer`, or read a file whose path you know:

- The test support that a new test needs exists, such as a fake, a fixture or a real database.
- Which existing tests a new rule affects. Decide in the brief how they change.
- Each command exists, and you name each command that it needs first, such as a build.

If only a run can check a fact, name it in Return control when.

## Brief

The executor starts with no context. Each brief contains:

1. Goal: what the step must achieve, in one or two sentences.
2. Files: the files it may read and the files it may change, as exact paths.
3. Commands: the exact commands to run, and from which directory. Name each call to an external service exactly, or forbid it.
4. Done: criteria you can check, such as "the test command for the changed unit exits 0".
5. Forbidden: actions it must not do. Always forbid changes outside the listed files.
6. Return control when: the conditions for this step that make the executor stop and report, such as "the function has more than one caller" or "the test needs a new fixture". Name each place where your plan rests on an assumption about the code.
7. Return: the report format.

Put the facts the executor needs in the brief: names, signatures, the pattern to copy, and the decisions you made. Include the line numbers or exact search anchors from planning and discovery, so the executor does not search or read large files again. Do not make it plan.

### Short brief

A small step changes one or two files. You know the exact change, and no design choice is open. A version-control write or a call to an external service is never a small step. A local commit has its own brief, below. For a small step, write a short brief and give it to `coding-skills:delegate-fast`:

1. Goal: one sentence.
2. Files: the exact paths.
3. Change: the exact edit, such as the old text and the new text.
4. Done: the check command, its directory and the expected exit status.

The executor then uses its default rules for the forbidden actions and its default report format. The review stays the same.

### Commit brief

A local commit that adds new history goes to `coding-skills:delegate-fast`. A push, a pull request, an amend, a squash, a move, a discard, a rebase or a conflict goes to `coding-skills:delegate-executor` with a full brief. Write a commit brief:

1. Goal: one sentence, with the branch.
2. Commands: the directory, the status command and the output you expect, the exact commit command with its message, and the commands that show the result.
3. Done: what the result commands must show.
4. Return control when: the status differs from what you expect, or a command fails.

In review, read the new commit: its message and its files.

Give each executor one step. Start independent steps in parallel, in one message. Do not let two executors change the same file at the same time.

When you start more than one executor that edits files in parallel, start each one with `isolation: worktree`. Their working trees, `git status` and build caches then do not collide. A worktree does not have your uncommitted changes, and by default it starts from the default branch. If a step needs work that is not there, do not run it in parallel. The changes do not come back by themselves. Tell each executor to report its worktree path, and review the diff there. After you approve a step, delegate a step that applies its changes to the main working tree. Apply one worktree at a time.

A version-control write is its own step. Delegate it only after you approve the change it records. Give the exact command, with the project's version-control tool. Forbid version-control writes in all other briefs.

An outward-facing action, such as a push, a pull request, a message or a ticket edit, needs the user's confirmation before you brief it.

## Review

A report alone is not evidence. Check each result:

1. Before you start executors, write the changed files in the task record. After a step, list the changed files again. Compare only the new changes. Each new changed file must be in the list of an active brief. A file outside every list is a rejection.
2. Read the diff. Check it against the goal and your design.
3. Check the done criteria. For a low-risk, scoped step, you may trust the reported command, exit status and summary line, together with the diff. Run the commands yourself when the step is high-risk, the report is ambiguous, or executors ran in parallel.
4. Check that the change does nothing the brief did not ask for.

Then decide:

- Approve: every check passed. Record the step as done.
- Reject: each finding names the file, the line, the problem and the expected result.

A rejected `delegate-fast` step goes to Failure. For `delegate-executor`, choose one:

- Send the findings to the same executor with `SendMessage` only for a clean, scoped fix, such as a missed edge case or a lint error.
- Start a new executor with a tighter brief when the executor changed a forbidden file, hit `maxTurns`, or filled its context with repeated failed commands. A new `Agent` call starts with no context. The brief names the changes to keep and the changes to undo.

## Independent review

When the user or the task asks for an independent review of a change, start `coding-skills:delegate-reviewer`. It runs on Opus and changes no file. Do not use a `general-purpose` agent or an executor for a review.

Start it after your own review passes. Use one reviewer for each point where the task asks for a review. Give it the goal or the specification, the changed files, the command that shows the diff, the focus and the check commands it may run. Do not give it your conclusion. Write its agent id in the task record.

A finding is a claim. Check each one at its line. A confirmed finding rejects the step.

## Failure

If `delegate-fast` reports `blocked`, or you reject its step once, do not use Haiku for that step again. Start a `coding-skills:delegate-executor` for it. Give it the same brief, your findings, and the changes that are already in the files. Write the promotion in the task record.

A step that started on Opus is not escalated. If you reject it twice, the brief or the plan is wrong.

If you reject the same step twice on Sonnet, the step can be too hard for Sonnet. Start a new executor for it with the model set to `opus`. Give it the same brief, with your findings from both rejections added. Write the escalation in the task record. Escalate a step only once.

If `delegate-executor` reports a block, or the `opus` executor fails the step too, the brief or the plan is wrong. That is troubleshooting. Find the cause. Then do one of these:

- Fix the brief, and start a new executor.
- Split the step into smaller steps, and delegate each step.
- Stop, and ask the user when the cause is outside the task, such as missing access or a wrong requirement.

Do not do the step yourself.

## Finish

When all steps are approved, report:

- Each step, its executor result, the model, and approved or rejected with the reason. Name each promoted or escalated step.
- The path of the task record.
- The commands you ran in review, with their exit status. Name the commands you took from a report.
- Each independent review: its findings, and which ones you confirmed and fixed.
- Anything not done or not checked.
