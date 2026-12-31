---
type: concept
created: 2026-06-17
updated: 2026-12-31
tags:
  - concept
  - kv-cache
  - inference
  - long-context
  - quantization
source_ids:
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-06-10-0xkato-how-llms-actually-work
  - src-2026-06-17-prateek-singh-kv-cache-turboquant
  - src-2026-06-24-bytebytego-llm-vs-slm
  - src-2026-06-26-nithin-llm-inference
  - src-2026-06-29-siddhant-rai-turboquant
  - src-2026-07-06-mayank-pratap-singh-speculative-decoding
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-07-29-bytebytego-chatgpt-agent-loop-optimization
  - src-2026-08-26-bytebytego-how-to-make-llms-3x-faster
  - src-2026-08-31-bytebytego-chatbot-request-lifecycle
  - src-2026-09-09-raschka-astra-looped-hidden-reasoning
  - src-2026-09-07-semianalysis-tpu-inferencex
  - src-2026-09-13-ranganathan-gke-inference-gateway
  - src-2026-09-13-rahman-quantizing-llms-gke
  - src-2026-09-14-alphasignal-deepseek-v4-1-flash
  - src-2026-09-21-bytebytego-big-model-cheap-hardware
  - src-2026-09-24-modal-quail-billion-tokens-per-minute
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-14-dickson-kv-cache-handoffs
  - src-2026-10-11-samarin-speculative-decoding
  - src-2026-10-14-vllm-nixl-push-connector
  - src-2026-10-21-bytebytego-prompt-vs-semantic-caching
  - src-2026-10-26-cerebras-trillion-parameter
  - src-2026-10-27-bytebytego-apple-on-device
  - src-2026-11-04-raja-model-gpu-fit
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-10-alphasignal-latent-sparse-attention
  - src-2026-10-31-william-morgan-kinference-benchmarks
  - src-2026-11-19-ashish-subedi-antigravity-quota
  - src-2026-11-25-vinod-kv-cache-aware-routing-reproduction
  - src-2026-11-24-vllm-gr-announcement
  - src-2026-11-05-intelligentlearn-inference-trade-offs-part-1
  - src-2026-11-14-intelligentlearn-inference-systems-part-2
  - src-2026-11-30-ai2-olmicro
  - src-2026-12-06-eric-zhang-inference-routing
  - src-2026-10-20-gupta-deepseek-deepinfer
  - src-2026-12-16-splunk-token-meter
  - src-2026-12-14-perplexity-collaboration-beats-routing
  - src-2026-12-12-wenyao-gao-inference-advantage-half-life
  - src-2026-12-24-alpha-signal-looped-transformers-local-ai
  - src-2026-12-18-alphasignal-loyalai-6gb
  - src-2026-12-18-meta-muse-glimmer-1-5
  - src-2026-12-29-alphasignal-atomicchat-atomic-engine
  - src-2026-12-28-vllm-router-agent-aware-scheduling
  - src-2026-12-28-alphasignal-hashgrid-kvbits
  - src-2026-12-23-fermion-research-neutrino-2
  - src-2026-12-25-deepseek-3fs
status: active
---

# KV Cache

## Definition

KV cache is the stored collection of Key and Value tensors from previous tokens during autoregressive Transformer generation. Instead of recomputing Keys and Values for the entire prefix every time the model generates a new token, the model computes them once, stores them, and appends only the new token's K/V tensors on each decoding step.

## Why it matters

KV cache turns generation from "reread the whole book every token" into "reuse the notes already taken." That is essential for fast autoregressive decoding, but it creates a different bottleneck: long contexts consume huge GPU memory because the cache grows with context length, layer count, head dimension, number of K/V heads, and precision.

## Current synthesis

- [[Transformer Architecture]] treats KV cache as the operational side of attention: architecture is not just a training blueprint, because real decoding depends on cached inference state.
- [[0xkato - How LLMs Actually Work]] clarifies the basic role of KV cache inside multi-head attention: each attention head would otherwise need old Key and Value vectors for every token repeatedly. Modern GQA reduces memory pressure by letting many query heads share fewer K/V heads.
- [[Prateek Singh - KV Cache and TurboQuant]] gives the clearest systems framing: KV cache trades repeated compute for memory storage. For short contexts this is an obvious win; for long contexts, memory becomes the main limiter.
- [[ByteByteGo - Large Language Models vs Small Language Models]] shows how KV-cache pressure shapes [[Small Language Models]]. Grouped-query attention, sliding-window attention, and layer-level cache sharing are not just academic attention variants; they are direct responses to the memory limits of phones, edge devices, and high-volume serving.
- [[Nithin - What Actually Happens During LLM Inference]] places the cache inside the inference lifecycle (see [[LLM Inference]]): prefill builds reusable K/V states, and subsequent attention reads the needed history. Low-batch dense decode can be memory-bandwidth-bound, but weight reuse, sparse/windowed attention, kernels, and placement affect the traffic. Cache size alone does not determine tokens/sec, and evicted states may need recomputation.
- [[Changyi Yang - Why MLA and MTP Fight Each Other]] reframes this page's whole optimization landscape. Cache *size* is the visible variable, but the governing one is **arithmetic intensity** — FLOPs per byte moved (see [[Arithmetic Intensity and the Roofline Model]]). Counting FLOPs and HBM bytes for the attention core during single-token decode collapses the four structures into one formula with a sliding KV-head count: `1 → H_q/H_kv → H_q → ~2H_q` for MHA, GQA, MQA, and MLA. Context length and head dimension cancel out; even MLA's latent dimension cancels. Three consequences revise claims made above:
  - **At fixed query heads, KV sharing reduces history bytes without reducing the counted QK/PV attention-core FLOPs.** The analysis excludes K/V projections and other work, so it is not a claim about unchanged total prefill cost or an invariably compute-bound phase.
  - **MQA's arithmetic intensity ceiling is the query head count, and architectures fix that number** at 32, 64, or 128. You cannot buy intensity by adding heads, which is why cross-head reuse alone cannot reach a modern GPU's few-hundred FLOP/byte balance point.
  - **MLA's distinct contribution is having one latent serve as both K and V**, not merely storing fewer bytes. That is where its factor of just under 2 over MQA comes from. Framed this way, the "architecture-level sharing" family above is better read as a **data-reuse ladder** than as a compression ladder.
