---
type: entity
created: 2026-06-03
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - multimodal
  - vision
  - gpu
  - hardware
source_ids:
  - src-2026-06-03-nvidia-locateanything
  - src-2026-07-01-anastasiia-alekseeva-parallel-training
  - src-2026-07-02-alyona-vert-ai-concepts-2026
  - src-2026-07-03-fergus-finn-cuda-kernel
  - src-2026-08-25-jacob-peake-ai-chip-architectures
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-09-05-lenz-nemoclaw-memory-agent
  - src-2026-09-10-lenz-epd-multimodal-serving
  - src-2026-09-23-kwok-contrastive-language-models
  - src-2026-09-28-inferact-tpu-megakernels-kimi-k3
  - src-2026-09-28-watson-nvidia-openshell-runtime-controls
  - src-2026-10-14-dickson-kv-cache-handoffs
  - src-2026-10-14-vllm-nixl-push-connector
  - src-2026-10-15-netflix-reliable-gpu-compute
  - src-2026-10-15-potter-how-to-train-your-robot
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-07-03-sebastian-raschka-local-coding-agents
  - src-2026-10-21-nvidia-sentry-runtime
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-03-nvidia-cosmos-interactive-world-models
  - src-2026-11-06-nous-arete-27b
  - src-2026-11-11-nvidia-gr00t-2
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-18-pueyo-hardware-is-software
  - src-2026-11-12-will-depue-checkpoint-forensics
  - src-2026-11-15-lewis-won-triton-to-cute-flashattention
  - src-2026-12-07-zhixin-huo-vllm-sleep-whole-gpu
  - src-2026-12-15-ian-barber-hardware-co-design
  - src-2026-12-20-acharya-nvidia-noca
  - src-2026-12-23-epoch-josh-you-nvidia-rubin
status: active
---

# NVIDIA

## What it is

Technology company and research organization. In this vault it now spans several roles, including high-throughput vision-language grounding research, the **GPU hardware and CUDA software stack** that virtually all modern training and inference runs on, the **Megatron-LM** framework that formalized tensor parallelism, and **agent runtime controls**: OpenShell software and the planned Sentry layer on BlueField-4 data processing units.

## Why it matters here

NVIDIA matters because its LocateAnything source opens a branch around multimodal localization, showing that inference bottlenecks and interface design also matter for grounding models, not only for text LLMs. Beyond that vision work, NVIDIA is the hardware substrate under most other pages: the RTX 4090 whose warps [[Fergus Finn - What Happens When You Run a CUDA Kernel|execute a traced CUDA kernel]] ([[GPU Execution Model]]), the author of **Megatron-LM** whose column-then-row GEMM split underpins [[Distributed Training Parallelism|tensor parallelism]], and — via the rack-scale **Vera Rubin** platform — one pole of the [[AI Accelerator Architecture|inference-chip]] competition described in [[Alyona Vert - AI Concepts and Techniques in 2026]].

## Position in the accelerator landscape

[[Jacob Peake - AI Chip Architectures]] places NVIDIA inside a competitive frame rather than treating it as the default. Its reading of the 2024–25 period is that NVIDIA's decisive advantage was **rack-scale coherent memory**: NVLink turns a rack into one large coherent domain, which suits large mixture-of-experts models with high memory demand and lets the rack behave as a single accelerator rather than a network of them. The claim is architectural, not brand-based — the survey's four-question frame (memory system, precision, interconnect, and the workload being bet on) applies to NVIDIA the same way it applies to Cerebras or Groq.

The same source records two specific facts worth keeping:

- **NIC bandwidth is doubling per generation** — ConnectX-7 at 400 Gbps, ConnectX-8 at 800 Gbps, ConnectX-9 projected at 1.6 Tbps — which is why the survey treats interconnect as a first-class design axis rather than plumbing.
- NVIDIA's **acquihire of the Groq LPU team, with a non-exclusive license**, is offered as evidence that deterministic scheduled execution is being absorbed into the incumbent rather than left to competitors. See [[Groq]] and [[AI Accelerator Architecture]].

