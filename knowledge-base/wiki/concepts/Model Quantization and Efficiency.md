---
type: concept
created: 2026-05-18
updated: 2026-12-31
tags:
  - concept
  - llm
  - quantization
  - pruning
  - inference
  - efficiency
source_ids:
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-05-18-hanfang-pytorch-practice
  - src-2026-06-02-ycombinator-yc-paper-club-inference-diffusion-world-models
  - src-2026-06-02-dwarkesh-reiner-pope-chip-design
  - src-2026-06-02-dwarkesh-reiner-pope-flashcards
  - src-2026-06-03-liquid-ai-lfm2-5-8b-a1b
  - src-2026-06-04-efficient-reasoning-edge
  - src-2026-06-04-progressive-thought-encoding
  - src-2026-06-04-pace-efficient-reasoning
  - src-2026-06-04-extreme-ratio-cot-compression
  - src-2026-06-04-reasoncache
  - src-2026-06-04-difficulty-aware-entropy-regularization
  - src-2026-06-04-conpress
  - src-2026-06-04-dss-grpo-cot-compression
  - src-2026-06-17-prateek-singh-kv-cache-turboquant
  - src-2026-06-24-bytebytego-llm-vs-slm
  - src-2026-06-26-nithin-llm-inference
  - src-2026-06-29-maarten-grootendorst-visual-guide-quantization
  - src-2026-06-29-siddhant-rai-turboquant
  - src-2026-06-30-onur-sirin-local-llm-memory-hardware
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-08-26-bytebytego-how-to-make-llms-3x-faster
  - src-2026-09-01-bytebytego-shrink-language-model
  - src-2026-09-02-baseten-efficient-frontier-inference
  - src-2026-09-07-rai-lejepa
  - src-2026-09-13-rahman-quantizing-llms-gke
  - src-2026-09-23-bytebytego-model-customization
  - src-2026-09-21-bytebytego-big-model-cheap-hardware
  - src-2026-09-10-lenz-epd-multimodal-serving
  - src-2026-09-21-tiene-pruning-llms-ising
  - src-2026-10-13-zancato-model-priming
  - src-2026-08-12-bytebytego-knowledge-distillation
  - src-2026-10-21-ant-vllm-humming
  - src-2026-08-29-baseten-agentic-kernels-production
  - src-2026-10-27-bytebytego-apple-on-device
  - src-2026-11-04-raja-model-gpu-fit
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-11-pytorch-executorch-webgpu
  - src-2026-11-13-thinking-machines-end-to-end-4-bit-training
  - src-2026-11-12-nathan-barry-detllm-integer-inference
  - src-2026-11-05-intelligentlearn-inference-trade-offs-part-1
  - src-2026-11-24-intelligentlearn-inference-systems-part-4
  - src-2026-11-26-shiwei-liu-compression-to-looped-transformers
  - src-2026-12-07-alphasignal-local-llm-efficiency-playbooks
  - src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
  - src-2026-12-18-alphasignal-loyalai-6gb
  - src-2026-12-17-alphasignal-unsloth-deepseek-1214-ssd
  - src-2026-12-29-alphasignal-atomicchat-atomic-engine
  - src-2026-12-28-alphasignal-hashgrid-kvbits
  - src-2026-12-23-fermion-research-neutrino-2
status: active
---

# Model Quantization and Efficiency

## Definition

Model quantization and efficiency are the family of techniques used to reduce the memory, compute, latency, and fine-tuning cost of neural networks and LLMs without fully retraining or fully storing them in high precision.

## Why it matters

Capability alone is not enough. A model that is too large, too slow, or too expensive to adapt is not practically useful. The PocketFlow tutorials are valuable here because they show that "efficiency" is not one trick but a stack of bottleneck-specific methods.

## Current synthesis

- The `quantization` tutorial focuses on **numerical/storage efficiency**. It explains the affine mapping from floats to low-bit integers through scale and zero-point, then shows why the real deployment trade-offs live in choices such as weights-only quantization, mixed precision, per-channel granularity, group size, and the PTQ-vs-QAT decision.
- The core intuition is that LLM inference is often constrained by **memory bandwidth** as much as by raw arithmetic. Compressing weights reduces the amount of data that must be moved from memory to compute units.
- The Reiner Pope hardware lecture adds a physical reason low precision matters so much: arithmetic circuits scale roughly faster than linearly with bit width, while surrounding movement and storage costs stay stubbornly large. That is why smaller precisions such as FP4/FP8 can buy more than a naive 2x gain.
- The `kv_cache` tutorial targets a different bottleneck: **autoregressive recomputation**. Instead of re-projecting the entire prefix at every decoding step, the model stores past keys and values and only extends the cache with the new token's contribution.
- The YC Paper Club session broadens this page from storage/caching tricks to **algorithmic inference efficiency**. Its opening talk argues that inference itself is now a frontier research problem, using speculative decoding as an example of latency reduction beyond just quantization or KV-cache reuse.
- The Reiner Pope flashcards make the deployment-side bound explicit: per-token latency is the **max of compute time and memory time**. Batch size amortizes weight loads until either arithmetic or KV-cache fetch dominates, and long-context serving eventually crosses into a memory-bound regime that shows up even in API pricing.
- The `lora` tutorial addresses **adaptation efficiency** rather than inference speed. It freezes the large pretrained weight matrix and learns a low-rank update `BA`, which dramatically reduces the number of trainable parameters needed during fine-tuning.
- The Liquid AI LFM2.5 source adds **sparse activation and tokenizer efficiency** as additional levers. An MoE can keep total capacity large while reducing active compute per token, and a larger multilingual tokenizer can improve chars/token enough to lower practical context and throughput costs without changing the rest of the model.
- [[Efficient Reasoning on the Edge]] turns efficiency into a full reasoning stack rather than an isolated quantization recipe. Its main lesson is that edge viability can require co-design across LoRA adapters, switcher routing, budget-forced RL, KV-cache reuse, parallel test-time scaling, and a quantization setup such as **W4A16KV8** plus Quantization-Aware Modular Reasoning (QAMR).
- The new compression batch adds **reasoning-trace control** as another efficiency lever. Instead of only shrinking weights, activations, or active parameters, these papers shrink or replace the visible reasoning process itself: PACE, Extra-CoT, CEEH, DSS-GRPO, and ConPress shorten explicit CoT traces, while Progressive Thought Encoding and ReasonCACHE replace long token traces with fixed-size vector or KV state. See [[Reasoning Compression]].
- These techniques are complementary rather than competing:
  - **Quantization** shrinks stored model state.
  - **KV cache** speeds incremental generation by reusing intermediate attention state.
  - **LoRA** lowers the cost of changing the model during post-training.
  - **MoE / sparse activation** lowers the amount of the network that is active on each decoding step.
  - **Reasoning compression / fixed-state reasoning** reduces or replaces explicit chain-of-thought so decoding spends fewer tokens and less memory.
