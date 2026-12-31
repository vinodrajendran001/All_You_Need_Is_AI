---
type: concept
created: 2026-08-24
updated: 2026-12-31
tags: [concept, inference, serving, llm-systems]
source_ids:
  - src-2026-08-24-bytebytego-ollama-vllm-sglang
  - src-2026-08-20-radixark-miles-v0-1
  - src-2026-06-26-nithin-llm-inference
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-08-25-jacob-peake-ai-chip-architectures
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-08-26-bytebytego-how-to-make-llms-3x-faster
  - src-2026-07-17-netflix-in-house-llm-serving
  - src-2026-08-31-bytebytego-chatbot-request-lifecycle
  - src-2026-09-07-semianalysis-tpu-inferencex
  - src-2026-09-08-cohere-megakernel-serving
  - src-2026-09-13-ranganathan-gke-inference-gateway
  - src-2026-09-10-lenz-epd-multimodal-serving
  - src-2026-09-24-modal-quail-billion-tokens-per-minute
  - src-2026-10-08-bytebytego-netflix-genrec
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-11-samarin-speculative-decoding
  - src-2026-10-14-vllm-nixl-push-connector
  - src-2026-10-20-gupta-deepseek-deepinfer
  - src-2026-10-21-ant-vllm-humming
  - src-2026-10-29-decagon-autoresearch-inference
  - src-2026-11-04-raja-model-gpu-fit
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-12-nathan-barry-detllm-integer-inference
  - src-2026-11-15-anshuman-mishra-baseten-2000tps
  - src-2026-11-03-william-morgan-kinference-launch
  - src-2026-10-31-william-morgan-kinference-benchmarks
  - src-2026-11-25-vinod-kv-cache-aware-routing-reproduction
  - src-2026-11-24-vllm-gr-announcement
  - src-2026-11-14-intelligentlearn-inference-systems-part-2
  - src-2026-12-06-eric-zhang-inference-routing
  - src-2026-12-07-oguz-yarimtepe-llm-inference-stack-laptop
  - src-2026-12-07-zhixin-huo-vllm-sleep-whole-gpu
  - src-2026-12-12-wenyao-gao-inference-advantage-half-life
  - src-2026-12-28-vllm-router-agent-aware-scheduling
status: active
---

# Inference Serving Engines

## Definition

Inference serving engines load model weights, manage request scheduling and memory, execute
prefill and, when needed, decode, and expose models to local applications or concurrent services.

## Workload-oriented selection

[[ByteByteGo - Ollama vs vLLM vs SGLang]] supplies a useful first-pass taxonomy:

- **Ollama** prioritizes easy local installation, model packaging, and developer workflows.
- **vLLM** prioritizes high-throughput GPU serving through paged KV memory and continuous batching.
- **SGLang** prioritizes structured generation and shared-prefix reuse for branching or multi-turn workloads.

These categories overlap and evolve. Selection should be benchmarked on the actual model, hardware, prompt-length distribution, output length, concurrency, latency objective, and deployment constraints.

[[RadixArk - Miles v0.1 Production-Level Post-Training]] shows why an engine also matters during post-training. Session-aware routing and RadixAttention reuse prefixes across multi-turn rollouts, while asynchronous rollout workers must receive updated weights without losing trajectory provenance.

## Decision principle

Developer convenience, single-request latency, throughput, structured execution, distributed operation, and training integration are different objectives. No engine is "fastest" independently of workload and measurement boundary.

## Engines dispatch on arithmetic intensity, not just on features

[[Changyi Yang - Why MLA and MTP Fight Each Other]] exposes a layer beneath the usual engine comparison. sglang's attention backend chooses between two **algebraically identical** MLA bracketings — expand the latent into K/V for a dense GEMM, or score directly against the wide latent — because their FLOP/byte profiles differ, with a crossover near 171 query tokens. Its DSA backend threshold defaults to exactly `index_topk = 2048`: below that, top-k selects everything and sparsity buys nothing, so the dense kernel wins.

Two implications for engine selection. First, an engine's real differentiator is often **how well its dispatch tracks the workload's position on the roofline** (see [[Arithmetic Intensity and the Roofline Model]]), which no feature checklist captures. Second, engine features interact rather than stack: speculative decoding and continuous batching both spend the compute a memory-bound decode leaves idle, so enabling both on an already high-intensity attention architecture can cost latency. That is a stronger form of this page's decision principle — configuration must be measured per workload, not per engine.

[[Jacob Peake - AI Chip Architectures]] extends the same point to hardware targets. Serving on SRAM-only accelerators ([[Cerebras]], [[Groq]]) inverts the usual assumptions: batching matters far less, KV cache competes directly with weights for the same scarce memory, and compiler constraints — static graphs, no dynamic shapes, no data-dependent control flow on the Cerebras stack — restrict which serving strategies are expressible at all. Batching does not vanish there: [[AI Accelerator Architecture]] records Cerebras filling its wafer pipeline with micro-batches whose size trades per-request speed against throughput.

## The mechanisms underneath the engine names

[[Wafer - AI Performance Engineering Resources]] supplies the primary papers for the techniques this page has so far described mainly by engine name:

