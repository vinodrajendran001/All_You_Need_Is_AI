---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-alphasignal-local-llm-efficiency-playbooks
source_title: "Three new efficiency playbooks for AI agents running on local LLMs"
source_author: Alpha Signal
source_url: ""
tags:
  - source/summary
  - quantization
  - local-inference
  - mixture-of-experts
  - coding-agents
source_ids:
  - src-2026-12-07-alphasignal-local-llm-efficiency-playbooks
status: active
---

# Three new efficiency playbooks for AI agents running on local LLMs

## Summary

An Alpha Signal newsletter article, clipped without frontmatter or byline. Its premise is that
local coding agents need compressed models that survive long, multi-step tool use, and that "Until
recently, compressing models broke multi-step reasoning and tool use". It describes three
Qwen-based answers: **NariQ** (Nari Labs), agent-aware post-training quantization of the dense
Qwen3.8-27B; **Ternary Bonsai 2.5 27B** (PrismML), ternary weights for the same base; and
**Edge0-145B**, a rebuilt, 4-bit post-trained version of the Qwen3.8-Flash-Next mixture-of-experts
model that spreads its memory across VRAM, system RAM and NVMe. It closes with hardware-tier advice
and a caution that "launch figures remain vendor-reported". It is a newsletter relay of vendor
claims, with no independent testing.

## Key claims

### Why agents broke the old quantization playbook

"At around 4 bits, coding agents hold up": the NVFP4 version of Qwen3.8-27B "stays within 1.6
points" of BF16 on Terminal-Bench "and matches it on DeepSWE". Below 4 bits, long-horizon tasks
fail: a 3-bit quantization stays within one point on AIME math (**96.9%** vs **97.7%**) "but the
precision drops significantly on the DeepSWE benchmark" (no figure given). The cause is compounding
error: a DeepSWE task "averages **150** tool calls over **50** minutes with a median context of
**92,000** tokens", so small token-level mistakes accumulate into "bad tool calls, repetitive loops,
and derailed fixes".

### NariQ: pure post-training quantization, calibrated on agent traces

Standard PTQ "calibrates on short web text and grades itself on perplexity score, which misses agent
behavior". NariQ makes two changes:

- **Agent-aware calibration** on BF16 coding-agent traces, with the error objective kept "strictly to
  model-written tokens" so tool outputs do not drown the signal, mixed with general prompts.
- **Sensitivity-based bit allocation**: rotated weights encoded with "trellis codes", bit widths
  assigned per layer by estimated error, "with a 2-bit floor".

On Qwen3.8-27B it "matches BF16 within noise" at **3.0** bits per weight (**10.1 GB**) and **2.5**
bits (**8.4 GB**): DeepSWE **47** and **46** solved tasks vs **44**, and Terminal-Bench 2.1 at
**102%** and **96%** of BF16. A nari-llama.cpp fork tuned for Blackwell (SM120) reaches **89 to 112**
tokens per second at 4K context on an RTX PRO 6000.

### Ternary Bonsai 2.5 27B: 1.76 bits, recovered tool use