The survey also supplies the efficiency comparison that frames NVIDIA's trade-off: Cerebras claims roughly 1.3 bytes of memory bandwidth per FLOP against about 0.002 for a GPU, at the cost of yield, packaging, and model-size constraints. NVIDIA's design sits at the other end — far less bandwidth per FLOP, but far more generality and a mature software stack.

## Notes

- The current NVIDIA sources in the vault are [[NVIDIA - LocateAnything]] (vision), plus the CUDA-kernel and parallel-training explainers that use NVIDIA hardware/frameworks.
- Its DGX Spark also appears as local-inference hardware in [[Sebastian Raschka - Using Local Coding Agents]].
- H100 hardware is the reference point for the arithmetic-intensity analysis in [[Changyi Yang - Why MLA and MTP Fight Each Other]], whose ~295 FLOP/byte roofline ridge determines whether an inference optimization helps or hurts; see [[Arithmetic Intensity and the Roofline Model]].
- In this knowledge base, NVIDIA strengthens both the multimodal/perception side and the hardware/training-systems side of the graph.

## Documentation as a moat

[[Wafer - AI Performance Engineering Resources]] shows a dimension of NVIDIA's position that hardware comparisons miss: the depth of its public documentation. That learning path can cite the CUDA programming and best-practices guides, the PTX ISA, per-architecture tuning guides for Hopper and Blackwell, and a full profiling toolchain (Nsight Systems, Nsight Compute, Compute Sanitizer) — while its AMD, TPU, and Trainium sections are markedly shorter, a gap the curator attributes to documentation availability rather than deployment share.

The asymmetry is self-reinforcing: engineers learn performance work on the stack that documents itself, and the resulting expertise is stack-specific. The same list keeps **Rubin** on a dated frontier watchlist rather than the core path, on the principle that an announced architecture does not qualify until a specification, a shipped implementation, and a reproducible measurement all exist. See [[Wafer]].

A sharper challenge to the moat comes from a forecast, not a measurement. [[Tomas Pueyo - Hardware Is Software]]
quotes Casey Handmer: "Nvidia is cooked either way. GPU design and CUDA were insurmountable moats 12
months ago, now a Fable-class model can independently rebuild both for <$1m token spend." (Pueyo's
bracketed glosses are omitted.) Pueyo adds that NVIDIA designs but does not manufacture its GPUs,
which TSMC fabricates. The claim says nothing about the per-architecture documentation, profiling
toolchain or accumulated expertise described above, and the vault holds no evidence of such a
rebuild. Pueyo also introduces the quote as made "after Jensen Huang stepped down from NVIDIA". That
leadership change is **not recorded or verified anywhere in this vault** and should not be added to
this page on this source alone. See [[Accelerator Software Externalization]].

## CuTe DSL exposes CUTLASS from Python, with gaps on a consumer card

[[Lewis Won - Rewriting My Triton FlashAttention Kernel in CuTe DSL, One Optimisation at a Time]] is an
outside developer's use of NVIDIA's **CuTe DSL** (`nvidia-cutlass-dsl` 4.8.1), "a Python library for
writing kernels at the level of CUTLASS", on an RTX 4070 SUPER (12 GB DRAM, 48 MB L2, 56 SMs, 220 W
power cap). It adds texture to the documentation argument above. NVIDIA's own FlashAttention-2 example
served as both reference and source of settings: the author took `permutation_mnk` from it "and did
not time the default". In his harness the example lands within 4% of his tuned kernel everywhere
(**1.950 ms** against **1.991 ms** at N = 4096, non-causal). His profiling evidence comes from the
same toolchain, Nsight Systems and Nsight Compute.