- **Continuous batching** — Orca, which introduced iteration-level scheduling so finished sequences leave the batch and new ones join without waiting for the slowest member.
- **Paged KV memory** — PagedAttention/vLLM, which applies virtual-memory paging to the [[KV Cache]] and removes the fragmentation that forced conservative batch sizes.
- **Chunked prefill** — Sarathi-Serve, which slices long prefills so they interleave with decode instead of stalling it.
- **Prefix reuse** — SGLang/RadixAttention, which shares cached prefixes across requests that begin the same way — the dominant win for agent and chat workloads with repeated system prompts.
- **Splitting the phases entirely** — [[Prefill-Decode Disaggregation]], the architectural alternative to interleaving them on one pool.

Knowing which mechanism an engine implements is more durable knowledge than knowing which engine is currently fastest: benchmark leadership rotates, the mechanisms do not. Whether a given engine's advantage is real is a question for [[Serving Benchmarks and Goodput]], which supplies the evidence standard a serving comparison has to meet.

## What each mechanism costs, and where its evidence stops

[[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]] reads the
same primary papers for their costs and limits:
- **Continuous batching** changes waiting and slot use, but "does not reduce the per-token operator
  work". Orca is its only source, and the series places Orca outside the corpus it read in depth.
- **Paged KV** saves memory and pays in kernel time. The PagedAttention paper measures its own
  attention kernel as **20 to 26%** slower than FasterTransformer's. It says that for static-shape
  or compute-bound workloads the indirection "may rather degrade the performance". The series says
  paging *bounds* allocation waste rather than eliminating fragmentation, a narrower claim than the
  "removes the fragmentation" wording above.
- **Chunked prefill** (Sarathi-Serve) adds its own overhead and a chunk-size knob. It stops helping
  once total prefill volume exceeds what one replica can absorb.

The prefix-reuse evidence is narrower in scope than engine comparisons usually imply. SGLang's
**96%** of the optimal hit rate comes from longest-shared-prefix-first ordering inside one engine's
waiting queue. Its **74.1%** production hit rate on Chatbot Arena was obtained with one worker per
model. Routing requests that share a prefix to the same replica is the author's labelled
extrapolation. That is the cross-replica question the routing sections below take up, where cache
affinity and load can disagree.

## Speculation is a runtime control surface, not a deploy-time flag

[[ByteByteGo - How to Make LLMs 3X Faster]] documents how vLLM actually operates speculative
decoding, and it is more dynamic than an on/off setting. The engine exposes a flag that disables
speculation above a configurable batch size, and supports **dynamic adjustment in which draft length
shrinks as concurrency rises and reaches zero under heavy load**.

This is worth recording as an engine capability rather than a speculative-decoding detail, because it
shows the class of control a serving engine is expected to provide: continuously re-deciding how much
spare capacity exists and re-shaping the workload to match, per step, without operator intervention.
The source frames it as routine operational tuning.

Batch size is a cheap resource-pressure signal, not a measurement of request-specific agreement.
The earlier account covered concurrency-only tuning. The October 16 addition,
[[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]], describes DSpark
combining predicted conditional acceptance with profiled engine step rates to allocate draft
lengths across a batch. This supersedes the vault's blanket claim that no described system
models draftability; it does not establish that every engine or version offers that controller.

## Running an engine in-house is mostly not about the engine

[[Netflix - In-House LLM Serving]] describes a production platform built on vLLM and Triton, exposing
both OpenAI-compatible and gRPC interfaces. What makes it useful here is how little of the reported
work concerns engine selection, which is what this page otherwise spends its attention on.

The load-bearing problems were:

- **Version-pinned deployments and explicit compatibility boundaries**, so a model or API change
  cannot silently break clients. Once an engine serves many internal teams, the model is a versioned
  dependency and needs the release discipline of one.
- **An FSx-backed model cache**, removing repeated model-download cost at worker startup. Cold-start
  weight transfer is a real operational cost that benchmark comparisons of engines never surface.
- **A unified metrics proxy** built because Triton's bridge surfaced only **9 of more than 40 vLLM
  metrics**, omitting token throughput, KV-cache utilization, and prefix-cache hits. The proxy combines
  Triton HTTP metrics with vLLM's on-disk metrics at one endpoint so existing dashboards keep working.
- **Batched C++ constrained decoding** for structured output, treating schema conformance as a
  serving-layer capability rather than something to retry in application code.

The pattern worth carrying is that the engine-selection question this page answers is the *first*
decision and not the expensive one. Artifact management, schema evolution, and observability dominate
the ongoing cost, and none of them appear in a throughput comparison.

## The same engine can serve a model without a decode loop

[[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]] describes GenRec on vLLM with
**prefill-only catalog scoring**. A task head consumes the LLM's contextual representation;
recommendations are not generated token by token. Smaller or distilled models, shorter verbalized
contexts, and reusable prefixes address the remaining serving cost.

This is a different workload from the older Netflix platform's constrained text decoding.
Their common use of vLLM does not establish identical deployment components or configurations.
Engine comparisons should report the output interface and candidate-set size along with input
length, concurrency, hardware, quality, and latency; a text-generation throughput benchmark
cannot stand in for a ranking-service benchmark.

