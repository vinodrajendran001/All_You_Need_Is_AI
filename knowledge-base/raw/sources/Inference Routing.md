---
title: "Inference Routing"
source: "https://ss.ekzhang.com/p/inference-routing?utm_source=tldrai"
author:
  - "[[Eric Zhang]]"
published: 2026-12-06
created: 2026-12-08
description: "A systems perspective on inference: local and global routing, disaggregation, and KV cache"
tags:
  - "clippings"
---
### A systems perspective on inference: local and global routing, PD disaggregation, KV cache, and scaling

Inference routing is about pooling compute to serve LLM inference. Given a bunch of GPUs, possibly heterogeneous and spread out across data centers, we want to serve inference with speed, reliability, and low cost (= high utilization).

An increasing amount of focus is not on GPU kernel development itself, which is done for individual models and [mostly automated](https://news.ycombinator.com/item?id=50526264) – but on the systems that route requests and scale compute. These systems need to support new hardware, parallelism strategies and have creative economics to smooth out load.

## Inference performance model

There are two main inference engines: [vLLM](https://vllm.ai/) and [SGLang](https://docs.sglang.io/).

The [standard API](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)[^1] is `POST /v1/chat/completions`, which takes the prefix of a conversation and generates a completion from it. This is a usual JSON endpoint with text, but the text is immediately converted into *tokens*, which is how the model operates.

```markup
curl https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.2-sol",
    "messages": [
      {"role": "user", "content": "What’s the largest city in Texas?"}
    ]
  }'
```

Usually models have around 1 million tokens of maximum context, with the average length for “agentic” traffic (coding agents) being 128K.

LLM inference has two phases: prefill and decode. The engine runs a loop, switching between prefill and decode steps - each executing the entire model. Prefill involves processing big chunks of request input, usually at least 8192 tokens at a time. Decode processes one token at a time and generates the following token as output.

[![](https://substackcdn.com/image/fetch/$s_!Q0J6!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3739053d-3fb5-44ec-a341-869de3830951_1200x610.png)](https://substackcdn.com/image/fetch/$s_!Q0J6!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3739053d-3fb5-44ec-a341-869de3830951_1200x610.png)

*A schematic engine loop. Each step runs either a prefill batch or a decode batch.*

[KV cache](https://blog.glennklockwood.com/2026/09/what-are-kv-caches-really.html) allows prefill to reuse already-computed work on prefixes.

People measure inference latency in terms of *time to first token* (TTFT), and *time per output token* (TPOT / ITL). Prefill affects TTFT, and decode affects TPOT.

Inference traffic is *dynamic*. New requests can come in at any time, we’re not sure how long each request will take, and we need to handle bursts. Instead of fixed capacity, engines use *continuous batching* where running requests will decode together. Low-batch size decode is [memory-bound](https://jax-ml.github.io/scaling-book/roofline/)[^2], so as the batch grows and shrinks, we see an *interactivity-throughput curve* like the one below.

[![](https://substackcdn.com/image/fetch/$s_!BnHP!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3d9b38b6-425d-4595-83b6-bcfd89e893d1_2520x1440.png)](https://substackcdn.com/image/fetch/$s_!BnHP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3d9b38b6-425d-4595-83b6-bcfd89e893d1_2520x1440.png)

*[Resin’s decode benchmark](https://github.com/ekzhang/resin/blob/157eb81dbfe39b7b31948c0a2dcc65dcaa65d1a0/README.md#L35-L44) for DeepSeek V4.1 Flash at 128K context on 8×B300. Left shows projected throughput and interactivity at 75% speculative acceptance. Right shows the completion interval by requests per GPU.*

This means that decode is *elastic*: as more traffic comes into your service, continuous batching lets the batch size naturally settle to a point on the curve at that throughput. If you get a burst of traffic, it will slide your engine left on the curve; a period of less traffic will put you further right on the curve. Processing speed is dependent on workload.

In contrast, prefill is *inelastic*. It already processes big chunks of tokens at a time. You’ll generally see it cap out pretty quickly at a fixed token throughput, and if you get a burst of traffic it’ll start falling behind. Requests get queued, and TTFT explodes.

[![](https://substackcdn.com/image/fetch/$s_!oaBv!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac018039-2276-404a-a273-9e5fecb5a028_2520x1332.png)](https://substackcdn.com/image/fetch/$s_!oaBv!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac018039-2276-404a-a273-9e5fecb5a028_2520x1332.png)

*[Resin’s prefill benchmark](https://github.com/ekzhang/resin/blob/157eb81dbfe39b7b31948c0a2dcc65dcaa65d1a0/README.md#L35-L44) for DeepSeek V4.1 Flash on 8×B300 with 8K chunks. The panels plot input tokens/s/GPU against full-prompt latency and prompt length.*

[PD disaggregation](https://docs.sglang.io/docs/advanced_features/pd_disaggregation) (”disagg”) allows engines to run prefill and decode separately and specialize for each workload. Some analyses indicate it also [improves mean TPOT](https://ss.ekzhang.com/i/228023301/pd-disaggregation).

If we program the GPU correctly[^3], well-tuned inference engines can be modeled as black-boxes that respond to prefill inelastically and decode elastically, according to measured curves. You then use data parallelism (DP) by running multiple replicas and routing requests between them. For large models that don’t fit on a single GPU, we also need to set inference *parallelism*:

- Parallelisms for attention: [TP](https://jax-ml.github.io/scaling-book/sharding/), [DPA](https://docs.sglang.io/docs/advanced_features/dp_dpa_router_guide#data-parallelism-attention-dpa), { [PCP](https://lmsysorg.mintlify.app/docs/advanced_features/prefill_cp), [DCP](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) }
- Parallelisms for MoE: [TP](https://jax-ml.github.io/scaling-book/sharding/), [EP](https://docs.nvidia.com/nemo/megatron-bridge/latest/parallelisms.html#expert-parallelism-and-mixture-of-experts-moe)
- Additional options, for disagg prefill: [PP](https://www.lmsys.org/blog/2026-01-15-chunked-pipeline/), [DWDP](https://arxiv.org/abs/2604.01621)

The default in most engines is to do TP for everything, which is the simplest strategy. This tends to not be optimal though, except at low batch sizes. One common strategy is DPA+EP, or “DEP” for short, used by [DeepInfer](https://github.com/deepseek-ai/DeepInfer). However, DPA introduces some tricky problems for [routing imbalance](https://arxiv.org/html/2602.21548v2#S6.SS2). DCP is also a promising strategy, but it’s hard to get it working for complex architectures.[^4]

[Wide EP](https://vllm.ai/blog/2026-02-03-dsr1-gb200-part1) refers to scaling large domains of expert parallelism, mostly for MoE models above 500B params. This allocates more memory for KV cache and gives the MoE kernels friendlier shapes. It’s how people primarily use [big GPU domains like NVL72](https://www.reddit.com/r/mlscaling/comments/1y643ux/comment/19tbisdwin274/) for inference.

*Block-scaled quantization* is the primary way people write kernels for and store activations and weights in inference. Quantization is a 3-way win: it lets you use faster hardware matrix operations (MMAs), reduces memory bandwidth, and leaves more space for KV cache. In descending order of precision:

- “Full-precision” refers to **fp32** (E8M23), or 32-bit IEEE 754 floating-point numbers; this is effectively infinite precision for ML purposes. This is used in inference at the final layer (*logits*) and also for accumulators.
- **[bf16](https://en.wikipedia.org/wiki/Bfloat16_floating-point_format)** (E8M7) is a 16-bit floating point format. This is the default “unquantized” precision for most model weights and activations.
- **mxfp8** (UE8M0 + 32xE4M3[^5]) is a standard block-scaled 8.25-bit floating point. This is a common format for weights, KV cache, and activations. In Nvidia GPUs, Hopper added FP8 tensor core support and Blackwell added native MXFP8 tensor cores.
- **nvfp4** (E4M3 + 16xE2M1) is the Nvidia block-scaled 4.5-bit floating point. It’s supported by Blackwell GPUs. Most models can be quantized and run with nvfp4 weights and activations with minimal quality loss.
- **mxfp4** (UE8M0 + 32xE2M1) is a standard block-scaled 4.25-bit floating point. It was widely popularized by [gpt-oss](https://openai.com/index/introducing-gpt-oss/) last year. Dedicated hardware is available in Blackwell and the latest TPUs, AMD and Chinese GPUs.

Aside from parallelism, quantization is the most important other factor to consider when choosing hardware and understanding performance. It’s also the main reason why Hopper and Blackwell GPUs are so sought-after. Most large-scale inference today is run in 8-bit or 4-bit floating point formats with dedicated hardware support.

[Speculative decoding](https://modal.com/blog/spec-is-all-u-need) (aka. MTP, EAGLE3, DSpark, DFlash) is a common optimization for inference. With a trained draft model, it reduces the number of decode steps and increases compute per step. Almost all decode is memory-bound, even at large batch size, so this greatly improves interactivity and throughput (usually 1.5-4x).

[![](https://substackcdn.com/image/fetch/$s_!7RAP!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7e3601aa-35b9-452b-ab53-87759fe5ad19_2240x1440.png)](https://substackcdn.com/image/fetch/$s_!7RAP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7e3601aa-35b9-452b-ab53-87759fe5ad19_2240x1440.png)

*[Modal’s Kimi K3 benchmark](https://modal.com/blog/kimi-k3-by-moonshot-now-available-on-modal) on 8×B300 for agentic coding. The curves compare per-user output speed and per-GPU throughput for DFlash block sizes 8 and 16 and for decoding without speculation.*

By the way, notice how the chart above shows just “throughput” in millions on the Y-axis? This is a *total token throughput* chart, mixing input, output, and cached tokens together. It measures some weighted combination of the prefill and decode charts on a specific benchmark, but it isn’t comparable across workloads. You’ll see these often (e.g., [AgentX](https://inferencex.semianalysis.com/infx/agentx)).

## Local routing and KV cache systems

Once an inference engine is tuned, it’s usually scaled out within a data center. This is similar to a normal web service: you run multiple copies behind a [load balancer](https://en.wikipedia.org/wiki/Load_balancing_\(computing\)). Traditional services call this replication; in ML this is also called “data parallelism” – so we’ll call the copies *replicas* or *DP replicas* for clarity.

To start, we ignore KV cache and DPA, so each replica operates independently. Classical [load balancing algorithms](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers) also apply to inference:

- **Random.** Route each request randomly. This distributes load poorly. If you have 1000 requests to 20 engines, they’ll get a range of \[37, 64\] concurrency.
- **Round-robin.** Route requests exactly alternating between engines. This distributes load evenly if requests are equal, but when requests have varying size, it will lead to imbalance as well.
- **Least-load.** Route requests according to the engine with the current least-load measurement, by concurrency, KV cache, or some weighted mix. This is good except can cause “herd behavior” with many engines – a cold engine can suddenly get all the requests and become very hot. Use [power of two choices](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf) to avoid this. If you have 1000 requests to 20 engines, power-of-two gives a range of \[48, 51\] concurrency.

### KV cache systems

Inference has some different characteristics though. To start, KV caches are shared between requests. Normally they’re stored in HBM on each DP replica, with an [LRU](https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_Recently_Used_\(LRU\)) (recency-based) eviction strategy. When you’re doing an agentic session, each tool call or follow-up message in the conversation becomes a subsequent request, and you want to route that to the same engine so it doesn’t need to be recomputed.

[![](https://substackcdn.com/image/fetch/$s_!98d7!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F920d1325-1f80-4e99-b1c3-362a95d568fd_2200x1436.png)](https://substackcdn.com/image/fetch/$s_!98d7!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F920d1325-1f80-4e99-b1c3-362a95d568fd_2200x1436.png)

*An agent’s context grows between tool calls. [Computerphile, 19:22](https://youtu.be/-0HRzXk8vlk?t=1162).*

*Agentic serving* patterns refer to this case, where the vast majority (95%-99%) of tokens in requests on average are *cached input*. We typically need to route each request of the session to the same replica to avoid re-processing all of the prefix in prefill.

[Cache-aware](https://docs.sglang.io/docs/advanced_features/dp_dpa_router_guide#load-balancing-policies) is a routing policy where the router keeps state of previous prompts and uses that to consistently route prompts with a shared prefix to the same engine. Typically this is done in-memory for ZDR compliance, and some routers will also use vLLM-style hash chains rather than storing the entire request’s content. Settings to tune:

- **Overload threshold:** If the desired engine is overloaded, we should detect this and spill over the request to a different engine instead. In other words, [“sticky until saturated”](https://llm-d.ai/blog/sticky-until-saturated-token-aware-routing). This can be measured by KV cache, concurrency, queue size, …
- **Routing tree size:** Generally you should try to keep requests, but there’s a tradeoff with CPU RAM to store these patterns.
- **Assignment policy:** If a request doesn’t match any prefix, which worker do we assign it to?
- **Workers joining/leaving:** As new workers join or leave the system, we want to make sure they get a fair share of the load, but we also want to avoid *overloading* them with spikes of uncached prefill at first startup.

*KV cache tiering* ([HiCache](https://www.lmsys.org/blog/2025-09-10-sglang-hicache/), [vLLM](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading), [Mooncake](https://kvcache-ai.github.io/Mooncake/), [LMCache](https://github.com/lmcache/lmcache)). Cache-aware routing helps, but we’re still limited by GPU HBM to store all of the live sessions. What if the total amount of live sessions exceeds GPU HBM size? All inference engines have systems to offload storage of KV to different layers on the cache hierarchy. Generally “L1” refers to GPU HBM, “L2” refers to host DRAM, and “L3” refers to NVMe SSD / distributed filesystem.

[![](https://substackcdn.com/image/fetch/$s_!EuHw!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4cf471b4-105c-46f9-93f2-fb4a3364ccc5_2576x1040.png)](https://substackcdn.com/image/fetch/$s_!EuHw!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4cf471b4-105c-46f9-93f2-fb4a3364ccc5_2576x1040.png)

*KV cache tiers from GPU HBM to host DRAM and distributed storage.*

[DeepInfer](https://github.com/deepseek-ai/DeepInfer) is the most extreme example of this. DeepSeek’s production inference engine is known to solely keep KV cache in [3FS](https://github.com/deepseek-ai/3fs), an in-house distributed file system. In this way they are “L3-only” and skip the L1 and L2 layers. They are able to achieve predictable performance this way and skip cache-aware routing, improving load balancing and queue times on prefill with DPA parallelism.

[A recent blog post from vLLM](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier) also advocates for skipping the L2 cache tier, solely using NVMe-backed KV cache. They are able to run a system with enough cache read bandwidth to avoid saturating the NVMe links. In their case, they size for SSDs being rated for a limited [P/E cycle count](https://codecapsule.com/2014/02/12/coding-for-ssds-part-2-architecture-of-an-ssd-and-benchmarking/) rather than capacity. Using SSDs they improve cache hit rates from 93% to 96%, roughly halving the amount of FLOPs required for prefill compute.

[![](https://substackcdn.com/image/fetch/$s_!h86f!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6b305345-2764-44bb-b08d-ec21fa93bd89_1344x1030.png)](https://substackcdn.com/image/fetch/$s_!h86f!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6b305345-2764-44bb-b08d-ec21fa93bd89_1344x1030.png)

*Source: [vLLM’s NVMe-backed KV cache write-up](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier).*

[LMCache’s recent blog post from August](https://blog.lmcache.ai/en/2026/08/19/encrypt-kv-cache-at-rest-lmcache/) introduces security features around L3 KV cache storage. Placing KV cache on the SSD is a clear issue for ZDR compliance, so they encrypt the KV cache with `key = HKDF(master key, cache salt)`. They acknowledge that this does not provide cross-tenant isolation though, as each tenant should have its own key.

### PD Disaggregation

[DistServe (OSDI ‘24)](https://www.usenix.org/system/files/osdi24-zhong-yinmin.pdf) introduced a serving pattern called *prefill-decode disaggregation*, where the prefill and decode stages of inference are separated. KV are transferred via high-bandwidth networking (e.g., scale-out Infiniband) between prefill and decode nodes. Prefill-decode disaggregation is now a common way to deploy large-scale LLM inference.

The best way I have for thinking about PD disagg is that it improves *mean* per-token latency, i.e., interactivity on requests. This is based on a [“time-sharing” argument](https://x.com/ekzhang1/status/2105444878716932411) that I’ve made in the past.

> **The time-sharing argument for PD.** Assume that most of the time you spend for a single request is during the decode phase, as that is sequential (this isn’t always the case, but usually…). Prefill may take a second (TTFT or first token), but decode usually takes 10-50 ms *per token* of output. In this case, the main thing we care about is maximizing apparent interactivity to the user.
> 
> If you have *N* colocated engines, they will naturally spend some percent of their time on *P* and some percent of their time on *D*, given the load experienced by them. Let’s say that these fractions are *p* and *d*, such that *p* + *d* = 1. Then the equivalent, ideal PD disaggregated deployment with *Np* prefill and *Nd* decode replicas, using the same parallelism and kernels and with the same concurrency per decode replicas – except each request would finish 1/ *d* times faster due to the decode engines not having to time-share with prefill. Applying [Little’s law](https://en.wikipedia.org/wiki/Little%27s_law) shows that this system has 1/ *d* increased request speed and *d* reduced total concurrency, so it handles the *same request rate* and thus *throughput*.
> 
> For instance, if *p = d = 0.5* then your interactivity doubles at the same throughput. If *p = 0.75* and *d = 0.25*, your interactivity increases by 4x with PD disagg.

PD disaggregation introduces other opportunities as well: you can run decode with wide EP while keeping prefill in smaller domains (as DPA introduces synchronization points) or even use other parallelisms like [DWDP](https://arxiv.org/abs/2604.01621) to remove multi-rank synchronization entirely.

However, PD disaggregation adds another layer of complexity to the routing and load-balancing question. The two phases use separate load balancing strategies: decode being least-load, prefill being cache-aware. And you’ll need a cross-node KV cache aggregate system like Mooncake to retain the same *total* cache capacity in HBM.

PD scaling also is heavily traffic-dependent. Now instead of getting a single replica count correct - you have two replica counts to tune. Depending on where you are in these two replica counts, you can end up in different states, akin to a [phase diagram](https://en.wikipedia.org/wiki/Phase_diagram) in physics.

[![](https://substackcdn.com/image/fetch/$s_!3TrP!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9ca0a59c-fb91-4f19-ba56-32d15d5d5675_2080x2400.png)](https://substackcdn.com/image/fetch/$s_!3TrP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9ca0a59c-fb91-4f19-ba56-32d15d5d5675_2080x2400.png)

*Illustrative operating regimes for prefill and decode replica counts at a fixed workload.*

Generally though, PD disaggregation helps us reason about inference engines better, as the two phases are analyzed and scaled independently. Prefill TTFT is modeled by [queueing theory](https://en.wikipedia.org/wiki/Queueing_theory) per the original DistServe paper, and decode interactivity can be modeled by interactivity-throughput Pareto curves.

[EPD disaggregation](https://lmsysorg.mintlify.app/docs/advanced_features/epd_disaggregation) is an extension of PD disaggregation that also separates out the vision encoder. Generally the vision encoder is a pretty small part of total FLOPs, so this pays off for smaller dense models rather than large LLMs.[^6]

## Global routing

Local routing is great if you have one *serving pool* - a group of inference servers, each with the same kernels/parallelism/PD/cache system, replicated many times. But real systems don’t come that way at large scale. Once you start adding more data centers, accelerator types (TPUs, AMD, Trainium, Ascend), you’ll need to deal with inference deployments that span multiple regions and hardware types, as well as geographic network latency.

Suppose two pools are each serving 100 requests/s at 30 ms per output token, with zero load shedding or errors. One has enough warm GPUs to handle twice the traffic at the same latency. The other is nearly full and needs three minutes to bring up another replica. Both look healthy. Where should the next 20 requests/s go?

There’s not that many organizations that serve at this scale yet. We’ll review some approaches recently shared by [Google](https://arxiv.org/pdf/2609.21079) and [OpenAI](https://www.youtube.com/watch?v=sOB3HSiG8vo) in late 2026.

### How much traffic can a pool take?

To start, let’s model the global router as something that takes signal and produces a rough traffic breakdown to each serving pool. Serving pool *i* gets some fraction *p*<sub>i</sub> of traffic, which sums to 1. We will assign requests consistently with cache-aware routing to each serving pool.

[![](https://substackcdn.com/image/fetch/$s_!YyyR!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F301efb4e-5e92-4a87-9fd4-c47d91492106_2144x1096.png)](https://substackcdn.com/image/fetch/$s_!YyyR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F301efb4e-5e92-4a87-9fd4-c47d91492106_2144x1096.png)

*Source: [Google DLB, Figure 1](https://arxiv.org/html/2609.21079v1#S1.F1).*

The prefill and decode curves from earlier give us a way to talk about capacity. A pool can have room for more decode while its prefill queue is already close to the point where TTFT takes off. And the same 100 requests/s can mean very different things depending on the prompt lengths, output lengths, and how much of the prompt is cached. So capacity is really *how much of this traffic* we can serve at this TTFT and TPOT target.

Geography and cache locality complicate this a bit. A farther pool can get you a first token sooner if it has a shorter queue or a warm prefix. Conversely, moving an agent session to a pool with spare GPUs can create a bunch of new prefill work. If your token-level cache hit rate drops from 95% to 90% at the same input-token rate, you’ve just *doubled the number of uncached input tokens*. The traffic split itself changes how much work the fleet has to do.

[OpenAI](https://ai.engineer/talks/sOB3HSiG8vo-routing-llm-inference-in-production-from-engine) used a black-box feedback loop based on measured interactivity, but this would thrash requests between regions if not tuned well, which broke KV cache hit rate.

### The processing-rate derivative

[Distributed Load Balancing with Workload-Dependent Service Rates (EC ‘25)](https://arxiv.org/abs/2411.17103) introduced a simple local, fast-converging rule called GMSR to achieve provably global optimal routing. The key idea of the paper is to derive a *processing-rate function* μ<sub>i</sub>(N<sub>i</sub>) for each serving pool *i* with concurrency N<sub>i</sub>. Then, by Little’s law, the policy that globally optimizes *average request completion latency* matches the policy with the lowest total concurrency. Taking the derivative, you can “just” route requests to minimize 1/μ′<sub>i</sub>(N<sub>i</sub>).

(If TTFT is negligible, output lengths are similar, and the interactivity–throughput curve is locally close to a hyperbola, GMSR roughly equalizes interactivity across the pools a frontend uses.)

[DLB (’26)](https://arxiv.org/pdf/2609.21079) extends this idea to LLM inference in particular and also adds a network latency term. Each request enters at the nearest datacenter *i*, and the router selects an eligible serving pool *j* using one of several cost functions, including the gradient-based cost 1/μ′<sub>j</sub>(N<sub>j</sub>) + 2τ<sub>ij</sub>, where 2τ<sub>ij</sub> is the round-trip network latency (RTT).

This provides for a pretty reasonable low-coordination way to route traffic between multiple heterogeneous serving pools, without needing to correctly tune or model each aspect of their systems exactly. Local routers can simply predict the processing-rate derivative.

[![](https://substackcdn.com/image/fetch/$s_!CV32!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdd8568f6-f20e-42f0-946b-e701f8a418d3_1972x664.png)](https://substackcdn.com/image/fetch/$s_!CV32!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdd8568f6-f20e-42f0-946b-e701f8a418d3_1972x664.png)

*Source: [Google DLB, Figure 5](https://arxiv.org/html/2609.21079v1#S4.F5).*

### Scaling across regions

Having global routing respond quickly to requests is great, but this operates at the *short time horizon* where capacity is fixed. It doesn’t actually answer the *long time horizon* question of how to actually scale capacity across regions.

To my knowledge this is an open question, and I haven’t found much in the way of writing about this online. But I’ll describe some related ideas and techniques.

[How we rebuilt provider routing for better, faster inference (’26)](https://openrouter.ai/blog/announcements/how-we-rebuilt-provider-routing/) describes OpenRouter’s approach to routing across multiple model providers, which is effectively an adversarial black-box routing problem. OpenRouter has various service tiers (fast, correct) and constraints (ZDR, European governance); they use this along with historical metrics to produce a weighted “cost” for each provider under their umbrella. For instance, errors are folded in as one part of “routing cost.” Providers meeting the cost envelope get the lion’s share of traffic, but all providers get some amount of traffic determined by exponential falloff. This lets them naturally achieve GMSR-like results, while incorporating signals like error rate and quality.

Most providers behind OpenRouter likely need to have autoscaling and traffic control of their own to determine how they handle load. In this case, OpenRouter effectively acts as a global router, and individual providers with a single serving pool would autoscale that independently. You could imagine building a similar system for internal routing with this extra “cost” knob!

[Dynamo ModelExpress](https://github.com/ai-dynamo/modelexpress) is an Nvidia library that hooks into inference engines, allowing them to load model weights over Infiniband from other replicas on the same serving pool. (This is nontrivial – it handles parallelism and layouts.) Model weight loading is a big part of cold starts, so this can help make scaling more reactive (rather than predictive). [R-Fork](https://lmsysorg.mintlify.app/docs/advanced_features/rfork) is an approach in the same vein for SGLang.

Some inference providers publish their methodology for selecting hardware, such as [How to Deploy Your Model](https://github.com/sailresearchco/htdym) from Sail Research. However, these guides are still limited by using theoretical hardware numbers without taking into account *achievable* utilization from actual kernels. There’s a tradeoff between accuracy and measurement cost.

## Model routing

This has all been infra for serving a single model so far. What about routing *between* models with various specialties to improve performance-per-cost and response speed? The router behind a hybrid product can send routine work to a cheaper model and save a stronger one for the hard parts. For an agent, that decision depends on what happened in the previous turns. Switching models halfway through a session can turn a long, discounted cache hit into a fresh prefill.

[RouteLLM (ICLR ‘25)](https://arxiv.org/abs/2406.18665) is an early paper with a simple formulation of this idea. It learns from human preference data which prompts benefit from a stronger model. Given a pair of models, one stronger and one weaker, the training objective is to estimate the extent to which the stronger model produces a better response than the weaker one, conditioned on the input message.

Each request runs the classifier and uses a threshold to determine whether to use the strong or cheap model. Tune that threshold, and you can measure a cost–quality curve on various simple evals (MMLU, GSM8K).

This doesn’t address the problem of agentic inference very well though, where you have hundreds of requests per session (one for each tool call and turn) and might want to hand off certain parts of the session, or subagents, to the weaker model. More importantly, it doesn’t take into account the *dependent* *context* shared earlier in the conversation in a coherent way.

[OpenRouter Auto](https://openrouter.ai/blog/announcements/auto-and-auto-code-routers/) is a more recent system with a similar request-level approach. On each request, it runs a cheap classifier (i.e., [Jev](https://en.wikipedia.org/wiki/Jev_\(AI_model\))) to bucket your request into various hand-picked categories (e.g., “debugging” or “tool use”) and assigns an estimated difficulty. It then sends the request to a weighted mix of models based on price and relevant benchmarks to that category. Although it’s hard to provide guarantees to users about quality, they let you view a breakdown of what the oracle decided.

[![Live routing section of the Auto Router model page: a bar chart of requests in the past day by model with Agentic and Non-agentic tabs and cost tier filters, a share-of-requests list led by GPT-6.1 Sol at 33.8%, and a stacked area chart of the current routing mix for all tasks from trivial to extreme difficulty.](https://substackcdn.com/image/fetch/$s_!SCMB!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe41d775a-0b1f-4374-a767-6707f4fd9bf7_1249x802.png)](https://substackcdn.com/image/fetch/$s_!SCMB!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe41d775a-0b1f-4374-a767-6707f4fd9bf7_1249x802.png)

Source: [OpenRouter, 2026](https://openrouter.ai/blog/announcements/auto-and-auto-code-routers/)

Note that they do allow switching between models during a session if a threshold is reached, or during a harder follow-up turn, the router can raise the current model’s reasoning effort. **Changing the reasoning effort will invalidate the KV cache for almost all models**, so their router likely needs to make a bit of a cost tradeoff here between prompt caching and responsiveness.

[Devin Fusion](https://cognition.com/blog/devin-fusion) uses a frontier model to lead the task and delegates routine work to a cheaper sidekick with its own cached context. Lightweight classifiers flag when a different model might do better mid-session. Cognition makes those switches at context compaction, when the rewritten prompt would already need a fresh prefill. It’s probably the best way to really do model routing—at the higher-level product/harness, which has control over subagents and context compaction.

[Router by Ramp](https://ramp.com/blog/router-launch/) lets teams rank models on a weighted set of benchmarks and test candidate models on a sample of production traffic before switching. Its NVIDIA Switchyard integration routes individual coding-agent turns, so an agent can use a cheaper model for routine steps and escalate when it gets stuck. This is more of a general competitor to OpenRouter, and all of their adaptive routing strategies are currently listed as “Beta,” likely still under development.

[Plato’s Key](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) shows that a simple rotation (i.e., semi-orthogonal map) and rescaling can make a hidden state from one LLM usable by another. In factual recall tests across 20 model pairs, the swap made the receiving model produce the donor’s answer 41% of the time at the median. If this generalizes to longer contexts, a model switch between turns could reuse some of the work the first model already did.

It’s still too early to tell whether the cost of training these mappings and dealing with quality degradation is worth the cost, especially with alternatives like using models for individual subagents, but people will continue exploring the idea.[^7]

## Security

Sensitive information often gets sent to LLMs these days! There have been many security incidents ([example 1](https://www.notion.com/security/advisories/security-incident-involving-a-third-party-ai-vendor), [example 2](https://cursor.com/blog/security-incident-update), [example 3](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/), [example 4](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026), [example 5](https://www.primeintellect.ai/security/advisories/deepseek-v4-1-flash-model-substitution)). The router is a trusted entity that processes user data—it needs to know who can reuse a prefix, where a request can run, and what state can outlive it. If a gateway can choose the model, there’s also a question of how the caller can verify which model actually ran.

[Prefix cache isolation](https://docs.vllm.ai/en/latest/design/prefix_caching/#cache-isolation-for-security) addresses the fact that a warm prefix changes response timing, which can reveal information about other tenants’ activity. Most inference engines allow you to mix a `cache_salt` into the first block’s hash. Later blocks inherit it through the hash chain, so the gateway can scope prefix reuse to a tenant or trust group.

[Anthropic’s prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#data-retention) give an example of how prefix caching can coexist with zero data retention. Anthropic documents prompt caching as ZDR-eligible and keeps KV tensors and hashes in memory with a five-minute or one-hour cache lifetime. Where the state lives, how long it lasts, and who can reuse it are separate properties.

[Progress on provable inference for large language models](https://www.anthropic.com/research/provable-inference) describes FlashProve, a prototype that lets a provider commit to model weights and prove that selected output tokens match the model’s greedy decoding without revealing the weights. That gives a client a way to audit model substitution. The reported Llama 4 Maverick experiment took roughly 70–95× the GPU time of ordinary inference.

## Multimodal inference

So far we’ve only discussed the common inference shape of (text, image) -> (text). There are use cases for multimodal inference - image, audio and video generation, real-time / live duplex models, world simulation, and creative editing tools.

[vLLM-Omni](https://arxiv.org/abs/2602.02204) and [SGLang-Omni](https://sgl-project.github.io/sglang-omni/) represent multimodal generation as a graph with separate batching and GPU allocation per stage. A speech model can chain text generation, audio-token generation, and a vocoder. A visual model can use a diffusion engine as one of its stages.

[![vllm-omni-arch](https://substackcdn.com/image/fetch/$s_!7Fgg!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe30aba23-8e45-4094-9a74-241c37eafb67_1757x895.png)](https://substackcdn.com/image/fetch/$s_!7Fgg!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe30aba23-8e45-4094-9a74-241c37eafb67_1757x895.png)

A pipeline of multimodal request processing stages. Source: [vLLM-Omni](https://docs.vllm.ai/projects/vllm-omni/en/latest/)

The main mental model for these multimodal engines is that they’re organizing a *pipeline* of different stages for hybrid systems. For example, most [realtime models](https://developers.openai.com/api/docs/guides/realtime) will combine at least a few phases: speech-to-text (if audio input is not supported), thinking (autoregressive text), audio synthesis, and image/video generation (a diffusion model).[^8]

These are different model architectures with different batching stories—continuous batching and KV cache do not apply in the same way to diffusion heads!

The “Omni” engines typically wrap their base LLM inference engine counterparts, which are usually the most expensive and heavily optimized part of the pipeline. Then they allow you to statically place other models like ViT, ASR, and diffusion onto different GPUs in your system, as long as they fit into memory. Then they schedule work onto the various pieces while keeping all parts of the pipeline fed.

Currently these engines still require a lot of manual tuning. For instance, if the components don’t fit into GPU memory, you can ask either of these engines to offload entire models (often by layer, asynchronous prefetch) to host DRAM between stages.

There’s a nontrivial scheduling problem: if you have a backlog of requests at one part of the pipeline (e.g., image processing), how many should you run through before swapping its weights out for the text component? Maybe the cost is negligible, or maybe the cost is too expensive and you should just put them on separate GPUs. The answer depends on architecture, traffic, latency requirements, and hardware.

## Future work

Many engineers and researchers have invested a lot of time in inference routing recently. Most of the work reviewed in this post has been from the past 6 months!

We’re still missing a true understanding of inference performance – oftentimes people will misunderstand benchmark numbers, especially around speculative decoding. And the engines themselves are very complex.

As organizations advance toward the frontier of efficient inference and better model architectures, including ones with [DRAM-offloaded experts](https://www.lmsys.org/blog/2026-12-02-paged-experts), [predictive](https://github.com/MiniMax-AI/MFlashKV) [offloaded](https://www.lmsys.org/blog/2026-04-10-sglang-hisparse/) sparse attention, and other various complexities, routing will also need to adapt.

Inference engines and kernels are open-source. We need the router and KV cache system to turn compute into tokens. That’s how people see the benefits of AI research in the models they use.

---

∙

[4 Restacks](https://substack.com/note/p-228023301/restacks?utm_source=substack&utm_content=facepile-restacks)

[^1]: There are also newer APIs like `/v1/responses` and `/v1/messages` preferred by OpenAI and Anthropic, respectively. But `/v1/chat/completions` remains common.

[^2]: A simplification: Actually, even high-concurrency decode is memory-bound at long-context, since the GPU needs to “suck up” all of the KV cache into registers on each step. And there are other factors: low-batch size decode is also slowed down by kernel launch overheads; medium batch sizes (~2-64) gradually increase active MoE weight load. Some of this is mitigated by techniques like PDL, aggressive kernel fusion and overlap (*megakernels*).

[^3]: With CUDA graphs, low CPU overhead, well-behaved kernels, etc.

[^4]: Parallelisms get much deeper and depend heavily on kernel and inference engine support, for instance [this recent PR (arbitrarily selected)](https://github.com/sgl-project/sglang/pull/50843) adds a lever to run KDA layers as TP but MLA layers as DPA.

[^5]: Technically fp8 can refer to the E5M2 floating-point format as well, which has more dynamic range. I think originally Nvidia wanted to use this for gradients. Anyway, in practice everyone uses E4M3 now, and E5M2 does not exist.

[^6]: For a paper on EPD disaggregation in practice, see [ModServe (SoCC ’25)](https://www.microsoft.com/en-us/research/publication/towards-efficient-large-multimodal-model-serving/), which describes a system from Microsoft that reduces tail latencies for requests with many image inputs.

[^7]: As was mentioned earlier, KV cache *also* gets invalidated when you switch reasoning effort… so maybe we need a Plato’s Key for switching between low and high effort as well!

[^8]: Some recent real-time models are natively speech-to-speech and have fewer pipeline stages. But they can still have staged work — for instance, [Thinking Machines](https://thinkingmachines.ai/blog/interaction-models/) described an extra [flow decoding head](https://arxiv.org/abs/2210.02747) jointly trained with the transformer.