The source also shows where the stack's coverage thins on this card. CuTe DSL 4.8.1's own mbarrier
helpers refuse sm_89, so the author called the operations beneath them, and `setmaxnreg`, which warp
specialisation relies on, exists only on Hopper and Blackwell. He reports an apparent CuTe DSL bug in
which one way of indexing a swizzled tensor returns block 0's values for blocks 1–3, published with a
repro but without a recorded NVIDIA response. Documentation depth and consumer-card feature coverage
are separate questions; this is one developer's self-reported experience on one GPU. See
[[GPU Kernel Optimization]].

## NeMo-RL and NeMo-Gym as the RL training stack

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] documents an NVIDIA software stack this
vault had not recorded, used end to end for a third party's model family.

**NeMo-RL** drives the training side: Megatron-Core as the training backend, vLLM for rollout
generation, and **Megatron-Bridge** converting weights between Megatron and Hugging Face formats so
each RL stage can export a clean checkpoint for the next one. **NeMo-Gym** handles rollouts, exposing
every environment — verifiers, tools, sandboxes, reward models — as pluggable **Resources** behind
one uniform interface.

This is worth noting for what it says about NVIDIA's position. The company's leverage in this vault
is usually described through silicon and CUDA. Here it also supplies the orchestration layer for
agentic RL, on hardware it designed (GB200 NVL72), with generation running on vLLM. Granite 4.2 was
trained on NVIDIA hardware, with NVIDIA training software, using NVIDIA's environment abstraction —
a full-stack dependency, and the same kind of vertical position that makes NVIDIA hard to displace.

See [[Staged Reinforcement Learning Curriculum]] for why the Resource abstraction is the load-bearing
piece.

## Memory agents and policy separation

[[Tanya Lenz - Building a Memory-Driven Agent with NVIDIA NemoClaw]] adds a fourth NVIDIA role to the
vault: an agent-memory recipe built on NemoClaw and isolated with OpenShell. The benchmark reports an
8.1-point overall gain on 186 questions but regressions on corpus faithfulness and single-hop lookup.
The source is NVIDIA-authored, uses invented workplace data, and performs no live external actions.

## Multimodal serving

[[Tanya Lenz - EPD Disaggregation for Multimodal Model Serving]] adds a Dynamo benchmark for
independently scaling vision encoding and prefill/decode. It is useful as a topology study while
remaining vendor-authored and specific to NVIDIA hardware, NIXL, and the tested Qwen configuration.

## Nemotron data and a single RTX 4090 underwrite someone else's decision model

[[Jacky Kwok et al - Contrastive Language Models]] adds a role this page has not recorded: NVIDIA as
the **data asset** inside an outside group's architecture. The paper is co-authored by NVIDIA
Research with Stanford, and its pre-training corpus is **~60M Nemotron DQA question-answer pairs**.
Mid-training then layers on **~30M synthetic hard negatives generated by Gemini 2.5 Flash-Lite** — a
competitor's model supplying the negatives against NVIDIA's positives — and post-training adds
**~1M** ADP agent trajectories. Elsewhere on this page NVIDIA's leverage is silicon, CUDA, and the
NeMo training stack; here it is a corpus that a third party can build a competing decision model on.

The hardware span is the other detail worth keeping, because it covers both ends of NVIDIA's own
product line in one paper. A full pre-training run on Nemotron DQA is reported at **about an hour on
a single RTX 4090** — only a **20M-parameter projection head** is trained, over frozen LLM backbones
— while the reward-model results (**81.6% on DeepSWE** over **38 held-out tasks**, **87.6% on
Terminal-Bench 2.1** over **30**) have their latency measured on an **H100 GPU**. Those two accuracies
are best-of-N *selection* scores over candidate solutions sampled with **Opus 5** for DeepSWE and
**Fable 5** for Terminal-Bench 2.1, so the generator sets the ceiling and the figure is not a property
of the verifier alone. The consumer card
is the training budget and the datacenter part is the measurement instrument, in work NVIDIA did not
have to fund to benefit from.