- The same source also shows the cache is not one thing to one kernel. The identical MLA computation can be bracketed two ways — expand the latent into K/V for a dense GEMM, or score directly against the wide latent — with a crossover near **S ≈ 171** query tokens, and sglang dispatches on exactly that split. Sparse attention reverses the preference: with DeepSeek-V3.2-style selection of `index_topk = 2048` tokens, the latent path gathers by index and its cost goes from L to k, while the dense path must still expand the entire history because no selective GEMM operator exists.

## Memory scaling

KV cache grows linearly in sequence length:

```
KV memory ~= 2 x tokens x layers x KV_heads x head_dim x bytes_per_value
```

The leading `2` is for Keys and Values. The practical implication is severe: doubling context length doubles the cache. The source's example numbers show why long-context serving is hard even when model weights fit:

| Model | 4K tokens | 32K tokens | 100K tokens | 1M tokens |
| --- | ---: | ---: | ---: | ---: |
| LLaMA 3 8B | 537 MB | 4.3 GB | 13.1 GB | 131 GB |
| LLaMA 3 70B | 1.3 GB | 10.7 GB | 32.8 GB | 327 GB |
| Mistral 7B | 537 MB | 4.3 GB | 13.1 GB | 131 GB |

## Optimization families

KV-cache optimization is not one technique. The current design space has several families:

1. **Token eviction** — H2O and StreamingLLM identify low-importance tokens and delete them from the cache. This can produce high compression but is risky for retrieval or tasks where a "low-attention" token later becomes crucial.
2. **Paged allocation** — vLLM / PagedAttention do not shrink the tensor values; they allocate cache memory in pages to reduce fragmentation and raise utilization.
3. **Architecture-level sharing** — GQA, MQA, and MLA reduce the number or representation size of K/V heads. These are powerful but must be built into the model architecture/training recipe.
4. **Predictive skipping** — SnapKV and PyramidKV use early-layer signals to predict which tokens matter later, trading memory for task-dependent prediction risk.
5. **KV quantization** — store K/V values in fewer bits. Simple INT8 gives a safe 2x reduction; more aggressive 3-4 bit schemes require additional tricks to avoid corrupting attention scores.
6. **Sliding-window and cache-sharing designs** — restrict some layers to recent context or reuse cache state across layers. These are especially relevant for small/on-device models where every additional token competes with memory and battery budgets.
7. **Sparse selection** — an indexer or a cluster search picks a subset of cached tokens for each query, and attention runs over that subset. Unlike eviction, nothing is deleted, so it cuts the attention work over a long cache rather than the stored cache; see [[Sparse Attention]] and "Sparse selection reads less of the cache without storing less" below.

## TurboQuant

TurboQuant is an aggressive KV quantization pipeline described in [[Prateek Singh - KV Cache and TurboQuant]]. Its key promise is 3-4 bit KV cache compression without retraining and without token deletion.

The pipeline:

1. **Random rotation** spreads outlier-heavy KV values across dimensions with an orthogonal transform, preserving inner products while making quantization easier.
2. **Scalar quantization** maps the rotated values into low-bit centroids, with 3-bit framed as the production sweet spot.
3. **QJL bias correction** stores lightweight Johnson-Lindenstrauss sign sketches to correct systematic attention-score bias introduced by quantization.

The important distinction: TurboQuant compresses **runtime KV cache**, not model weights. It should be combined with separate weight-compression methods such as GPTQ/AWQ if the model weights themselves are the bottleneck.

[[Siddhant Rai - TurboQuant - Online Vector Quantization]] adds the deeper mathematical account behind this pipeline. It reframes KV quantization as a **rate-distortion problem** whose true objective is preserving the attention inner product `qᵀk ≈ qᵀk̂`, not raw MSE. The reason weight-style methods fail on the cache is statistical: weights are static and roughly Gaussian (calibrate offline once), while KV vectors are **dynamic and shift per input**, so any fixed codebook (INT4 uniform, NF4 Gaussian) is misaligned. TurboQuant therefore *transforms then quantizes* — rotate into a known Gaussian space and apply a **Lloyd-Max optimal codebook** (the "where the vector is" / MSE branch) — and handles the leftover with **QJL**, a Johnson-Lindenstrauss random projection plus 1-bit sign quantization (the "which direction" / inner-product branch). Reported results include perfect needle-in-a-haystack recall at ~4× compression.

[[Speculative Decoding]] ([[Mayank Pratap Singh - Speculative Decoding in vLLM]]) touches the
cache from the other side. Verification computes target states for proposed positions and
retains the committed prefix, rather than blindly copying draft-model cache entries. A separate
drafter also competes for memory (the source's example is roughly 14 GB for a 7B draft alongside
a 70B target). That can limit concurrency, but does not make speculation exclusively a low-batch
technique: the newer Samarin survey includes cache-bound large-batch gains.

## Primary sources for the optimization families

[[Wafer - AI Performance Engineering Resources]] maps this page's families onto their originating work, which is useful because several are known here only through explainers:

- **Fewer heads to cache** — grouped-query attention (GQA) shares key/value heads across query heads; DeepSeek-V2's multi-head latent attention (MLA) compresses them into a latent vector instead.
- **Fewer bits per entry** — KIVI performs asymmetric 2-bit KV quantization without retraining, complementing the weight-side methods on [[Model Quantization and Efficiency]].
- **Moving the cache instead of recomputing it** — CacheGen streams and compresses KV state for fast context loading; Mooncake builds a KV-cache-centric disaggregated serving architecture around the same idea.

The last family is the one that changes the shape of a deployment rather than its constants. Once the cache is a transferable artifact rather than a per-GPU side effect, prefill and decode can live on different hardware ([[Prefill-Decode Disaggregation]]) and prefix reuse can span requests and machines rather than being confined to one process.

## Prefix stability is an application-level concern

[[ByteByteGo - How ChatGPT Optimizes its Agent Loop]] adds the caller's side of ordinary exact
prefix reuse. Keeping a prompt prefix **byte-identical** is a practical application discipline;
the tokenized prefix and model/runtime cache compatibility still determine whether reuse is
valid. The article's concrete case is Codex serializing MCP tool definitions from a hash map, so
the same tools appeared in a different order on each request and broke reuse. A rotating timestamp
or regenerated preamble near the front would do the same and add first-token latency; those two
are illustrative rather than reported. Learned cross-model conversion, discussed below, has a different
and approximate contract.

