---
type: concept
created: 2026-05-21
updated: 2026-12-31
tags:
  - concept
  - machine-learning
  - system-design
  - scale
source_ids:
  - src-2026-05-21-bytebytego-batch
  - src-2026-05-28-bytebytego-airtable-search
  - src-2026-05-28-doordash-llm-judge
  - src-2026-06-02-dwarkesh-reiner-pope-flashcards
  - src-2026-06-02-bytebytego-doordash-testing-system
  - src-2026-05-29-braintrust-multi-turn-scoring
  - src-2026-06-05-systemdesign42-system-design-academy
  - src-2026-07-03-bytebytego-openai-voice
  - src-2026-08-12-bytebytego-semantic-feed-retrieval
  - src-2026-07-17-netflix-in-house-llm-serving
  - src-2026-09-13-ranganathan-gke-inference-gateway
  - src-2026-09-13-sumit-scaling-distributed-systems
  - src-2026-10-04-ben-tovim-ai21-kueue-gpu-fleet
  - src-2026-10-02-epoch-agent-population
  - src-2026-10-08-bytebytego-netflix-genrec
  - src-2026-10-15-netflix-reliable-gpu-compute
  - src-2026-11-02-anil-compute-islands
  - src-2026-10-31-william-morgan-kinference-benchmarks
  - src-2026-11-18-meta-ads-technique-propagation
  - src-2026-11-25-vinod-kv-cache-aware-routing-reproduction
  - src-2026-11-24-bytebytego-doordash-dispatch
  - src-2026-12-11-cruz-opik-trace-storage
  - src-2026-12-31-bytebytego-doordash-store-ranking-transformer
  - src-2026-12-25-deepseek-3fs
status: active
---

# ML Systems at Scale

Production ML systems stop looking like isolated models and start looking like multi-stage serving pipelines. Across Netflix, Snap, Amazon, and Instacart, the winning pattern is consistent: retrieve or generate a manageable candidate set, enrich it with features or knowledge, score it under a strict latency budget, and keep the expensive work off the synchronous user path whenever possible.

## Shared serving shape

A common production decomposition appears across all four systems:

1. **Candidate generation / retrieval** narrows a huge corpus quickly.
2. **Feature or knowledge enrichment** attaches the context needed for more expensive reasoning.
3. **Ranking or final retrieval** applies heavier models or more precise search.
4. **Caching, feedback, or refresh loops** keep the system economically sustainable.

Snap makes this explicit through retrieval then ranking inside Bento. Netflix does the same structurally by persisting raw annotations, fusing them offline, then serving hybrid search over fused buckets. Instacart combines keyword and ANN retrieval before downstream ranking. Amazon precomputes commonsense edges and then serves them through COSMO-LM, a feature store, and a cache instead of invoking giant models on every request.

## Data locality matters more than model elegance

At scale, latency often comes from moving data around rather than from the model itself.

- Snap cut inference cost by splitting **embedding lookups to CPU** and **dense math to GPU**, then reduced latency further by shipping feature data as raw bytes with optimized Protobuf handling.
- Instacart roughly doubled search speed by moving joins and filtering into Postgres: **bring the compute to the data**.
- Amazon’s two-tier cache exists because even a good smaller model is too expensive to run synchronously for every search.
- Netflix accepts offline fusion delay so that cross-modal intersection work never blocks ingestion or interactive search.
- The Reiner Pope flashcards show the same locality law at cluster scale: an MoE layer naturally fits within one NVLink-connected rack because expert routing is all-to-all, while cross-rack bandwidth turns the same pattern into a bottleneck.

This is the practical face of ML systems engineering: placement of data and computation often dominates algorithm choice.

## Embeddings are the common substrate

The surface tasks differ, but embeddings show up everywhere:

- Netflix stores scene embeddings to support semantic video search.
- Snap relies on embedding-heavy ranking models and ANN-style retrieval services for large corpora.
- Amazon uses embeddings to filter out generated commonsense statements that are just paraphrases of the original query or product text.
- Instacart uses vector search to recover intent for vague grocery queries such as “healthy foods.”
- Airtable's Omni search layer stores per-base embeddings in self-hosted Milvus because the vectors are about 10x the size of the source rows and need dedicated ANN infrastructure.