- Another useful synthesis point is that efficiency can happen at different moments in the lifecycle:
  - **Deployment-time efficiency** — quantization and cache-aware inference
  - **Post-training efficiency** — LoRA and other parameter-efficient adaptation methods
- The Qualcomm paper also sharpens the memory-bound view of reasoning: on edge devices, **reasoning tokens themselves are a systems cost** because they enlarge the KV cache and extend the memory-bound decoding phase. Reducing verbosity can therefore matter as much as lowering bitwidth.
- The collection also makes clear that efficiency always trades against something: accuracy, implementation complexity, memory overhead for caches, or the representational limits of low-rank updates.
- [[Han Fang - PyTorch Practice]] adds a more operations-level layer to this page: it demonstrates gradient accumulation by scaling micro-batch loss, sketches checkpointing as a memory/computation trade-off, shows CUDA mixed-precision training with `autocast` and `GradScaler`, and applies dynamic `qint8` quantization as a compact inference-time optimization.
- [[Prateek Singh - KV Cache and TurboQuant]] splits the cache bottleneck into its own design space. [[KV Cache]] speeds decoding by storing K/V tensors, but long contexts make the cache itself the dominant memory object. The source maps five optimization families: token eviction (H2O, StreamingLLM), paged allocation (vLLM/PagedAttention), architecture-level sharing (GQA/MQA/MLA), predictive skipping (SnapKV/PyramidKV), and KV quantization.
- **TurboQuant** is the most specific new technique from that source: rotate KV vectors to smooth outliers, quantize to 3-4 bit centroids, then use QJL sign sketches to correct attention-score bias. The important distinction is that TurboQuant compresses runtime KV cache, not model weights; it should be paired with weight compression when the model weights are also the bottleneck.
- [[Maarten Grootendorst - A Visual Guide to Quantization]] is the vault's most thorough treatment of the **numerical mechanics** behind weight quantization. It grounds the rest of this page: floating-point layout (sign/exponent/mantissa; BF16 keeps FP32's range, FP16 keeps more precision), the affine map `x_q = round(x/scale + zero_point)`, **symmetric vs asymmetric** mapping, **calibration** (static weights are easy; dynamic activations are hard), the **PTQ vs QAT** decision, and the 4-bit ecosystem — **GPTQ** (layer-wise, Hessian-guided, GPU-oriented, weight-only) vs **GGUF** (super-block/sub-block scales for CPU/Apple-Silicon and split offload). It also covers the **BitNet** 1-bit / 1.58-bit (ternary) frontier, where the "0" state lets a weight ignore a feature.
- [[Siddhant Rai - TurboQuant - Online Vector Quantization]] supplies the mathematical core behind that KV technique and reframes the whole problem. Its key durable distinction is **weight space (static, offline, roughly Gaussian, well-understood) vs token/activation space (dynamic, online, distribution shifts per input)**. Because KV vectors are dynamic, fixed codebooks (INT4 uniform, NF4 Gaussian) are misaligned; the right objective is **rate-distortion preserving the attention inner product `qᵀk`**, not blind MSE. TurboQuant's answer is *transform-then-quantize* (rotate into a known Gaussian space + Lloyd-Max optimal codebook) plus a 1-bit **QJL** (Johnson-Lindenstrauss) residual, reaching near-optimal distortion online.
- [[Nithin - What Actually Happens During LLM Inference]] motivates compression through the low-batch dense-decode case: shrinking weight/KV traffic can help while memory bandwidth is limiting. Batching, architecture, kernel support, and conversion overhead determine the actual tokens/sec gain; fewer stored bytes do not guarantee a proportional speedup. The same source lists AWQ/EXL2, FP8, NVFP4, and GGUF as deployment options. See [[LLM Inference]].
- [[Onur Sirin - How Local LLMs Run]] adds a practical memory-sizing shortcut for local deployment: weight size is approximately `parameters × bytes_per_parameter` (FP16 ≈ 2 bytes/parameter, Q8 ≈ 1, Q4 ≈ 0.5–0.55), and total runtime need is roughly **weights + KV cache + activations + overhead** (about `weights × 1.2` at medium context, but KV must be counted separately at long context). The source also sharpens the warning that **fitting** a Q4 model in memory is not the same as running it at full speed; memory bandwidth and tier placement determine decode speed.
- [[ByteByteGo - Large Language Models vs Small Language Models]] adds a model-size systems view. [[Small Language Models]] are not merely scaled-down LLMs; their architecture, training, and deployment are shaped by tight inference constraints. The source highlights grouped-query attention, sliding-window attention, cache sharing, quantization, hardware mapping, data curation, distillation, and overtraining as mutually reinforcing levers for making small models useful in production.
- A useful synthesis is that efficiency begins before deployment:
  - **architecture** shrinks runtime state such as KV cache;
  - **training** uses data quality, distillation, and overtraining to improve capability per parameter;
  - **deployment** applies quantization, cache management, and hardware-specific execution.