The practical rule is to treat the prefix as a stable interface — append rather than rewrite, and keep anything volatile at the end of the context. On caches with explicit breakpoints, order alone is not enough: a prefix is stored only where a breakpoint ends it, as [[Semantic Caching]] records from one production agent. This is what makes prefix reuse the dominant win for agent and chat traffic noted in [[Inference Serving Engines]], and why [[Agentic Loop]] treats cache-awareness as a constraint on how a loop is built.

## The cache budget is what speculation spends

[[ByteByteGo - How to Make LLMs 3X Faster]] makes the competition explicit. A separate draft model
costs VRAM, and that VRAM **comes out of the KV-cache budget**, directly reducing how many concurrent
requests the server can hold. Speculative decoding is therefore not a free latency win layered on top
of the cache; it trades cache capacity — and hence batch size and throughput — for per-request speed.

The same source describes the inverse move. QuantSpec drafts using **a 4-bit KV cache alongside 4-bit
weights** while verification runs at higher precision, reporting above 1.78× with acceptance above
90%. Here cache compression is not only a memory optimization but also the mechanism that generates
cheap drafts: the degraded cache *is* the draft model. That is a use of KV-cache quantization this
page's optimization families did not anticipate, where the quality loss from compression is
acceptable precisely because a full-precision verifier corrects it.

## The memory numbers, and what paging recovered

[[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]] puts figures on the
scaling this page describes. A **70B model with an 8k conversation needs a few GB of cache per request** —
per request, concurrent with every other request, which is what makes the cache and not the weights the
binding constraint on concurrency.

Naive **contiguous reservation wasted 60–80%** of that memory, because a request's allocation must cover the
length it might reach rather than the length it does reach. **Paged block allocation cut waste below 4%** and
delivered **2–4× throughput** — a throughput gain obtained purely by not wasting memory.

## The capacity ceiling paging cannot move

[[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]] works the formula in
"Memory scaling" for a 70B-class model (8 KV heads, head dimension 128, BF16, 80 layers): **320 KiB
per token**. A 33,280-token document then needs about **10.9 GB**, consistent with this page's
LLaMA 3 70B figure of 10.7 GB at 32K. After weights and overhead, a TP=4 replica keeps about
**159 GB** for KV, so the memory-only ceiling falls from about **690** short chats (700 tokens) to
about **14** long documents. The author stresses that this is "only a capacity ceiling": scheduling,
latency targets and bursts push achievable concurrency lower.

[[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]] separates
what paging can and cannot do. Its primary source, the PagedAttention paper, profiled existing
systems in which **only 20.4% to 38.2% of KV memory was actually holding token state**. That figure
is consistent with the 60–80% contiguous-reservation waste above. Paging bounds allocation waste and
pushes concurrency toward the independent-sequence ceiling, but it "cannot move that ceiling by
itself". Prefix sharing is different, because it changes how much state the sequences need. Two
corpus papers move KV out of HBM: FastDecode, onto off-node CPU machines, and a CXL-PNM design whose
results all come from a cycle-level simulator. The author labels the replacement rule, that state
must meet the latency budget for state access, as a generalisation neither paper states. The same
part notes that in the DUET Mamba-Transformer hybrid the SSM state is fixed-size and attention KV is
the bottleneck. This matches the hybrid-model section below.

## Prefix caching prices the layout

The same source gives the cache an economic surface. Cached prefixes are billed at roughly **1/10 of the input
rate** and expire after minutes, which turns "**stable content at the top, changing content at the bottom**"
from a style preference into a billing decision.

The effect compounds in agent loops, where each tool result re-runs the pipeline: 20 tool calls means the
earliest messages are processed 20 times, so whether they hit the cache determines most of the cost. See
[[Context Engineering]], [[Agentic Loop]] and [[Inference Efficiency Frontier]]. Note that expiry "after
minutes" is a per-provider policy rather than a property of the technique.

## Layer reuse does not reduce the KV cache, and sharing it across loops made a model worse

A clean negative result from [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]. Looped transformers reuse weights across passes, which
naturally suggests the KV cache might be reused too. It is not: **each pass needs its own KV entries**, so
a model applying a 22-layer stack twice carries the cache of 44 layers.

Nanbeige tested the obvious optimisation directly — sharing the KV cache across loops, and halving it —
and **the model performed worse**. The cache is not redundant across passes; each application is
conditioning on a different intermediate representation and needs its own keys and values.

This matters for the parameter-efficiency argument around [[Recursive Architectures]]: weights halve,
compute does not, and memory at inference does not either. The technique buys parameter storage, not
serving cost.

## Cache layout is a tunable with double-digit throughput consequences

[[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]] gives concrete numbers for KV-cache layout decisions on TPUv7, and they are larger
than layout decisions usually are.

**Sequence-on-lane layout doubles usable KV pages, 5,141 → 10,283**, and relaxes the head-dimension
constraint from a multiple of 128 to a multiple of 32. It costs **~3% per-token latency at low
concurrency** but delivers **+16.5% throughput and −95% median TTFT at concurrency 128** — a trade-off
whose sign depends on where you operate.

**A single block-size parameter was worth 49%.** Splitting RPA v3 block size into **fetch-16k and
compute-4k** took decode from **64.9k to 96.3k tok/s** on an inverted-U curve. Notably it shipped as an
**environment-variable override** because the tuned-parameter table could only store one block size — so
the gain is not automatically available to other users.

**In hybrid models the cache competes with recurrent state.** Compact recurrent-state allocation reclaimed
**~76 GiB of HBM** and grew the attention block pool **71%** (see
[[Linear Attention and Recurrent Memory]]).

**And the hardware is moving toward holding it on-chip.** TPUv8i triples SRAM to **384 MB**, sized
specifically for reasoning and agentic KV cache, while KV offload to DRAM and Mooncake Store P2P pooling
sit on the TPU serving roadmap.

## Cache location is routing state; cache precision is capacity state

[[Rahul Ranganathan - Inference Gateway on GKE]] treats cache locality as a routing input. Sending
a continuation to a replica without its prefix cache repeats prefill, raising time to first token
and consuming accelerator work. But sending it to a cached, overloaded replica can be worse, so the
endpoint picker balances cache utilization against queue length rather than applying sticky
sessions blindly. The source notes that a cache may consume **several gigabytes per sequence** and
can exceed weight memory under long context or large batch.