## An engine can own the whole search instead of one decode step

[[vLLM-GR Team - Announcing vLLM-GR]] takes the opposite path from GenRec above. Generative recommendation
keeps a decode loop but makes it short and wide: in the post's example, OneRec-1.7B produces **128
candidate semantic IDs** of a few tokens each. vLLM-GR moves the whole beam search into the engine.
EngineCore owns each beam session from admission to completion, beam selection runs on the
accelerator, the host prepares the next stage while the device runs the current one, and a catalog
constraint can reject prefixes that match no item. The client submits one request through a Python
interface, OpenAI-compatible HTTP or gRPC, and receives candidates and scores.

That is a third output interface, beside text generation and prefill-only scoring, which reinforces the
reporting rule above. Its benchmarks state beam width, candidate-pool size, batch size, input length
and hardware, but report only P99 latency, with no throughput or recommendation quality. The
comparisons are first-party, and their protocols differ by platform; see
[[Serving Benchmarks and Goodput]].

## What the engine is actually doing

[[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]] gives the serving layer's
contribution in numbers: **continuous batching is worth up to 23× throughput** over naive fixed batching, and
**paged KV-cache blocks cut memory waste from 60–80% to under 4%**, yielding **2–4× throughput**. These are
the two mechanisms that separate a production engine from a loop calling `model.generate()`.

The consequential side effect is that **the engine's scheduling decisions reach the output**. Because numerics
depend on batch composition, **1,000 identical prompts at temperature 0 produced roughly 80 distinct
completions**. Determinism is not a sampling setting; it is a property of how the engine batched the request
that day. Anyone using an engine as a reproducible evaluation substrate is measuring the engine too — see
[[Multi-Turn Evaluation]] and [[Agentic Testing]].

## A second accelerator vendor means rebuilding the serving stack three times

[[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]] documents vLLM's TPU backend reaching its **third** architecture:
PyTorch/XLA lazy tensor → the `tpu-inference` backend using JAX with TorchAX → **TorchTPU**, a native
PyTorch `PrivateUse1` device. **XLA remains the compiler** — not Inductor or Triton — and existing Pallas
kernels carry over. It was in private beta at time of writing with open-sourcing expected around
mid-October at the PyTorch Conference, so its portability claims are unverified.

**The TPU serving roadmap is mostly catching up to GPU serving practice**: speculative decoding and MTP,
prefill-decode disaggregation via **TPU-Sync** (formerly TPU-raiden, zero-copy through native PJRTBuffer
descriptors), KV cache offloading to DRAM, Mooncake Store P2P pooling, and AgentX. The engine features
that are table stakes on GPUs are roadmap items here.

The wider point for this page is that engine portability is shallower than the API surface suggests. The
optimisation catalogue needed to serve **one model** (Qwen3.5 397B in FP8) runs to dozens of kernel-level
changes, and that work has to be re-done per model family. See
[[Accelerator Software Externalization]].

## A megakernel decode path inside a real serving system, with real limits

[[Cohere - North Mini Code Megakernel Serving Engine]] reports what the authors claim is the **first fully fledged serving system built
around a decode megakernel** — prior work being either compilers that auto-generate megakernels or
batch-size-1 research demonstrations.

**Integration is a two-thread design**: a Python control-plane thread and a native C++ decode thread that
take turns via park/resume.

**Measured against vLLM on North Mini Code** (30B total, 3.3B active): **292 tok/s at batch 1, 62% of
speed-of-light, against vLLM's 185 tok/s (39%)** — a **1.58x speedup**. Batch-8 full-server runs report
**1.25x–1.41x average decode-throughput gains** (AIME 2025 1.41x, LiveCodeBench v6 1.28x, GPQA 1.25x,
MMLU-Pro CS 1.33x, SciCode 1.37x). Generated token counts differ, so these ratios are not matched-work
completion-time gains. Separate decode-scaling tests extend to **256K context**; SciCode accuracy is
**38.9% ± 1.6%** against vLLM's **38.2%** over 7 runs.

**The decode component sits inside a continuous-batching server**, with paged attention and ragged
sequence lengths. Prefill runs ordinary PyTorch kernels and pauses decoding. The limitations are
**no mixed prefill/decode execution**, a **maximum batch size of 8** (a configuration rather than
architectural limit, but undemonstrated above it), and a megakernel that accelerates **decode only**.
The batch-1 and batch-8 results describe different operating points; neither establishes performance
across arbitrary production loads.

## Routing is a joint decision over queue, cache, adapter, and priority

[[Rahul Ranganathan - Inference Gateway on GKE]] moves model-aware scheduling one layer above the
engine. The GKE endpoint picker considers KV-cache utilization, queue length, and active LoRA
adapters, with backend cost metrics optionally returned through **ORCA** headers. `InferenceModel`
also carries **Critical, Standard, or Sheddable** priority so overload policy is explicit rather
than an accidental consequence of queue order.

The point is not "always route to the cached replica." Cache affinity and load can disagree: a
continuation may avoid prefill on one endpoint while waiting behind a long queue there. Model
routing, adapter locality, request shedding, and cache locality are therefore one scheduling
problem.

