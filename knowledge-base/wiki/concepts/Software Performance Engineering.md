---
type: concept
created: 2026-08-07
updated: 2026-12-31
tags:
  - concept
  - performance
  - systems
  - optimization
source_ids:
  - src-2026-08-07-dean-ghemawat-performance-hints
  - src-2026-08-21-ben-joffe-fast-day-of-week
  - src-2026-07-22-mitchell-hashimoto-simd
  - src-2026-09-13-sumit-scaling-distributed-systems
  - src-2026-09-22-lemire-summer-ai-optimization
  - src-2026-10-29-decagon-autoresearch-inference
  - src-2026-11-04-bytebytego-netflix-performance-agents
  - src-2026-11-04-x-town-square-rebuild
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-05-intelligentlearn-inference-trade-offs-part-1
  - src-2026-11-19-intelligentlearn-inference-systems-part-3
  - src-2026-11-24-intelligentlearn-inference-systems-part-4
  - src-2026-11-23-tomassetti-legacy-modernization-measured
  - src-2026-11-15-lewis-won-triton-to-cute-flashattention
  - src-2026-12-16-huggingface-tokenizers-v1
  - src-2026-12-23-miroshnikov-decomposition
  - src-2026-12-24-dmtrkovalenko-fframes
  - src-2026-12-24-matsakis-rust-runtime-safety
  - src-2026-12-29-tselovalnikov-removing-layers
status: active
---

# Software Performance Engineering

## Definition

Software performance engineering is the disciplined design, estimation, measurement, and improvement of a system's use of time, memory, bandwidth, synchronization, and code size. It combines algorithmic reasoning with profiles and representative benchmarks rather than treating optimization as either intuition-only or a late cleanup phase.

## Why it matters

AI systems inherit ordinary software bottlenecks around parsing, scheduling, memory allocation, data movement, serialization, and concurrency. Model-level gains can be erased by inefficient host code, while faster foundational libraries compound across training, inference, evaluation, and agent runtimes.

## Current synthesis

[[Jeff Dean and Sanjay Ghemawat - Performance Hints]] suggests a practical priority order:

1. **Estimate:** use operation counts and rough costs to reject bad designs early.
2. **Measure:** profile production-like workloads and maintain stable microbenchmarks.
3. **Fix structure:** improve algorithms, APIs, and data flow before tuning instructions.
4. **Avoid work:** add fast paths, precompute, defer, cache, specialize, and move work out of loops.
5. **Improve representation:** use compact layouts, contiguous storage, smaller indices, and fewer allocations.
6. **Amortize overhead:** batch APIs, locks, I/O, and boundary crossings.
7. **Control code size:** avoid unnecessary inlining and template expansion.
8. **Parallelize carefully:** verify that spare compute exists and contention or memory bandwidth will not dominate.

[[SIMD]] fits near the end of this hierarchy. Vector instructions can provide large gains for regular data-parallel work, but only after measurement identifies a suitable hot path and the surrounding memory behavior can feed the execution units.

[[Ben Joffe - A Faster Way to Calculate the Day of the Week]] adds a worked arithmetic case study. It derives multiply-add-shift replacements for division and modulus, checks the identities over the target date range, inspects generated assembly, and benchmarks architecture-specific variants. The durable method is not the weekday formula itself: optimization should move from algebraic derivation to proof, exhaustive correctness checks, machine-code inspection, and measurement. Such transformations belong only in demonstrated hot paths because readability and portability can cost more than the saved cycles.

## Design tensions

Performance is multi-dimensional. Lower latency can increase total CPU use; compact representations can raise decode cost; caching can increase memory; parallelism can reduce wall time while worsening contention. The right objective must include the workload, deployment hardware, service-level goal, and maintenance budget.

## Fast now and scalable later are different claims

[[Sumit K - Scaling Simplified]] distinguishes performance from scalability with a deliberately
simple example: a service can respond well for **100 users** and fail at **10,000**. Vertical,
horizontal, and diagonal scaling, caching, sharding, load balancing, and asynchronous work are
candidate interventions, not automatic improvements.