Even when systems are not called “RAG,” they increasingly operate like retrieval systems over learned representations.

## Hybrid retrieval is the default, not the exception

Pure keyword and pure vector search both lose important signal.

- Netflix needs exact matching for named entities like characters, but semantic retrieval for settings and scene meaning.
- Instacart needs exact matching for precise product queries and ANN retrieval for intent-heavy search.
- Amazon needs symbolic knowledge-graph edges plus model-generated commonsense features.

The durable pattern is **hybrid retrieval**: lexical constraints for precision, learned representations for recall, and domain filters to keep results operationally relevant.

## Recommendation systems need world knowledge

Amazon’s COSMO shows a limit of classic recommendation systems: product attributes and collaborative signals do not fully capture *why* people want something. Commonsense relations such as audience, location, event, or function become missing retrieval features. That pushes production recommenders toward richer knowledge layers, whether those layers are explicit graphs, cached model outputs, or engineered features.

Snap’s ranking stack reaches a similar conclusion from another direction. The system is not just predicting relevance; it is serving an evolving approximation of user intent under freshness, cost, and experimentation pressure.

## Freshness, throughput, and precision trade against each other

These systems repeatedly make explicit trade-offs:

- Netflix chooses **offline fusion** over instant multimodal freshness.
- Snap balances smaller models, cheaper compute, and faster iteration against ever-growing model size and traffic.
- Amazon refreshes COSMO daily, accepting weaker real-time adaptability in exchange for predictable serving economics.
- Instacart consolidates into Postgres/pgvector for simpler filtering and recall, but acknowledges scale ceilings for very large vector indexes.
- Reiner Pope’s flashcards sharpen the training-side version of the same tradeoff: pipeline parallelism reduces some placement pressure but introduces bubbles, weak KV-cache savings at long context, and even model-architecture constraints that slow research iteration.

There is no universally best architecture; there are only architectures that fit the workload and the operational budget.

Airtable's Omni search layer sharpens that point. One partition per customer base simplified isolation and deletion, but only remained manageable because Airtable capped Milvus at 400 collections × 1,000 partitions, chose memory-hungry HNSW to hit sub-500 ms p99 latency with 99%+ recall, and then used hot/cold unloading so idle tenants did not consume RAM continuously.

## Evaluation infrastructure is production infrastructure

Serving stacks are only half of the story. [[DoorDash - LLM-as-a-Judge for Search Evaluation]] shows that once search quality depends on compositional natural-language intent, the evaluation loop itself becomes a system component. Explicit rubrics, adjudicated golden sets, and a calibrated [[LLM-as-a-Judge]] can be run daily for monitoring and PR guardrails, replacing slower human-only review cycles.

That is a production-systems lesson, not just an evaluation anecdote: if quality measurement cannot keep up with model and ranking changes, the rest of the stack loses its feedback loop.

The newer [[ByteByteGo - How DoorDash Built a Testing System to Evaluate LLMs]] source pushes the same lesson into chatbot development. There, evaluation infrastructure includes an offline customer simulator, transcript-derived scenarios, realistic mock backend state, binary trace-level LLM judges, and a release-gating pass-rate target. The system is not just scoring outcomes after the fact; it is actively shaping how quickly the product can improve.

[[Braintrust - How to evaluate multi-turn conversations]] complements that pattern with the lower-level mechanics of trace instrumentation and online scoring: group turns into one conversation object, score both turns and traces, and aggregate failures with clustering rather than relying on manual spot checks.

## Real-time media transport is the same locality problem

[[ByteByteGo - How OpenAI Delivers Low-Latency Voice AI]] extends this page from *serving predictions* to *serving a live media stream*, and the same laws apply. OpenAI runs WebRTC voice for 900M weekly users, but WebRTC assumes stable server IPs/ports while Kubernetes treats addresses as disposable — causing port exhaustion and state stickiness. Their answer splits a **stateless edge relay** (protocol-aware packet routing, tiny public footprint, placed geographically close to the user) from a **stateful transceiver** (owns ICE/DTLS/SRTP and the session lifecycle). Two patterns rhyme with the rest of this page:

- **Read what the protocol already carries.** Rather than a hot-path database lookup, the relay routes the first packet by decoding routing metadata OpenAI encodes into the **ICE ufrag** — the media-transport version of "bring the compute to the data" / avoid an extra dependency on the critical path.
- **Place work near the user.** Global Relay ingress points and Cloudflare geo-steering shorten the first hop, while the session stays anchored to one transceiver for its lifetime — the freshness/latency/placement tradeoff seen across Netflix, Snap, and Instacart, now for real-time audio.

The design is deliberately mundane where it can be (userspace Go, `SO_REUSEPORT`, thread pinning) and is optimised for overwhelmingly 1:1 sessions, which is why it skips the multiparty-oriented SFU. It is the transport half of the [[Real-Time Voice AI]] concept.

## Why this matters for AI infrastructure

These examples show that “ML at scale” is really a systems-discipline question. The model is only one component inside a broader architecture of stores, indexes, filters, ranking stages, caches, feedback loops, and evaluation infrastructure. That same architecture vocabulary also underlies [[Search-Augmented Language Models]] and many forms of [[Retrieval-Augmented Generation]], even when the end product is not a chatbot.

## Semantic feed retrieval

[[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]] adds three recommendation architectures to the same serving map: LinkedIn's unified dual encoder, Meta's specialized ranking funnel, and YouTube's generative semantic-ID retriever. All shift candidate generation toward meaning, but make different choices about consolidation, objective control, index storage, and invalid outputs. See [[Semantic Recommendation Systems]].

## System Design Academy case studies

[[systemdesign42 - System Design Academy]] adds the most comprehensive case study index currently in this vault — 60+ real company architectures that illustrate production ML system patterns in detail. Notable entries relevant to this page:

- **Netflix** (chaos engineering, microservices failures) — confirms the fault isolation and experimentation-culture patterns described above.
- **Amazon S3** (11-nines durability, strong consistency) — shows how storage reliability guarantees compound with retrieval and serving architecture.
- **Cloudflare** (55M RPS / 15 Postgres clusters) — extreme-scale serving from minimal relational infrastructure via query partitioning.
- **Meta** (99.99999999% cache consistency) — consistency-at-scale patterns complementing the embedding and hybrid retrieval discussion.
- **Stripe** (rate limiting, idempotent APIs) — payment and API infrastructure patterns for systems that combine ML with strict financial correctness requirements.
- **Shopify** (32M RPM flash sales, modular monolith) — the modular monolith pattern as an alternative architecture to the microservices default.

The case study index is most valuable as a **reference map** rather than a source of new conceptual claims. When a concrete architecture is needed for any of the 60+ companies listed, the index points to the relevant newsletter article.

## The model as a versioned dependency

[[Netflix - In-House LLM Serving]] frames internal model serving as an artifact-management and
API-evolution problem rather than a modelling one. Version-pinned deployments and explicit
compatibility boundaries exist so that changing a model or its API cannot silently break downstream
consumers; an FSx-based model cache removes repeated download overhead at worker startup.

This is the familiar shape of a shared internal platform. Once many teams depend on one serving
layer, the model acquires the obligations of any versioned dependency — a compatibility contract, a
deprecation path, and a rollback story — and those obligations, rather than inference performance,
set the pace at which the platform can change.

Netflix also restores a metric surface lost at an integration boundary: Triton's bridge exposed
only **9 of more than 40 vLLM metrics**, so a proxy combines the two systems' telemetry.
The October 9 integration corrects this page's earlier interpretation as deliberate metric
curation; the source describes restoring visibility, not choosing fewer signals.
See [[Inference Serving Engines]] and [[Serving Benchmarks and Goodput]].

## Generic scaling primitives become workload-aware policies

