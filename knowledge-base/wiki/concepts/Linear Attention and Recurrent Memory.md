---
type: concept
created: 2026-08-03
updated: 2026-12-31
tags: [concept, transformers, attention, memory]
source_ids:
  - src-2026-07-27-neural-avb-looped-transformers
  - src-2026-07-27-waterloo-intern-gpt2-to-kimi-k3
  - src-2026-04-20-moonshotai-flashkda-v1
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-09-02-raschka-astra-looped-transformers
  - src-2026-09-07-semianalysis-tpu-inferencex
  - src-2026-09-12-zhang-recurrent-looped-transformer
  - src-2026-10-01-neuralink-unlabeled-brain-pretraining
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-11-samarin-speculative-decoding
  - src-2026-10-22-agrawal-qwenputer
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-10-alphasignal-latent-sparse-attention
  - src-2026-11-30-ai2-olmicro
  - src-2026-12-04-huggingface-welcome-qwen4
  - src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
  - src-2026-12-14-alphasignal-qwen4-cloud-grade-local
  - src-2026-12-18-raschka-mistral-5-architecture
  - src-2026-12-26-inclusionai-ling-3-3-flash
status: active
---

# Linear Attention and Recurrent Memory

## Definition

Linear-attention and recurrent-memory architectures replace token-addressable attention state with a
fixed-size state updated as tokens arrive. They trade exact retrieval of an arbitrary earlier token for
bounded memory and potentially linear-time sequence processing.

## Why it matters

Standard attention's cost is the reason most of the vault's inference material exists: the KV cache grows with
conversation length, and a 70B model with an 8k conversation needs a few GB **per request** — see [[KV Cache]].
Several techniques on [[Inference Efficiency Frontier]] work around that growth. Linear attention
changes the state representation itself rather than merely compressing a per-token cache;
hybrids retain that cache in their attention layers.

The trade is real and not free. A fixed-size state cannot losslessly hold an arbitrary history, so the design
question is never "linear or quadratic" but **where to spend the exact-retrieval budget** — which is why the
architectures that ship are hybrids.

## Current synthesis

- Looped transformers repeatedly apply shared blocks, trading depth-specific parameters for more recurrent
  computation. The passes remain sequential, and a larger conventional Transformer generally wins at matched
  compute; recurrence must earn its storage advantage rather than treating repeated FLOPs as free.
- Delta and gated-delta updates aim to control interference as new information overwrites the state.
- Hybrid designs periodically retain full attention, reserving token-addressable retrieval for positions where
  recurrence is insufficient.
- Kimi Delta Attention and FlashKDA belong to the systems side of this branch: architecture choices only become
  useful at scale when the recurrent update is implemented as a numerically stable, fused kernel.

## Parameter count is not active cost

[[@waterloo_intern - From GPT-2 to Kimi K3]] frames seven years of architecture change through a striking
ratio: Kimi K3's **2.8T total parameters** are about **22,580x** GPT-2's roughly **124M**. But Kimi's sparse
MoE and hybrid attention/recurrent design make that a capacity comparison, not a compute comparison. Its 23
four-layer macrocycles use three Kimi Delta Attention layers followed by one Multi-head Latent Attention
layer, while all but the first feed-forward layer use latent experts. The system therefore spends only part
of its total parameter capacity per token and only part of its depth on token-addressable attention.

The source is a secondary visual explainer, so the numbers should be checked against primary technical
reports before use as benchmark evidence. Its durable lesson is narrower: parameter growth alone cannot
describe how the architecture's active compute or long-context state changed.

## A shipped hybrid ratio

[[adlrocha - Base Models Stopped Being the Bottleneck]] gives the vault a concrete, released instance of the
hybrid pattern above. **Qwen3.8-27B** is built as **64 layers arranged as 16 repeats of three Gated DeltaNet
blocks plus one Gated Attention block**, with multi-token prediction.

The **3:1 ratio** is the interesting number. It is a published answer to the question the synthesis above
leaves open — how much full attention a hybrid needs — and it says that in a production model, three quarters
of the layers can run recurrent updates provided one quarter retains token-addressable retrieval. No ablation
justifying 3:1 rather than 2:1 or 7:1 is offered, so it should be read as one lab's operating point rather
than as a discovered optimum.

