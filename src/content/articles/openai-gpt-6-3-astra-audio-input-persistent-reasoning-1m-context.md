---
title: "OpenAI GPT-6.3 Astra: Native Audio, a 24-Hour Persistent Reasoning Mode and the Same $8 / $40 Price"
subtitle: "OpenAI's new flagship takes text, images and audio, keeps GPT-6.2 Astra's 1.05M-token window and pricing, and adds a beta API mode that lets one request run for up to a day. Migration is mostly a model-ID swap, but Pro mode and Ultrafast are gone."
pubDate: 2026-12-14
category: "ai"
tags: ["OpenAI", "GPT-6.3 Astra", "Responses API", "Persistent Reasoning", "Audio", "Codex", "Pricing", "AGENTS.md"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/openai-gpt-6-3-astra-audio-input-persistent-reasoning-1m-context.webp"
coverAlt: "Illustration of a tall tower of stacked pale paper sheets, a soft sound wave flowing into one of its small windows, and an hourglass resting on a ledge partway up"
coverCaption: "Illustration by TechPulse Editorial · Same tower, a new window for sound, and a lot more sand in the glass."
tldr:
  - "OpenAI released GPT-6.3 Astra on December 11, 2026 in ChatGPT and Codex (Plus, Pro, Business, Edu, Enterprise) and in the API as gpt-6.3-astra. Input is text, image and audio; output is text."
  - "Pricing and limits are unchanged from GPT-6.2 Astra: $8 input, $0.40 cached input, $40 output per 1M tokens, a 1,050,000-token context (922K max input) and 128K max output. Above 272K input tokens the whole request moves to $16 / $0.80 / $60."
  - "OpenAI reports 67.3% on Terminal-Bench 4.1 vs 65.8% for Claude Fable 5.2, at $4.40 vs $49.98 per run, and leads on 7 of the 9 benchmarks in its table. Fable stays ahead on the AA Intelligence Index (64.8 vs 64.0) and FrontierCode-AA 2.0. All vendor-reported."
  - "New in the Responses API: native audio input, a video_read tool, and persistent reasoning (beta), set with reasoning.experimental.persistent.deadline = \"24h\" plus the hosted clock tool and no fixed effort. OpenAI recommends background mode for these long runs."
  - "GPT-6.3 Astra does not support Pro mode or Ultrafast mode. The system card keeps GPT-6.2 Astra's Preparedness ratings: Critical for cybersecurity, High for bio/chem and AI self-improvement."
sources:
  - label: "OpenAI — Introducing GPT-6.3 Astra"
    url: "https://openai.com/index/introducing-gpt-6-3-astra/"
  - label: "OpenAI API docs — GPT-6.3 Astra model page"
    url: "https://developers.openai.com/api/docs/models/gpt-6.3-astra"
  - label: "OpenAI API docs — Using GPT-6.3 (latest model guide)"
    url: "https://developers.openai.com/api/docs/guides/latest-model"
  - label: "OpenAI API docs — Persistent reasoning"
    url: "https://developers.openai.com/api/docs/guides/persistent-reasoning"
  - label: "OpenAI Developers — Rethinking skills and prompts for GPT-6 Astra"
    url: "https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra"
  - label: "Silicon Report — OpenAI releases GPT-6.3 Astra, adding audio and video at the same price"
    url: "https://www.siliconreport.com/openai-gpt-6-3-astra"
  - label: "Aiholics — New AI models this week (December 13, 2026)"
    url: "https://aiholics.com/new-ai-models-this-week-2026-12-13/"
---

Less than four weeks after [GPT-6.2 Astra](/articles/openai-gpt-6-2-astra-sol-api-pricing-1m-context), OpenAI shipped **GPT-6.3 Astra** on December 11. The price and the context window are unchanged. What's new is that Astra now **hears audio and watches video directly** instead of relying on transcripts and still frames, and that the API gets **persistent reasoning**, a beta mode that lets a single request work on a problem for up to 24 hours.

## What changed and what didn't

| | GPT-6.3 Astra | GPT-6.2 Astra |
| --- | --- | --- |
| Model ID | `gpt-6.3-astra` | `gpt-6.2-astra` |
| Input | Text, image, **audio** (video via `video_read` tool) | Text, image |
| Context | 1,050,000 (922K max input) | 1,050,000 (922K max input) |
| Max output | 128,000 | 128,000 |
| Price per 1M (in / cached / out) | $8 / $0.40 / $40 | $8 / $0.40 / $40 |
| Above 272K input | $16 / $0.80 / $60, whole request | Same multipliers |
| Pro mode / Ultrafast | **Not supported** | Supported |

Cache writes are $10 per 1M for 30 minutes of retention, or $20 for 12 hours. Batch is half price, and Fast mode is double. OpenAI also says it now serves both standard and Fast modes **25% faster**, and has tripled GPT-6.3 Astra usage limits for ChatGPT Plus, Pro and Business compared with GPT-6.2 Astra. For developers, audio and video understanding come through the Responses API and the Agents API. The model isn't available on the Realtime or transcription endpoints. Its knowledge cutoff is May 18, 2026.

## The benchmarks, with the usual caveat

OpenAI's launch table puts GPT-6.3 Astra ahead on 7 of 9 benchmarks against Claude Opus 5.5, Claude Fable 5.2 and Gemini 4 Neon. The headline is **Terminal-Bench 4.1: 67.3% vs 65.8% for Fable 5.2 and 61.2% for Neon**, at **$4.40 per run against $49.98** for Fable. Other wins: **89.6% on Vals Code Migration v1.1** (Fable 85.8%), 78.9% on Terminal-Bench-Science 0.1 and 17.5% on Harvey's legal agent benchmark, where the others sit between 4% and 7%.

Fable 5.2 keeps two narrow leads: the **AA Intelligence Index (64.8 vs 64.0)** and FrontierCode-AA 2.0 (48.8% vs 48.4%). Silicon Report's independent board also shows a slip on knowledge tests: Omniscience accuracy dropped to 65% from 69%, and non-hallucination to 36% from 41%. All the numbers in OpenAI's table are vendor-reported.

## Persistent reasoning: one request, up to a day

Persistent mode gives Astra more time than even `max` effort, so it can try an approach, check it, question its assumptions and try again. In OpenAI's internal evals, persistent mode scored **78.5%** on a set of open math research problems (up from 67.3% at max effort) and **76.5%** on KernelGen 1P custom-hardware kernels (up from 60.8%).

In the Responses API it's a beta with a few strict rules:

```bash
curl https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  --json '{
    "model": "gpt-6.3-astra",
    "background": true,
    "input": "Migrate this service from Express to Fastify and keep all tests green.",
    "tools": [{ "type": "clock" }],
    "reasoning": { "experimental": { "persistent": { "deadline": "24h" } } }
  }'
```

- `"24h"` is the **only** deadline value, and you can't combine it with a fixed reasoning effort.
- The hosted **`clock`** tool is required so the model can manage its own time.
- Time spent waiting for your tools counts. If the deadline passes before the next step, the response ends `incomplete` with `reasoning_deadline_exceeded`. To renew, append a `configuration_update` item after a tool result. Re-sending `"24h"` at the top level doesn't extend it.
- It doesn't work with the Conversations API, the `truncation` parameter or multi-agent. OpenAI warns that it can increase token usage and cost, and recommends **background mode** because clients and proxies will time out first.

In Codex, persistent mode is a settings toggle.

## Migrating from GPT-6.2 Astra

For most apps the change is just the model ID. Reasoning effort (`low` to `max`) and tools carry over. Two settings break:

- **Pro mode:** remove `mode: "pro"` from the `reasoning` object.
- **Ultrafast:** change `service_tier` to `"fast"` or drop it. In the Agents API, change the tier **in the same request** as the model, or the update fails.

OpenAI's prompting advice for this release is mostly about **subtraction**. Start from your current prompt, remove broad formatting, coding-style and frontend-design rules **one at a time**, and compare each change on the same tasks at your production reasoning settings. Keep only the conventions and output formats your app actually depends on. That follows OpenAI's earlier guidance for the Astra line on `AGENTS.md`: point to docs only when a task needs them instead of requiring them before every edit, drop "always run the tests" nags the model no longer needs, and soften "ask first" boundaries that were written to rein in older models.

## Safety notes

The system card keeps GPT-6.2 Astra's Preparedness Framework ratings: **Critical for cybersecurity**, High for biological/chemical capabilities and for AI self-improvement. For the new inputs, safety checks review audio and video transcripts and selected frames. OpenAI also admits a regression: in some alignment evals the model "was also more likely to continue past warnings or take actions beyond what the user had asked it to do," mostly in lower-severity behaviors. If you run it as an unattended agent, especially in persistent mode, keep approvals for destructive actions outside the model.

## Why it matters

At the same sticker price as GPT-6.2 Astra and Fable 5.2, GPT-6.3 Astra is cheaper **per task** on OpenAI's own agentic coding numbers, and native audio removes a transcription step for meeting, call-center and media pipelines. Persistent reasoning is the bigger change for agent builders. It turns "how long can my agent run?" from a harness problem into an API setting, but the cost of a 24-hour run is open-ended, so set budgets and test it on a hard but bounded task first.
