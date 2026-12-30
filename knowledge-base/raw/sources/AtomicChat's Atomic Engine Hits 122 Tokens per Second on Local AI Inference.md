---
title: "AtomicChat's Atomic Engine Hits 122 Tokens per Second on Local AI Inference"
source: "https://alphasignal.ai/repo/atomicchat-s-atomic-engine-hits-122-tokens-per-second-on-local-ai-inference?utm_campaign=dc58b4f513464afb&utm_source=newsletter"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-29
created: 2026-12-30
description: "AtomicChat's Atomic Engine, an MIT-licensed llama.cpp fork, reports 122 tokens per second on an M5 Max for Inkling 2 Mini versus 40 on stock llama.cpp."
tags:
  - "clippings"
---
**1 of 3 free Pro articles left.** Pro has no limit. [Upgrade](https://alphasignal.ai/pricing)

![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/8b6ed0e3-0226-4c9f-2caa-dcc550a84b00/w1440)

Set AI source

Copy page

[Model](https://huggingface.co/collections/AtomicChat/gemma-4-assistant-gguf?utm_source=alphasignal) [Repo](https://github.com/AtomicBot-ai/atomic-engine?utm_source=alphasignal)

## Takeaways

AtomicChat has released [Atomic Engine](https://github.com/AtomicBot-ai/atomic-engine?utm_source=alphasignal), an MIT-licensed llama.cpp fork designed to reduce the compute and memory costs of local inference. It combines shared-context speculative decoding, low-bit KV cache formats, and SSD streaming for mixture-of-experts models whose weights exceed available RAM.

AtomicChat reports that its Inkling 2 Mini model reaches 122 tokens per second on an M5 Max, compared with 40 tokens per second on stock llama.cpp. The team also claims unchanged accuracy for that result and roughly half the resident RAM when experts stream from disk. These figures come from the project’s benchmarks, so performance will depend on the model, quantization, context length, hardware, and runtime settings.

## Draft heads reuse the loaded model

Speculative decoding asks a lightweight drafter to propose several tokens, then verifies those candidates with the full model in one pass. Accepted candidates reduce the number of expensive target-model steps. The acceptance rate measures how often the target approves those proposed tokens.

Atomic Engine’s [MTP design notes](https://github.com/AtomicBot-ai/atomic-engine/blob/dev/MTP.md?utm_source=alphasignal) describe assistant heads that operate within the target model’s loaded context. For Gemma 4, the `gemma4_assistant` head shares the target tokenizer and KV cache. A dedicated scheduler overlaps draft computation with target verification, avoiding a second full model load.

- On an M4 Max, AtomicChat reports a 30% to 50% short-prompt throughput gain for Gemma 4 26B-A4B and 31B with F16 KV caches.
- Dense targets record acceptance rates of 85% to 88% in those tests.
- Gemma 4 26B rises from 83.6 to 110.8 tokens per second at `n=128`.
- Gemma 4 E4B shows a smaller increase, from 90.3 to 94.3 tokens per second.

For [Qwen](https://alphasignal.ai/company/alibaba_qwen) 3.6, NextN head weights reside inside a combined `*_MTP.gguf` file. The drafter reuses the loaded `llama_model`, eliminating another model mapping, tokenizer, and weight load. AtomicChat reports a 28% to 36% throughput gain on Qwen 3.6 35B-A3B MoE with acceptance of at least 78%. The dense 27B variant gains 5% to 7% because draft computation consumes a larger share of its runtime.

Model labels such as 35B-A3B distinguish total parameters from active parameters. The 35B model stores roughly 35 billion parameters, while its router selects about 3 billion for each token. That sparse activation makes MoE models especially responsive to successful draft tokens.

## TurboQuant shrinks the growing cache

The KV cache stores attention keys and values for tokens already processed. Its memory use grows with context length, batch size, layer count, and precision, which can make long-context inference run out of memory even when the model weights fit.

[TurboQuant](https://github.com/AtomicBot-ai/atomic-engine/blob/dev/TURBOQUANT.md?utm_source=alphasignal) applies a Walsh-Hadamard rotation before low-bit quantization. In plain terms, the rotation spreads large outlier values across each block so fewer bits can represent the cache with less distortion. KV precision is selected at runtime through `-ctk` and `-ctv`.

AtomicChat’s published TurboQuant KV formats

| Format | Bits | Compression vs. F16 | Intended use |
| --- | --- | --- | --- |
| `turbo2` | 2 | About 6.4× | Maximum compression for long contexts |
| `turbo3` | 3 | About 4.3× | Project-recommended default with Metal TurboFlash |
| `turbo4` | 4 | About 3.8× | Higher-fidelity fallback |

Metal provides a TurboFlash attention decode kernel for `turbo3`. CUDA fully supports `turbo3` and `turbo4`, while `turbo2` uses a reference path. HIP and ROCm kernels have been validated on RDNA3, RDNA4, MI300X, and MI355X hardware.

TurboQuant also includes the `TQ3_1S` and `TQ4_1S` weight formats. These apply the same rotation alongside Lloyd-Max quantization during model conversion, with published file-size reductions of 25% to 35% compared with Q8\_0. Weight quantization and KV quantization are separate choices: one changes the stored model file, while the other changes the runtime attention cache.

## MoE experts spill onto SSD

An MoE model contains many feed-forward expert blocks, although its router activates only a subset for each token. Keeping every expert resident still consumes RAM or VRAM even when most remain idle during a given inference step.

Atomic Engine can leave nonresident experts on SSD and load them as routing decisions require them. AtomicChat says this allows some models to run with roughly half the resident RAM. The approach increases model capacity by adding storage I/O, with actual throughput determined by SSD bandwidth, access latency, expert size, and routing patterns.

Expert streaming helps when the complete model exceeds available memory. A model that already fits in RAM avoids those reads and will generally obtain little benefit from disk-backed experts. The reported 122-token-per-second result and the half-RAM claim should also be evaluated separately, since one measures decoding speed and the other measures capacity.

## NextN and turbo3 stack

The drafting and cache features operate on different parts of inference, allowing both to run together. On Qwen 3.6 35B-A3B MoE, AtomicChat reports that NextN drafting with `turbo3` raises throughput from 61.8 to 82.7 tokens per second at `n=128`, a gain of about 34%, while reducing KV memory by approximately 4.3× relative to F16.

The project provides this server command for the combined configuration:

```bash
llama-server \
  -hf AtomicChat/Qwen3.6-35B-A3B-UDT-MTP-GGUF:Q4_K_XL \
  -hfd AtomicChat/Qwen3.6-35B-A3B-UDT-MTP-GGUF:Q4_K_XL \
  --spec-type nextn \
  --spec-draft-n-max 2 --spec-draft-n-min 1 \
  -c 8192 -ngl 99 -ngld 99 \
  -ctk turbo3 -ctv turbo3 -fa on
```
- `-hf` and `-hfd` point the target and drafter loaders at the combined [Hugging Face](https://alphasignal.ai/company/huggingface) repository.
- `--spec-type nextn` enables the embedded NextN heads.
- `--spec-draft-n-min` and `--spec-draft-n-max` set the number of proposed tokens.
- `-c 8192` allocates an 8,192-token context.
- `-ngl 99` and `-ngld 99` request device offload for target and draft layers.
- `-ctk turbo3 -ctv turbo3` selects 3-bit key and value caches, while `-fa on` enables flash attention.

## One server keeps the llama.cpp interfaces

The fork retains llama.cpp’s OpenAI-compatible HTTP server, built-in web interface, GGUF tooling, and multimodal projector loading through `--mmproj`. A single server slot can combine a projector with MTP, NextN, or Eagle3 drafting, allowing vision input and accelerated text generation within the same session.

AtomicChat publishes prebuilt [Qwen 3.6 UDT quants](https://huggingface.co/collections/AtomicChat/qwen-36-udt-atomicchat-6a0481f5cc5a057c07759176?utm_source=alphasignal) and [Gemma 4 assistant heads](https://huggingface.co/collections/AtomicChat/gemma-4-assistant-gguf?utm_source=alphasignal) on Hugging Face. Its Qwen files use importance-matrix calibration with the NextN head active, and the draft-head tensors remain at Q8\_0 to protect acceptance rates.

## Where the numbers taper off

- The benchmark results are project-published and remain sensitive to prompt length, generation length, sampling settings, thermals, and backend versions.
- Speculative gains decline as acceptance falls. AtomicChat’s results move from acceptance in the mid-80% range at `n=128` to the high-60% range at `n=512`.
- Dense models can become draft-compute-bound, as shown by the 5% to 7% gain reported for Qwen 3.6 27B.
- Metal TurboFlash is disabled by default on Apple10 chips, so those systems require explicit testing before deployment.
- TurboQuant KV and weight formats are lossy. AtomicChat’s no-accuracy-loss claim applies to its Inkling 2 Mini result and should not be generalized to every quantization level.
- SSD expert streaming addresses capacity constraints and can reduce throughput when storage reads enter the critical path.
- Atomic Engine is a fork, so adopters need to track its compatibility and update cadence relative to upstream llama.cpp.

Atomic Engine is best suited to local deployments constrained by model residency, KV cache growth, or MoE decoding cost. Developers running dense models that already fit comfortably in memory may see modest gains, while large sparse models and long-context workloads can use all three optimizations in the same llama.cpp-compatible server.