The model is built on a Qwen3.5 foundation, with the config still declaring `model_type: qwen3_5`. See
[[Qwen]].

## The context policy can undo the architecture

Qwen3.8 pairs that architecture with a decision that pushes the opposite way. **`preserve_thinking` is on by
default**, retaining the thinking blocks of every historical message so the model can treat its own past
reasoning as working memory — with KV-cache reuse given as one of the three stated motivations.

These two choices are in tension, and holding them together is the point. A hybrid architecture exists to make
long contexts affordable; a retention policy that keeps every prior thinking block spends that affordability
back. Whether the net is favourable depends on the workload, and nothing in the release measures it — the
three stated motivations are mechanistic arguments rather than ablations.

The general lesson generalises past Qwen: **architectural context savings and application-level context
policies are separate budgets**, and a model's effective context cost is set by their interaction rather than
by either alone. See [[Context Engineering]] and [[Reasoning Effort Control]].

## A second shipped ratio, and the same missing curve

[[Sebastian Raschka - OpenAI Astra and Looped Transformers]] adds a parallel data point to the hybrid ratio
recorded above. Where Qwen3.8 fixes a 3:1 ratio of Gated DeltaNet to Gated Attention blocks, **Nanbeige4.2-3B
reuses a 22-layer stack twice** — a different lever on the same trade, buying capacity without buying parameters.
Its published operating point is more informative than Qwen's, because it comes with a cost: **two passes
retained roughly 75% of the token efficiency** of a standard architecture, and additional passes *"gave barely any
gains but made the training much slower and much more expensive."*

The shared feature of both results is what this vault should record most carefully: **neither is accompanied by
an ablation curve.** Qwen's 3:1 and Nanbeige's ×2 are each one lab's chosen point, reported as a conclusion
rather than as a measurement, on architectural axes where the interesting question is the shape of the trade
rather than any single setting. Two independent labs converging on "a small integer works, more does not help"
is suggestive, but it is not the curve.

## Hybrid recurrent models are a memory-allocation problem on real hardware

[[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]] supplies rare implementation detail on serving a **Gated DeltaNet** hybrid at scale,
and the wins are as much about memory layout as about the operator.

**Kernel-level optimisations:** algebraic rearrangement to overlap MXU and VPU work gave **+2.79% and
+4.48%**; register-spill slicing made the decode-64 kernel **~20% faster**; async state transfers added
**+11.3%**; and **GDN v3, which fuses Conv1D and GDN, reports 1.41x decode, 1.60x prefill and 2.14x mixed
— kernel-level figures only, with no end-to-end number given.**

**The allocation wins are larger than the arithmetic ones.** Compact allocation of recurrent state
reclaimed **~76 GiB of HBM**, growing the attention block pool **71%** and 1k8k throughput **18%**; holding
the recurrent state in **BF16 with FP32 arithmetic in VMEM** added a further **15%**. In a hybrid model
the recurrent state competes with the KV cache for the same HBM, so state compactness converts directly
into serving capacity — see [[KV Cache]].

The forward-looking item is that **TPUv8i triples on-chip SRAM to 384 MB**, sized to hold reasoning and
agentic KV cache on-chip, which changes the calculus for recurrent-state placement again.

## A complete recurrent state spans hidden state and cache

[[Yifan Zhang - Recurrent Looped Transformer]] defines state as both the decoder's recurrent output
and its layerwise sliding-window KV cache. The state persists continuously across prompt ingestion
and generation; encoder memory provides long-range access while the decoder's local cache retains at
most `W-1` historical entries per layer.

The proposal makes a useful correctness claim for training: detaching recurrent output, decoder KV,
or encoder-memory paths changes the gradient, and parameter updates invalidate cached states for
exact current-policy replay. No empirical quality or efficiency result is yet reported.

## Causal recurrent representations also operate outside language

