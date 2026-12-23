---
title: "Start a fresh thread with a handoff note instead of resuming cold coding-agent sessions"
description: "Resuming a multi-hundred-thousand-token coding-agent thread after a long pause misses the prompt-cache TTL and replays the entire history at full uncached cost."
pubDate: 2026-12-23T09:50:00+07:00
tags: ["prompt-caching", "token-cost", "claude-code", "codex", "context-engineering"]
difficulty: intermediate
author:
  name: Mazzden
sources:
  - handle: "justindev_"
    platform: x
    url: "https://x.com/justindev_/status/2134733326447673850"
    note: "30-day audit of 275M coding-agent tokens showing 77% of wasted tokens came from prompt-cache expiry after long pauses"
  - handle: "wladefant"
    platform: x
    url: "https://x.com/wladefant/status/2133464717679100246"
    note: "Report on reopening a 4-day-old 258K-token Codex thread burning 12% of a 5-hour quota in 39 seconds"
---

## The problem

Prompt caching makes long coding-agent sessions feel cheap—until you step away for lunch or reopen a thread the next morning. Most provider caches expire after **5 minutes to 1 hour** of inactivity. Once the cache goes cold, sending even a tiny follow-up like *"looks good, let's check the tests"* forces the harness to re-ingest the entire 150K–300K token conversation history at full uncached input rates.

In a 30-day audit of 275M tokens across Claude Code, Codex, and Antigravity, @justindev_ found that *"77% of it was just prompt cache breaking as a result of long pauses."* Similarly, @wladefant highlighted a real Codex report where reopening a four-day-old 258K-token thread just to review a plan burned 12% of a 5-hour usage quota in 39 seconds without writing a single line of code.

## The tip

Before you step away from a long session—or whenever you're about to resume a thread older than your provider's cache TTL—**capture a compact handoff file and start a fresh session** instead of continuing the cold thread. A 400-token handoff note gives the new session every decision it needs while keeping input tokens tiny and immediately warm-cached for the next sprint.

Save this reusable prompt as a slash command (e.g., `.claude/commands/handoff.md`):

```markdown
Write a concise handoff note to .agent-handoff.md (under 400 words) so a fresh session can continue without this thread history:
- Goal and current branch/commit
- Files modified and why
- Verified test results and remaining failing checks
- Exact next 2-3 steps and any open decisions or gotchas
```

When you return later, open a brand-new session and start with: `Read .agent-handoff.md and continue from step 1.`

## When NOT to use it

If you are actively iterating within the cache TTL window (typically under 5 minutes, or under 1 hour with extended caching enabled) and the thread is still compact and on-topic, stay in the warm session—starting over mid-flow would throw away a live cache hit.
