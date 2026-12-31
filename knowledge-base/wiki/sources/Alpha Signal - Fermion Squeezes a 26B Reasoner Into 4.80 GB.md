---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-27-alphasignal-fermion-neutrino-2
source_title: "Fermion Research Squeezes a 26B Reasoner Into 4.80 GB With Neutrino-2"
source_author: "AlphaSignal newsroom"
source_url: "https://alphasignal.ai/model/fermion-research-squeezes-a-26b-reasoner-into-4-80-gb-with-neutrino-2"
tags:
  - source/summary
  - quantization
  - local-inference
  - looped-transformers
  - kv-cache
source_ids:
  - src-2026-12-27-alphasignal-fermion-neutrino-2
status: active
---

# Alpha Signal - Fermion Squeezes a 26B Reasoner Into 4.80 GB

## Summary

This is a newsroom report by [[Alpha Signal]], credited to the "AlphaSignal newsroom", on
[[Fermion Research]]'s Neutrino-2 launch. It appeared four days after Fermion's own post, summarized
at [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]. The report ran no tests. Every
number in it is attributed to Fermion. What it adds is plain-language explanation of quantization,
looped models, speculative decoding and the KV cache, plus its own caveats and a verdict on where the
model fits.

It describes Neutrino-2 as "a sub-2-bit compression of Thinking Machines Lab’s Inkling-2-Mini" (see
[[Thinking Machines]]). "Its 4.80 GB checkpoint is 10.87 times smaller than the 52.14 GB 16-bit
weights and 4.07 times smaller than the official 19.53 GB release." The verdict is conditional: "Those
results make Neutrino-2 a plausible primary model for local workloads represented by the evaluation,
provided independent testing confirms Fermion’s measurements."

This page records what the report adds and where it departs from the primary post. The full figures
are on the primary post's page.

## Key claims

### Quality

- "Fermion reports that the compressed model retains 98.8% of the official release’s average score
  across nine benchmarks, scoring 86.97% versus 88.01%. It matches or exceeds the larger release on
  four tests."
- The report's table shows "Seven of the nine per-benchmark results". It leaves out GSM8K and MBPP+.
  The primary post shows both as small losses (96.36% vs 96.44% and 76.19% vs 76.46%).
- The report does its own subtraction. On GPQA-Diamond, "graduate-level science performance falls 6.82
  percentage points"; "IFEval drops 3.33 points and MMLU-Pro loses 1.85 points".
- "The published summary does not include confidence intervals, so the narrow gains should not be
  treated as conclusive improvements. The GPQA-Diamond loss is large enough to affect deployments
  centered on advanced science questions."

### Explanations it adds

- Sub-2-bit means "its weight representation averages fewer than two bits per parameter".
- In a looped model, "Any approximation introduced by quantization can therefore pass through the
  block many times and accumulate."
- "Single-stream generation often spends more time moving weights from memory than performing
  arithmetic." Fermion's kernels keep "an expanded copy out of memory".
- The KV cache "grows with context length and can consume more memory than compressed weights during
  long sessions."

### Speed and serving

- On a 16 GB M5 MacBook Air the report lists "102.1 tokens/s sustained, up to 150 tokens/s in bursts"
  with the 131 MB draft head, 80.5 tokens/s on "Math workloads with reasoning", 44.4 without the head
  and 17.3 on CPU alone.
- Fermion measured AtomicChat 26B at 26.3 tokens/s and Bonsai 2.5 27B at 16.2. The report puts the
  CPU result in proportion: it "slightly exceeds the reported GPU result for Bonsai, while AtomicChat
  remains faster than the CPU-only configuration". It adds that "Throughput will vary with prompt
  length, output length, sampling settings, and hardware."
- A section headed "A 131 MB drafter doubles throughput" says verification of "up to 16 proposed
  tokens in parallel" raises "reported throughput from 44.4 to 102.1 tokens/s". Drafting "is designed
  to preserve its output distribution" because the full model checks each token.
- For the H100 figure of 2,073 tokens/s at batch 288 and 78 GiB, the report notes that it "describes
  total batched throughput and does not provide per-request latency". Fermion's private datacenter
  kernels have "not published comparable performance figures".

### Memory, deployment and licence

