---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-04-huggingface-welcome-qwen4
source_title: "Welcome Qwen 4: Cutting-edge intelligence on-device"
source_author: "merve, Adina Yakefu, Pedro Cuenca, Albert Villanova del Moral, Jun Kim, Anton Vlasjuk, Xuan-Son Nguyen, ben burtenshaw, Aritra Roy Gosthipaty, Alvaro Bartolome (Hugging Face)"
source_url: "https://huggingface.co/blog/qwen4"
tags:
  - source/summary
  - open-models
  - qwen
  - sparse-attention
  - mixture-of-experts
  - local-inference
source_ids:
  - src-2026-12-04-huggingface-welcome-qwen4
status: active
---

# Welcome Qwen 4: Cutting-edge intelligence on-device

## Summary

[[Hugging Face]]'s launch post for **Qwen4-35B-A3B**, released by the Alibaba [[Qwen]] team under
Apache-2.0, written by ten Hugging Face authors who "collaborated with the Qwen Team to ship day-0
support" across transformers, llama.cpp, Llama App, vLLM, SGLang, MLX, TRL, Inference Providers and
Inference Endpoints. The post describes the architecture, gives run recipes for each runtime and
cloud, shows a short reinforcement-learning recipe for security-alert triage, and links demos. It
presents Qwen4 as "a high-quality mid-sized model for local setups".

The model is a natively multimodal [[Mixture of Experts]] with **~35B main parameters**, **~3.8B
active per token**, and **~20.5B Per-Layer N-gram Embedding (PLE)** parameters (**~56B** total). It
takes text, image and video input, produces text, and has a **1M-token** native context window. It
follows "the architectural preview in Qwen3.8-Flash-Next". Benchmarks appear only as an image; the
text claims it "punches way above its size" and is comparable to Qwen3.8-Flash-Next "or even better
in some tasks". The post is a partner launch announcement: every performance number is first-party
or from the model card.

## Key claims

### A 3:1 hybrid whose attention layer is now sparse

The text decoder repeats one four-layer pattern ten times. Three layers use **Gated DeltaNet**,
which "updates a fixed-size memory as it reads each token". The fourth uses **Qwen Sparse Attention
(QSA)**, which can look back at individual tokens anywhere in the context. A small indexer groups
tokens in fours and averages their keys; for each query it picks up to **512** groups. Attention
then reads the individual tokens in those groups plus any tokens in the last unfinished group:
"up to 2,048 selected tokens and at most three more at the end".

That is the same 3:1 recurrent-to-attention ratio the vault records for Qwen3.8-27B in
[[Linear Attention and Recurrent Memory]], but the attention quarter now selects rather than reading
everything (see [[Sparse Attention]]).

### Four residual streams and a large n-gram table

Each token starts with four copies of its **2,048**-dimensional embedding, which become four
residual streams. Learned gates mix them into one input before each attention or MoE block; the
**eight** selected experts (of **256** routed) and a shared expert produce one output, and each
stream adds a separately gated, scaled copy of it.

The **20.5B**-parameter PLE table sits in the second decoder layer. Each token reads only **16**
rows: eight lookups encode the last two tokens and eight the last three. The layer joins them, gates
them into each stream, and mixes nearby patterns with a short convolution. The table is large but
sparsely read, and oMLX supports "PLE offloading to SSD".

### Vision and controls

A vision transformer reads **16 × 16** patches and merges each **2 × 2** group into one visual
token. Video is sampled at **2** frames per second, and consecutive frames are paired for attention.
`reasoning_effort` takes four values, `"xhigh"`, `"high"`, `"low"` or `"off"`, and defaults to high.

### Runtime numbers, all first-party

- **llama.cpp**: GGUF quants `Q4_K_M`, `Q6_K` and `Q8_0`. Multi-token prediction (MTP) speculative
  decoding is supported out of the box once enabled with `--spec-type` and `--spec-draft-n-max`;
  with **3** draft tokens, "generation speed increased 22% on an Apple Silicon M5 with the Q4
  quant".
- **vLLM**, BF16 on one NVIDIA H200 141GB, MTP with 2 draft tokens, an **nvfp4** KV cache and an fp8
  indexer cache: a single request generates "~330 tokens per second (~90 ms to first token)", and the
  server sustains "~2,660 output tokens per second across 64 concurrent requests".
- **SGLang**, same hardware: "~260 tokens per second (~80 ms to first token)" and "~2,180 output
  tokens per second across 64 concurrent requests".