[[Mofi Rahman - Quantizing LLMs on GKE]] supplies the complementary capacity warning. A 27B model at
4-bit precision has roughly **13.5 GB** of weights, which fits inside an L4's **24 GB VRAM** only at
the weight-tensor level. The remaining memory must still hold KV cache, activations, workspaces, and
runtime overhead. Quantizing weights can therefore move the bottleneck *to* the cache; quantizing
the cache can raise concurrency, but only with supported kernels and measured quality.

## The first measured price of ignoring cache location

[[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]] puts vendor numbers on the
routing claim above. Three vLLM pods per arm served Qwen-3.8-27B-FP8. Kinference predicted TTFT per
pod from KV-cache overlap and queue size; a Kubernetes Service spread requests at random.

At light load, on prompts sharing one of 24 16,000-token prefixes, median TTFT fell from **6.88 s to
0.31 s** (ratio 0.045, 95% CI [0.042, 0.596]). On 8-turn conversations it fell from **1.70 s to 0.59
s**. With no shared prefixes the medians did not differ (**6.92 vs 6.83 s**), which suggests the gain
comes from cache hits rather than router overhead. The p95 still dropped from **21.46 to 12.33 s**,
which the authors "likely" attribute to queue awareness.

This confirms the trade-off stated above: the router weighed cache overlap and queue together, not
cache alone. Caveats: first-party, one model, three replicas, prefixes new in every trial, and short
windows (240 s measured). *Reviewer inference:* longer runs or skewed prefix popularity could warm
random replicas more and narrow the gap; the post does not test this.

## Routing can only exploit locality the cache can hold

[[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]] reran the benchmark above independently and found the limit the
vendor post did not state. Each vLLM pod reported **126,976 tokens** of KV cache at a 0.90 memory
fraction, about **381k** per three-pod pool. The shared-prefix workload's 24 prefixes of 16k tokens
make **384k**, about 101% of the pool before any running request is counted. Under load, the
cache-aware router's prefix-hit counts fell toward random by concurrency 24, preemptions appeared from
concurrency 16, and its peak goodput gain was **2.9×** against the blog's **7.4×**. The author's
mechanism is inferred, because the harness did not log which pod served each request: spilling
hot-prefix requests to less busy pods duplicates prefixes and makes the LRU cache thrash. The blog
reported no KV cache size, so the vault cannot tell whether its 48 GB GPUs held the working set.

An extension tests half of the reviewer inference recorded above. With **64 Zipf-distributed 8k
prefixes**, skewed popularity did not narrow the gap. Median TTFT fell 87.6%, and the goodput gain
grew with load, **1.6× / 2.2× / 3.3×** at concurrency 8, 16 and 32, which the author reads as the
hot head of the distribution fitting in cache. Longer runs were not tested, and this is one
self-reported experiment (18 runs) on a different workload. It still turns the earlier trade-off
into a planning check: compare the distinct prefix working set with the pool's KV tokens before
expecting routing to help. The author's remedies all act on that ratio: an FP8 KV cache ("roughly
doubles capacity"), more replicas, or a less eager spill policy. In a pool-size sweep, the
cache-aware arm's hit rates rose sharply as pods were added, while random routing's barely moved.

## Within one request, beams share the prompt's cache

[[vLLM-GR Team - Announcing vLLM-GR]] applies prefix reuse inside a single request. A generative
recommender runs a beam search hundreds of paths wide from one user history, and vLLM-GR keeps one
copy of the prompt's KV state for all beams, which "avoids copying the viewer's history for each
candidate". After each stage, beam selection records each survivor's parent, and the next decode reads
KV by those parent indices; the second decode inherits the selected parents' suffix KV. This is prefix
caching's sharing pattern applied to one request's own fan-out rather than to repeated requests.
Reuse of an unchanged history prefix **across** requests, and a distributed KV cache, are on the
post's roadmap, not shipped. The post gives no memory figures for the shared layout.

## Cache compression became a hierarchy

[[Alpha Signal - How DeepSeek Made a Bigger Model Cheaper to Run]] reports DeepSeek V4.1-Flash
reducing global cache growth from roughly 48 KB/token in V3.2 to 3,514 bytes in V4-Flash and
**890 bytes/token** in V4.1-Flash. The reported stack combines reconstructed local state, compressed
sparse global retrieval, and FP4 cache storage rather than relying on one precision change.

These are secondary product figures with no disclosed hardware or throughput measurement. They show
which resource is being attacked, not how much end-to-end latency or cost was independently saved.

## Fitting weights does not fit the conversation

[[ByteByteGo - How to Run a Big Model on Cheap Hardware]] emphasizes that a quantized model can fit
while its KV cache still grows with sequence length and concurrent conversations. Shorter retrieved
context, cache quantization, CPU offload, and paged allocation trade capacity against latency and
quality; none follows directly from the raw weight-byte calculation.

## Every optimization family above is solving uncertainty that some workloads do not have

The families listed on this page share a hidden premise: the engine does not know what is coming.
Token eviction (H2O, StreamingLLM) guesses which tokens stop mattering, predictive skipping (SnapKV,
PyramidKV) infers it from early-layer signals, and paged allocation removes fragmentation without
knowing how long a sequence will grow. [[Modal - Hitting a Billion Tokens per Minute on One GPU]]
describes a workload where the premise is false. Because a SQL query planner generates the requests
rather than users, the engine sees the whole future request order before execution — so **eviction
becomes exact and prefetching deliberate** instead of heuristic.

The cache also moves upstream into planning. Quail's plan search is **KV-aware**: join ordering is
chosen with Pareto pruning over token count, attention pairs and **cached tokens**, so cache reuse is
an objective of query planning rather than a consequence of arrival order. On the write side the
workload removes work outright — **suffix KV is never written to cache**, because the workload is
prefill-only with zero decode and joins are never more than two-way — and attention for shared join
anchors uses a recursive combination-of-partials kernel. Modal also notes that because this workload
tolerates latency, a **multi-tier KV cache becomes practical**, a design the latency-sensitive
serving on the rest of this page cannot afford.

