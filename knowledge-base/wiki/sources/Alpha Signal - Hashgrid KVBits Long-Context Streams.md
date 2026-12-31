---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-28-alphasignal-hashgrid-kvbits
source_title: "Hashgrid's KVBits Fits 64 Long-Context Streams Where bf16 Fits Three"
source_author: "AlphaSignal newsroom"
source_url: "https://alphasignal.ai/paper/hashgrid-s-kvbits-fits-64-long-context-streams-where-bf16-fits-three"
tags:
  - source/summary
  - kv-cache
  - quantization
  - long-context
  - inference-efficiency
source_ids:
  - src-2026-12-28-alphasignal-hashgrid-kvbits
status: active
---

# Alpha Signal - Hashgrid KVBits Long-Context Streams

## Summary

This is a newsroom report by [[Alpha Signal]] on a research paper (arXiv 2612.40502v1). The claimant
is the paper's author: "Lucian Bicsi of Hashgrid and the University of Bucharest proposes KVBits".
AlphaSignal relays the paper's results and runs no tests of its own.

KVBits is a Hugging Face cache backend. It compresses one token's post-RoPE keys and values from every
layer into a single shared 2 KB int4 code. A fused Triton kernel attends directly on those codes. The
base model stays frozen, and a small linear encoder and decoder are trained per model by offline
self-distillation.

The headline concerns capacity, not per-request speed. "One 24 GB L4 serves 64 concurrent 32k
sequences (2.05M cached tokens) at 2.01x bf16 throughput", where bf16 fits three.

## Key claims

### The memory problem and the code

- On Qwen3-4B, one token's keys and values "occupy 147 KB across all layers in bf16". A 32k-token
  sequence needs "about 4.6 GB for its cache alone". A 24 GB GPU runs three such Qwen sequences "before
  a fourth exhausts memory"; on Llama-3.1-8B, the second sequence does.
- All layers' keys and values "after rotary positional encoding" become a 4,096-coordinate int4 vector,
  packed into a 2,048-byte code. The first four attention-sink tokens and the latest 128 tokens stay in
  bf16, "following the windowing design used by StreamingLLM".
- The takeaways put the code at "64-72x smaller than bf16". The body does not break that range down by
  model.

### Memory traffic

- Reading the full code twice, once for scores and once for values, "would move 4 KB per layer, roughly
  matching Qwen3's bf16 traffic".
- Instead, each layer reads a 1,536-coordinate slice: 256 globally shared coordinates plus a
  1,280-coordinate local sector. "Each pass reads 768 bytes, bringing total per-layer traffic to 1.5
  KB, 2.67× below bf16."
- Local sectors wrap around as a ring. In the paper's tests the ring "reduced 32k copy errors by 30% to
  34% compared with open bands, with 0.00 ms of measured kernel overhead".

### Attention without reconstruction

- For keys, the decoder weights are applied to the query before scoring against the int4 codes. For
  values, the softmax-weighted sum of codes is computed first and the value decoder is applied once.
  This is "algebraically equivalent to decoding each selected code first, making the learned codec the
  sole approximation step."
- The kernel "inserts the 4-bit value into a prepared fp16 exponent field and subtracts a constant",
  avoiding a separate bf16 reconstruction buffer.
- Training sequences "contain repeated passages and position jumps to stabilize copying during
  free-running generation".

### Results

| Model and cache | LongBench (8 tasks × 50 prompts) | 32k RULER retrieval |
| --- | --- | --- |
| Qwen3-4B, bf16 | 57.31 | Reference |
| Qwen3-4B, KVBits | 56.92, or 99.32% of bf16 | 100% on single-needle, multi-key and multi-value |
| Qwen3-4B, KVBits plus 50% SnapKV | 99.37% of bf16 at 144× raw compression | Not reported |
| Llama-3.1-8B-Instruct, KVBits | 98.83% of bf16 | Matches bf16 on needle tasks |

- Speed was measured on one 24 GB NVIDIA L4 at 32k tokens. At matched batch sizes of one to three,
  KVBits decodes Qwen3-4B 1.09× to 1.13× faster than PyTorch FlashDecoding with a bf16 cache.
