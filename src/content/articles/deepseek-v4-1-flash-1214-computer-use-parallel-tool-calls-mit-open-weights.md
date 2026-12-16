---
title: "DeepSeek V4.1-Flash-1214: Computer Use, Parallel Tool Calls and MIT Weights at $0.15 per Million Input Tokens"
subtitle: "DeepSeek's cheap Flash model got a big agent upgrade on December 14. Terminal-Bench 4.1 jumps from 39.2 to 61.1, desktop computer use arrives, and the API price and model name stay the same. If you call deepseek-flash, you're already on it."
pubDate: 2026-12-16
category: "ai"
tags: ["DeepSeek", "Open Weights", "Computer Use", "AI Agents", "Coding Agents", "MoE", "API Pricing", "1M Context"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/deepseek-v4-1-flash-1214-computer-use-parallel-tool-calls-mit-open-weights.webp"
coverAlt: "Illustration of a small writing desk seen from above with several paper tasks laid out side by side, each being worked on at once by identical thin ink-drawn hands reaching in from the margins"
coverCaption: "Illustration by TechPulse Editorial · Fewer round trips, more hands on the desk."
tldr:
  - "DeepSeek released DeepSeek-V4.1-Flash-1214 on December 14, 2026 across web, app and API. The API model name stays deepseek-flash and now points at 1214. Legacy names deepseek-v4-flash and deepseek-v4-flash-vision-exp are served by it too."
  - "The headline changes are parallel tool calls (fewer round trips at similar output length) and desktop computer use. DeepSeek's computer-use guide says 1214 is the first model trained for it and does not recommend 1017 or V4-Pro."
  - "Self-reported scores vs the 1017 build: Terminal-Bench 4.1 61.1 (from 39.2), SWE-sweep 13.1 (from 4.9), OSWorld V2.1 83.3 on an 82-task offline subset (from 74.9). It still trails GPT 6.2 Sol and Claude Opus 5.5 on several rows, as DeepSeek itself says."
  - "Pricing is unchanged: $0.15 / $0.60 per 1M input / output tokens off-peak, $0.30 / $1.20 at peak, and $0.003 to $0.006 for cache hits. Context is 1M tokens with up to 384K output."
  - "Weights are MIT-licensed on Hugging Face and ModelScope: 552B backbone parameters plus a 196B Engram memory, 8B active per token in prefill and 16B in decode. That's datacenter hardware, not a workstation."
sources:
  - label: "DeepSeek API Docs — DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort (December 14, 2026)"
    url: "https://api-docs.deepseek.com/news/news261214/"
  - label: "Hugging Face — deepseek-ai/DeepSeek-V4.1-Flash-1214 model card"
    url: "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214"
  - label: "Hugging Face — deepseek-ai/DeepSeek-V4.1-Flash model card (architecture)"
    url: "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash"
  - label: "DeepSeek API Docs — Models & Pricing"
    url: "https://api-docs.deepseek.com/quick_start/pricing"
  - label: "DeepSeek API Docs — Computer Use guide"
    url: "https://api-docs.deepseek.com/guides/computer_use"
  - label: "MarkTechPost — DeepSeek-V4.1-Flash-1214 Adds Computer Use and Parallel Tool Calls"
    url: "https://www.marktechpost.com/2026/12/14/deepseek-v4-1-flash-1214-computer-use/"
---

If your agent harness calls `deepseek-flash`, it changed models on Monday. DeepSeek swapped the alias to **DeepSeek-V4.1-Flash-1214** on December 14 without changing the API, the price or the name. "API calls remain unchanged," the release note says. Your evals are now out of date, but probably in a good way.

## What changed

The release note and model card list three upgrades over the October build (1017):

- **Parallel tool calls.** The model can now request several independent tool calls in one turn. DeepSeek says total output length is comparable to 1017, but fewer round trips "dramatically" cut end-to-end task time. Its Pareto chart shows the gain on DeepSWE v1.1 and Terminal-Bench 4.1.
- **Computer use.** With a harness, permissions and clear instructions, it "can read your screen, operate your computer in the background and complete complex tasks for you."
- **Project building.** DeepSeek says it builds complete projects from fewer prompts, including recreating dynamic scenes from video in 3D.

DeepSeek also says 1214 is stronger at tasks needed for its own training, like kernel development for Huawei's Ascend 950DT accelerators. The two benchmarks it uses for that are internal, so treat them as a direction, not a result.

## Benchmarks (self-reported)

Coding-agent numbers were run in the **Claude Code harness**.

| Benchmark | 1214 | 1017 | MiniMax M4 | Kimi K3.1 Pro | GPT 6.2 Sol | Claude Opus 5.5 |
| --- | --- | --- | --- | --- | --- | --- |
| Terminal-Bench 4.1 | **61.1** | 39.2 | 56.6 | 68.2 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | 46.5 | 11.3 | 42.9 | 38.1 | 67.1 | 63.3 |
| SWE-sweep | **13.1** | 4.9 | 3.9 | 2.9 | 11.6 | 10.1 |
| OSWorld V2.1 | 83.3* | 74.9* | 80.0 | 79.6 | 75.5* | 87.2* |
| THU-ResearchMath | 65.7 | 42.7 | 44.3 | 53.9 | 86.2 | 81.3 |

\*Measured on the official offline subset of 82 tasks. THU-ResearchMath is a private 65-problem Tsinghua set nobody else can check.

The jump from 1017 is large: about 22 points on Terminal-Bench 4.1 and nearly triple on SWE-sweep, where it tops DeepSeek's table. On research math and Terminal-Bench Science it stays well behind the proprietary leaders. DeepSeek's own summary is fair: on par with "open-source models several times its size," though it "still trails leading proprietary models."

## Price and limits

| `deepseek-flash` per 1M tokens | Off-peak | Peak |
| --- | --- | --- |
| Input, cache hit | $0.003 | $0.006 |
| Input, cache miss | $0.15 | $0.30 |
| Output | $0.60 | $1.20 |

Peak hours are 01:00–04:00 and 06:00–10:00 UTC on weekdays (08:00–11:00 and 13:00–17:00 WIB). Everything else, including weekends, is billed at half price. Context is **1M tokens**, max output **384K**, and the concurrency limit is 2,500. It supports thinking and non-thinking modes, tool calls, JSON output, vision, and both OpenAI- and Anthropic-format endpoints.

That pricing makes 1214 an obvious candidate for the **executor** slot in a planner/executor setup, where a stronger model plans and a cheap one does the routine edits and tool calls.

## Computer use: where it runs

DeepSeek's guide supports **macOS 14+ and Windows 11 x64**. WSL isn't supported, and a locked screen or a Windows UAC prompt stops the agent. There are three ways in:

- **DeepSeek Harness (DSH):** turn on Computer use under Plugins. On macOS, also grant Accessibility and Screen Recording.
- **Codex:** re-run DeepSeek's Codex setup script, pick `deepseek-flash`, then type `@computer` and describe the task.
- **Other apps** with built-in computer use, such as Cua Driver, by pointing them at `deepseek-flash`.

```bash
# Same call as before: the alias now resolves to V4.1-Flash-1214
curl https://api.deepseek.com/chat/completions \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-flash", "messages": [{"role": "user", "content": "List the failing tests in this log"}]}'
```

As with any agent that can click on your desktop, start with a test account and approve apps one at a time.

## Self-hosting

The weights and code are **MIT-licensed**, so commercial use and fine-tuning are allowed. The V4.1-Flash model card describes a 40-layer causal encoder-decoder MoE with **552B backbone parameters**, 384 routed experts plus one shared per layer (6 routed per token), and a **196B Engram** conditional memory. It activates **8B parameters per token in prefill and 16B in decode**, and FP4 KV caching brings the global cache to **890 bytes per token**.

The small active count keeps serving costs low, but the full model is still large. MarkTechPost cites a vLLM recipe listing about 614 GB of VRAM minimum, which means something like one 8×H200 node. DeepSeek recommends temperature 1.0 and top_p 1.0, and ships `deepseek-recipe`, a Rust library with Python bindings, for its prompt format.

## What to do

- **Re-run your evals** if anything routes to `deepseek-flash`. The model behind the name changed, and tool-calling patterns (now parallel) may break harnesses that assume one call per turn.
- **Try it as an executor** behind a stronger planner. At $0.15 / $0.60 off-peak it's one of the cheapest models in its class with a 1M context.
- **Don't trust OSWorld comparisons blindly.** Four of the six columns use the offline subset, and two use official reports.
