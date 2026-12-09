---
title: "Nano Banana 3: Google's Image Model Now Does Layers, Transparent PNGs and Editable SVG"
subtitle: "Google's new image model can split a flat picture into layers, isolate one object for editing, output transparent backgrounds, and return layered SVG with live text through the API. API pricing stays at Nano Banana 2.1 levels."
pubDate: 2026-12-09
category: "ai"
tags: ["Google", "Gemini", "Nano Banana 3", "Image Generation", "Gemini API", "SVG", "Generative AI"]
readingTime: "4 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/google-nano-banana-3-layers-transparency-svg.webp"
coverAlt: "Soft Risograph-style illustration of four translucent paper sheets floating apart like layers, holding a hill, a sun disc, a plain sheet and a small house"
coverCaption: "Illustration by TechPulse Editorial · One picture, pulled apart into the pieces you actually want to edit."
tldr:
  - "Google released Nano Banana 3 on December 8, 2026. It rolls out globally across the Gemini app, Search, Google Flow, Antigravity, the Gemini API (paid tier) and AI Studio."
  - "New features: isolate and edit one object by tap, sketch or prompt; split a flat image into background, object and text layers with hidden areas filled in; transparent backgrounds; recolor by hex code; restyle text by naming a font."
  - "Through the API you can request SVG output: a layered file with live, editable text and scene-aware effects, so copy changes don't need another model call."
  - "Pricing is unchanged from Nano Banana 2.1: $0.034 per 1K image on Google Cloud, or $1.50 per million input tokens and $30 per million image output tokens on the Gemini API, according to Ars Technica."
  - "Every output carries a SynthID watermark and C2PA Content Credentials."
sources:
  - label: "Google — Introducing Nano Banana 3"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
  - label: "Google Cloud Blog — Introducing Nano Banana 3: Precision and control over every image, at enterprise scale"
    url: "https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3"
  - label: "Ars Technica — Google unveils Nano Banana 3 image model supporting transparency and layers"
    url: "https://arstechnica.com/ai/2026/12/google-unveils-nano-banana-3-image-model-supporting-transparency-and-layers/"
---

Most image models make you regenerate the whole picture to change one detail. Nano Banana 3 lets you edit a single element instead. For developers, the interesting parts are the transparent output and the API's layered SVG.

## What's new

- **Object isolation.** The model finds the pixel boundary of an object from a tap, a doodle or a text description, and edits only that object. Everything else stays as it was. Google Cloud adds that you can also pass a mask.
- **Layers from a flat image.** Ask it to split an image into background, objects and text. It fills in what was hidden behind each piece, so you can move or swap one layer without touching the others.
- **Transparent backgrounds.** Ars Technica notes this is a first for Google's image models. Ask for transparency and you get a PNG, which works for stickers, icons, product cutouts or pulling a subject out of a photo.
- **Exact color and font control.** Recolor an object with a hex code, or restyle text by naming a font.
- **SVG output (API and Flow).** Ask for SVG and you get a layered vector file with **live text**. You can rewrite, restyle or localize copy without another model call. Google says shadows, reflections and labels on curved surfaces update as you edit.

It also improves on the older features: better consistency across multi-turn edits and for characters and products, sharper text rendering and in-image translation, a consistent style from multiple reference images, and native 1K and 2K output that can be upscaled to 4K and 8K.

Ars Technica points out that Google has dropped the Gemini lineage naming (Nano Banana 2.1 was "Gemini 3.1 Flash Image") and won't confirm whether this is a Gemini 4 model. Google only says it is "built on Gemini's core intelligence."

## Where you can use it

- **Developers:** Gemini API paid tier, Google AI Studio (with a paid key or an AI Pro/Ultra subscription) and Google Antigravity.
- **Enterprise:** generally available in Gemini for business via the API, with Standard, Priority, Provisioned Throughput, Batch and Off-peak options. Google Cloud says an Interactions API keeps multi-turn editing sessions on the server and can save results straight to Cloud Storage.
- **Consumer and creative tools:** the Gemini app, Search, Gemini Notebook, Google Flow, and Google Pics and Workspace for paid tiers. Partner integrations are rolling out in Adobe, Figma Weave, Comfy and Unreal Engine.

## Pricing

Google kept the price the same. Google Cloud lists **$0.034 per image at 1K**, the same as Nano Banana 2.1. Ars Technica reports Gemini API pricing of **$1.50 per million input tokens and $30 per million image output tokens**. Google says the model is about as efficient as the previous one, so consumer limits haven't changed either.

## Why it matters for builders

If your app generates marketing assets, product shots or UI mockups, you can drop a lot of post-processing: no separate background-removal step, no re-prompting the whole scene to fix a label, and copy you can translate inside an SVG without new inference. The workflow becomes "generate once, then make small edits."

There's a catch. Layer splitting and SVG output are new features, so test them on your own assets before you build around them. Google's examples are vendor demos, not independent evaluations.

## Provenance

Every image Nano Banana 3 generates or edits carries Google's **SynthID** watermark and **C2PA Content Credentials**. You can check them in the Gemini app, Google Search, Gemini in Chrome, or the SynthID Detector.
