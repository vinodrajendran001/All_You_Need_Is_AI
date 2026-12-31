---
type: concept
created: 2026-07-06
updated: 2026-12-31
tags:
  - concept
  - inference
  - speculative-decoding
  - serving
  - efficiency
source_ids:
  - src-2026-07-06-mayank-pratap-singh-speculative-decoding
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-08-25-jacob-peake-ai-chip-architectures
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-08-26-alex-zhang-speculative-programmatic-tool-calling
  - src-2026-08-26-bytebytego-how-to-make-llms-3x-faster
  - src-2026-09-02-baseten-efficient-frontier-inference
  - src-2026-09-21-bytebytego-big-model-cheap-hardware
  - src-2026-10-11-samarin-speculative-decoding
  - src-2026-10-20-gupta-deepseek-deepinfer
  - src-2026-10-29-decagon-autoresearch-inference
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-15-anshuman-mishra-baseten-2000tps
  - src-2026-11-20-ankit-gupta-vibecoding-inference-chip
  - src-2026-12-04-huggingface-welcome-qwen4
  - src-2026-12-07-alphasignal-local-llm-efficiency-playbooks
  - src-2026-12-12-anand-dn-qwen4-gb10
  - src-2026-12-15-voyage-ai-ilogs
  - src-2026-12-18-meta-muse-glimmer-1-5
  - src-2026-12-29-alphasignal-atomicchat-atomic-engine
  - src-2026-12-23-fermion-research-neutrino-2
  - src-2026-12-30-tencent-hy-hy4-1-flash
status: active
---

# Speculative Decoding

## Definition

Speculative decoding proposes several future tokens with a cheap drafter and checks them with
a target model in a parallel verification pass. Exact variants preserve the target's output
distribution through the verification rule; this does not require seed-identical sampled text.
Approximate acceptance variants need a separate quality contract. The drafter can be an
auxiliary module or a lookup procedure, not necessarily a second standalone language model.

## Why it matters

In low-batch, weight-bandwidth-bound [[LLM Inference]], one weight load can verify multiple
positions while using otherwise spare arithmetic. Long-context cache traffic can create a
different opportunity to amortize reads. Neither regime guarantees a win: draft cost,
verification kernels, memory, and scheduling determine whether fewer target passes actually
reduce latency or increase throughput.

## Current synthesis

[[Mayank Pratap Singh - Speculative Decoding in vLLM]] builds the technique end to end.

### The mechanism

- A drafter `M_q` proposes K tokens for target `M_p`. Under greedy matching, verification
  commits the matching prefix and a target correction at the first mismatch. Under stochastic
  rejection sampling, acceptance is probabilistic and the correction comes from a residual
  distribution. If every proposal is accepted, the round can supply a bonus target token.
  Only the committed history becomes target [[KV Cache]] state; rejected work may inform later
  proposals without becoming accepted history. A round can advance by only one token while
  costing more than an ordinary step, so token progress is not a latency guarantee.

### Why it is exact

- Exact rejection sampling (Leviathan 2023; Chen 2023) accepts a draft token with probability
  `min(1, p(x)/q(x))` and, on rejection, samples from normalized `(p-q)+`, reconstructing
  the target distribution. At one position, `alpha = sum min(p, q) = 1 - TV(p, q)`.
  This protects the target's sampling distribution, not the factual correctness of its answers.
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] distinguishes that
  result from reproducibility. Shared, position-consistent Gumbel noise can instead match the
  target's sampled path across drafters, with a different acceptance coupling. Correct causal
  masks, cache bookkeeping, and sampling transformations remain implementation requirements.

### The economics: α, τ, K

- **α (acceptance rate)** — the probability a proposed token survives; important but insufficient
  without the cost of producing and checking it.
- **τ (committed tokens per round)** — under constant conditional acceptance,
  `τ = (1 − α^{K+1}) / (1 − α)`, including the correction/bonus token. For K=5, α=0.30
  yields about 1.43 and α=0.85 about 4.15; at α=1 the limit is K+1. Real prefixes have
  position-dependent survival. Some papers count only accepted draft tokens, so check the
  convention before comparing their reported acceptance lengths.
- **K (lookahead)** — how far to guess. Tune expected prefix survival against measured
  verification and drafting cost, rather than maximizing length or using target entropy alone.

### When it wins and when it loses