[[ByteByteGo - How Big Models Teach Small Models to Be Smart]] clarifies that distillation is not itself compression: it trains a separate student, whereas quantization and pruning alter an existing model's representation. The techniques compose naturally—distill task capability first, then compress the resulting student for its target hardware.

## The primary methods and the format standards

[[Wafer - AI Performance Engineering Resources]] separates this area into methods and formats, a distinction worth keeping.

The methods are post-training and mostly about *where the error goes*: **GPTQ** performs layer-wise weight quantization with second-order error compensation; **SmoothQuant** migrates activation outliers into the weights so both sides become quantizable; **AWQ** protects the small fraction of activation-salient weights rather than treating all weights alike. The shared insight is that quantization error is not uniformly distributed, and the win comes from choosing what to spend the remaining precision on.

The formats are governance rather than technique: the OCP **FP8** and **Microscaling (MX)** specifications define shared low-precision number formats so that a quantized model means the same thing across vendors. Formats decide what hardware can accelerate; methods decide what accuracy survives. The vault's earlier coverage described the methods well and the format layer not at all.

## Granite 4.2's shipped recipe, and quantization as a drafting device

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] publishes the quantization recipes for a
released open-weight family, which is useful because it shows which method each format actually
needs in practice:

- **FP8** uses dynamic per-channel weights and per-token activations with **no calibration at all**.
- **NVFP4 and MXFP4** use GPTQ calibrated on 2K samples drawn from the model's own SFT dataset, with
  max context 2K during calibration.
- **GGUF** conversion runs through llama.cpp across the Q2–Q8 range for reduced-memory deployment.

The pattern is that calibration cost tracks bit-width. FP8 has enough range to survive a purely
dynamic scheme, while 4-bit formats need a calibration set — and Granite draws it from the SFT
mixture rather than a generic corpus, so the calibration distribution matches the deployed one.

A separate and less obvious use appears in [[ByteByteGo - How to Make LLMs 3X Faster]]:
**quantization can be a drafting mechanism rather than a deployment format**. QuantSpec runs the same
model at 4-bit weights and a 4-bit KV cache to generate draft tokens while verification runs at
higher precision, reporting above 1.78× with acceptance above 90%. Quantization error that would be
unacceptable in a served model is fine here, because a full-precision verifier corrects it and
[[Speculative Decoding|the accept/reject rule]] preserves the target distribution exactly. The usual
quality-versus-size tradeoff on this page does not apply when the compressed model is only a
guesser.

## The arithmetic underneath the format names

[[ByteByteGo - How to Shrink a Language Model Without Making it Too Dumb]] supplies the mechanism this page
describes at the level of format standards.

**Why BF16 displaced FP16.** Going FP32 → BF16 keeps **all exponent bits** and cuts the mantissa to **7**. The
dynamic range survives and only precision is spent, which is the trade training and inference tolerate.
Below that, int8 (**−128..127**) and int4 (**−8..7**) have **no exponent at all**, which is why they cannot
work without external scale metadata.

**Why quantized weights are not portable.** The three-step recipe is: map the range **per small block** rather
than globally, round each weight to the nearest step, and store a **per-block scale factor**. The worked
example uses eight weights with a step of **0.070 / 7 = 0.010**. Block size, scale placement and scale format
are all scheme choices — which is the concrete reason a quantized checkpoint is bound to the runtime that
understands its layout. [[Baseten - Agentic Kernels in Production]] shows the operational cost of this from
the other side: FP8 paths were **repeatedly repacking constant weight scales into DeepGEMM's format** through
sequences of small kernel launches, and pre-packing them at load time recovered **7.3%** end-to-end latency
with bit-identical outputs.

**Damage is non-linear and selective.** 32 → 8 bits produces almost no observable change; 4-bit and below
"can be large". The reported profile is that **pruning damages multi-step logic** first while fluency
survives, and that **distilled students mimic style but fail novel puzzles** — the same asymmetry twice, and
a matching failure profile for [[Knowledge Distillation]].

**Pruning's speed trap.** Setting weights to zero is minimal damage but **no speedup** — the matrix keeps its
shape. Structural removal of neurons, heads or layers gives genuinely smaller matrices at the cost of a much
coarser cut. Magnitude is a weak importance signal; activation-aware scoring estimated from **a few hundred
sample texts** ranks better. Pruning 20% of a 70B model removes **14B weights**.

## Quantization occupies two frontiers at once