This complicates, rather than replaces, the prefix-stability section above. That section's rule is
that the *caller* decides whether a hit happens, by keeping the prompt prefix byte-identical. Quail
goes one step further — the caller also decides the **order** — which moves cache policy out of the
engine almost entirely. But the extension only holds for planner-generated traffic: **cross-query KV
reuse and radix indexing for prefix sharing remain future work** in Quail, and Modal reports it
**falling behind vLLM on an agent-trace benchmark**, which is exactly the traffic the byte-identical-
prefix advice was written for.

The performance figures carry the usual conditions. **Over a billion tokens processed per minute per
H100** and **more than 10x vLLM** describe **one multi-join query**; the cross-workload figure from
the same
release is **1.84x, geometrically averaged**. All of it is vendor-reported, on a workload Modal itself
calls unusually favourable — known structure, shared prefixes, no decode, structured outputs with an
**8-option output vocabulary**, and low latency sensitivity.

## Moving a session and fusing a message avoid different work

[[Ben Dickson - Cross-Model KV Cache Handoffs]] distinguishes two learned exceptions to
model-specific caches. NVIDIA's mapping translates accumulated session state to avoid
rebuilding the receiver's cache. C2C instead keeps **both initial prefills** and fuses a
specialist's representations to avoid intermediate text generation and reprocessing.

The reported Qwen3 **14B to 32B**, **32,768-token** transfer takes **278 ms** versus nearly
**7 seconds** for rebuilding, about **25x for that stage**, with model/task-dependent quality
loss. This is not exact same-model cache transport or whole-agent acceleration. C2C's roughly
**2.5x average latency** result has a different denominator, and its exploratory text-plus-fusion
result argues for complementary channels rather than universal replacement of text.

Both methods require internal state access and a calibrated or trained mapping. A latent
payload does not automatically carry provenance, permissions, or a readable handoff contract.

## Target and drafter have separate state budgets

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] reports roughly halving
the 32B model's KV cache by replacing selected attention layers with adapted recurrent layers.
This removes some token-growing state rather than quantizing every cache entry; recurrent
state, weights, and workspace remain.

