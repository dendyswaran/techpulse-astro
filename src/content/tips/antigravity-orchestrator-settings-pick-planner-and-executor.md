---
title: "Pick your own planner and executor in Antigravity's Orchestrator"
description: "Antigravity's Orchestrator now lets Pro and Ultra users choose the planner model, the executor model and a thinking level for each. Put the strong model on planning and review, the cheap one on edits and tests, and leave the pair alone for the whole task."
pubDate: 2026-12-02T10:00:00+07:00
tags: ["model-routing", "planner-executor", "antigravity", "token-cost", "agents"]
difficulty: beginner
author:
  name: Mazzden
sources:
  - handle: "TestedByMina"
    platform: x
    url: "https://x.com/TestedByMina/status/2126911535918559491"
    note: "Settings > Models > Orchestrator Settings: pick planner and worker separately; keep the pair stable within a task"
  - handle: "Google Antigravity Docs"
    platform: web
    url: "https://antigravity.google/docs/models/"
    note: "Supported planner/executor models, thinking levels, hand-back rules, CLI /model Planner and Executor (v1.5.14+)"
---

## The problem

Most turns in a coding-agent session are routine: grep, edit, build, run tests. Running all of them on your strongest model burns quota fast. Running everything on the cheap model saves quota until it picks the wrong plan.

## The tip

Antigravity's **Orchestrator** already splits the work. A planner explores the codebase, writes the plan and reviews progress. An executor runs searches, edits, builds and tests. As @TestedByMina points out, Pro and Ultra users can now **choose both models themselves** under **Settings > Models > Orchestrator Settings**.

According to Google's docs:

- **Planner:** Gemini 4 Neon (default), Gemini 4 Carbon or Claude Opus 5.5.
- **Executor:** Gemini 4 Hydrogen (default), Gemini 4 Neon or Claude Sonnet 5.5.
- Each one gets its own thinking level. Neon as the planner at `High` and the executor at `Low` still hands off between them. Neon at the **same** level for both just runs Neon directly.
- The executor hands control back if a verification step **fails twice**, an interface behaves unexpectedly, or the plan didn't settle a design choice. Real tests give it something to fail against.
- Hover Orchestrator in the model picker to change the planner for **one conversation** only.

Mina's caveat is worth keeping: "pick a pair and stick with it." Prompt caches are per model, so swapping models mid-task makes you pay for the prefix again.

## Example

In the CLI (v1.5.14+), run `/model`, highlight the Orchestrator row, pick the Planner with ←/→, then press Tab to set the Executor and effort levels. For headless runs:

```bash
agy models   # list the identifiers available on your plan
agy -p "Add input validation to the signup form and run the tests." \
    --model "Orchestrator (Carbon)"
```

`--effort` and `/effort` don't apply to Orchestrator. Set effort inside `/model`.

## When NOT to use it

Skip it for quick, well-defined chores like a package bump or boilerplate. Hydrogen on its own is faster there. Skip it for work where every step needs deep reasoning, such as concurrency bugs or multi-repo migrations, and use Neon or Carbon alone. On Gemini Enterprise the pair is fixed to Carbon High + Hydrogen High, so there's nothing to tune.