Provenance limits apply to all of it. Every figure is first-party and self-reported, "SOTA" is the
authors' own characterization, the venue is a **Notion page rather than a peer-reviewed paper**, and
the capture's frontmatter carried **no author at all** — the author list was recovered from the body
and its BibTeX entry. The three speed claims describe three different conditions and must not be
merged into one: **up to 9x lower latency** overall, **4-6x faster inference than Jev** in the
benchmark section, and **13x** at roughly **1k candidates**. See
[[Typed Probabilistic Decision Models]].

## GB200's SRAM is split 152 ways, and a competitor built its case on exactly that

[[Inferact - 700 TPS on Kimi K3 - A Case for TPU Megakernels]] is the vault's first third-party
argument *against* NVIDIA at a named operating point, and it is notable because the argument is not
about peak numbers — which GB200 largely wins. By Inferact's own comparison, **GB200, per GPU, leads
on 2.5 PFLOPS BF16 / 5 PFLOPS FP8, 8,000 GB/s of HBM bandwidth, and 1,800 GB/s of NVLink 5**, against
TPU v7's **2.31 / 4.61 PFLOPS, 7,380 GB/s HBM and 1,200 GB/s ICI**; GB200 trails only on HBM capacity
(**186 GB against 206 GB**). Inferact's table is per-GPU, and its baseline is 16 GB200 GPUs, not 16
superchips.

The claimed weakness is granularity of on-chip memory. Inferact puts **GB200's ~111 MiB of SRAM split
152 ways** — **256 KB of Tensor Memory and 228 KB of shared memory per SM across 152 SMs**, roughly
**38 MiB** of Tensor Memory per GPU — against TPU v7's **64 MiB of VMEM per TensorCore and 128 MiB per
chip addressed as two pools**. Nearly equal totals, very different shapes, and the shape is what a
single persistent decoder program needs. The reported consequence, with conditions: on **Kimi K3
(92 MoE layers, 16 TPU v7 chips, 2x2x4 topology, TP4 x EP8)**, decode **without speculation** runs
**249 vs 127 tokens/s at batch 1 (1.96x)**, narrowing monotonically to **865 vs 636 (1.36x) at batch
8**; with **speculative decoding at acceptance length 6**, **709 vs 452 (1.57x)**; and on **Qwen 3.8
27B at acceptance length 6, 1,515 tokens/s on 4x TPU v7 against 695 on 4x GB200 (2.18x)**.

The asymmetry matters more on an entity page than the ratios do. Inferact compares its **own
hand-written TPU megakernel against a published vLLM GB200 recipe**, so this is a software-effort
comparison as much as a hardware one — and it points in the opposite direction from the moat this
page records above. Both readings can hold at once: NVIDIA's documentation and tooling depth make
competent GPU performance broadly reachable, while a specialist willing to hand-write a single-kernel
decoder on another vendor's chip can beat the published recipe at one narrow operating point. The
claim is also scoped away from where [[Jacob Peake - AI Chip Architectures]] locates NVIDIA's
structural advantage: rack-scale coherent memory for large MoE serving is a throughput-regime
argument, and Inferact's margin is largest at batch 1 and fading by batch 8.

Everything here is vendor-reported by a party selling TPU inference work: no independent reproduction,
no confidence intervals, and no energy or cost-per-token figures.

## OpenShell places enforcement outside the agent workload

[[Alex Watson - Add Runtime Controls to AI Agents with NVIDIA OpenShell]] adds a runtime-governance
component to NVIDIA's training and serving stack. OpenShell 0.1.0 separates gateway policy and
lifecycle, an external outbound supervisor, and sandbox filesystem/process controls. Configured
request inspection distinguishes operations on the same endpoint, while real credentials are
substituted outside the workload.

The boundaries matter as much as the feature list: agent policy proposals require human review by
default; network changes can be live but filesystem/process changes need a new sandbox. Formal
permission checks concern an operator-defined model, vendor adversarial tests omit a trial count,
and cross-agent permission composition remains ongoing work. This is not a proof of universal
containment.

