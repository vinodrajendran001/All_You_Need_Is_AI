---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-06-eric-zhang-inference-routing
source_title: "Inference Routing"
source_author: "Eric Zhang"
source_url: "https://ss.ekzhang.com/p/inference-routing"
tags:
  - source/summary
  - inference
  - routing
  - kv-cache
  - serving
source_ids:
  - src-2026-12-06-eric-zhang-inference-routing
status: active
---

# Inference Routing

## Summary

Eric Zhang surveys LLM serving from the router's side rather than the kernel's: "Given a bunch of
GPUs, possibly heterogeneous and spread out across data centers, we want to serve inference with
speed, reliability, and low cost (= high utilization)." He argues that more attention now goes to
"the systems that route requests and scale compute" than to kernels, which are done per model and
"mostly automated".

The essay moves through five layers: local load balancing across replicas, cache-aware routing and
KV tiering, prefill-decode (PD) disaggregation, global routing across pools and regions, and
routing between models. It ends with security (tenant isolation, ZDR, verifying which model ran)
and multimodal "Omni" engines. It is a literature-and-practice survey. Its numbers are mostly relayed from
linked papers and vendor blogs, plus one argument of the author's own (the "time-sharing" case for
PD), and it reports no new controlled experiment.

## Key claims

### The performance model

- vLLM and SGLang are named as the "two main inference engines". "Usually models have around 1 million
  tokens of maximum context, with the average length for 'agentic' traffic (coding agents) being
  128K."
- Prefill processes chunks of "usually at least 8192 tokens at a time"; decode processes one token
  at a time. Prefill sets TTFT and decode sets TPOT/ITL.
- **Decode is elastic, prefill is inelastic.** Continuous batching lets decode slide along an
  interactivity-throughput curve as load changes. Prefill "cap[s] out pretty quickly at a fixed
  token throughput", and under a burst "Requests get queued, and TTFT explodes."
- Speculative decoding improves interactivity and throughput "(usually 1.5-4x)".

### Local routing and the KV cache

- With 1000 requests to 20 engines, random routing gives "a range of [37, 64] concurrency" and
  power-of-two choices "[48, 51]". Plain least-load can cause "herd behavior".
- In agentic serving, "the vast majority (95%-99%) of tokens in requests on average are *cached
  input*", so session requests must reach the replica that holds the prefix. Cache-aware routing
  is "Typically ... done in-memory for ZDR compliance". The tuning knobs are an overload threshold
  ("sticky until saturated", from llm-d), routing-tree size, the assignment policy for unmatched
  prefixes, and workers joining or leaving without being flooded by uncached prefill.
- KV tiering: L1 is GPU HBM, L2 host DRAM, L3 NVMe SSD or a distributed filesystem. DeepInfer
  "is known to solely keep KV cache in 3FS", making DeepSeek "'L3-only'". DeepSeek can then
  "skip cache-aware routing, improving load balancing and queue times on prefill". A vLLM blog also skips
  DRAM, sizes SSDs by P/E-cycle rating rather than capacity, and improves "cache hit rates from
  93% to 96%, roughly halving the amount of FLOPs required for prefill compute" (relayed figure).
- LMCache encrypts L3 KV with `key = HKDF(master key, cache salt)` but acknowledges "this does not
  provide cross-tenant isolation".

### PD disaggregation: the time-sharing argument

The author's own argument is that PD disaggregation improves *mean* per-token latency. Colocated engines spend fractions
*p* and *d* of their time on prefill and decode. An ideal disaggregated deployment finishes each request
"1/*d* times faster", and by Little's law it handles "the *same request rate* and thus
*throughput*". With *p = d = 0.5* "your interactivity doubles"; with *p = 0.75*, *d = 0.25* it
rises "by 4x". The argument rests on stated assumptions ("this isn't always the case, but
usually…") and is not a measurement. The costs are two load-balancing policies (decode least-load,
prefill cache-aware), a cross-node KV aggregate such as Mooncake, and two replica counts whose
interaction resembles "a phase diagram". EPD disaggregation "pays off for smaller dense models
rather than large LLMs".

### Global routing

- "If your token-level cache hit rate drops from 95% to 90% at the same input-token rate, you've
  just *doubled the number of uncached input tokens*." OpenAI's black-box feedback loop "would
  thrash requests between regions if not tuned well, which broke KV cache hit rate" (relayed from
  a conference talk).
- GMSR (EC '25) gives each pool a processing-rate function μ(N). Routing to minimize 1/μ′(N) is
  globally optimal for average completion latency. Google's DLB ('26) adds a round-trip term:
  cost = 1/μ′ⱼ(Nⱼ) + 2τᵢⱼ.
