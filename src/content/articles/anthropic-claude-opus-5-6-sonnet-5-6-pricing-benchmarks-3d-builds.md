---
title: "Anthropic Launches Claude Opus 5.6 and Sonnet 5.6 at Unchanged $4/$20 and $2/$10 Pricing"
subtitle: "Opus 5.6 jumps to 57.6% on FrontierCode 2.0 and 65 on AA Intelligence Index v5.1, Sonnet 5.6 becomes the new Free-tier default, and both ship with 1M context, 3D Builds, and stricter high-risk safeguards."
pubDate: 2026-12-23T09:30:00+07:00
category: ai
tags: ["Anthropic", "Claude Opus 5.6", "Claude Sonnet 5.6", "AI Models", "Coding Agents", "LLM Pricing"]
readingTime: "5 min read"
author:
  name: Mazzden
  role: "AI & Systems Editor"
featured: true
coverImage: "/images/covers/anthropic-claude-opus-5-6-sonnet-5-6-pricing-benchmarks-3d-builds.webp"
coverAlt: "Editorial gouache and Risograph illustration of two minimalist sandstone geometric polyhedra—one tall and faceted, one compact and balanced—casting soft terracotta and slate shadows across a drafted grid on cream paper"
coverCaption: "Claude Opus 5.6 and Sonnet 5.6 keep flat $4/$20 and $2/$10 pricing across a full 1M-token window while lifting coding and spatial reasoning."
tldr:
  - "Anthropic released Claude Opus 5.6 (claude-opus-5-6) and Claude Sonnet 5.6 (claude-sonnet-5-6) on December 21, 2026 across the Claude API, Amazon Bedrock, Google Cloud, and Microsoft Foundry."
  - "Pricing stays flat across the full 1M-token context window: $4/$20 per 1M input/output tokens for Opus 5.6 ($0.20 cache read) and $2/$10 for Sonnet 5.6 ($0.10 cache read), with 128K max output and always-on adaptive thinking."
  - "Opus 5.6 scores 57.6% on FrontierCode 2.0 Main, 73.0% on Terminal-Bench 4.1, 65 on AA Intelligence Index v5.1, and 91.4% on BenchCAD 2.1; Sonnet 5.6 reaches 52.1% on FrontierCode 2.0 and becomes the new default model for claude.ai Free accounts."
  - "Both models power Claude 3D Builds artifacts and Claude Duet, ship with conservative safeguards for biology, cybersecurity, LLM pretraining, and cryptography, and Opus 5.6 requires 30-day data retention unless an organization qualifies for ZDR."
sources:
  - label: "Anthropic — Introducing Claude Opus 5.6 and Claude Sonnet 5.6"
    url: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
  - label: "Claude Platform Docs — Claude Opus 5.6 Overview"
    url: "https://platform.claude.com/docs/en/models/opus-5-6/overview"
  - label: "Claude Platform Docs — Claude Sonnet 5.6 Overview"
    url: "https://platform.claude.com/docs/en/models/sonnet-5-6/overview"
  - label: "TechCrunch — Anthropic releases new Sonnet and Opus models with enhanced 3D skills"
    url: "https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/"
---

Anthropic closed out December with a simultaneous flagship refresh, launching **Claude Opus 5.6** and **Claude Sonnet 5.6** on December 21, 2026 at the exact same token prices as their 5.5 predecessors. Both models are immediately available on the Claude API, Amazon Bedrock, Google Cloud (both Anthropic-managed and Google-managed), and Microsoft Foundry, with Anthropic also doubling usage limits (up to 2×) on eligible paid plans from December 21 through January 3.

## Pricing, Context, and Always-On Adaptive Thinking

Neither model introduces a long-context price cliff. Both ship with a **1M-token context window**, **128K max output tokens**, an **October 2026 knowledge cutoff**, and **always-on adaptive thinking** tuned via the `effort` parameter (defaulting to `medium`):

