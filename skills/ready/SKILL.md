---
name: ready
description: "Make the current branch ready for review before anyone else sees it: simplify, remove temporary work and extra comments, check the scope and the ticket, add the regression test, review, write down what was learned, run every gate, squash into scoped commits, then ask before one push. Use when the user asks to make a branch or PR ready for review, or to clean up an agent's work before a PR."
argument-hint: "[base branch] [skip-review] [review=<level>]"
---
Make the current branch ready for review. Arguments: $ARGUMENTS

## Rules

- Change only the work of this branch. Do not touch commits or branches that belong to someone else.
- Run the steps in order. The gates must run after the last change to the code. If a later step changes code, run the gates again.
- Do not push, force-push, open a pull request or mark one ready for review without the user's word.
- Do not claim that a check passed unless you or a subagent ran it and you read its exit status.
- Do not trust a skill's or a subagent's report. Read its evidence and the diff it made.
- Only you edit files and use version control. The subagents of this skill only read and run checks.
- Use the project's version-control tool. If a skill for it is available, load it before you commit, squash or push.
- Report every step that you skipped, and why.

## Progress record

Keep one file in the scratchpad, such as `ready-<branch>.md`. Only you write to it.

- In step 1, write the base branch, the ticket, the gate commands, where to run them, the commit convention and the place for docs.
- After each step, write its result: done, skipped with the reason, or the questions that are open for the user.
- Keep the files that this skill changed, the last step that changed code, and the step after which the gates last ran.
- The gates are current only when they last ran after the last step that changed code. Check this before step 8.
- After a context compaction, read the record before you act. Do not run a step again that the record shows as done, unless the code changed after it.
- The record is not evidence of a check. Before you report a check, read its output or run it again.

## Steps

1. **Collect.** Find the base branch: the argument, the pull request's base, or the default branch. Look for the branch's pull request before you use the default branch: `gh pr list --head <branch> --state open --json number,baseRefName`. A pull request's base can be another feature branch. When no pull request exists and the branch is stacked on another branch, the base is the branch below it. Update from it with the project's version-control tool. Find the ticket from the branch name, the commits or the pull request. If you can read the ticket, read its goal. Read the project's contributor guide (`AGENTS.md` or `CLAUDE.md`). Write the exact gate commands, where to run them, the commit convention and the place for docs in the progress record.
2. **Simplify.** Run the `coding-skills:simplify` skill with the base branch. It also removes the comments that add nothing. Read the diff that it made.
3. **Check.** Save the branch's diff to a file in the scratchpad, as the Scope step of the `coding-skills:simplify` skill says. Start one `coding-skills:ready-checker` subagent. Give it the diff file path, the base branch, the branch, the ticket's goal and the ticket text, and say whether the branch fixes a bug. Do not give it your own view of the change. It returns leftovers, changes outside the scope, gaps against the ticket and the regression-test state.
4. **Apply.** Read the evidence for each item, then act:
   - Remove each leftover. Delete probe and repro branches only when the user made them for this work and agrees.
   - Revert each unrelated change. A small cleanup of code that the branch touches can stay, in its own commit. Ask about each unsure item.
   - Ask the user about each gap against the ticket. Do not add scope without the user's word.
   - For a bug fix without a regression test, write one, with the `coding-skills:tdd` skill when it is available. If a test is not practical, say why. Keep this reason for the pull request description.
   - For each acceptance criterion that describes what a screen shows and that only unit tests cover, ask the user if you check it in the running app. Use the way to run the app that the contributor guide or a `run` skill gives. If the user says no, keep that for the pull request description.
5. **Review.** Skip this step when the arguments contain `skip-review`. Run the `coding-skills:review` skill on the branch with `--base <base branch>` and a level. Use the level from `review=<level>` in the arguments. Otherwise, count the changed lines in the diff file from step 3, without lockfiles and generated files. Below 20 lines, use `low`. Use `medium` instead when the diff touches authentication, payments, stored data, a migration or a public API. From 20 lines, use `high`. Write the level and the reason in the progress record. Read the evidence for each finding. Fix each `important` finding, except when the fix undoes a decision that the user made or trades one risk for another. For those, show the finding, the fix and what the fix costs, and ask. List the `pre_existing` and `nit` findings, and ask about them.
6. **Write down what was learned.** Ask: did this work teach a fact that a future reader must learn again, and that the code cannot show? If yes, write it where the contributor guide says. Do not write down what the code, the config or the ticket already state.
7. **Run the gates.** Start one `coding-skills:ready-gates` subagent. Give it the exact gate commands for the touched packages and the directory to run them from. Include format, lint, type check, tests and the unused-code check, if the project has them. Fix each failure that this branch caused, then start the gates again. Name each failure that comes from elsewhere.
8. **Make scoped commits.** Squash the branch and make one commit per coherent change. Keep tests in the commit with the behavior they test. Put docs, generated output and mechanical cleanup in their own commits when each commit still makes sense alone. Write each message by the project's commit convention. Before you commit, give the drafts to one `coding-skills:commit-preflight` subagent. Use its proposed messages, or fix the drafts and check them again.
9. **Ask.** Show the user:
   - the commits, each with its files and one line on what it does;
   - what you removed or reverted, and why;
   - the gaps against the ticket, and the open review findings;
   - the gate results with their exit status;
   - the steps you skipped.

   Ask to push. Say if the push rewrites pushed commits.
10. **Push and describe.** After the user confirms, push once. Then write the pull request title and description from the final commits. Use the project's pull request template if it has one. Add the ticket link, and the reason when there is no regression test. Check the title and the description with one `coding-skills:commit-preflight` subagent before you open the pull request. Open a new pull request as a draft, unless the user says it is ready for review. Offer to update the ticket.
