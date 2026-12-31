---
type: concept
created: 2026-08-26
updated: 2026-12-31
tags:
  - concept
  - benchmarks
  - serving
  - evaluation
  - inference
source_ids:
  - src-2026-08-23-wafer-ai-performance-engineering-resources
  - src-2026-08-23-wafer-ai-perf-contributing-source-policy
  - src-2026-08-21-hume-ai-asr-benchmark-optimization
  - src-2026-08-26-bytebytego-how-to-make-llms-3x-faster
  - src-2026-07-17-netflix-in-house-llm-serving
  - src-2026-09-07-semianalysis-tpu-inferencex
  - src-2026-09-08-cohere-megakernel-serving
  - src-2026-09-14-li-long-context-latency
  - src-2026-09-10-lenz-epd-multimodal-serving
  - src-2026-09-28-inferact-tpu-megakernels-kimi-k3
  - src-2026-09-24-modal-quail-billion-tokens-per-minute
  - src-2026-10-02-epoch-agent-population
  - src-2026-10-11-samarin-speculative-decoding
  - src-2026-10-14-vllm-nixl-push-connector
  - src-2026-10-15-netflix-reliable-gpu-compute
  - src-2026-10-21-ant-vllm-humming
  - src-2026-10-26-cerebras-trillion-parameter
  - src-2026-10-29-decagon-autoresearch-inference
  - src-2026-11-15-anshuman-mishra-baseten-2000tps
  - src-2026-10-31-william-morgan-kinference-benchmarks
  - src-2026-11-25-vinod-kv-cache-aware-routing-reproduction
  - src-2026-11-24-vllm-gr-announcement
  - src-2026-11-19-intelligentlearn-inference-systems-part-3
  - src-2026-11-24-intelligentlearn-inference-systems-part-4
  - src-2026-12-12-wenyao-gao-inference-advantage-half-life
  - src-2026-12-22-fireworks-flex-spot
  - src-2026-12-28-vllm-router-agent-aware-scheduling
  - src-2026-12-23-epoch-josh-you-nvidia-rubin
status: active
---

# Serving Benchmarks and Goodput

## Definition

**Goodput** is the rate of requests a serving system completes *while meeting per-request latency targets*, as opposed to throughput, which counts completions regardless of whether they were fast enough to be useful. Serving benchmarks are the instruments that measure it, together with the component latencies it decomposes into: **TTFT** (time to first token), **TPOT** (time per output token), and the service-level objectives layered on them.

## Why it matters

Throughput and latency are in direct tension in LLM serving: larger batches raise tokens per second and simultaneously lengthen the wait for every request in the batch. A system tuned purely for throughput can look excellent on a dashboard while failing most of its users, and one tuned purely for latency can be uneconomical. Goodput is the metric that refuses to let a system optimize one at the other's expense, which is why it is the target that [[Prefill-Decode Disaggregation]] systems explicitly optimize for.

This page also gives the vault its first vocabulary for *how serving systems are measured at all* — before this ingest the vault had no mention of goodput, Orca, or MLPerf.

## The instruments

[[Wafer - AI Performance Engineering Resources]] separates the benchmark stack into three jobs:

- **Defining the metric.** Etalon formalizes TTFT, TPOT, goodput, and latency SLOs for generative serving, and is cited both as the entry-level mental model and as the evaluation standard.
- **Reproducible scenarios.** MLPerf Inference supplies standardized scenarios and load generation; MLPerf Endpoints extends this to endpoint-level interactive generative AI.
- **Realistic load.** ServeGen generates workloads that preserve properties of real production traces, and BurstGPT is a public trace of bursty LLM traffic.

The last category is the one most often skipped. A serving system evaluated on uniform synthetic load can behave completely differently under the bursty, heavy-tailed request-size distributions that real deployments see — which is also why fair scheduling under unknown, unequal request sizes is treated as a first-class serving problem rather than an afterthought.

## The evidence standard

The source's `CONTRIBUTING.md` states the rule this page most wants to preserve: **a performance number requires hardware and software versions, workload shapes or request distribution, precision and algorithm, a baseline, and a correctness method — and if any item is missing, the number is omitted rather than reported.**

Two consequences follow that the vault should apply generally:

