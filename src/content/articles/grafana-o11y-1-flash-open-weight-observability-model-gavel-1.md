---
title: "Grafana O11y-1 Flash: an Apache 2.0 Observability Model You Run Yourself, Plus Gavel-1 to Grade Your Agents"
subtitle: "Grafana Labs released a 27B LoRA fine-tune of Qwen3.8-27B that drives dashboards, PromQL/LogQL queries and incident investigations through the Grafana MCP server, and a family of small open 'decision models' that judge whether an AI agent actually did what the user asked."
pubDate: 2026-12-11
category: "ai"
tags: ["Grafana", "Open Weights", "Observability", "MCP", "Qwen", "LLM-as-Judge", "Agents", "vLLM"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/grafana-o11y-1-flash-open-weight-observability-model-gavel-1.webp"
coverAlt: "Soft Risograph-style illustration of a quiet observatory room with a wall of small framed charts and gauges, a single drafting table holding a brass magnifier, and a small wooden gavel resting on a ledger beside it"
coverCaption: "Illustration by TechPulse Editorial · One instrument to read the charts, another to check the reading."
tldr:
  - "Grafana Labs released Grafana O11y-1 Flash on December 10, 2026: a 27B vision-language model, LoRA fine-tuned from Qwen3.8-27B, with BF16 and FP8 weights on Hugging Face under Apache 2.0."
  - "It's trained on 11,976 synthetic assistant turns from Grafana Assistant's own evaluation runs, and built to pair with the open-source Grafana MCP server for dashboards, Prometheus/Loki/Tempo queries and incident investigation."
  - "On o11y-bench 1.1 it solves 52 of 64 tasks in all three attempts (81.3% Pass^3), against 41/64 for the best published Qwen3.8-27B run. Grafana says the two ran on different providers, so this isn't an isolated measurement of the fine-tune."
  - "It's self-hosted only: not in Grafana Cloud, not used by Grafana Assistant. The FP8 checkpoint is about 30.9 GB on disk, so plan for a workstation- or datacenter-class GPU."
  - "Grafana Gavel-1 is a family of decision models that score agent conversations as fail/partial/pass. The 5B Flash and 2B Nano are Apache 2.0 open weights (24 GB / 12 GB GPU to start). The full Gavel-1 is in Grafana Cloud private preview and replaces Claude Haiku 5.5 as Grafana's eval model."
sources:
  - label: "Grafana Labs blog — Introducing Grafana O11y-1 Flash: an open weight model for OSS observability"
    url: "https://grafana.com/blog/introducing-grafana-o11y-1-flash/"
  - label: "Hugging Face — grafanalabs/o11y-1-flash model card"
    url: "https://huggingface.co/grafanalabs/o11y-1-flash"
  - label: "Grafana Labs blog — Introducing Grafana Gavel-1"
    url: "https://grafana.com/blog/introducing-gavel-1/"
  - label: "Grafana Labs press release — specialized open weight and decision models for observability"
    url: "https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/"
---

Most "AI for observability" features send your telemetry to someone else's model. Grafana Labs' December 10 release goes the other way: **O11y-1 Flash** is an open-weight model you host next to your LGTM stack (Loki, Grafana, Tempo, Mimir), and **Gavel-1** is a set of small judge models for checking whether your agents' answers hold up.

## What O11y-1 Flash is

It's not a new foundation model. Grafana took **Qwen3.8-27B**, a 27B vision-language model, and trained a **LoRA adapter** (rank 16) on the language side, leaving the vision components frozen. The adapter covers both the full-attention projections and the Gated DeltaNet layers. The training set is **11,976 assistant-turn examples** (408 with image input), pulled from complete Grafana Assistant sessions on internal evaluation tasks with synthetic data. Grafana says no customer data, support tickets or public repos were used. Training ran one epoch on 6× B200 at a 131,072-token training context. Two KL terms against the frozen base kept the model from drifting.

The weights come in **BF16 and FP8, under Apache 2.0**, the same license as the base. The intended loop:

- an inference server (the model card ships a tested **vLLM 0.33.0** command with Qwen3 reasoning and tool-call parsers, MTP speculative decoding and a 262,144-token max length),
- any MCP-capable agent runtime (Grafana's demo used **Pi**),
- the open-source **Grafana MCP server**, which exposes dashboard search and edit, PromQL/LogQL/TraceQL queries, Grafana Incident and alerting tools,
- a **narrowly scoped service account**, because the model can write dashboards.

The target jobs are discovering data sources, drafting and fixing dashboards, querying telemetry, investigating incidents across metrics, logs and traces, and recovering from tool errors. In Grafana's own example, a one-line request to "research what services and signals exist" for an ML service produced a first-draft dashboard. A few panels showed "no data," and a follow-up fixed them.

## The benchmark, with its caveats

On **o11y-bench 1.1** (64 tasks across dashboards, Grafana API, investigations, Loki, Prometheus and Tempo), Grafana uses a strict metric: a task counts only if it passes **all three attempts**.

| Configuration | Pass^3 | Pass@3 |
| --- | --- | --- |
| Qwen3.8-27B, low effort (best published) | 41/64 (64.1%) | 61/64 |
| Qwen3.8-27B, high effort | 39/64 (60.9%) | 56/64 |
| O11y-1 Flash, medium effort | 47/64 (73.4%) | 64/64 |
| O11y-1 Flash, high effort | 52/64 (81.3%) | 63/64 |

Trace tasks doubled (10/13 vs 5/13), and investigations reached 10/11. Against the December 4 leaderboard snapshot, 81.3% would tie the published Pass^3 of Kimi K3, Mistral Large 4.0, GLM-5.3 and DeepSeek V4.1 Flash, and rank #2 among open-weight configurations behind Muse Spark Open (85.9%). General scores stay level with the base: IFBench 79 vs 79.5, HLE 30.2 vs 30.8.

Grafana is unusually candid about the limits. The fine-tune ran on Fireworks and the base on OpenRouter, so this is an end-to-end comparison, not a clean measurement of the weights. Four previously solid tasks dropped to 2/3, and `incident-triage` fell to 0/3 at high effort. All grading used Claude Haiku 5.5. The FP8 checkpoint hasn't had a full benchmark run yet. Because the benchmark and the run artifacts are public, you can rerun it yourself.

## Running it

The FP8 checkpoint is **about 30.9 GB on disk**, and Grafana notes that's not a minimum memory figure: KV cache and concurrency come on top. Its hands-on setup used a workstation-class GPU, and the demo ran BF16 on a B200. A 24 GB consumer card won't hold FP8 with useful context. Hugging Face lists two community quantizations, which Grafana hasn't benchmarked.

The model is for **research and development**. It isn't in Grafana Cloud, Grafana Assistant doesn't use it, and the card says outright that it "can produce incorrect queries, misinterpret telemetry, or draw unsupported conclusions." Keep write approvals in the surrounding system, not in the model.

## Gavel-1: a judge for your agents

The second release is aimed at a different failure: agents that answer confidently, look finished and are wrong, without ever throwing an error. **Gavel-1** reads an agent conversation and returns the likelihood that the agent failed, partly succeeded or passed. You then choose the confidence threshold that sends a session to a human.

| Model | Base | Availability |
| --- | --- | --- |
| Gavel-1 | Perplexity Decider 1.3 | Grafana Cloud Agent Observability, private preview |
| Gavel-1 Flash (5B) | Decider Flash 1.3 | Open weights, Apache 2.0 (~24 GB GPU to start) |
| Gavel-1 Nano (2B) | d3-nano | Open weights, Apache 2.0 (~12 GB GPU to start) |

Grafana previously used **Claude Haiku 5.5** as its online-eval judge. On its internal JudgeBench (94 tasks), Gavel-1 scored **88.2 vs 66.0**, and **90.7 vs 50.3** on the hardest "looks finished but isn't backed up" sessions, at under a quarter of the cost per session and more than 4× the speed. JudgeBench is internal and can't be reproduced, so Grafana suggests testing Flash and Nano on your own labelled sessions and checking both missed failures and false alarms.

## Why it matters

These are two practical patterns for teams building agents. First, a **small domain fine-tune plus an MCP server** can match much larger general models on a narrow, tool-heavy job, and keep sensitive telemetry inside your network. Second, **evaluating agents at production volume** needs a cheap judge you can run on every session. A frontier model you pay per call for doesn't scale to that. If you already run Grafana OSS, O11y-1 Flash is worth an afternoon of testing against o11y-bench and your own dashboards.
