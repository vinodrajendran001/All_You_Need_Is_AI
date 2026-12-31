---
type: concept
created: 2026-09-03
updated: 2026-12-31
tags:
  - concept
  - inference
  - serving
  - efficiency
source_ids:
  - src-2026-09-02-baseten-efficient-frontier-inference
  - src-2026-08-29-baseten-agentic-kernels-production
  - src-2026-08-31-bytebytego-chatbot-request-lifecycle
  - src-2026-09-01-bytebytego-shrink-language-model
  - src-2026-09-09-bytebytego-model-routing
  - src-2026-09-13-rahman-quantizing-llms-gke
  - src-2026-09-14-alphasignal-deepseek-v4-1-flash
  - src-2026-09-17-almeida-system-one-jev
  - src-2026-09-21-bytebytego-big-model-cheap-hardware
  - src-2026-09-18-nandakishor-nonautoregressive-decisions
  - src-2026-09-23-kwok-contrastive-language-models
  - src-2026-09-21-tiene-pruning-llms-ising
  - src-2026-09-27-fd-agent-muse-compute-demand
  - src-2026-09-30-replit-free-models-harness-design
  - src-2026-10-02-epoch-agent-population
  - src-2026-09-29-raschka-text-classification-jev
  - src-2026-10-05-rai-jev-decision-models
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-11-samarin-speculative-decoding
  - src-2026-10-19-alphasignal-next-concept-modeling
  - src-2026-11-05-intelligentlearn-inference-trade-offs-part-1
  - src-2026-11-14-intelligentlearn-inference-systems-part-2
  - src-2026-11-19-intelligentlearn-inference-systems-part-3
  - src-2026-12-22-fireworks-flex-spot
  - src-2026-12-31-lukas-schwab-pass-at-k-frontier
  - src-2026-12-28-alphasignal-hashgrid-kvbits
status: active
---

# Inference Efficiency Frontier

## Definition

An efficient frontier, borrowed from economics, is the set of optimal combinations available when trading two
valuable outcomes under fixed resources. In inference the usual pair is **latency against throughput** (which
determines cost). [[Philip Kiely - The Efficient Frontier of LLM Inference]] uses it to sort every optimization
by a single question:

- **Tradeoff techniques** move a deployment *along* the frontier — they let you target a point.
- **Frontier-moving techniques** push the whole frontier *out* — they create efficiency that can then be
  allocated to latency, throughput, or both.

Two further exchange axes are named: **quality for throughput** (quantization, distillation, pruning) and
**intelligence for speed** (reasoning level).

## Why it matters

This vault documents most inference techniques in more depth than any single overview does — see
[[Speculative Decoding]], [[Prefill-Decode Disaggregation]], [[KV Cache]], [[GPU Kernel Optimization]],
[[Model Quantization and Efficiency]], [[Distributed Training Parallelism]]. What was missing was a
**classifier**: a way to say what a given optimization actually buys, and therefore whether two techniques are
alternatives or complements.

The distinction has a direct planning consequence. Tradeoff techniques are **allocation decisions** — they
require knowing which outcome the traffic values. Frontier-moving techniques are **investments**.
Kiely's two doublings giving 4× are conditional arithmetic: the second improvement must retain its
factor on the changed system. Shared bottlenecks can make two isolated gains fail to multiply.

## Which techniques fall where

**Tradeoffs.** *Batch sizing* is canonical. Continuous batching avoids waiting for a whole fixed batch
to finish, not all resource queueing; configured batch size still trades per-user latency against
throughput and cost. *Parallelism strategy* is directional: Tensor Parallelism favours latency,
its expensive all-to-all traffic being fast over
NVLink; Expert Parallelism cuts both ways, with low degree tending to latency and rack-wide EP to throughput;
Attention Data Parallelism replicates attention layers to raise system throughput at the cost of per-request
speed.

**Frontier-moving.** *Kernel and runtime optimization* reduces resources per token and propagates through the
stack. *Disaggregation* lets prefill and decode workers be tuned separately and their ratio matched to real
traffic; in practice it mostly raises throughput while holding latency flat or slightly better.

**Quantization sits in both, and this is the subtle case.** It improves latency *and* throughput together, so
it moves the serving frontier out — while introducing a **new quality-versus-efficiency frontier**. What was a
frontier-moving technique on one axis is a tradeoff on another. The vault's fuller account of the mechanism is
[[ByteByteGo - How to Shrink a Language Model Without Making it Too Dumb]] and
[[Model Quantization and Efficiency]].