- How to scale capacity across regions over long horizons is "an open question, and I haven't found much in the
  way of writing about this online". OpenRouter's provider routing blends errors and other metrics into a "cost".
  Providers inside the envelope get most traffic, and the rest get traffic by "exponential falloff",
  which the author calls "GMSR-like". Sail Research's hardware guide is criticized for "using
  theoretical hardware numbers".

### Model routing

- RouteLLM's request-level classifier ignores "the *dependent* *context* shared earlier in the
  conversation". OpenRouter Auto also classifies per request, using Jev. "**Changing the reasoning
  effort will invalidate the KV cache for almost all models**."
- Devin Fusion switches models at context compaction, "when the rewritten prompt would already need
  a fresh prefill"; the author calls this "probably the best way to really do model routing".
  Router by Ramp's adaptive strategies are "currently listed as 'Beta'".
- Plato's Key: in factual-recall tests across "20 model pairs", the swap produced the donor's answer
  "41% of the time at the median". Whether this pays off is "still too early to tell".

### Security

- `cache_salt` mixed into the first block's hash scopes prefix reuse to a tenant. Anthropic documents
  prompt caching as ZDR-eligible, with KV "in memory with a five-minute or one-hour cache lifetime".
  "Where the state lives, how long it lasts, and who can reuse it are separate properties."
- FlashProve, Anthropic's prototype, proves selected tokens match greedy decoding of committed weights. Its Llama
  4 Maverick experiment "took roughly 70–95× the GPU time of ordinary inference".

## Why it matters

The essay links several routing threads in the vault. [[KV Cache]] already treats cache location as
routing state. Zhang quantifies why: a hit-rate drop from 95% to 90% doubles uncached input tokens.
He also names the opposite design, DeepInfer's L3-only cache, which removes the routing constraint
by making every replica equally warm. [[Prefill-Decode Disaggregation]] gains a simple closed-form
intuition, 1/*d* interactivity at constant throughput, alongside the primary-paper concessions it
already records. [[Model Routing]] gains a rule for *when* to switch: at compaction, where the cache
is lost anyway. Reasoning-effort changes look like a router knob but are also cache resets.

## Tensions / open questions

- The time-sharing argument assumes decode dominates and ignores KV transfer and ratio mismatch.
  The PD page's primary-paper reading finds colocation "actually competitive" on decode-heavy traffic
  with loose targets. These are different claims (mean interactivity under ideal assumptions vs
  simulated SLO attainment), not a direct contradiction.
- [[Mehul Gupta - What is DeepSeek DeepInfer]] reports that the README lists a KV cache system among
  the pieces missing from the released DeepInfer. Zhang's 3FS description concerns DeepSeek's
  production engine ("is known to"), not the repository. The two are compatible only if the cache
  layer is unreleased.
- GMSR's optimality assumes each pool's μ(N) can be predicted. The post gives no evidence of how accurately
  production routers estimate its derivative under cache effects.
- The live OpenRouter Auto chart (GPT-6.1 Sol at 33.8% of requests) is a one-day snapshot, not a
  quality result.

## Affected pages

- [[KV Cache]]
- [[Prefill-Decode Disaggregation]]
- [[Model Routing]]
- [[Inference Serving Engines]]
- [[OpenRouter]]

## Raw capture

- [[knowledge-base/raw/sources/Inference Routing]]

## Citations

- Canonical URL: <https://ss.ekzhang.com/p/inference-routing>
- By Eric Zhang on his Substack, published December 6, 2026; captured December 8, 2026 (the
  captured link carried a `utm_source` tracking parameter, removed here). Figures for vLLM's SSD
  tier, OpenAI's regional routing, GMSR, DLB, OpenRouter, and FlashProve are relayed from the linked
  sources and were not checked against them.

## Related pages

- [[LLM Inference]]
- [[Speculative Decoding]]
- [[Confidential Computing]]
- [[Reasoning Effort Control]]
- [[Mixture of Experts]]
- [[Vivien Cheng et al - Plato's Key]]
- [[Ben Dickson - Cross-Model KV Cache Handoffs]]
- [[William Morgan - Kinference Inference Control Plane for Kubernetes]]
- [[Rahul Ranganathan - Inference Gateway on GKE]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[Mehul Gupta - What is DeepSeek DeepInfer]]
- [[Philip Kiely - The Efficient Frontier of LLM Inference]]
- [[Tanya Lenz - EPD Disaggregation for Multimodal Model Serving]]
- [[Daniel Kang - Formally Verified ZDR AI Inference]]
- [[DeepSeek]]