## Sentry adds a hardware layer beneath OpenShell's software boundary

[[Ofir Arkin - Inside NVIDIA Sentry - Secure AI Agents at Runtime]] describes NVIDIA Sentry, part of
the OpenShell reference architecture, which runs on BlueField-4 DPUs rather than on the host. The post
treats OpenShell's software boundary as still essential and adds "an independent hardware safeguard out
of band": BlueField-4 sits on the node's only path to the model, a per-agent layer-4 firewall passes
permitted traffic to an Envoy-based gateway for application-layer checks, DOCA Argus reads host memory
without host-resident agents, and the protected record of agent activity is kept outside the agent's
reach. For this vault, that makes NVIDIA's network hardware, not only its GPUs and OpenShell software,
a candidate agent-security control point; see [[Agent Security and Governance]]. Like the OpenShell
source above, it is not a proof of containment: it is a vendor post about a product planned for early
next year, its millisecond figures are unmeasured vendor statements, it reports no detection or
false-positive rates or overhead, and it offers no threat model for a compromised DPU.

## Cross-model cache conversion targets the handoff stage

[[Ben Dickson - Cross-Model KV Cache Handoffs]] reports NVIDIA work mapping cached state
between different models through layer selection, removal of rotary position effects from
keys, and calibrated projections. The account covers six smaller-to-larger pairs, calibrated
with **500 sequences of 1,024 tokens**.

Its Qwen3 **14B to 32B**, **32,768-token** example reports **278 ms** versus nearly
**7 seconds** for rebuilding receiver state. This is about **25x for the handoff stage**,
not a lossless conversion or a whole-agent speedup. Model/task-dependent quality loss and
internal-cache access remain material requirements.

The same article's C2C fusion is a different method, retaining both initial prefills while
avoiding an intermediate text message. Its results should not be attributed to NVIDIA's
session-conversion experiment. Both are secondary reports, not independently reproduced here.

## Other teams' systems run on NVIDIA software layers

Three October sources use NVIDIA components inside systems NVIDIA did not author, which makes
their results evidence about those systems rather than vendor claims.

[[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]] moves prefill KV blocks
through the **NVIDIA Inference Xfer Library (NIXL)** over AWS EFA RDMA. The push-mode connector was
built and validated on Trainium, contributed to vLLM as accelerator-agnostic, and benchmarked on
**p5en.48xlarge** nodes with **8x NVIDIA H200**. Its peak TTFT and TPOT gains belong to that
connector, workload, and network path, not to NIXL alone. See [[Prefill-Decode Disaggregation]].

[[Netflix - Reliable GPU Compute for Training and Inference]] builds its device checks on NVIDIA's
**DCGM** and keeps its **own per-GPU-family map of fatal driver codes**. Netflix says vendor
catalogs lag newer generations, and one generation emits a burst of normally fatal codes on every
healthy boot. The same post traces apparent **NCCL** timeouts to data-loading stalls rather than
hardware or network faults. It partitions GPUs with **MIG** for memory-level tenant isolation.
Vendor diagnostics are inputs to a fleet-health policy, not the policy itself; see
[[GPU Fleet Reliability]].

[[Brian Potter - How to Train Your Robot]] cites NVIDIA's **Isaac GR00T** page for generating
synthetic manipulation data from teleoperation inputs. It also cites **Cosmos**, a video-trained
foundation model usable as a robot-policy backbone. The capture gives no performance evidence
for either. Both are positioned as answers to the data shortage in [[Robot Training Data]].

## NVIDIA as an open-model builder

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] adds a role the Nemotron data section above
only hints at: NVIDIA designing an open model family around agent workloads and its own number
formats. ByteByteGo's secondary account of NVIDIA's Nemotron 3 documents describes a hybrid of
Mamba, attention, and mixture-of-experts layers; a recipe running from pretraining through
supervised fine-tuning to GRPO with verifiable checks, plus multi-teacher on-policy distillation for
Ultra; integrated multi-token prediction alongside separate draft models; and NVFP4 weights produced
by quantization-aware distillation. Reported sizes are roughly 30B total and 3B active for a
configuration it calls Lightning, approx. 120B and 12B for Super, and 550B and 55B for Ultra.