[[Neuralink - Pretraining on 50,000 Hours of Unlabeled Brain Data]] describes a spike/channel
embedding and Perceiver front end followed by a **Mamba** temporal model, trained with a
spatially masked auto-Poisson objective. Full temporal causality supports online decoding without
future neural signals. This is recurrent representation learning over neural activity, not
ordinary next-token text generation or evidence of a JEPA implementation.

The headline **50,000+ hours** is the pooled available corpus, not a universal decoder's training
set. All live encoders are participant-specific, and pooled models have not improved online
performance. In one shown comparison, 30 seconds of labeled embeddings match about 3.5 minutes
of raw-spike labels; this is not an all-participant reduction factor.

The link to this page is causal state and label-efficient representations, not a measured
Transformer-versus-Mamba speed advantage. Cursor-control information transfer and calibration
burden remain task-specific outcomes, while universal and zero-shot decoding remain unsolved.
See [[Neuralink]].

## A pretrained model can reveal which layers to convert

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] adds a method for choosing
the hybrid layout rather than assuming a fixed ratio. Sliding-window sensitivity identifies
candidate layers; transferred Q/K/V projections and short alignment initialize state-space
replacements; full-model next-token adaptation then lets the layers coadapt.

The reported controlled ordering, **Gated KalmaNet > Gated DeltaNet > Mamba-2**, holds at the
tested data, adaptation budget, and hybrid ratio. Window tolerance is a selection proxy, not
a proof that fixed-state replacement is lossless. The pipeline uses less than **0.5% of the
donor's pretraining tokens**, while inheriting that donor's training cost. Token-addressable
"eidetic" attention is not guaranteed verbatim recall.

## A drafter can reintroduce the memory the target removed

[[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] adds a second state
budget to hybrid serving: a context-growing private cache in the drafter can compete with a
target designed to keep much of its history in fixed recurrent state. Its illustrative
five-layer BF16 cache consumes about **0.67 GB per request at 32,768 tokens**, excluding all
target allocations.

H-Spec instead reads selected target KV layers and rebuilds block state each round, avoiding
a context-growing private cache rather than all auxiliary memory. The synthesis is to price
the complete target-plus-drafter state, not multiply an architecture's standalone savings by a
speculation headline. No joint priming/H-Spec benchmark is established by these two sources.

## A compiled recurrent state can implement exact bounded RAM instead of learned compression

[[Divyansh Agrawal - Qwenputer - A Deterministic RISC-V CPU Inside Qwen3.5]] gives Gated
DeltaNet a deliberately different job. With its gate and beta fixed to one and one-hot keys
and queries, state rows become explicitly addressed, exactly overwritten memory slots.
Compiled RISC-V CPU layers precede unchanged Qwen3.5-4B weights; no training teaches the
language model this arithmetic.

This does not refute the fixed-state limit above. A finite address space can store a bounded
set of values exactly without losslessly representing an unbounded arbitrary history.
Ordinary learned Gated DeltaNet gates and keys do not automatically provide the compiled
construction's guarantee. The representation and write rule, not merely the layer-family
name, decide what can be recovered.

The author reports **18 million free-running instructions** without errors, but CPU
correctness is separate from the language model choosing the right calculation. Eleven added
layers, an **18.8 GB** checkpoint, and a custom driver also mean this is not a free precision
upgrade. Its **3,200 CPU trace tokens/s on an L4** measures execution trace, not chat speed.

## A third hybrid family, described by its trade-off rather than its ratio

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] reports NVIDIA's Nemotron 3 family as
interleaving Mamba, attention, and MoE layers in one network. Its explanation matches this page's
synthesis. During generation a Mamba layer's "state size and per-token update cost stay fixed", but
compressing a long history into a bounded state can make it "difficult to retrieve content in a
precise manner", so selected attention layers keep direct access to earlier positions. The larger
Super and Ultra models are said to keep the same hybrid Mamba-attention design.

Unlike Qwen3.8-27B's 3:1 and Nanbeige's ×2, the article gives no ratio of Mamba to attention layers
and no ablation, so it adds a third family to the hybrid pattern without adding a point to the
missing curve. Its value is the explicit statement of motive, agents that may make dozens of model
calls on one problem and so benefit from constant per-token cost, and of the cost, precise
retrieval. It is a secondary account of NVIDIA's documents, not the documents themselves.

