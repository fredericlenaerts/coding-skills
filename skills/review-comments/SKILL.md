---
name: review-comments
description: "Handle the review comments on a pull request: verify each one, fix the valid ones in the commit they belong to, ask before force-pushing, then reply and resolve the threads. Use when the user asks to address, handle or answer review comments."
argument-hint: "<branch name or PR number>"
---
Handle the review comments on: $ARGUMENTS

## Rules

- Do not trust a comment. Check it against the code before you act on it.
- Do not trust a subagent's report. Read its evidence before you rely on it.
- Put each fix in the commit that owns it. Do not create fixup commits.
- Do not touch commits or branches that belong to someone else.
- Do not commit, push or force-push without the user's word.
- Do not reply or resolve before the push. A reply must describe code that the pull request contains.
- Never name a commit or SHA in a reply.
- Use the project's version-control tool. If a skill for it is available, load it before you amend or push.

## Steps

1. **Collect.** Find the pull request for the branch. Read its review threads, the bodies of its reviews and its issue comments. Get each thread's resolved state. Skip a thread that is already resolved or already answered by the user. A point in a review body or an issue comment has no thread. Handle it like a thread comment, but answer it in step 7.
2. **Verify.** Start one `claude-skills:review-comments-verifier` subagent per comment, all in parallel. Give each one the comment text, the code location, the base branch of the pull request and the ticket's goal, not your own opinion. Do not ask a verifier for a long run, such as timing slow code on a large input. Read the evidence. Then give each comment one verdict:
   - valid and worth doing
   - valid, but not for this PR (say why, and propose a follow-up ticket)
   - valid but not worth doing (say why)
   - wrong (say what the code does)

   Judge the scope. A problem that this pull request caused, or that its ticket asks to fix, is in scope. An old problem is worth doing here only when the fix is small and has little impact. Otherwise it is "valid, but not for this PR". Judge what the change does in practice, not only whether the comment is true.
3. **Fix.** For one or two small fixes, make them yourself. For three or more, start one `claude-skills:review-comments-fixer` subagent for all of them. Give it the comments in order, each with its text, location, evidence and suggested fix. Do not start fixers in parallel, because they share one working tree. If the fixer stops without a report, read the diff yourself.
4. **Check the fixes.** Run the checks for the code you touched, and read the exit status. Read the diff. Start one `claude-skills:review-comments-verifier` subagent per fixed comment, all in parallel. Give each one the comment, its location and the diff of the fix. Ask if the fix resolves the comment and does nothing else. Send a fix that is wrong, incomplete or beyond the comment back to the fixer, or redo it yourself. Do not go on until every fix passes. You may skip the verifier for a rename, a move or a change to a code comment. Say so in step 6.
5. **Amend.** Find the commit that owns each changed file. Amend the fix into that commit. If a fix does not clearly belong to one commit, ask the user.
6. **Ask.** Show the user:
   - the comments you fixed, and the comments you declined with the reason;
   - the draft reply for each thread, and the draft answer to the review-body points;
   - any fix check you skipped.

   Ask the user to confirm a force push, because amending rewrites pushed commits. If the branch is part of a stack, check the base branches of the pull requests first, and push the whole stack.
7. **Push, reply and resolve.** After the user confirms, push. Then post the replies, with the user's changes. Reply in every thread, whether you fixed the comment or not. Keep it short. Say what you changed, or why you did not. Answer all the review-body points in one pull request comment, one line per point. Then resolve every thread you replied to, including the threads you declined. The reply carries the reason.