Ternary weights (-1, 0, +1) at **1.76** bits per weight shrink the **53.8 GB** FP16 checkpoint to
**5.93 GB**. Bonsai 2 "collapsed on long workflows due to looping and unnecessary reasoning";
Bonsai 2.5 adds a weight-optimization pipeline. "On PrismML's benchmarks", DeepSWE goes from **0.0%**
to **27.0%** (~90% of FP16's **30.1%**), SWE-bench Verified from **60.8%** to **75.6%**, and tool
calling across five suites "matches full precision (**77.2** vs. **77.7**)", though Terminal-Bench
2.1 "trails FP16 by **10.7** points". A built-in MTP draft head for speculative decoding lifts decode
from **111** to **204** tokens per second on RTX 4090 GPUs.

### Edge0-145B: architecture and memory co-design

Edge0 runs at **91.7** tokens per second in agent decode (**69.9** for chat) on one RTX 4090. The
argument: decode speed depends on "how many active bytes of weights stream out of GPU memory per
token, rather than total parameter count". Two levers:

- **Latent MoE**: **512** smaller experts per layer, **10** active per token ("around **10.12**
  billion active parameters").
- **Tiered memory**: a **51.2 GB** n-gram embedding table read from an NVMe SSD, hot and warm experts
  split between VRAM and system RAM, and a **1.26B** MTP draft head.

At Q3_K or NVFP4 it streams "roughly **4 to 5 GB** per token, on par with Bonsai 2.5's ~**5.9 GB**
dense inference while holding five times the total parameter capacity". "On Edge0's evaluations", it
beats Qwen3.8-Flash-Next on DeepSWE and Terminal-Bench 2.1 and "trails slightly" on GPQA-Diamond.
Streaming offloaded experts over host RAM and PCIe "explains why its 4090 speed lands at half of
Bonsai 2.5's VRAM-resident pace". Requirements: **106.3 GB** of NVMe, **23.1 GiB** of VRAM and
**31.3 GiB** of system RAM; no official Ollama or llama.cpp support yet; its Community Model License
1.0 requires a separate commercial license "for hosted model services or bundled assistants".

### Implications

- Match compression to the hardware ceiling: Bonsai 2.5 for **8 to 12 GB**, NariQ on **12 to 16 GB**
  cards, Edge0-145B "on beefy workstations that require coding accuracy".
- "Evaluate inside your own agent harness": "Vendor scores shift sharply across scaffolds."
- Architectures, quantization formats, draft heads and kernels "are converging into vertically
  co-designed stacks", and past **100,000** tokens the KV cache's VRAM use "starts to become
  prohibitively large", so KV and activation quantization "can be the next efficiency unlock".

## Why it matters

The vault's [[Model Quantization and Efficiency]] material mostly judges compression by perplexity
or short benchmarks. This piece makes long-horizon agent tasks the test, with a specific failure
mechanism (error compounding over ~150 tool calls) and three distinct remedies: better calibration
data, extreme low-bit training recovery, and redesigning a [[Mixture of Experts]] model around
memory bandwidth. Edge0 is a concrete case of the "total parameters set the memory, active
parameters set the speed" argument, extended to SSD-resident n-gram tables noted for
Qwen3.8-Flash-Next in [[Open Model Ecosystems]]. Bonsai 2.5's draft head adds another shipped
example to [[Speculative Decoding]].

## Tensions / open questions

- **All figures are vendor-reported** (NariQ's, "PrismML's benchmarks", "Edge0's evaluations"), as
  the article itself says; no scaffold, seed count or variance is given.
- **"Within noise" with gains.** NariQ solving 47 and 46 DeepSWE tasks against BF16's 44, and 102%
  on Terminal-Bench, reads as noise rather than improvement; the article itself says "within noise".
- **Missing number.** The 3-bit DeepSWE drop is "significant" but unquantified.
- **Agent-trace calibration may overfit** to the scaffolds and tasks used for calibration; the
  general-prompt mix is the stated mitigation.
- **Editing slip.** "Three decisions stand out" is followed by two bullet points.
- **Perplexity versus behaviour.** The article's complaint that PTQ "grades itself on perplexity"
  matches [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]], where settings within
  1.3% perplexity still changed the top token at 5–6% of positions.

## Affected pages

- [[Model Quantization and Efficiency]]
- [[Mixture of Experts]]
- [[Speculative Decoding]]
- [[Qwen]]
- [[Alpha Signal]]

## Raw capture

- [[knowledge-base/raw/sources/Three new efficiency playbooks for AI agents running on local LLMs]]

## Citations

- Canonical URL: none recorded. The clipping is a pasted Alpha Signal article body without
  frontmatter, byline, or publication date. Its model links are per-subscriber
  `app.alphasignal.ai/c?uid=...` tracking redirects, which were not followed and are not stored here.
- Attribution to Alpha Signal rests on the capture: those redirects, and two images named
  `alpha_signal_image_1` and `alpha_signal_image_2` hosted on alphasignal.ai (via a
  googleusercontent proxy), as with [[Alpha Signal - The Hidden Memory Tax in AI Agents]].
- The source ID uses the **2026-12-07** capture date, when the file first appeared in the
  repository, not a publication date.

## Related pages

- [[Model Quantization and Efficiency]]
- [[Mixture of Experts]]
- [[Speculative Decoding]]
- [[Open Model Ecosystems]]
- [[Coding Agent Harness]]
- [[KV Cache]]
- [[Qwen]]
- [[Alpha Signal]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Alpha Signal - The Hidden Memory Tax in AI Agents]]