- **The bottleneck determines the opportunity.** Low-batch weight-bound decode is the classic
  favorable case. At compute saturation, extra verification and drafting can hurt; batching
  and variable accepted lengths also create scheduling costs. The earlier vLLM/ByteByteGo
  accounts motivate reducing speculation under load, but Samarin adds long-context,
  cache-bound large-batch exceptions. Batch size is a useful signal, not a universal on/off rule.
- **System tax vs token math.** Mayank's 2.5× versus ~1.8× timing diagram and
  verification/draft shares (52%→74% and 24%→10%) are **illustrative**, not measurements.
  They show how overheads can absorb a theoretical gain; they do not establish a universal
  batch-scaling curve. The October 16 lint removes this page's earlier "measured" label.
- **Constraints:** the direct tokenwise algorithm assumes proposals in the target's token
  space; auxiliary weights, private cache, workspace, and rejected computation can compete
  with target serving. A rejection ends the committed draft prefix, not necessarily all useful
  proposal information.

### The method families

Drafts can come from a separate model, n-gram prompt lookup, or target-conditioned modules.
**Medusa** adds prediction heads and tree verification; exactness depends on its acceptance
variant. Original **EAGLE** uses feature prediction, while **EAGLE-3** fuses multiple target-layer
features and drops the feature-regression objective in favor of token training. These are
different training designs, not interchangeable names for one feature-space method.

### It is a bet

- In the earlier Llama-3.1-8B experiment on a single 48 GB Ada GPU, EAGLE3 was
  **slower in both tested regimes**: greedy batch 1 and a non-greedy saturated load test at
  approximately 500 concurrent requests. The reported acceptance length was τ=1.81. That is a useful negative
  operating point, not a rule that small targets always lose. Larger targets and better
  agreement can create headroom, but draft and verification costs still need measurement.

## Relationship to neighbouring levers

[[Model Quantization and Efficiency|Quantization]] cuts representation size and
[[KV Cache|cache compression]] cuts history traffic; speculation amortizes target work over
more committed tokens. Their gains need not multiply. Exact speculation aims to serve the
**same output distribution** more efficiently, whereas [[Test-Time Scaling]] changes the
inference procedure to seek better answers.

## The headroom speculation depends on can already be spent

The strongest constraint on this page comes from [[Changyi Yang - Why MLA and MTP Fight Each Other]], and it is not about acceptance rate at all. Speculation works because a memory-bound decode leaves GPU compute idle; verifying K drafted tokens in one pass costs arithmetic that was going to waste. Formally, HBM traffic barely grows with the number of verified query positions S while QK/PV compute scales nearly linearly, so `AI(S) ≈ S · AI(S=1)` — speculation is a device for climbing the roofline (see [[Arithmetic Intensity and the Roofline Model]]).

In Yang's attention-core analysis, cache reuse can already have spent that headroom.
DeepSeek-style MLA reaches ~256 FLOP/B at a single query and Kimi K3's MLA layer ~192 FLOP/B,
against balance points of ~206 FLOP/B on H200 and the two-to-three-hundred range on H100/B200.
Taking S to 2 gives 512 and 384, moving past those modeled balance points; a low-intensity
MQA workload at AI ≈ 70–100 has more arithmetic headroom. These kernel-level calculations
explain a possible collision, not a universal end-to-end latency result.

Two corollaries:

- MLA and multi-token prediction are **not independent optimisations**. Both can spend the same
  compute-for-bandwidth headroom. This also applies to self-drafting MTP: avoiding a second
  full language model does not eliminate auxiliary parameters, state, or workspace.
- The cited attention-core model places typical 2–8-position windows below its S ≈ 171
  dense-GEMM crossover. That modeled threshold does not determine every serving engine's
  actual kernel dispatch.

[[Jacob Peake - AI Chip Architectures]] describes the same mechanism from the hardware side: speculative decoding and multi-token prediction exist to promote decode GEMVs back into GEMMs, alongside continuous batching — which means batch size and speculation are also competing for the same headroom, not stacking on it.

## Where the technique comes from

[[Wafer - AI Performance Engineering Resources]] supplies the lineage this page has been describing through a single vLLM implementation write-up. The method was introduced independently by Leviathan et al. (*Fast Inference from Transformers via Speculative Decoding*) and Chen et al. (*Accelerating Large Language Model Decoding with Speculative Sampling*), both establishing its distribution-preservation contract: the correct accept/reject rule reproduces the target model's output distribution.