The source's title promises "millions" but supplies no benchmark, capacity model, or real case
study. Its durable contribution is therefore diagnostic: measure whether the bottleneck is compute,
state, data placement, synchronous coupling, or coordination before selecting a scaling pattern.
Microservices buy independent scaling at the cost of network, consistency, deployment, and
observability complexity; they are not a performance technique by themselves.

## AI changes the cost of searching for optimizations

[[Daniel Lemire - A Summer of AI Optimization]] reports large gains across six mature libraries after
AI made more benchmarked experiments affordable. The techniques were known, and the results remain
specific to one CPU and named datasets. The transferable claim is process-level: lower experiment
cost can reopen optimization work that was previously uneconomic, but every accepted change still
needs a workload-specific benchmark.

## Cheaper search still needs falsifiable experiments and an honest noise floor

[[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]] extends
the AI-assisted library-optimization example to an inference service. Each proposal includes
an explanation, concrete intervention, predicted measurement, and falsification condition.
Repeated baseline runs distinguish a win from noise; the same workload and schedule make
candidates comparable, and Invalid is kept separate from Worse.

The process follows the estimate-measure hierarchy rather than replacing it with agent
confidence. Local draft acceptance, kernel timing, or cache behavior must translate into
requests per second per GPU under endpoint latency limits. Confirmed changes become a working
baseline without deleting the original reference, and combinations require ablations.

The first-party results remain workload/hardware-specific and have conflicting baseline
descriptions. Budgets, pinned artifacts, and cheap preflight checks make exploration more
controlled, but no all-in cost comparison establishes how much the automation itself saves.
The useful generalization is experimental discipline for automated candidate generation,
not a promise that more optimization attempts always pay.

[[Lewis Won - Rewriting My Triton FlashAttention Kernel in CuTe DSL, One Optimisation at a Time]] adds
a hardware confound to the noise floor: "A kernel at a lower clock looks slower for reasons unrelated to
its code". Its protocol runs each GPU kernel back to back for 4 s, interleaved over 3 rounds with 30 s
cool-downs, sampling every 10 ms. At N = 4096 both custom kernels sat at the 220 W power cap in 93–98%
of samples. Non-causal times "jump between two speeds for every kernel", so a 1% gap there is noise.
The profiler fixes the clock, so its "durations are not wall-clock speeds" and its gains cannot be
added to the harness's. The author's rule generalizes beyond kernels: "Interleave, cool down, and
record clock, power and throttle reasons next to every time." The results are self-reported on one
consumer GPU.

## An agent can find the waste while measurement decides what ships

[[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]] relays a Netflix production
system that applies the experimental discipline above to service code rather than to an inference
stack. A manual profiling loop depends on a few experts, so only major incidents get attention and
"Smaller but steady resource drains go unnoticed". Netflix instead feeds profiler call stacks (JVM
async-profiler or Java Flight Recorder, py-spy, Go pprof) to an LLM that matches them against known
anti-patterns. A key lesson was scoping: without strict package-prefix rules, the model spent
reasoning tokens on garbage collection, kernel syscalls, and framework overhead that application
developers cannot change.

The reported findings are large but per-service: a quadratic Java Streams reduction wasting **8.8%**
of CPU; a per-request regex using **46%** of one service's CPU time, made **22** times faster by a
lookup table; a per-call HashSet behind **47%** of heap collections and out-of-memory crashes; and a
metrics-counter lookup taking **66%** of CPU against **0.3%** for business logic. As in the
self-improving inference stack above, the agent does not judge its own result. A change must pass
existing tests, then run as a canary beside an identical baseline, where CPU, median and P99
latency, and allocation rates are compared without any AI model. Only an improvement "with zero
increase in error rates" becomes a pull request, and a human decides.

The account also partly answers the open question below about encoding performance invariants in CI.
Netflix's Pattern Catalog, a Git repository of plain Markdown rules, is matched against each pull
request by a fast regex or symbol check, and only on a hit does an LLM read the diff and comment.
That gates on known patterns rather than on noisy benchmarks, so it cannot catch a novel regression;
those still depend on production profiling. The account is secondary, relays a conference talk, and
gives no fleet-wide savings, false-positive rates, or pull-request acceptance counts.

