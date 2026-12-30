---
title: "Fermion Research Squeezes a 26B Reasoner Into 4.80 GB With Neutrino-2"
source: "https://alphasignal.ai/model/fermion-research-squeezes-a-26b-reasoner-into-4-80-gb-with-neutrino-2?utm_campaign=3e2091c4c7da7b03&utm_source=newsletter"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-27
created: 2026-12-30
description: "Fermion's Neutrino-2 compresses Inkling-2-Mini to 4.80 GB, keeping 98.8% of benchmark score and running 102.1 tokens/s on 16 GB M5 MacBook Air."
tags:
  - "clippings"
---
**2 of 3 free Pro articles left.** Pro has no limit. [Upgrade](https://alphasignal.ai/pricing)

![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/e6c64546-260a-44da-f2d4-7f7489475e00/w1440)

Set AI source

Copy page

[Model](https://huggingface.co/FermionResearch/Neutrino-2?utm_source=alphasignal) [Repo](https://github.com/fermionresearch/collider?utm_source=alphasignal)

## Takeaways

Fermion Research has released [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2?utm_source=alphasignal), a sub-2-bit compression of [Thinking Machines](https://alphasignal.ai/company/thinkymachines) Lab’s Inkling-2-Mini. Its 4.80 GB checkpoint is 10.87 times smaller than the 52.14 GB 16-bit weights and 4.07 times smaller than the official 19.53 GB release.

Fermion reports that the compressed model retains 98.8% of the official release’s average score across nine benchmarks, scoring 86.97% versus 88.01%. It matches or exceeds the larger release on four tests. Those results make Neutrino-2 a plausible primary model for local workloads represented by the evaluation, provided independent testing confirms Fermion’s measurements.

## Seven tests show where quality moved

Fermion evaluated both checkpoints with the same 11,689-prompt harness, a 30,000-token reasoning budget, and sandboxed code execution. Seven of the nine per-benchmark results are shown below.

Benchmark results reported by Fermion Research. Retention equals the Neutrino-2 score divided by the official release’s score.

| Benchmark | Neutrino-2<br>4.80 GB | Inkling-2-Mini<br>19.53 GB | Retained |
| --- | --- | --- | --- |
| MATH-500 | 98.40% | 98.40% | 100.0% |
| HumanEval+ | 93.29% | 92.68% | 100.7% |
| MGSM, 11 languages | 89.78% | 89.38% | 100.4% |
| IFEval, strict | 89.65% | 92.98% | 96.4% |
| MMLU-Pro | 82.20% | 84.05% | 97.8% |
| GPQA-Diamond | 78.79% | 85.61% | 92.0% |
| BFCL, single-turn | 78.06% | 76.13% | 102.5% |

Neutrino-2’s largest regression appears on GPQA-Diamond, where graduate-level science performance falls 6.82 percentage points. IFEval drops 3.33 points and MMLU-Pro loses 1.85 points. MATH-500 is unchanged, while HumanEval+, multilingual grade-school math, and single-turn function calling post small gains.

The published summary does not include confidence intervals, so the narrow gains should not be treated as conclusive improvements. The GPQA-Diamond loss is large enough to affect deployments centered on advanced science questions.

## Why loops magnify quantization error

Quantization reduces memory use by representing model weights with fewer bits. Fermion describes Neutrino-2 as sub-2-bit, meaning its weight representation averages fewer than two bits per parameter.

Looped models repeatedly apply the same core block during reasoning. Any approximation introduced by quantization can therefore pass through the block many times and accumulate. According to Fermion, community builds have kept substantial parts of the network at 4-bit or 8-bit precision, producing files between 7 GB and 9 GB while still losing accuracy.

Fermion also contrasts Neutrino-2 with compressed releases that suppress selected tokens to control repetition or expand to 56 GB to 112 GB inside server runtimes. Its evaluation completed all 11,689 prompts from the packed 4.80 GB weights without token bans or runtime weight expansion.

## Bandwidth turns into tokens

Single-stream generation often spends more time moving weights from memory than performing arithmetic. Fermion built Metal 4, ARM64 NEON, and CUDA kernels that consume the packed weights directly in GPU registers and SIMD lanes, keeping an expanded copy out of memory.

Throughput reported on a 16 GB M5 MacBook Air.

| Configuration | Throughput |
| --- | --- |
| Speculative decoding with 131 MB draft head | 102.1 tokens/s sustained, up to 150 tokens/s in bursts |
| Math workloads with reasoning | 80.5 tokens/s |
| Without the draft head | 44.4 tokens/s |
| CPU only, GPU disabled | 17.3 tokens/s |

On the same machine, Fermion measured AtomicChat 26B at 26.3 tokens/s and Bonsai 2.5 27B at 16.2 tokens/s. Neutrino-2’s CPU-only result slightly exceeds the reported GPU result for Bonsai, while AtomicChat remains faster than the CPU-only configuration. Throughput will vary with prompt length, output length, sampling settings, and hardware.

## A 131 MB drafter doubles throughput

Speculative decoding uses a small draft model to propose several tokens, then asks the full model to verify them. Accepted runs reduce the number of expensive weight-loading passes. Because the target model checks every proposed token before emission, the method is designed to preserve its output distribution.

Fermion trained Neutrino-2’s 131 MB draft head on more than 165 million tokens of reasoning, mathematics, code edits, and tool calls generated by the compressed model. Its Metal 4 pipeline can verify up to 16 proposed tokens in parallel, raising reported throughput from 44.4 to 102.1 tokens/s.

## Long context stays within 16 GB

An attention KV cache stores information about earlier tokens so the model does not recompute the entire conversation for each new token. The cache grows with context length and can consume more memory than compressed weights during long sessions.

Fermion-KV compresses that cache inside the runtime. Fermion reports that a full 131,072-token context uses 6.3 GB of total RAM on a 16 GB MacBook Air, including 0.85 GB for the cache. At a 65,000-token context, the compressed cache prefills prompts 1.85 times faster and generates tokens 1.35 times faster than the FP16 cache.

Fermion currently distributes the KV implementation as a compiled binary and says it plans to publish the source later. That source gap matters for teams that require auditable inference components.

## Install, chat, or serve an API

The packaged runtime supports the following systems:

- Apple silicon running macOS 26 or later
- Linux or Windows with an [NVIDIA](https://alphasignal.ai/company/nvidiaai) Turing-generation GPU or newer
- At least 8 GB of VRAM for supported NVIDIA configurations

Installation and the three bundled interfaces use the `fermion` command:

```bash
pip install -U fermion-research

fermion chat neutrino-2               # Interactive chat
fermion serve neutrino-2              # OpenAI-compatible API on port 8000
fermion studio neutrino-2 --ctx 131k  # Browser interface
```

The local server exposes an OpenAI-compatible endpoint, allowing existing clients to change their base URL and model name:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8000/v1",
    api_key="local",
)

response = client.chat.completions.create(
    model="neutrino-2",
    messages=[
        {
            "role": "user",
            "content": "Prove there are infinitely many primes of the form 4k+3.",
        }
    ],
    extra_body={"reasoning_effort": "high"},
)

print(response.choices[0].message.content)
```

The reasoning interface offers `none`, `low`, `medium`, and `high` settings, each mapped to a different thinking budget. A loop circuit breaker stops generation when reasoning fails to terminate.

## One H100 reaches 2,073 tokens per second

Fermion reports aggregate throughput of 2,073 tokens/s on a single NVIDIA H100 at batch 288, using 78 GiB of GPU memory. That measurement describes total batched throughput and does not provide per-request latency.

Fermion says its private datacenter kernels run faster than the public binaries. The company licenses those kernels separately through its deployment team and has not published comparable performance figures for them.

## Collider adds a local agent layer

Fermion also released [Fermion Collider](https://github.com/fermionresearch/collider?utm_source=alphasignal), an Apache-2.0 agent that connects to the local OpenAI-compatible server. It includes workspace tools, accepts Python tool modules, and can attach configured Model Context Protocol servers.

BFCL measures a model’s ability to select and format function calls. Neutrino-2’s reported 78.06% single-turn score provides a relevant signal for agent development, although it does not measure multi-step reliability or tool safety.

Local execution can keep prompts, model weights, and workspace operations on the machine. Configured MCP services and other external tools may still transmit data over the network, so privacy depends on the complete agent configuration.

## The weights carry commercial limits

The model weights use the Fermion Community License 1.1. It permits research, education, personal use, and use by organizations with less than $1 million in revenue and less than $1 million raised. Organizations outside those thresholds need a commercial license.

The Collider CLI and `fermion` tooling use Apache-2.0. Fermion-KV remains available only as a compiled component until its planned source release.

## A strong local profile with clear boundaries

For developers building local coding assistants, mathematics tools, instruction-following systems, or function-calling agents, Neutrino-2 combines a 4.80 GB checkpoint, a 131,072-token context within 6.3 GB of reported RAM use, and laptop throughput above 100 tokens/s with speculative decoding.

The fit narrows for advanced science workloads, organizations outside the community-license thresholds, and teams that require fully inspectable inference code. Fermion also notes that its current kernels do not saturate memory bandwidth on M1 and M2 Macs. Independent reproduction across supported hardware will determine how closely the published quality, memory, and speed results carry into production.