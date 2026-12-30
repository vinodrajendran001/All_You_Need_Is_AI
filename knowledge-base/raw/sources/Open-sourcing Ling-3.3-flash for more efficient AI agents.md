---
title: "Open-sourcing Ling-3.3-flash for more efficient AI agents"
source: "https://developer.ant-ling.com/en/blogs/ling-3.3-flash?utm_source=tldrai"
author:
published: 2026-12-26
created: 2026-12-30
description: "Ling-3.3-flash raises its Intelligence Index score from 30 to 41 while using 27% fewer output tokens per task. Nine demos show how it builds 3D scenes, turns designs into interactive apps, and works across tools."
tags:
  - "clippings"
---
![Animation from an interactive page built by Ling-3.3-flash](https://mdn.alipayobjects.com/ming_chat/afts/img/ZYnAQbEnO1wAAAAAgFAAAAgAwhqIAQFr/original)

Animation from an interactive page built by Ling-3.3-flash

*Ling-3.3-flash generated the editable web page behind this animation.*

## How much work can a Flash model do?

An agent fixing a bug, reviewing a contract, or building a 3D prototype needs to finish the job within a reasonable time and budget. With each generation of Flash, we aim to let developers tackle more demanding tasks and serve more users on the same hardware.

Today we’re releasing **Ling-3.3-flash**, an open-source multimodal language model with a native **1M-token context window**.

- **Better results with fewer tokens.** From Ling-3.1-flash through Ling-3.3-flash, the model size has stayed at about 560B parameters, with 25B active per token. Compared with Ling-3.2-flash, the Artificial Analysis Intelligence Index score rose from **30 to 41**. Average output per task fell from 267,000 to 195,000 tokens, a **27% reduction**.
- **Higher throughput on long inputs.** In code generation tests with 128K to 256K input tokens, peak request throughput reached **2.75 times** that of the previous model on the same hardware under the same latency constraints.
- **More ways to use agents at work.** Ling-3.3-flash can write code for interactive 3D prototypes, websites, and animated shorts. It can also use professional software to organize assets, revise designs, and review documents.

## How agents perform on complex tasks

Ling-3.3-flash gained 11 points on the [Artificial Analysis Intelligence Index v5.1.1](https://artificialanalysis.ai/methodology/intelligence-benchmarking) . Large-scale reinforcement learning helped the model complete tasks with fewer output tokens.

![Ling-3.3-flash scores 41 on the Artificial Analysis Intelligence Index](https://mdn.alipayobjects.com/ming_chat/afts/img/wQ_QTLtOd2AAAAAAYQAAAAgAwhqIAQFr/original)

Ling-3.3-flash scores 41 on the Artificial Analysis Intelligence Index

On AA-Omniscience v1.1, accuracy rose from 31.8% to 34.0%. The **hallucination rate fell from 34.7% to 20.8%**, a relative reduction of 40%.

On [AutomationBench-AA v1.5](https://artificialanalysis.ai/evaluations/automationbench-aa) , which tests enterprise workflows, average goal completion rose from **54.5% to 78.7%**, a gain of 24.2 percentage points. Accuracy on HLE-Diamond rose from 18.5% to 37.1%. On Terminal-Bench-Science 0.1, the model completed 39% of scientific workflows, up from 19.5%.

For coding agents, task completion rose from 35.4% to 61.1% on Terminal-Bench 4.1 and from **17.4% to 23.9%** on [FrontierCode-AA](https://artificialanalysis.ai/evaluations/frontiercode-2-0) , which tests open-source repository maintenance. We also saw gains on cybersecurity and repository-wide development tasks that require sustained planning and execution.

The table compares Ling-3.3-flash with other models across coding, agent tasks, scientific reasoning, and vision-language benchmarks.

![Detailed benchmark results by model and task](https://mdn.alipayobjects.com/ming_chat/afts/img/dgiJTbOIK1gAAAAAgCAAAAgAwhqIAQFr/original)

Detailed benchmark results by model and task

## Designing the model and inference engine together

We studied the sequence lengths that agents encounter during prefill and decoding on long tasks. We then revised the architecture, training process, and inference engine to improve long-context performance while keeping the parameter count fixed.

We replaced the MLA layers in Ling-3.2-flash with compressed sparse attention (CSA). Each block now contains **seven KDA layers and one CSA layer**. The indexer compresses sequences **4 to 1**, and dedicated CUDA kernels speed up sparse attention. We also expanded mid-training and extended the training context window as we introduced sparse attention.

![Ling-3.3-flash architecture with 63 KDA layers and 9 CSA layers](https://mdn.alipayobjects.com/ming_chat/afts/img/RasbT6B1_58AAAAAWpAAAAgAwhqIAQFr/original)

Ling-3.3-flash architecture with 63 KDA layers and 9 CSA layers

In the inference engine, we improved parallel execution for sparse attention, fused KDA operators, and optimized MoE expert routing. We used W4A8 precision during post-training and trained a DSpark module for speculative decoding.

Together, these changes delivered the 2.75× peak throughput improvement on long code generation tasks. On eight H20-3E GPUs, average single-request generation speed exceeded 250 tokens per second at all six test lengths from 20K to 1M tokens.

## Nine demos across development, design, and office work

### Building interactive 3D scenes in code

A description can be enough to start testing how a game feels or how a machine moves. Ling-3.3-flash writes code for the geometry, materials, and interactions.

#### 01 Playable shooting, racing, and parkour prototypes

Try aiming at the docks, steering through a mountain turn, or timing a jump. Ammunition, speed, and scores change in real time as the player moves.

<video controls="" aria-label="Playable shooting, racing, and parkour prototypes" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/AgAnQYRCQREAAAAAgPAAAAgAwhqIAQFr"></video>

#### 02 Exploring the Forbidden City and moving machinery

The camera travels from a wireframe of the palace complex to the glazed tiles and plaque of the Hall of Supreme Harmony. Other scenes show a robot’s joints moving and a rocket’s landing legs unfolding.

<video controls="" aria-label="Exploring the Forbidden City and moving machinery" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/yLyEQbjwhrAAAAAAgJAAAAgAwhqIAQFr"></video>

### Turning a visual reference into an application

Starting from a poster, design mockup, or concept image, Ling-3.3-flash reconstructs the layout and spatial relationships, then writes code for interactions that suit the scene.

#### 03 Interactive menus, star maps, and sailing routes

Inspect a burger layer by layer, select a nebula, or choose an island and watch a sailboat follow the route to its destination.

<video controls="" aria-label="Interactive menus, star maps, and sailing routes" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/_0v4T7g18LcAAAAAgEAAAAgAwhqIAQFr"></video>

#### 04 From a town made of yarn to a coastal racetrack

Walk along a wool path, tap a blossom to scatter its petals, or touch a crystal butterfly to set its wings in motion. In the final scene, drift around a seaside bend at dusk.

<video controls="" aria-label="From a town made of yarn to a coastal racetrack" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/X1HdRbyF9aIAAAAAgKAAAAgAwhqIAQFr"></video>

### Code2Video and the timing of motion, camera work, and sound

Ling-3.3-flash translates a description of a scene into code that determines when each object appears, how it moves, and how the camera follows it.

#### 05 A valley folded from a single sheet of paper

For the opening of a paper art exhibition, the camera needs to show the creases in a sheet of paper and the depth of an entire valley. The model uses paper textures and soft shadows to separate mountains, trees, and houses. The camera follows a river toward an arched bridge, catches an origami fox mid-leap, and pulls back to reveal a hot-air balloon above the valley.

<video controls="" aria-label="A valley folded from a single sheet of paper" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/lhsRSK6kChgAAAAAgFAAAAgAwhqIAQFr"></video>

#### 06 Kinetic typography on the beat

In a motion designer’s portfolio, eight bars of original music at 128 BPM drive eight animated sequences. Three colored layers spell “COLOR,” “RHYTHM” bounces with the beat, and 24 strips slide together to form the signature “LING.”

<video controls="" aria-label="Kinetic typography on the beat" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/je4sTYJdhM8AAAAAgBAAAAgAwhqIAQFr"></video>

### Working across editorial, design, and legal tools

The model can read application interfaces, move between tools, and revise its work in response to feedback. When reviewing documents, it can show the evidence behind each finding.

#### 07 Selecting and crediting photos for Wild Places

The agent selects coastal and mountain photographs in PhotoPrism for issue 14, then switches to SiYuan to record the photographers and sources for editorial review.

<video controls="" aria-label="Selecting and crediting photos for Wild Places" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/BNa3QJgFrAkAAAAAgGAAAAgAwhqIAQFr"></video>

#### 08 Nine festival posters from one portrait

The agent produces nine editable layouts from the same portrait. Once the user picks a direction, it swaps the portrait, adjusts the typography, and previews the poster on a brick wall, a curved lightbox, and a bus shelter.

<video controls="" aria-label="Nine festival posters from one portrait" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/BC03Q5WIzxwAAAAAgGAAAAgAwhqIAQFr"></video>

#### 09 A preliminary compliance review

Before a UK cashback campaign launches, a legal team needs to compare the proposal with licensing terms and regulatory requirements. The agent identifies seven points for review and quotes the relevant clauses, explaining how each applies.

<video controls="" aria-label="A preliminary compliance review" src="https://gw.alipayobjects.com/v/ming_chat/afts/video/MqeBQbkd-eEAAAAAgFAAAAgAwhqIAQFr"></video>

*The report in this demo has been redacted.*

## What we’re working on next

**Verifying code changes.** We want agents to trace calls and data dependencies across files, identify affected modules, write boundary tests, and revise patches as regression tests uncover problems.

**Checking evidence across documents.** We’re working on linking conclusions to specific passages or table cells, aligning charts and footnotes across pages, and checking that calculations and assumptions agree.

**Calibrating confidence.** We want the model to retrieve and cross-check more information when evidence is weak and to distinguish verified facts from tentative conclusions when sources conflict.

## Try Ling-3.3-flash

Try the model in [Ling Studio](https://chat.ant-ling.com/chat) or follow the [API quickstart](https://developer.ant-ling.com/en/docs/getting-started/quickstart/). See [pricing](https://developer.ant-ling.com/en/docs/models/price/) for token rates.

### Download and deploy

Ling-3.3-flash supports text output of up to **1M tokens**. Download the weights and see deployment instructions on [Hugging Face](https://huggingface.co/inclusionAI/Ling-3.3-flash) or [ModelScope](https://modelscope.cn/models/inclusionAI/Ling-3.3-flash) .

The model also supports T-Head’s Zhenwu AI chips, which serve production traffic for Ant Group applications including Ant Afu and LingGuang.

[**Ling-Harness**](https://github.com/inclusionAI/Ling-Harness) is open source and integrates with existing code repositories and test workflows.

ReleaseEngineering