The NVFP4 detail ties the model work to NVIDIA's hardware role above: groups of 16 values share an
FP8 scale, with a further tensor-level scale, a format that [[Model Quantization and Efficiency]]
already records as a deployment and microscaling option. All figures are NVIDIA's own as relayed by
ByteByteGo, without benchmarks. See [[Mixture of Experts]],
[[Linear Attention and Recurrent Memory]], and [[Speculative Decoding]].

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] adds training-side detail, citing
NVIDIA's Nemotron 3 Super and Ultra technical reports. Super, **120B** parameters with **12B**
active, was pretrained on **25T** tokens in NVFP4. The last 15% of the network, the attention
projections, the embeddings and the multi-token prediction layers stayed in BF16, and the Mamba
output projection ran in MXFP8 because it underflowed in NVFP4. Ultra, **550B** with **55B**
active, followed on **20T** tokens with the same recipe. By the end of Super's pretraining,
exactly-zero expert weight-gradient elements reached **7%** of all parameters. The sizes match the
account above.

In NVIDIA's **73B-A8B** ablation, LatentMoE shrinks each token to a smaller width before sending it
to the experts. At equal total and active parameters it scored **4.6** points higher on MMLU-Pro
than a standard MoE. Super, Ultra and Kimi K3 ship it. Serving throughput ranged from **12%** lower
at concurrency 1 to slightly higher at some concurrencies. The handbook's own experiments run on
Megatron-LM. See [[Mixture of Experts]].

[[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]] adds an outside
measurement of Nemotron 3 Ultra on one narrow topic set. On Nous Research's 803-prompt evaluation of
political-values topics, judged by Grok 4.7, Ultra averages **3.22** of 5 on required facts, and
**0.6%** of its answers adopt the Chinese state's account. Nous "strongly considered" Ultra as its
teacher but turned it down, citing "evidence that it too had a checkered record on China-related
topics". The release does not show that evidence. It theorizes, saying it does not know
definitively, that the bias came from working with Chinese open models during training. The capture
does not name NVIDIA, and nothing in the vault tests the theory. For how the vault records Ultra's
training, see [[Multi-Teacher On-Policy Distillation]].

## Cosmos 3 is documented as a world-model platform, ahead of published results

[[Elizabeth Goodman - Build World Models for Interactive Simulation with NVIDIA Cosmos]] is NVIDIA's
own guide to Cosmos 3 as a platform rather than a single model. Cosmos3-Nano-Transfer-Auto uses
bidirectional generation to denoise an entire multi-view clip at once for offline synthetic driving
data; Cosmos3-Nano-Sim-Auto is its "causal, few-step-distilled variant", returning camera and LiDAR
observations to a policy in a loop with the AlpaSim runtime for closed-loop evaluation. Robotics
checkpoints cover simulator-state rendering (Sim-Transfer) and two-arm simulation (Sim-Bimanual).
The surgical pair follows the same pattern: Cosmos3-H-Dreams is a causal, few-step model distilled
from Cosmos3-H-Embodied-Nano. The Cosmos Framework lists post-training and RL pipelines (DPO, GRPO,
PPO, OPD, and DiffusionNFT), and NIM microservices handle serving.

It is vendor documentation. Its speed claims are the only measurements: speculative decoding
"delivers measured mean speedups of roughly 2–3× on H200", and streaming VLM inference promises "10x
lower latency" with no stated baseline. No fidelity or closed-loop policy results are reported.

## GR00T 2 moves NVIDIA's robotics work from data tooling to reported results

