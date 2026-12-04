---
type: concept
created: 2026-07-03
updated: 2026-12-04
tags:
  - concept
  - training
  - distributed-training
  - parallelism
  - gpu
  - systems
source_ids:
  - src-2026-07-01-anastasiia-alekseeva-parallel-training
  - src-2026-06-02-dwarkesh-reiner-pope-flashcards
  - src-2026-08-24-edward-yang-parallelize-transformer
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-10-04-ben-tovim-ai21-kueue-gpu-fleet
  - src-2026-10-15-netflix-reliable-gpu-compute
  - src-2026-10-21-simpson-torchtpu
  - src-2026-11-02-anil-compute-islands
  - src-2026-11-01-xuewen-yang-parallelism-by-hand
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-13-thinking-machines-end-to-end-4-bit-training
  - src-2026-11-25-nebius-layerstream
status: active
---

# Distributed Training Parallelism

## Definition

Distributed training parallelism is the set of strategies for splitting a single model's training step across many accelerators when the model, its optimiser state, or its activations no longer fit — or no longer run fast enough — on one device. Each strategy partitions a different axis of the computation (examples, weight matrices, sequence positions, experts, or layers) and pays a different, characteristic communication cost.

## Why it matters

A frontier model is trained on trillions of tokens with parameters and optimiser state measured in terabytes; no single accelerator can hold or process that. Which parallelism axes you combine, and in what order, sets the ceiling on how large a model you can train and how efficiently the cluster runs. The recurring lesson (see [[AI Accelerator Architecture]]) is **compute versus communication**: modern GPUs already do the matrix arithmetic near peak, so the real limits are moving partial results between devices and keeping every device fed.

## The one invariant: GEMM independence

[[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]] grounds the whole taxonomy in one fact: the heavy work of a network is **matrix multiplication (GEMM)**, and a matrix product exposes independence that hardware can exploit. In a [[Transformer Architecture|Transformer]] layer the parallelizable axes are:

- **Across examples** — different sequences in a batch pass through the weights independently (the data-parallel axis).
- **Across weight matrices** — each GEMM can be partitioned column- or row-wise, and attention is additionally independent across heads (the tensor-parallel axis).

A product `AB` can be read column-wise (each output column needs only its own column of `B`), row-wise (each output row needs only its own row of `A`), or as an outer-product sum over the shared inner dimension. The first two need no coordination; the third forces a summation (an all-reduce). Choosing the partition is choosing the communication cost.

## Current synthesis

- **Data parallelism** replicates the full model on every device, gives each a different batch slice, and averages gradients before the optimiser step — mathematically identical to one large-batch gradient. Its weakness is memory: every device holds the whole model *state*.
- **The optimiser state is the memory villain.** Mixed-precision Adam costs **16 bytes/parameter** (2 fp16 weight + 2 fp16 gradient + 12 optimiser: fp32 master weight + two moment estimates). A 70B model therefore needs >1 TB of state per device if replicated, and 12 of the 16 bytes are optimiser state.
- **FSDP / ZeRO** shard that state (parameters, gradients, optimiser) across devices instead of copying it, so per-device memory falls roughly proportionally to the device count. Each device holds only its shard and the group **all-gathers** the full weight tensor on demand just before a layer, then discards the non-local parts. This cuts memory but not per-layer compute — every device still runs the full GEMM for its reconstructed weights. (ZeRO: Rajbhandari 2020; PyTorch FSDP: Zhao 2023.)
- **Tensor parallelism** distributes the multiplication itself. Megatron-LM (Shoeybi 2019) splits the MLP's first matrix column-wise and second row-wise so the element-wise GeLU needs no synchronisation, collapsing communication to **two all-reduces per layer in the forward pass and two in the backward** — four collectives per layer regardless of model size. Attention splits Q/K/V column-wise (each device owns whole [[Mixture of Experts|heads]]) with a row-wise output projection.
- **Sequence parallelism** removes what tensor parallelism leaves replicated. Layer norm, dropout, and residual activations (shape sequence × batch × hidden) stay duplicated on every device and dominate memory as context grows. Korthikanti (2022) shards them along the sequence dimension for free — an all-reduce equals a reduce-scatter plus all-gather, so total bandwidth is unchanged.
- **Context parallelism** handles attention over hundreds of thousands to millions of tokens, where each device otherwise needs the full sequence. **Ring Attention** (Liu, Zaharia & Abbeel 2023) streams KV blocks around a ring of devices with overlapped communication and exact online softmax; **DeepSpeed-Ulysses** (Jacobs 2023) uses all-to-all to convert sequence shards into head shards (parallelism degree capped by head count). Causal masking makes ring load-balancing non-trivial because earlier tokens attend to fewer keys.
- **Expert parallelism** is the [[Mixture of Experts|MoE]] axis: tokens must be dispatched by an all-to-all collective to whichever device holds their routed expert, then collected back — a new communication dimension layered on top of data and tensor parallelism, with expert load-balancing as the central concern.
- **Pipeline parallelism** assigns consecutive layer groups to consecutive device stages when a model is too deep for one node's tensor-parallel group. It needs only **point-to-point** communication between adjacent stages (well suited to lower-bandwidth inter-node links), divides model memory by stage count, and hides its **pipeline bubble** — idle time waiting on the previous stage — by splitting batches into micro-batches. The [[Dwarkesh Patel - Reiner Pope Flashcards]] sharpen the tradeoff: pipelining relieves weight-placement pressure but adds bubbles, gives weak relief for KV-heavy long-context work, and can even constrain model architecture.