## The frontier is jagged

The most practically useful claim in the source, and the least headline-worthy: the frontier is **not a smooth
curve**. Small configuration changes produce large outcome changes, and **the cutoff points are unintuitive
and must be discovered empirically through sweeps**.

The quality-versus-efficiency frontier is described as *particularly* jagged — large serving gains for little
or no quality loss are available, especially with the microscaling formats **MXFP4** and **NVFP4**.

Two consequences. Operationally, there is no analytic shortcut to an operating point; you sweep or you guess.
Epistemically, a published single-configuration benchmark number describes **a point someone chose**, which is
a serving-side instance of the concern on [[Serving Benchmarks and Goodput]] and [[Benchmark Optimization]].

## A technique can change category

[[Philip Kiely - The Efficient Frontier of LLM Inference]] argues that EAGLE-3, DSpark, and
DFlash changed speculation from mainly a low-load latency tradeoff into a potential frontier
improvement by skipping target passes. Auxiliary work and memory still compete with the target,
so the claim needs a matched workload and serving objective.

The October 16 addition, [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]],
narrows both older framings. It reports cache-bound large-batch cases that defeat a low-load-only
rule, alongside a Qwen3-8B/MATH500 AMD-vLLM example at **0.44-0.88x** ordinary decoding.
Fewer target passes are not sufficient: total draft, verification, memory, and scheduling cost
must be counted. The distinction is testable on a latency-throughput curve, not settled by
calling the method frontier-moving.

## Headroom depends on how mature the domain already is

[[Baseten - Agentic Kernels in Production]] supplies a clean natural experiment on how much frontier-moving is
actually available. The same agentic framework delivered **42.3% end-to-end latency reduction on Qwen-Image**
and **15.2% on FLUX.2**, but only about **5.5% more tok/s** when applied to LLMs — because, in the authors'
words, LLM *"kernel implementations are considerably more mature and leave less headroom for improvement."*

This is the best predictor the vault has for where optimization effort pays: **inversely to how much human
optimization a domain has already absorbed**. It also cautions against reading a large percentage gain as
evidence of a strong method, since the size of the win is mostly a fact about the baseline.

## The frontier is not the whole bill

Frontier reasoning optimizes the cost of a token, which is necessary and not sufficient.
[[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]] shows the demand side
moving faster than the supply side: because the model is stateless, history is re-sent every turn, and in an
agent loop **each tool result re-runs the whole pipeline** — 20 tool calls means the earliest messages are
paid for 20 times, and a 2,000-token instruction block across 200 calls becomes **400,000 input tokens before
any work happens**.

No position on the serving frontier survives a 200× multiplier on the input. Prefix caching is the lever that
straddles both worlds — cached prefixes bill at roughly **1/10 of the input rate**, which makes "stable content
at the top, changing content at the bottom" an economic layout rule. See [[KV Cache]] and
[[Context Engineering]].

## Routing moves along the frontier rather than shifting it, and the overheads are real

[[ByteByteGo - How Smart Model Routing Can Cut LLM Costs by 10X]] is a useful counterweight to techniques that improve the frontier itself. Routing
does not make any model cheaper or better; it reallocates requests across an existing price/capability
curve. The saving is therefore a **weighted average of price ratios** — at 1/20th and 1/5th ratios with an
85/10/5 mix, **11% of the frontier-only cost** — and is bounded by workload composition rather than by
engineering effort.

Three overheads are named and none is priced in the article's own cost arithmetic. A **router call**
precedes the answer. A **cascade** pays for a full failed attempt before escalating. And the checking step
is itself work — "if the evaluation itself requires another model call, the cost benefit shrinks." None of
the three appears in the 10× figure, and no latency accounting is given at all, which for interactive
workloads is the constraint that usually binds first.

The frontier also moves underneath the router. Providers improve small models without changing their
names, so "the routing logic may not reflect this change" — the efficiency gain silently stops tracking
the actual frontier, and presents as unchanged cost rather than as a fault.

Set against genuine frontier-shifting work in this vault — [[Megakernels]] raising batch-1 decode from 39%
to 62% of hardware speed-of-light, or the per-dollar comparisons in
[[Accelerator Software Externalization]] — routing is the cheapest intervention available and the one most
dependent on the workload cooperating.

## The one-L4 example is a frontier claim with hidden axes