- **Vendor peak numbers are not measurements.** Peak FLOPs describe a ceiling under conditions no real workload meets; the source pairs every architecture brief with an ISA or tuning guide for this reason.
- **A speed result without a correctness method is not a result.** This is the same boundary [[Benchmark Optimization]] draws from the opposite direction: there, systems scored well by reproducing flawed reference transcripts; here, a kernel or engine can score well by computing something subtly wrong. Both failures are invisible to the headline number.

## Three ordered questions before accepting an improvement

[[intelligentLearn - Designing LLM Inference Systems, Part 3 - How to Evaluate a Change]] turns the
evidence standard above into a reviewer's sequence. The questions are asked in order, because "a
pass on an earlier question does not answer a later one". First, did the comparison basis change? A
usable comparison makes its denominator explicit: GPUs and auxiliary hardware, precision and model
quality, the joint input/output-length and prefix-reuse distribution, and the SLO. FastDecode is the
worked warning. Its result uses extra whole CPU machines against a baseline on different hardware.
At 128-token sequences, its 13B model's strong-scaling efficiency from one to eight sockets is only
**37.6%**. That does not invalidate the mechanism, but the claim tested is not "same service, same
resources, faster".

Second, did a local metric improve, or did the service? A faster kernel, a higher cache hit rate or
higher mean throughput "can all coexist with a worse service". The service improved only if P95
TTFT, the P95 token gap, SLO attainment and **goodput** move at the boundary. Goodput here counts
only requests that met their objective, with rejected and timed-out requests counted as misses.
Third, what remains unmeasured? The part lists:
- cold versus hot prefixes;
- arrival rate and burstiness;
- the long/short request mix;
- transfer overlap;
- queue-prediction error;
- the distribution from scale-out decision to a ready replica.

[[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]] ties each
unknown to the decision it resolves. It adopts a policy only if those service-boundary results
improve per workload class. As in the rule above, a branch with a missing basis becomes a
measurement task rather than a conclusion. The series also tags each of the 172 papers in its corpus
by how deeply it was read.

## Integration boundaries can erase operational metrics

[[Netflix - In-House LLM Serving]] adds a practitioner counterweight to this page. vLLM emits a large
metric set, but Triton's built-in bridge surfaced only **9 of more than 40 metrics** and omitted token
throughput, KV-cache utilization, and prefix-cache hits. Netflix built a proxy that combines Triton's
HTTP metrics with vLLM's on-disk metrics into one `/metrics` endpoint.

The lesson is not that production needs fewer measurements. It is that wrappers and compatibility
layers can silently discard the engine telemetry needed to interpret a benchmark or diagnose a
regression. Metric selection for alerting remains a separate operational decision, but the raw signals
must first survive the serving stack.

## A speedup number without a batch size is not a measurement

[[ByteByteGo - How to Make LLMs 3X Faster]] supplies the sharpest illustration of this page's
evidence standard. One systematic evaluation of speculative decoding on a 70B model reported **up to
1.96× at batch size 1, declining to 1.21× at batch size 128**, and falling **below baseline**
entirely under higher concurrency.

The same technique, the same model, the same hardware, spanning "nearly 2× faster" to "actively
harmful" — with only the concurrency changing. Any speculative-decoding speedup quoted without its
batch size is therefore uninterpretable, and the marketing convention of reporting the batch-size-1
figure systematically describes the least representative operating point for a loaded server.

Those results motivate a concurrency sweep, not a theorem that all speculation loses as a server
fills. [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] adds long-context,
cache-bound large-batch cases where amortizing history reads can still help. The earlier low-load
argument describes a regime, not the entire technique.

Speculation does not directly accelerate prompt processing, but draft initialization, queueing,
and resource competition can change **time to first token**. Measure TTFT and inter-token latency
under the chosen load instead of assuming one is unchanged and the other improves.

## One accelerator, four normalisations, results from +96% to -30%

[[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]] is the vault's clearest worked example of why the normalisation axis has to travel
with the result. Every figure below describes the **same silicon on the same model** (Qwen3.5 397B, FP8).

- **Normalised by interactivity, at 100 tok/s/user:** Ironwood costs **$0.181/M tokens** against B200's
  **$0.222** and B300's **$0.276** — 19% and 34% lower.
- **At 20 tok/s/user** Ironwood also leads on raw throughput — **9,364 tok/s/chip** versus 8,903 (B200)
  and 8,925 (B300) — giving **50.4% more tokens per dollar than B200 and 96.0% more than B300**.