- **SageMaker**: FP8 on one H100 80GB, with LMCache disabled because "the hybrid attention layers of
  Qwen4-35B-A3B aren't supported by it".

No workload, prompt length or output length is stated for the throughput figures.

### An RL recipe whose best checkpoint is not the last

The TRL section trains a LoRA adapter with `AsyncGRPOTrainer` to triage security alerts and cite
evidence. Each sampled reply "earns a reward of 1 when its triage label and citations match the
analyst's criteria, and 0 otherwise". On **12** held-out CyberDefense Bench tasks the base model
passed **4/12**, the update-50 adapter **6/12**, and the update-100 adapter **3/12**: "The earlier
checkpoint performed best on this sample, even as the overall training reward trended upward."

### Demos

The team ran Qwen4 inside the Pi coding agent with skills (frontend design from Google, web
animation from Vercel, a frontend-slides skill) to build a video and a slide deck, and had it
generate a scene with no skills, all zero-shot. These are showcase outputs, not evaluations.

## Why it matters

This is the vault's primary description of the Qwen4 architecture that the other December
captures test or argue about. [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
traces a determinism break to exactly the 512-group indexer limit described here, and finds the
recommended NVFP4 KV cache shifting top tokens. [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
and [[Mikael - Local LLM Development Is Here]] treat the model as the test case for local AI. For
[[Qwen]], it marks a generational change: the Qwen3.8 3:1 hybrid keeps its ratio but swaps dense
attention for indexed sparse attention, adds a giant sparsely read n-gram table, and changes the
effort vocabulary.

## Tensions / open questions

- **Reward description conflicts with itself.** The pipeline says rewards are 1 or 0; the
  evaluation section says "The verifier rewards successful outcomes and adds a small bonus for using
  fewer tool calls". The reward chart is labelled "Pi v3", which is not explained.
- **Twelve tasks cannot rank checkpoints.** 4, 6 and 3 of 12 differ by two or three tasks; no
  repeats or intervals are given. The useful lesson is the authors' own: rising training reward did
  not track held-out success.
- **The benchmark comparison is an image.** No numbers appear in the text, and "comparable or
  better" against Qwen3.8-Flash-Next is the partner's summary.
- **Effort defaults changed.** The vault records Qwen3.8-27B's levels as `xhigh`, `medium`, `low`
  with default `xhigh` ([[Reasoning Effort Control]]); Qwen4 uses `xhigh`, `high`, `low`, `off`
  with default high. Settings are not portable between generations.
- **Parameter counts differ across sources.** This post says ~3.8B active; Khare writes "only 3
  billion per token", and Mikael "3 billion parameters are activated for every prompt". The "A3B"
  name is not the measured active count.
- **Release date.** The post is dated December 4, 2026; Khare says Qwen released the model "on 3
  December" (possibly a time-zone difference).
- "On-device" in the title sits beside serving recipes on H200, H100 and Dell servers; the only
  laptop-class figure is the 22% MTP gain on an M5. A community comment reporting 15 to 25 tokens a
  second on three RX 580 cards is an unverified anecdote.

## Affected pages

- [[Qwen]]
- [[Sparse Attention]]
- [[Linear Attention and Recurrent Memory]]
- [[Speculative Decoding]]
- [[Hugging Face]]
- [[Reasoning Effort Control]]

## Raw capture

- [[knowledge-base/raw/sources/Welcome Qwen 4 Cutting-edge intelligence on-device]]

## Citations

- Canonical URL: <https://huggingface.co/blog/qwen4>
- Hugging Face blog post by merve, Adina Yakefu, Pedro Cuenca, Albert Villanova del Moral, Jun Kim,
  Anton Vlasjuk, Xuan-Son Nguyen, ben burtenshaw, Aritra Roy Gosthipaty and Alvaro Bartolome,
  published December 4, 2026; captured December 5, 2026. Community comments in the capture are not
  treated as evidence.

## Related pages

- [[Qwen]]
- [[Hugging Face]]
- [[Sparse Attention]]
- [[Linear Attention and Recurrent Memory]]
- [[Mixture of Experts]]
- [[Speculative Decoding]]
- [[Reasoning Effort Control]]
- [[Model Quantization and Efficiency]]
- [[Group Relative Policy Optimization]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Inference Serving Engines]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
- [[Mikael - Local LLM Development Is Here]]
- [[Hugging Face - Introducing Harness Adapters]]