[[Mofi Rahman - Quantizing LLMs on GKE]] frames a concrete movement along the frontier: Gemma 3 27B
weights move from at least **54 GB at BF16** to about **13.5 GB at 4 bits**, changing the raw
placement from several **24 GB L4s** to one. But the apparent step function hides three axes:
runtime memory beyond weights, kernel support for the chosen format, and task quality after
quantization.

The source reports quality losses from **1% to 30+%** without tying them to models, tasks, or
methods. That makes the number unsuitable for prediction but useful as a reminder: a capacity win
does not locate the quality frontier. Measure fit, throughput, latency, and task quality together.

## Two ways to leave the general-purpose frontier

[[Alpha Signal - How DeepSeek Made a Bigger Model Cheaper to Run]] keeps broad generation but changes
the resource shape: sparse activation, phase-specific compute, hierarchical context retrieval, and
an FP4 global cache. [[Diogo Almeida - Introducing System One Models and Jev]] makes the more radical
trade: abandon arbitrary string generation for typed probabilistic choices.

Both are frontier claims rather than established points. DeepSeek's article gives no end-to-end
serving measurement, while Jev's 70-500 ms and 193.6x/444.6x headlines come from a vendor-authored,
favorable workflow evaluation without public architecture or calibration evidence.

## The task boundary can be an efficiency lever

[[ByteByteGo - How to Run a Big Model on Cheap Hardware]] shows that quantization, offload, sparsity,
cache management, and speculative decoding have coupled break-even points. A different route is to
narrow the task: [[Nandakishor M - Non-Autoregressive Decision Models and Laya]] reports a 421M typed
decision model at 33-38 ms, but both performance and Jev comparisons remain self-reported.

## Caching the expensive side of a decision is frontier-moving, not a smaller model

[[Jacky Kwok et al - Contrastive Language Models]] is the cleanest example this page has of work
removed rather than reallocated, in a domain other than token generation. A Stanford and NVIDIA
Research group scores a decision as the cosine similarity between a state embedding and a candidate
action embedding. Because **action embeddings are state-independent**, the candidate side is
computed once and reused across every subsequent decision: in the Super Mario example **4 action
embeddings** are precomputed and the per-step cost drops **from 5 forward passes to just 1**. In
this page's vocabulary that is **frontier-moving**, and it is the same structural move as prefix
caching — stable content computed once, changing content computed per request — relocated from the
prompt to the action space.

The investment cost is unusually low for a frontier-moving technique. Only a **20M-parameter
projection head** is trained over frozen LLM backbones, and a full pre-training run on Nemotron DQA
is reported at **about an hour on a single RTX 4090**, which sits well below the empirical sweeps
this page says are needed merely to *locate* an operating point on an existing frontier.

Three speed claims appear, under three different conditions, and merging them would misstate the
mechanism: **up to 9x lower latency** overall, **4-6x faster inference than Jev** in the benchmark
section, and **13x** at around **1k candidates**. The last is the one that follows from the
architecture — the cached side is the side that grows with the candidate count, so the advantage is
a function of how many options the decision has, not a constant. Reward-model latency (**81.6% on
DeepSWE** over **38** held-out tasks, **87.6% on Terminal-Bench 2.1** over **30**, selecting from
candidate solutions sampled with **Opus 5** and **Fable 5** respectively) is measured on an **H100
GPU**. Every figure is first-party and self-reported, published on a Notion page rather than
at a peer-reviewed venue.

Two boundaries keep this from being a general result. The method **presumes a defined candidate
action set**, so it buys nothing for open-ended generation — it is the *narrow the task* lever
already recorded here via Laya, but with the saving located precisely instead of attributed to model
size. And it does not adjudicate the vendor claims it is benchmarked against: CLM is an outside
architecture publishing Jev as its baseline, not an independent measurement of Jev's own **70-500
ms** and **193.6x/444.6x** headlines. See [[Typed Probabilistic Decision Models]].

## Deleting blocks moves the frontier; deliberation per task decides what the move is worth

[[Antonio Tiene et al - Pruning LLMs Like a Physicist]] gives this page its depth-pruning entry. Removing
whole transformer blocks cuts depth, memory, and inference compute together, so it is **frontier-moving**
in this page's vocabulary rather than an allocation, and it composes with quantization, low-rank/SVD
compression, width pruning, and distillation-based healing instead of competing with them. Quality is
where it becomes a tradeoff, and the size of that tradeoff turns out to depend on the search rather than
on the technique: on Llama-3.3-70B **without retraining**, MMLU is **82.2** originally, and at **40 of 80
blocks removed** constrained binary optimization holds **76.9** while block-influence ranking falls to
**54.0** — same model, same ratio, no retraining in either arm.