No performance figure is supplied. The Gateway API Inference Extension was experimental/alpha and
GKE Inference Gateway was Preview/Pre-GA, so claims of improved TTFT, throughput, utilization, and
cost remain promotional until measured on a stated workload.

[[Eric Zhang - Inference Routing]] gives the load-balancing baseline under the cache term. Sending
1000 requests to 20 engines at random gives "a range of [37, 64] concurrency", against "[48, 51]"
for power-of-two choices. Plain least-load can cause "herd behavior". Cache-aware routers then need
an overload threshold ("sticky until saturated", from llm-d), a policy for unmatched prefixes, and a
way to add workers without flooding them with uncached prefill. Across regions, GMSR (EC '25) routes
each request to minimize 1/μ′(N) of a pool's processing-rate function, and Google's DLB ('26) adds a
round-trip term, cost = 1/μ′ⱼ(Nⱼ) + 2τᵢⱼ. Zhang reads [[OpenRouter]]'s provider routing, which folds
errors into a weighted "cost" and sends the rest of the traffic by "exponential falloff", as
"GMSR-like". A relayed conference anecdote says OpenAI's feedback loop "would thrash requests
between regions if not tuned well, which broke KV cache hit rate". The concurrency ranges are the
author's illustration. The optimality result assumes each pool's μ(N) is known, and the post gives
no evidence of how well production routers estimate it.

## A second Kubernetes routing layer widens the decision into policy

[[William Morgan - Kinference Inference Control Plane for Kubernetes]] is Buoyant's vendor launch of
Kinference, an Apache v2 "inference control plane" that sits in front of vLLM and accepts OpenAI- or
Anthropic-compatible traffic. Its balancer weighs GPU queue sizes, historical performance and "the
contents of the KV cache on the GPU", the same inputs as the GKE endpoint picker above.

What it adds is scope. Declarative **inference policies** route or reject requests by tenant, requested
model or model class, GPU pool state and "semantic classification of the prompts". They are meant to
cover batch work only when GPUs are idle, overflow to a third-party provider, and keeping "prompts with
PII" in-house. Policies are versioned in git, linted and rolled back like other configuration.

There is a tension in the framing. The post says such policies "did not seem to exist anywhere in the
Kubernetes inference ecosystem". The GKE source above already describes Critical, Standard and Sheddable
priority on Kubernetes resources. The broader policy surface may be new; the idea is not. The post
documents no policy language, evaluation order or conflict rule, and its only performance evidence is
Buoyant's own benchmark, [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]].

## Inside one endpoint picker: tokenization, a wait model, and a fail-closed hook

[[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]] documents what Kinference's `Pick` call does, from an independent
deployment of the alpha release. For each request the gateway calls Pick over gRPC. Pick tokenizes
the prompt through vLLM's render endpoint, hashes it into blocks, and matches them against a radix tree
built from each worker's KV events, which carry sequence numbers and can be replayed after a gap. It
scrapes load once a second and picks the worker with the lowest predicted wait: a base cost, queued
prefill, a prefill term on uncached tokens, and decode contention. Two details explain why it holds up
under bursts. A prefix is credited to a worker as soon as a request is dispatched, before its KV events
arrive, so a burst for a new prefix does not scatter. A replication override can deliberately warm a
second worker for a hot prefix.

The reproduction also shows how far this layer depends on engine flags. With vLLM 0.31 the render
endpoints are mounted only with `--enable-scale-out`; without it, render returned 404 and picks fell
back to load-only routing until the author traced the cause. Per-request `cached_tokens` stayed null
until `--enable-prompt-tokens-details` was set, and that counter was the author's check on cache hits
independent of the router's own claims. The hook was configured with `failureMode: Closed`, so a
router outage fails requests instead of silently falling back to random routing.

The wait model's default coefficients predicted about 33 s for a 16k prefill against 8.2 s measured,
about 4× off, yet routing still worked because only the ranking between workers matters. The measured
cost was about **+29 ms** of TTFT with the real model in a one-pod-per-pool setup where routing could
not help, against a mean Pick time of **103 ms**. The author says tokenization partly overlaps work vLLM
would do anyway, which is asserted rather than measured. Kinference ran as a single alpha replica, so
with fail-closed it is also a component whose outage stops traffic.

A GPU-free lab, [[Oğuz Yarımtepe - Running an LLM Inference Stack on My Laptop]], configures the
opposite failure mode. Its `InferencePool` is `FailOpen`, so "If the EPP goes down, Envoy still sends
traffic to a pool pod, just without the smart routing", whereas
[[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]] sets `failureMode: Closed`. Fail-open trades
cache locality and load awareness for availability, and neither source measures the trade. With
`prefix-cache-affinity-filter` and `token-load-scorer` plugins, **10** shared-prefix requests split
**10 / 0** across two simulated pods and **10** unrelated prompts split **5 / 5**. That shows
affinity working, not measurable prefill saved. Observability notes: Envoy's `x-request-id`
reappears as vLLM's `cmpl-…` ID, and "Log order isn't event order" because Envoy and vLLM log after
the response. Versions are pinned to llm-d **v1.0** and KServe **v0.21.0**.

## Connector modes change the router's job

[[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]] adds `NixlPushConnector`
beside vLLM's default pull-mode `NixlConnector`. The engine-level difference is where transfer setup
runs: the post says pull posts NIXL descriptors synchronously inside the decode worker's engine loop,
whereas push moves descriptor preparation and submission to a background thread on the prefill worker.
The surrounding proxy changes too. In push mode it must hand the decode node the prefill instance's
NIXL coordinates up front so registration can overlap prefill, and both servers must run the same
connector; the troubleshooting notes report a server crash after the first request when they do not.

This is the routing point above approached from the engine side. Pull keeps decode selection open
until after prefill, which a load-aware router can exploit; push spends that freedom to overlap setup.
The measured gains — up to 3x TTFT and 30% per-token latency at the high-load, long-input end of one
Qwen3-32B 1P1D sweep — are first-party and configuration-bound, and an open pull request to move pull's
setup off the engine loop suggests part of the gap is an implementation detail that may narrow. Choose
the connector against the deployment's routing policy, not only its headline latency.

## Dynamo encode-prefill-decode placement

[[Tanya Lenz - EPD Disaggregation for Multimodal Model Serving]] uses NVIDIA Dynamo and NIXL to place
vision encoders beside or apart from prefill/decode workers. The useful topology depends on image
load, model size, precision, output length, network, and latency SLO; it is not one default engine mode.

## When a planner generates the requests, the engine schedules instead of guessing

[[Modal - Hitting a Billion Tokens per Minute on One GPU]] describes Quail, built by Modal with
Carnegie Mellon's Full Stack Data Lab, and it pushes this page's decision principle further than any
other source here. The workload is **AI-SQL** — not NL2SQL: the system builds prompts from database
rows and returns a relation. The consequence is structural rather than numerical. **Requests are
generated by the query planner, not by users**, so the engine can see the entire future workload
before executing any of it. Eviction becomes exact rather than heuristic, and prefetch becomes
deliberate rather than speculative.

The planner and the engine are co-optimized: predicate pushdown, selectivity-based filter ordering,
dynamic-programming join ordering, **KV-aware plan search**, and Pareto pruning over token count,
attention pairs and cached tokens, costed by a roofline speed-of-light model.
Join order is therefore chosen partly for cache reuse, which makes [[KV Cache]] behaviour an input to
planning instead of an outcome of scheduling.

Read against this page's mechanisms section, Quail's feature list is a negative image. Because a
Boolean filter needs only one output token, there are **no separate prefill/decode phases, no
[[Prefill-Decode Disaggregation]], no sampling, no CUDA Graph capture and no speculative decoding**.
The **output vocabulary is reduced to 8 options** for truthy/falsy filtering, shrinking the final
unembedding from vocabulary-size x latent-size to **8 x latent-size**, and **suffix KV is never
written to cache** because there is zero decode and joins are never more than two-way. Continuous
batching, paged allocation and prefix reuse are all answers to uncertainty about what arrives next;
remove the uncertainty and a different engine shape wins. The stack is not a clean-room build either
— `sqlglot`, a custom planner, a **vLLM-derived forward pass**, PyArrow columnar storage and Triton
kernels.

The reported figures and their limits: **over a billion tokens processed per minute per H100** and
**more than 10x vLLM** on **one multi-join query**, at under 6 cents per billion tokens on Modal's
own service,
against **1.84x faster than vLLM, geometrically averaged** across the released benchmark. Modal also
reports Quail **falling behind vLLM on an agent-trace benchmark** — which lands directly on this
page's dominant workload, since agent and chat traffic is what the SGLang/RadixAttention prefix-reuse
entry above exists for. Quail's own **cross-query KV reuse and radix indexing for prefix sharing
remain future work**, as does full SQL execution support, so on the prefix-sharing axis it is
currently behind rather than ahead. All figures are vendor-reported and the post links to Modal's
commercial service.

What survives the caveats is a claim about engine design rather than a benchmark position: the right
serving architecture is partly a function of **who generates the requests**. That is a third axis
next to model and hardware, and this page had only the first two.

## Converted architectures need compatible runtime state

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] reports kernels and a
vLLM plugin supporting batching, chunked prefill, and tensor parallelism for converted hybrids.
That runtime is part of the contribution: inherited weights do not make a changed attention/
recurrent-state layout automatically compatible with an existing engine.

Samarin's speculation survey adds another compatibility surface: tree masks, committed-cache
bookkeeping, private drafter state, and target-cache borrowing. A drafter without a
context-growing private cache still needs parameters and workspace. Long-context cache-bound
large batches can benefit, while other tested configurations lose even at promising acceptance
lengths. Engine choice must therefore include model-state support and a measured cost surface,
not only a speculation checkbox or a batch-size cutoff.

## A published engine can ship the per-node execution layer and leave out the fleet

[[Mehul Gupta - What is DeepSeek DeepInfer]] is a secondary account — one author's reading of a
repository and README — and it reports **no throughput, latency, cost, or memory figure at all**. Its
value to this page is a boundary, not a benchmark: it is unusually explicit about which parts of a
serving platform the open-source release contains.

**Released, as described:** attention kernels (FlashMLA for Multi-head Latent Attention), DeepGEMM for
matrix multiplication, DeepEP for MoE token/expert communication, and TileKernels/TileLang; attention
data parallelism, balanced context parallelism, expert parallelism and **Expert Parallelism Load
Balancing**; **DSpark** speculative decoding with confidence-scheduled verification; bounded replay for
sliding-window attention retaining a default **140 tokens**
(`DEEPINFER_YOCO_PREFILL_KEEP_TOKENS=140`); an asynchronous scheduler overlapping host-side batch
preparation with device execution; and structured output via `SamplingParams.so_args` accepting regex,
JSON Schema, or EBNF.

**Not released, by the article's account:** a complete **KV-cache management** system, complete
**prefill-decode disaggregation**, and **load balancing across data-parallel replicas**.

That split lands on this page's existing finding from [[Netflix - In-House LLM Serving]] from the
opposite direction. Netflix's lesson was that running an engine is mostly *not* about the engine;
DeepInfer is the vendor-side statement of the same boundary — what gets open-sourced is the per-node
execution layer, while cache tiering, phase separation across machines, and replica balancing remain
the deployer's problem. See [[Prefill-Decode Disaggregation]].

Two further points are engine-level rather than DeepSeek-specific. First, **hardware support is narrow
enough to be a selection criterion on its own**: NVIDIA **SM100** and Huawei **Ascend 950** NPUs, with
Linux, GCC **13+**, Python **3.12**, and CUDA **13** or CANN **9.2**; RTX 4090, RTX 5090, A100 and H100
are named as *not* covered. An engine that runs on one GPU generation plus one NPU is not substitutable
for vLLM or SGLang regardless of how it performs.

Second, **batch-invariant inference appears as an engine feature**, aimed at making results independent
of dynamic batch composition — directly addressing the finding recorded above that 1,000 identical
prompts at temperature 0 produced roughly 80 distinct completions. The article reports a fixed
`seq_seed` plus documented settings for deterministic sampling, and that **variable-length MTP decoding
is disabled in the stated NVIDIA deterministic configuration**. Determinism therefore appears to be
bought by surrendering a speculation feature; the size of that trade is not measured anywhere in the
source. The author also flags "zero-overhead batch scheduler" as **the project's design goal, not a
literal guarantee**, and attributes to DeepSeek that DeepInfer was built primarily on **vLLM**, with
inspiration from SGLang and TensorRT-LLM.

The cost of that setting now has one (secondhand) number. Per
[[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]],
[[Thinking Machines]]' batch-invariant kernels made all 1,000 completions of a prompt identical "at about
a 20% matmul slowdown". Barry's point is that this buys determinism only on one GPU with those kernels:
an A100, an H100 and a CPU still round differently. His integer-only DetLLM gives bit-identical logits
across all of them, but its int8 path depends on hand-built kernels, with prefill "about 0.13× fp16", so
it is not yet an engine option. See [[Inference Determinism]].

## A common quantized backend still has loading, compilation, and fallback contracts

[[Ant Group and vLLM - Humming Quantized Inference Kernels]] describes Humming as included
with CUDA installations of **vLLM 0.29.0 onward**. Dense and MoE backend selection use
`--linear-backend` and `--moe-backend`; `--quantization humming` is instead a compatibility
loading path for formats such as GPTQ INT3 that vLLM does not otherwise support natively.
These controls should not be conflated.

The engine preprocesses weights, compiles and caches shape/device-specific variants, and
dispatches by input size. Unsupported activation compute types can fall back to higher
precision, so the same stored checkpoint need not execute the same arithmetic on every GPU.
Reported Turing-onward support is not a promise that every format achieves native peak
performance on every device. Autotuning and deeper expert-parallel communication integration
are future work in this release account.

The reported **14%-43%** serving-throughput gains on eight H20s change both backend and
activation precision. They do not make Humming a universally faster engine or establish
unchanged model quality; see [[Serving Benchmarks and Goodput]].

## The useful configuration is a measured combination, not a collection of good defaults

[[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]] describes
agent-driven campaigns across scheduler settings, GPU topology, engine patches, and draft
models. A prefill-decode-interval change reaches a reported **1.65x** on one configuration;
adapted DFlash2 reaches **1.34x** against the production drafter in another. These are
endpoint-specific requests-per-second-per-GPU results under production latency limits, not
universal SGLang gains or figures to multiply together.

The measured combination matters. A drafter with better acceptance can still lose when
prefill dominates or its own cost consumes the saved work; a local kernel or scheduler gain
must survive full replay. Decagon holds the request pool and arrival schedule fixed, repeats
baselines for noise, retains the original campaign reference, and calls for ablations when
changes are combined.

The post's baseline descriptions conflict between defaults/already-tuned setups and starting
production configurations, and it reports no independent replication or all-in savings.
The portable lesson is a method for selecting a workload-specific configuration, not a new
engine ranking. Lossy precision changes remain separate from lossless serving optimizations
and require human-approved quality tradeoffs.

## On one machine, the engine choice follows batch size and memory tier

[[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]] gives the single-user end of
the workload taxonomy above. llama.cpp's `llama-server` and Ollama both expose OpenAI-compatible
endpoints, Ollama now runs on Apple's MLX framework on Apple Silicon, and LM Studio wraps the same
idea in a desktop app. vLLM and SGLang are "Overkill for one person on a laptop" but "The right tool
the moment you have users". The dividing line is batch size. Everything the article tunes, including
llama.cpp's expert-offload flags and a hot-expert cache that applies only to batches of **32**
tokens or fewer, assumes batch size one; "The moment five people hit the same box", the author
recommends keeping the whole model in VRAM and batching in an engine such as vLLM.

The article also shows a layer above the engines. The Odysseus workspace scores **270+** models
against local VRAM and RAM, estimates whether weights and KV cache will fit, and launches vLLM,
llama.cpp, or Ollama for the user, so engine selection becomes a generated launch command. The
author relays the operational cost from ChatForest's review: shell and file access, API keys, plain
HTTP, and an unsandboxed bash tool. Performance figures in the article come from READMEs, a pull
request, and reviews, not from one measurement protocol.

## DeepSeek's deployment notes put numbers on DeepInfer, and Megatron shows the mixed-batch cost

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] narrows two gaps in the DeepInfer
section above. It calls DeepInfer "DeepSeek's production serving engine" and "the engine DeepSeek
serves V4.1-Flash with", citing DeepSeek's own DeepInfer release post and the deployment Q&A in the
DeepInfer repository. From that Q&A it relays decode throughput at two expert-parallel widths. At 64
requests per GPU, EP64 reaches about **15,700** tokens per second per GPU and **246** per user,
against about **12,600** and **198** at EP8; at 256 requests per GPU the two settings reach about
**26,300** and **24,900**. It also describes the policy behind the Expert Parallelism Load Balancing
component listed above. Every GPU has spare slots for copies of the busiest experts, each expert's
load is counted over a recent window, and the copies are re-placed every **1,000** steps in prefill
and every **10,000** in decode, keeping the slowest GPU within **1.09** times the mean. These are
DeepSeek's figures relayed by a third party. The vault has not read the Q&A directly, and the
relayed passage names no GPU type. [[Prefill-Decode Disaggregation]] covers the phase sizing.