Later work replaces a separate general-purpose draft model with target-conditioned components.
**Medusa** adds heads and **EAGLE** uses target features. This can reduce the serving burden,
but auxiliary checkpoints, training, and alignment with a particular target version remain
operational responsibilities; self-drafting does not make them disappear.

## The same idea, one layer up

[[Speculative Tool Execution]] ([[Alex L. Zhang - Speculative Programmatic Tool Calling]]) applies this page's pattern above the token level: a harness parses tool calls out of a *partially generated* program and pre-launches them, so that if the finished program invokes them they return from cache. Guessing actions instead of tokens.

The structural analogy is close — speculative work overlapped with a serial process, discarded when wrong — but the guarantees do not carry over. Exact token verification can preserve a distribution; speculative tool calls do not inherit that proof. An unused call has already consumed resources and may have effects outside the decoder. A rejected draft also costs local compute, memory, and scheduling time, which need not have been idle.

Both can exploit overlap when the workload has suitable headroom. A locally served model is not
automatically memory-bound, and even then extra calls can compete for memory bandwidth and cache
capacity. The argument from [[Arithmetic Intensity and the Roofline Model]] identifies a possible
opportunity, not free sub-agent compute.

## A fourth draft family, and what production actually reports

[[ByteByteGo - How to Make LLMs 3X Faster]] adds a draft source the taxonomy above does not cover:
**a degraded copy of the target model itself**. The draft runs the same weights under a reduced
compute budget — quantization, layer skipping, or a compressed KV cache — while verification runs
at full precision. QuantSpec drafts with 4-bit weights and a 4-bit KV cache and reports above
**1.78× with acceptance above 90%**.

This reuses the target's weights rather than training an independent general-purpose drafter.
Unlike learned auxiliary heads, the described degraded-weight approach needs no separate
drafter training, but quantized copies, scales, cache formats, and workspace still depend on
the implementation. Draft and target share hardware and cache structures. It also makes [[Model Quantization and Efficiency|quantization]]
do double duty: the same 4-bit machinery that cuts bytes per weight becomes the mechanism for
generating cheap drafts.

The same source supplied an early **production** acceptance figure: DeepSeek reported
**80–90% acceptance for the second predicted token when serving DeepSeek-V3**, with roughly 1.8×
generation throughput. This is a position-specific, reported serving result, not a constant α
for every slot of the geometric model. The later Samarin survey also discusses production DSpark
comparisons, so production evidence here is no longer limited to this older account.

## Acceptance depends jointly on the drafter and workload

The earlier workload-centered account explains why identical deployments can behave differently
on different traffic. Samarin's overlap formula adds the other half: acceptance depends on
both target and draft distributions, hence on model pairing, training, prefix, task, and sampling.

Structured or repetitive output can favor a suitable drafter; task labels alone do not determine
agreement. Temperature changes both distributions and their overlap, so acceptance need not
decrease monotonically with temperature.

The operational consequence is uncomfortable. Two teams can deploy the identical configuration on
identical hardware and get different results, because their traffic differs. Speculative decoding is
therefore not a setting that can be validated once and shipped as a default; it has to be measured
against the actual request distribution, and re-measured when that distribution shifts.

## No direct prefill acceleration is not unchanged TTFT

Speculation targets generation rather than directly accelerating prompt processing. End-to-end
time to first token can still change through draft initialization, queueing, scheduling, and
resource competition; unchanged prefill work does not imply unchanged TTFT.
Short outputs limit the generation work available to accelerate, and a large prefill share
limits the end-to-end gain. DeepSeek stated the tradeoff in
the same direction: multi-token prediction *slightly reduces* throughput while significantly
improving end-to-end generation latency. That is a reported operating-point tradeoff, not a
universal law that speculation must reduce aggregate capacity. ByteByteGo does not align that
statement's measurement boundary with the separate roughly 1.8× throughput figure above.

## From concurrency-only switching to acceptance-aware scheduling

The earlier account partially answered the question of auto-tuning K and the on/off switch by
**observing concurrency instead of predicting acceptance**.

[[ByteByteGo - How to Make LLMs 3X Faster]] describes vLLM batch-size-based disabling and dynamic
draft lengths that shrink under load. Concurrency is a resource-pressure signal, not a sufficient
measurement of spare compute or a claim about every current engine version.

