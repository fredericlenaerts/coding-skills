# claude-skills

Personal Claude Code skills. The repo is a plugin and a one-plugin marketplace.

## Install

```
/plugin marketplace add fredericlenaerts/claude-skills
/plugin install claude-skills@claude-skills
```

## Skills

| Skill | Use |
|---|---|
| `tdd` | Build a feature or bug fix test-first, one behavior per cycle. |
| `review-comments` | Verify, fix, answer and resolve the review comments on a pull request. |
| `review` | Review a pull request with Claude subagents, with focused reviewers, path gates and a verifier. |
| `delegate` | Plan and review a task, and send all execution to Haiku subagents. |

Each skill starts its own subagents from `agents/`. A plugin agent is named
`claude-skills:<name>`.

## Limits

Plugin agents ignore the `hooks` field. The `tdd` agents therefore have no
path guard. The skill checks the files each subagent changed instead.
