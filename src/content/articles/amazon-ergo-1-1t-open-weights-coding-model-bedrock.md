---
title: "Amazon Ergo: A 1.1T Open-Weights Coding Model at $1 / $3 on Bedrock"
subtitle: "Amazon's Frontier Model Research team released Ergo on December 1, 2026: a 1.1-trillion-parameter mixture-of-experts model with 55B active parameters, a 1M-token context window and weights on Hugging Face. On Bedrock it costs $1 per million input tokens and $3 per million output, and Amazon says it runs at over 400 tokens per second."
pubDate: 2026-12-02
category: "ai"
tags: ["Amazon", "Ergo", "AWS", "Bedrock", "Open Weights", "MoE", "Agentic Coding", "Pricing"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: true
coverImage: "/images/covers/amazon-ergo-1-1t-open-weights-coding-model-bedrock.webp"
coverAlt: "Muted editorial illustration of a vast warehouse of identical shelving bays, with only a narrow lit aisle of a few bays in use"
coverCaption: "Illustration by TechPulse Editorial · A trillion parameters, 55 billion at a time."
tldr:
  - "Amazon released Ergo (Ergo-1.0 on Bedrock) on December 1, 2026. It's a mixture-of-experts transformer with 1.1T total and 55B active parameters, a 1M-token context window, 128K max output, and text-only input and output."
  - "Bedrock pricing is $1.00 per million input tokens, $0.03 cached input and $3.00 output on Global cross-Region inference (US Geo is 10% higher). Amazon says it serves Ergo on Trainium3 at over 400 output tokens per second. A 2,200 tok/s Turbo mode is in limited preview with no price yet."
  - "Weights are on Hugging Face (Amazon-FMR/Ergo) in MXFP4 (626 GB), MXFP8 and BF16 under the Amazon Ergo Open-Weights License, which allows commercial use under an acceptable use policy. vLLM and SGLang support it from day one."
  - "Vendor-reported: 74.2% on DeepSWE (second to Kimi K3.1 Pro's 77.9%), 31.5% on FrontierSWE v2 and 46.2% on Terminal-Bench 4.0. Amazon says it's first among U.S. open-weights models on all seven coding benchmarks it reports, but closed models like Opus 5.5 still lead clearly on long-horizon tasks."
  - "It always reasons (effort 'none' returns a 400 error), needs at least an 8,192-token output budget, and Amazon documents setups for Claude Code (via a LiteLLM proxy), Codex CLI, OpenCode and Kiro."
sources:
  - label: "Amazon — Introducing Amazon Ergo (Dec 1, 2026)"
    url: "https://www.aboutamazon.com/amazon-ergo"
  - label: "AWS — Amazon Bedrock model card: Amazon Ergo-1.0"
    url: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html"
  - label: "AWS — Use Amazon Ergo-1.0 with coding tools"
    url: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html"
  - label: "Hugging Face — Amazon-FMR/Ergo"
    url: "https://huggingface.co/Amazon-FMR/Ergo/tree/main"
  - label: "vLLM Recipes — Amazon-FMR/Ergo"
    url: "https://recipes.vllm.ai/Amazon-FMR/Ergo"
  - label: "AWS — Amazon Ergo product page"
    url: "https://aws.amazon.com/products/ergo/"
---

Until this week, most of the strongest open-weights coding models came from Chinese labs: [Kimi K3.1 Pro](/articles/moonshot-kimi-k3-1-pro-open-weight-3-triliun-parameter), GLM, Qwen. On December 1, 2026, Amazon's Frontier Model Research (FMR) team released **Ergo**, a frontier-scale open-weights model built for software engineering and agent work. It's cheap to call, fast on Bedrock, and the weights can be downloaded.

## The model

| | Amazon Ergo (Ergo-1.0) |
| --- | --- |
| Architecture | Mixture-of-experts transformer: 256 routed experts (8 active per token) plus 1 shared expert, 64 layers |
| Parameters | 1.1T total, 55B active per token |
| Context / output | 1M tokens / 128K tokens (131,072) |
| Modalities | Text in, text out (no images in this release) |
| Attention | GQA (64 query, 8 KV heads); three of every four layers use a 512-token sliding window, every fourth layer is global |
| Reasoning | Always on; `none` effort is rejected |
| License | Amazon Ergo Open-Weights License (free, commercial use allowed under an acceptable use policy) |

The architecture details come from the Hugging Face model card, `config.json` and the vLLM recipe. One small inconsistency: the Bedrock model card lists a May 2026 knowledge cutoff, while the Hugging Face card says June 2026.

Amazon says it built the training infrastructure from scratch in 11 months. Pretraining ran on GPU clusters on AWS, and post-training used a mix of accelerators, including Trainium. It also says the pretraining run had no loss spikes and that its scaling law predicted Ergo's final loss almost exactly: 0.1562 predicted vs 0.1559 actual on held-out code.

## Pricing and speed

On Bedrock, Ergo is available only through cross-Region inference profiles (`global.amazon.ergo-1.0` and `us.amazon.ergo-1.0`). The base model ID can't be called directly.

| Bedrock tier (per 1M tokens) | Input | Cached input | Output | Cache write (30-min TTL) |
| --- | --- | --- | --- | --- |
| Global cross-Region | $1.00 | $0.03 | $3.00 | $1.25 |
| US cross-Region | $1.10 | $0.033 | $3.30 | $1.375 |

Standard, Flex and Batch tiers are all billed at the same rate. Amazon says Ergo is served on **Trainium3** at **over 400 output tokens per second**, "more than twice as fast as comparable models." A **Turbo mode at 2,200 tok/s** is in limited preview, and Amazon hasn't announced its price yet. On Bedrock, Ergo runs with zero data retention and zero operator access.

For comparison, our [models table](/models) lists Kimi K3.1 Pro at $0.90 / $3.20 on Moonshot's API. Ergo is in the same price band, and Amazon is selling speed as the difference. On its internal AI SWE benchmark, Amazon says Ergo averages **14.3 minutes and $1.41 per task**, against 21.7 minutes and $1.58 for Kimi K3.1 Pro.

## Benchmarks (vendor-reported)

| Benchmark | Ergo | Kimi K3.1 Pro | GLM 5.3 | Opus 5.5 (closed) | GPT-6 Astra (closed) |
| --- | --- | --- | --- | --- | --- |
| DeepSWE (pass@1) | 74.2 | 77.9 | 69.5 | 71.3 | 71.2 |
| FrontierSWE v2 | 31.5 | 29.3 | 30.2† | 62.3† | 65.5† |
| Terminal-Bench 4.0 (pass@1) | 46.2 | 63.3 | 36.9 | 65.2† | 58.3 |
| AutomationBench-AA | 70.0† | 73.3† | 62.2† | 69.5† | 68.5† |
| FMR-Bench AI SWE (internal) | 65.4 | 58.6 | 44.3 | 85.3 | 80.8 |
| Ultra Long Horizon (internal) | 20.5 | 13.1 | 9.7 | 60.1 | 44.9 |

† Result from an independently run public leaderboard. All other numbers are Amazon's own runs.

Amazon's headline is that Ergo ranks **first among U.S. open-weights models** on all seven coding benchmarks it reports, and first or second among all open-weights models it compared. The table shows the limits of that claim. Kimi K3.1 Pro still beats Ergo on DeepSWE and by a wide margin on Terminal-Bench 4.0. Current closed models are far ahead on long-horizon work: Ergo scores 20.5 on Amazon's own Ultra Long Horizon test, against 60.1 for Opus 5.5. The model card says it plainly: first-attempt accuracy "trails the strongest closed models."

## Running it

**Bedrock.** Amazon publishes ready-made configs for OpenCode and Codex CLI, which talk to Bedrock's OpenAI-compatible endpoint directly. Claude Code needs a local LiteLLM proxy that translates Anthropic Messages calls. Two settings matter for any harness:

- Ergo **always reasons**. A reasoning effort of `none` returns a 400 error.
- Set an output limit of **at least 8,192 tokens**, because reasoning uses part of it. Bedrock reserves the full output limit against your quota on every request, so don't set it far higher than you need.

A minimal Codex CLI setup from the AWS docs:

```toml
model = "global.amazon.ergo-1.0"
model_provider = "bedrock-runtime"
model_reasoning_effort = "medium"
web_search = "disabled"   # server-side tools like web search aren't supported here
model_context_window = 1048568

[model_providers.bedrock-runtime]
name = "Amazon Bedrock"
base_url = "https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1"
env_key = "AWS_BEARER_TOKEN_BEDROCK"
wire_api = "responses"
```

**Self-hosting.** This isn't a homelab model. The MXFP4 checkpoint is a **626 GB** download (MXFP8 is 1.17 TB, BF16 2.22 TB). The vLLM recipe's qualified presets start at one **8× H200** or **8× B300** node, or two 4-GPU GB300 trays. It currently runs from a dedicated `vllm/vllm-openai:amazon-fmr-ergo` image, with a separately released DSpark draft model for speculative decoding. SGLang also has a recipe.

## Limits Amazon calls out

- **Text only.** Ergo can't read screenshots or diagrams.
- **Always-on reasoning** costs extra output tokens on simple tasks.
- **Narrow focus.** Expect weaker relative scores on general knowledge and science (21.3 on Terminal-Bench Science 0.1, against 35.7 for Kimi K3.1 Pro).
- **Self-hosted safety is on you.** Amazon says customers who self-host or fine-tune are responsible for their own runtime controls.

## Where it fits

For teams already on AWS, Ergo is a strong candidate for the **executor** role. Let it handle the volume of edits, test runs and tool calls at $1 / $3, and keep a closed frontier model as planner or reviewer for long-horizon work, where the gap is still large. The open weights also matter for organizations that need on-premises deployment or fine-tuning on private code, as long as they have the hardware. Treat the benchmark numbers as Amazon's until independent leaderboards catch up, and run it on your own tasks before switching.
