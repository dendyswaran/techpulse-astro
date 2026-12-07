---
title: "Qwen4-35B-A3B: Alibaba's First Open Qwen4 Model Brings a 1M-Token Context With Only 3B Active Parameters"
subtitle: "Released December 3 under Apache 2.0, Qwen4-35B-A3B is a multimodal MoE that touches about 3 billion parameters per token, shipped with day-one llama.cpp, vLLM and MLX support, and costs $0.06 / $0.36 per million tokens on QwenCloud. It beats Qwen3.8-Flash-Next on DeepSWE, but loses on Terminal Bench and FrontierCode."
pubDate: 2026-12-07
category: "ai"
tags: ["Qwen", "Alibaba", "Open Weights", "Mixture of Experts", "Long Context", "Local LLM", "llama.cpp"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/qwen4-35b-a3b-open-weights-1m-context-3b-active.webp"
coverAlt: "Quiet gouache illustration of an immense library hall with tall shelves receding into haze, a long reading table with only three small lamps lit, and a warm archway at the far end"
coverCaption: "Illustration by TechPulse Editorial · A huge library, read a few lamps at a time."
tldr:
  - "Alibaba's Qwen team published Qwen4-35B-A3B on December 3, 2026 under Apache 2.0. It's the first open checkpoint of the Qwen4 generation, after the closed Qwen4-Max."
  - "It has 35B main parameters with about 3B active per token: 256 experts, 8 routed plus one shared. A 20.5B per-layer n-gram embedding table and a 2B multi-token-prediction head bring the stored checkpoint to roughly 57B."
  - "The context window is a native 1,048,576 tokens. Thirty of the 40 layers use Gated DeltaNet linear attention and 10 use sparse attention, so the KV cache stays small: about 20 KB per token in BF16, by our count from the config."
  - "Input is text, image and video; output is text. transformers, llama.cpp, vLLM, SGLang and MLX supported it on day one, and Hugging Face published Q4_K_M, Q6_K and Q8_0 GGUFs."
  - "QwenCloud lists it at $0.06 input / $0.36 output per 1M tokens (international), with $0.003 cache hits. Vendor numbers beat Qwen3.8-Flash-Next on DeepSWE v1.1 (61.8 vs 58.7) but trail it on Terminal Bench 4.1 (21.2 vs 24.2) and FrontierCode-AA 2.0 (16.1 vs 27.1)."
sources:
  - label: "Hugging Face — Qwen/Qwen4-35B-A3B model card"
    url: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
  - label: "Hugging Face — Qwen4-35B-A3B config.json"
    url: "https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json"
  - label: "QwenCloud — qwen4-35b-a3b model page (limits and pricing)"
    url: "https://docs.qwencloud.com/models/qwen4-35b-a3b"
  - label: "Hugging Face blog — Welcome Qwen 4"
    url: "https://huggingface.co/blog/qwen4"
  - label: "NYU Shanghai RITS — Alibaba Opens Qwen4-35B-A3B With Day-One llama.cpp Support"
    url: "https://rits.shanghai.nyu.edu/ai/qwen4-35b-a3b-open-weights-day-one-support/"
---

Until last week, Qwen4 meant [Qwen4-Max](/articles/alibaba-qwen4-max-2-4t-moe-1m-context-api-pricing): a 2.4T API-only flagship. **Qwen4-35B-A3B** is the first Qwen4 model you can download, and it's small enough to matter on a workstation.

## What's in the checkpoint

The name counts **35 billion main parameters**, with about **3 billion active** per token. The MoE layers route each token to 8 of 256 experts plus one shared expert, each with a 512-wide intermediate layer.

Two parts aren't in the name. Layer two holds a **per-layer n-gram embedding table** of about 20.5B parameters: each token looks up rows for the previous two and three tokens. There's also a **2B multi-token-prediction (MTP) head** that works as a built-in speculative-decoding drafter. Hugging Face's metadata puts the full checkpoint at about **57B parameters**. That's the number that decides your download and memory.

The license is **Apache 2.0**. An FP8 version went up alongside the BF16 weights.

## Why the 1M context is cheap

The 40 decoder layers repeat one four-layer block: three **Gated DeltaNet** linear-attention layers, then one **sparse attention** layer. Linear-attention layers keep a fixed-size state, so they don't grow a KV cache. The sparse layers use a small indexer that compresses the context into groups of four tokens and lets each query read a budget of 2,048 tokens instead of the whole prefix.

The config backs this up: only 10 full-attention layers, with **2 KV heads of 256 dimensions** each. In BF16 that's about **20 KB of KV cache per token**, or roughly **20 GB at 1M tokens**, before the small indexer cache. A dense model of this size usually needs several times that.

QwenCloud lists a **1,000,000-token** window: up to 991K input and 128K output without thinking, or 983K input and 256K output with thinking. Artificial Analysis measured about 984K in practice.

## Benchmarks: wins and losses

Qwen's own table compares it with the larger Qwen3.8-Flash-Next:

| Benchmark | Qwen4-35B-A3B | Qwen3.8-Flash-Next |
| --- | --- | --- |
| DeepSWE v1.1 | **61.8** | 58.7 |
| NL2Repo | **51.7** | 48.1 |
| AutomationBench-AA | **57.9** | 55.9 |
| Terminal Bench 4.1 | 21.2 | **24.2** |
| FrontierCode-AA 2.0 | 16.1 | **27.1** |

Several rows come from Artificial Analysis rather than Qwen. Artificial Analysis scores it **25** on its Intelligence Index, the top open-weight model in its 40B–150B bracket, but notes it's verbose: about 175M output tokens on the index versus a class median near 96M. None of the published scores test anywhere near the 1M limit.

## Running it

- **Local:** llama.cpp merged Qwen4 support on December 3. `--spec-type draft-mtp` turns on the MTP drafter, which Hugging Face measured at a **22%** speedup on an Apple M5 with the 4-bit build. GGUFs come in Q4_K_M, Q6_K and Q8_0. With ~57B stored parameters, the Q4 build needs a machine with roughly 40 GB or more of free memory (our estimate).
- **Servers:** transformers, vLLM, SGLang and MLX all had support at launch.
- **API:** QwenCloud serves it as `qwen4-35b-a3b` at **$0.06 / $0.36** per 1M tokens (international), **$0.003** cache hits and half price for batch. It supports function calling, structured output and thinking mode.

## Where it fits

At 3B active parameters and six cents per million input tokens, this is an **executor or subagent model**. Good uses: bulk edits, repo Q&A over a huge context, document and video triage, and local work where data can't leave the machine. The weak Terminal Bench and FrontierCode scores say to keep a stronger model for planning and the hardest agentic coding. The model card says more open Qwen4 sizes are "on the way" but doesn't name them.