- Maximum batch: Qwen3-4B goes from 3 (batch 4 out of memory) to 64, "or 2.05 million cached tokens",
  a peak throughput gain of 2.01×. Llama-3.1-8B-Instruct goes from 1 (batch 2 out of memory) to 32, a
  gain of 5.25×.
- Against a materialize-then-attend implementation using the same 2 KB cache, "similar to
  PiedPiperKV's execution model", direct attention runs 7.9× to 9.0× faster.
- The Qwen3-4B codec adds 453.8 MB, "equal to 5.6% of the model's weight footprint", recovered after
  "approximately 3,100 cached tokens".

## Why it matters

KVBits attacks the KV cache along a different line from the methods already in the vault. Per-layer
quantization (KIVI, "about 2 bits per value") "Retains redundancy shared across layers". Eviction
loses context. The cross-layer compressors KVTC and PiedPiperKV reach "20× to 45× smaller caches" but
"Materialize bf16 data before attention". KVBits claims all three gains at once: cross-layer
compression, no eviction and no reconstruction.

It is also a capacity result on the same 24 GB L4 class as the vault's one-L4 weight-quantization
example. That makes the runtime-memory axis, which weight compression leaves open, concrete.

## Tensions / open questions

- Units. The 2.01× and 5.25× figures are "Peak throughput gain" at very different batch sizes, and
  the capture does not define throughput. If it means aggregate decode tokens per second, each of the
  64 Qwen streams runs at roughly a tenth of a bf16 stream's speed at batch 3. That is reviewer
  arithmetic (2.01 × 3 / 64 ≈ 0.09); the capture gives no per-stream speed at maximum batch.
- The takeaway says "losslessly", but the body supports only the narrower point that reordering adds
  no approximation beyond the learned codec. LongBench retention is 99.32% and 98.83%, not 100%.
- Prefill latency "remains comparable to bf16", and prompts below roughly 3,000 tokens gain nothing.
- Each codec is model-specific and trained to a horizon (36,864 tokens for 32k inference). "A 128k
  deployment requires another healing run with a larger horizon."
- The speed baseline is "PyTorch FlashDecoding with a bf16 cache". No production serving engine,
  paged cache or quantized-cache baseline is reported, and "The throughput measurements cover a single
  L4 configuration."
- The project "lists a Qwen3-32B codec", yet "Broad testing on 32B to 70B models and long reasoning
  traces remains future work".
- All figures are the paper's own. Nothing reports an independent replication.

## Affected pages

- [[KV Cache]]
- [[Model Quantization and Efficiency]]
- [[Inference Efficiency Frontier]]
- [[Alpha Signal]]

## Raw capture

- [[knowledge-base/raw/sources/Hashgrid's KVBits Fits 64 Long-Context Streams Where bf16 Fits Three]]

## Citations

- Source URL: <https://alphasignal.ai/paper/hashgrid-s-kvbits-fits-64-long-context-streams-where-bf16-fits-three>
  (the captured link carried `utm_campaign` and `utm_source` tracking parameters, removed here).
- Attribution: AlphaSignal newsroom (capture `author` field, brackets stripped), reporting Lucian
  Bicsi's paper. The article links the arXiv HTML version (2612.40502v1), the `hashgrid-labs/kvbits`
  repository and the codec weights on Hugging Face. None of them was captured or followed.
- Dates: published December 28, 2026 (capture frontmatter), used for the source ID; captured December
  30, 2026. A paywall banner at the top of the capture is excluded.

## Related pages

- [[KV Cache]]
- [[Model Quantization and Efficiency]]
- [[Inference Efficiency Frontier]]
- [[Alpha Signal]]
- [[Hugging Face]]
- [[Qwen]]
- [[Mofi Rahman - Quantizing LLMs on GKE]]
- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
- [[Prateek Singh - KV Cache and TurboQuant]]
- [[Alpha Signal - How DeepSeek Made a Bigger Model Cheaper to Run]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