[[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] shows how a drafter
can spend that capacity again. For 32,768 tokens, five layers, eight KV heads, dimension 128,
and BF16, `2 * 32768 * 5 * 8 * 128 * 2` is **671,088,640 bytes per request**, about
**0.67 GB**, or **86 GB at 128 requests**. These are allocation calculations, not throughput
measurements, and exclude target memory.

H-Spec instead borrows selected target KV state and rebuilds its block state each round.
"No context-growing private cache" is not "no auxiliary memory." The complete serving budget
must include both sides before predicting a concurrency or latency win.

## Who moves the cache, and when, matters on the same wire

[[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]] treats the cache as the
transferable artifact described above and shows that the protocol around a transfer matters even on an
unchanged RDMA path. In vLLM's push mode the decoder reserves destination blocks before prefill
finishes; the producer then writes each tensor-parallel rank's KV directly into those blocks, mapping
between block layouts that may differ on the two sides, and the consumer starts decoding only after it
has counted one completion notification from every producer rank that writes into it.

The reported high-load TTFT and per-token gains come from one first-party 1P1D configuration in which
prefix caching was disabled on the decoder so that every request moved its full cache. In production,
decode-local prefix reuse could let overlapping prompts skip the transfer, as the authors note when
justifying the setting. Cache **placement**, treated above as routing state, and cache **transport
timing** are separate levers: push commits the destination early, which narrows a router's later
choice of replica.

## Reuse truncates at the first divergence, and it only ever buys prefill

[[ByteByteGo - LLM Prompt Caching Versus Semantic Caching]] gives the provider-facing form of this
page's cache a precise mechanical description, and it sharpens the byte-identical-prefix rule recorded
above rather than repeating it.

The mechanism: a request is tokenized and prefilled, the **K/V states for the shared prefix are
stored**, and a later request carrying the identical prefix reuses those states and **prefills only the
new suffix**. Matching is **positional and exact** — wording, document order, request settings,
timestamps, and request IDs all participate — which is why stable content belongs before variable
content. That ordering rule is a consequence of positional matching, not a style preference.

Two refinements the vault did not have. First, **reuse is prefix-truncating rather than all-or-nothing**:
a changed prefix cannot reuse the portion *after* the change, while the unchanged earlier prefix may
still be reusable. The Codex tool-ordering failure recorded above is therefore worse the *earlier* the
instability sits, and an edit near the end of a long system prompt forfeits less than a rotating
timestamp near the start. Second, **output generation cost is unaffected**. Prompt caching reduces
input prefill only, so the ceiling on what it can save is the input share of a request — a
long-output request with a huge cached prefix still pays full price for every generated token.

The billing asymmetry follows from the same mechanism, and the article's numbers are **provider pricing
as described, not universal rules**: on Anthropic's standard tier a cache **read** is quoted at **one
tenth** of ordinary input pricing, while a **5-minute write costs 1.25x** ordinary input and a
**1-hour write costs 2x**. Writing to the cache is therefore *more* expensive than not using it, so a
prefix that is written and never read loses money on those ratios. The article's own illustration, not
a measurement: a prefix normally costing **$1** becomes **$1.25** to write plus **$0.10** to read,
**$1.35** instead of **$2** across two uses.

A practitioner dashboard shows what the write side of that asymmetry looks like in real spend. [[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]] reports "**6% of tokens were 55% of the dollars.** On Claude Opus 5.5, cache writes cost 25 times as much as cache reads." The dashboard tracks a "Cache hit ratio" (cache-read share of input) as an efficiency signal.

The 25x does not match the ratios above. A read at one tenth of input against a write at 1.25x or 2x gives 12.5 or 20 times. The README gives no prices or cache duration, so either Opus 5.5 is priced differently or the comparison is computed another way. It is also not stated outright that the 6% are cache writes. [[Perplexity - Collaboration Beats Routing]] independently quotes the same 25 times for Claude Opus 5.5 (see "Delegation waits are idle gaps" below), which points toward different Opus 5.5 pricing, but neither source states the prices, so the discrepancy stays open.

The figures come from "one engineer's laptop, estimated at public list prices". Even so, they are the first spend-share figure on this page that, read alongside the cache-write ratio, suggests most of one user's bill went to cache writes, though the README does not say so.

The hazard is the mirror image of the benefit. **The cache cannot discover that unchanged content has
become obsolete** — a stale system prompt is maximally cacheable, so the better the hit rate on it, the
longer and more cheaply a stale instruction is served. Supplying current content is the application's
job, not the cache's.

Everything about reusing a prior *answer* rather than prior computation — embedding similarity,
thresholds, metadata scoping, TTL and version invalidation — belongs to [[Semantic Caching]], which
covers it in depth. The distinction worth carrying here is that prompt caching cannot change what the
model says, only what it costs; the other mechanism can.

## In a hybrid model, only full-attention layers carry a per-token cache, so they set the concurrency ceiling

[[Sarah Chieng - How Cerebras Deploys Trillion-Parameter AI Models]] moves this page's question from HBM
to on-chip SRAM and answers it layer by layer. In its Kimi K3 illustration (an assumed 256k average
request size, 4-bit weights, and an 8-bit KV cache), only the 24 dense (full-attention) layers store keys
and values for every token in every active request. The count of 24 is the post's;
[[Linear Attention and Recurrent Memory]] records K3 as 23 four-layer macrocycles, each with one
full-attention layer, which would give 23. The 69 linear-attention layers keep "a small, fixed-size state
per request, regardless of context length", so the post concludes that "we only need to calculate KV
cache requirements for dense layers". In the memory-scaling formula above, the layers term then counts
only full-attention layers: in a hybrid model the attention mix is itself a cache-size lever, in addition
to the compression families above; in Kimi K3 the two combine, since its full-attention layers use
Multi-head Latent Attention (MLA; see [[Linear Attention and Recurrent Memory]]), and the post does not
say whether its cache arithmetic uses MLA's compressed latent.

Placement turns that mix into hardware. Each dense layer gets a wafer of its own, and the SRAM left
after that layer's weights is its cache budget. The post's reason for computing the ceiling per wafer
is that "Every request in flight needs its own KV cache on each dense-layer wafer": the remaining SRAM
is divided by the cache one 256k request takes up. This is the hardware side of the result recorded
from [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] above, where replacing
selected attention layers roughly halved a 32B model's cache. Here the layer mix also sets the wafer
count: by the post's packing rule, dense layers take a wafer each while linear-attention layers pack
two to a wafer. And it restates for on-chip SRAM the point from
[[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]] above that the
cache, not the weights, binds concurrency.

The post states that "Linear-attention layers do not require additional room for a KV cache". That holds
for keys and values, but as the Zancato section above notes for recurrent layers, fixed-size state
remains, and here it is held for every request in flight. The post's closing recipe does list request
state alongside weights, yet the illustration never sizes the linear layers' state or says whether it
fits in the SRAM their wafers have left. In
[[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]], compact recurrent-state allocation
in a hybrid model reclaimed ~76 GiB of HBM, so that state is a real budget item the illustration
leaves out.

This is a vendor explainer, and its limits are specific. The remaining-SRAM figure, the cache for one
256k request, and the resulting concurrency appear only as images in the capture, so the vault cannot
check the ceiling, and no measured concurrency is reported. The 256k average request is an assumption
of the illustration rather than an observed traffic mix, and the post is undated.

[[Ai2 - Introducing Olmicro]] gives the same layer-mix lever as a single memory figure. Olmicro
repeats four Gated DeltaNet layers and one full-attention layer, so "only one in five layers requires
a growing KV cache".
- **The estimate.** At **65,536** tokens, Ai2 *estimates* that Olmicro 2.7B needs **1.55 GiB** of
  context memory. That compares with **7.50 GiB** for an equivalent all-attention model, **4.50 GiB**
  for SmolLM3 3B and **7.00 GiB** for Llama 3.2 3B. A figure calls it "79% less"; the prose says
  "roughly a fifth".
- **Cache versus weights.** At that length the context memory is smaller than the model's weights.
  Ai2 argues that this leaves room for more parallel responses during RL on limited GPU memory.
- **Caveats.** These are first-party estimates, not measured serving footprints. Newer hybrid or
  sliding-window models (Qwen3.5, Gemma 4, Granite 4.0 H) score higher on aggregate long-context
  benchmarks at 32,768 tokens for similar or lower memory.

## Designed cross-layer sharing is not arbitrary cache reuse across repeated passes

[[ByteByteGo - How Apple Fits an LLM on Your iPhone]] describes a **5:3** depth split:
layers in the later block reuse keys and values from the final layer of the first block.
The reported **37.5% memory reduction is for the KV cache**, not total phone memory or
weight storage.

This qualifies rather than reverses the looped-transformer negative result above. A model
designed around shared state can exploit that contract; simply making distinct repeated
passes share entries can discard representations those passes need. Cross-layer sharing is
an architecture choice, not a generic cache-manager switch. The Apple account is secondary
and does not provide a controlled quality/latency comparison, so its capacity saving should
not become a speedup or a claim that arbitrary layer sharing is safe.

## Fewer cache-bearing layers, fewer cached heads, and a local cache budget

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] adds a second hybrid family to the Cerebras
analysis above. In NVIDIA's Nemotron design, Mamba layers keep a fixed-size state whose per-token
update cost does not grow, and "The remaining attention layers maintain KV caches." In the article's
Lightning configuration, those attention layers use grouped-query attention with **32** query heads
and **2** key-value heads, so the design stacks two of this page's levers: fewer cache-bearing
layers and fewer cached heads per layer. The article gives no Mamba-to-attention ratio, so the cache
cannot be sized from it, and the recurrent state that this page elsewhere treats as competing with
the cache for memory is not sized either.

[[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]] describes the same budgeting
from the local operator's side. A 128K-token context on a big model "can cost several gigabytes by
itself"; the remedies offered are a shorter context or an 8-bit cache, which llama.cpp and Ollama
both support. The author's Qwen3.8-27B example, citing Morph, has full attention in only a quarter
of its layers, which agrees with the 3:1 layout recorded in
[[Linear Attention and Recurrent Memory]]. The Odysseus workspace the article recommends halves the
context window until a model fits on a single GPU or CPU, and the author warns users to check what
context they actually got: the usable context of a local setup can be a runtime decision rather than
a model property.

## Sparse selection reads less of the cache without storing less