Two properties make this frontier unusually cheap to explore. The Hessian is computed **once** and is
**reusable across compression targets**, so sweeping across ratios does not pay for a fresh model
evaluation per candidate, which speaks directly to this page's complaint that operating points must be
discovered empirically and that sweeps advantage whoever can afford them. The authors state the limit
themselves: the energy is a **proxy, not an exact predictor**, and on Llama-3.1-8B at 16 of 32 blocks
removed the **17th excited state** beats the ground state after light retraining. The ranking narrows the
search; it does not replace evaluation. This is a Multiverse Computing blog summarizing the authors'
own paper, with the derivation, ablations, and full tables deferred.

The other axis is what a frontier gain is worth once a fleet sits behind it.
[[FD - Agent Muse Compute Demand]] is a **scenario estimate on a hypothetical 100M DAU premise, not a
measurement of Meta's infrastructure**, and on that premise the entire agent sandbox and VM layer draws
about **0.1 GW** against a **~1-2 GW** total, with inference carrying the rest: **50 reasoning-equivalent
events per DAU per day** at **5 Wh** each is **25 GWh/day**, or roughly **1.0 GW** average power. The
per-event energy is itself derived — a Microsoft study's median of **~0.31 Wh per normal query**, a long
reasoning query at about **15x the token count** using about **13x the energy** (**~4 Wh**), widened to
an assumed **5-10 Wh**.

The structural claim survives the uncertainty even where the totals do not: **demand tracks
reasoning-equivalent events per user, not user count**. That is the deflationary reading of everything on
this page. Block removal, quantization, cached action embeddings and skipped forward passes all reduce
the cost of one event, while the number of events per task is set by product and harness decisions
elsewhere — so a per-token efficiency gain can be entirely consumed by more deliberation per task and
present as flat cost rather than as a win. See [[Test-Time Scaling]] for the demand side and
[[AI Agents in Production]] for the capacity chain that FD's estimate feeds.

## Harness operating points are not wins on both axes

[[Replit - Free the Models - Harness Design at the Frontier]] reports four-repeat Max/Astra
results of **72% at $2.11 per task on 113 DeepSWE v1.1 tasks** and **49% at $2.53 on 63
Terminal-Bench 4.0 tasks after excluding three GPU tasks**. Its cheaper one-worker sidekick scores
less well; the reported public Astra xhigh configurations score higher and cost more. Calling the
Max configuration Pareto-efficient means **nondominated among the compared points**, not better
on both quality and cost. Public baselines are not controlled reruns, and the four harness
primitives are not separately ablated.

## Independent task costs narrow the decision-model claims

[[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]] adds
an independent **25,000-review IMDb** run with **jev-1.13.0**: Choice achieved **96.47%** for
**$0.6492 in 22m24s**. That is a measured workload, unlike a generic vendor speed multiplier;
it remains nondeterministic with unknown contamination and does not establish general superiority.
His ModernBERT comparison's **23 minutes of fine-tuning plus seven minutes of evaluation** must
not be relabeled 30 minutes of inference.

[[Siddhant Rai - Jev - Models Built for Decisions Rather Than Text]] adds secondary multi-dataset
reports and task-level calibration failures. Output-token-free billing is not zero output compute,
small decision spaces do not imply easy reasoning, and neither a GLiNER tutorial nor Laya's
architecture reveals Jev's internals. Efficiency still needs a task-quality and decision-risk axis,
not just a valid typed response.

## Global supply scenarios inherit the serving contract

[[Jason Li - How Many AI Agents Could We Run]] contrasts closed-model economic assumptions with
an open-model throughput calculation. Once deployed and fully allocated, its central hardware
supply associated with **2025-2027 shipments** can support a modeled **50-101 million closed-model
sessions** under **2x per-GB HBM4/4E uplift**,
**$30 per active agent-hour**, **$5 per GB300 GPU-hour**, and a **5-10x API-revenue/reference-cost
ratio**. An alternative allocation yields roughly **1.9 billion DeepSeek V4 Pro sessions** at
P90 **50 output TPS/user**.

The latter is not extra capacity or equal task capability; the streaming target excludes first-token
delay. These are capacity scenarios rather than forecasts or provider margins. They complement,
but do not numerically validate, FD's demand-side workload scenario above.

