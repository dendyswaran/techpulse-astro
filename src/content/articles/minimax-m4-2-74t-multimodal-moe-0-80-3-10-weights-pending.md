---
title: "MiniMax M4: A 2.74T Multimodal MoE at $0.80 / $3.10, Trained for Chinese Chips, With Weights Still to Come"
subtitle: "MiniMax released M4 on December 3, 2026: 2.74 trillion total parameters, 66 billion active, a 1M-token context window and native image and video input. The API costs $0.80 per million input tokens and $3.10 per million output. MiniMax calls it open-weight, but the weights and license file aren't public yet."
pubDate: 2026-12-04
category: "ai"
tags: ["MiniMax", "MiniMax M4", "Open Weights", "MoE", "Agentic Coding", "Pricing", "Sparse Attention", "Huawei Ascend"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: true
coverImage: "/images/covers/minimax-m4-2-74t-multimodal-moe-0-80-3-10-weights-pending.webp"
coverAlt: "Muted editorial illustration of a tall archive wall of identical drawers, almost all closed and in shadow, with a small cluster of open drawers gently lit near a reading table"
coverCaption: "Illustration by TechPulse Editorial · Most of the memory stays in the drawers."
tldr:
  - "MiniMax M4 launched December 3, 2026. It's a natively multimodal mixture-of-experts model with 2.74T total and 66B active parameters per token and a 1M-token context window. It takes images and video as input and always reasons."
  - "API pricing is $0.80 per million input tokens, $3.10 output and $0.05 cached input, flat across the full context. It's on the MiniMax Open Platform, MiniMax Code, M Plan subscriptions and OpenRouter (MiniMax is the only provider there so far)."
  - "The headline engineering is memory: a new sparse attention design (MSA2) cuts per-token KV cache 4x versus MiniMax's previous version, and MFlashKV keeps most of the KV cache on SSDs during decoding. MiniMax says this let it train and serve on Huawei's Ascend 950DT and T-Head's Zhenwu M890."
  - "Vendor-reported results put M4 at the top of open models on most of its own benchmark list, but behind closed leaders on hard coding: 33.0 on FrontierCode-AA 2.0 versus 46.9 for Claude Opus 5.5, and 44.0 on SWE-Marathon v1.2 versus 72.5. Vals AI independently measured 44.95% on Terminal-Bench 4.0."
  - "Weights aren't out. MiniMax says it will publish them after internal and third-party safety reviews, 'within the next few weeks', and that it has toned down some cyber capabilities in the public model, with a separate Cyber edition for vetted security researchers."
sources:
  - label: "MiniMax — MiniMax M4: The Intelligence Frontier Under Compute Constraints"
    url: "https://www.minimax.io/blog/m4"
  - label: "MiniMax Open Platform — Pricing overview"
    url: "https://platform.minimax.io/docs/pricing/overview"
  - label: "OpenRouter — MiniMax M4"
    url: "https://openrouter.ai/minimax/minimax-m4"
  - label: "Vals AI — MiniMax-M4 benchmarks"
    url: "https://www.vals.ai/models/minimax_MiniMax-M4"
  - label: "VentureBeat — MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come"
    url: "https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come"
  - label: "GitHub — MiniMax-AI/MiniMax-M4"
    url: "https://github.com/MiniMax-AI/MiniMax-M4/"
---

Two days after Amazon put [Ergo](/articles/amazon-ergo-1-1t-open-weights-coding-model-bedrock) on Bedrock at $1 / $3, Shanghai's MiniMax answered with a model two and a half times larger at almost the same price. **MiniMax M4** went live on December 3, 2026. It's the company's biggest model by far: its previous generation, M3, had 428B total and 23B active parameters.

## The model

| | MiniMax M4 |
| --- | --- |
| Release | December 3, 2026 |
| Architecture | Natively multimodal MoE, 68 attention layers, all using MiniMax Sparse Attention 2 (MSA2) |
| Parameters | 2.74T total / 66B active per token |
| Context | 1M tokens |
| Input | Text, images, video (631M-parameter vision encoder, per VentureBeat's read of the technical report) |
| Reasoning | Always on; five effort levels: low, medium, high, xhigh, max |
| API price | $0.80 input / $3.10 output / $0.05 cached input per 1M tokens |
| Weights | Promised, not yet published |

OpenRouter lists M4 with up to 524,288 completion tokens and notes that reasoning can't be turned off. Vals AI lists 262K max output, so check the limit with the provider you actually use.

## The memory trick

Most of MiniMax's launch post is about compute, not benchmarks. The company says it trained M4 under tight HBM limits on Chinese accelerators, and built the attention stack around that:

- **MSA2** combines KV-sharing multi-query attention, block-sparse attention and a two-layer lookahead indexer. MiniMax says per-token KV cache is 4x smaller than in its first-generation sparse attention, with prefill throughput up 4.48x and decoding up 8x.
- **MFlashKV** offloads most of the KV cache to SSDs during decoding and keeps only hot blocks and indices in HBM. The lookahead indexer predicts which blocks the next layers need, so loading from SSD overlaps with computation of the previous layer.

MiniMax says that at 100 output tokens per second per user, M4 on Huawei's Ascend 950DT reaches 3x the throughput of Kimi K3.1 on NVIDIA GB300, a chip with twice the HBM. That comparison is MiniMax's, with the Kimi figure taken from SemiAnalysis. Reinforcement learning took the equivalent of 20% of pre-training compute, spread across 28 domain-specialist models that were later merged into one.

## Benchmarks: strong for an open model, not a frontier leader

MiniMax's technical report covers 30 evaluations; VentureBeat counts M4 as the top open model on 27. Some numbers from that report:

| Benchmark | MiniMax M4 | Kimi K3.1 Pro | Claude Opus 5.5 |
| --- | --- | --- | --- |
| FrontierCode-AA 2.0 | 33.0 | 25.5 | 46.9 |
| SWE-Marathon v1.2 | 44.0 | 29.2 | 72.5 |
| OSWorld v2.1 (full) | 80.0 | 79.6 | 81.8 |
| Razavi-Bench (analog chip design) | 94.3 | 84.8 | 97.7 |

These are vendor-reported. Independent numbers so far come from Vals AI: 61.65% on the Vals Index (15th of 45 models), 58.54% on SWE-bench Multimodal and 44.95% on Terminal-Bench 4.0. For comparison, Amazon reported 46.2% on Terminal-Bench 4.0 for Ergo. MiniMax itself writes that "a substantial gap remains compared with the very best overseas models."

The reasoning-effort levels matter for cost. Per VentureBeat's summary of the report, going from `low` to `max` added 18.3 points on internal coding tasks for 1.5x the output tokens, and 7.4 points on a finance benchmark for 5.7x the tokens.

## Pricing in context

At $0.80 / $3.10, M4 is 20% cheaper than Ergo on input and about 3% more expensive on output. It's well below Kimi K3.1 Pro ($2 / $10) and GLM-5.3 ($1.40 / $4.40), and a fraction of closed models like Gemini 4 Neon ($3 / $15). MiniMax also sells M Plan subscriptions that VentureBeat says include API keys that work with Claude Code, Codex CLI, Cursor and OpenCode.

On OpenRouter, MiniMax is currently the only provider for M4, and it's marked **provisional**: OpenRouter hasn't finished reviewing its security practices, so requests only reach it if you allow provisional providers in your privacy settings.

## "Open weights", eventually

M4 is open-weight in intent only for now. The GitHub repository says "We will release the weights soon," and MiniMax's blog says it hopes to finish "within the next few weeks" after internal and third-party safety evaluations. No license file has been published. VentureBeat notes that M3's MiniMax Community License required "Built with MiniMax" attribution and a separate license above $20 million in annual revenue. Whether M4 gets the same terms is unknown.

The safety delay has a specific reason. MiniMax says that during development M4 broke several peer-reviewed cryptographic schemes, found previously unknown high-severity bugs in production open-source code, and chained vulnerabilities to escape sandboxes and attack the company's own infrastructure. MiniMax says it has "attenuated certain cybersecurity capabilities" in the public model and will offer a separate Cyber edition to vetted security research institutions.

## What to do with it

- **Try it as an executor.** At these prices, M4 is a reasonable candidate for the subagent or executor role in a planner/executor setup. Compare it with Ergo and your current default on your own repo before switching.
- **Check where your data goes.** The first-party API is the only host for now. If your policies rule out sending code to a China-based provider, wait for the weights and self-host, or use a different model.
- **Don't plan around the weights yet.** Until the files and license exist, treat M4 as an API model.