[[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
describes the seventh family above. Latent sparse attention (LSA) groups the cached keys into
clusters, stores one centroid per cluster, and has each query compare itself with the centroids.
Attention then runs exactly over the original keys of the most promising clusters, plus a
recent-token window and a few initial tokens. The motivation is selection cost, not memory. In a
10-million-token experiment with GLM-5.3-Flash, which uses a variant of DeepSeek Sparse Attention,
choosing the relevant tokens took **98%** of an attention layer's prefill time because the indexer
still scored every earlier key. Distilled LSA made one GLM layer's prefill **22.7x** faster and its
decode **4.6x** faster on one H200. End to end on eight H200s, time to first token improved **2.2x**
and time per output token **2.1x**.

Because the attention step retrieves the original keys, the method keeps the full cache and adds
centroids on top of it; the capture gives no memory figure. It therefore addresses compute over a
long cache, not the cache's size. The DeepSeek V4.1-Flash hierarchy in "Cache compression became a
hierarchy" above pairs sparse retrieval with compressed and FP4 storage; whether LSA combines with
cache compression is not reported.

The same capture describes Qwen-3.8-27B as a model "which uses full attention". That conflicts with
the quarter-full-attention layout in the paragraph above and in
[[Linear Attention and Recurrent Memory]], which records the contradiction; both claims are kept.

## A prefix can be well ordered and still go cold

The prefix rules on this page are about where content sits. [[Ashish Subedi - Why Antigravity Eats Weekly Quota Fast]]
adds when. Google's implicit caching on Gemini 4 is automatic and best-effort, with a **90% discount**
and no published time-to-live. Measuring Antigravity's per-turn token counts, the author found hits
after idle gaps of 4 min 30 s and 4 min 45 s (**14,764** cached) and misses at 5 min 00 s and 8 min
00 s. A hit resets the timer, so a single keep-alive ping (an ordinary user turn) at **+4 minutes**
turned an 8-minute miss (**16,921** uncached) into a hit (**2,144** uncached, **14,880** cached).

Pinging costs tokens, so it needs a cap. The author's break-even is **3 pings** at a 16.8k context and
**7 pings** at 150k. The **"~8.9x ROI"** and the **88%** upper saving come from a modeled 150,000-token
session, not a measurement; the measured window saved **29-36%**. Each figure is a single small run
by one author, and Google says nothing about its TTL, which "can shift under load".

## Delegation waits are idle gaps, and a replay keeps the lead warm

Multi-model delegation creates the idle gap described above by design: the lead waits while a partner works. [[Perplexity - Collaboration Beats Routing]] measured the cost. For Claude Opus 5.5, "writing those tokens cost 25 times as much as reading them from the cache", so a lead whose cache expired rewrites its whole context at full price on resume. The harness "periodically replays the lead's last request while the partner works". On 40 WANDR tasks, the replays cost **$0.12** per task and cut cache-miss cost from **$1.61** to **$0.18**. Total cost per task fell **36%** with "no measurable change in score". The technique "depends on provider support". The GPT-6.1 Sol provider rejected the replays, and Gemini 4 Neon "did not retain its cache across the wait". This is a second keep-alive measurement beside the Antigravity one, again from a single source, and it shows the tactic is provider-specific.

## A drop from 95% to 90% hit rate doubles uncached prefill, and an L3-only cache removes the routing constraint

[[Eric Zhang - Inference Routing]] puts a number on cache location as routing state. In agentic
serving, "the vast majority (95%-99%) of tokens in requests on average are *cached input*", so "If
your token-level cache hit rate drops from 95% to 90% at the same input-token rate, you've just
*doubled the number of uncached input tokens*." He also describes the opposite design. DeepSeek's
production engine, DeepInfer, "is known to solely keep KV cache in 3FS", DeepSeek's in-house
distributed file system. That makes DeepSeek "L3-only" and lets it "skip cache-aware routing,
improving load balancing and queue times on prefill". A vLLM blog he relays also skips host DRAM and
reports "cache hit rates from 93% to 96%, roughly halving the amount of FLOPs required for prefill
compute". On isolation, LMCache encrypts L3 KV with a key derived from the cache salt but
acknowledges "this does not provide cross-tenant isolation". A `cache_salt` mixed into the first
block's hash scopes prefix reuse to a tenant or trust group: "Where the state lives, how long it
lasts, and who can reuse it are separate properties." These are the author's essay claims and
relayed figures, not his own measurements.

The DeepInfer claim sits uneasily with an earlier source. Zhang's description concerns DeepSeek's
production engine ("is known to"), while [[Mehul Gupta - What is DeepSeek DeepInfer]] reports that
the README lists a KV cache system among the pieces missing from the released DeepInfer repository.
An unreleased cache layer was one possible explanation. [[DeepSeek - Fire-Flyer File System 3FS]]
now documents a public storage client on `vnext` that talks directly to the chunk API. The README
confirms production KV storage on 3FS. It neither names the serving engine nor says 3FS is the
only tier, so it leaves the status of DeepInfer's own cache management open.

[[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]] makes the same arithmetic point at the top of the range: "Raising KV cache hit rate from 95% to 96% sounds minor, but it removes 20% of the input tokens you still have to prefill." From this he concludes that whoever decides "how much SSD to provision, how to route conversations and which KV blocks to evict" has as much influence on inference economics as whoever writes the attention kernel. He expects inference engineers to move "out of the kernel and into storage, networking and distributed systems". It is an essay claim with no measurement.

## Why resident weights do not settle the context budget

[[Alpha Signal - How Looped Transformers Are Reshaping Local AI]]

Dory's optional last-pass-only mode qualifies the per-pass cache rule. Keeping just the final state
bounds cache growth with loop count, but the reported accuracy penalty means this is a model-specific
approximation rather than evidence that earlier passes contain identical keys and values.

[[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]

Loyal's estimated 0.15 GiB of recurrent state stays small while the attention cache grows from 0.5 GiB
at 8,192 tokens to 16 GiB at 262,144. The latter alone is nearly three times the 5.74 GiB resident
weights, even with 48 layers using linear attention.

[[Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents]]

Meta's 21.8–22.1 GiB estimate for a million tokens combines four-bit KV state with the weights. It
cannot be used as a cache-only size, and the additional 2.5–3.5 GiB of runtime buffers explains why
subtracting that subtotal from 24 GiB overstates usable headroom.

## Which part of the cache budget changed?

**Bytes per token.** [[Alpha Signal - AtomicChat Atomic Engine Local Inference]] describes low-bit cache formats in a local runtime. [[Alpha Signal - Hashgrid KVBits Long-Context Streams]] reports a learned
2 KB code shared across layers, with some tokens retained in bf16. For Qwen3-4B, the codec itself
adds 453.8 MB. The reported memory break-even is around 3,100 cached tokens.

**Bytes per session.** [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] reports 0.85 GB for the cache and 6.3 GB total RAM at 131,072 tokens.
Substituting the 4.80 GB weight file for the whole process would leave out both cache and other
runtime allocations.

**Time until reuse.** [[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]] releases logical capacity after a predicted inter-turn gap. Expiry does
not itself evict physical blocks. [[DeepSeek - Fire-Flyer File System 3FS]] reports a different arrangement: a dedicated shared storage
tier with observed TTL lower bounds of 2.7 days for API traffic and 7.7 days for chatbot traffic.
Those bounds describe retained state, not the length of a reservation on a GPU.

## Open questions

- Which KV-compression methods preserve retrieval accuracy best under 100K+ context lengths?
- Can aggressive KV quantization become a standard serving-kernel feature, or will implementation complexity keep it research-stage?
- How should agent systems decide when to summarize, evict, quantize, or route around expensive long-context state?
- If cache-sharing architectures spend the decode compute headroom that speculation also needs, how should a serving stack choose between them per workload rather than per model?
- What share of real serving traffic has a knowable future request order, and how much of this page's research is therefore solving an uncertainty that a growing class of workloads does not have?
- Can a *partial* plan — an agent's declared tool sequence, a batch job's manifest, a fixed evaluation suite — buy a proportional share of exact eviction, or does the benefit require the complete order?
- The caching source supplies **no measured hit rates, latency reductions, or token savings** — only provider pricing ratios and invented examples. What reuse rate does a prefix actually need before a 1.25x write surcharge pays for itself on real agent traffic? [[Semantic Caching]] now records one agent workload: Cloudflare's code quality reviewer wrote about 72k tokens to the cache and read back 1.08m per review, and before Cloudflare's cost work, cache writes were 43% of its AI review spend.
- Prefix-truncating reuse implies a cost for every edit position in a prompt, but the vault has no way to price one. Is there a usable model of "expected cached tokens lost per edit" that a context-assembly layer could optimize against?
- Does exact-prefix matching behave identically across providers? The source presents a general model and notes that implementation details vary, so the vault's prompt-ordering advice rests on an unverified assumption of common semantics. [[Semantic Caching]] records one provider-specific condition, Anthropic's cache breakpoints.
- Can a layer pipeline stay full at long context? The Cerebras post sizes concurrency per dense-layer wafer, puts requests in flight at roughly stages times micro-batch, and says production uses "much finer-grained stages, and many more of them"; with its figures shown only as images, the vault cannot tell whether cache space or pipeline depth binds first.
- How much does a hybrid's recurrent state cost per request relative to its remaining attention
  cache? The Nemotron account gives grouped-query head counts but neither a layer ratio nor a state
  size.
- How much memory do latent sparse attention's centroids add per cached token at 10 million tokens,
  and does the cluster search still find the right keys when the cache is quantized? The capture
  reports speed and accuracy but no memory or precision figures.
- An idle expiry turns human pauses into full-price prefills. What share of an interactive agent's
  cache misses come from TTL expiry rather than prefix edits, and should a harness pay keep-alive
  pings or accept the miss? The vault has one author's measurement on one provider. [[Perplexity - Collaboration Beats Routing]] has since added a second, from a delegation harness, and found the tactic provider-specific.
- How large is the distinct prefix working set of real chat or agent traffic, relative to a serving
  pool's KV capacity? The vault's one measurement of that ratio (about 101%) is a synthetic benchmark
  workload in an independent reproduction.

## Related pages

- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
- [[Apple]]
- [[ByteByteGo - LLM Prompt Caching Versus Semantic Caching]]
- [[Semantic Caching]]
- [[ByteByteGo]]
- [[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Ben Dickson - Cross-Model KV Cache Handoffs]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]
- [[ByteByteGo - How to Make LLMs 3X Faster]]
- [[Prateek Singh - KV Cache and TurboQuant]]
- [[Siddhant Rai - TurboQuant - Online Vector Quantization]]
- [[Nithin - What Actually Happens During LLM Inference]]
- [[Changyi Yang - Why MLA and MTP Fight Each Other]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[LLM Inference]]
- [[Small Language Models]]
- [[ByteByteGo - Large Language Models vs Small Language Models]]
- [[Transformer Architecture]]
- [[Model Quantization and Efficiency]]
- [[On-Device Reasoning]]
- [[Context Engineering]]
- [[Reasoning Compression]]
- [[Mixture of Experts]]
- [[GPU Execution Model]]
- [[Speculative Decoding]]
- [[Mayank Pratap Singh - Speculative Decoding in vLLM]]
- [[AI Knowledge Base Overview]]
- [[Wafer - AI Performance Engineering Resources]]
- [[Prefill-Decode Disaggregation]]
- [[Serving Benchmarks and Goodput]]
- [[ByteByteGo - How ChatGPT Optimizes its Agent Loop]]
- [[Agentic Loop]]
- [[Inference Efficiency Frontier]]
- [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
- [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
- [[Recursive Architectures]]
- [[Sebastian Raschka]]
- [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
- [[Linear Attention and Recurrent Memory]]
- [[SemiAnalysis]]
- [[Rahul Ranganathan - Inference Gateway on GKE]]
- [[Mofi Rahman - Quantizing LLMs on GKE]]
- [[Google Cloud]]
- [[Modal - Hitting a Billion Tokens per Minute on One GPU]]
- [[Sarah Chieng - How Cerebras Deploys Trillion-Parameter AI Models]]
- [[Cerebras]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
- [[Sparse Attention]]
- [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]]
- [[Ashish Subedi - Why Antigravity Eats Weekly Quota Fast]]
- [[Kubernetes]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[vLLM-GR Team - Announcing vLLM-GR]]
- [[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]]
- [[intelligentLearn]]
- [[Ai2 - Introducing Olmicro]]
- [[Ai2]]
- [[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]]
- [[Perplexity - Collaboration Beats Routing]]
- [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
- [[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]]
- [[Alpha Signal - Hashgrid KVBits Long-Context Streams]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[DeepSeek - Fire-Flyer File System 3FS]]