- **At Google's internal TCO ($1.03/chip-hour), concurrency 256:** the advantage rises to **76.7% and
  130.2%** — but TPU mean TTFT is **5.41s against 3.75s (B200) and 2.40s (B300)**. SemiAnalysis states
  the limit itself: the figure "applies to this datapoint specifically, rather than every latency target."
- **Normalised by end-to-end response time the advantage compresses sharply.** At a 20-second median,
  Ironwood is **$0.098/M against $0.106 and $0.132** — 8% and 25% lower, not 50%. **Around the 30-second
  median point B200 wins outright.**
- **Against a disaggregated competitor it reverses**: GB300 NVL72 disaggregated versus aggregated TPUv7
  gives GB300 roughly **30% better perf/$ in the middle of the curve.**

**50% better, 8% better, or 30% worse, from one article.** The article is careful about this; downstream
citation of it will not be, which is the failure mode this page exists to prevent.

Two provenance caveats belong with the numbers: results are from an **Official Preview** on a single
bring-up model, and Google was presumably involved in the tuning while the NVIDIA configurations may not
have received equivalent attention.

## Synthetic uniform MoE routing understates real-traffic performance

[[Cohere - North Mini Code Megakernel Serving Engine]] inverts a standard MoE benchmarking assumption. Measured with **real expert
distributions the megakernel speedup is 1.32x at batch 8, against 1.14x under uniform synthetic routing**
— the opposite of the usual direction, where synthetic traffic flatters a system.

The mechanism is specific but the lesson is general: real requests concentrate on the same experts,
leaving sparser MoE work and therefore **more scheduling bubbles for the megakernel to absorb**. Uniform
routing removes exactly the load imbalance the technique is good at. Anyone benchmarking an MoE serving
path with synthetic uniform traffic is measuring the wrong distribution.

## Full-server throughput is not a matched-work completion time

[[Cohere - North Mini Code Megakernel Serving Engine]] reports a **1.28x average decode-throughput
gain** on LiveCodeBench v6 even though its run takes **6,141 seconds**, against vLLM's **5,428**.
The runs generate **4,933,421** and **3,394,164 tokens**, respectively, yielding **803 versus 625
tok/s**. The numerator changed as well as the elapsed time.

The full-server test includes prefill and continuous batch refilling, unlike a decode-only
microbenchmark. It still measures output-token throughput, not a fixed-output completion time
or request goodput under a latency target. The metric, generated work, and operating point must
travel with the ratio.

## Long-context latency needs a functional form

[[Jason Li - Latency Scaling Differences for GPT and Claude Models]] fits the same quadratic-capable
model to four APIs. Terra and Sol strongly favor curvature (`p=8.87e-19` and `1.48e-10`), while
Sonnet and Opus do not. The useful benchmark lesson is methodological: a few context-length points
cannot establish linear scaling, and a ten-million-token extrapolation is not a measurement.

Because TTFT includes the entire service path, the result should be reported as provider behavior
under the stated cache and request setup, not as an inferred attention implementation.

## Topology comparisons need a shared SLO

[[Tanya Lenz - EPD Disaggregation for Multimodal Model Serving]] compares aggregated, colocated, and
heterogeneous EPD at an ITL-under-100-ms goodput SLO. The detailed results show crossover behavior:
TTFT can improve while end-to-end latency regresses as decode grows. Reporting only the vendor's
5x/7x maxima would erase the workload surface that determines the winner.

## The headline is the best point on a curve the vendor usually published too

Two vendor posts ingested in September 2026 show the same pattern from opposite directions, and both
supply the correcting number themselves.

[[Modal - Hitting a Billion Tokens per Minute on One GPU]] leads with **over a billion tokens
processed per minute per H100** and **more than 10x faster than the vLLM baseline**, at **under 6
cents per billion tokens** on Modal's own service. Read one paragraph further and those figures belong
to **one multi-join query**. The cross-workload number from the same release is **1.84x faster than
vLLM, geometrically averaged** over the published AI-SQL benchmark — and Modal states that Quail
*falls behind* vLLM on an agent-trace benchmark, with two benchmark queries deliberately designed to
expose future weaknesses. Publishing your own loss is the behaviour this page's evidence standard
asks for and rarely gets; the 10x is still the number that will be quoted.