The handbook also documents how Megatron-LM's inference engine behaves under expert parallelism, by
quoting its source at a pinned commit. Expert parallelism requires coordinator mode, the default;
direct mode refuses an expert-parallel size above 1. A step runs as a CUDA graph only when every
expert-parallel rank is decoding. If any rank has a prefill in its batch, all ranks fall back to
eager mode, so one rank's prefill changes the execution mode of the whole group. In reinforcement
learning, the rollout engine can take its own expert-parallel size, built as a separate inference
model into which the trainer's weights are refit. These are code-level behaviors at that commit;
the handbook gives no measured cost for the eager fallback.

## A single-model, single-job engine shows what generality costs

[[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]] is a third-party code reading
of Baseten's Rust and CUDA engine for one model, DeepSeek-V4.1-Flash. Baseten reports **2,060 tokens/s at
2.71 ms per step on 8 × B300 (TP8)** and **1,740 at 3.30 ms on 4 × GB300 (TP4)**. The author re-ran
nothing.

The speed comes from narrowing scope. The worker "serves one shared generation job at a time", so the
rate says nothing about aggregate throughput, queueing or cost under concurrent load. Kernels accept a
narrow range of token counts and reject unsupported verification shapes. Communication is fused into
neighbouring kernels rather than called as a library. Splitting experts across more GPUs pads storage
by about **7.6%** at TP4 and **26.4%** at TP8. TP8 over TP4 is **2060 / 1740 ≈ 1.184**, "not a clean
strong-scaling experiment".