The article cites an unnamed evaluation reporting **up to 1.96× on a 70B model at batch
size 1, declining to 1.21× at batch size 128**, and possible losses at higher concurrency.
Without its hardware, draft configuration, and workload, this is not a portable scaling curve.

The October 16 ingest updates the earlier claim that no described system predicts draftability.
[[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] describes **DSpark**
combining predicted conditional acceptance with the engine's profiled step rate to allocate
draft lengths across a batch. This is model- and engine-specific evidence, not proof that every
vLLM deployment implements that controller or that confidence generalizes to shifted traffic.

## Has speculation changed category?

This page frames speculation as spending headroom that could be spent elsewhere — a tradeoff. [[Philip Kiely - The Efficient Frontier of LLM Inference]] argues the category boundary has moved, and the disagreement is
worth keeping visible rather than resolving.

The historical framing is granted: speculation *was* a tradeoff technique, because it was expensive, sequences
were short, acceptance rates were low, and it was viable only at small batch sizes. The claim is that
**EAGLE-3, DSpark and DFlash** changed this, because their strength yields efficiency from **skipped forward
passes** in addition to raw latency reduction — a genuine reduction in work rather than a reallocation of it.
That would make speculation **frontier-moving**: gains that can be allocated to latency or throughput at will.

The qualification is retained in the same source: these methods still **compete with the main model loop for
resources**, and so still cap maximum batch size. Code generation benefits most, because output sequences are
relatively predictable — which is also why it is the case most likely to overstate the general result.

Samarin supplies a way to test that claim rather than settle it by category: count all draft,
verification, cache, and scheduling work at a matched serving objective. Cache-bound large-batch
wins qualify the older low-load-only view; below-baseline examples qualify blanket frontier
improvement. See [[Inference Efficiency Frontier]].

## Cheap hardware changes the break-even point

[[ByteByteGo - How to Run a Big Model on Cheap Hardware]] frames speculative decoding as a three-way
trade: draft agreement, target verification cost, and extra draft-model memory. A smaller machine can
lose the latency benefit when the draft model or verification competes for scarce fast memory.

## The verifier, drafter, and scheduler form one optimization problem

[[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] replaces the assumption
of one cheap verification pass with an explicit cost model. For batch B, N draft-tree nodes,
and target step cost T, the idealized speed ratio is
`tau(N) * T(B) / (T(B * (N + 1)) + T_draft)`. Attention, kernel shape, and compaction affect
the denominator as much as acceptance affects the numerator.

Its illustrative alpha=0.8, K=5, c=0.05 example yields about **3.69 committed tokens**,
**2.95x** with serial drafting, and **3.51x** with one parallel pass under cheap verification.
These are calculations, not measurements. A cited Qwen3-4B/GSM8K comparison gives EAGLE-3 and
DFlash the same **tau=4.2**, but **2.1x versus 3.3x** speedups; a separate
Qwen3-8B/MATH500 AMD-vLLM example puts EAGLE-3 at **0.44-0.88x** baseline.

Parallel proposals reduce serial draft work but can combine incompatible output marginals.
The survey describes DFlash as a one-step masked block predictor at inference, and
DSpark/Domino as restoring dependence with lightweight causal heads. Tree verification needs
ancestor-only attention; block verification uses a different joint prefix rule. Reusing
rejected proposals does not authorize committing them to target history.

Training must match that verifier and the prefixes encountered at deployment. Minimizing KL,
maximizing token overlap, maximizing block acceptance, and minimizing sequence-level verification
rounds are different objectives for a limited-capacity drafter; see [[Knowledge Distillation]].
Private drafter cache versus borrowed target state is a separate memory choice, not something
acceptance length measures.

## Determinism and variable-length speculation are competing engine settings

[[Mehul Gupta - What is DeepSeek DeepInfer]] adds two things this page did not have, from a secondary
account of an open-source engine that reports **no measurements whatsoever**.

**K is an environment variable with a default, not a model property.** DeepInfer exposes
`DEEPINFER_USE_NEXTN_DECODE` with a **maximum draft length defaulting to five**, with variable-length
speculation controlled by environment settings and **DSpark** proposing tokens that the main model
verifies under confidence-scheduled verification. The article's own warning is the useful part: a draft
length of five **does not** imply five-times-faster generation. That is this page's τ arithmetic stated
in plain language — under constant conditional acceptance at K=5, α=0.85 yields about **4.15** committed
tokens and α=0.30 about **1.43**, against a ceiling of K+1=6 — and the gap between 1.43 and 6 is before
any draft or verification cost is charged. The author attributes the dependence correctly: gains follow
from accepted draft tokens, verification cost, workload, and hardware, none of which the source measures.

**The new tension is with reproducibility.** This page already separates *exactness* (the accept/reject
rule reproducing the target's output distribution) from *reproducibility* (position-consistent Gumbel
noise matching a sampled path). DeepInfer introduces a third relationship neither covers: the engine
pursues **batch-invariant inference**, intended to make results independent of dynamic batch
composition, and in the stated NVIDIA deterministic configuration — fixed `seq_seed` plus documented
settings — **variable-length MTP decoding is disabled**.

If that holds generally, batch-invariant determinism and variable-length speculation are mutually
exclusive settings rather than orthogonal features, which gives speculation a cost this page has not
been charging it: the ability to reproduce a serving run. The mechanism is plausible — a draft length
that varies with batch state makes the committed-token boundary batch-dependent, so the composition the
determinism effort is trying to neutralise re-enters through speculation — but the source states the
configuration, not the reason. Nothing here quantifies the throughput given up by disabling it, and
nothing establishes that other engines face the same exclusion.

## A drafter's own failure positions can guide training, but acceptance still is not speed

[[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]] supplies
a production adaptation case. The starting DFlash2 drafter had about **17% higher served
acceptance length** than Decagon's production MTP drafter; adaptation added about **14%
relative to that starting DFlash2 checkpoint**. Neither figure is a throughput gain, and
the two percentages must not be added.

The training loop uses the drafter's own rollout rejection positions, refreshes rollout
checkpoints, and varies sampling density and weighting. This follows the earlier survey's
requirement to train on deployment-like prefixes rather than only clean teacher text.
Recipes and checkpoints are pinned, with CPU checks and a 50-step GPU rehearsal before
expensive runs.

Promotion depends on measured serving cost, not acceptance alone. Draft overhead and
prefill-heavy traffic can erase the benefit. The results table reports **1.34x** for
DFlash2 adaptation against the production drafter under an endpoint's latency limits, a
different comparison from the 14% acceptance experiment. The serving pool is excluded from
training/checkpoint selection according to the authors, but it is repeatedly consulted for
optimization. The account is first-party, its general baseline wording is inconsistent,
and it does not isolate every recipe component.

## One release can ship built-in and separate drafters

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] reports that "Nvidia's models ship with
integrated MTP capabilities and separate draft models". That puts two kinds of drafter in one
release: multi-token prediction (MTP), an auxiliary mechanism trained to predict further ahead, and
an independent drafter. The article does not say when a deployment should use one or the other, and
it gives no acceptance rate, τ, or speedup, the same evidence gap as the DeepInfer default recorded
above.

Because Nemotron is a Mamba-attention hybrid, the drafter's own state also matters:
[[Linear Attention and Recurrent Memory]] records that a drafter can reintroduce the memory a hybrid
target removed. The account does not describe the drafters' architecture, so that cost cannot be
assessed from it.

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] puts a training price on the built-in
kind. On the authors' 256-node runs, early steps took about **37%** longer with one MTP layer, and
spreading the model over 8 pipeline stages did not close the gap. Mellum2 reports **7%** extra
training time for a 14B MoE. The handbook suggests much of the gap may come from placement. Unless
the layout moves it, Megatron puts the MTP layer on the last pipeline stage. Ling 2.0's team
measured an MTP layer at about **1.7x** the compute of a standard MoE layer and gained **40%** end
to end by repartitioning around it.