## Conversion and exact speculation have different quality contracts

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] changes the model's
memory architecture and adapts its weights. Its reported 32B GKA throughput at 10 iterations,
**1.50x at 16K** and **2.06x at 128K**, accompanies near-source quality and an explicit
iteration/accuracy tradeoff. This moves a quality-aware operating point, not an unchanged
output-distribution guarantee. Less than **0.5% of donor pretraining tokens** also excludes
the inherited donor cost from the incremental adaptation budget.

Exact speculation instead preserves the target distribution while changing execution.
Samarin's cited Qwen3-4B/GSM8K comparison gives the same **tau=4.2** but **2.1x versus 3.3x**
for EAGLE-3 and DFlash, showing why accepted length alone cannot locate the frontier.
Architecture conversion, draft cache, and kernels can consume one another's savings;
these sources do not establish multiplicative gains from combining their techniques.

## A new generation order is a frontier claim only against its stated baseline

[[Alpha Signal - How Next-Concept Modeling Rethinks AI Text Generation]] reports an architectural
route that changes how many sequential steps generation takes. Next-Concept Modeling generates a
coarse-to-fine hierarchy of discrete codes, one level at a time, with each level's codes predicted
in parallel. Its reported **10–31×** speedups, at comparable or better quality, are against strong
**diffusion** language-model baselines at roughly **100M** generator parameters. The **21×** LM1B
figure was measured on an H100.

In this page's vocabulary, that is a frontier shift within research-scale text diffusion. It is
not yet a point on the autoregressive serving frontier the rest of this page discusses. The
capture gives no speed comparison with autoregressive decoding, no batching or throughput curve,
and no figures for the **725M** scaling run. Its MBR summarization gain spends the speed on more
candidates, which turns a latency gain into a quality gain at fixed time. That is the same
allocation question as any other frontier-moving technique.

## Frontier-moving is conditional on the binding constraint

The intelligentLearn series reaches the same kind of classification as this page by a different
route. Instead of asking whether a technique moves along the frontier or pushes it out, it asks
which ledger (operator work, memory, or request timeline) a technique relieves, and where the cost
reappears. [[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]] names that pattern **cost displacement**. Its paired examples make several of
this page's categories conditional rather than fixed:

- **Paged KV** saves memory and pays in kernel time. The vLLM paper measured its own attention kernel
  as **20 to 26%** slower than FasterTransformer's and says static or compute-bound workloads "may
  rather degrade". Paging also cannot move the memory ceiling set by linear KV growth. Only where
  fragmentation was the binding constraint does it act like a frontier-moving investment.
- **Moving KV out of HBM** relocates the pressure to the interconnect and CPU. The CPU-offload paper
  reports only **37.6%** strong-scaling efficiency from one to eight sockets at short sequences.
- **Disaggregation** is frontier-moving in [[Philip Kiely - The Efficient Frontier of LLM Inference]].
  The design-space study Part 2 reads finds it pays most on prefill-heavy traffic and larger models,
  and that colocation is "actually competitive" on decode-heavy traffic with loose latency targets.
  The study is simulator-based with static traffic, and Kiely's claim is an unmeasured vendor report,
  so the disagreement in scope stays open. Like quantization, disaggregation may be frontier-moving
  for one workload and a tradeoff for another.
- **Continuous batching** changes waiting and slot use, but "does not reduce the per-token operator
  work". That agrees with this page's note that it avoids waiting for a fixed batch without removing
  resource queueing.

[[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]] shows why batch sizing, this page's canonical tradeoff, also has a workload-dependent limit.
Larger batches raise arithmetic intensity only for weight-reading layers. Attention over each
request's own history stays near **8 FLOP/byte**. Memory also caps the batch. In its running case,
moving from short chats to long documents cuts the memory-only ceiling from about **690** to about
**14** requests per replica. The whole latency-throughput curve for long documents therefore sits
lower, and no batch setting on it reaches the compute ridge. Displacement is also one mechanism
behind this page's caution that two isolated gains may fail to multiply: both can be spending the
same resource.

[[intelligentLearn - Designing LLM Inference Systems, Part 3 - How to Evaluate a Change]] adds the measurement rule for placing any technique on the frontier. The axes must be read at
the service boundary: P95 TTFT, P95 token gap, SLO attainment, and goodput counting rejected and
timed-out requests as misses. The comparison's denominator (hardware, precision, request
distribution, SLO) must be held fixed or stated. A faster kernel, a higher cache hit rate, or higher
mean throughput is a local metric and does not locate a point on the frontier. This extends the
hidden-axes warning from the one-L4 example above. All of intelligentLearn's numbers are teaching
estimates or paper-reported results, not new measurements.

