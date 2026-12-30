# coding-skills

Personal Claude Code skills for coding: build, debug, clean up, review and
answer reviews. The repo is a plugin and a one-plugin marketplace.

Skills for Mobile Vikings processes, such as Jira, are in the
`fredericlenaerts/mv-skills` plugin.

## Install

```
/plugin marketplace add fredericlenaerts/coding-skills
/plugin install coding-skills@fredericlenaerts
```

## Skills

| Skill | Use |
|---|---|
| `tdd` | Build a feature or bug fix test-first, one behavior per cycle. |
| `simplify` | Clean up a branch's changed code from five angles, and apply the fixes. |
| `ready` | Make a branch ready for review: clean up, check scope and ticket, run every gate, make scoped commits, push once. |
| `address-review` | Verify, fix, answer and resolve the review comments on a pull request. |
| `grill` | Question the user one round at a time, with a recommended answer per question, until no decision is open. |
| `diagnose` | Find a bug's root cause with competing hypotheses, a verifier per hypothesis, a read-only Sentry reader and a reproduction, then fix it with `tdd`. |
| `review` | Review a pull request or branch for bugs and CLAUDE.md rules, at five effort levels, with a verifier per finding. `--cleanups` adds the cleanup angles. |
| `delegate` | Plan and review a task, and send all execution to Sonnet and Haiku subagents. A step with complex state or concurrency runs on Opus. An Opus planner reads the code for a large stage, and an Opus reviewer checks the plan of a risky stage. The reviewer also runs when the task asks for an independent review. |

Each skill starts its own subagents from `agents/`. A plugin agent is named
`coding-skills:<name>`.

## Limits

Plugin agents ignore the `hooks` field. The `tdd` agents therefore have no
path guard. The skill checks the files each subagent changed instead.

## Credits

`grill` is adapted from the `grilling` skill by Matt Pocock
(https://github.com/mattpocock/skills), under the MIT license. The license is
in `skills/grill/LICENSE`.