## Two application cases: a stalled event loop and a harness hot path

[[X Engineering - Rebuilding the Global Town Square from Scratch]] shows a fault that looked like a
slow dependency. On X's production fleet in October, each rendering worker's event loop was busy about
67% of the time at the median and 84% at p95, so a 1-second timeout on one upstream request fired on
1–9% of logged-out renders even though the service answered in about 25 ms; X spread the traffic
across more workers. Packing startup modules cut the signed-in entry from 754 startup files to 182 and
the logged-out entry from 582 to 10. Loading the stylesheet before scripts cut lab first contentful
paint for a logged-out profile from 3,064 ms to 1,984 ms on a slow profile. X itself calls its
old-versus-new comparisons "lab numbers from one laptop."

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] applies the same discipline to an agent
harness. Reusing the connected-apps list cut turn preparation to 24 ms and, in a controlled test, made
the median response finish 13% sooner; `droid exec` median time to the first model request fell from
1,741 to 646 ms. Between the August 25 and October 20 releases, median first paint fell from 1,839 to
488 ms and time to first prompt from 1,876 to 618 ms; about 6,000 modules are no longer parsed at
launch, and CI fails any change pushing first-keystroke p95 above 250 ms. Parallel sessions now add
about 20 MB each instead of about 350 MB per process, and median quit time fell from 648 to 30 ms. In
one production turn the model request is 97% of the wait for the first token. These are first-party
figures measured under mixed conditions.

## Estimate, name the binding constraint, then measure at the service boundary

The intelligentLearn series applies the estimate-measure hierarchy above to an LLM serving cluster.
That partly answers the first open question below, on extending a CPU-oriented framework to GPU and
distributed ML systems.

**Estimate with three ledgers.**
[[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]] reads every slow
request in an operator ledger, a memory budget, and a request timeline. It notes that "Counting only
operators misses queueing and admission effects; counting only memory misses latency". The estimates
are deliberately back-of-envelope. They include a ridge of about **295 FLOP/byte** from vendor
constants, KV at **320 KiB per token**, and a long-document concurrency ceiling of about **14** per
replica. The part also keeps their limits visible. Summed operator bytes are not measured traffic,
and an uncited 40% efficiency assumption is labelled as such. Its sensitivity result is that
finishing the long-document prefill within 2 s would need about **76%** of dense peak. That leads to
an ordering rule in the spirit of this page: "first test isolated-request execution feasibility on
an empty system, then investigate queueing and colocation interference".

**Judge a reported improvement with three ordered questions.**
[[intelligentLearn - Designing LLM Inference Systems, Part 3 - How to Evaluate a Change]] asks
whether the comparison basis held, whether a local metric or the service improved, and what remains
unmeasured. A usable comparison has an explicit denominator: GPUs and auxiliary hardware, precision
and model quality, the joint input/output-length and prefix-reuse distribution, and the SLO. A
faster kernel, a higher cache hit rate, or higher mean throughput is a local metric, and the part
warns that these "can all coexist with a worse service". It matches the Decagon rule above that
local wins must translate into requests per GPU under endpoint latency limits, reached from the
reviewer's side rather than the optimizer's. A pass on an earlier question does not answer a later
one.

**Leave unknown branches labelled as measurements.**
[[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]] works the case
to one computed ceiling and one conditional choice that "stays labeled as arithmetic". Every
remaining branch becomes a measurement in a plan that ties each unknown to the decision it resolves.
Adoption requires per-workload-class gains in P95 TTFT, the P95 token gap, SLO attainment, goodput,
and timeout, rejection, and quality outcomes. Its appendices then audit the evidence itself,
separating 15 deeply read papers from 146 used only for placement and 11 read only at abstract
level. The same evidence standard is applied to the literature as to a proposed change.

## A quadratic access pattern the agent's own tests could not see

