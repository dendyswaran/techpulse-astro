---
title: "Set effort per Claude Code subagent, and check that one env var isn't overriding all of them"
description: "Claude Code subagents take an effort field in their frontmatter, so a planner can think hard while a read-only checker runs at low. But CLAUDE_CODE_EFFORT_LEVEL beats every per-agent setting, and a subagent on a different model doesn't inherit your session's effort at all."
pubDate: 2026-12-04T10:00:00+07:00
tags: ["subagents", "effort", "model-routing", "token-cost", "claude-code"]
difficulty: intermediate
author:
  name: Mazzden
sources:
  - handle: "shirahareads"
    platform: x
    url: "https://x.com/shirahareads/status/2127796912518582396"
    note: "Post on giving the planner, builder and checker subagents their own effort levels, and on the CLAUDE_CODE_EFFORT_LEVEL override"
  - handle: "Claude Code docs"
    platform: web
    url: "https://code.claude.com/docs/en/sub-agents"
    note: "Official subagent effort field and its resolution order"
---

## The problem

You've already [pinned a model on each subagent](/tips/pin-a-model-on-every-claude-code-subagent). Effort is the second dial, and it's often left on whatever the session uses. A test-runner that only reads logs doesn't need `high` reasoning. A planner whose plan every other agent follows probably does.

## The tip

Give each agent in `.claude/agents/` its own `effort` (`low`, `medium`, `high`, `xhigh`, `max`, depending on the model). According to the docs, the field overrides the session's effort level for that subagent. @shirahareads suggests a simple split: planner `high`, builder `medium`, since the plan has already done the hard thinking, and checker `low` with read-only tools.

Two details make this work as intended:

- **`CLAUDE_CODE_EFFORT_LEVEL` wins over everything.** If it's set in your shell or settings `env`, it overrides every `effort` field and even the per-call `effort` parameter. In the post's words: "Unset it first or none of this does anything."
- **A subagent on a different model doesn't inherit your session effort.** The session level only carries over to subagents on the main conversation's model. A Haiku checker under an Opus session runs at Haiku's own default unless you set `effort`.

## Example

```markdown
<!-- .claude/agents/checker.md -->
---
name: checker
description: Runs the test suite and reports failures. Never edits files.
tools: Read, Grep, Glob, Bash
model: haiku
effort: low
---
Run the tests, then report failing test names with one-line causes.
```

```bash
# make sure nothing global is flattening your per-agent levels
echo "${CLAUDE_CODE_EFFORT_LEVEL:-unset}"
grep -rn "CLAUDE_CODE_EFFORT_LEVEL" ~/.claude/settings.json .claude/settings*.json 2>/dev/null
```

Then run `/tasks`. In recent versions it shows each subagent's model and the effort level set for it.

## When NOT to use it

Don't put `low` on a subagent whose output you merge without review, like a refactor builder or a security reviewer. A missed bug costs more than the saved tokens. If a checker keeps missing failures, raise its effort before you blame the model.