[[Sumit K - Scaling Simplified]] supplies the conventional vocabulary: scale up, scale out, combine
both, then add load balancing, caching, sharding, and asynchronous work as the bottleneck demands.
Its most useful distinction is **performance versus scalability** — a service can be fast for
**100 users** and fail at **10,000**. The article is introductory and provides no capacity model or
evidence for the title's "millions."

[[Rahul Ranganathan - Inference Gateway on GKE]] shows what changes when the workload is LLM
inference. Round robin and IP stickiness do not observe queue depth, prefix-cache locality, loaded
LoRA adapters, or request criticality. The generic primitive is still a load balancer, but its
policy becomes model-aware and may deliberately shed low-priority work.

Together the sources support a systems rule: **scaling patterns are nouns; workload signals choose
the policy.** Horizontal replicas do not produce useful scale until routing understands the scarce
state and the service-level objective.

## The rule, measured once

[[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]] measures the cost of
a generic primitive on LLM traffic. A Kubernetes Service through kube-proxy picks a random pod per
connection. A cache- and queue-aware router in front of three vLLM replicas (an identical second
pool served the Service arm) served about **7.4×** the peak goodput on a shared-prefix workload and
about **3.5×** on multiturn. The random arm never met either latency SLO at any tested concurrency;
its best attainment was **70%** and **76%**, at concurrency 4.

That supports the rule above: horizontal replicas do not produce useful scale until routing understands
the scarce state. Here the scarce state is which replica holds which prefix. The evidence is a
vendor's test of its own product against Kubernetes' default rather than against another workload-aware
policy, so it shows that workload awareness matters, not which implementation is best.

## The rule, measured again, with its ceiling

[[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]] reran that benchmark independently on one shared node and reproduced
the direction: peak goodput rose **4.1×** on multiturn (blog 3.5×) and **2.9×** on shared-prefix (blog
7.4×). Two findings refine the rule. First, workload-aware routing is capped by the capacity of the
scarce state. The shared-prefix working set was about 101% of the pool's KV cache, so the router had
little locality left to exploit. Second, the policy stops helping past saturation. At concurrency 32
both arms served the same throughput, and the cache-aware arm met the SLO less often than random
routing. The author's lesson is to operate below the knee, with admission control or autoscaling, so
the routing policy needs a capacity plan beside it. A pool-size sweep gives the cleanest support for
the rule itself: with one replica per pool there is no routing choice and no significant gain, and
the gain rises as replicas are added. The baseline is still random routing, and the results are
self-reported.

## When orders are coupled, adding servers moves the bottleneck

[[ByteByteGo - DoorDash Dispatch - Building a Lightning-Fast Delivery System]] shows the same rule
outside LLM serving. DoorDash's dispatch engine keeps matching orders to drivers while orders,
driver positions and prep times change. Its monolith's key algorithms grew roughly quadratically,
and peak demand reached "nearly four times" its processing capacity. Horizontal replicas alone would
not help, because nearby orders are coupled: two orders that could share a trip may land on
different workers, two workers may pick the same driver, and the coordinator that splits and merges
the work can become the new bottleneck if it is overloaded.

The redesign separates a stateful coordinator tier from a stateless compute tier, sends each worker
only a self-contained local payload, partitions the problem geographically, and reconciles results
across partition boundaries. Model serving follows the locality rule: frequent evaluations run
inside the workers with ONNX Runtime, and heavier, less frequent policy evaluations go to isolated
remote clusters. Rollout went through shadow testing, then production switchback experiments.
DoorDash reports **10×** processing scale, more than **99.96%** of runs under **20 seconds** and
more than **99.99%** availability during Super Bowl spikes. These are relayed secondhand by
ByteByteGo with no quantified baselines, no decision-quality metric and no switchback results. The
scarce state here is the coupling between nearby orders and drivers rather than cached prefixes, but
the lesson matches the routing results above: the partition must follow the workload's dependencies,
and something must still pay for what crosses partition boundaries.

## Capacity must survive placement, policy, and service requirements