[[Federico Tomassetti - Legacy Modernization with LLMs, Measured]] reports a performance defect in an
agent-written RPG-to-Java translation. Reading a record by its key was fast, but every sequential READ in
the original became "a separate query that scans the whole table, so the time grows with the square of
the number of records": reading **10,000** records in key order took about **20 seconds** where a single
query needs a hundredth of a second. The agent's tests did not reveal it "because they run on a handful
of records, and our database was empty". The defect sits in one runtime class, so one fix should cover
every program.

The authors say they "did not study it properly"; this is a first look, not a benchmark. Their stated
remedy matches this page's argument: define benchmarks on representative data, decide what is
acceptable, and examine what they did not, such as several users and jobs working in parallel.

## A correctness survey as the release gate

[[Hugging Face - tokenizers v1.0.0 Faster Correct Everywhere]] pairs a large speedup with a published parity check. Before calling the rewrite 1.0, the team encoded about 588 million documents and conversations with the most-used Hub tokenizers and compared IDs against 0.23.3. They report "exactly the same ids … in 99.99% of encodes", with differences confined to rare scripts on BERT-style tokenizers. Two caveats keep it honest: the survey ran on a release candidate (1.0.0-rc.6.dev.0), and an aggregate 99.99% can hide per-language regressions. The design choice is still worth recording. For a library whose output is another system's input, a behavioural diff across real usage is the correctness test, and the authors note that "other libraries are still ahead on some benchmarks".

## Work removed from the interactive path

[[Yuri Miroshnikov - Decomposition Is Not Microservices]]

A useful control for a process merge is a path that shares the new package but keeps its original
network call. Esquire saw little change there while two reads that lost a hop fell from 24.8 to 16.0 ms
and 5.3 to 2.9 ms under eight synchronous callers.

[[dmtrKovalenko - fframes]]

The fframes preview changes its work queue when the user scrubs: prepare only the requested frame
instead of filling the normal buffer. This targets interaction latency, a different metric from
full-video render throughput.

## What would justify deleting a layer or a check

[[Sergey Tselovalnikov - Software Innovation from Removing Layers]] argues that cheaper implementation can make a narrower abstraction economical, especially when
the generic one hides a useful capability. [[Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal]] suggests a different exchange: prove an invariant
during development and remove a check from the execution path where the proof permits it.

Neither essay measures a speedup. The relevant comparison includes maintenance or proof work after
later changes, the frequency of the saved operation and whether the replacement preserves the same
contract. A change that moves cost to CI can still pay off on a hot path, but only if the path is
actually hot.

## Open questions

- How should this CPU-oriented framework be extended to GPU kernels and distributed ML systems?
- Which microbenchmarks reliably predict full agent and inference-service behavior?
- How can performance invariants be encoded in CI without making benchmarks noisy or hardware-dependent?
- How often do catalog-matched pull-request comments flag real regressions? Netflix's Pattern
  Catalog moves known anti-patterns into CI, but the relayed account reports no precision, recall,
  or developer-acceptance rate.

## Related pages

- [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- [[Decagon]]
- [[Serving Benchmarks and Goodput]]
- [[Automated AI Research]]
- [[SIMD]]
- [[Ben Joffe - A Faster Way to Calculate the Day of the Week]]
- [[GPU Execution Model]]
- [[AI Accelerator Architecture]]
- [[LLM Inference]]
- [[ML Systems at Scale]]
- [[Abseil]]
- [[Sumit K - Scaling Simplified]]
- [[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]]
- [[Netflix]]
- [[X Engineering - Rebuilding the Global Town Square from Scratch]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[intelligentLearn - From Symptoms to Fixes - Part 1 - Start with the Machine]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 3 - How to Evaluate a Change]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]]
- [[intelligentLearn]]
- [[Federico Tomassetti - Legacy Modernization with LLMs, Measured]]
- [[Lewis Won - Rewriting My Triton FlashAttention Kernel in CuTe DSL, One Optimisation at a Time]]
- [[Hugging Face - tokenizers v1.0.0 Faster Correct Everywhere]]
- [[Hugging Face]]
- [[Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal]]
- [[Sergey Tselovalnikov - Software Innovation from Removing Layers]]
