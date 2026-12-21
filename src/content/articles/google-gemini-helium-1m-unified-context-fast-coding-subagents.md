---
title: "Google Releases Gemini Helium: 1M Unified Context and Opus-Level Intelligence at a Third of the Cost"
subtitle: "Google DeepMind's successor to Gemini Hydrogen ships at $1.50/$7.50 per million tokens with five thinking levels, 40% fewer output tokens, and markedly cleaner coding-agent edits."
pubDate: 2026-12-21T09:30:00+07:00
category: ai
tags: ["Google", "Gemini Helium", "AI Models", "Coding Agents", "LLM Pricing", "Subagents"]
readingTime: "5 min read"
author:
  name: Mazzden
  role: "AI & Systems Editor"
featured: true
coverImage: "/images/covers/google-gemini-helium-1m-unified-context-fast-coding-subagents.webp"
coverAlt: "Editorial gouache and Risograph illustration of a minimal geometric prism splitting a warm amber beam into five balanced terracotta and sage architectural arches on cream paper"
coverCaption: "Gemini Helium pairs a unified 1M-token window with five configurable thinking levels built for high-volume parallel subagents."
tldr:
  - "Google launched Gemini Helium (gemini-helium) on December 18, 2026 at $1.50 per million input tokens and $7.50 per million output tokens."
  - "At xhigh thinking, Helium scores 55 on Artificial Analysis Intelligence Index v5.1—matching Claude Opus 5.5 at roughly 32% of Opus's Cost per Task ($3.80 vs $11.99)."
  - "In internal live coding tests, Helium cut estimated costs by 20% to 30% at medium thinking, reduced unrequested actions by over 50%, and cut developer reverts by 40%."
  - "It introduces a unified 1,048,576-token context window shared across input, thinking, and output tokens, plus five configurable thinking levels."
sources:
  - label: "Google Blog — Introducing Gemini Helium"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
  - label: "Google AI Studio — Gemini Helium Model Documentation"
    url: "https://aistudio.google.com/docs/models/gemini-helium"
  - label: "Google DeepMind — Gemini Helium Model Card"
    url: "https://deepmind.google/models/model-cards/gemini-helium/"
  - label: "Artificial Analysis — Gemini Helium Benchmark & Cost-per-Task Review"
    url: "https://artificialanalysis.ai/articles/gemini-helium"
---

Google DeepMind has released **Gemini Helium** (`gemini-helium`), its midrange successor to Gemini 4 Hydrogen, engineered specifically for high-volume workloads, parallel subagent fleets, and everyday software engineering tasks. Rolling out across the Gemini API, Google AI Studio, Google Antigravity, Vertex AI, and the Gemini app, Helium keeps token pricing flat at **$1.50 per million input tokens** and **$7.50 per million output tokens** while posting a sharp jump in reasoning efficiency.

## Matching Frontier Scores at Midrange Cost

Independent evaluations from Artificial Analysis show why Helium is immediately relevant for teams running multi-agent coding and automation pipelines. On the updated **Artificial Analysis Intelligence Index v5.1**, Gemini Helium at its `xhigh` thinking level scores **55**—five points ahead of Gemini Hydrogen (`xhigh`, 50), one point ahead of GPT-6.2 Sol (`max`, 54), and level with Claude Opus 5.5 (`max`, 55).

The bigger shift is total spend per completed task rather than headline per-token price:

- **Cost per Task at `xhigh`:** Artificial Analysis measured Helium at **$3.80 per task**, roughly **32%** of Claude Opus 5.5's **$11.99** cost for the same intelligence score.
- **Default `high` effort:** Helium scores **50**—matching Hydrogen's `xhigh` score—while cutting Cost per Task by **37%** ($2.28 vs $3.61) and generating over **40% fewer output tokens** at its default thinking setting.
- **Business & multi-step workflows:** On Zapier's refreshed **AutomationBench v1.5**, Helium scored **52.0%**, leading its class and edging past several larger frontier models.

## Built for Disciplined Coding Agents

One of the quietest budget leaks in modern coding agents is over-eagerness: models that re-read the same files repeatedly, wander outside the requested diff, or make speculative refactors that developers immediately revert. Google specifically targeted those agentic failure modes in Helium:

- **20% to 30% lower live coding costs** at medium thinking compared with Gemini Hydrogen.
- **More than 50% reduction in unrequested actions** and fewer redundant file reads during internal coding evaluations.
- **40% fewer developer cancellations or reverts** in live internal coding tests, paired with up to **2× faster coding turns** at `xhigh`.

That profile makes Helium a strong executor model in planner/executor setups—coordinating a swarm of parallel bug-hunting, test-writing, or refactor subagents while keeping a heavier frontier model reserved for architecture and final review.

## Unified 1M Context Window and API Capabilities

Under the hood, `gemini-helium` introduces a **unified 1,048,576-token context window** shared across input, thinking, and output tokens (default max output is 65,536 tokens per request, expandable within the unified 1M budget). Developers can dial reasoning depth across **five configurable thinking levels** and feed text, images, audio, automatic video, and PDF/Office/OpenDocument files natively.

On the platform side, the Gemini API supports **function calling**, **structured outputs**, **code execution**, **computer use**, **tool retrieval**, **URL context**, **Google Search and Maps grounding**, **Batch API**, **Flex inference**, and **Priority inference**. Note one caveat from the AI Studio documentation: implicit context caching is supported, whereas **explicit caching is not supported** on `gemini-helium`, and all thinking tokens and internal tool/grounding declarations count toward billed tokens.

## Migration Takeaway

For engineering teams already running Gemini Hydrogen or paying frontier rates for high-volume subagents, `gemini-helium` is a straightforward drop-in upgrade. Swapping worker and CI agents to `gemini-helium` at `medium` or `high` thinking preserves Hydrogen-class accuracy while trimming token churn and developer undo cycles immediately.