[[Inferact - 700 TPS on Kimi K3 - A Case for TPU Megakernels]] shows the same compression in the
title. "Over 700 tokens/s" is **709 vs 452 tokens/s (1.57x) at acceptance length 6 with speculative
decoding at batch 8**, on a **~8.5 ms decode step evaluating 1 anchor and 7 proposed continuations
per launch**; at acceptance length 3 the same configuration gives **350 vs 229 (1.53x)**. The "nearly
2x" claim is a different configuration again — **batch 1 with no speculation, 249 vs 127 tokens/s
(1.96x)** — and without speculation the margin decays monotonically to **1.36x (865 vs 636) by batch
8**. Three numbers, one post, three operating points.

Note a collision worth avoiding: Inferact's batch-1 figure of 1.96x is a **hardware-plus-kernel
comparison**, while the 1.96x recorded in the section above is **speculative decoding's own batch-1
speedup** from a different source. They are unrelated, and the coincidence is a reminder that a ratio
is meaningless without its two terms.

Against the `CONTRIBUTING.md` standard this page adopts, both reports are incomplete in instructive
ways. Inferact supplies no confidence interval, no energy or cost-per-token figure, no full
methodology and no independent reproduction, and its baseline is a **hand-written TPU kernel against a
published vLLM GB200 recipe** — the same asymmetry the SemiAnalysis section above labels
"apples-to-bananas," where the configuration difference was worth more than the hardware difference.
Its correctness method is a numerical-regression check (**0.944 on GPQA-Diamond, 0.972 on GSM8K**
under greedy decoding at maximum reasoning effort), which clears the "a speed result needs a
correctness method" bar only in its weakest form. Modal describes its **own cost model as crude and
based on peak hardware rates**, noting that it "errs on the side of over-estimating peak performance"
— this page's rule that vendor peak numbers are not measurements, applied by a vendor to itself.

## Concurrent agents are defined by the latency and activity denominator

[[Jason Li - How Many AI Agents Could We Run]] reports DeepSeek V4 Pro reference deployments at
**31.4 sessions per GPU at P90 50 output tokens/second/user**, versus **14.4 at 100**.
Those are alternative streaming targets, not a single throughput figure. Output rate also omits
time to first token: selected Kimi K3 configurations meeting 50, 100, and 200 TPS targets report
P90 first-token delays of **39.8, 12.4, and 4.6 seconds**, respectively. Different deployment
configurations prevent reading that sequence as a one-variable scaling law.

The workload denominator matters just as much. Epoch's TraceLab analysis contains **3,390
session/model groups from 3,382 sessions**. An AgentX root includes its subagent tree, while
TraceLab may not capture the full tree. Adjusted active time excludes identified human waits,
caps other gaps at five minutes, and
retains tool waits. These are not counts of unique users or independent workers.

Retained-cache, frozen-price estimates are not observed bills, and capable output per second is
not task acceptance. Carry these definitions into any supply model instead of converting
sessions/GPU directly into productive people/GPU.

## Acceptance, arithmetic examples, and operating-point comparisons are different evidence

[[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]] gives the same cited
**tau=4.2** for EAGLE-3 and DFlash on Qwen3-4B/GSM8K, but **2.1x versus 3.3x** speedups.
Accepted length does not capture serial drafting, verification width, cache traffic, or
scheduler overhead. Check whether a paper's length includes the correction/bonus token.

The survey's **2.95x serial / 3.51x parallel** example is an idealized calculation, not a
measurement. Its DSpark comparisons fix either aggregate throughput or per-user generation
speed in different experiments. Gains on these two slices must not be added or presented as
one configuration improving both axes by their separate maxima.

Report target and drafter, hardware and engine, prompt/output distributions, batch/concurrency,
sampling and correctness contract, all auxiliary memory, and the matched serving objective.
A long-context cache allocation or high acceptance rate is not a proxy for end-to-end goodput.

## A clean isolation also removes a production effect

[[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]] is a comparatively complete
report by this page's standard: hardware (two `p5en.48xlarge` nodes with 8x H200 and EFA), software
versions (vLLM 0.29.0, NIXL 1.4.1, driver and EFA stack), model and precision (Qwen3-32B, BF16), a
swept workload (1k–16k input, 1–8 QPS, 128 output tokens), an explicit baseline (pull mode on the same
cluster), and published reproduction scripts. Its omissions are instructive: no variance or iteration
count despite per-iteration result files, no goodput at a stated latency objective, and no correctness
method, such as checking that the two connectors emit identical tokens.

