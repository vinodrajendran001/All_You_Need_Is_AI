---
type: concept
created: 2026-05-18
updated: 2026-12-11
tags:
  - concept
  - llm
  - transformers
  - attention
  - inference
source_ids:
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-05-18-hanfang-pytorch-practice
  - src-2026-06-03-fareed-khan-train-llm-from-scratch
  - src-2026-06-10-0xkato-how-llms-actually-work
  - src-2026-06-17-prateek-singh-kv-cache-turboquant
  - src-2026-06-28-mayank-pratap-singh-timesformer
  - src-2026-06-30-alisa-liu-book-of-llms
  - src-2026-07-01-anastasiia-alekseeva-parallel-training
  - src-2026-07-02-alyona-vert-ai-concepts-2026
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-09-09-raschka-astra-looped-hidden-reasoning
  - src-2026-09-29-raschka-text-classification-jev
  - src-2026-10-05-bytebytego-lost-middle
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-19-cammarata-networks-already-clean
  - src-2026-11-10-goodfire-neurons-interpretable-basis
  - src-2026-11-06-doubleai-llms-redesign-themselves
  - src-2026-11-09-erik-hoel-qualiaphobic-networks
  - src-2026-11-15-lewis-won-triton-to-cute-flashattention
  - src-2026-11-26-shiwei-liu-compression-to-looped-transformers
  - src-2026-12-08-apple-simplefold2
status: active
---

# Transformer Architecture

## Definition

A Transformer is an attention-centered neural-network architecture that combines contextual
representations with per-position transformations. In the decoder-only language-model pattern
emphasized by the vault, token embeddings pass through position-aware, causally masked attention
and MLP blocks before projection to next-token logits. Encoder and classification variants need
not use that mask or generate text.

## Why it matters

This is the core blueprint behind most of the vault's LLM-related material. If this page is clear, other topics such as pretraining, SFT, RLHF, RoPE, KV cache, and quantization become much easier to place.

## Current synthesis

- The PocketFlow tutorials make the decoder-only GPT pattern legible by separating it into a few stable parts: **token embeddings**, **position handling**, **causal self-attention**, **MLP blocks**, **residual connections**, **layer normalization**, and the **autoregressive generation loop**.
- The attention tutorial isolates the central move: static token vectors become context-sensitive because each token forms **queries, keys, and values**, scores other tokens with scaled dot products, applies a causal mask, and mixes information with a weighted sum.
- The broader Transformer tutorial shows that the model's power is not from one exotic component but from **stacking many identical blocks**. Each block alternates relational computation (attention) with per-token transformation (MLP), while residual paths and normalization keep optimization stable.
- The RoPE tutorial reframes positional encoding as a property of the **attention calculation itself**. Instead of adding a learned absolute position vector to the input, RoPE rotates Q/K vectors so their dot product naturally depends on **relative distance**, which better matches how language patterns recur at different offsets.
- The KV-cache tutorial highlights that architecture is not just a training-time blueprint; it also determines inference behavior. In naive generation, the model repeatedly recomputes keys and values for the entire prefix. KV cache turns this into **incremental decoding** by storing past K/V tensors and computing only the new token's additions.
- Put differently, the PocketFlow material makes Transformer understanding happen on three levels at once:
  - **Representational** — embeddings plus positional structure
  - **Relational** — attention as context construction
  - **Operational** — caching and masking as the mechanics of real generation
- A useful durable takeaway is that modern LLM improvements often modify one of these layers rather than replacing the whole architecture: RoPE changes positional handling, KV cache changes inference-time state reuse, and quantization changes numerical/storage strategy.
- [[Han Fang - PyTorch Practice]] reinforces the implementation view with a from-scratch multi-head attention module that projects Q/K/V, reshapes them to `(batch, heads, seq, d_k)`, applies padding and causal masks inside scaled dot-product attention, and then concatenates heads back into the model dimension.
- [[Fareed Khan - Train LLM From Scratch]] adds a plain GPT-style baseline implementation: learned token and absolute position embeddings, repeated blocks of causal multi-head attention plus MLP, layer normalization, and a simple multinomial sampling loop for next-token generation. That is a useful complement to newer RoPE/KV-cache-oriented explanations because it makes the unadorned decoder-only backbone concrete.
- [[0xkato - How LLMs Actually Work]] fills in several gaps between those sources. It makes explicit that tokenization, embeddings, positional encoding, attention, feed-forward computation, residual accumulation, and the next-token loop are separate problems that later model families keep solving with slightly better choices rather than radically different blueprints.
- The article also clarifies some "modern stack" details that are easy to blur together:
  - **RoPE** is position information expressed inside Q/K comparisons rather than another additive input vector.
  - **GQA** is largely an inference-memory optimization: many query heads can share fewer key/value heads, reducing KV-cache pressure.
  - **RMSNorm + pre-norm** are part of the recipe that made very deep Transformers more stable to train.
  - **Speculative decoding** belongs to the generation loop side of the stack, not the training architecture proper.