[[Philip Kiely - The Efficient Frontier of LLM Inference]] makes a classification point worth recording here:
quantization improves latency **and** throughput together, so it pushes out the *serving* frontier rather than
trading along it — while introducing a **second, quality-versus-efficiency frontier**. That second frontier is
described as *particularly* jagged, with large serving gains available at little or no quality cost,
especially using the microscaling formats **MXFP4** and **NVFP4**.

The practical consequence is that "how much quantization" is not answerable analytically. The cutoffs are
unintuitive and must be found by sweeps. See [[Inference Efficiency Frontier]].

## If embeddings are isotropic by construction, is the Hadamard rotation still needed?

[[Siddhant Rai - LeJEPA Provable and Scalable Self-Supervised Learning]] raises and deliberately leaves open a connection worth tracking here. Quantisation
schemes such as **TurboQuant** apply a **Hadamard rotation** to spread outlier energy before quantising —
a fix for anisotropic, outlier-heavy representations. **SIGReg trains the encoder so its embeddings are
isotropic Gaussian by construction.** Whether that removes the need for the rotation is unresolved.

The same question has a language-model form, and it is the source's widest-reaching open problem: **LLM
embeddings are famously anisotropic (the cone effect)**, and that anisotropy may encode real
token-frequency structure — **"Or the cone is dimensional collapse we have been rationalizing for years
because we had no principled reason to object."** LeJEPA supplies, for the first time, a principled reason
to object. If the cone is collapse, the machinery built to work around it — rotations, outlier channels,
per-channel scales — is compensating for an avoidable training defect rather than an intrinsic property of
language.

The cost side is favourable: SIGReg is **O(N·M·(K+T))** and small in practice — about **0.47 ms**
forward-backward on a V100 at N=M=512, and only **~0.67 ms at M=8192**.

## Weight fit is not runtime fit

[[Mofi Rahman - Quantizing LLMs on GKE]] gives a clean capacity example and an equally important
qualification. Gemma 3 27B at BF16 requires at least **54 GB** for weights
(`27 billion x 2 bytes`). An L4 has **24 GB VRAM**; the raw capacity suggests three devices, while
the source says framework and attention-head divisibility can require **4 GPUs**. At 4 bits, the
weight tensor is roughly **13.5 GB**.

The 13.5 GB figure does **not** establish that the useful serving workload fits on one L4. It
excludes KV cache, activations, CUDA workspace, and framework overhead. This is the sizing
distinction worth retaining whenever a quantized checkpoint is advertised as "fits on GPU X."

The source also contrasts PTQ with QAT and reports a broad **1% to 30+%** quality-loss range, while
claiming QAT can approach original quality. Because no model/benchmark/calibration mapping is given,
the range is a warning rather than a forecast. Lower precision is not automatically faster either;
the hardware and serving engine need compatible kernels.

## Quantization moves bottlenecks rather than deleting them

[[ByteByteGo - How to Run a Big Model on Cheap Hardware]] uses the theoretical reduction of an 8B
model from 16 GB at 16 bits to 4 GB at 4 bits to separate raw weights from cache, metadata,
activations, and workspaces. [[ByteByteGo - How to Customize a Model to Learn New Tricks]] adds the
training-side distinction: QLoRA can quantize frozen base storage while adapters and optimizer state
still use higher precision.

[[Tanya Lenz - EPD Disaggregation for Multimodal Model Serving]] shows a system-level consequence.
NVFP4 made the still-BF16 vision encoder a larger fraction of runtime, increasing the value of
separating it. Quantization changed the useful serving topology rather than producing an isolated,
multiplicative speedup.

## The best M blocks to remove are generally not the M best blocks

This page treats pruning as a ranking problem — magnitude is a weak importance signal,
activation-aware scoring from a few hundred sample texts ranks better.
[[Antonio Tiene et al - Pruning LLMs Like a Physicist]] names the assumption underneath all such
scoring and argues it is wrong: **removals interact**, so scoring blocks independently and deleting
the worst M cannot be optimal in general.

The mechanism is a second-order Taylor expansion yielding an approximate Hessian whose **diagonal
encodes individual block importance** and whose **off-diagonal terms encode interactions between
removals** — precisely what per-block scoring discards. Each block gets a binary variable
(**0 = keep, 1 = remove**), and the objective minimizes `x^T H^0 x` subject to removing exactly
**M of N** blocks, which is an Ising glass at fixed magnetization; the equivalent QUBO folds the
constraint into a penalty. "Ising glass" here is an optimization formulation, not a claim of quantum
advantage.

What makes it affordable is that the **Hessian is computed once** from forward and backward passes
on a small calibration dataset and is **reusable across compression targets M**, because the
couplings do not depend on M. Search then costs one cheap energy evaluation per candidate rather than
one model evaluation: a few million configurations take **seconds**. For scale, removing **8 of
Llama-3.3-70B's 80 blocks** spans about **29 billion configurations** and took roughly **two days on
one GPU** by brute force, while an open-source tabu solver reached the lowest-energy states in
**seconds** on the hardest cases that brute force verified.

The reported gains, with their conditions attached. On **Llama-3.3-70B-Instruct without retraining**,
MMLU starts at **82.2**; at **32 of 80 blocks removed** the method scores **76.6 against block
influence's 59.3**, and at **40 of 80** it scores **76.9 against 54.0** — a **22.9-point** gap, which
the blog's headline rounds up to "almost 23 percentage points." On **Qwen3-14B at 12 of 40 removed**
the MMLU lead is about **10 points**. Gains are concentrated at aggressive ratios and described as
comparable at lighter ones, so this is a technique for deep cuts rather than a general replacement
for importance ranking.

