---
title: "Offer subagents and reviewers, don't mandate them: audit your agent harness"
description: "Per-step reviewers, forced delegation and ALL-CAPS boosters were patches for older models. On Anthropic's benchmark they now raise cost by 11-89% with no accuracy gain. Make them optional and run a harness audit."
pubDate: 2026-12-11T09:00:00+07:00
tags: ["agents", "subagents", "harness", "token-cost", "claude-code"]
difficulty: intermediate
author:
  name: Mazzden
sources:
  - handle: "daniel_mac8"
    platform: x
    url: "https://x.com/daniel_mac8/status/2130646545242398771"
    note: "Dan McAteer, summary of Anthropic's harness-audit and prompt-audit checks, recreated as generic skills for any harness"
  - handle: "Anthropic (claude.dev)"
    platform: web
    url: "https://claude.dev/blog/unhobbling-agent-harnesses/"
    note: "Unhobbling agent harnesses, Lance Martin, December 8, 2026"
---

## The problem

Custom agent harnesses build up structure: a reviewer model that checks every tool call, a rule that all fact-finding must go to a "research" subagent, "IMPORTANT: double-check your work" in the system prompt. Each one fixed a real failure on an older model. Now they mostly burn tokens.

## The tip

Change "must" to "may." Keep the subagent or reviewer available, drop the mandate, and move verification to one check against clear completion criteria at the end.

Anthropic measured each pattern on a support-desk benchmark:

- a reviewer on **every tool call**: about **+89%** cost per ticket, no accuracy gain
- **required** delegation to a specialist: **+55%** (the main agent often repeated the lookup anyway)
- a "re-check after every refund" ritual: **+23%**
- a "be extra careful" booster: **+11%**

Dan McAteer's post lists the same smells as a checklist: per-step reviewers, org-chart subagents, always-loaded narrow tools, and hidden or undersized token and time budgets. One correction to his headline: 89% is what the per-call reviewer *added*. The audit commands cut cost by about 23% on average.

## Example

In Claude Code, against your harness repo:

```text
> /claude-api harness-audit
> /claude-api prompt-audit
```

What a fixed delegation rule looks like:

```markdown
## Delegation
A `researcher` subagent is available for broad searches across many files.
Use it when the lookup would flood your context; otherwise search directly.
Final check: run `npm test` and confirm every acceptance criterion in TASK.md.
```

Also show the agent its real limits ("40k tokens, 20 minutes left") rather than a tight hidden cap. On Anthropic's benchmark, an undersized budget made the agent stop early and leave hand-off notes that nothing picked up.

## When NOT to use it

Keep mandatory gates that enforce a boundary, such as approvals for payments, deletes or prod deploys. Keep them too when evals show they help a smaller or older model. Run your evals before and after the change, and check both score and cost.