Two reading rules follow. "Up to 3x" TTFT and "up to 30%" per-token latency are the sweep's extreme
cells — about **1,744 versus 540 ms** at 8 QPS and 16k input, and about **10.4 versus near 7 ms** at
4–8 QPS and 16k — while light-load cells are nearly identical. And disabling prefix caching on the
decoder, so every request transfers its full cache, is the right isolation for attributing a transfer
mechanism, but it removes a production effect that would let some requests skip the transfer
altogether. The post also describes push's per-token latency as staying flat while its own figures show
it rising from around 5.6–5.8 ms to near 7 ms: check a prose summary of a curve against the curve.

## Fleet goodput is a different quantity with the same intent

[[Netflix - Reliable GPU Compute for Training and Inference]] uses goodput for "the useful work the
fleet completes", because a job held back by one slow GPU can look healthy on an uptime chart. That is
not this page's request-level definition — completions that meet per-request latency targets — and the
two should not be compared numerically. They share the same refusal to count capacity or tokens that
delivered no usable work.

Netflix's three objectives (availability, job-start success, and job success) are each split into
hardware, driver, platform, and user causes, so a miss points at the responsible layer. The reported
**>99.95%** GPU-node availability and job success rising from **~98% to above 99.5%** are first-party,
without a measurement window, fleet size, or denominator definitions; the article's promised
illustrative targets do not appear in the capture. See [[GPU Fleet Reliability]].

## A serving comparison can change the backend and the arithmetic together

[[Ant Group and vLLM - Humming Quantized Inference Kernels]] supplies three distinct
measurement boundaries: cold compilation, warmed isolated GEMMs with cold L2, and a
DeepSeek-V4.1-Flash serving sweep on **eight H20 GPUs with TP=8**. Multi-fold microbenchmark
speedups must not be substituted for the reported **14%-43%** serving-throughput range.

At concurrency **64**, output rises **442.37 to 633.94 tokens/s** and mean time per output
token falls **123.25 to 85.70 ms**. But Marlin W4A16 uses BF16 activations while Humming
W4A8 uses tokenwise FP8; only the MXFP4 weights remain unchanged. The comparison therefore
does not isolate a backend change. The prose supplies neither a task-quality check for that
precision change nor a complete request distribution. Record these as attributed timing
reports, not validated quality-equivalent wins under this page's evidence standard.

Mean time-to-first-token reductions of **25%-32%** are not tail-latency improvements or
SLO-qualified goodput. One library's format support, one kernel's speed, and one deployment's
accepted outcomes require different tests.

## Tokens per megawatt at a matched generation speed is a goodput-style proposal, not yet a measurement

[[Sarah Chieng - How Cerebras Deploys Trillion-Parameter AI Models]] restates the tension this page
opens with in pipeline terms: "smaller micro-batches make each request even faster, while larger
micro-batches increase total throughput". It then argues that "neither concurrency nor batch size
tells you exactly how efficiently an inference system performs", and proposes "total token throughput
per unit of power (e.g. tokens per second per megawatt), when measured at the same output generation
speed".