- A useful vault-level synthesis from the article is that current model families differ less in fundamental layout than in **trained weights**, **scale/configuration**, and **post-training**. The transformer skeleton has converged more than vendor branding suggests.
- [[Prateek Singh - KV Cache and TurboQuant]] makes the operational side concrete enough that [[KV Cache]] now deserves its own page. KV cache is not only "store old K/V tensors"; it is the main memory surface for long-context decoding. GQA, MQA, MLA, PagedAttention, token eviction, predictive skipping, and TurboQuant all exist because the attention architecture's cached state grows linearly with context.
- [[Mayank Pratap Singh - Transformers for Video - TimeSformer]] extends the same attention skeleton beyond text and images into the spatiotemporal setting. It shows that the quadratic cost of attention can be controlled by **factorizing it along structured axes** — TimeSformer's divided space-time attention runs temporal then spatial attention with separate Q/K/V projections, cutting cost from `NF+1` to `N+F+2` keys per query while improving accuracy. This is the video branch of the architecture, developed on its own page [[Video Transformers]].
- [[Alisa Liu - Book of LLMs]] adds an interview-oriented consolidation of this same architecture: Attention, **RMSNorm**, the **SwiGLU FFN** (`(xW₁) ⊙ Swish(xW₂)`), and **RoPE**, plus an unusually explicit "accounting" view — how to count parameters, activation memory, and forward/backward FLOPs. That accounting framing is a useful study layer for the rapid-fire technical-discussion round described in [[ML Research Interview Preparation]].
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]] maps *where the compute lives*: almost all of a layer's weight sits in its linear projections — the Q/K/V and output projections in attention and the two MLP GEMMs — while layer norm, softmax, and residuals are element-wise "rounding error." That distribution is exactly why splitting a model across devices means splitting those matrix multiplies, and why attention's head-independence and the MLP's column/row structure are the seams [[Distributed Training Parallelism|tensor parallelism]] cuts along.
- [[Alyona Vert - AI Concepts and Techniques in 2026]] flags two 2026 directions that treat the *stack of blocks* as more than a fixed pipe: **depth as an addressable dimension** (Kimi's Attention Residuals let the residual stream choose which earlier layers matter; ByteDance Seed's Mixture-of-Depths Attention lets heads retrieve K/V from previous layers), and **DeepSeek's mHC (Manifold-Constrained Hyper-Connections)**, which adds geometric constraints (doubly stochastic matrices, Sinkhorn-Knopp) so inter-layer routing can be more flexible than residual connections without vanishing or exploding. These are frontier signals to track rather than settled replacements for the converged skeleton above.
- [[Changyi Yang - Why MLA and MTP Fight Each Other]] gives the attention-variant lineage a unifying explanation the "KV-cache savings" framing misses. Counting FLOPs and bytes for single-token decode collapses MHA, GQA, MQA, and MLA into one formula with a sliding KV-head count — `1 → H_q/H_kv → H_q → ~2H_q` — in which context length and head dimension cancel entirely. Read this way, **the lineage is a ladder of data reuse**: GQA and MQA reuse one KV across more query heads, and MLA goes further by having a single latent serve as both K and V. Two corrections to common intuitions follow: removing KV heads does not reduce FLOPs (only HBM traffic), and the whole line is a **decode** story — in prefill each K/V is already reused by every later query token, so the reuse is free and even plain MHA is compute-bound. RoPE complicates the picture, since position-dependent rotation breaks the associativity that MLA's absorption relies on; DeepSeek's answer is a RoPE-free absorbed latent plus a small shared RoPE-carrying key segment used for scoring only. See [[Arithmetic Intensity and the Roofline Model]].

