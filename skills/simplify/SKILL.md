---
name: simplify
description: "Clean up the code that the current branch changes: find reuse, needless complexity, wasted work, fixes at the wrong depth and comments that add nothing, then apply the fixes. Use when the user asks to simplify or clean up a branch. It does not look for bugs."
argument-hint: "[base branch]"
---
Simplify the changes on the current branch. Arguments: $ARGUMENTS

## Rules

- Improve the quality of the changed code. Do not look for bugs. That is the job of a review.
- Keep the fixes close to the diff. A fix may change a file outside the diff, such as a shared helper, when the fix needs it. Skip a fix that needs changes well outside the diff.
- Do not change the intended behavior.
- Only you edit files. The finders only read.
- Do not commit, push or use other version-control writes.
- Do not trust a finder's report. Read its evidence before you apply a fix.

## Steps

1. **Scope.** Find the base branch: the argument, the pull request's base, or the default branch, as the remote has it, such as `origin/main`. Look for the branch's pull request before you use the default branch: `gh pr list --head <branch> --state open --json number,baseRefName`. A pull request's base can be another feature branch. When no pull request exists and the branch is stacked on another branch, the base is the branch below it. Use the project's version-control tool. If a skill for it is available, load it first. Save the branch's committed changes since the base to a file in the scratchpad: `git diff <base>...<branch>`. Add the uncommitted changes that belong to the branch, and each new untracked file that belongs to the work. Do not diff against `HEAD`. In a workspace that applies several branches at once, such as GitButler, `HEAD` holds the work of each applied branch, and the uncommitted changes can belong to different branches. Ask the tool which uncommitted changes belong to the branch. List the changed files.
2. **Find.** Count the changed lines of production code in the diff file, without tests, lockfiles and generated files. Below 30 lines, start one `coding-skills:simplify-finder` subagent with all five angles. Otherwise, start five in one message, one per angle below. Give each one the diff file path, the list of changed files, and its angle or angles with their text.
3. **Merge.** Merge findings that name the same line or the same mechanism. Read the evidence for each finding.
4. **Apply.** Fix each remaining finding. Skip a finding when the fix changes the intended behavior, needs changes well outside the diff, or the finding is wrong. Note each skip with its reason.
5. **Check.** Run the type check and the tests for the files you changed, from where the contributor guide says. Read the exit status. Revert a fix that breaks a check, and report it.
6. **Report.** List the fixes, and name each file outside the diff that a fix changed. List the skips with their reasons. If there are no findings, say that the code was already clean.

## Angles

**Reuse.** New code that rewrites something the codebase already has. Search the shared modules and the files near the change. Name the existing helper to call instead.

**Simplification.** Complexity that the diff adds: state that can be derived, near copies of the same code, deep nesting, dead code. Name the simpler form that does the same job.

**Efficiency.** Work that the diff wastes: repeated computation or I/O, independent operations that run one after the other, blocking work at startup or on a hot path, and a long-lived closure that keeps a large scope in memory. Name the cheaper form.

**Depth.** A change that patches a symptom instead of the cause. A special case added to shared code is a sign that the fix is at the wrong level. Name the general change, and say if it needs files outside the diff.

**Comments.** In the lines that the diff adds or changes: a comment that repeats the code, narrates the change, addresses the reviewer or names a ticket. Keep a comment that says why, or states a fact that the code cannot show. Name each comment to remove or shorten.
