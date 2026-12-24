---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-18-alphasignal-loyalai-6gb
source_title: "LoyalAI Squeezes a 27B Agent Model Into a 6GB File"
source_author: "AlphaSignal newsroom"
source_url: "https://alphasignal.ai/model/loyalai-squeezes-a-27b-agent-model-into-a-6gb-file"
tags:
  - source/summary
  - quantization
  - qwen
  - local-inference
source_ids:
  - src-2026-12-18-alphasignal-loyalai-6gb
status: active
---

# Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB

## Summary

AlphaSignal examines LoyalAI's early ternary derivative of Qwen3.8-27B. The release packages 26.9
billion parameters in a 6.16 GB download and reports better tool-use scores than its parent. The article
pairs model-card figures with a memory estimate and a runtime compatibility warning that substantially
narrow what the file size implies for local agents.

## Key claims

- Most decoder weights use three values, while the output head and embeddings retain separate Q3_K and
  Q2_K formats. The resulting GGUF occupies 6.16 decimal GB, about 8.7 times smaller than the listed
  53.8 GB 16-bit model.
- The original mix of linear and full attention remains. At an estimated 64 KiB of cache per token, a
  262,144-token window requires 16 GiB for cache alone, bringing weights, recurrent state and cache to
  about 21.9 GiB before other buffers.
- LoyalAI stores weights in a rotated basis that requires a matching patch to a pinned llama.cpp
  revision. A stock runtime may load the file yet produce invalid output; clients also need to parse
  Loyal's tool-call format.
- The model card reports gains on six evaluations, including 76.2 versus 71.2 on BFCL v3 and 84.2 versus
  72.8 on Tau3-bench compared with the 16-bit parent.

## Why it matters

A model can fit on disk, load without an error and still fail at inference. Runtime compatibility,
context headroom and correctly parsed tool calls are separate acceptance tests.

## Tensions / open questions

The scores compare different checkpoints and cannot separate post-training from quantization. Memory
numbers are estimates excluding some backend and system overhead, and there is no independent workload
latency or quality measurement.

## Affected pages

- [[Qwen]]
- [[Model Quantization and Efficiency]]
- [[KV Cache]]
- [[Alpha Signal]]

## Raw capture

- [[knowledge-base/raw/sources/LoyalAI Squeezes a 27B Agent Model Into a 6GB File]]

## Citations

- Source URL: <https://alphasignal.ai/model/loyalai-squeezes-a-27b-agent-model-into-a-6gb-file>
- Attribution: AlphaSignal newsroom.

## Related pages

- [[Qwen]]
- [[Model Quantization and Efficiency]]
- [[KV Cache]]
- [[Alpha Signal]]
- [[Alpha Signal - Unsloth Runs DeepSeek Flash 1214 From SSD]]
- [[Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents]]