General engines contain many of the same techniques but leave them off by default. At the pinned
revision SGLang's specialised MXFP4 decode-MoE switch defaults to false and its speculative algorithm to
`None`; vLLM has an opt-in `latency_specialized` backend. The author concludes the code "does not
establish a TPS ranking". The comparison is between configurations, not engines.

## General engines as the common ancestor of private runtimes

[[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]] gives an economic reason for the
specialization shown above: "The economic justification for general-purpose software starts to
weaken as the marginal cost of specialization approaches zero." At **10,000** GPUs, "a 1% throughput
gain is worth roughly 100 GPUs". Gao concedes that few specialized engines "became what people
deploy" and that a specialized lead "tends to get absorbed upstream". He still predicts SGLang and
vLLM become "the common ancestor" of private runtimes that agents tune to each company's traffic. The
new axis of competition is "how easily a coding agent can understand, modify, verify and keep
optimizing a framework", and the moat becomes turning "real user traffic into the next round of
serving-stack improvements." This is a forecast, not an observation. Compare the traffic-replay loop
in [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]].

## Sleeping an engine turns its fast paths into compatibility problems

[[Zhixin Huo et al - vLLM Sleep Now Gives the Trainer the Whole GPU]] checkpoints each vLLM worker's
GPU memory to host RAM and restores it "at the same addresses, so captured graphs keep working". A
checkpoint cannot contain "links" into another process, GPU, or NIC. So the merged
`CUDACheckpointExecutor` (vllm#64186) turns off custom all-reduce, NVLS, and symmetric memory, and
that has a measured price: it "makes TP4 decode 41% slower at concurrency 1 (6.02 vs 4.26 ms per
token)". Fork patches restore custom all-reduce (5.03 ms) and the fused kernel ("matching the
default (4.20 ms)"), but they are not on main. On MiniMax-M3.1-Flash, "Turning off the fused
finalize kernel costs 5.8–6.1% output throughput". DP+EP, cross-node IB/RoCE, MNNVL, and driver
580 each broke checkpoint differently. "This is an in-place sleep on the same host, not migration."
These are first-party results on one hardware family (GB300/Grace), and the slow-first-wake
mechanism is specific to Grace page tables.

