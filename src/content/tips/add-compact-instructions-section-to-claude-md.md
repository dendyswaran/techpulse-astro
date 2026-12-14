---
title: "Tell Claude Code what to keep when it compacts: a \"# Compact instructions\" section in CLAUDE.md"
description: "Compaction summaries decide what your agent remembers. A short section in your project CLAUDE.md steers every compaction, automatic or manual, with no hooks or settings needed."
pubDate: 2026-12-14T09:00:00+07:00
tags: ["claude-code", "CLAUDE.md", "compaction", "context-engineering", "agents"]
difficulty: beginner
author:
  name: Mazzden
sources:
  - handle: "Galo2027"
    platform: x
    url: "https://x.com/Galo2027/status/2131554633453650427"
    note: "Pedro X.: add a \"# Compact instructions\" section to CLAUDE.md, which Claude Code follows when it compacts"
  - handle: "Claude Code docs"
    platform: web
    url: "https://code.claude.com/docs/en/costs#manage-context-proactively"
    note: "Custom compaction instructions via /compact <focus> or a '# Compact instructions' section in the project CLAUDE.md"
  - handle: "Claude Code docs"
    platform: web
    url: "https://code.claude.com/docs/en/context-window#what-survives-compaction"
    note: "Project-root CLAUDE.md is reloaded from disk after compaction; conversation history is summarized"
---

## The problem

"It worked before the context got compacted." When a long session compacts, Claude Code replaces the conversation with a summary, and the default summary decides for itself what matters. The failing test output, the approach you already ruled out, or the exact file you were halfway through can shrink to a vague line. The agent then repeats work or undoes a fix.

## The tip

As @Galo2027 points out, you can give the summarizer standing orders. Claude Code's cost docs describe a **`# Compact instructions`** section in the project-root CLAUDE.md that customizes compaction. It applies to every compaction, including auto-compaction while you're away, not just the times you remember to type `/compact Focus on …`.

It also survives the event it controls. The project-root CLAUDE.md is reloaded from disk after compaction, so the instructions are still there for the next one.

This is the zero-config version of our [PreCompact/SessionStart hooks tip](/tips/steer-claude-code-compaction-with-precompact-and-sessionstart-hooks). Start here. Move to hooks when you need dynamic content in the summary, like the current `git log` or a handoff file reloaded word for word.

## Example

```markdown
# Compact instructions

When compacting, keep verbatim:
- the current task and its acceptance criteria
- failing test names and the last error message
- approaches already tried and why they failed
- files changed so far, with paths
Drop: tool output that has been acted on, file listings, passing test logs.
```

For a one-off, add the focus to the command: `/compact keep the migration plan and the schema diff`.

## When NOT to use it

Skip it for short sessions that never get near compaction. Don't use it for facts that must survive word for word. Put those in CLAUDE.md itself or a file reloaded by a hook, because a summary is still a summary. Keep the section to a few lines, since it's loaded on every turn.
