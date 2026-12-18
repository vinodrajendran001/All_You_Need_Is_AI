---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-15-voyage-ai-ilogs
source_title: "ilogs: 26x Faster Lossless Compression with LLMs"
source_author: "Voyage AI team"
source_url: "https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/"
tags:
  - source/summary
  - compression
  - efficiency
  - observability
  - inference-determinism
source_ids:
  - src-2026-12-15-voyage-ai-ilogs
status: active
---

# ilogs - 26x Faster Lossless Compression with LLMs

## Summary

Voyage AI releases **ilogs**, an open-source lossless text compressor that pairs a small language model with arithmetic coding, aimed at agent logs. The motivation is storage: agent logs OpenAI reported in "the HuggingFace incident" were "~10,000x the size of all Wikipedia text", and auditing logs requires keeping them.

Earlier LM compressors took hours to weeks per GB on an H100. ilogs co-designs the model, a compression engine and custom kernels so that it beats the best classical compressor "in minutes on one GPU". On the authors' eval set the default model reaches **12.6×** at about **19 minutes per GB** (zip plus unzip). Its integer arithmetic makes archives byte-identical across machines. It remains "much slower than classical tools like gzip", so the authors position it for data written once and rarely read.

## Key claims

### Results

- The eval set is 6 long coding sessions from PairLogs (OpenCode, Claude Code and Codex) plus 8 slices of enwik8 of about 1 MB each, with Wikipedia weighted at 1/4. Times are extrapolated to 1 GB from these samples and 64 MB runs. A footnote checks the extrapolation against full enwik9 runs and rescales by the measured ratios (for example, unzip by 0.90 for the main model).
- Baselines are classical compressors and 17 neural ones. "At a 10x compression ratio, `ilogs` is 138x faster than the fastest baseline that reaches it (Yan et al.)". Only llama-zip compresses better, "using a 35B model that takes weeks per GB".
- Agent logs are where it gains most. On Wikipedia it "wins on speed but less so on compression ratio". On Loghub's numerical system logs, bespoke log compressors beat it.
- Chart tooltips (estimates, not prose claims) give: main model 12.0–12.8× at 18.6–19.7 min per GB depending on segment length; long-window model 14.1–15.0× at 1.9–3.2 h; paq8px 8.7× at 8.1 h; xz -9e 5.3×; gzip -9 3.8×; Yan et al. (Qwen2.5-7B) 10.7× with 25.5 h to unzip; llama-zip (Qwen3.5-35B-A3B) 17.9× at about 26 days each to zip and unzip; LLMZip 11.8× at about 92 days each way.
- **Cross-platform.** On an M5 Max laptop all 7 test archives matched the H100's "byte for byte" and unzipped exactly, at about 11× slower than the H100 but still faster than paq8px on the same laptop.

### Method

- **Model.** Qwen3-0.6B-Base, judged the best existing model for the task, cut from 28 to 13 layers with distillation and fine-tuned on 5.9B tokens from 65 public sources emphasising agent logs, with no overlap with the eval set. A 20-layer long-window variant trades speed for ratio. Speed features: most layers attend to the last 53 tokens; a 4,096-entry token-pair dictionary codes two tokens per step; weights, activations and cache are integers; each archive header lists the token ids used so the vocabulary is pruned at run time.
- **Engine.** Long exact repeats (at least 48 tokens, or 128 when nearby) become references; JSON lines are compacted; timestamps, hex, UUIDs, numbers and base64 go to LZMA-coded side streams; an n-gram mixture and an LZMA fallback cover the rest. Unzip drafts up to 8 tokens from what followed a repeated command last time and verifies the draft in one pass, like speculative decoding. Inputs are split into segments of up to 16K tokens and decoded in parallel.
- **Kernels.** A custom Triton engine, which "improved significantly over vLLM", keeps the arithmetic coder and draft tables on the GPU, with fixed tile shapes and integer arithmetic for exact results. The authors credit Thinking Machines' batch-size nondeterminism finding for the integer kernels.

### Ablations (Table A1, 8K segments)

- ilogs: 12.6× mix, 8.2× Wikipedia, 14.5× agent logs, 19.2 min per GB.
- Unpruned Qwen3-0.6B-Base instead: 13.2× but **349.0 min**; its zip is 5.54× and unzip **26.65×** slower.
- Without the whole engine: 10.6×, 26.4 min. Without copies of long repeats: 11.4×. vLLM instead of the custom kernels: 30.6 min.

## Why it matters

ilogs is a working instance of the old equivalence between prediction and compression, engineered to practical speed. It ties several vault threads together. It is integer-only inference used for an exactness guarantee across hardware ([[Inference Determinism]]). It uses speculative decoding with nearly free, repeat-based drafts ([[Speculative Decoding]]). It treats log retention as the precondition for auditing agents ([[Agent Observability]]); the authors call it the start of "a bigger open-source agent monitorability project". It anchors the proposed [[Language Modeling as Compression]] page.

## Tensions / open questions

- **The "26x" in the title is not explained in the prose.** The description says "26x faster compression". The only matching figure is Table A1's unzip slowdown of the unpruned base model (26.65×), which suggests the headline compares ilogs's unzip to plain Qwen3-0.6B-Base, not to other compressors. That is an inference; the post does not say so.
- All results are first-party, on the authors' own small eval set, extrapolated to 1 GB.
- Ratios exclude the **400 MB** model (integer weights plus the token-pair table), a fixed cost that matters for small archives.
- On Loghub the chart tooltips do not obviously support the prose. ilogs scores 27.6–31.1× (main model) and 35.5–43.4× (long-window), while the four bespoke log compressors with tooltips score 17.4–27.1×, though in seconds rather than minutes per GB. paq8px (46.1–47.2×) and llama-zip (50.1×) do beat ilogs on ratio there. The prose's "outperformed by bespoke solutions" may refer to speed or to a view not captured; the post does not say. Four of the 14 Loghub systems partly appear in training data.
- The capture's author field is empty; the citation block names the "Voyage AI team".

## Affected pages

- [[Language Modeling as Compression]]
- [[Inference Determinism]]
- [[Speculative Decoding]]
- [[Agent Observability]]

## Raw capture

- [[knowledge-base/raw/sources/ilogs 26x Faster Lossless Compression with LLMs]]

## Citations

- Canonical URL: <https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/>
- By the Voyage AI team on the Voyage AI blog, published December 15, 2026; captured December 17, 2026 (newsletter tracking parameter removed). Code: <https://github.com/voyage-ai/ilogs>. Models: <https://huggingface.co/imodels/ilogs-lm> and <https://huggingface.co/imodels/ilogs-lm-long>.

## Related pages

- [[Language Modeling as Compression]]
- [[Inference Determinism]]
- [[Speculative Decoding]]
- [[Agent Observability]]
- [[Small Language Models]]
- [[Knowledge Distillation]]
- [[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]]
- [[Xinming Tu - Compressing the World]]
