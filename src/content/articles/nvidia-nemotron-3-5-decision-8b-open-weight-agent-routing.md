---
title: "NVIDIA Nemotron 3.5 Decision: An Open-Weight 8B Bidirectional Model Built for Fast Agent Routing"
subtitle: "Instead of generating prose and forcing brittle regex parsing, NVIDIA's 8.49B decision model scores up to 256 preset options over a 131K context window."
pubDate: 2026-12-18
category: "ai"
tags: ["NVIDIA", "Nemotron", "AI Agents", "Model Routing", "Open Weights", "vLLM", "LLM Infrastructure"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "AI & Developer Infrastructure Editor"
featured: false
coverImage: "/images/covers/nvidia-nemotron-3-5-decision-8b-open-weight-agent-routing.webp"
coverAlt: "Editorial gouache illustration of a minimalist brass balance scale and sorting prism directing pebbles into channels"
coverCaption: "Nemotron 3.5 Decision replaces free-form LLM chatter with fast option scoring for agent loops."
tldr:
  - "NVIDIA released Nemotron 3.5 Decision, an open-weight 8.49B-parameter model built specifically to score preset choices rather than generate text."
  - "Built on a Ministral 3 dense-transformer backbone with bidirectional attention, it supports 131,072-token contexts and up to 256 candidate options per question."
  - "NVIDIA cites OpenRouter traffic showing decision models grew to over 20% of all requests between mid-September and late October 2026."
  - "Supports fast mode (reads context once for all questions) and accurate mode (rereads per question), self-hosted via vLLM, SGLang, llama.cpp, NVIDIA NIM, or Dynamo (/v1/decisions)."
  - "Model card caveats: scores are not calibrated correctness probabilities, shared-state batching can reduce accuracy, and it does not replace dedicated safety/guardrail models."
sources:
  - label: "NVIDIA Technical Blog — NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents"
    url: "https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/"
  - label: "Dataconomy — Nvidia Releases Open-weight Nemotron 3.5 Decision Model"
    url: "https://dataconomy.com/2026/12/17/nvidia-releases-open-weight-nemotron-35-decision-model/"
  - label: "NVIDIA NGC Model Card — NVIDIA-Nemotron-3.5-Decision-8B"
    url: "https://catalog.ngc.nvidia.com/orgs/nim/nvidia/models/nemotron-3.5-decision-8b/hf-c335fa3"
  - label: "NVIDIA Dynamo Documentation — Nemotron 3.5 Decision 8B"
    url: "https://docs.nvidia.com/dynamo/dev/recipes/nemotron-3-5-decision"
---

Most steps inside a production AI agent are not creative writing tasks—they are bounded classification and routing calls. *Which tool fits this step? Is this retrieved chunk relevant? Should this ticket escalate to a frontier model or a human?* Asking a general-purpose chat model to reason in prose and then parsing "yes" or "no" out of its output burns latency, tokens, and reliability.

This week, NVIDIA released **Nemotron 3.5 Decision** (`NVIDIA-Nemotron-3.5-Decision-8B`), an open-weight **8.49-billion-parameter** model purpose-built to score predefined options instead of generating free-form text.

## Why Dedicated Decision Models Are Taking Over Agent Loops

In its technical announcement, NVIDIA pointed to OpenRouter telemetry showing that dedicated decision models grew from a brand-new category in mid-September 2026 to **over 20% of all API requests** by late October—trailing only general text models.

Nemotron 3.5 Decision takes three structured inputs:

1. **State**: plain text or JSON evidence (a support ticket, retrieved document, tool call payload, or recent reasoning trace).
2. **Question**: the judgment to make.
3. **Options**: up to **256 candidate choices**, boolean checks, or ordered rubric scores.

Instead of emitting tokens autoregressively, the model—built on a **Ministral 3 dense-transformer architecture with bidirectional attention** and a **131,072-token context window**—returns a probability distribution across the supplied options. Applications can then act directly on high-confidence picks and escalate low-confidence calls to a larger frontier model or human reviewer.

## Fast Mode vs. Accurate Mode & Serving Stack

NVIDIA exposes two inference modes depending on your latency budget:

- **Fast mode**: reads the shared state context once and scores all related questions in a single pass.
- **Accurate mode**: rereads the context independently for each question to maximize precision.

The weights are open for download and customization on Hugging Face and NVIDIA NGC, with deployment recipes for **vLLM**, **SGLang**, **llama.cpp**, **NVIDIA NIM**, and **NVIDIA Dynamo** (which exposes `/v1/decisions` and `/v1/systemone` endpoints using NVFP4 on GB300 / RTX PRO 6000 or BF16 on H100). Managed inference is also available on GPU clouds such as Lambda. NVIDIA notes the model ranks as the fastest 5B–10B model on Hugging Face's Decision Index and performs strongly on EXO Labs' `local.ai` DGX Spark benchmark.

## Important Caveats from the Model Card

Before dropping Nemotron 3.5 Decision into a critical control plane, note three explicit limitations documented by NVIDIA:

1. **Scores are not calibrated correctness probabilities**: treat them as relative ranking signals and tune escalation thresholds against your own eval set.
2. **Shared-state throughput tradeoffs**: batching many questions over one shared state (fast mode) can slightly reduce accuracy compared to accurate mode, and Lambda's testing noted long 131K requests can queue quickly on a single GPU.
3. **Not a standalone guardrail**: while useful for pre-action risk routing, NVIDIA explicitly states the model does **not** replace dedicated safety or guardrail models.

For engineering teams running multi-agent harnesses, offloading 20% of routine routing, retrieval filtering, and confidence-gating calls to a self-hosted 8B bidirectional decision model is one of the cleanest ways to slash both frontier token spend and tail latency.
