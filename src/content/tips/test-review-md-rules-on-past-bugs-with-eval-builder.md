---
title: "Test every REVIEW.md rule on your own past bugs before you merge it: Claude Code's /eval-builder"
description: "Review rules usually get added on gut feel. /eval-builder replays pull requests that introduced bugs you later fixed, scores what /code-review catches and how noisy it is, and tells you whether a new rule changed things by more than chance."
pubDate: 2026-12-16T09:00:00+07:00
tags: ["claude-code", "code-review", "evals", "REVIEW.md", "agents"]
difficulty: intermediate
author:
  name: Mazzden
sources:
  - handle: "ClaudeDevs"
    platform: x
    url: "https://x.com/ClaudeDevs/status/2132635379463537078"
    note: "Announcement: /eval-builder turns past pull requests into a code review eval and shows which known bugs /code-review caught and missed"
  - handle: "randal_olson"
    platform: x
    url: "https://x.com/randal_olson/status/2131888411804156002"
    note: "Randy Olson: a popular workflow plugin made Codex with Sol solve fewer issues and cost more; re-test your instructions when models change"
  - handle: "Claude Code docs"
    platform: web
    url: "https://code.claude.com/docs/en/eval-builder"
    note: "Requirements, test-set size, recall/noise scores and the REVIEW.md tuning loop"
---

## The problem

REVIEW.md files grow the same way CLAUDE.md files do. A bug slips through, someone adds a rule, and nobody checks whether the rule catches anything or just adds comments to every pull request. Rules that feel helpful can hurt. When Randy Olson benchmarked the Superpowers plugin on 42 real issues, Codex with Sol fell from 65.5% to 54.8% solved and median cost per issue went from $0.75 to $2.19. His takeaway: "Models can outgrow their instructions."

## The tip

Treat review rules like code and give them a regression test. @ClaudeDevs announced **`/eval-builder`** (Claude Code 2.1.347, public beta on paid plans). It builds an eval from your Git history: it finds pull requests that introduced a bug you later fixed, plus similar healthy ones, and runs `/code-review` on each as it was at merge time.

You get two numbers. **Recall** counts the known bugs it caught. **Noise** is comments per healthy PR. The loop from the docs:

1. Grow the set to at least **20 bug-introducing PRs** before comparing anything. After that, about a third is held back as a final check.
2. Pin the Claude Code version and model, and run the eval twice to see normal run-to-run variance.
3. Add **one** rule, rerun, and keep it only if Claude says the scores moved by more than chance.
4. If noise drops, ask which comments disappeared. Some may have been real bugs.

## Example

```markdown
<!-- REVIEW.md: one candidate rule per eval run -->
## Money handling
- Flag any arithmetic on prices or balances that uses floats
  instead of integer cents or a Decimal type.
- Flag currency conversions that round before summing.
```

```text
/eval-builder
> Use Git history only. Add the PRs that introduced
> the rounding bugs fixed in #2210 and #2287.
```

Commit `.claude/code-review/eval/` so your team reuses the same test set.

## When NOT to use it

Skip it if your history has few fix or revert commits to mine, or if you only run Claude Code on an API key. It needs a Claude subscription and telemetry on, and every run counts toward your usage.
