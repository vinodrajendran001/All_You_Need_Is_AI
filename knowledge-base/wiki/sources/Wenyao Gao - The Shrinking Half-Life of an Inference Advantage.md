---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-12-wenyao-gao-inference-advantage-half-life
source_title: "The Shrinking Half-Life of an Inference Advantage"
source_author: "Wenyao Gao"
source_url: "https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage"
tags:
  - source/summary
  - inference
  - serving
  - kernels
  - accelerators
source_ids:
  - src-2026-12-12-wenyao-gao-inference-advantage-half-life
status: active
---

# The Shrinking Half-Life of an Inference Advantage

## Summary

Wenyao Gao argues that "AI agents are commoditizing inference performance by making it dramatically
cheaper to catch up to a known performance target." His evidence is one result, which he links but
did not produce. Starting from a working DeepSeek-V4.1-Flash runtime on Blackwell, "an agent roughly
doubled batch-size-1 decode speed in a day, for just a few hundred dollars in API calls". That matched
"SGLang's specialized path, the product of 54 days of hand-tuning in public." From there he draws
four consequences. A general optimization is worth much less when rivals can copy it quickly. Private,
traffic-specific forks of open engines will multiply. The scarce input becomes the objective function,
not the optimizer. And the CUDA moat should be measured as "time to competitive performance", while
decisions made earlier in the stack get more expensive relative to software. This is an opinion essay
with illustrative arithmetic. Apart from the linked benchmark, it reports no measurements.

## Key claims

### Every optimization now has an expiration date

Inference optimization is "close to an ideal problem for agents: the search space is huge,
correctness is testable and a speedup shows up in minutes." He reports that at the Triton Developer
Conference in October, kernel engineers had "moved up a level", encoding knowledge into workflows and
skills and reviewing agent PRs.

His worked example: a **$100,000** a day serving bill cut by **10%** saves **$10,000** a day. If
upstream vLLM takes two months to match it, being first is worth "about **$600,000**". If an agent lets
others reproduce it in two weeks, it is worth "**$140,000**, less than a quarter as much." A figure
caption adds "**$900K** when tuned to your own traffic". "The more general an optimization, the faster
it gets commoditized"; the more it depends on "my own traffic, hardware topology and latency targets,
the longer it keeps its value".

### General engines as the common ancestor of private runtimes

"**The economic justification for general-purpose software starts to weaken as the marginal cost of
specialization approaches zero.**" At **10,000** GPUs, "a 1% throughput gain is worth roughly 100
GPUs." Few specialized engines (single-model runtimes, megakernels) "became what people deploy". Even
the hand-tuned V4.1-Flash path came from the SGLang project itself. He still expects "far more
specialized engines in production". SGLang and vLLM could become "more dominant as open-source
projects while fewer large deployments run them unmodified", ending up as "the common ancestor of
thousands of them". He sees a new axis of competition: "how easily a coding agent can understand,
modify, verify and keep optimizing a framework". A provider's moat shifts to "how fast it can turn
real user traffic into the next round of serving-stack improvements."

### The objective function is the scarce input

"**Everyone will soon have access to the same optimizer. Nobody else has access to your objective
function.**" His example: an agent told to maximize per-user decode speed may admit fewer requests at
a time, so "the benchmark improves, and everyone else waits longer in the queue." Someone must decide
how much extra time to first token a gain in interactivity is worth, and the answer differs for a
coding agent, a chatbot and a voice assistant. For agent workloads, "Raising KV cache hit rate from
95% to 96% sounds minor, but it removes 20% of the input tokens you still have to prefill." He
expects inference engineers to move "out of the kernel and into storage, networking and distributed
systems".

### Measure the CUDA moat as time to competitive performance

AMD uses its GEAK agent to rewrite SGLang kernels for Instinct GPUs. But "an agent is only as
productive as its compiler, profiler, libraries and reference implementations, and that's still where
CUDA is strongest." His proposed test: give the same agent a reference implementation, the hardware,
documentation, profilers and a fixed budget, then ask how much of the gap remains after a day, a week
or a month. "A chip that launches at 60% of NVIDIA and reaches 95% in a week is a very different
business from one that takes eighteen months."

### The cost of changing your mind rises down the stack

The cost of a wrong decision rises down the stack. A wrong tile size costs an afternoon. Parallelism
costs a redeploy, and the prefill-to-decode ratio weeks of reconfiguration. Attention architecture
costs "another training run", memory bandwidth "the next silicon generation", and rack power density
years of datacenter work. His Amdahl's Law version: a "100x improvement in kernel engineering
productivity can turn months of optimization into hours", but chips still need fabrication, packaging
and qualification, and "no amount of coding agent productivity gets you a grid connection three
years earlier." Agents "could simultaneously erode NVIDIA's software moat and strengthen the economic
case for programmable hardware."

## Why it matters

[[Accelerator Software Externalization]] records an untested forecast that a Fable-class model can
rebuild CUDA for under $1m and notes that it lacks a pass criterion. Gao offers one:
budget-fixed time to competitive performance. He also explains why CUDA's tooling advantage may
survive cheap kernel generation, which ties to [[AI-Generated Kernels]]. His "common ancestor" thesis
gives [[Inference Serving Engines]] an economic explanation for single-model engines. His objective
function argument restates, from the operator's side, the vault's warnings in
[[Serving Benchmarks and Goodput]] that an optimized number can worsen user experience. The 95%→96%
arithmetic matches [[KV Cache]], where a drop from 95% to 90% doubles uncached prefill.

## Tensions / open questions

- The anchor result is secondhand. The capture links ultrafast-bench but reproduces no setup, number
  or verification method. "Roughly doubled" and "level with" are unquantified here, and the vault does
  not hold that benchmark.
- The savings figures are illustrative. The **$900K** "tuned to your own traffic" value appears only
  in a figure caption, with no derivation.
- Gao concedes that a specialized lead "tends to get absorbed upstream" and that few specialized
  engines were deployed, yet predicts many more. The prediction is a bet on agent maintenance costs,
  not an observation.
- "Time to competitive performance" is proposed, not run. No chip has a published curve.
- [[Ian Barber - All Models Are Hardware Co-Design]] makes the complementary point on the training
  side: cheap kernels leave the architecture fitted to its training hardware. That is Gao's
  "attention architecture" rung, which takes another training run to change.

## Affected pages

- [[Accelerator Software Externalization]]
- [[AI-Generated Kernels]]
- [[Inference Serving Engines]]
- [[Serving Benchmarks and Goodput]]
- [[KV Cache]]

## Raw capture

- [[knowledge-base/raw/sources/The Shrinking Half-Life of an Inference Advantage]]

## Citations

- Canonical URL: <https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage>
- By Wenyao Gao on edwingao.com, published December 12, 2026; captured December 16, 2026. The
  captured link carried a `utm_source` parameter, removed here.
- Linked and relayed, not in the vault: the ultrafast-bench result, SGLang's `sgl-nvidia-mega`
  repository, and AMD's GEAK MLA optimization blog.

## Related pages

- [[Accelerator Software Externalization]]
- [[AI-Generated Kernels]]
- [[GPU Kernel Optimization]]
- [[Megakernels]]
- [[Inference Serving Engines]]
- [[Serving Benchmarks and Goodput]]
- [[KV Cache]]
- [[Prefill-Decode Disaggregation]]
- [[NVIDIA]]
- [[DeepSeek]]
- [[Tomas Pueyo - Hardware Is Software]]
- [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- [[Anshuman Mishra - I Reverse Engineered Baseten's 2000TPS Inference Engine]]
- [[Ian Barber - All Models Are Hardware Co-Design]]