## How the axes compose

Real frontier runs combine several axes (often called 3D or 4D parallelism): data parallelism across replicas, tensor + sequence parallelism inside a node, expert parallelism for MoE layers, and pipeline parallelism across nodes. The [[AI Accelerator Architecture|hardware topology]] decides where each boundary should sit — e.g., an MoE all-to-all wants a single NVLink-connected rack, while pipeline point-to-point tolerates slower cross-node links. The design goal is always the same: maximise multiplications running in parallel while minimising coordination.

[[Edward Z. Yang - How to Parallelize a Transformer for Training]] turns this composition problem into an interactive roofline exercise. Instead of prescribing one mesh, it estimates parameter, optimizer, gradient, and activation memory; FLOPs; collective communication; network domains; and pipeline bubbles for a specific model and cluster. The practical rule is to place communication-intensive axes such as tensor parallelism inside the fastest topology, then use sharding or pipelines to cross slower boundaries only when memory or scale requires them. The model remains an estimate: kernels, contention, load imbalance, and framework overhead still require profiling.

## The collectives and the fabric are part of the design

[[Wafer - AI Performance Engineering Resources]] adds two layers beneath this page's parallelism axes. **Megatron-LM** is the primary reference for tensor and pipeline parallelism at scale, and **NCCL** is the collective communication library whose all-reduce, all-gather, and reduce-scatter primitives every axis is ultimately expressed in — which means a parallelism strategy is partly a bet about which collective the interconnect handles well.

Below that sits the fabric itself: **NVLink/NVSwitch** inside a scale-up domain, and the emerging **UALink** and **Ultra Ethernet** specifications for scale-up and scale-out respectively. These are open standards being written now, and they decide whether the next generation's parallelism strategies are portable across vendors or locked to one. See [[NVIDIA]] on rack-scale NVLink domains and [[AI Accelerator Architecture]] on the competing stacks.

## A published parallelism configuration, and a second axis of splitting

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] gives concrete settings for a 15T-token
family trained on an NVIDIA GB200 NVL72 cluster hosted by CoreWeave — a 72-GPU NVLink domain for
intra-rack traffic over a non-blocking Fat-Tree NDR 400 Gb/s InfiniBand fabric between racks.

The notable part is how *modest* the parallelism degrees are. SFT ran on 32–128 nodes of 4×
Grace/GB200 with **TP=2, PP=1, and CP=4 or 2** — no pipeline parallelism at all, and context
parallelism carrying the load instead, because sequences are packed to 131,072 tokens. The RL stages
use tensor-parallel 2–4 with neither pipeline nor context parallelism. For 3B–30B dense models on
GB200-class hardware, a 72-GPU NVLink domain is wide enough that the elaborate 3D/4D schemes this
page describes are simply unnecessary; the interesting split is **context**, driven by sequence
length rather than by model size.