Two exits are recorded. Megatron's `--mtp-detach-heads` trains the MTP layer only as a draft model
and leaves the main model alone. DeepSeek-V4.1-Flash used no backbone MTP during pretraining and
trained DSpark separately afterward. None of this measures acceptance rate or decode speed.

## A code-level trace of one production speculative step

[[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]] reads Baseten's open-sourced
engine for DeepSeek-V4.1-Flash and shows what a single step does. DeepSeek's DSpark drafter proposes a
block. On the SM103 profile the draft limit is **six**, so the target verifies **seven** positions. A
confidence kernel can shorten the block below a cumulative threshold of **0.3 (TP4)** or **0.2 (TP8)**,
"profile choices, not universal optimal constants". The GPU picks the verification branch inside a
captured CUDA graph, so the host never reads the score.

Two details sharpen this page. Acceptance uses a **block sampler** that tests every candidate length and
"chooses the **largest passing length**", which is neither greedy matching nor per-token `min(1, p/q)`.
And distribution-preserving speculation preserves the distribution of the *numerical implementation*: it
"does not make a quantized target identical to a higher-precision model". The relayed **5.6 tokens per
step ≈ 4.6 accepted drafts + 1** is Baseten's figure on one Tetris-HTML demo, not a τ measured across
workloads.