## Reserve room for the next turn, not just the current request

[[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]] groups an agent's turns under a program ID. Admission includes estimated KV growth; a timeout
learned from recent gaps releases the logical reservation while the engine still controls physical
eviction. If the agent returns after a tool call, affinity gives it a preferred replica, not a
guarantee that the blocks are still there.

The distinction matters when several tools finish together. In the team's colocated H20-3e replay at
128 sessions, both builds reported about 95% prefix hits. Clients received a first token 5.58
seconds sooner on average with the new build, with effectively unchanged output throughput. More
than one scheduling and frontend change went into that comparison.

## Open questions

- The DeepInfer account supplies no measurement of any kind. Its benchmark configurations are reported
  as **4 SM100 GPUs for prefill and 64 SM100 GPUs for decode**, each within one scale-up domain, with
  sweeps via `run_sweep.sh` — but no throughput, latency, or memory values accompany them, so nothing
  here supports or refutes a comparison with vLLM, SGLang, or TensorRT-LLM.
  The MoE handbook now relays decode throughput from DeepInfer's own deployment Q&A (see the
  DeepSeek deployment section above), which narrows the gap but still offers no comparison with
  another engine.
- Nothing in the vault verifies that DeepInfer runs DeepSeek's production systems, or that every listed
  component is implemented in the released code rather than planned or repository-adjacent.
  The MoE handbook calls DeepInfer DeepSeek's production serving engine, citing DeepSeek's release
  post; that is a first-party claim relayed by a third party, not independent verification.
