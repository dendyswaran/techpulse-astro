---
title: "Mistral 5 Flash & Nano ('NemoChonks'): 1M-Context Open-Weight MoE Models Co-Trained with NVIDIA"
subtitle: "Mistral launches two compact Mixture-of-Experts previews at $0.21 and $0.105 per million input tokens, matching DeepSeek V4.1 Flash—with a $1B revenue threshold in the license."
pubDate: 2026-12-18
category: "ai"
tags: ["Mistral", "NVIDIA", "Open Weights", "MoE", "LLM Pricing", "1M Context", "AI Models"]
readingTime: "6 min read"
author:
  name: "Mazzden"
  role: "AI & Developer Infrastructure Editor"
featured: true
coverImage: "/images/covers/mistral-5-flash-nano-open-weight-moe-1m-context-pricing.webp"
coverAlt: "Editorial gouache illustration of two paired minimalist pavilions routing golden threads across a stone grid"
coverCaption: "Mistral 5 Flash (422B/24B active) and Nano (95B/6.7B active) bring 1M context and aggressive API pricing."
tldr:
  - "Mistral released two open-weight preview models on December 17, 2026—Mistral 5 Flash (422.1B total / 24.1B active) and Mistral 5 Nano (95.2B total / 6.7B active)—jointly pretrained with NVIDIA via the Nemotron Coalition."
  - "Both support a 1M-token context window, 256K max output, multimodal text+image input, reasoning, and function calling."
  - "API pricing is $0.21 / $0.60 per 1M input/output tokens for Flash ($0.025 cached) and $0.105 / $0.30 for Nano ($0.0125 cached)."
  - "On Mistral's reported Artificial Analysis Intelligence Index v5.0.2, Flash scores 40.4 (vs. DeepSeek V4.1 Flash 1214 at 40.6 and Amazon Ergo at 38.0), while Nano scores 35.7 and fits on a single H100/H200."
  - "Watch the license: the Mistral Ecosystem Open-Weight License requires a commercial agreement for companies over $1B in annual revenue or anyone offering model-as-a-service."
sources:
  - label: "Mistral AI Blog — Mistral 5. Nano and Flash"
    url: "https://mistral.ai/news/mistral-5"
  - label: "Mistral Documentation — Mistral 5 Flash"
    url: "https://docs.mistral.ai/llms/models/mistral-5-flash/llms.txt"
  - label: "Mistral Documentation — Mistral 5 Nano"
    url: "https://docs.mistral.ai/llms/models/mistral-5-nano/llms.txt"
  - label: "TechCrunch — Mistral takes aim at China's open AI dominance with two new models"
    url: "https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/"
  - label: "Kivorent — Mistral 5 Flash and Nano: Price, License and Benchmarks"
    url: "https://kivorent.news/stories/mistral-5-flash-nano-open-weights-license"
---

Mistral AI unveiled the public preview of its fifth-generation open-weight family on December 17, 2026—nicknamed the **NemoChonks**: **Mistral 5 Flash** and **Mistral 5 Nano**. Both models were pretrained from scratch in collaboration with NVIDIA on the DSX AI Factory Platform as part of the Nemotron Coalition, then post-trained by Mistral for reasoning, coding, cyber defense, and long-horizon agentic sequences.

The pitch is blunt: deliver frontier open-weight intelligence at a fraction of the parameter count of trillion-parameter rivals, while undercutting older flagship APIs by 70%.

## Architecture, Specs, and API Pricing

Both models ship with a **1 million-token context window**, **256K maximum output tokens**, text + image inputs, reasoning outputs, function calling, structured outputs, and prefix caching:

| Model | API ID | Params (Total / Active) | Context / Max Out | Input / Cached / Output (per 1M) | Hugging Face Weights |
| --- | --- | --- | --- | --- | --- |
| **Mistral 5 Flash** | `mistral-5-flash` | 422.1B / 24.1B (+1.6B vision) | 1M / 256K | **$0.21** / $0.025 / **$0.60** | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| **Mistral 5 Nano** | `mistral-5-nano` | 95.2B / 6.7B | 1M / 256K | **$0.105** / $0.0125 / **$0.30** | `mistralai/NemoChonk-Nano-95B-A7B-Preview` |

Mistral's VP of Science Pierre Stock highlighted that both models use a redesigned attention mechanism tailored for long, multi-turn agentic trajectories. **Mistral 5 Nano** is engineered to run on a single NVIDIA H100 or H200 GPU for high-frequency document and subagent workloads, whereas **Mistral 5 Flash** targets agentic software engineering, finance, and cyber defense.

## Benchmark Positioning

On Mistral's reported **Artificial Analysis Intelligence Index v5.0.2** numbers from the Hugging Face model cards:

- **DeepSeek V4.1 Flash 1214**: 40.6
- **Mistral 5 Flash**: **40.4**
- **Amazon Ergo**: 38.0
- **Mistral 5 Nano**: **35.7**
- **GLM-5.3**: 31.3
- **Inkling 2 Small**: 30.7

Mistral also emphasizes strong performance on agentic vulnerability patching and cyber-defense evaluations alongside high refusal rates for malicious tasks. Independent reviewers noted minor parameter-counting discrepancies across competitor footnotes on the model cards (for example, how DeepSeek's Engram memory and Qwen's n-gram embeddings are counted), so teams should still validate on their own repository evals before switching production agents.

## The License Catch: Read Before Deploying at Scale

Unlike MIT-licensed DeepSeek V4.1 Flash 1214 or Apache 2.0 models, Mistral 5 Flash and Nano ship under the **Mistral Ecosystem Open-Weight License**.

- Startups, researchers, and companies under **$1 billion in annual revenue** can download, evaluate, and self-host the weights freely.
- Organizations exceeding **$1 billion in annual revenue**—or any provider offering the models as a hosted service (MaaS)—must negotiate a separate commercial license with Mistral before putting the weights into production.

For teams building planner/executor coding stacks, **Mistral 5 Nano** at **$0.105 / $0.30** (and **$0.0125** cached input) is an immediate contender for high-volume executor, log triage, and document-extraction tiers, while **Mistral 5 Flash** gives European and US enterprises a competitive non-Chinese open-weight option—provided legal clears the license terms first.