[[NVIDIA - GR00T 2 - Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation]] is a research page on
NVIDIA's GEAR lab site; its BibTeX credits "NVIDIA et al." The vault's earlier GR00T mention, through
Potter above, covered only synthetic-data tooling and carried no performance evidence. GR00T 2 is a
"world-action model": one diffusion transformer predicts future video and robot actions together.
Its pretraining mixture holds about **402,730 hours** of human egocentric video, **10,184 hours** of
handheld-gripper demonstrations, and **23,500 hours** of robot teleoperation. NVIDIA releases
**100,000 hours** of the human video on Hugging Face as Human-1M-100K. Reported results include
tasks learned from human or handheld demonstrations alone, five-demonstration adaptation to **95%**
success across **50** tasks, and real-robot RL that lifts three contact-rich tasks to **88–96%**.

The hardware links back to NVIDIA's other roles in the vault. Each few-shot adaptation is a
**30-minute** LoRA fine-tune on one RTX 5090. The **2B**-parameter GR00T 2 Turbo plans on a Unitree
G1 humanoid's onboard Jetson Thor at **124 ms** per prediction. One showcased dexterous task is
seating GB300 memory modules, at **85%** success. Every result is first-party with modest trial
counts, and the baselines' training budgets are not stated. Unlike the Cosmos 3 guide above, this
page reports outcomes. See [[Robot Training Data]], [[World Models]],
[[Video Pre-training for Robot Policies]], and [[Vision-Language Grounding]].

## SM counts leave a fingerprint in other labs' weights

[[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]] turns a detail of NVIDIA's
software stack into a provenance signal. PyTorch initializes weights through cuRAND with **2,048**
threads per SM, so each GPU group leaves its own layout. Hopper (H100 SXM, H200, H800) reads as
**132** SMs, B200/B300 as **148**, and GB200/GB300 as **152**. That is the same 152-SM count Inferact
cites above for GB200's split SRAM. NVIDIA's Nemotron-3 Ultra, disclosed as using GB200 for one phase
of training, reads as 152, one of **24** developer-disclosed cases the method agrees with; the report
calls that agreement "a consistency check rather than a measured accuracy rate". The report reads six
Chinese open-weight models released since April 2026 as Blackwell initializations. It confirmed
V4-Flash on a physical B300 and Kimi K3 on a rented GB200. It states that this shows initialization
hardware and does "not establish where the chips were located, how access was obtained, or whether
export controls were violated". It is a single independent analysis, and no response from the labs
is reported. See [[Checkpoint Forensics]].

[[Ian Barber - All Models Are Hardware Co-Design]] reads the forensic result as evidence of
preference. When researchers choose hardware, "even if requires smuggling it in (or, you know,
renting them offshore), they're still choosing Nvidia." He argues that NVIDIA's advantage compounds
because models are co-designed with the hardware they are trained on, whatever agents do to kernel
portability. A footnote adds that you are "out of luck" if you want Fable to write a Trainium kernel.
This is opinion. The forensic report itself does not establish where chips were or how they were
obtained. Barber's own claim that DeepSeek trained V4.1-Flash-1214 partly on Huawei Ascend chips (see
[[DeepSeek]]) cuts against his conclusion, and he does not reconcile the two.

## NVIDIA's driver and NCCL decide how far vLLM can sleep

[[Zhixin Huo et al - vLLM Sleep Now Gives the Trainer the Whole GPU]] is a first-party vLLM blog post
whose byline includes an "NVIDIA Team". Several of its steps run through NVIDIA's software rather than
vLLM's. On a GB300 node, a checkpointed vLLM still left about **128 MiB** on many GPUs (24 of 28 in
the first runs); the post traces this to NVIDIA's UVM driver on Grace. A NUMA memory policy removed
it on nodes with little host memory pressure; under heavy pressure the post also loads `nvidia_uvm`
with `uvm_disable_sam_migration=1`, which needs a module reload on each host, "so vLLM can't do it for
you". An IMEX bug after Restore is fixed in driver r620; on driver 610 the post uses an
unofficial `LD_PRELOAD` shim. NCCL's dev branch adds `ncclCommSuspend(comm, NCCL_SUSPEND_GPU)` to
release and rebuild peer mappings around a checkpoint. The results come from one hardware family
(GB300/Grace) and two driver branches. See [[Inference Serving Engines]] and
[[Agentic Reinforcement Learning]].

