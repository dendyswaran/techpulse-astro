---
title: "Use Chrome DevTools agent context comments instead of pasting raw HTML or HAR files"
description: "In Chrome 159+, comment directly on Elements, Network, or Performance items and send lightweight references to Claude Code, Codex, or Cursor instead of dumping giant DOM/HAR blobs into chat."
pubDate: 2026-12-25T09:45:00+07:00
tags: ["context-engineering", "devtools", "mcp", "claude-code", "cursor", "codex", "token-cost"]
difficulty: beginner
author:
  name: Mazzden
sources:
  - handle: "ChromiumDev"
    platform: x
    url: "https://x.com/ChromiumDev/status/2135844236977447021"
    note: "Chrome DevTools team announcing agent context comments in Chrome 159+ with /inspect-in-devtools"
  - handle: "Chrome for Developers"
    platform: web
    url: "https://developer.chrome.com/docs/devtools/agents/use-cases/agent-context-comments"
    note: "Official Chrome DevTools documentation for agent context comments"
---

## The problem

Debugging UI layout glitches, flaky network requests, or slow renders with a coding agent usually degrades into either vague prose (*"the second button inside the top-right modal header is misaligned"*) or massive copy-pastes of raw HTML, computed CSS, and multi-megabyte HAR dumps. Both waste tokens and bury the exact signal the model needs.

## The tip

On **Chrome 159+**, use **DevTools agent context comments** with the official `chrome-devtools-mcp` plugin so you can point directly at a DOM node in **Elements**, a request in **Network**, or a trace item in **Performance**. As @ChromiumDev put it, you can *"send just the relevant item as context instead of pasting HTML or HAR files, so your agent gets only what it needs."*

Under the hood, DevTools attaches a lightweight item ID rather than copying the whole tree, and your agent fetches only the exact attributes, headers, or styles it needs. You can even queue multiple comments—including live Styles pane tweaks—and dispatch them as one clean batch.

Start a review session from Claude Code, Codex, Cursor, or Antigravity with the bundled skill:

```text
/inspect-in-devtools http://localhost:3000/checkout
```

Then in Chrome DevTools:
1. Click the element, network call, or performance frame you want changed.
2. Add a concise comment (e.g., *"Match padding to sibling card and stop retrying 422 responses"*).
3. Queue any follow-up comments or live CSS edits, and send the batch straight to the agent.

## When NOT to use it

Skip DevTools agent context comments when debugging headless backend jobs, CLI tools, or production sessions containing real customer PII/auth tokens—use a local dev server or test account with synthetic data instead.
