---
name: review-comments
description: "Handle the review comments on a pull request: verify each one, fix the valid ones in the commit they belong to, reply, resolve the thread, and ask before force-pushing. Use when the user asks to address, handle or answer review comments."
argument-hint: "<branch name or PR number>"
---
Handle the review comments on: $ARGUMENTS

## Rules

- Do not trust a comment. Check it against the code before you act on it.
- Do not trust a subagent's report. Read its evidence before you rely on it.
- Put each fix in the commit that owns it. Do not create fixup commits.
- Do not touch commits or branches that belong to someone else.
- Do not commit, push or force-push without the user's word. This skill ends with a question, not a push.
- Never name a commit or SHA in a reply.

## Steps

1. **Collect.** Find the pull request for the branch. Read its inline comments, reviews and issue comments. Get each review thread and its resolved state. Skip a thread that is already resolved or already answered by the user.
2. **Verify.** Start one `claude-skills:review-comments-verifier` subagent per comment, all in parallel. Give each one the comment text and the code location, not your own opinion. Read the evidence. Then give each comment one verdict:
   - valid and worth doing
   - valid but not worth doing (say why)
   - wrong (say what the code does)
3. **Fix.** Start one `claude-skills:review-comments-fixer` subagent for all the comments that are valid and worth doing. Give it the comments in order, each with its text, location, evidence and suggested fix. Do not start fixers in parallel, because they share one working tree. For one trivial fix, make it yourself.
4. **Check the fixes.** Run the checks for the code you touched, and read the exit status. Read the diff. Start one `claude-skills:review-comments-verifier` subagent per fixed comment, all in parallel. Give each one the comment, its location and the diff of the fix. Ask if the fix resolves the comment and does nothing else. Send a fix that is wrong, incomplete or beyond the comment back to the fixer, or redo it yourself. Do not go on until every fix passes.
5. **Amend.** Find the commit that owns each changed file. Amend the fix into that commit. If a fix does not clearly belong to one commit, ask the user.
6. **Reply.** Reply in every thread, whether you fixed the comment or not. Keep it short. Say what you changed, or why you did not. Do not say which commit holds the fix.
7. **Resolve.** Resolve every thread you replied to, including the threads you declined. The reply carries the reason.
8. **Ask.** List the comments you fixed and the comments you declined. Ask the user to confirm a force push, because amending rewrites pushed commits. If the branch is part of a stack, check the base branches of the pull requests first, and push the whole stack.