## Retrieval over a subset instead of a fixed state

[[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
describes a different answer to the cost this page's architectures address. Latent sparse attention
(LSA), as the capture describes it, keeps every key and value but groups the keys into clusters in a
learned latent space. Each query is compared with the cluster centroids, and conventional attention
runs over the keys of the most promising clusters, plus a recent-token window and a few initial
tokens. A recurrent layer compresses history into a fixed state and gives up exact retrieval; LSA
keeps exact attention over a retrieved subset and pays instead with a search step and a full-size
cache. [[Sparse Attention]] covers that family.

The native variant, N-LSA, learns the clustering during ordinary next-token training. The capture
reports a **500-million**-parameter hybrid model trained at up to **128,000** tokens that matched
full attention's validation loss, trained **1.6x** faster per attention layer and **1.24x** faster
end to end, and retained more long-context accuracy than baselines such as sliding-window attention.
It does not say what the hybrid combines LSA with, so the result cannot be set beside Qwen3.8-27B's
3:1 or Nanbeige's x2 as another ratio.

The capture also contradicts this page. It describes **Qwen-3.8-27B** as a model "which uses full
attention", the baseline against which distilled LSA made prefill **72.4** times faster at 10 million
tokens.
"A shipped hybrid ratio" above, citing [[adlrocha - Base Models Stopped Being the Bottleneck]],
describes Qwen3.8-27B as 16 repeats of three Gated DeltaNet blocks plus one Gated Attention block.
The capture may mean that the model's attention layers are full rather than sparse, it may refer to
a different variant, or one source may be wrong. The vault cannot settle this, so both claims stay
on record. The capture is an unsigned newsletter item whose links are newsletter trackers.

## A 4:1 ratio, from a lab that also released the checkpoints

[[Ai2 - Introducing Olmicro]] adds a shipped operating point beyond the 3:1 recorded above for
Qwen3.8 and for Kimi K3's macrocycles. [[Ai2]]'s **Olmicro** suite (five fully open base models,
**275M** to **2.7B**) uses **80%** recurrent Gated DeltaNet layers and **20%** full attention. It
repeats a block of four Gated DeltaNet layers and one full-attention layer, so Ai2 raised its
earlier Olmo Hybrid ratio "from 3:1 to 4:1". As with Qwen3.8's 3:1 and Nanbeige's ×2, the post
gives no ablation explaining the choice, and it does not say what the move from 3:1 cost or gained.

Two details are new here.
- **No positional encodings.** The recurrent layers process tokens in sequence, so Ai2 drops RoPE
  and argues that context extension then needs no rescaling. The architecture stays the same through
  pretraining, mid-training and the extension to **64k**.
- **Checkpoints.** The release includes **1,707** intermediate checkpoints, data and code, so an
  outside lab could in principle study what the ratio does.

At **32,768** tokens, Ai2 concedes that Qwen3.5, Gemma 4 and Granite 4.0 H "achieve higher aggregate
long-context scores at similar or lower memory costs". Olmicro 2.7B leads Qwen3.5 4B and Gemma 4 E4B
on long-document question answering and in-context learning. The memory estimate behind the
ratio is on [[KV Cache]]. All results are first-party.

## Qwen4 keeps the 3:1 ratio and makes the attention layer selective

[[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] describes Qwen4-35B-A3B's
text decoder as one four-layer pattern repeated ten times: three **Gated DeltaNet** layers, which
update "a fixed-size memory as it reads each token", and one **Qwen Sparse Attention** layer that
can reach individual tokens anywhere in a **1M-token** context, up to 2,048 selected tokens per
query. That is the same 3:1 recurrent-to-attention ratio recorded above for Qwen3.8-27B, so the
generational change is in the attention quarter, not the ratio (see [[Sparse Attention]]). It is
also the first shipped case for the open question below about hybrids whose exact-attention layers
are sparse: the lab kept 3:1, but the post reports no ablation, so it does not show whether fewer or
more such layers would do.

Two practical side effects show that recurrent layers still limit which serving features apply.
SageMaker deployment disables LMCache because "the hybrid attention layers of Qwen4-35B-A3B aren't
supported by it", and an independent test found that vLLM's batch-invariant mode "is not supported
for GDN_ATTN" ([[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]); see
[[Inference Determinism]].

[[Alpha Signal - How Qwen4-35B Brings Cloud-Grade Intelligence to Your Device]] adds one memory figure for this hybrid: "In vLLM, a 1-million-token context takes 8 GiB of memory instead of 80 GiB under full-precision attention." It attributes this to the 10 QSA layers keeping a KV cache across 40 layers, while the Gated DeltaNet layers hold a fixed-size state. The baseline is not defined: neither the dtype nor whether it means all 40 layers as full attention is stated. The figure is relayed without a source, so it is an order-of-magnitude illustration rather than a measurement.

## Recurrent updates in the Mistral 5 previews

[[Sebastian Raschka - Mistral 5 Architecture Notes]]

Nano pairs 32 recurrent blocks with eight sparse softmax blocks. The 4:1 ratio hides a second design
choice: each Gated DeltaProduct block updates its memory three times before reading, so fixed state size
need not imply a single write per token.

## Seven recurrent layers between sparse attention layers

[[inclusionAI - Open-sourcing Ling-3.3-flash]] describes 63 KDA layers and nine compressed sparse attention layers, arranged seven to one in
each block. The post does not expand KDA. Reading it as Kimi Delta Attention, as elsewhere on this
page, gives a higher recurrent share than the earlier three-to-one and four-to-one examples.

The remaining attention layers also change their selection scheme, and the developer reports new
engine kernels. The release therefore cannot tell us how much a change in the layer ratio alone
would save.

## Open questions

- What determines the right full-attention ratio in a hybrid, and does it depend on task, sequence length, or
  scale? Qwen's 3:1 and Olmicro's 4:1 are datapoints without a curve.
- Does a recurrent state degrade gracefully or sharply as history exceeds what it can hold? The failure profile
  matters more for deployment than the average-case benchmark.
- Is `preserve_thinking`-style retention a net win on a linear-attention backbone specifically, where retained
  context is cheaper to carry than on a standard transformer?
- How much of the practical benefit is architecture and how much is kernel engineering? FlashKDA suggests the
  latter is a large share.
- Do these architectures change what [[Test-Time Scaling]] costs, given that reasoning traces are exactly the
  long, self-generated sequences they handle best?
- Nemotron, Qwen3.8, and Kimi K3 all keep some full attention. Is the retained fraction set by
  retrieval accuracy, by serving cost, or by convention? No source recorded here publishes the
  curve.
- If a hybrid's exact-attention layers used retrieval-based sparse attention, would it need fewer or
  more of them? The N-LSA hybrid's layer mix is not reported.

## Related pages

- [[Divyansh Agrawal - Qwenputer - A Deterministic RISC-V CPU Inside Qwen3.5]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]
- [[Speculative Decoding]]
- [[Neuralink - Pretraining on 50,000 Hours of Unlabeled Brain Data]]
- [[Neuralink]]
- [[@neural_avb - What Are Looped Transformers|@neural_avb - What Are Looped Transformers?]]
- [[@waterloo_intern - From GPT-2 to Kimi K3]]
- [[MoonshotAI - FlashKDA v1 Deep Dive]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Qwen]]
- [[Recursive Architectures]]
- [[Transformer Architecture]]
- [[KV Cache]]
- [[LLM Inference]]
- [[Inference Efficiency Frontier]]
- [[Context Engineering]]
- [[Reasoning Effort Control]]
- [[Test-Time Scaling]]
- [[Sebastian Raschka - OpenAI Astra and Looped Transformers]]
- [[Sebastian Raschka]]
- [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
- [[SemiAnalysis]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
- [[Sparse Attention]]
- [[Ai2 - Introducing Olmicro]]
- [[Ai2]]
- [[Small Language Models]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Inference Determinism]]
- [[Alpha Signal - How Qwen4-35B Brings Cloud-Grade Intelligence to Your Device]]
- [[inclusionAI - Open-sourcing Ling-3.3-flash]]
