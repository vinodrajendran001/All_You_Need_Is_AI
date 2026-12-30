---
title: "Hashgrid's KVBits Fits 64 Long-Context Streams Where bf16 Fits Three"
source: "https://alphasignal.ai/paper/hashgrid-s-kvbits-fits-64-long-context-streams-where-bf16-fits-three?utm_campaign=dc58b4f513464afb&utm_source=newsletter"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-28
created: 2026-12-30
description: "KVBits by Lucian Bicsi of Hashgrid: a Hugging Face KV cache backend with int4 shared codes and Triton kernels, retaining 99.32% of bf16 LongBench on Qwen3-4B."
tags:
  - "clippings"
---
**2 of 3 free Pro articles left.** Pro has no limit. [Upgrade](https://alphasignal.ai/pricing)

[AlphaSignal](https://alphasignal.ai/company/alphasignal)

![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/33b239dc-a13b-4c82-4cda-e6156c7ac800/w1440)

Set AI source

Copy page

[Paper](https://arxiv.org/html/2612.40502v1?utm_source=alphasignal) [Model](https://huggingface.co/lucianbicsi/kvbits-qwen3-4b?utm_source=alphasignal) [Repo](https://github.com/hashgrid-labs/kvbits?utm_source=alphasignal)

## Takeaways

- KVBits compresses all layers' KV of a token into one shared 2 KB int4 code, 64-72x smaller than bf16.
- A fused Triton kernel attends directly on codes, never unpacking keys or values back to bf16.
- Cyclic sector sharding lets each layer read only 1.5 KB per token, 2.67x below bf16, losslessly.
- Retains 99.32% of bf16 on 8-task LongBench on [Qwen3-4B](https://huggingface.co/lucianbicsi/kvbits-qwen3-4b?utm_source=alphasignal) and 98.83% on Llama-3.1-8B.
- One 24 GB L4 serves 64 concurrent 32k sequences (2.05M cached tokens) at 2.01x bf16 throughput.
- Open source at [hashgrid-labs/kvbits](https://github.com/hashgrid-labs/kvbits?utm_source=alphasignal), shipping as a drop-in Hugging Face cache backend.

Autoregressive decoding on long prompts is constrained by memory capacity and bandwidth because each new token must read the key-value (KV) cache for every earlier token. On [Qwen3-4B](https://alphasignal.ai/company/alibaba_qwen), one token’s keys and values occupy 147 KB across all layers in bf16, or bfloat16. A 32k-token sequence therefore needs about 4.6 GB for its cache alone. A 24 GB GPU can run three such Qwen sequences before a fourth exhausts memory; on Llama-3.1-8B, the second sequence does.

Lucian Bicsi of Hashgrid and the University of Bucharest proposes [KVBits](https://arxiv.org/html/2612.40502v1?utm_source=alphasignal), a [Hugging Face](https://alphasignal.ai/company/huggingface) cache backend that represents each older token’s keys and values as one shared 2 KB int4 code. Attention operates directly on those compressed codes, reducing high-bandwidth memory traffic and expanding the number of concurrent long-context requests a GPU can serve.

## Why layer-by-layer compression stalls

A transformer normally stores separate attention keys and values for every layer and token. Existing compressors reduce that footprint through per-layer quantization, token eviction, or cross-layer encoding, but each approach leaves a different deployment constraint.

| Method | Approach | Deployment constraint |
| --- | --- | --- |
| KIVI | Quantizes each layer independently to about 2 bits per value | Retains redundancy shared across layers |
| SnapKV and StreamingLLM | Retain selected tokens or a recent window | Discarded context is unavailable to later queries |
| KVTC and PiedPiperKV | Use cross-layer compression for 20× to 45× smaller caches | Materialize bf16 data before attention; PiedPiperKV decoding is reported as 1.6× to 2.3× slower than bf16 |
| KVBits | Shares one 2 KB code across all layers and attends to it directly | Requires an offline-trained codec for the target model and context horizon |

## One token becomes a 2 KB code

KVBits combines all layers’ keys and values after rotary positional encoding into a 4,096-coordinate int4 vector. Packing two 4-bit values into each byte produces a 2,048-byte code. The first four attention-sink tokens and the latest 128 tokens remain in bf16, following the windowing design used by StreamingLLM. Every older token uses the shared code.

Reading the full 2 KB code once for attention scores and again for value aggregation would move 4 KB per layer, roughly matching Qwen3’s bf16 traffic. KVBits gives each layer a 1,536-coordinate slice containing 256 globally shared coordinates and a 1,280-coordinate local sector. Each pass reads 768 bytes, bringing total per-layer traffic to 1.5 KB, 2.67× below bf16.

The local sectors wrap around the remaining coordinates as a ring. This layout gives each local coordinate a uniform sharing degree across layers. In the paper’s tests, the ring reduced 32k copy errors by 30% to 34% compared with open bands, with 0.00 ms of measured kernel overhead.

## Attention stays in 4-bit form

Linearity allows KVBits to reorder the decoder and attention operations. For keys, the system applies the decoder weights to the query before computing attention scores against the int4 codes. For values, it calculates the softmax-weighted sum of compressed codes and applies the value decoder once to the result. The reordered operations are algebraically equivalent to decoding each selected code first, making the learned codec the sole approximation step.

A fused Triton kernel unpacks each half-byte value with branchless bit operations. It inserts the 4-bit value into a prepared fp16 exponent field and subtracts a constant, avoiding a separate bf16 reconstruction buffer and its associated memory traffic.

The base model remains frozen during codec training. An offline self-distillation process trains the small linear encoder and decoder to match the output distribution produced by the exact cache. Training sequences contain repeated passages and position jumps to stabilize copying during free-running generation, where prediction errors can accumulate across tokens.

## LongBench retention exceeds 98.8%

The paper evaluates eight LongBench tasks with 50 prompts per task and tests 32k free-running retrieval with RULER. The reported results remain close to the bf16 baselines across both model families.

| Model and cache | LongBench | 32k RULER retrieval |
| --- | --- | --- |
| Qwen3-4B, bf16 | 57.31 | Reference |
| Qwen3-4B, KVBits | 56.92, or 99.32% of bf16 | 100% on single-needle, multi-key, and multi-value tasks |
| Qwen3-4B, KVBits plus 50% SnapKV | 99.37% of bf16 with 144× raw compression | Not reported |
| Llama-3.1-8B-Instruct, KVBits | 98.83% of bf16 | Matches bf16 on needle tasks |

## An L4 fits up to 64 streams

Performance tests use a single 24 GB Nvidia L4 and 32k-token sequences. At matched batch sizes from one to three, KVBits decodes Qwen3-4B tokens 1.09× to 1.13× faster than [PyTorch](https://alphasignal.ai/company/pytorch) FlashDecoding with a bf16 cache.

| Model | Maximum bf16 batch | Maximum KVBits batch | Peak throughput gain |
| --- | --- | --- | --- |
| Qwen3-4B | 3, with batch 4 out of memory | 64, or 2.05 million cached tokens | 2.01× |
| Llama-3.1-8B-Instruct | 1, with batch 2 out of memory | 32 | 5.25× |

Against a materialize-then-attend implementation using the same 2 KB cache, similar to PiedPiperKV’s execution model, direct attention on compressed codes runs 7.9× to 9.0× faster. The Qwen3-4B codec adds 453.8 MB, equal to 5.6% of the model’s weight footprint. KV-cache savings recover that overhead after approximately 3,100 cached tokens.

## Limits to plan for

- **Prefill latency:** KVBits computes exact attention while encoding the prompt, so prefill latency remains comparable to bf16 even though peak prefill memory falls.
- **Short contexts:** Prompts below roughly 3,000 tokens do not save enough cache memory to offset the codec’s fixed footprint.
- **Trained horizon:** The published Qwen3-4B and Llama codecs use a 36,864-token training horizon to support 32k inference. A 128k deployment requires another healing run with a larger horizon.
- **Model-specific codecs:** Each base model needs matching encoder and decoder weights.
- **Evaluation scope:** Broad testing on 32B to 70B models and long reasoning traces remains future work. The throughput measurements cover a single L4 configuration.

## Drop-in cache, model-specific codecs

The [KVBits repository](https://github.com/hashgrid-labs/kvbits?utm_source=alphasignal) contains the Hugging Face cache backend and Triton kernels. Trained weights are available for [Qwen3-4B](https://huggingface.co/lucianbicsi/kvbits-qwen3-4b?utm_source=alphasignal) and [Llama-3.1-8B-Instruct](https://huggingface.co/lucianbicsi/kvbits-llama-3.1-8b-instruct?utm_source=alphasignal), and the project also lists a Qwen3-32B codec.

The backend uses Hugging Face’s cache interface, allowing existing `model.generate()` flows to keep the base model unchanged. Applications still need to select the KVBits cache implementation and load the codec trained for the chosen model and context horizon.