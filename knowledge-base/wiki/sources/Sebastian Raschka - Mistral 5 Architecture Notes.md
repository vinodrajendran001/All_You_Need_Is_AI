---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-18-raschka-mistral-5-architecture
source_title: "Mistral 5 Architecture Notes"
source_author: "Sebastian Raschka"
source_url: "https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html"
tags:
  - source/summary
  - sparse-attention
  - linear-attention
  - mixture-of-experts
  - local-inference
source_ids:
  - src-2026-12-18-raschka-mistral-5-architecture
status: active
---

# Sebastian Raschka - Mistral 5 Architecture Notes

## Summary

Raschka reconstructs the Mistral 5 Flash and Nano preview architectures from model documentation and
implementation details, then measures text-only Nano on a DGX Spark against earlier Qwen4 runs. He
distinguishes the cost of looking up old tokens, updating recurrent memory and scheduling experts, and
shows why the configured context window matters even when the prompt is much shorter.

## Key claims

- Flash has 52 decoder blocks and Nano 40. Counting their feed-forward sublayers separately gives the
  advertised 92 and 72 because some blocks skip the feed-forward step entirely.
- Only eight Nano blocks use softmax attention. Each shares one key and value head and a selection of up
  to 2,048 positions across the query heads. Later queries may choose different positions, so unselected
  entries remain in the cache.
- The other 32 Nano blocks use Gated DeltaProduct: three successive writes with different keys, values
  and strengths to the same fixed-size matrix, followed by one read.
- Flash routes ten of 512 experts from the input before attention, in a 1,536-dimensional space rather
  than the 5,632-dimensional residual stream. The routed branch can overlap attention, while the shared
  expert must wait.
- At an 8,192-token window with FP16 cache and no speculative decoding, text-only Nano generated 22.2
  tokens/s after a 512-token prompt and peaked at 56.2 GiB above idle. Qwen4 with its n-gram table on
  SSD reached 54.7 tokens/s and peaked at 21.8 GiB. For the same 30,720-token Nano prompt, reducing the
  configured window from 1,048,576 to 32K saved 20.7 GiB, split roughly evenly between cache and compute
  buffers.

## Why it matters

A sparse read, a bounded recurrent state and a shorter scheduling dependency each target a different
cost. None alone determines how much memory an inference engine reserves or how fast it generates.

## Tensions / open questions

The local measurements used different llama.cpp builds and quantization schemes, one warm run per prompt
length for Nano versus six-run medians for Qwen4. The million-token setting was an allocation test, not
a million-token prompt. Artificial Analysis changed both harnesses and benchmark mix between its
intelligence and coding indexes.

## Affected pages

- [[Mistral]]
- [[Sparse Attention]]
- [[Linear Attention and Recurrent Memory]]
- [[Mixture of Experts]]
- [[Sebastian Raschka]]

## Raw capture

- [[knowledge-base/raw/sources/Mistral 5 Architecture Notes]]

## Citations

- Source URL: <https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html>
- Attribution: Sebastian Raschka.

## Related pages

- [[Mistral]]
- [[Sparse Attention]]
- [[Linear Attention and Recurrent Memory]]
- [[Mixture of Experts]]
- [[Sebastian Raschka]]
- [[Alpha Signal - How Looped Transformers Are Reshaping Local AI]]
