---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-29-alphasignal-atomicchat-atomic-engine
source_title: "AtomicChat's Atomic Engine Hits 122 Tokens per Second on Local AI Inference"
source_author: "AlphaSignal newsroom"
source_url: "https://alphasignal.ai/repo/atomicchat-s-atomic-engine-hits-122-tokens-per-second-on-local-ai-inference"
tags:
  - source/summary
  - local-inference
  - speculative-decoding
  - kv-cache
  - quantization
  - mixture-of-experts
source_ids:
  - src-2026-12-29-alphasignal-atomicchat-atomic-engine
status: active
---

# Alpha Signal - AtomicChat Atomic Engine Local Inference

## Summary

This is a newsroom report by [[Alpha Signal]] on Atomic Engine, an MIT-licensed fork of llama.cpp
released by AtomicChat. The claimant throughout is AtomicChat. The article relays figures that "come
from the project's benchmarks" and reports no measurement of its own. The fork combines three
local-inference techniques in one llama.cpp-compatible server:

- speculative decoding with draft heads that reuse the already-loaded target model;
- low-bit "TurboQuant" formats for the KV cache and for weights;
- SSD streaming of mixture-of-experts weights that exceed available RAM.

The headline sentence is: "AtomicChat reports that its Inkling 2 Mini model reaches 122 tokens per
second on an M5 Max, compared with 40 tokens per second on stock llama.cpp." AtomicChat also claims
"unchanged accuracy for that result and roughly half the resident RAM when experts stream from disk."
The article adds its own caution that the speed result and the half-RAM claim "should also be
evaluated separately, since one measures decoding speed and the other measures capacity."

## Key claims

### Draft heads that share the target's state

- For Gemma 4, the `gemma4_assistant` head "shares the target tokenizer and KV cache". A dedicated
  scheduler overlaps draft computation with target verification, "avoiding a second full model load".
- On an M4 Max, AtomicChat reports a 30% to 50% short-prompt throughput gain for Gemma 4 26B-A4B and
  31B with F16 KV caches. "Dense targets record acceptance rates of 85% to 88% in those tests."
  Gemma 4 26B rises from 83.6 to 110.8 tokens per second at `n=128`. Gemma 4 E4B rises only from 90.3
  to 94.3.
- For Qwen 3.6, NextN head weights sit inside a combined `*_MTP.gguf` file, and the drafter reuses the
  loaded `llama_model`. Qwen 3.6 35B-A3B MoE gains 28% to 36% with acceptance of at least 78%. The
  dense 27B gains 5% to 7% "because draft computation consumes a larger share of its runtime."
- Speculative gains decline as acceptance falls. AtomicChat's results "move from acceptance in the
  mid-80% range at `n=128` to the high-60% range at `n=512`." The capture does not define `n`.

### TurboQuant for the cache and the weights

- A Walsh-Hadamard rotation precedes low-bit quantization, spreading outliers across each block. KV
  precision is chosen at runtime with `-ctk` and `-ctv`.
- The published KV formats are `turbo2` (2 bits, about 6.4× smaller than F16), `turbo3` (3 bits, about
  4.3×, the "Project-recommended default with Metal TurboFlash") and `turbo4` (4 bits, about 3.8×, a
  "Higher-fidelity fallback").
- Backend support differs by format:
  - Metal has a TurboFlash decode kernel for `turbo3`, but it is disabled by default on Apple10 chips.
  - CUDA fully supports `turbo3` and `turbo4`; `turbo2` uses a reference path.
  - HIP and ROCm kernels were validated on RDNA3, RDNA4, MI300X and MI355X.
- The `TQ3_1S` and `TQ4_1S` weight formats apply the same rotation with Lloyd-Max quantization at
  conversion time. Their published file sizes are 25% to 35% smaller than Q8_0.

### Experts on SSD, and the stack

- Atomic Engine "can leave nonresident experts on SSD and load them as routing decisions require
  them". AtomicChat says this allows "some models" to run with roughly half the resident RAM. Throughput then depends on "SSD bandwidth,
  access latency, expert size, and routing patterns". A model that already fits in RAM "will generally
  obtain little benefit".