Two qualifications matter more than the headline. First, the authors show their own objective is a
proxy rather than a predictor: on **Llama-3.1-8B-Instruct at 16 of 32 blocks removed**, the **17th
excited state** is the first configuration to propose removing a block near the beginning of the
network, and **after light retraining** it outperforms the ground state across several benchmarks —
a **different condition** from the without-retraining Llama-3.3 table, and the two must not be
conflated. Second, this is a Multiverse Computing blog summarizing the authors' own paper, with the
derivation, ablations, solver comparisons, calibration sensitivity and complete tables deferred. The
claim that
depth pruning **composes with quantization, low-rank/SVD compression, width pruning and
distillation-based healing** is asserted rather than measured here. It also sits unresolved against
the damage profile recorded above, where compression preferentially damages **multi-step logic**
while fluency survives: MMLU retention at half depth speaks to knowledge recall, not to the failure
mode this page says to watch.

## Compressibility as a diagnostic, not only an opportunity

[[Shiwei Liu - From Model Compression to Looped Transformers]] reads layerwise pruning results the
other way round.
- **OWL.** OWL (Outlier Weighed Layerwise Sparsity) allocates sparsity by each layer's outlier
  distribution. Many later interior layers tolerate more pruning, though "the pattern is not
  strictly monotonic: the final layers can be sensitive again".
- **The question.** Liu asks, "If the deeper layers are so easy to remove, what did we gain by
  putting them there?" His answer is the Curse of Depth: deeper Pre-LN layers tend to change the
  representation less (see [[Transformer Architecture]]). He adds that compressibility "does not
  prove that a layer is useless".
- **FlashLoop.** Liu's group then brings compression back into looped models. FlashLoop is
  training-free: it combines token-sparse updates, loop-aware sparse attention and KV-residual
  quantization. It reports "up to **1.64× end-to-end speedup**" and "roughly **6× KV-cache memory
  reduction**" while "largely preserving accuracy" (see [[Recursive Architectures]]).

Liu's open question is whether compression and recurrence can be co-designed, since shared weights
applied repeatedly "may also compound approximation errors". All results are first-party.

## Conversion changes the memory architecture, not just precision or layer count

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] adds a distinct lever:
replace selected attention layers with aligned state-space layers while reusing a donor's
learned projections. Selection and adaptation matter; this is neither ordinary quantization
nor pure pruning.

The 32B hybrid is reported within about **1%** on the cited quality measures with roughly
**half the KV cache**. At 10 Gated KalmaNet iterations, reported decode throughput is
**1.50x at 16K** and **2.06x at 128K**. These are conditioned operating points, not uniform
quality preservation or a halving of all device memory. Weights, recurrent states, workspace,
and serving overhead remain, and the donor's pretraining cost is inherited.

This connects architecture conversion to the existing pruning and quantization tradeoffs:
measure useful capability and complete runtime memory, rather than treating a smaller named
tensor as proof that the deployment is proportionally cheaper.

## Stored precision and execution precision are separate choices

[[Ant Group and vLLM - Humming Quantized Inference Kernels]] makes the format/execution
boundary concrete. Its shared quantization description preserves weight formats and scales,
while preprocessing and kernel dispatch choose device-specific layouts and compute paths.
MXFP4 weights can be converted inside a kernel to FP8/INT8 computation on pre-Blackwell
hardware; lacking native FP4 compute does not force the weights to occupy a 16-bit format
in storage. Conversely, support for loading a format is not evidence of peak-speed execution.

The reported DeepSeek-V4.1-Flash serving sweep on **eight H20s, TP=8** keeps MXFP4 weights
but changes Marlin **W4A16/BF16 activations** to Humming **W4A8/tokenwise FP8 activations**.
Reported throughput rises **14%-43%** across concurrency 1-64. This is a joint backend and
activation-precision comparison, not a clean kernel-only gain or demonstrated quality parity.
The capture supplies no accompanying task-accuracy evaluation. Measure stored size, executed
precision, useful quality, and serving performance independently.

## On-device compression spends precision differently across generations and memory objects

[[ByteByteGo - How Apple Fits an LLM on Your iPhone]] reports an earlier mixed 2-/4-bit
palettization averaging **3.7 bits per weight**, about **1.39 GB** for a roughly 3B base.
A later model instead uses **2-bit decoder weights and 4-bit embeddings**, supported by
quantization-aware training. These are separate recipes; combining the later bit widths with
the earlier average would invent a configuration.

The other savings in the account are not weight quantization. A 5:3 cross-layer reuse design
reportedly cuts **37.5% of KV-cache memory**, while rank-16, 16-bit LoRA adapters avoid a
full base copy per feature. This reinforces the weight-fit/runtime-fit distinction above:
compress each object according to its role, then count weights, cache, activations, adapters,
and system overhead together. The secondary source supplies no measured whole-device latency,
thermal, or battery result from which to infer proportional performance gains.

## Local quantization advice depends on the output format

[[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]] gives the operator's version
of the weight-fit arithmetic above: about **2.0 GB** per billion parameters at BF16, **1.1 GB** at
Q8_0, and **0.6 GB** at Q4_K_M, before the KV cache and "a GB or two" for the runtime and operating
system. Its advice is task-dependent rather than a single best bit width: start at Q4_K_M, move to
Q5 or Q6 for code, maths, and structured output, and treat types below Q4 as "Fine for chat. Risky
for tool calling."

