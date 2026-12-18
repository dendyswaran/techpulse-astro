---
title: "Split Code Authoring and Adversarial Code Review Across Two Different Models"
description: "Stop letting a coding agent rubber-stamp its own diff. Have one model implement the change and a second model attack it on demand—without leaving an unattended Stop hook burning your quota."
pubDate: 2026-12-18
tags: ["code-review", "multi-agent", "claude-code", "codex", "prompting", "workflow"]
difficulty: "intermediate"
author:
  name: "Mazzden"
sources:
  - handle: "@LDT0545"
    platform: "x"
    url: "https://x.com/LDT0545/status/2132681823788429710"
    note: "Cross-model author/attacker loop: Claude Code writes, Codex tries to prove it is broken."
  - handle: "@Klonzu"
    platform: "x"
    url: "https://x.com/Klonzu/status/2133259986151317952"
    note: "Audit of OpenAI's Codex plugin for Claude Code warning against leaving the Stop review gate enabled unattended."
---

## The Problem

Asking the same coding agent to review the diff it just wrote rarely catches real bugs. Because the model shares the exact assumptions and context that produced the code, it tends to rationalize its own shortcuts and declare the patch "looks good."

## The Tip

Split **authoring** and **adversarial review** across two different models (or at minimum two isolated sessions from different model families):

1. Let your primary coding agent (for example, Claude Code) implement the feature and run tests.
2. Hand the resulting `git diff` to a second model (for example, Codex CLI or `/codex:review`) with an explicit attacker framing: assume the code is broken and try to prove it.
3. Feed only the verified findings back to the authoring agent to fix, then re-verify.

As `@LDT0545` puts it: *"one builds. one attacks. the code that survives is the code you ship."*

If you use OpenAI's Codex plugin inside Claude Code, trigger `/codex:review` **on demand** instead of leaving `--enable-review-gate` active on every `Stop` hook. As `@Klonzu`'s hook audit highlighted, an automatic `Stop` review gate can hold a session for up to 15 minutes, block on timeouts, and kick off expensive back-and-forth loops that drain usage limits when you are not watching.

## Example

```bash
# 1. Implement in Claude Code, then run an on-demand adversarial diff review with Codex
git diff main...HEAD | codex exec \
  "Review this diff as an adversarial security and reliability engineer.
   Assume the code is broken until you prove otherwise.
   List concrete failure modes: edge cases, bad inputs, race conditions,
   auth/injection bugs, and missing error handling.
   Ignore style nits. Cite exact file:line for every finding."
```

## When NOT to use it

Skip cross-model adversarial review for trivial copy edits, formatting changes, or throwaway prototypes where a second model pass adds latency and token cost without meaningful risk reduction—and never enable an automated `Stop` review loop unattended on rate-limited subscriptions.