RL post-training then introduces a partitioning axis that has nothing to do with the model at all.
Generation and policy updates run on **separate GPU pools**, so the generation fleet — including live
agentic environments, container sandboxes, and browsers — stays busy instead of idling through
optimizer steps. Weights move between them via Megatron-Bridge, converting between Megatron and
Hugging Face formats. This is parallelism organized around *pipeline stages of the training
algorithm* rather than around tensors, layers, or sequence positions, and it is the arrangement that
makes asynchronous RL physically possible. See [[Agentic Reinforcement Learning]] and
[[Staged Reinforcement Learning Curriculum]].

## Parallel jobs still need coordinated admission

[[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]] adds the cluster boundary above
within-job parallelism. In AI21's reported shared GKE cluster of roughly 10,000 GPUs, a job needing
eight GPUs on one node cannot use eight idle GPUs fragmented as **1 + 1 + 4 + 2** across nodes.
Free device count is not the same as a feasible parallel placement.

Kueue's topology-aware scheduling and packing address placement; historical allocated chip-hours
inform admission fairness, while preemption fairness is a separate mechanism. None chooses tensor,
pipeline, or data parallelism for the model. The reported hero-job wait fell **72 to 12 hours**,
an **83% time-to-start reduction**, not an 83% improvement in training throughput. Measurement
windows and a controlled attribution are not supplied.

## Lockstep collectives turn a slow device into a slow job

[[Netflix - Reliable GPU Compute for Training and Inference]] adds the failure side of the collectives
above. Because ranks exchange data every step, a gang-scheduled job advances at its slowest
participant's pace and stops if one participant dies. The expensive cases are degraded rather than
dead: an Elastic Fabric Adapter with fewer links than expected keeps collectives running at a fraction
of their bandwidth, and Netflix plans to treat a GPU running ten to fifteen degrees hotter than its
peers as a fault because it paces the gang even within healthy limits. Netflix therefore validates each
allocation with a short collective run and pairwise network tests before admission, watches for a
single slow rank during the job, and makes machine loss cheap with checkpoints and elastic, retryable
workers.

The same report warns against reading collective symptoms as fabric faults. A class of NCCL timeouts
was traced to data-loading stalls at high worker counts, so retrying them as network failures would have
recycled healthy machines. A parallelism plan's communication pattern is also the surface through which
unrelated faults become visible. The reported reliability gains are first-party and unwindowed; see
[[GPU Fleet Reliability]].

## When the collective is a compiled graph node, rank agreement becomes a correctness problem

Everything above assumes the NCCL model: a collective is a runtime call, every rank issues it, and
divergent host-side control flow is tolerated as long as the calls line up.
[[Ebba Simpson - Introducing TorchTPU]] describes a stack where that assumption does not hold, which
makes it a useful contrast case rather than a TPU footnote.

On TPU, collectives are implemented at the PyTorch Process Group level and then **lowered into the
StableHLO program itself**, so communication is compiled rather than dispatched. The consequence is that
every rank must produce a *compatible graph*, and an ordinary Python branch that differs across ranks
becomes a compilation inconsistency rather than a load imbalance. TorchTPU's answers are **Skinny
Collectives**, which isolate collectives into separate modules so the surrounding graphs may differ —
reported as costing **30-40% end-to-end**, first-party and with no stated workload, hardware, or
baseline — and `@spmd_safe` plus a compilation handshake, which removes the graph break when code is
demonstrably SPMD and is described as brittle if the code is in fact MPMD. The page's existing SPMD/MPMD
vocabulary therefore acquires an enforcement mechanism: on this backend it is a compile-time contract,
not a description of a programming style.

Two further constraints change how the axes can be laid out. **One process per device is enforced**,
which forbids colocating generation and optimizer work on the same chip — the IBM Granite section above
describes separating generation and policy-update pools as a *design choice* for asynchronous
reinforcement learning; here it is a hardware requirement, and the post says RL colocation is not
supported out of the box. And `topology_aware_mesh()` turns this page's "hardware topology decides where
each boundary sits" into an API, mapping communication-intensive mesh dimensions onto high-bandwidth
**ICI** and lighter data parallelism onto **DCN**.