## NOCA separates desktop proposals from execution

[[Akruti Acharya - NVIDIA NOCA and Computer Use Authority]]

The NOCA research harness extends runtime control to a changing desktop. Its reported 88.1% OSWorld 1.0
full success with Claude Opus 5.5 is a single-attempt capability result, not a measure of whether
containment holds.

## Rubin shipments and delivered inference

[[Epoch AI - What Nvidia's Rubin Means for AI Compute Growth]] moves Rubin beyond a specification on a watchlist. Epoch estimates roughly 200,000 GPUs sold in
the quarter ending October 25, 2026 from system revenue and assumed prices. That is neither a
disclosed unit count nor the number installed at end users.

Against GB300, the per-GPU FP8 ratio is 3.5, the HBM bandwidth ratio 2.4 and capacity the same at
288 GB. Epoch cites NVIDIA's own MLPerf runs and third-party inference benchmarks, not an
independent rerun by Epoch. See [[AI Accelerator Architecture]].

## Related pages

- [[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]]
- [[Netflix - Reliable GPU Compute for Training and Inference]]
- [[Brian Potter - How to Train Your Robot]]
- [[GPU Fleet Reliability]]
- [[Robot Training Data]]
- [[Prefill-Decode Disaggregation]]

- [[Ben Dickson - Cross-Model KV Cache Handoffs]]
- [[KV Cache]]
- [[Model Routing]]

- [[Alex Watson - Add Runtime Controls to AI Agents with NVIDIA OpenShell]]
- [[Ofir Arkin - Inside NVIDIA Sentry - Secure AI Agents at Runtime]]
- [[Agent Security and Governance]]
- [[Coding Agent Harness]]

- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Staged Reinforcement Learning Curriculum]]
- [[IBM]]
- [[Jacob Peake - AI Chip Architectures]]
- [[NVIDIA - LocateAnything]]
- [[Vision-Language Grounding]]
- [[GPU Execution Model]]
- [[Distributed Training Parallelism]]
- [[AI Accelerator Architecture]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[Cerebras]]
- [[Groq]]
- [[Fergus Finn - What Happens When You Run a CUDA Kernel]]
- [[AI Agents in Production]]
- [[AI Knowledge Base Overview]]
- [[Wafer - AI Performance Engineering Resources]]
- [[Wafer]]
- [[GPU Kernel Optimization]]
- [[Inferact - 700 TPS on Kimi K3 - A Case for TPU Megakernels]]
- [[Megakernels]]
- [[Jacky Kwok et al - Contrastive Language Models]]
- [[Typed Probabilistic Decision Models]]
- [[Embedding Model Selection]]
- [[Inference Efficiency Frontier]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Mixture of Experts]]
- [[Linear Attention and Recurrent Memory]]
- [[Speculative Decoding]]
- [[Model Quantization and Efficiency]]
- [[Elizabeth Goodman - Build World Models for Interactive Simulation with NVIDIA Cosmos]]
- [[NVIDIA - GR00T 2 - Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation]]
- [[World Models]]
- [[Video Pre-training for Robot Policies]]
- [[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]]
- [[Nous Research]]
- [[Multi-Teacher On-Policy Distillation]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Checkpoint Forensics]]
- [[Low-Precision Training]]
- [[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]]
- [[Tomas Pueyo - Hardware Is Software]]
- [[Accelerator Software Externalization]]
- [[DeepSeek]]
- [[Open Model Ecosystems]]
- [[Lewis Won - Rewriting My Triton FlashAttention Kernel in CuTe DSL, One Optimisation at a Time]]
- [[Ian Barber - All Models Are Hardware Co-Design]]
- [[Epoch AI - What Nvidia's Rubin Means for AI Compute Growth]]