[[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]] shows the cluster-level distinction:
historical quota allocation, preemption fairness, and feasible topology can prevent ostensibly free
GPUs from serving a queued job. In the reported shared GKE fleet, fragmentation fell **15% to 8%**
and hero-job starvation **72 to 12 hours**. These are first-party operational before/after figures,
not faster model training or proof of a universally optimal utilization target.

[[Jason Li - How Many AI Agents Could We Run]] makes the analogous supply-to-service conversion at
a global scale. Shipped HBM becomes GPU equivalents only under deployment and technology-uplift
assumptions; concurrent sessions then depend on model, per-user latency target, and cost assumptions.
Its central closed-model estimate for eventual deployment of hardware associated with
**2025-2027 shipments** is **50-101 million sessions**, assuming a **2x per-GB HBM4/4E uplift**,
full allocation, **$30 per active agent-hour**, **$5 per GB300 GPU-hour**,
and a **5-10x API-revenue/reference-serving-cost ratio**.

Epoch's separate **20% effective-use scenario** is **40% allocation times 50% utilization**,
not two independent discounts to apply again. Its **$2.6-5.3 trillion annual figure** is
API-equivalent spending at that use level, not provider break-even revenue or a demand forecast.
Across both sources, raw supply, allocatable capacity, delivered goodput, and useful work are
distinct system quantities.

## Allocatable capacity must also be fit capacity

[[Netflix - Reliable GPU Compute for Training and Inference]] inserts a step into that chain. Between
"allocatable" and "delivered goodput" sits "fit to use": a machine can pass cloud instance checks and
answer driver queries while a GPU faults under load, a network adapter runs short of links, or a health
check has silently stopped running. Netflix's response is a closed loop of node conditions, graded
automatic remediation, allocation-time collective tests, and objectives split by cause, applied the
same way whether work arrives through its batch scheduler, Kueue, or Ray. Its first-party results —
**>99.95%** GPU-node availability and job success from **~98% to above 99.5%** — come without a window
or fleet size.

Read with the AI21 account above, scheduling and health are separate controls: admission and topology
rules decide whether a feasible slot exists, and health checks decide whether that slot's hardware
should be trusted. This is also a fourth Netflix system in the vault, distinct from footage search,
LLM serving, and GenRec. See [[GPU Fleet Reliability]].

## Catalog ranking can share an LLM foundation without sharing a chat interface

[[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]] adds GenRec alongside the
earlier footage-search and serving-platform cases. A relatively stable domain-adapted foundation
supports more frequent ranking post-training. A verbalizer selects member context, and a learned
head scores the catalog or supplied candidates after one LLM pass, with no autoregressive list.

This qualifies the common retrieval-then-ranking shape above: an explicitly bounded catalog can
be scored directly, while input selection and catalog maintenance remain systems work.
The account reports an approximately 10%-traffic, four-week A/B test with **0.115%** improvement
in a short-term homepage metric and **0.006%** in a long-term core metric, both called significant
by Netflix. Unnamed metric definitions and absent confidence intervals limit what those figures
establish; they are not general retention estimates or an ablation of the architecture.

## Capacity can be stranded by its shape, not only by its health

