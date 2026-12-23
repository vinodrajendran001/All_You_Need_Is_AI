---
title: "AIGC-Singularity's Singularity V3 Rewires MiniMax-H3 for Combat and Cinematic Dialogue"
source: "https://alphasignal.ai/model/aigc-singularity-s-singularity-v3-rewires-minimax-h3-for-combat-and-cinematic?utm_campaign=56738ebdaf9afb23&utm_source=newsletter"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-22
created: 2026-12-23
description: "Singularity V3 fine-tunes MiniMax-H3 ref2va for combat motion and dialogue audio sync, gaining +0.58 motion and losing -0.42 reference consistency."
tags:
  - "clippings"
---
**2 of 3 free Pro articles left.** Pro has no limit. [Upgrade](https://alphasignal.ai/pricing)

[AlphaSignal](https://alphasignal.ai/company/alphasignal)

![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/d9f4c1b4-1a2a-42d3-8967-89a275f60000/w1440)

Set AI source

Copy page

[Model](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3?utm_source=alphasignal) [Repo](https://github.com/comfyanonymous/ComfyUI?utm_source=alphasignal)

## Takeaways

- Minimax-H3 Singularity V3 is a community fine-tune for reference-to-video with audio, [available on Hugging Face](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3?utm_source=alphasignal)
- Three core changes: Gaussian-blurred reference training, selective ref2va and fl2va weight merge, layer-wise QKV tuning
- Outscores baseline ref2va by +0.17 overall, with +0.58 on motion and +0.50 on aesthetics
- Loses ground on reference consistency (-0.42) and temporal stability (-0.33) versus baseline
- Supports 1 to 9 reference images, 1 to 3 audio clips, and multi-shot prompts up to 21 shots
- Runs through existing [ComfyUI](https://github.com/comfyanonymous/ComfyUI?utm_source=alphasignal) workflows for MiniMax-H3 ref2va at 1920x1088

AIGC-Singularity and Dataify have released [Singularity V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3?utm_source=alphasignal), a community fine-tune of [MiniMax](https://alphasignal.ai/company/minimax_ai) -H3 designed for fight choreography, moving cameras, multi-character scenes, and dialogue with synchronized audio. The model combines selected layers from MiniMax’s `ref2va` and `fl2va` checkpoints while retaining compatibility with existing MiniMax-H3 workflows in ComfyUI.

The release gives developers a specialized alternative to the base `ref2va` model. Its reported gains center on motion, visual quality, and audio synchronization, while reference fidelity and temporal stability decline. The weights use the MiniMax-H3 Community License, whose terms govern redistribution and commercial use.

## Three Targeted Changes

MiniMax-H3 provides the underlying video-generation architecture, while Singularity V3 changes its training inputs, layer composition, and attention weights. The authors describe three main modifications.

1. **Blurred reference inputs:** Gaussian blur was applied to reference images during training. This reduces reliance on fine texture and encourages the model to use silhouettes, composition, and prompt context when handling low-resolution screenshots or soft photographs.
2. **A selective checkpoint merge:** Blocks 0 through 24 remain from `ref2va`. In blocks 25 through 49, the query, key, and value projections, output projections, and multilayer perceptron components come from `fl2va`. These attention projections control which features the model searches for, matches, and passes forward during generation.
3. **Layer-specific QKV tuning:** Separate weights target general concepts, combat and motion, and high-dynamic-range image quality. Motion tuning emphasizes key projections and modulation deltas, while image-quality tuning concentrates on selected query and key shifts plus value projections in the middle and deeper layers.

The quantized checkpoints were merged through raw tensor-byte transfer without another quantization pass. This preserves the existing INT4 or INT8 encodings and avoids recalibration, provided the source tensors use compatible shapes and layouts.

## Training for Cuts, Combat, and Speech

The team trained Singularity V3 with AI-TOOLKIT using mechanisms described as Contrastive Guidance and Training Adapters. Training began with a shifted timestep schedule focused on motion behavior, then moved to a linear schedule with a lower learning rate for materials, lighting, and style refinement.

Each training sample could combine several visual and audio references, allowing the model to learn interactions that single-image datasets rarely capture. The dataset included:

- One to nine reference images per sample
- One to three reference audio clips per sample
- Multi-shot sequences with prompts aligned to cut timestamps
- Sequences containing as many as 21 shots
- Urban realism, historical costume drama, xianxia fantasy, 3D animation, and 2D anime
- Solo movement, two-person interaction, close-quarters combat, melee weapons, visual effects, and dialogue

## Motion Gains, Continuity Costs

The authors evaluated six cases across six dimensions using an automated judge identified as Gemini 4 Hydrogen. Singularity V3 recorded four wins, two ties, and no losses against the base `ref2va` checkpoint, with a reported overall mean improvement of 0.17.

| Reported metric | Change from `ref2va` | Practical effect |
| --- | --- | --- |
| Motion quality and dynamics | +0.58 | More energetic movement and action pacing |
| Aesthetics and visual quality | +0.50 | Stronger lighting, materials, and overall rendering |
| Audio quality and AV sync | +0.42 | Closer alignment between speech, sound, and visible action |
| Physical structure and temporal stability | \-0.33 | Higher risk of geometry changes or frame-to-frame instability |
| Reference consistency | \-0.42 | Weaker retention of clothing patterns, props, and scene details |
| Overall mean | +0.17 | Net gain across the reported evaluation |

The small, author-run benchmark provides directional evidence, and broader independent testing remains open. Production teams should pay particular attention to logos, weapon geometry, garment details, landmarks, and props that must persist across shots.

## Where the Model Fits

Singularity V3 targets cinematic short-form generation built around combat, camera movement, dialogue, and reference voices. Examples on the model card include a 15-second mech transformation, a rainy pavilion conversation in a Chinese costume-drama setting, and a xianxia duel with magical effects. The showcased outputs use a resolution of 1920 by 1088 and retain generated audio tracks.

| Project priority | Likely choice | Reason |
| --- | --- | --- |
| Combat, camera motion, or expressive action | Singularity V3 | Reported motion and dynamics gains |
| Dialogue with reference audio | Singularity V3 | Reported improvement in audio quality and synchronization |
| Exact clothing, logo, prop, or landmark retention | Base `ref2va` | Stronger reference consistency in the reported evaluation |
| Long sequences with strict geometry continuity | Test both checkpoints | Singularity V3 scored lower on temporal stability |

## Run Controlled Comparisons

Developers can load the checkpoint through [ComfyUI](https://github.com/comfyanonymous/ComfyUI?utm_source=alphasignal) workflows that already support MiniMax-H3 `ref2va`. The authors recommend several prompt and evaluation practices:

- State the intended visual style explicitly.
- Describe multi-shot sequences in chronological order.
- Give each character a clear label and screen position.
- Keep references, prompts, seeds, frame counts, samplers, and scheduler settings fixed during checkpoint comparisons.
- Inspect continuity frame by frame when clothing, weapons, text, or props must remain stable.

Local hardware requirements depend on checkpoint precision, frame count, resolution, and the surrounding ComfyUI graph. H3-class video generation carries substantial memory and compute costs, so teams should validate the model at reduced resolution and duration before attempting the showcased 1920-by-1088 outputs.

## A Reusable Merge Recipe

Singularity V3 also documents a method for specializing a large video model through selective layer replacement and narrow attention tuning. That recipe gives researchers a concrete starting point for exploring motion, audio, or rendering specializations without repeating a full base-model training run. Its benchmark results also define the central tradeoff clearly: stronger action and presentation can reduce identity, geometry, and cross-shot continuity.