The weak-scaling evidence is first-party and worth recording with its configuration. Qwen3 MoE 235B at
**1,024 / 2,048 / 4,096 / 8,192 TPU v7 chips** reports **2,236 / 2,214 / 2,095 / 2,104 tokens per second
per TensorCore** at **28.8% / 28.5% / 26.9% / 27.1% MFU**, with step times of **29.3s / 29.6s / 31.3s /
31.2s** — roughly a **6% per-chip throughput loss across an eightfold scale-out**, which the post calls
near-linear. The absolute level is the part this page should keep: under 30% model-FLOPs utilization at
every point on that curve. A separate FLUX report gives per-sample step time **0.92s at 8 chips / 1 node
and 1.00s at 256 chips / 64 nodes**, while also stating a **3.01s total step time** without explaining
the relationship between the two figures.

## Across compute islands, synchronization frequency becomes a design variable

Everything above assumes one fabric fast enough for every rank to exchange data every step.
[[Rohan Anil - The Hitchhiker's Guide to Training on Compute Islands]] argues that the capacity
actually on offer increasingly arrives as "compute islands": separate clusters of a few hundred to a
few thousand GPUs, held under different providers, contracts, and accelerator generations. Its
position is to use the fast interconnect inside each island as this page describes, and to exchange
updates between islands on a slower schedule, with the optimizer codesigned around the network.

The post sorts low-communication methods into two families that map onto this page's axes.
**Data-parallel** methods (DiLoCo, DisTrO, DeMo) keep a full replica per site and cut how often and
how much replicas talk. DiLoCo treats each worker's parameter change between exchanges as a
pseudo-gradient, which a separate outer optimizer applies; DisTrO and DeMo instead compress
optimizer momentum, with their own state and aggregation rules. **Model-parallel** methods (SWARM,
Node0, Agora) split the model across machines, and the author says the families can be combined.
DiLoCo is the reference point: **8** workers matched fully synchronous training while communicating
**500×** less, at up to **400M** parameters. Later rows in the author's literature table push scale
and distance, and one is a warning: a cross-facility HPC run reached perplexity **34.7** against
**28.2** for its centralized baseline.

The case study nests the two levels. Each site trains on its own data shard with local expert
parallelism; across sites, the model is synchronized fragment by fragment, staggered across each
**50-step** window, and a late-arriving update can still be committed. That is the opposite of the
lockstep behavior in the Netflix section above, where one slow rank paces the whole gang. Three
further choices are part of the method: a Distributed Shampoo variant as the local optimizer,
stochastic rounding with error feedback on transfers, and per-step synchronization of the small MoE
routing statistics while the weights wait for the slower window. Over a **25 Gbps** link between
**160 B300** GPUs in the US and **160 GB300** GPUs in Asia, the two-site run reached about **1%**
lower bits per byte than standard training at the same compute on both of the author's evaluations.

A second experiment replaced the all-reduce itself. Eight eight-GPU cells at one site exchanged
updates pairwise in a butterfly pattern that reaches every cell in three rounds, and the post says
only that "Training quality matched the baseline".

The evidence is first-party, one run per configuration, and unablated: the comparison changes the
optimizer and the communication scheme together, and it reports no goodput, throughput, or
communication-volume figures even though the post recommends measuring training goodput. The durable
contribution is the reframing. Once the slowest link crosses an ocean rather than a rack, how often
ranks synchronize joins mesh shape as a parallelism choice.

## The axes with numbers you can check by hand

[[Xuewen Yang - Parallelism for LLM Training, with Numbers You Can Check by Hand]] works the axes above through one
case, a 27B model on H200 GPUs, with arithmetic a reader can redo. It turns several of this page's
qualitative rules into numbers.

- **Memory.** The 16-bytes-per-parameter budget gives **432 GB** of model state against **141 GB** on
  one H200. On 8 GPUs, ZeRO stages 1, 2 and 3 bring it to **148.5**, **101** and **54 GB** per GPU.
  Stages 1 and 2 add no traffic; stage 3 (the FSDP idea) moves about **1.5x** the bytes of plain data
  parallelism.
- **Activations are as large as the model state.** One 4,096-token sequence needs about **293 GB**
  with naive attention and about **51 GB** with FlashAttention. ZeRO does not help here, because
  every GPU still runs every layer.
- **Sequence parallelism is nearly free.** It uses the same bytes on the wire as tensor parallelism
  and cuts the per-layer activations left by TP8 from **13·sbh** to about **4.25·sbh**, roughly 3x
  less.
- **Causal context parallelism needs rebalancing.** Over four ring-attention ranks, causal masking
  gives them **6% / 19% / 31% / 44%** of the work. Splitting the sequence into twice as many chunks and
  pairing each early chunk with its mirror evens them out.
- **Pipeline bubbles have a formula.** (p − 1)/(m + p − 1) gives **3/7 ≈ 43%** at 4 stages and 4
  micro-batches; 8 stages need **64** micro-batches to stay under 10%.

The post's longest-sequence table adds a less obvious point. Pipeline parallelism does not buy
length, because under 1F1B scheduling the first stage holds activations for all layers.
Recomputation is "the biggest single lever" (about 8x), and across two nodes it is context
parallelism that doubles the length (about **53K** to **105K** tokens); with full recomputation it
reaches about **820K**. Even then, "Long-context training usually runs out of time before it runs
out of memory": at 310K tokens, one sequence needs about 1.5 minutes of attention compute on 8 H200s
at 40% utilization. The author gives the estimates as "good to maybe ±30%". The post covers ring
attention only, not the DeepSpeed-Ulysses variant recorded above.

## Expert parallelism measured on one cluster

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] measures what the expert-parallel axis
costs on real hardware: H100 nodes on AWS, Megatron, and a 64-expert model. Its findings sharpen
this page's placement rule.

- **Crossing nodes was expensive.** Spread over two nodes, EP16 ran **59%** below EP8 in one node.
  The two runs also differed in nodes and accumulation, so the comparison is confounded. The
  handbook's rule is to keep expert parallelism inside a node and add nodes as data-parallel
  replicas.
- **The fabric can silently fail.** Two runs that requested the EFA network still logged "Using
  network Socket" and ran about **25x** slower than EP16 on EFA. A collective library that falls back
  without an error makes the network a configuration risk as well as a bandwidth limit.
- **Overlap trades memory for speed.** Running one micro-batch's all-to-all under another's compute
  raised throughput by up to **35%** on two nodes, while rank 0 reserved 5 to 10 GB more. Full
  recomputation at micro-batch 2 cost **24%** of throughput and blocks that overlap, so the handbook
  prefers selective recomputation and offloading.
- **Dropping tokens can change the layout.** In a study it cites, capacity factor 1 without tensor
  parallelism reached **463** TFLOP/s per GPU against **392** for dropless training with tensor
  parallelism 2. The authors credit the smaller memory footprint, which allowed less model
  parallelism. The handbook still recommends dropless training by default.

Xuewen Yang describes Megatron's **parallel folding**, which gives attention and MoE layers separate
layouts over the same GPUs, and adds a trap: tensor parallelism without sequence parallelism makes
both ranks dispatch the same tokens and doubles expert work, which Megatron rejects with an error.
See [[Mixture of Experts]].

Lower precision can turn the expert-parallel axis into the bottleneck.
[[Thinking Machines - End-to-End 4-Bit Training]] reports that once its expert GEMMs moved to NVFP4,
the MoE forward pass "should theoretically have gotten about three times faster" than in MXFP8. The
GPUs then waited on all-to-all traffic. On GB300 NVL72, NVLink moves **900** GB/s each way while the
GEMMs run at up to **15** PFLOPS, about **16,000** FLOPs per byte received. The fix was to quantize
the communication itself. Dispatch goes in NVFP4. Combine, normally BF16, goes as a 32-dimensional
random Hadamard transform plus block-scaled S2F6, which cut it from **16** to **8.25** bits per value
with "no measurable accuracy degradation". MXFP8 for combine "impaired performance too much". The
quantization is fused into the w2 GEMM epilogue, with expert waves "as in DeepSeek-V4". The
compute-islands case above also compressed what it exchanged between sites, there with stochastic
rounding plus error feedback. The results are first-party, with no
per-component timing breakdown. See [[Low-Precision Training]].

[[Di Jin and Dylan Bristot - LayerStream MoE Fine-Tuning]] is a vendor case that follows the
handbook's rule to keep expert traffic inside a node. Its answer to the memory wall is offload
rather than sharding. LayerStream keeps optimizer state and saved activations in host memory. It
builds each layer's 16-bit working weights on the GPU only while that layer runs, and applies the
AdamW update during the backward pass.

Two consequences matter for this page:
- **Fewer, cheaper GPUs.** A 313B MoE could be fine-tuned on **16** B300 instead of 24, or on **32**
  H100. MFU rose from **5.3%** to **23.2%** and **27.5%** respectively, though Nebius notes that part
  of the H100 gain "comes from the H100's lower peak".
- **No global clipping.** Because each layer updates before the full-model gradient norm exists,
  "exact global gradient clipping is not supported".

Nebius's memory estimate is "about 18 bytes per parameter" under "the conventional layout used for
our memory estimate". That differs from the **16** bytes recorded above and is given without a
breakdown. All results are first-party. The GLM baseline is a configuration comparison on different
data, not a controlled one. See [[Mixture of Experts]].

## Open questions

- What are the crossover points at which one parallelism axis should replace or augment another for a given model shape, context length, and cluster?
- How do the axes interact under real load-balancing and fault-tolerance pressure, especially MoE routing skew and pipeline bubbles at scale?
- How much of the memory story changes as optimiser-state compression, 8-bit optimisers, and lower-precision training mature (see [[Model Quantization and Efficiency]])?
- Which parallelism layouts degrade most gracefully when one rank slows rather than fails, and how far can elastic workers reshape a mesh without restarting from a checkpoint? Netflix reports fault handling, but not broken down by parallelism axis.
- The TorchTPU weak-scaling run holds MFU under 30% at every scale from 1,024 to 8,192 chips. The post attributes no cause — routing imbalance, collectives, scan-loop structure, or kernel quality are all untested there, and no GPU-cluster comparison at matched scale, cost, or energy is supplied.
- What does Skinny Collectives' reported 30-40% end-to-end penalty actually buy back in correctness terms, and on which parallelism axes does it bite hardest? The source names no workload, mesh, or model for that figure.
- If a backend compiles collectives into the program, how do elasticity and fault recovery work at all? A changed world size is a changed graph, and nothing in this source addresses recompilation cost after a rank is lost.
- Does cross-island training pay in training goodput, not only in loss at equal compute? The
  compute-islands case study reports bits per byte but no wall-clock time, utilization, or bytes
  moved, does not separate the Shampoo-variant optimizer's contribution from that of distribution,
  and tested butterfly mixing only inside one site.
- How far do the hand-derived estimates hold at scale? Xuewen Yang's figures are labelled ±30%, and
  the handbook's cross-node EP measurement is confounded by node allocation.
- How much of a theoretical gain survives once communication is the limit? Thinking Machines cites
  about 3× for the MoE forward pass after NVFP4, but reports an **8%** pretraining wall-clock speedup
  end to end, with no per-component timing breakdown.

## Related pages

- [[Ebba Simpson - Introducing TorchTPU]]
- [[PyTorch]]
- [[Accelerator Software Externalization]]
- [[Netflix - Reliable GPU Compute for Training and Inference]]
- [[GPU Fleet Reliability]]
- [[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]]
- [[Model Factory]]
- [[Google Cloud]]
- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]]
- [[LLM Training Pipeline]]
- [[Mixture of Experts]]
- [[AI Accelerator Architecture]]
- [[Transformer Architecture]]
- [[Neural Network Fundamentals]]
- [[Model Quantization and Efficiency]]
- [[Dwarkesh Patel - Reiner Pope Flashcards]]
- [[GPU Execution Model]]
- [[AI Knowledge Base Overview]]
- [[Edward Z. Yang - How to Parallelize a Transformer for Training]]
- [[Wafer - AI Performance Engineering Resources]]
- [[Rohan Anil - The Hitchhiker's Guide to Training on Compute Islands]]
- [[Xuewen Yang - Parallelism for LLM Training, with Numbers You Can Check by Hand]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Low-Precision Training]]
- [[Thinking Machines]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Di Jin and Dylan Bristot - LayerStream MoE Fine-Tuning]]