- [[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]] is a first-party case of plain transformers replacing domain-specific machinery outside language. SimpleFold2 generates biomolecular structures "with standard transformer blocks, without the pair representations, triangle updates, deep MSA encodings, or equivariant modules of AlphaFold-style models", and claims that "Because every layer is ordinary attention or an MLP, SimpleFold2 inherits the efficiency and scaling behavior of modern transformers". Two limits apply. The README reports no accuracy comparison, so whether the simpler stack matches specialized models is not shown here. And its separate confidence head does have "a pair representation with triangle multiplicative updates", so the specialized machinery is removed from generation but not from scoring. See [[Flow Matching]] and [[Apple]].

## The attention-kernel lineage

[[Wafer - AI Performance Engineering Resources]] supplies the IO-aware attention lineage this page has referenced only in passing. **FlashAttention** made exact attention memory-efficient by tiling and never materializing the full attention matrix; **FlashAttention-2** improved work partitioning and parallelism; **FlashAttention-3** exploits Hopper's asynchrony and low precision. The list also carries **FlashInfer** for serving-side attention kernels and **FlashMLA** for DeepSeek-style latent attention on Hopper.

This lineage matters to architecture, not only to implementation. FlashAttention did not change what attention computes — it changed what attention *costs in memory traffic*, which is what made long contexts economically viable and therefore what made the architectural choices around context length possible at all. See [[Arithmetic Intensity and the Roofline Model]] for why the win is measured in bytes moved rather than FLOPs, and [[GPU Kernel Optimization]] for the class of transformation involved.

[[Lewis Won - Rewriting My Triton FlashAttention Kernel in CuTe DSL, One Optimisation at a Time]] makes
FlashAttention-2's improved work partitioning concrete for one forward kernel. Its 4 warps are stacked
along the query rows, so each row of the score tile stays inside one warp (and inside one 4-lane quad).
The online softmax's row maximum and sum then need only register shuffles, not a trip through shared
memory on every key block. The same algorithm without the surrounding data-movement choices (swizzled
shared memory, `ldmatrix` operand loads, `cp.async` copies) ran **2.5–2.8×** slower than a tuned Triton
kernel and PyTorch's SDPA. This again shows that the lineage's gains come from scheduling and data
movement rather than from a change to what attention computes. The figures are self-reported on one
RTX 4070 SUPER, forward pass only, head size 64.

## Layer reuse is a well-explored variation with a known and unflattering cost profile

[[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]] collects what is currently known about reusing transformer blocks with shared
weights — the clearest catalogue of the variation in this vault.

Three open-weight models with explicit loop arithmetic: **Nanbeige4.2-3B** (22-layer stack applied twice =
44 block applications), **Ouro-Thinking 2.6B** (48-block stack applied four times = 192 applications, with
a learned exit gate), and **Mixture-of-Recursions** (a learned per-token router choosing how many passes
each token receives). **Universal Transformers (2018)** established the pattern with adaptive halting.

The cost profile is the part worth remembering. Parameters roughly halve for the transformer blocks —
though embedding and output layers, about 25% of Nanbeige's 3B, do not benefit — while **compute stays
proportional to the unrolled depth**, because backpropagation runs through every application. And there is
**no KV-cache saving**: each pass needs its own entries, and Nanbeige's attempt to share and halve the
cache made the model worse. See [[KV Cache]].

Two results give the positive case. **SMELT** (September 2026), compute-matched MoE looped transformers up
to 54B non-embedding parameters, needs **6.8–18% less training compute for the same validation loss**. And
"Beyond Parameters: Virtual Logic Depth" finds the extra depth buys **multi-step reasoning rather than
memorization**.

A methodological caution attaches: MoR's comparison of expert-choice against token-choice routing
**reverses at 135M parameters** relative to larger scales, which Raschka draws out as evidence for "the
importance of running some experiments at scale."

Fuller treatment in [[Recursive Architectures]].

## Deep Pre-LN layers under-use their depth, and the residual path decides whether depth pays