- A "full 131,072-token context uses 6.3 GB of total RAM on a 16 GB MacBook Air, including 0.85 GB for
  the cache." "At a 65,000-token context", prefill is 1.85 times and generation 1.35 times faster than
  with an FP16 cache.
- "Fermion currently distributes the KV implementation as a compiled binary and says it plans to
  publish the source later. That source gap matters for teams that require auditable inference
  components."
- On Collider, BFCL "does not measure multi-step reliability or tool safety". "Configured MCP services
  and other external tools may still transmit data over the network, so privacy depends on the
  complete agent configuration."
- The weights' licence covers "organizations with less than $1 million in revenue and less than $1
  million raised"; others "need a commercial license".
- The report closes with limits. "The fit narrows for advanced science workloads, organizations
  outside the community-license thresholds, and teams that require fully inspectable inference code."
  "Independent reproduction across supported hardware will determine how closely the published
  quality, memory, and speed results carry into production."

## Why it matters

This is the second source on Neutrino-2 and the first from outside Fermion. It is not independent
evidence, since it relays Fermion's measurements. Its value for [[Alpha Signal]] is as an example of
the outlet's caveated relay. It repeats vendor figures, then names what they lack: confidence
intervals, per-request latency, published source and multi-step agent tests. For [[Fermion Research]],
it turns the launch's open-but-licensed packaging into deployment boundaries: science-heavy work,
companies above the licence thresholds, and teams that must audit their inference code.

## Tensions / open questions

The report departs from the primary post in several places:

- **Hardware support.**
  - It lists "Apple silicon running macOS 26 or later", which the primary post does not mention.
  - It gives "At least 8 GB of VRAM" for NVIDIA. The primary post says "6 GB GPUs run it with experts
    in system memory, 8 GB or more for full speed".
  - It omits the primary post's AMD and Intel (`--backend vulkan`) and CPU (`--backend cpu`) options,
    although its own table reports a CPU-only speed.
- **Reasoning settings.** It lists "`none`, `low`, `medium`, and `high`" effort settings. The primary
  post shows only the `medium` default and `--effort high`.
- **Licence scope.**
  - The report says "The Collider CLI and `fermion` tooling use Apache-2.0". The primary post gives
    Apache-2.0 only for Collider and describes the pip package as shipping "compiled kernels".
  - The report omits the primary post's "register once" condition for small companies.
- **"Doubles throughput" uses the best workload.** The report drops the primary post's label: 102.1
  tok/s is structured output at T=0.0. On my arithmetic, 102.1 ÷ 44.4 ≈ 2.3×, but on math 80.5 ÷
  44.4 ≈ 1.8×.
- **Smaller details.** The report turns the primary post's "65K" into "65,000-token"; the primary post
  gives no exact count. Its client example uses `api_key="local"` where the primary post uses
  `"fermion-local"`.
- **What it leaves out.** Its table drops two losses, so four of the seven rows shown are ties or
  gains, against four of nine overall. It also omits several primary-post claims:
  - the Qwen4-35B-A3B head-to-head and its −8.3 GPQA-Diamond deficit;
  - the "142×" and intelligence-density claims;
  - the vendor-suite caveat on rival retention figures;
  - the "up to 90%" cost claim;
  - the five-prompt quality check behind the speed table.

## Affected pages

- [[Alpha Signal]]
- [[Fermion Research]]

## Raw capture

- [[knowledge-base/raw/sources/Fermion Research Squeezes a 26B Reasoner Into 4.80 GB With Neutrino-2]]

## Citations

- Source URL: <https://alphasignal.ai/model/fermion-research-squeezes-a-26b-reasoner-into-4-80-gb-with-neutrino-2>
- Attribution: AlphaSignal newsroom.
- Published December 27, 2026 and captured December 30, 2026. The captured link carried `utm_campaign`
  and `utm_source=newsletter` parameters, removed here. The paywall banner at the top of the capture
  is not part of the report.

## Related pages

- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[Fermion Research]]
- [[Alpha Signal]]
- [[Thinking Machines]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
- [[Alpha Signal - Unsloth Runs DeepSeek Flash 1214 From SSD]]
- [[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]
- [[Model Quantization and Efficiency]]
- [[Speculative Decoding]]
- [[KV Cache]]
- [[On-Device Reasoning]]
