---
type: concept
created: 2026-11-13
updated: 2026-12-31
tags:
  - concept
  - attention
  - long-context
  - inference
source_ids:
  - src-2026-11-10-alphasignal-latent-sparse-attention
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-09-14-alphasignal-deepseek-v4-1-flash
  - src-2026-10-13-zancato-model-priming
  - src-2026-12-04-huggingface-welcome-qwen4
  - src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
  - src-2026-12-18-raschka-mistral-5-architecture
  - src-2026-12-26-inclusionai-ling-3-3-flash
  - src-2026-12-30-tencent-hy-hy4-1-flash
status: active
---

# Sparse Attention

## Definition

Sparse attention lets each query attend to a **selected subset** of earlier keys instead of all of
them, and then runs ordinary attention over that subset. The subset can be fixed by
position, as with a sliding window of recent tokens plus a few initial tokens. Or it can be chosen
by content: a cheap indexer scores tokens or blocks and keeps the top-k, or a search over clustered
keys retrieves promising groups. This separates it from [[Linear Attention and Recurrent Memory]].
Those designs replace exact attention with a fixed-size state. Sparse attention keeps exact
attention but reads less.

## Why it matters

Full attention's cost grows with the square of context length.
[[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]] puts
it as doubling context roughly quadrupling the computation, and notes that coding agents accumulate
millions of tokens of context. The cost shows most in prefill, though decode also slows as every new
token consults the whole context (see [[LLM Inference]]). Sparse attention is one way the vault's
sources keep token-addressable access to very long histories without paying for every key. It also
changes the hardware picture: [[Arithmetic Intensity and the Roofline Model]] shows that selecting k
keys instead of L changes which kernel path wins.

## Current synthesis

### Four selection styles in the vault

1. **Fixed windows.** A recent-token window, sometimes with a few retained initial tokens. LSA keeps
   both alongside its retrieved keys. [[KV Cache]] lists sliding windows among its optimization
   families, and [[Small Language Models]] treats them as a runtime saving that trades away
   long-range memory. [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] uses
   sliding-window substitution as a probe: layers that tolerate it are candidates for conversion to
   fixed-state layers.
2. **Indexer top-k.** DeepSeek Sparse Attention (DSA) scores candidates with a smaller, cheaper
   indexer. In [[Changyi Yang - Why MLA and MTP Fight Each Other]], a DeepSeek-V3.2-style DSA keeps
   `index_topk = 2048` cached tokens.
3. **Block and hierarchical retrieval.** Methods that score blocks of neighboring keys instead of
   single keys. [[Alpha Signal - How DeepSeek Made a Bigger Model Cheaper to Run]] reports
   DeepSeek V4.1-Flash narrowing history to at most **2,048 blocks** and then selecting up to **512
   compressed positions**.
4. **Clustered search.** Latent Sparse Attention (LSA) groups keys into clusters in a learned
   latent space and compares queries with cluster centroids. Flat search checks every centroid;
   tree search follows a hierarchy of clusters.

### The selector can become the new quadratic cost

Sparse attention removes the dense score matrix but not the work of choosing. If the indexer still
looks at every earlier key or block, its prefill cost keeps growing quadratically. In the LSA
account, selection took **98%** of an attention layer's prefill time in a 10-million-token
experiment with GLM-5.3-Flash, which uses a variant of DSA. LSA's answer is to search centroids
rather than keys, although flat search still grows with the number of clusters. On one NVIDIA H200
at 10 million tokens, it reports a **22.7x** prefill and **4.6x** decode speedup for one GLM
attention layer against that sparse baseline. In end-to-end serving across eight H200 GPUs, the
reported gains fall to **2.2x** time to first token and **2.1x** time per output token. The gap
between layer and system numbers is the usual caution: attention is only part of a serving step.

DeepSeek V4.1-Flash's two-stage narrowing (blocks, then compressed positions) and LSA's tree
search both use hierarchy to bound selection cost. The vault has no source comparing them, and the
DeepSeek account reports no hardware, throughput or latency figures.

### Sparsity pays only past a threshold

[[Changyi Yang - Why MLA and MTP Fight Each Other]] shows that sparsity changes kernel choice. With
top-k selection, MLA's gather-by-index path drops from L to k, while the dense path still expands
the whole history. sglang's DSA backend therefore uses a threshold of exactly 2048, the same as
`index_topk`. Below it, top-k selects everything and the dense kernel is preferable. The LSA
account gives a matching caution: its gains "become much smaller in shorter context
tasks". The common reading, inferred here rather than stated by either source, is that sparse
attention is a long-context tool. Below some length, the bookkeeping costs more than it saves.

The threshold also marks where reproducibility can change. In
[[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]], Qwen4's indexer reads its top
**512** blocks of 4 tokens, so nothing is dropped until position **2,052**, "the first time the
indexer has to leave one out". From there vLLM's top-k kernel returned the same blocks in a new
order on every run, and with tied scores a different set, so greedy outputs diverged at 4K tokens
and beyond. A stable top-k removed the cold-run differences but is slower than the kernel. For
sparse-attention models, selection order and tie-breaking are therefore part of the numerics, not
only of quality, and tests below the selection budget will not see the effect. This is one model,
one GPU and one vLLM build; see [[Inference Determinism]].

