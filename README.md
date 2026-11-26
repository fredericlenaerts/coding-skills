# agent-skills

Personal Claude Code skills. The repo is a plugin and a one-plugin marketplace.

## Install

```
/plugin marketplace add fredericlenaerts/agent-skills
/plugin install agent-skills@fredericlenaerts
```

## Skills

| Skill | Use |
|---|---|
| `tdd` | Build a feature or bug fix test-first, one behavior per cycle. |
| `simplify` | Clean up a branch's changed code from five angles, and apply the fixes. |
| `ready` | Make a branch ready for review: clean up, check scope and ticket, run every gate, make scoped commits, push once. |
| `address-review` | Verify, fix, answer and resolve the review comments on a pull request. |
| `debug` | Find a bug's root cause with competing hypotheses, a verifier per hypothesis and a reproduction, then fix it with `tdd`. |
| `review` | Review a pull request or branch for bugs, CLAUDE.md rules and cleanups, at five effort levels, with a verifier per finding. |
| `delegate` | Plan and review a task, and send all execution to Haiku subagents. |
| `jira-ticket` | Create or update a ticket on the Mobile Vikings FE board in house style, with a duplicate search and a checked write. |

Each skill starts its own subagents from `agents/`. A plugin agent is named
`agent-skills:<name>`.

## Limits

Plugin agents ignore the `hooks` field. The `tdd` agents therefore have no
path guard. The skill checks the files each subagent changed instead.

The `jira-ticket` guards run as plugin hooks in `hooks/hooks.json` instead.
Plugin hooks are active in every session, so they also check a Jira create,
edit or link that the main thread makes without the skill.
