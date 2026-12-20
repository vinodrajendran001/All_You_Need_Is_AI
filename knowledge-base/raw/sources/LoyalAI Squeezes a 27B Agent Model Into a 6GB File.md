---
title: "LoyalAI Squeezes a 27B Agent Model Into a 6GB File"
source: "https://alphasignal.ai/model/loyalai-squeezes-a-27b-agent-model-into-a-6gb-file?utm_campaign=2814864a31d19dd1&utm_source=newsletter"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-18
created: 2026-12-20
description: "LoyalAI Loyal 6GB compresses Qwen3.8-27B into a 6.16GB ternary GGUF, 8.7x smaller than 16-bit, scoring above the base on BFCL and Tau3."
tags:
  - "clippings"
---
![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/5285dbd4-f5ea-4768-301d-844e53db5700/w1440)

Set AI source

Copy page

[Model, Full Access](https://alphasignal.ai/auth/signin?returnTo=%2Fmodel%2Floyalai-squeezes-a-27b-agent-model-into-a-6gb-file%3Futm_campaign%3D2814864a31d19dd1%26utm_source%3Dnewsletter)

## Takeaways

LoyalAI has released [Loyal 6GB](https://huggingface.co/LoyalAI/loyal-6gb?utm_source=alphasignal), a 26.9 billion-parameter local model packaged as a single 6.16 GB GGUF file. Built from Alibaba’s Qwen3.8-27B, it stores most decoder weights as `-1`, `0`, or `+1` through ternary quantization.

LoyalAI’s model card reports higher scores than the 16-bit base model across six instruction-following and agent benchmarks. The release also carries practical constraints: it requires a patched llama.cpp build, its maximum context needs far more than 8 GB of memory, and the benchmark comparison cannot separate quantization from checkpoint-specific training.

## How 27B fits in 6.16 GB

Quantization maps a model’s high-precision weights to a smaller set of values. Common 4-bit and 8-bit formats retain 16 or 256 possible values per weight. Ternary quantization uses three. Those states contain a theoretical `log2(3)`, or about 1.58 bits, of information per weight before packing and metadata overhead.

GGUF packages the weights, tokenizer, chat template, and model metadata for runtimes such as llama.cpp. Loyal 6GB uses several quantization formats within its GGUF, allocating more precision to layers that directly map token IDs and output probabilities.

Approximate GGUF weight allocation

| Component | Format | Size |
| --- | --- | --- |
| Decoder weights | `TQ1_0` | 5.13 GB |
| Output head | `Q3_K` | 0.55 GB |
| Token embeddings | `Q2_K` | 0.42 GB |

The complete file is 6,163,839,520 bytes, equivalent to 6.16 decimal GB or about 5.74 GiB. LoyalAI lists the corresponding 16-bit model at 53.8 GB, making the ternary package roughly 8.7 times smaller.

## Agent scores lead the base

The model card compares Loyal 6GB with full-precision Qwen3.8-27B and Bonsai 2.5 27B, another ternary checkpoint built on the same base. Higher scores are better in every listed evaluation.

Model-card benchmark results

| Benchmark | Qwen3.8-27B | Bonsai 2.5 27B | Loyal 6GB | Loyal delta |
| --- | --- | --- | --- | --- |
| IFEval, instruction following | 91.3 | 90.8 | 91.8 | +0.5 |
| IFBench, rule compliance | 71.0 | 71.0 | 75.9 | +4.9 |
| Tau2-bench, user tasks | 80.6 | 82.0 | 82.4 | +1.8 |
| BFCL v3, tool calling | 71.2 | 72.6 | 76.2 | +5.0 |
| BFCL v4, tools and memory | 70.8 | 67.2 | 75.0 | +4.2 |
| Tau3-bench, task completion | 72.8 | 73.9 | 84.2 | +11.4 |

Tau3-bench produces the largest reported gain, with Loyal 6GB scoring 84.2 against the base model’s 72.8. The six evaluations also show gains in instruction compliance and function calling, the capabilities most relevant to agent workflows.

LoyalAI describes the release as a first checkpoint and says training remains in progress. The comparison therefore mixes compression with any checkpoint-specific post-training, so it cannot attribute the gains to ternary quantization alone. A deployment evaluation should reproduce the prompts, chat template, sampling settings, tool parser, and scoring procedure on representative tasks.

## The architecture stays intact

Published model specifications

| Parameters | 26.90 billion |
| --- | --- |
| Maximum context | 262,144 tokens |
| Architecture | Qwen3.8-27B hybrid linear and full attention |
| Distribution | Single GGUF file |
| Default behavior | Thinking mode enabled |
| Tool format | Loyal tool-calling format |
| License | Apache 2.0 |

The hybrid architecture combines linear-attention and standard full-attention layers. Its 262,144-token limit describes the supported window, while actual memory use and prefill time rise with the context selected at runtime.

## Context consumes the savings

Runtime memory exceeds the 6.16 GB download because inference also needs recurrent state, a key-value cache, temporary buffers, and runtime overhead. A [memory analysis](https://dev.to/ginigen_ai_010d9180cbbdb1/loyal-6gb-on-your-own-device-a-27b-ternary-model-in-a-574-gib-file-a-64-kib-per-token-cache-and-2c9n?utm_source=alphasignal) estimates a 5.74 GiB resident model, about 0.15 GiB of recurrent state for 48 linear layers, and roughly 64 KiB of cache per token.

Estimated cache memory at 64 KiB per token

| Context | Cache | Model, state, and cache |
| --- | --- | --- |
| 8,192 tokens | 0.5 GiB | About 6.4 GiB |
| 32,768 tokens | 2 GiB | About 7.9 GiB |
| 65,536 tokens | 4 GiB | About 9.9 GiB |
| 262,144 tokens | 16 GiB | About 21.9 GiB |

Those totals exclude some allocator, backend, and operating-system overhead. An 8 GB GPU will generally require a smaller context, partial CPU offload, or both. CPU execution also needs system-memory headroom beyond the mapped model file, while long prompts increase prefill latency regardless of where the weights run.

## The runtime is part of the model

The published GGUF requires a pinned llama.cpp commit and a patch from the repository’s `runtime/` directory. LoyalAI stores the ternary weights in a rotated basis, and the patch adds the transformation needed to interpret them. A stock llama.cpp binary may load the file while producing invalid output.

Building the CUDA server requires Git, CMake, a C++ toolchain, the [Hugging Face](https://alphasignal.ai/company/huggingface) CLI, and a compatible CUDA toolkit:

```bash
hf download LoyalAI/loyal-6gb --local-dir loyal-6gb
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
git checkout "$(cat ../loyal-6gb/runtime/llama-cpp-base-commit.txt)"
git apply ../loyal-6gb/runtime/llama-cpp-explicit-post.patch
cmake -S . -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target llama-server -j
```

A CPU-only build can omit `-DGGML_CUDA=ON`. Because the patch targets a specific commit, updating llama.cpp independently may break compatibility or alter output. Production users should pin the commit, patch, model revision, and file checksum after reviewing the native-code changes.

The following command starts a local server with an 8,192-token context:

```python
MODEL="$(find ../loyal-6gb -maxdepth 1 -type f -name '*.gguf' -print -quit)"

./build/bin/llama-server \
  -m "$MODEL" \
  --ctx-size 8192 \
  --host 127.0.0.1 \
  --port 8080
```

The server exposes an OpenAI-compatible API under `http://127.0.0.1:8080/v1`. CUDA users can add `--n-gpu-layers 99` for full offload or choose a lower layer count when memory is tight. Tool-call clients should verify that their chat template and parser convert the Loyal format into the structured calls the application expects.

## Sampling changes tool behavior

LoyalAI recommends a temperature of `1.0`, top-p of `0.95`, top-k of `20`, and a presence penalty of `1.5` for tool-oriented workloads. Presence penalties discourage repeated tokens, which can reduce loops but also corrupt identifiers, source code, paths, and other strings that require exact repetition. Setting the penalty to `0` is the safer configuration for verbatim output.

## Deployment fit and friction

- **Local agents:** The compact weights support private experiments on laptops and workstations, subject to CPU speed and memory limits.
- **Tool workflows:** The reported BFCL and Tau scores make the checkpoint relevant to function-calling systems, with template and parser compatibility tested end to end.
- **Repository and document analysis:** The large context can hold substantial source or text collections, although retrieval and selective context reduce memory use and prefill time.
- **Disconnected environments:** Local inference works without a hosted model endpoint once the model and runtime dependencies are available.

Local execution keeps prompts on the machine during inference, while external tools, telemetry, package downloads, and application logging can still transmit sensitive data. Regulatory or organizational compliance depends on the complete system around the model.

A separate [community repack](https://huggingface.co/DogukanUrker/loyal-6gb-PTQ1_0-GGUF?utm_source=alphasignal) targets a tuned CUDA kernel in [PrismML](https://alphasignal.ai/company/prismml)’s llama.cpp fork. Its 6.35 GB file trades a modest increase in storage for higher reported GPU throughput and introduces another third-party runtime dependency.

## What the release establishes

Loyal 6GB provides a concrete 27B checkpoint that occupies 6.16 GB on disk and posts strong model-card results on instruction following, tool use, and agent task completion. Its practical footprint still depends heavily on context length, backend buffers, and offload strategy.

The release remains an early checkpoint with a specialized runtime path. Its clearest value lies in testing how far ternary weights can reduce local inference costs while preserving useful agent behavior. Independent benchmark reproduction, workload-specific quality tests, and measured latency will determine whether those gains carry into production.