### Selection is not storage

Reading fewer keys does not by itself store fewer. This separates sparse attention from the
token-eviction family in [[KV Cache]], which deletes low-importance tokens and so risks losing one
that matters later. A sparse selector keeps every token and chooses again for each query. LSA still
retrieves "the original keys" from the chosen clusters, so the full [[KV Cache]] must remain
addressable; the capture gives no memory figures for the cache, the centroids or the index. DeepSeek
V4.1-Flash pairs its sparse retrieval with a separately compressed global cache stored in FP4. In
the vault's sources, cutting reads and cutting bytes stored are separate design choices.

### Fixed windows are a weak stand-in for long-range retrieval

Two independent sources point the same way. Zancato reports that state-space hybrids beat
sliding-window hybrids even when the window receives **two to four times** the state-memory budget.
In the LSA account, natively trained LSA retained more long-context accuracy than baselines such as
sliding-window attention, in a **500-million-parameter** hybrid trained at up to 128,000 tokens.
Both are tested configurations reported by the methods' own authors. Neither supports treating a
local window as an adequate substitute for long-range memory, whether that memory is a recurrent
state or retrieved keys.

### Quality depends on the model

LSA's reported quality effect differs by model. On RULER, Qwen-3.8-27B with distilled LSA scored
**63.9** at 10 million tokens against **59.9** for full attention, while GLM-5.3-Flash lost up to
eight points at 2–5 million tokens against its own sparse baseline. A selector can help or hurt
retrieval depending on the model it is attached to. Both results are the researchers' own, relayed
by a newsletter.

### Relation to hybrids

Sparse attention and linear/recurrent hybrids answer the same pressure from opposite ends: read
fewer exact keys, or replace some attention layers with constant-size state. Native LSA was tested
inside a hybrid model, but the capture does not say what the other layers were, so it does not show
the two combined. The LSA account describes Qwen-3.8-27B as using "full attention", but the vault
records Qwen3.8-27B as a 3:1 hybrid of Gated DeltaNet and Gated Attention blocks (see
[[Linear Attention and Recurrent Memory]]). The likely reading is that its attention layers are
dense rather than sparse. The capture does not say whether LSA replaced all of them.

Qwen4-35B-A3B is the first shipped Qwen hybrid in the vault whose attention quarter is itself
sparse, so it does combine the two in one released model. Per
[[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]], three of every four layers
are Gated DeltaNet, and the fourth uses Qwen Sparse Attention: a small indexer groups tokens in
fours, averages their keys, and for each query picks up to **512** groups, so attention reads "up to
2,048 selected tokens and at most three more at the end". On the vault's arithmetic (512 groups of
4), nothing is left out below about 2K tokens of context, so the design's selection cost and
behaviour sit entirely past a threshold, in line with "Sparsity pays only past a threshold" above.
The post reports no ablation against dense attention, and its quality claims rest on a benchmark
image.

## What Mistral 5 selects at long context

[[Sebastian Raschka - Mistral 5 Architecture Notes]]

Mistral 5 combines sharing across heads with selection across positions. Nano's 16 query heads can
weight the same selected positions differently, but attending to roughly 0.2% of a full million-token
context does not mean the remaining 99.8% can be evicted.

## Compressing the index and capping the selected positions

[[inclusionAI - Open-sourcing Ling-3.3-flash]] describes a four-to-one sequence compression in Ling's sparse indexer. That ratio concerns what
is indexed. It does not say how many positions survive a query.

[[Tencent Hy Team - Hy4.1 Flash]] gives a different quantity: up to 2,048 positions via group selection in Hy4.1 Flash's sparse
layers, interleaved with sliding-window layers. Its drafter reuses the selected indices. A
compression ratio, a per-query selection budget and a window length describe different costs even
when both releases advertise a million-token context.

## Open questions

- Does sparse selection keep its quality at 10 million tokens across model families? The one
  two-model comparison in the vault is split.
- How much memory do cluster centroids, indexers and block summaries add on top of the KV cache? No
  source here reports it.
- Where is the crossover length for clustered search on real serving stacks? sglang's 2048-token
  threshold is for DSA kernels, not LSA.
- Can a natively trained sparse model at frontier scale match full attention? The only native
  result is a 500M model.

- Can a sparse selector's top-k be made order- and tie-stable at kernel speed? In the one Qwen4
  test, a stable top-k fixed cold runs but was slower, and a cold-versus-cached split remained.

## Related pages

- [[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
- [[Changyi Yang - Why MLA and MTP Fight Each Other]]
- [[Alpha Signal - How DeepSeek Made a Bigger Model Cheaper to Run]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Linear Attention and Recurrent Memory]]
- [[KV Cache]]
- [[LLM Inference]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[Transformer Architecture]]
- [[Small Language Models]]
- [[Inference Serving Engines]]
- [[Prefill-Decode Disaggregation]]
- [[DeepSeek]]
- [[Alpha Signal]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Qwen]]
- [[Inference Determinism]]
- [[Mixture of Experts]]
- [[inclusionAI - Open-sourcing Ling-3.3-flash]]
- [[Tencent Hy Team - Hy4.1 Flash]]