- On Qwen 3.6 35B-A3B MoE, NextN drafting with `turbo3` raises throughput from 61.8 to 82.7 tokens per
  second at `n=128`, "a gain of about 34%". The same configuration reduces KV memory by approximately
  4.3× relative to F16. The example command uses a Q4_K_XL quant, at most 2 draft tokens and an
  8,192-token context.
- The fork keeps llama.cpp's OpenAI-compatible server, web interface, GGUF tooling and `--mmproj`
  projector loading. The published Qwen files use importance-matrix calibration with the NextN head
  active, and the draft-head tensors stay at Q8_0 "to protect acceptance rates".

## Why it matters

The report gives acceptance rates for some configurations and describes how they decline. Gemma's
assistant shares the target's KV cache, whereas the Qwen example reuses a loaded model. Either
choice can leave more room for context than loading a separate draft model (see [[KV Cache]]).

The dense-versus-MoE gap puts numbers on a mechanism. Drafting pays when a target step is expensive
relative to a draft step. A sparse model with about 3 billion active parameters per token gains
28%–36%, while a dense 27B gains 5%–7%. The article supplies the explanation; it is not an ablation.

The report also separates three resources that one headline can blur: decode speed, KV memory and
resident weight memory.

## Tensions / open questions

- The article relays the project's benchmarks without reporting an independent replication. It
  lists sensitivity to "prompt length, generation length, sampling settings, thermals, and backend
  versions."
- The 122 tokens-per-second result comes with no quantization, context length, prompt or output
  length, or list of enabled features. The capture does not say which of the three techniques produced
  it, or which llama.cpp version served as the baseline.
- "TurboQuant KV and weight formats are lossy." The no-loss claim covers only the Inkling 2 Mini
  result, and the capture gives no quality figure for `turbo2`, `turbo3` or `turbo4`.
- The vault describes TurboQuant as rotation, scalar quantization and QJL bias correction
  ([[Prateek Singh - KV Cache and TurboQuant]]). This capture names a Walsh-Hadamard rotation and
  Lloyd-Max for weights but never mentions QJL. Whether the fork implements that stage is not stated.
- The wording "its Inkling 2 Mini model" is ambiguous. [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
  describes training Mini. AtomicChat reports a runtime result; the article does not identify the
  exact model build. The "AtomicChat 26B" comparison in
  [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] used a different machine and
  runtime and does not establish that it tested the same weights.
- SSD streaming "can reduce throughput when storage reads enter the critical path", and no throughput
  is reported for a streamed configuration. Because Atomic Engine is a fork, adopters must track its
  compatibility and update cadence relative to upstream llama.cpp.

## Affected pages

- [[Speculative Decoding]]
- [[KV Cache]]
- [[Model Quantization and Efficiency]]
- [[Mixture of Experts]]
- [[Thinking Machines]]
- [[Alpha Signal]]

## Raw capture

- [[knowledge-base/raw/sources/AtomicChat's Atomic Engine Hits 122 Tokens per Second on Local AI Inference]]

## Citations

- Source URL: <https://alphasignal.ai/repo/atomicchat-s-atomic-engine-hits-122-tokens-per-second-on-local-ai-inference>
  (the captured link carried `utm_campaign` and `utm_source` tracking parameters, removed here).
- Attribution: AlphaSignal newsroom (capture `author` field, brackets stripped). The underlying claims
  are AtomicChat's. The article links the repository's MTP and TurboQuant design notes and AtomicChat's
  Hugging Face collections; none of them was captured or followed.
- Dates: published December 29, 2026 (capture frontmatter), used for the source ID; captured December
  30, 2026. A paywall banner at the top of the capture is excluded.

## Related pages

- [[Speculative Decoding]]
- [[KV Cache]]
- [[Model Quantization and Efficiency]]
- [[Mixture of Experts]]
- [[Alpha Signal]]
- [[Thinking Machines]]
- [[Qwen]]
- [[Prateek Singh - KV Cache and TurboQuant]]
- [[Siddhant Rai - TurboQuant - Online Vector Quantization]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]]
- [[Alpha Signal - Unsloth Runs DeepSeek Flash 1214 From SSD]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
- [[Alpha Signal - Hashgrid KVBits Long-Context Streams]]