- How much decode throughput does a mixed batch cost under expert parallelism? In Megatron one
  rank's prefill sends every rank to eager mode, and no source here measures the loss.
- What does batch-invariant execution cost in throughput, and is reproducibility worth a speculation
  feature? This is the first engine in the vault to make determinism a configuration rather than a
  property of the day's batching, and the trade is entirely unquantified.
  Barry relays a ~20% matmul slowdown for Thinking Machines' kernels; no source measures end-to-end
  serving throughput.
- If engines increasingly ship a per-node layer and omit the fleet layer, how should an engine
  comparison be scoped at all — and what is the honest name for the remaining integration work?
- Where is the crossover between expert offload on one machine and a batched engine with the model
  resident in VRAM? The local guide's techniques assume batch size one, and no source here measures
  how quickly offload loses as concurrent users are added.

## Related pages

- [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- [[Decagon]]
- [[Ant Group and vLLM - Humming Quantized Inference Kernels]]
- [[Mehul Gupta - What is DeepSeek DeepInfer]]
- [[DeepSeek]]
- [[Open Model Ecosystems]]
- [[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]

- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[Netflix]]
- [[Semantic Recommendation Systems]]
- [[Netflix - In-House LLM Serving]]
- [[ByteByteGo - How to Make LLMs 3X Faster]]
- [[Speculative Decoding]]
- [[LLM Inference]]
- [[KV Cache]]
- [[Changyi Yang - Why MLA and MTP Fight Each Other]]
- [[Jacob Peake - AI Chip Architectures]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[Cerebras]]
- [[Groq]]
- [[Agentic Reinforcement Learning]]
- [[AI Agents in Production]]
- [[Software Performance Engineering]]
- [[Wafer - AI Performance Engineering Resources]]
- [[Prefill-Decode Disaggregation]]
- [[Serving Benchmarks and Goodput]]
- [[GPU Kernel Optimization]]
- [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
- [[Agentic Testing]]
- [[Inference Efficiency Frontier]]
- [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
- [[Accelerator Software Externalization]]
- [[SemiAnalysis]]
- [[Cohere - North Mini Code Megakernel Serving Engine]]
- [[Megakernels]]
- [[Cohere]]
- [[Rahul Ranganathan - Inference Gateway on GKE]]
- [[Google Cloud]]
- [[Modal - Hitting a Billion Tokens per Minute on One GPU]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Mixture of Experts]]
- [[William Morgan - Kinference Inference Control Plane for Kubernetes]]
- [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]]
- [[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]]
- [[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]]
- [[Thinking Machines]]
- [[Inference Determinism]]
- [[Kubernetes]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[vLLM-GR Team - Announcing vLLM-GR]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]]
- [[intelligentLearn]]
- [[OpenRouter]]
- [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]
- [[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]]