[[Shiwei Liu - From Model Compression to Looped Transformers]] gives a mechanism for why deep Pre-LN
stacks under-use their depth. Liu's group calls it the **Curse of Depth**. Residual-stream variance
grows with depth, so the normalized branch loses influence and, under the analysed growth
conditions, the block Jacobian approaches the identity (Jℓ ≈ I).
- **Evidence.** In controlled LLaMA-130M experiments, deeper Pre-LN layers changed the
  representation less than Post-LN layers did. This matches the compression finding that deep
  layers prune more easily (see [[Model Quantization and Efficiency]]).
- **The fix.** **LayerNorm Scaling** multiplies the branch input by 1/√ℓ.
- **DepthBench.** At about **400M** fixed parameters, Full Attention Residuals (Kimi) and
  Hyper-Connections benefited from deeper, narrower shapes "much more consistently" than Pre-LN,
  which "gained little—or became worse".
- **Caveats.** Full and Block AttnRes "behaved differently", and fixed parameters "do not make all
  costs identical".

Liu concludes that "the residual connection helps determine whether depth is a productive scaling
axis at all". These are first-party results. They give the depth-as-addressable-dimension direction
flagged in the synthesis above some measured support. Liu's group carries the argument into looped
models, where the residual again decides whether reused layers do useful work; see
[[Recursive Architectures]].

## Classification does not require an autoregressive output loop

[[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]] traces
text classification from bag-of-words through recurrent, convolutional, and Transformer models.
ModernBERT is a bidirectional-encoder example; a scoring head over text, task, and candidate can
support a changing label set without free-form generation. That describes a design pattern, not
a disclosure of Jev's private architecture. A small output space also does not bound the reasoning
needed to choose correctly.

## Attention permission is not evidence use

[[ByteByteGo - The LLM Blindspot - Lost in the Middle]] adds a boundary to the causal-mask
explanation above. A final answer token may attend to earlier middle-position evidence; the mask
does not forbid it. Permitted attention does not guarantee that the model will retrieve, combine,
or faithfully use that evidence. Position-controlled task tests, not the mask alone or an
attention-weight visualization, establish the failure.

Longer accepted context and better positional machinery therefore do not by themselves prove
reliable long-context reasoning. The explainer's RULER comparison measures degradation with
length, not an isolated position effect or a universal token threshold.

## Architecture conversion can reuse learned projections

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] shows that choosing an
architecture and inheriting pretrained knowledge are not mutually exclusive. Priming tests
attention layers with sliding windows, converts tolerant candidates to state-space layers
using transferred Q/K/V projections and short alignment, then adapts the entire hybrid.

This complements the vault's shipped hybrid examples with a conversion procedure. It is not
a training-free swap: window sensitivity is a heuristic for selection, and the reported
near-source quality still includes measured tradeoffs. Retained attention provides
token-addressable representations, not guaranteed recall. Likewise, composing attention
caches and recurrent states to extend **128K to 256K** is a reported context-extension
experiment, not a lossless or unlimited-context guarantee.

## Block components also shape what can be read inside the model

[[Nick Cammarata - Neural Networks Are Already Clean]] argues that several details listed above
as training conveniences also decide how legible a trained network is. Its evidence is
first-party and comes partly from vision models rather than LLMs.

- **Residual connections and normalization.** InceptionV1 had no residual stream, and its last
  layer was roughly 5% interpretable with that era's tools. A ConvNeXt of the same size, with
  residual connections, LayerNorm, and a few other improvements, has about **99%** legible
  last-layer neurons. The essay notes these components were adopted to train deeper networks,
  not for interpretability.
- **The SwiGLU FFN has a double-negative regime.** The gated MLP multiplies a gate by a value, so
  when both are negative the output is positive. The neuron's positive pole then receives a
  sign-flipped "echo" that usually looks like its negative pole rather than its main job.
  For about **4%** of neurons in the audited language model (the worked example is a Qwen3-32B
  neuron), this sign-flipped leak fills the whole top of the activation list, which can mislead
  top-k labeling. Ablating it network-wide reportedly raises
  most benchmarks but lowers some reasoning ones; the authors did not investigate why and suggest
  architecture designers examine it. In vision SwiGLU models, the value tends to learn broad
  families and the gate narrower ones.