The concrete failure is syntactic. The flash-moe project found a 2-bit model writing `\name\`
instead of `"name"` in JSON, which made tool calling unreliable, so it runs 4-bit in production.
That sharpens this page's record of multi-step logic as compression's first casualty: an agent can
fail on output structure before a reasoning benchmark moves. The evidence is one project's
experience relayed by the author, not a controlled sweep, and the author's own rule that a bigger
model at a lower quant beats a smaller one at a higher quant comes with "Often, not always".

For agents, [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]] argues the
test must be long-horizon work. "At around 4 bits, coding agents hold up": NVFP4 Qwen3.8-27B "stays
within 1.6 points" of BF16 on Terminal-Bench and matches it on DeepSWE. A 3-bit version stays close
on AIME (**96.9%** against **97.7%**) but "drops significantly" on DeepSWE (no figure given),
because a task "averages 150 tool calls over 50 minutes with a median context of 92,000 tokens" and
errors compound. That is a second report, after flash-moe's JSON failure, of agent work failing
before a short benchmark moves. Two remedies are relayed. Nari Labs' NariQ calibrates post-training
quantization on BF16 coding-agent traces, with the error objective kept to model-written tokens, and
"matches BF16 within noise" at **3.0** bits (**10.1 GB**) and **2.5** bits (**8.4 GB**). PrismML's
Ternary Bonsai 2.5 27B reaches **1.76** bits (**5.93 GB**) with DeepSWE **27.0%** against FP16's
**30.1%**. All figures are vendor-reported, and the article itself says to "Evaluate inside your own
agent harness".

## Block scales and a fixed teacher

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] gives the block structure behind NVFP4, a
format the Kiely section above names only as microscaling: four-bit floating-point values in groups
of **16** that share an FP8 scale, plus a further scale at the tensor level. That is the per-block
scale factor from "The arithmetic underneath the format names" above, with a second level of
scaling. NVIDIA pairs the format with quantization-aware distillation (QAD). The BF16 model stays
fixed as the teacher while a quantized student trains under simulated quantization to match the
teacher's output scores. QAD therefore sits between post-training quantization such as the GPTQ
calibration above, which adjusts a finished model without further training, and
[[Knowledge Distillation]]: the compression is learned, and the supervision is the uncompressed
model's own output.

The reported effect is a checkpoint shrinking from approx. **66 GB** in BF16 to approx. **22 GB** in
NVFP4. The article names no model and gives no accuracy comparison, so the figure establishes stored
size only, the distinction that "Weight fit is not runtime fit" draws above.

## Mixture-of-experts models quantize the experts first

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] adds a rule specific to
[[Mixture of Experts]] models. The routed experts hold most of the parameters, so storing only them
in 4 bits, with the rest in a wider format, captures most of the size saving. The handbook lists
frontier models that do this after pretraining. OpenAI post-trained gpt-oss with its MoE weights in
MXFP4 at **4.25** bits per parameter; those weights hold more than **90%** of the parameters, so the
120b model fits on one **80 GB** GPU. Moonshot (Kimi K3), DeepSeek (V4) and the GLM team (GLM-5) are
described as applying 4-bit quantization or quantization-aware training during post-training.
Released checkpoints differ in scope: some quantize only the routed experts, while Qwen's GPTQ-Int4
build of Qwen3's 30B MoE and Tencent's build of Hunyuan-A13B also put attention in int4, leaving only
the router, embeddings and output head unquantized.

The size saving overstates the decode saving. On gpt-oss-20b, 4-bit experts shrink the model from
**39.0 GiB** to **12.8 GiB**, but the weight bytes one decoded token reads fall only from **6.72 GiB**
to **3.45 GiB**. At batch size 1 a token reads only 4 of the 32 experts in each layer, but all of
attention and the unembedding. Putting attention in 4 bits as well cuts those reads by another
quarter while freeing only **0.9 GiB** of memory. [[LLM Inference]] records the comparison. It is
the "Weight fit is not runtime fit" distinction above applied inside one model: count what each
decoded token reads, not only what memory stores.

Training precision follows the same pattern of keeping sensitive parts wider. The handbook
recommends FP8 when the linear layers take most of the step, with the router, the norms and the
attention core kept in higher precision, and expects about **10 to 25%** more throughput on a large
MoE with loss within a fraction of a percent of BF16. DeepSeek's 16B and 230B FP8 runs and Ling-1T
stayed within **0.25%** relative loss of their BF16 baselines. For NVFP4, the format described in
"Block scales and a fixed teacher" above, NVIDIA's Nemotron 3 Super pretraining kept the last
**15%** of the network, the attention projections, the embeddings and the multi-token prediction
layers in BF16, and ran the Mamba output projection in MXFP8 because it underflowed in NVFP4. The
handbook's warning signal is the count of exactly-zero weight-gradient elements in the expert layers,
which grew to **7%** of all parameters by the end of that run. [[LLM Training Pipeline]] covers the
training recipe.

Reinforcement-learning rollouts are a third place where 4 bits can fail. Zhuge et al. at Qwen ran
NVFP4 rollouts, with weights and activations both in 4 bits, against a BF16 trainer, and training
collapsed after about **150** steps. They traced the collapse to the quantized activations rather
than the weights. That is the stored-versus-executed precision split from the Humming section above:
4-bit weights and 4-bit activations are different risks.

The handbook relays these figures from model releases and papers; it did not rerun them.

[[Thinking Machines - End-to-End 4-Bit Training]] reports a first-party recipe that takes the
experts-first rule into pretraining itself. Inkling 2 Small runs NVFP4 only in expert-layer forward
passes. Backward passes use MXFP8, after re-quantization with stochastic rounding, and the last
**16.6%** of layers stay in MXFP8 rather than the BF16 that Nemotron 3 Super kept for its last
**15%**. The lab says full NVFP4 training gave "very large hits" to compute efficiency. Because the
same numerics run from pretraining through the final RL rollout, the lab says no calibration is needed
when a quantized checkpoint ships. Reported results in its "largest jobs" are an **8%** pretraining
and **20%** RL wall-clock speedup over full MXFP8, about **2%** compute-efficiency cost in
pretraining, and "no discernible difference in reward" in RL. That last result sits against the Qwen
NVFP4-rollout collapse above. One possible difference is that sampler and trainer share numerics
here, but that is an inference neither source tests, and the models and setups also differ. No model
size or ablation tables are given. See [[Low-Precision Training]].

## A browser benchmark compares two quantization recipes

[[PyTorch - ExecuTorch WebGPU - PyTorch Models on the GPU, in the Browser]] ships 4-bit
quantized Llama 3.2 1B, Qwen2.5-0.5B and Qwen3-0.6B for GPU inference inside a web browser. Its
benchmark against ExecuTorch's own WebAssembly CPU backend (XNNPACK) uses different precision on
each side: the WebGPU path runs 4-bit groupwise weights (group size **64**) with fp32 activations,
while the CPU path runs XNNPACK's 4-bit weights with 8-bit dynamic activations. The reported **4-7x**
prefill and **2-10x** decode speedups are therefore a joint comparison of device, kernels and
activation precision, like the Humming sweep above, and the post reports no output-quality
comparison between the two paths. [[On-Device Reasoning]] covers the browser deployment tier.

## Integer storage is not integer arithmetic

[[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]] extends
"Stored precision and execution precision are separate choices" above in a direction that section
does not cover. Standard int8 methods (SmoothQuant, LLM.int8, OmniQuant) are "**simulated
quantization**": matmuls run in int8, but softmax, RMSNorm, SwiGLU and rotary embeddings return to
float. That costs little accuracy but forfeits **determinism**, because every float step
reintroduces order-dependent rounding. DetLLM, built on I-LLM's integer-only operators with dyadic
scales (`m / 2^k`) and int16 RoPE tables, runs the whole Qwen3-0.6B forward pass in integers after a
calibration pass with no fine-tuning. Reported quality is close: WikiText2 perplexity **20.7170**
versus **20.9549** for fp16, and C4 "0.4% worse". Speed is the cost. Integer inference has "almost
nothing" in optimized kernels, so reaching **106.3** tok/s at A100 batch 1 required fused ops, CUDA
graphs and a custom Triton attention kernel, and prefill "still runs at about 0.13× fp16". The speed
baseline is eager fp16 without compile or CUDA graphs, which the author flags as "Not an
apples-to-apples comparison". One small model, first-party. See [[Inference Determinism]].

## Lower precision moves the ridge and the crossing batch by different amounts

[[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]] gives the roofline version of "Quantization moves bottlenecks rather than deleting them"
above. It uses the same weight-only accounting on an H100 SXM5, and the result depends on which
part of the computation changes precision:

- **FP8 weights, activations, and matmuls.** FLOP/byte roughly doubles, and so does dense peak, to
  **1979 TFLOPS**. The ridge rises from about **295** to about **591 FLOP/byte**, and the batch at
  which weight-reading layers become compute-bound is "essentially unchanged".
- **FP8 weights only, BF16 compute.** The ridge stays at 295, and that crossing batch roughly halves,
  to **148**. This is the stored-versus-executed distinction from the Humming section above,
  expressed as a shift in where batching stops paying.
- **INT4 weights.** They occupy about a quarter of FP16 bytes, "but attention, communication,
  sampling and framework overhead do not become four times faster". This matches the MoE handbook
  result in the MoE section above, where 4-bit experts made the whole model three times smaller
  while bytes read per token only halved. In both, a byte reduction in one component does not carry
  through proportionally to the whole step.

The source's figures are vendor peaks and teaching estimates, not measured kernels, and its case does
not evaluate quality. [[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]] makes that boundary explicit. Quantization of weights, activations,
and KV is listed among the "mechanism families this article does not develop", because the case
"does not force a precision trade-off" and precision "pulls on model quality". The series' memory
ceilings (for example about **14** long documents per TP=4 replica) therefore assume BF16 weights and
BF16 KV throughout. The author states that any of the excluded families could change the body's
conclusions.

## Perplexity hides top-token changes, and the server's own noise can be as large

In [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]], Qwen4-35B-A3B with an NVFP4
KV cache, FP8 weights or both landed within **1.3%** of BF16 perplexity, yet the top token changed
at **5.0%**, **5.8%** and **6.0%** of positions. The damage was uneven: **11% to 13%** in Chinese,
**5.5% to 7.5%** in English, about **2%** in maths and Python. At 32K tokens, the same recipe run
twice "moves three quarters as far as the recipe moves from BF16", because of a nondeterministic
top-k kernel; with a stable top-k that self-distance fell to zero. His advice: "before you blame
quantisation for a score change on a long prompt, check whether the server agrees with itself." One
window per text, and the BF16 runs needed a shorter context. See [[Inference Determinism]].

## The download, the working set and the runtime

[[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]

The theoretical 1.58 bits for three states applies to the ternary portion, not the complete GGUF.
Higher-precision output and embedding tensors and a runtime that understands the rotated basis are part
of the compression scheme.

[[Alpha Signal - Unsloth Runs DeepSeek Flash 1214 From SSD]]

The smallest nominally one-bit build still devotes 110.60 of 232.98 GB to an IQ4_NL table. Independent
precision choices for the backbone and conditional memory make a single bit-width label a poor predictor
of storage, quality or runtime compatibility.

## Charge the codec and the runtime to the right budget

[[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] compares a 4.80 GB Neutrino-2 checkpoint with 19.53 GB for the official release and 52.14 GB
for 16-bit weights. The two compression ratios use different starting points. Its reported 6.3 GB
total at full context is a runtime figure, not a fourth file size.

[[Alpha Signal - Hashgrid KVBits Long-Context Streams]] gives the converse example: a cache codec adds model-specific weights before it saves memory on
longer sequences. [[Alpha Signal - AtomicChat Atomic Engine Local Inference]] combines weight and cache formats with drafting and optional SSD placement. A
useful comparison fixes the model, context and batch, then reports resident memory and decode rate
separately. None of these results can be added to another runtime's advertised speedup.

## Open questions

- Which efficiency methods remain stable as context windows and model sizes continue to grow?
- When should the vault split deployment efficiency from fine-tuning efficiency into separate pages?
- When does a small model plus retrieval/routing beat a larger model on end-to-end cost and quality?
- Does a Hessian computed once survive composition? If quantization or width pruning runs first, are the block couplings still valid, or does each combination need recalibration?
- The 22.9-point advantage at 40/80 blocks is an MMLU number without retraining. Does it survive on the multi-step-logic tasks this page records as compression's first casualty?
- How sensitive are the couplings to the calibration dataset, given the whole method's economy comes from computing them once on a small sample?
- Does tool-call syntax degrade before benchmark accuracy under low-bit quantization? The flash-moe
  2-bit JSON failure is one anecdote, and no source here measures structured-output validity across
  bit widths.
- In MoE serving, when is quantizing attention worth it? On gpt-oss-20b it cuts a decoded token's
  reads by another quarter while freeing only 0.9 GiB, and no source here measures its quality cost.
- How much of a long-context concurrency ceiling does KV-cache quantization actually recover once quality is measured? The intelligentLearn series deliberately holds weights and KV at BF16, so its ceiling of about 14 long documents per replica is a precision-fixed baseline, not an upper bound.

## Related pages

- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
- [[Apple]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Ant Group and vLLM - Humming Quantized Inference Kernels]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[ByteByteGo - How to Make LLMs 3X Faster]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[The Pocket]]
- [[Han Fang - PyTorch Practice]]
- [[Y Combinator - Inference, Diffusion, World Models, and More - YC Paper Club]]
- [[Dwarkesh Patel - Reiner Pope - Chip design from the bottom up]]
- [[Dwarkesh Patel - Reiner Pope Flashcards]]
- [[Liquid AI - LFM2.5-8B-A1B]]
- [[Efficient Reasoning on the Edge]]
- [[Maarten Grootendorst - A Visual Guide to Quantization]]
- [[Siddhant Rai - TurboQuant - Online Vector Quantization]]
- [[Nithin - What Actually Happens During LLM Inference]]
- [[Onur Sirin - How Local LLMs Run]]
- [[LLM Inference]]
- [[KV Cache]]
- [[Prateek Singh - KV Cache and TurboQuant]]
- [[Small Language Models]]
- [[ByteByteGo - Large Language Models vs Small Language Models]]
- [[Knowledge Distillation]]
- [[ByteByteGo - How Big Models Teach Small Models to Be Smart]]
- [[Mixture of Experts]]
- [[On-Device Reasoning]]
- [[Reasoning Compression]]
- [[AI Accelerator Architecture]]
- [[Transformer Architecture]]
- [[LLM Training Pipeline]]
- [[Neural Network Fundamentals]]
- [[GPU Execution Model]]
- [[Distributed Training Parallelism]]
- [[Speculative Decoding]]
- [[AI Knowledge Base Overview]]
- [[Wafer - AI Performance Engineering Resources]]
- [[GPU Kernel Optimization]]
- [[Inference Efficiency Frontier]]
- [[ByteByteGo - How to Shrink a Language Model Without Making it Too Dumb]]
- [[Philip Kiely - The Efficient Frontier of LLM Inference]]
- [[Baseten - Agentic Kernels in Production]]
- [[Siddhant Rai - LeJEPA Provable and Scalable Self-Supervised Learning]]
- [[Joint-Embedding Predictive Architecture]]
- [[Siddhant Rai]]
- [[Mofi Rahman - Quantizing LLMs on GKE]]
- [[Google Cloud]]
- [[Antonio Tiene et al - Pruning LLMs Like a Physicist]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[PyTorch - ExecuTorch WebGPU - PyTorch Models on the GPU, in the Browser]]
- [[Low-Precision Training]]
- [[Inference Determinism]]
- [[Neural Audio Codec]]
- [[Thinking Machines]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]]
- [[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]]
- [[intelligentLearn]]
- [[Shiwei Liu - From Model Compression to Looped Transformers]]
- [[Recursive Architectures]]
- [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Qwen]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
- [[Alpha Signal - Hashgrid KVBits Long-Context Streams]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