The shape is familiar from this page. [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
compares cost per million tokens at a fixed speed per user, and
[[Jason Li - How Many AI Agents Could We Run]] counts sessions per GPU at a P90 per-user output rate.
Cerebras keeps the fixed speed and puts power in the denominator. Fixing the speed is what makes the
metric goodput-like: a system cannot buy throughput by slowing every user's decode. It also refines the
rule from [[ByteByteGo - How to Make LLMs 3X Faster]] above rather than contradicting it: a batch size
is needed to read a speedup, and the post's point is that a batch size is not enough to judge
efficiency.

It is narrower than goodput as defined on this page. One matched speed is not a per-request target met
by a stated share of requests, so it carries no percentile, and, as the concurrent-agents section above
notes for output rates, it says nothing about time to first token. The post does not say which speed
to match, though the SemiAnalysis results above show that the operating point can decide the winner.
Nor does it say whether total token throughput counts prompt tokens, which matters when its
illustration assumes a 256k average request size, or where power is measured.

Against this page's evidence standard, the post is a proposal rather than a result. Its headline, "to
run multi-trillion parameter models at 1000-2000+ tokens per second", names no model, hardware count,
baseline, or correctness method, so the standard above would omit it, and the post reports no figure
in its own proposed metric. It is an undated vendor post.

## Production replay is a joint distribution, not an average request rate

[[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]] makes
the realistic-load requirement operational. Redaction must preserve token-length distributions,
prefix reuse, timing, and concurrency. Its open-loop Rust runner keeps scheduled arrivals
coming when responses slow, exposing queue buildup instead of reducing offered load with
server speed.

The post distinguishes two tests. **Capacity sweeps** warm the server and reset prefix
cache per load step. **Production-shaped replay** retains evolving cache state, bursts, and
autoscaling delays. Resetting away the very locality being evaluated would change the
second experiment into the first. Candidates use the same request pool and schedule;
repeated baselines establish noise, and invalid runs are not scored as losses.

The target is **requests per second per GPU within each endpoint's production latency
limits**. The reported **1.05x-2.50x** rows concern separate configurations/interventions,
not additive or compound gains. Baseline wording conflicts: the lead-in allows SGLang defaults
or an already tuned setup, while the following paragraph calls each starting point the
production configuration. Preserve that ambiguity instead of describing the table as one
controlled fleet-wide comparison.

These are first-party serving results, not an all-in cost accounting. Excluding replay
requests from draft training/checkpoint selection does not make repeated optimization against
that replay independent prospective validation. Quality-changing interventions also require
a separate quality contract; latency-qualified throughput cannot establish it.

## Decomposing a headline into what it was measured on

[[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]] applies this page's reading
method to a vendor rate from outside the vendor. Baseten's **2,060 tokens/s** on 8 × B300 decomposes
into **2.71 ms per step** and about **5.6 tokens per step**, with each step a speculative draft-verify
cycle on one decode demo (Tetris HTML, thinking disabled). The source records its own rounding gap:
5.6 tokens per step implies about **2,066** and **1,697** TPS, not 2,060 and 1,740.

Against the evidence standard, the headline has hardware, precision and a workload shape but no
baseline and no correctness method. The author notes "No independent GPU timing or
numerical-equivalence result is claimed here", and the **0.484 ms** per token that plain decoding would
need to beat is "a threshold, not a measured baseline or speedup". The rate is also single-job, so it
is not a goodput figure at all. The million-token prefill ("roughly twelve seconds") is a separate
result that uses approximate bounded replay.

Compare `## The headline is the best point on a curve the vendor usually published too`. Inferact's
step evaluates 1 anchor and 7 proposed continuations; Baseten's evaluates 1 anchor and up to 6 drafts.
The ratios are not comparable.

## A disciplined vendor benchmark can still pick its baseline

[[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]] is Buoyant's first-party
test of its own router. On disclosure it meets most of this page's standard: **vLLM 0.31.0**,
**Qwen-3.8-27B-FP8**, **3 pods on L40S GPUs per arm**, **GuideLLM 0.8.1**, stated workload shapes,
hypotheses and primary metrics fixed in advance, a control workload, three trials per condition, and 95%
CIs from a paired hierarchical bootstrap. Routing does not change outputs, so no correctness check is
needed.

The weak point is the baseline. The comparison is a plain Kubernetes Service, where kube-proxy picks a
random pod per connection and GuideLLM opens "a new connection for almost every request". No other
cache-aware router was tested.

The capacity result is a goodput measurement in this page's sense: requests per minute meeting **90% of
TTFT ≤ 8 s** (shared-prefix) or **≤ 4 s** (multiturn). The headline "**7.4×**" compares peaks at
different concurrencies, **14.0** (at 16) against **103.0** (at 32). At concurrency 4 the ratios were
**2.1×** and **1.5×**. The SLOs were chosen so both arms could attain them, yet the Service arm attained
neither at any concurrency.

## A reproduction agrees on direction and diverges on magnitude

[[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]] is an independent, self-reported rerun of the Buoyant
benchmark above, on one shared node of RTX 6000 Ada GPUs (the L40S die, capped at 300 W against
350 W) inside a nested k3s cluster. It kept the vLLM version, the model and the bootstrap method, and
changed four things this page cares about. The SLOs were recalibrated to 1.2× its own idle uncached
TTFT, **10.0 s** and **5.0 s** against the blog's 8 s and 4 s, because prefill ran about 22% slower. A
custom client replaced GuideLLM to get paired schedules. Arms ran back-to-back on disjoint GPUs in
alternating order. Prefix caches were reset before every run.

Every headline holds in direction, and the magnitudes split both ways:

| Metric | Reproduction | Blog |
| --- | --- | --- |
| Median TTFT, shared-prefix | −93.6% | −95% |
| Median TTFT, multiturn | −54.0% | about −65% |
| Peak goodput, shared-prefix | **2.9×** (7.1 → 20.9 req/min) | **7.4×** (14.0 → 103.0) |
| Peak goodput, multiturn | **4.1×** (15.5 → 64.4 req/min) | **3.5×** |

Three results bear on how serving benchmarks are read.

- **"Identical hardware" has to be measured.** On the control workload, which has no shared prefixes,
  the router's arm was about 9% faster where the blog found no difference. Telemetry showed one pool
  near 2,080 MHz and the other near 1,225 MHz at the same power, and a per-pod probe after all GPUs
  were heat-soaked gave a ratio of 1.012. The author cannot separate a thermal advantage from load
  awareness in that row.
- **A goodput SLO can reverse the ranking past saturation.** At concurrency 32 both arms served about
  the same throughput, but the cache-aware arm's SLO attainment fell to 0 while random routing kept
  6-21%. Even balancing makes every request queue alike and miss together. In the author's words,
  goodput "rewards variance near the SLO cliff", so a goodput curve should be compared below its knee.
- **A negative control makes a routing claim causal.** In a pool-size sweep, one pod per pool leaves
  the router no choice, and the gain was not significant (1.10× multiturn, 0.97× shared-prefix). It
  rose to 3.25× / 1.97× with two pods and 3.61× / 2.93× with three. The blog tested one pool size.

The two accounts disagree about the blog's own method. The reproduction says "The blog fired both
arms simultaneously". The blog's text in the vault says the arms "ran one after the other, and order
alternated between conditions", but also that latency requests "were sent at identical times". The
vault cannot resolve which is right. The reproduction's own summary pitch quotes the favourable
multiturn goodput (4.1× against 3.5×) and says in words where routing stops helping, but gives no
number for the shared-prefix shortfall (2.9× against 7.4×), so a reproduction's headline can favour
one slice just as a vendor's can.

## One chart family, several measurement protocols

[[vLLM-GR Team - Announcing vLLM-GR]] shows how a cross-hardware latency chart can mix protocols in
one figure. Its P99 comparisons span four NVIDIA GPUs and two Ascend NPUs, but the post says the
runs used "different timing definitions, sample counts, and backend settings". Only the RTX PRO 6000
protocol is complete: 48 timed batches after three warmups, HTTP excluded, catalog constraints off.
L20 points used 100 to 1,000 timed batches. On Ascend, two backends used a catalog constraint table
and the third's setting "was not recorded". On RTX PRO 6000, SGLang Beam also searched a candidate
pool twice the beam width, where vLLM-GR and NVIDIA SID-GR used one equal to it. The headline, the
lowest P99 at batch sizes 4 and 8 on all six accelerators, holds at beam width 256; at width 128 and
at batch 1 the winner varies. This page's standard applies directly: compare within a panel, read
the headline as the best slice, and note that the post reports neither throughput nor recommendation
quality, so none of these latencies is a goodput.

## Same optimizer, different objective functions

[[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]] argues that as optimization gets
cheap, choosing the target becomes the scarce skill: "Everyone will soon have access to the same
optimizer. Nobody else has access to your objective function." His example: an agent told to
maximize per-user decode speed may admit fewer concurrent requests, so "the benchmark improves, and
everyone else waits longer in the queue." Someone must decide how much extra time to first token a
gain in interactivity is worth, and the answer differs for "a coding agent, a chatbot and a voice
assistant." This is the vault's goodput warning restated for agent optimizers. A metric with no
explicit trade-off will be gamed by the agent optimizing it, not only by a vendor. It is argued, not
measured.

## What a background job pays for waiting

[[Fireworks AI - Flex and Spot for Background Agents]]

A background benchmark can count successful jobs delivered by morning per dollar. Measuring only the
roughly 100 tokens per second quoted for running Flash 1214 Flex requests would miss admission delays,
abandoned work and the cost of fallback.

## Same cache hit rate, earlier first token, nearly the same finish

[[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]] compares its experimental router against version 0.1.15 using consistent hashing. On the
colocated AgentX Full replay with 16 H20-3e GPUs and 128 concurrent sessions, both builds reached
about 95% prefix hits. Mean client time to first token fell from 21.23 to 15.65 seconds. Mean
end-to-end latency fell only 1.71%, and output throughput rose 0.14%. Each point came from a single
replay. The changes extend beyond affinity, and the new combined queue time is an estimate.

[[Epoch AI - What Nvidia's Rubin Means for AI Compute Growth]] shows why a user's target matters even for hardware comparisons. Epoch derives 2.2 to 4.8 times
as many tokens per GPU for Rubin versus GB300 serving DeepSeek-V4 Pro at 75 to 100 tokens per second
per user. That range straddles the peak FP8 ratio of 3.5. A capacity claim needs an operating point
and a definition of a timely completion.

## Open questions

- Goodput requires a chosen SLO, and the SLO is a product decision. How should benchmarks compare systems whose users have genuinely different latency requirements?
- Public traces such as BurstGPT age as usage patterns shift, particularly as agent traffic replaces chat traffic. What keeps workload generators current?
- Agentic workloads have very different shapes — long tool-augmented sessions, bursty parallel sub-agent calls, heavy prefix reuse. The source lists session-aware and agentic scheduling as an unsettled frontier rather than a solved measurement problem.
- How should benchmarks account for prefix cache hit rates, which can dominate real performance but depend entirely on traffic locality?
- Can a benchmark meaningfully score a disaggregated system end to end, when its cost structure depends on interconnect properties the benchmark does not control?
- When a vendor publishes both a single-query maximum and a geometric mean over its benchmark suite, should the geometric mean be treated as the citable headline by default — and what would make that convention stick outside the vendor's own post?
- TTFT, TPOT and goodput all presuppose per-request latency targets. What metric applies to a prefill-only workload with one output token per request, where the requests are generated by a planner rather than waited on by a user?
- For a fleet that both trains and serves on shared GPUs, how should fleet-level goodput (useful work completed) be connected to request-level goodput (completions under latency SLOs)?
- Power-normalised throughput needs a boundary and an operating point: chip, system, or facility power, and which per-user speed? The Cerebras proposal specifies neither, so two vendors could both report tokens per second per megawatt and still not be comparable.
- How much of a cache-aware router's measured gain survives against a session-affine or another prefix-aware baseline, rather than random routing? The first comparison used random routing. **Updated 2026-11-27:** the independent reproduction, [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]], also compares only against random routing. It argues against ClientIP session affinity and consistent hashing but tests neither. The later vLLM-Router replay above includes consistent hashing, but changes more than routing.

## Related pages

- [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- [[Decagon]]
- [[Automated AI Research]]
- [[Ant Group and vLLM - Humming Quantized Inference Kernels]]
- [[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]]
- [[Netflix - Reliable GPU Compute for Training and Inference]]
- [[GPU Fleet Reliability]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]
- [[Jason Li - How Many AI Agents Could We Run]]
- [[Epoch AI]]
- [[Netflix - In-House LLM Serving]]
- [[ByteByteGo - How to Make LLMs 3X Faster]]
- [[Wafer - AI Performance Engineering Resources]]
- [[Benchmark Optimization]]
- [[Inference Serving Engines]]
- [[Prefill-Decode Disaggregation]]
- [[LLM Inference]]
- [[Multi-Turn Evaluation]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[AI Agents in Production]]
- [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
- [[Accelerator Software Externalization]]
- [[SemiAnalysis]]
- [[Cohere - North Mini Code Megakernel Serving Engine]]
- [[Megakernels]]
- [[Cohere]]
- [[Inferact - 700 TPS on Kimi K3 - A Case for TPU Megakernels]]
- [[Modal - Hitting a Billion Tokens per Minute on One GPU]]
- [[Speculative Decoding]]
- [[Sarah Chieng - How Cerebras Deploys Trillion-Parameter AI Models]]
- [[Cerebras]]
- [[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]]
- [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]]
- [[Baseten]]
- [[Kubernetes]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[vLLM-GR Team - Announcing vLLM-GR]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 3 - How to Evaluate a Change]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]]
- [[intelligentLearn]]
- [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]
- [[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]]
- [[Epoch AI - What Nvidia's Rubin Means for AI Compute Growth]]