The draft limit of six sits beside DeepInfer's default of **five** for the same model family (see the
determinism section above). The draft budget is an engine profile setting, not a model constant.

## Exact speculation on an FPGA, with the drafter on the host CPUs

[[Ankit Gupta - Vibecoding an Inference Chip]] adds a hardware case where exactness is enforced bit for
bit. In an agent-built FPGA decoder for a ternary-weight model, prompt-lookup drafting on the host, with
the FPGA verifying several tokens in one pass, gained only **1.04×** (49.21 → 51.25 tok/s). Later, a
real draft model, "a cut-down Maple" on the F2 instance's host CPUs with the FPGA verifying every
token, gained **1.12×** (94.44 → 105.63 tok/s). A further step added re-speculation after misses of a
provisional next-token guess, bundled with other changes.

*Reviewer inference:* putting the drafter on host CPUs keeps it off the accelerator's scarce memory,
which is the competition that [[#Cheap hardware changes the break-even point]] warns about. The capture
reports no acceptance rates, and the re-speculation step is not separated from the changes it was
bundled with.

## Built-in MTP drafting in local runtimes

[[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] reports that multi-token
prediction speculative decoding is supported "out of the box" for Qwen4-35B-A3B in llama.cpp,
enabled with `--spec-type` and `--spec-draft-n-max`: with **3** draft tokens, "generation speed
increased 22% on an Apple Silicon M5 with the Q4 quant". The vLLM recipe uses MTP with **2** draft
tokens on one H200, alongside an nvfp4 KV cache and an fp8 indexer cache, and reports "~330 tokens
per second (~90 ms to first token)" for one request and "~2,660 output tokens per second across 64
concurrent requests"; SGLang reports "~260" and "~2,180" on the same hardware. All figures are
first-party, and no workload, prompt length, output length or acceptance rate is given, so the
drafting gain cannot be separated from the other settings in the recipe.

Compressed local models ship draft heads too.
[[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]] relays that PrismML's
Ternary Bonsai 2.5 27B adds a built-in MTP draft head "lifting decode speed from 111 to 204 tokens
per second on RTX 4090 GPUs", and that Edge0-145B carries a **1.26B** MTP draft head. Both are
vendor-reported, with no acceptance rate or workload stated, the same evidence gap as the Nemotron
drafters in "One release can ship built-in and separate drafters" above. The article expects base
architectures, quantization formats, "speculative draft heads, and inference kernels" to converge
"into vertically co-designed stacks".

An independent measurement on a GB10 complicates the launch figure. [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]] compares drafting configurations for Qwen4-35B-A3B against one-token MTP. Three-token MTP gained **+20.6%** on code and **+27%** on structured output but lost **9.3%** on an essay benchmark and **5.6%** on separate prose prompts. A DFlash2 drafter gained **+29%** and **+42%** but lost **9 to 18%** on the essay. The author keeps one-token MTP for a mixed research, writing and coding workload. Drafting depth is a workload-dependent choice, not a free speedup. No acceptance rates are given, and the measurements come from one shared box with another model resident.

## Drafts that cost nothing: repeats in agent logs

[[Voyage AI - ilogs - 26x Faster Lossless Compression with LLMs]] uses speculative decoding inside a lossless decompressor. Unzipping is autoregressive, one token at a time, because the decoder must recompute the model's probabilities to recover each token. Agent logs repeat commands and their output, so when a command repeats, the decoder drafts the tokens that followed it last time (up to 8) and the GPU checks the whole draft in one pass. The drafts "cost almost nothing to make". In the authors' ablation the measured gain is small: removing speculative unzip made unzip 1.09× slower (measured at 4K segments with copies and the n-gram mixture off on both sides), and the authors note that "time changes of a few percent are within run-to-run noise". Turning long repeats (at least 48 tokens) into copies before the model runs mattered more: without copies, zip was 1.25× and unzip 1.16× slower at 8K segments, and the ratio fell by 1.2 points. Repeat-heavy inputs may be better served by removing repeats than by drafting them. All figures are first-party.

## Drafting and shorter trajectories are separate gains

[[Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents]]

Glimmer pairs one family of drafters with device-specific verification widths: eight positions on M5 Max
(one anchor and seven drafts) versus sixteen on the other tested devices. These widths do not count
accepted drafts; batch-one trace averages
without an otherwise matched non-speculative run cannot isolate the speedup.

## What the drafter borrows from the target

[[Alpha Signal - AtomicChat Atomic Engine Local Inference]] describes a Gemma head sharing the target tokenizer and KV cache, and a Qwen head reusing the
loaded model. [[Tencent Hy Team - Hy4.1 Flash]] goes further for Hy4.1 Flash: DFly2.1 shares both the target cache and the sparse
indexer's selection of up to 2,048 positions. The claim of no separate draft KV does not make the
draft weights or their computation free.

[[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] reports a 131 MB draft head and up to 102.1 tokens per second sustained for structured output
at temperature zero on a 16 GB M5 MacBook Air. The reported math rate is 80.5. Shared state can
reduce the memory bill, but the output distribution still matters to how many proposed tokens
survive verification.

## Open questions

- How well do acceptance predictors such as DSpark's calibrate under traffic or target-model
  changes, and when is their overhead justified over concurrency-only switching?
- Can cross-tokenizer or tokenizer-free speculation relax the same-family constraint?
- Where is the model-size/batch crossover at which speculation reliably pays, and how does it shift with EAGLE-style feature drafting?
- Should a serving stack disable speculation automatically for high-arithmetic-intensity attention architectures, and can the balance point be probed at runtime rather than assumed from the datasheet?
- Is the determinism/variable-length-speculation exclusion general, or specific to DeepInfer's stated NVIDIA configuration? The vault has one secondary report of the setting and no account of the mechanism.
- What throughput does a deployment give up to obtain batch-invariant results, and which workloads — regulated decisions, evaluation substrates, incident reproduction — are worth paying it?
- Can a fixed-length draft budget preserve batch invariance while keeping most of the gain, or does any useful draft-length controller necessarily read batch state?
- DeepInfer pairs a draft-length default of five with confidence-scheduled verification but publishes no acceptance rate, no τ, and no speedup. What is the minimum evidence an engine should publish alongside a speculation default before anyone can evaluate it?
- When a release ships both integrated MTP and separate draft models, which should a deployment use
  at which batch size? The Nemotron account names both but publishes no acceptance or speed figures.
- Block-level acceptance that takes the largest passing length is used in at least one production engine. How does its committed-token rate and output distribution compare with per-token rejection sampling at the same draft budget? The vault has the rule, not a comparison.

## Related pages

- [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- [[Decagon]]
- [[Mehul Gupta - What is DeepSeek DeepInfer]]
- [[DeepSeek]]
- [[Inference Serving Engines]]
- [[Prefill-Decode Disaggregation]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]
- [[Knowledge Distillation]]
- [[Mayank Pratap Singh - Speculative Decoding in vLLM]]
- [[Changyi Yang - Why MLA and MTP Fight Each Other]]
- [[Jacob Peake - AI Chip Architectures]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[LLM Inference]]
- [[KV Cache]]
- [[Model Quantization and Efficiency]]
- [[GPU Execution Model]]
- [[Test-Time Scaling]]
- [[Small Language Models]]
- [[AI Knowledge Base Overview]]
- [[Wafer - AI Performance Engineering Resources]]
- [[Serving Benchmarks and Goodput]]
- [[Speculative Tool Execution]]
- [[Programmatic Tool Calling]]
- [[Alex L. Zhang - Speculative Programmatic Tool Calling]]
- [[ByteByteGo - How to Make LLMs 3X Faster]]
- [[Inference Efficiency Frontier]]
- [[Philip Kiely - The Efficient Frontier of LLM Inference]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]]
- [[Baseten]]
- [[Inference Determinism]]
- [[Ankit Gupta - Vibecoding an Inference Chip]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]]
- [[Qwen]]
- [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]]
- [[Voyage AI - ilogs - 26x Faster Lossless Compression with LLMs]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[Tencent Hy Team - Hy4.1 Flash]]
