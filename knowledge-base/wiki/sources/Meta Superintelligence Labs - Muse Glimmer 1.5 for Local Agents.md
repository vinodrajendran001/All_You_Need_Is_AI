---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-18-meta-muse-glimmer-1-5
source_title: "Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models"
source_author: "Meta Superintelligence Labs"
source_url: "https://research.meta.ai/blog/muse-glimmer-1-5"
tags:
  - source/summary
  - local-inference
  - quantization
  - speculative-decoding
source_ids:
  - src-2026-12-18-meta-muse-glimmer-1-5
status: active
---

# Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents

## Summary

Meta presents Muse Glimmer 1.5, a dense 30B multimodal model for local coding and tool use, alongside
quantized checkpoints, DFlash-2 drafters and an open inference engine. Its evaluation and deployment
tables describe two different ways to shorten local work: generate fewer reasoning and tool steps, and
accelerate the tokens that remain. The memory estimates depend on cache precision and where the vision
encoder runs.

## Key claims

- The Apache 2.0 release includes full-precision, INT4 and NVFP4 weights plus muse-inference, a local
  server supporting tools and multiple sessions. The model accepts images and video and offers low
  through xhigh reasoning effort.
- At xhigh, Meta reports 74.1 on DeepSWE v1.1 and 65.0 on AutomationBench-AA, versus 63.0 and 57.9 for
  Qwen4-35B-A3B at xhigh. Giving Glimmer Python changes its Chartography score from 29.8 to 78.0.
- Meta targets NVFP4 at Blackwell or newer NVIDIA GPUs and INT4 at a wider range of devices. It reports
  average accuracy degradation across 16 benchmarks of 1.3% and 2.0% respectively.
- With a four-bit KV cache for one million tokens, weights plus cache occupy about 21.8 GiB for NVFP4 or
  22.1 GiB for INT4, excluding roughly 2.5–3.5 GiB of compute and activation buffers. Meta specifies
  512K on 24 GiB GPUs, or 1M with the vision encoder offloaded to CPU.
- Batch-one decode measurements use DFlash-2 with acceptance averaged over reasoning and agent traces.
  The target verifies eight positions per step on M5 Max, including one anchor, and sixteen on the other
  tested devices.

## Why it matters

A local deployment comparison needs to specify the checkpoint, cache, offload policy, drafter and
available tools. Each changes either which tasks fit or how quickly and accurately they finish.

## Tensions / open questions

The results are vendor-reported. Glimmer 1.0 ran at high rather than 1.5's xhigh. The capture omits
numerical throughput and output-token plots, and Meta used an MI300X as a proxy for AMD desktop GPUs.
Average degradation is not a guarantee for any particular workload.

## Affected pages

- [[Meta]]
- [[On-Device Reasoning]]
- [[KV Cache]]
- [[Speculative Decoding]]

## Raw capture

- [[knowledge-base/raw/sources/Muse Glimmer 1.5 Pushing the Frontier of Local Agentic Models]]

## Citations

- Source URL: <https://research.meta.ai/blog/muse-glimmer-1-5>
- Attribution: Meta Superintelligence Labs.

## Related pages

- [[Meta]]
- [[On-Device Reasoning]]
- [[KV Cache]]
- [[Speculative Decoding]]
- [[Alpha Signal - Singularity V3 for Motion and Dialogue]]
- [[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]