[[Rohan Anil - The Hitchhiker's Guide to Training on Compute Islands]] adds a step before the chain
above of raw supply, allocatable capacity, delivered goodput, and useful work: raw supply first has
to be powered. The post argues that power, grid equipment, and land, not chips, bind accelerated
compute "until 2028". It cites a Goldman Sachs expectation that only **50–60%** of scheduled US
capacity for the next one to two years comes online on time, against a historical rate of about
**72%**, and notes that a site under **20 MW** often plugs into the grid already there. The result
is a market of scattered clusters sold in tiers: committed multiyear contracts, reservable capacity
from a single node to hundreds of GPUs, and spot or resale capacity.

The author separates that physical problem, which software cannot fix, from an architectural one it
can: a frontier training job written for one uniform cluster cannot use capacity that arrives in
pieces, on mixed accelerators, under different contracts. In this page's vocabulary, such capacity
can be allocatable and healthy yet unusable by a given job, much as the ostensibly free GPUs in the
AI21 account above could not serve a queued job. The proposed remedy is a training method that is
fungible across islands, measured by training goodput and final model quality. The market figures
are the author's summaries of third-party sources, and the supporting case study is first-party; see
[[Distributed Training Parallelism]].

## Agents as schedulers for a training fleet

[[Rahul Suresh et al - How Meta Uses AI Agents to Scale ML Innovations Across Ads Ranking Models]]
treats compute allocation across agent-driven training work as "a global optimization problem", and
says it is "where we are currently investing". Agents monitor "hundreds of concurrent jobs", rank them
"by revenue importance, technique potential, and deadline proximity", and reclaim capacity from
stalled or low-value runs. They also cut the cost of each job by drawing on "millions of prior training
runs" to start from likely configurations, narrow the search each round, and stop weak experiments
early. Meta reports "a median 4x reduction in training compute across select combinations" and "an
estimated $45M+ in compute savings by the end of the year". Both are first-party; the first is a
median over an undescribed selection and the second a projection. No scheduler design or utilisation
figure is given.

## A trace store partitioned by time and project

[[Andres Cruz - Rebuilding Opik Trace Storage]]

Opik located a project’s traces and spans on the same shard while tiering by recency. The two choices
solve different problems: local joins and SSD cost. About 99% of queries touching older weeks were served
entirely from SSD cache. Fewer than one in a thousand queries overall fetched data from object storage;
that is a cache-miss measure, not the fraction of queries that needed older data.

## Change the data path before comparing models

[[ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First]] describes DoorDash rebuilding attribution records as ordered click and conversion histories
before adding a Transformer to the existing ranker. The historical aggregates had already discarded
information the new layer needed. The reported serving optimizations include smaller embedding
tables, but no latency figures.

[[DeepSeek - Fire-Flyer File System 3FS]] illustrates how much the access pattern matters even within one company. DeepSeek's 240-node
training-side cluster shows periodic checkpoint writes. A different 300-node installation serves
inference KV data, with average aggregate reads of 6.3 TiB/s over a day. They are not
before-and-after configurations. Sizing one from the other's peak would obscure the workload it has
to serve.

## Related pages

- [[Netflix - Reliable GPU Compute for Training and Inference]]
- [[GPU Fleet Reliability]]
- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[Netflix]]
- [[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]]
- [[Jason Li - How Many AI Agents Could We Run]]
- [[Model Factory]]
- [[Epoch AI]]
- [[Serving Benchmarks and Goodput]]

- [[Netflix - In-House LLM Serving]]
- [[systemdesign42 - System Design Academy]]
- [[ByteByteGo - System Design and AI at Scale (May 2026 Batch)]]
- [[ByteByteGo - How Airtable Built the Search Layer]]
- [[ByteByteGo - How OpenAI Delivers Low-Latency Voice AI]]
- [[Real-Time Voice AI]]
- [[DoorDash - LLM-as-a-Judge for Search Evaluation]]
- [[ByteByteGo - How DoorDash Built a Testing System to Evaluate LLMs]]
- [[Braintrust - How to evaluate multi-turn conversations]]
- [[Dwarkesh Patel - Reiner Pope Flashcards]]
- [[LLM-as-a-Judge]]
- [[Multi-Turn Evaluation]]
- [[AI Accelerator Architecture]]
- [[ByteByteGo]]
- [[Search-Augmented Language Models]]
- [[Retrieval-Augmented Generation]]
- [[AI Knowledge Base Overview]]
- [[Semantic Recommendation Systems]]
- [[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]]
- [[Sumit K - Scaling Simplified]]
- [[Rahul Ranganathan - Inference Gateway on GKE]]
- [[Google Cloud]]
- [[Rohan Anil - The Hitchhiker's Guide to Training on Compute Islands]]
- [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]]
- [[Rahul Suresh et al - How Meta Uses AI Agents to Scale ML Innovations Across Ads Ranking Models]]
- [[Kubernetes]]
- [[Meta]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[ByteByteGo - DoorDash Dispatch - Building a Lightning-Fast Delivery System]]
- [[DoorDash]]
- [[ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First]]
- [[DeepSeek - Fire-Flyer File System 3FS]]