- **The companion paper measures that regime and links it to reasoning length.** In
  [[Curt Tigges et al - Neurons as an Interpretable Basis]], on Qwen3.6-35B-A3B, double-negative
  (Q3) activations are about one third of all neuron activations. They are rare among the most
  causal cells: **1-8%** of the top 100, against **35-36%** of all routed cells. Ablating them does
  less damage than ablating the other regimes, with one exception: on 24 GSM8K problems selected
  because removing them curtailed reasoning, reasoning fell from **1,550** tokens on average to
  **176**. Patching real Q3 activity back in kept reasoning long even when it was time-reversed
  (**13/17**) or taken from another problem (**10/15**). The same quarter of it as a contiguous
  block did not (**1/17**). The authors suggest Q3 works through "aggregate properties" of its
  activity and leave the mechanism to future work. The essay's **4%** (neurons whose top activations
  are a sign-flipped leak) and this one-third share are different measures.
- **A reader's gate can select which meaning of an upstream neuron it hears.** The same paper's
  worked example is a neuron with two unrelated modes, oral surgery and marine environments, that
  writes one output direction. Downstream readers take it in through their up-projection, while
  context "primers" feed their gate. Because a SwiGLU unit fires only when both are active, each
  reader fires only for its own mode. This is one worked circuit, not a general result.
- **A residual coordinate can act as a hidden scale knob.** In ConvNeXt, nearly all activation mass
  sat in one unread dimension that, through LayerNorm, scales every other dimension. Setting it
  aside made the residual-stream maps readable. Narrowing the stream four and eight times, to
  **46** dimensions in the last block, cut accuracy from **72% to 60% and 39%**. The maps became
  noisier but not interleaved. The authors say they do not know whether language models need a
  similar fix.
- **Attention versus MLP neurons.** The essay explains much of attention through where heads look
  and which neurons they read and write. It estimates that global head names would add only
  about **5%** explanatory value, and notes that Qwen3-32B has a few thousand heads against more
  than a million neurons. It treats attention as largely unexamined, not solved.

These are claims from one research group's essay and companion paper rather than an architectural
consensus. They add a criterion this page lacked: an architecture choice can change what an
inspector sees as mess, separately from whether it changes what the model can compute. See
[[Mechanistic Interpretability]].

## The architecture can change during training

The blueprint on this page is normally fixed before training starts.
[[DoubleAI - Can LLMs Redesign Themselves as They Train]] reports early experiments in which a
coding agent changes it mid-run. The agent inserts **code layers**: small programs added to a
block's residual update behind a learnable gate that starts at zero. The update becomes
`h = h_prev + Attn(h_prev) + MLP(h_prev) + g · code(h_prev, ...)`, so the network is unchanged at
insertion and gradient descent decides how far to open `g`.

- **Reaching past a sliding window.** A 124M-parameter model attends only to its last **500**
  tokens. The authors gave it an exact-match lookup, which retrieves the tokens that followed
  earlier occurrences of the last three tokens. It adds them to every attention head at every
  layer, where they are scored by the head's query-key product like positions inside the window.
  The lookup has no parameters of its own. Inserted at step 1,200, it gave **72%** recall of
  variables defined 600 to 4,000 tokens earlier, against **55%** when present from step 0,
  "despite near-identical loss curves".
- **Exact programs beside learned circuits.** On CLRS-Text's thirty algorithms, a twelve-layer,
  86M-parameter transformer plateaus at **55%**. With ten code layers added during training it
  reaches **84%**, and accuracy at input sizes between those seen in training rises from **33%**
  to **79%**. In some code layers, a learned projection turns hidden states into the program's
  inputs and a second one adds its exact result back to the representation.
- **Cost.** Standard blocks run on fast hand-tuned kernels. Code layers need their own: an agent
  that adds layers during training "has to make them fast as well as correct".

The authors say their results "challenge" the fixed-architecture paradigm, and list "Going beyond
transformers" as a direction. The evidence is a first-party blog with no seeds or error bars. The
code-layer experiments use small models of 86M to 286M parameters. The post's larger-model
results, on DeepSeek and Qwen, change how answers are sampled rather than the architecture. On
CLRS-Text the agent "already knows how to solve the tasks", so part of the gain is known
algorithms written in as code. Whether such edits help large pretrained models is untested here.