## Discounts for delay and admission risk

[[Fireworks AI - Flex and Spot for Background Agents]]

The Flash 1214 price table distinguishes a speed concession from an availability concession. Free cache
hits and unchanged output prices on Flex move the customer's cost differently for long shared prefixes
and long generations; the discount alone establishes no gain in physical throughput.

## A wider batch and a better answer have different costs

[[Alpha Signal - Hashgrid KVBits Long-Context Streams]] reports that KVBits allowed 64 concurrent 32k Qwen3-4B sequences on a 24 GB L4, versus three
with bf16. At maximum batch the reported throughput ratio was 2.01. With the same one to three
streams, decode improved by only 1.09 to 1.13 times.

Extra capacity could serve more users or buy more attempts for one user. In [[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]], three Kimi attempts
cost $9.88 per task on average on Terminal-Bench 4.1. That is not a $10 cap on each task. The
statistic counts any successful attempt. Cost per accepted answer also depends on the expense and
error rate of selecting one. Neither study measures the combined system.

## Open questions

- Depth-pruning gains are reported at aggressive ratios without retraining. Where does the gap between
  constrained optimization and per-block ranking sit once healing is budgeted, and does the healing cost
  belong on the frontier or beside it?
- If demand tracks reasoning-equivalent events rather than users, what measurement would show whether a
  serving-side frontier gain was banked or spent on extra deliberation per task?
- Does the cached-action advantage survive candidate sets that change per state, where "compute the
  expensive side once" stops holding and cache invalidation becomes the cost?
- The scaling section gives functional forms without fitted exponents. What operating point does
  `N* ~ D^1.02` at roughly **310 tokens per parameter** actually recommend for a given budget?
- The primary source is a **vendor** post with no measurements — every claim is directional, and the 4×
  compounding example is illustrative arithmetic rather than a result.
- Does quantization genuinely belong in both categories, or is calling it frontier-moving an artifact of
  treating latency-throughput as *the* frontier and quality as an externality?
- If operating points must be found by sweeps, what does the sweep cost, and who can afford one? This
  advantages large serving operators in a way nobody quantifies.
- Where is the boundary between the frontier and the workload? Reasoning effort and context layout are neither
  tradeoff nor frontier-moving in the serving sense, yet they dominate real bills.
- Does the maturity-headroom relationship hold outside kernels?
- Is disaggregation frontier-moving on decode-heavy traffic? Kiely reports it as frontier-moving in practice, while the simulator-based design-space study read by intelligentLearn finds colocation competitive there. Neither is a controlled measurement on the same workload.

## Related pages

- [[Alpha Signal - How Next-Concept Modeling Rethinks AI Text Generation]]
- [[Diffusion Models]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Jason Li - How Many AI Agents Could We Run]]
- [[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
- [[Siddhant Rai - Jev - Models Built for Decisions Rather Than Text]]
- [[Replit]]
- [[Epoch AI]]
- [[Philip Kiely - The Efficient Frontier of LLM Inference]]
- [[Baseten - Agentic Kernels in Production]]
- [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
- [[LLM Inference]]
- [[Speculative Decoding]]
- [[Prefill-Decode Disaggregation]]
- [[KV Cache]]
- [[Model Quantization and Efficiency]]
- [[GPU Kernel Optimization]]
- [[Inference Serving Engines]]
- [[Serving Benchmarks and Goodput]]
- [[Distributed Training Parallelism]]
- [[Mixture of Experts]]
- [[Reasoning Effort Control]]
- [[Baseten]]
- [[ByteByteGo - How Smart Model Routing Can Cut LLM Costs by 10X]]
- [[Model Routing]]
- [[Megakernels]]
- [[Accelerator Software Externalization]]
- [[Mofi Rahman - Quantizing LLMs on GKE]]
- [[Google Cloud]]
- [[Jacky Kwok et al - Contrastive Language Models]]
- [[Typed Probabilistic Decision Models]]
- [[Embedding Model Selection]]
- [[TypeSafe AI]]
- [[NVIDIA]]
- [[Antonio Tiene et al - Pruning LLMs Like a Physicist]]
- [[FD - Agent Muse Compute Demand]]
- [[Knowledge Distillation]]
- [[Test-Time Scaling]]
- [[AI Agents in Production]]
- [[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 3 - How to Evaluate a Change]]
- [[intelligentLearn]]
- [[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]]
- [[Alpha Signal - Hashgrid KVBits Long-Context Streams]]