| Model | API ID | Input / 1M | Output / 1M | Cache Read / 1M | Context / Max Out |
| --- | --- | --- | --- | --- | --- |
| **Claude Opus 5.6** | `claude-opus-5-6` | $4.00 | $20.00 | $0.20 | 1M / 128K |
| **Claude Sonnet 5.6** | `claude-sonnet-5-6` | $2.00 | $10.00 | $0.10 | 1M / 128K |

Batch API requests receive a 50% discount on both input and output tokens, and 5-minute / 1-hour cache writes are billed at $5/$8 per million tokens on Opus 5.6 and $2.50/$4 on Sonnet 5.6.

One operational caveat for enterprise API teams: **Claude Opus 5.6 enforces 30-day data retention** unless your organization is explicitly eligible for Zero Data Retention (ZDR). Calling `claude-opus-5-6` from an ineligible ZDR configuration returns an HTTP `400` error, and on Microsoft Foundry Opus 5.6 currently requires the *Hosted on Anthropic* hosting option.

## Benchmark Jumps in Agentic Coding and Spatial Reasoning

Anthropic's published evaluations show substantial gains across long-horizon software engineering, terminal workflows, and visual/CAD reasoning compared with Opus 5.5, GPT-6.3 Astra, and Gemini 4 Neon:

| Benchmark | Opus 5.6 | Sonnet 5.6 | Opus 5.5 | GPT-6.3 Astra | Gemini 4 Neon |
| --- | --- | --- | --- | --- | --- |
| **FrontierCode 2.0 Main** (agentic coding) | **57.6%** (xhigh) | 52.1% (xhigh) | 47.3% | 44.1% | 46.2% (high) |
| **Terminal-Bench 4.1** | **73.0%** | 67.9% | 69.2% | 67.3% | 65.2% |
| **Terminal-Bench-Science 0.1** | **79.3%** | 74.9% | 58.7% | 78.9% | 70.5% |
| **AA Intelligence Index v5.1** | **65** | 59 | 55 | 61 | 59 |
| **BenchCAD 2.1** (visual reasoning w/ tools) | **91.4%** | 82.0% | 65.3% | – | – |
| **AutomationBench 1.5** | 63.0% | 50.0% | 27.0% | 45.0% | **71.0%** |
| **CVE Rediscovery** (internal, safeguards off) | **91.2%** | 85.6% | 81.2% | – | – |

Notably, **Sonnet 5.6** now outscores Opus 5.5 on FrontierCode 2.0 (52.1% vs. 47.3%) and AA Intelligence Index v5.1 (59 vs. 55) at half the price, and Anthropic has made Sonnet 5.6 the new default model for **Free-tier users on claude.ai**.

## 3D Builds, Claude Duet, and Conservative Safeguards

The spatial-awareness gains (BenchCAD 2.1 jumping from 65.3% on Opus 5.5 to 91.4% on Opus 5.6) directly power **Claude 3D Builds**, a new artifact type that lets users generate, iteratively refine, share, and export 3D models to standalone CAD software. Both models are also rolling out inside **Claude Duet**, Anthropic's proactive everyday work agent.

At the same time, Anthropic notes it held back the general release of Opus 5.6 to harden safeguards across four high-risk domains: **biology, cybersecurity, a narrow slice of AI research (LLM pretraining, not routine coding or ML), and cryptography**. Rather than flatly refusing every borderline prompt, the safeguards frequently redirect flagged requests to an earlier model. Anthropic acknowledges the initial classifiers are deliberately conservative and may trigger false positives for legitimate security researchers until they are narrowed over time.

## What Developers Should Do

1. **Test Opus 5.6 as your planner/architect and Sonnet 5.6 as your high-volume executor.** Because pricing is unchanged, upgrading from 5.5 models is a drop-in swap—just verify your `effort` setting (`medium` is default; reserve `xhigh` for hard multi-hour refactors).
2. **Check ZDR eligibility before flipping production traffic to `claude-opus-5-6`.** Confirm your org's data-retention policy so API requests don't fail with `400` errors.
3. **Audit cybersecurity and crypto tooling prompts.** If your CI or AppSec workflows run vulnerability triage on Claude, test whether the new safeguards reroute requests to an older model before switching defaults.
