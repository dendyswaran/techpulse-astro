---
title: "Tencent Open-Sources Hy4.1 Flash: 220B Vision-Language MoE, 1M Context, and $0.07/M Input Pricing"
subtitle: "With 11.3B active text parameters, a 63.5B Engram table, INT4 weights, and 74.9% on OSWorld 2.1 computer use, Hy4.1 Flash ships on Hugging Face under the Tencent Hy License 1.0."
pubDate: 2026-12-25T09:30:00+07:00
category: ai
tags: ["Tencent", "Hy4.1 Flash", "Open Weights", "MoE", "Computer Use", "LLM Pricing"]
readingTime: "5 min read"
author:
  name: Mazzden
  role: "AI & Systems Editor"
featured: true
coverImage: "/images/covers/tencent-hy4-1-flash-open-weights-220b-1m-context-computer-use.webp"
coverAlt: "Editorial gouache and Risograph illustration of a sandstone arched library pavilion with a warm illuminated central courtyard beam, symbolizing a sparse 220B mixture-of-experts model with a compact active core"
coverCaption: "Tencent Hy4.1 Flash pairs a 220B sparse MoE + Engram architecture with 12B active parameters, 1M context, and unchanged $0.07/$0.281 list API pricing."
tldr:
  - "Tencent released open weights for Hy4.1 Flash and its INT4 quantization on December 24, 2026 across Hugging Face, ModelScope, and AtomGit under the Tencent Hy License 1.0."
  - "The vision-language MoE totals 220B parameters (155.5B language backbone, 63.5B Engram lookup tables, 0.43B vision encoder, and 0.85B DFly2.1 speculative drafter) with 11.3B text + 0.43B vision active per token and a 1,048,576-token context window."
  - "List API pricing stays unchanged from Hy4 Flash at $0.07 input / $0.281 output / $0.003 cached input per 1M tokens (CNY 0.5 / 2 / 0.02), with OpenRouter launching at a discounted $0.035 / $0.1405."
  - "Tencent reports 74.9% task completion on OSWorld 2.1 computer use (+6.8 points over Hy4 Flash), while self-hosting requires an 8-GPU node (~215.4 GB INT4, ~440.5 GB full) and MaaS resellers above $50M annual revenue or 100M MAU need a separate commercial license."
sources:
  - label: "AskWhys China AI — Tencent Opens Hy4.1 Flash Weights at Hy4 Flash API Prices"
    url: "https://www.askwhys.com/tencent-hy4-1-flash-open-weights-api-price-license/"
  - label: "AI.info — Tencent releases Hy4.1 flash with 220B parameters and open weights"
    url: "https://ai.info/news/tencent-hy4-1-flash-open-weights-vision-language-model"
  - label: "Hugging Face — tencent/Hy4.1-flash"
    url: "https://huggingface.co/tencent/Hy4.1-flash"
---

Tencent closed out the week by releasing **Hy4.1 Flash** as open weights on December 24, 2026, publishing both the full checkpoint (`tencent/Hy4.1-flash`) and an INT4 build (`tencent/Hy4.1-flash-INT4`) on Hugging Face, ModelScope, and AtomGit. Unlike November's Hy4 Flash debut—which launched API-only with open weights promised for later—Hy4.1 Flash arrives immediately downloadable with day-0 vLLM and SGLang serving support while holding list API rates flat.

## Architecture: 220B Total, ~12B Active, and Built-In Speculative Drafting

Hy4.1 Flash is a 42-layer multimodal mixture-of-experts (MoE) model using hybrid sparse and sliding-window attention, 512 routed experts (16 active plus 1 shared), and a **1,048,576-token (1M) context window** supporting text and image inputs with text output.

Its 220B parameter budget breaks down into four distinct components:

- **155.5B** sparse language backbone (**11.3B** activated per text token)
- **63.5B** Engram n-gram lookup tables
- **0.43B** vision encoder (active on image inputs)
- **0.85B** built-in **DFly2.1** speculative drafter (configured for 7 draft tokens in Tencent's vLLM recipe)

Reasoning behavior can be toggled between a `high` thinking mode and a `no_think` direct-response mode, making it adaptable for both quick UI/office automation and multi-step agent loops.

## Pricing and Self-Hosting Reality Check

On Tencent Cloud TokenHub, list API pricing stays identical to Hy4 Flash—roughly **$0.07 input**, **$0.281 output**, and **$0.003 cached input** per million tokens (CNY 0.5 / 2.0 / 0.02). At launch, **OpenRouter** listed Hy4.1 Flash at half of list (**$0.035 input / $0.1405 output** per 1M tokens), and Tencent also rolled it into WorkBuddy with free access through January 31, 2027.

| Deployment Route | Input / 1M | Output / 1M | Cache Read / 1M | Hardware / Footprint |
| --- | --- | --- | --- | --- |
| **Tencent Cloud TokenHub (list)** | $0.070 | $0.281 | $0.003 | Managed API |
| **OpenRouter (launch rate)** | $0.035 | $0.1405 | — | Managed API |
| **Self-hosted INT4 (vLLM / SGLang)** | — | — | — | ~215.4 GB weights; 8-GPU node recommended |
| **Self-hosted Full Checkpoint** | — | — | — | ~440.5 GB weights; multi-node / 8× high-VRAM GPUs |

Although only ~12B parameters activate per token, the full 220B weight footprint still dictates memory capacity. Tencent's official vLLM example uses the prebuilt `vllm/vllm-openai:hy41-flash` image with tensor/expert parallelism across 8 GPUs. Teams without dedicated 8-GPU infrastructure will find the API route far cheaper than provisioning hardware.

## Computer Use Gains and the License Catch

Tencent positions Hy4.1 Flash for high-frequency office workflows, frontend generation, and browser/desktop computer use rather than heavy frontier math or deep systems reasoning:

- **OSWorld 2.1 (vendor-reported):** 74.9% task completion (+6.8 points over Hy4 Flash), with strongest gains in web navigation, form filling, and file organization, while multi-app coordination and specialized professional workflows remain weaker spots.
- **Efficiency (vendor-reported):** 25% faster than Hy4 Flash with over 30% fewer total tokens in voluntary public-beta traces.
- **Base-model caveat:** On few-shot pretrain benchmarks, Hy4.1 Flash Base trails Hy4 Base (88.7 vs. 91.6 MMLU; 71.1 vs. 73.9 MMLU-Pro), and no independent third-party benchmark index had evaluated the model at release.

Finally, check Section 10 of the **Tencent Hy License 1.0** before commercializing a hosted endpoint. Internal company deployments are exempt, but **model-as-a-service (MaaS)** providers offering remote inference or fine-tuning to third parties must obtain a separate written license from Tencent if their aggregate worldwide gross revenue exceeds **US$50 million** over any consecutive 12 months or if the product surpasses **100 million monthly active users**.
