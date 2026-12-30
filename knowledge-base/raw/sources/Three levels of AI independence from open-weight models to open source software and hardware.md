---
title: "Three levels of AI independence: from open-weight models to open source software and hardware"
source: "https://optimizedbyotto.com/post/three-levels-of-ai-independence/?utm_source=tldrnewsletter"
author:
  - "[[Otto Kekäläinen]]"
published: 2026-12-29
created: 2026-12-30
description: "Large language models and the AI boom that followed are now present everywhere. Some are inspired by the possibilities they bring, while others are terrified. I think it is justified to have a skeptical stance, but refusing to use AI at all isn’t really practical. Instead, we should find and promote good ways to use AI.\n"
tags:
  - "clippings"
---
Large language models and the AI boom that followed are now present everywhere. Some are inspired by the possibilities they bring, while others are terrified. I think it is justified to have a skeptical stance, but refusing to use AI at all isn’t really practical. Instead, **we should find and promote good ways to use AI**.

## The risks the AI labs don’t warn about

The frontier AI labs frequently promote stories about “rogue AI” and “unaligned” behavior. These spectacular stories about emerging god-level capabilities in their new models seem to stem more from their need to promote themselves than from a desire to highlight the actual immediate and concrete risks.

Personally, I am concerned about how widespread AI use could potentially lead to atrophy in the brains of the humans using it. Sure, smart people who enjoy learning new things will benefit from the personal tutoring AI can offer, but the less eager ones will just get [yet another way to avoid exercising their own capabilities](https://optimizedbyotto.com/post/why-open-source-projects-ban-ai/#information-asymmetry). **The more capable the AI models are, the higher the risk of centralization of power and incentives that corrupt it.**

A lot of people are likely to choose laziness and convenience for short-term gains that sacrifice long-term human progress, both on an individual level, sabotaging their personal growth, and on a societal level, in ways that might set back whole civilizations.

## Three levels of independence

At the same time, I do use AI myself, and I don’t think there is a way back to the previous era no matter how dire the risks are. As the saying goes, the cat is out of the bag. What we should aim for instead is to promote good and responsible use of AI, both in theory and practice.

| Level | What you do | Effort | Cost | What you gain |
| --- | --- | --- | --- | --- |
| 1: Open-weight models | Use open-weight models, for example through a hosted service | Low: attainable for anyone | An affordable service fee | Freedom to switch models, and habits that aren’t tied to a closed ecosystem |
| 2: Open source software | Run your AI tools on Linux with an open harness and chat app | Medium: some time spent testing software | Mostly your time | No vendor lock-in, and software you can customize |
| 3: Open hardware | Run the AI on your own open hardware | High: essentially maintaining your own Linux server | Buying the device, plus your time | Full control, with everything local and usable offline |

### Level 1: Use open-weight models

The first and obvious step is to use open-weight models. As evidenced by [numerous](https://www.ai-leaderboard.dev/intelligence_index) [benchmarks](https://dashboard.safe.ai/), **the best open-weight models are [not far behind the closed frontier models](https://optimizedbyotto.com/post/ai-models-plateaued-or-not/)**, and there is little reason not to use them and support the open-weight labs.

The most performant open-weight models such as DeepSeek, Kimi, GLM, Qwen, Muse and Mistral allow anyone to legally download a copy of the neural network (weights) and associated files. Anyone can run them with the right hardware, and a lot of third-party companies offer them as a service for anyone to use at affordable prices. For example, in Finland, [Aivantage.fi](https://aivantage.fi/), [which I co-founded](https://optimizedbyotto.com/post/founding-aivantage-sovereign-ai/), offers open-weight models to business customers. Worldwide, some of the best-known ones are [OpenRouter.ai](https://openrouter.ai/), [Venice.ai](https://venice.ai/) and [Inferact](https://inferact.ai/).

There are also models that are a bit less capable but even more open. For example, Allen AI has gone beyond just open weights and also publishes the full training pipeline so anyone can, in the spirit of open science, easily use the same pipeline to customize or train new models.

Using an open-weight model is not just about getting the same capability at a better price. **Using exclusively one model will teach you to work in a specific way and create lock-in through habit.** If you only use closed models, you will end up getting tangled in their ecosystem. With openness comes freedom to have more variety and capability for different kinds of use cases. And even if you do find yourself always using the same model, as long as it is open, at least your workflows gravitate towards being optimized for something that is open and can’t easily turn that habituation against you.

### Level 2: Run and promote open source software

I have [promoted open source software my whole career](https://optimizedbyotto.com/post/full-time-open-source-developer/) and the [same reasons to rely on it](https://optimizedbyotto.com/post/reasons-to-stop-using-mysql/#open-source-is-more-than-ideology-it-has-very-real-effects-on-software-security-and-sovereignty) still apply — and even more so — in the context of artificial intelligence systems. Previously, regular users benefited from open source software by avoiding vendor lock-in and exploitative license fee schemes, but the ability to modify and create your own custom versions was restricted to the most knowledgeable software engineers capable of jumping into any code base. **You can easily point modern LLMs at any piece of software and ask them to customize it for you, even if you don’t know how to program at all.**

The majority of the closed AI labs promote their own closed source software to their users, trying to achieve a double lock-in to both the models and all the software harnesses around them. To keep as much as possible under your own control, run your software on Linux, use one of the open harnesses like Pi, OpenCode, OpenClaw or Hermes, and find your own favorite chat app like LibreChat, AnythingLLM, Jan and so forth — there is certainly no lack of options!

### Level 3: Buy and build on open hardware

You can start running AI locally on the computer you already have. Open source tools such as [Jan](https://www.jan.ai/), [Ollama](https://ollama.com/), [llama.cpp](https://github.com/ggml-org/llama.cpp) and similar make it possible to run small models on your current hardware. However, to get reasonable performance on a large language model (LLM), specialized or latest generation hardware is needed.

**There is no cloud — only other people’s computers.** For full control you need to run AI on your own hardware, and preferably open hardware that has a wider pool of producers and where you have the legal right to make your own versions too.

## My RISC-V device running Linux and Qwen4

The open hardware space does not yet have that many options, but it is evolving. Personally, I have been experimenting with the [DC-ROMA RISC-V Mainboard III](https://store.deepcomputing.io/products/dc-roma-risc-v-mainboard-iii-for-framework-laptop-13), a RISC-V AI system based on the [SpacemiT K3 processor](https://optimizedbyotto.com/post/buying-spacemit-k3-risc-v-ai-cpu/) that is advertised at up to 60 TOPS of AI performance (INT4, sparse). In practice I have been able to run Qwen4-35B-A3B on it. It is not blazing fast, but the device has a small form factor (the size of a laptop motherboard, specifically [Framework laptops](https://frame.work/)) and it **draws only 30W** when running at full load.

[![The DC-ROMA RISC-V Mainboard III in its enclosure fits in one hand](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-in-my-hand.jpg)](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-in-my-hand.jpg)

The DC-ROMA RISC-V Mainboard III in its enclosure fits in one hand

RISC-V evolved from a university project to create a CPU for educational purposes, and unlike the Intel and ARM architectures, RISC-V is openly licensed and anyone with access to a semiconductor fab is allowed to produce their own chips based on it. The K3 is not fully open hardware, though: the instruction set is open, but the chip itself is SpacemiT’s own design, and as far as I can tell the design files of the chip are not public. SpacemiT is, however, very transparent about how it works. The [public documentation](https://github.com/spacemit-com/docs-chip/tree/main/en/key_stone/k3) includes a detailed user manual, a [hardware design guide](https://www.spacemit.com/en/community/document/info?nodepath=hardware/key_stone/k3/k3_hw/k3_hw_design_guide.md) and the [schematics and PCB layout of a minimal reference design](https://github.com/spacemit-com/docs-chip/blob/main/en/key_stone/k3/k3_hw/k3_hw_resources.md), which is the kind of material needed to design your own board around the chip.

DeepComputing, the company that made this specific board, integrated SpacemiT’s K3 CPU, 32 GB of RAM and a 1 TB SSD into it, and created a fully functional computer that can either be put in a free-standing enclosure (as I have) or in a Framework laptop.

[![The device running Ubuntu 26.04 with an external screen attached](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-with-screen-attached.jpg)](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-with-screen-attached.jpg)

The device running Ubuntu 26.04 with an external screen attached

[![USB-C cable with a built-in power meter showing a 20W draw, with the peak being 30W](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-power-draw.jpg)](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-power-draw.jpg)

USB-C cable with a built-in power meter showing a 20W draw, with the peak being 30W

This is a very neat idea and I hope the product will be successful. It is, however, a very niche product and has a lot of brand new components, so there are still some rough edges that need polishing. The initial shipment of this device was delayed by over half a year due to challenges in the hardware development, and while using it in December I found (and [reported on GitHub](https://github.com/DC-DeepComputing/Framework/issues)) several firmware and hardware issues that still need to be resolved before this can be recommended for general use.

Still, as it stands, it already demonstrates that **one can indeed have hardware based on an open architecture, open source software and open-weight models performing practical work**. With this setup I am able to:

- Inspect every layer of its operation and know where my data is, what software is running and what the AI does.
- Modify anything at will: change which model is used, how the model runs, what each piece of software does, and way, way more.
- Choose to *not* modify anything if everything works and it is a perfect fit for my use case, as I am not at the mercy of some external party deciding to deprecate something I need.
- Use it even without Internet access, as everything is local.
- Run it off a battery even in a power blackout, as the peak power use is as low as a laptop’s.
- Know that it is not causing environmental harm, such as excessive noise or water use for cooling.

The main question I get is how fast it is. It can be very fast with small models, but when operating with the largest practical model it can run, Qwen4-35B-A3B, it runs at **about 10 tokens per second**. That is not enough for interactive chat use, but it is enough to run various background tasks. And Qwen4, released in early December 2026, is a very capable model. I made it run the [GPQA Diamond benchmark](https://artificialanalysis.ai/evaluations/gpqa-diamond) using Q4\_0 quantization and xhigh reasoning, and it was able to score above 80% — on par with Claude Opus 4.1 from mid-2025 on this benchmark. It just took a day to complete it.

[![Qwen4-35B-A3B running in llama.cpp on the device, generating 11.2 tokens per second](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-running-Qwen4-35B-A3B.png)](https://optimizedbyotto.com/post/three-levels-of-ai-independence/FML13V05-running-Qwen4-35B-A3B.png)

Qwen4-35B-A3B running in llama.cpp on the device, generating 11.2 tokens per second

There is of course a lot of tinkering needed to operate such an experimental device. I already have tens of custom patches for llama.cpp and other pieces of the software stack, which I intend to submit upstream as soon as I have time to polish them, and as soon as the vendor responds to some of my bug reports that need to be solved before I can produce the final version of my own improvements.

## Start on level 1 now, and get to levels 2 and 3 later

I don’t expect everyone to go run their own personal AI computer, on open hardware or otherwise. But **level 1 and using open models should be easily attainable for anyone**, as in its simplest form it just boils down to a single purchase decision.

Reaching level 2 and running mostly open source software is for anyone willing to spend some time testing software, or for those who have easy access to advice on what specific software suits their own use cases best.

Maintaining essentially your own Linux server to run local AI requires significantly more effort, and is something that perhaps only one person per family, neighborhood or organization will do. But if you are a curious person like I am, setting up your own hardware — in particular using open hardware components — is a fun experience, and having the thing sitting on your [home office desk](https://optimizedbyotto.com/post/optimal-home-office-setup/) within arm’s reach is a nice feeling. Who knows, maybe if your own AI does indeed become sentient and goes rogue, you can just reach for the plug and pull it…

I do hope many people will try to aim for level 3. **I would much rather live in a world where every neighborhood had its own local AI machine and people who know how it works under the hood**, than in a world where all humans are connected to a single massive all-knowing machine that ends up controlling everything and everyone. [Distributed](https://optimizedbyotto.com/post/distributed-social-media/) and local systems might not be the most efficient or fastest ones, but they provide resiliency, which at the *end of the day(s)* might trump everything else.