## Block design as a proposed consciousness lever

[[Erik Hoel - Qualiaphobic Artificial Neural Networks]] proposes judging transformer components by a
criterion the sections above do not use: how many theories of consciousness an architecture could
"host". It is a position paper, and it tries none of its proposals itself. Three of them touch this
page.

- **A workspace-like function can be ablated.** Hoel cites Anthropic research that identified a
  "global workspace" in Claude. Much of its function could be ablated without much loss of
  linguistic capacity, but multistep reasoning declined and introspective or first-person language
  fell. He reads this as initial evidence that architectures can be redesigned to fail global
  workspace theory. The vault has not read that study.
- **Self-repair complicates the test.** Transformers can "self-repair" after similar operations, so
  the function could move somewhere unnoticed. Hoel suggests adapting conditional co-ablation from
  [[Mechanistic Interpretability]].
- **Routing as erasure, and lookup tables.** A variant of switch-transformer routing
  ([[Mixture of Experts]]) could discard or store computation outside what each input strictly
  needs, and lookup tables could replace significant portions of matrix multiplication. Neither
  comes with a measured capability cost.

Like the legibility criterion above, this gives a reason to choose a block design that is separate
from what the model can compute. The wider argument is on [[AI Consciousness and Moral Patienthood]].

## Open questions

- How far can the current attention-centric blueprint scale before alternative architectures become more attractive for long-context reasoning?
- Which efficiency techniques should be treated as architectural essentials versus implementation details?
- If attention-variant design is really data-reuse design, is the reuse ladder exhausted at "one latent serves as both K and V," or is there a further rung?
- Would removing SwiGLU's double-negative regime change capability, legibility, or both, and why does network-wide ablation of it lower some reasoning benchmarks? The companion paper ties it to reasoning length (on 24 GSM8K problems selected because removal curtailed reasoning, it fell from 1,550 to 176 tokens) but leaves the mechanism open.
- Do architecture edits made during training, such as gated code layers or an exact-match lookup beyond the attention window, help beyond small models, and what do they cost at inference time?
- If a workspace-like function can be ablated with little loss of linguistic capacity, what does the accompanying loss of multistep reasoning cost, and does the function stay removed once self-repair is controlled for?

## Related pages

- [[Erik Hoel - Qualiaphobic Artificial Neural Networks]]
- [[AI Consciousness and Moral Patienthood]]

- [[Nick Cammarata - Neural Networks Are Already Clean]]
- [[Curt Tigges et al - Neurons as an Interpretable Basis]]
- [[Mechanistic Interpretability]]
- [[Mixture of Experts]]

- [[DoubleAI - Can LLMs Redesign Themselves as They Train]]
- [[Automated AI Research]]

- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
- [[ByteByteGo - The LLM Blindspot - Lost in the Middle]]
- [[Typed Probabilistic Decision Models]]
- [[Context Engineering]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[The Pocket]]
- [[Han Fang - PyTorch Practice]]
- [[Fareed Khan - Train LLM From Scratch]]
- [[Alisa Liu - Book of LLMs]]
- [[0xkato - How LLMs Actually Work]]
- [[Changyi Yang - Why MLA and MTP Fight Each Other]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[Video Transformers]]
- [[Mayank Pratap Singh - Transformers for Video - TimeSformer]]
- [[KV Cache]]
- [[LLM Inference]]
- [[Prateek Singh - KV Cache and TurboQuant]]
- [[LLM Training Pipeline]]
- [[Distributed Training Parallelism]]
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]]
- [[Alyona Vert - AI Concepts and Techniques in 2026]]
- [[Neural Network Fundamentals]]
- [[Model Quantization and Efficiency]]
- [[AI Knowledge Base Overview]]
- [[Wafer - AI Performance Engineering Resources]]
- [[GPU Kernel Optimization]]
- [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
- [[Recursive Architectures]]
- [[Latent-Space Reasoning]]
- [[Sebastian Raschka]]
- [[Lewis Won - Rewriting My Triton FlashAttention Kernel in CuTe DSL, One Optimisation at a Time]]
- [[Shiwei Liu - From Model Compression to Looped Transformers]]
- [[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]]
- [[Flow Matching]]
- [[Apple]]
