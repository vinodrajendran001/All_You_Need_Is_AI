---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-26-inclusionai-ling-3-3-flash
source_title: "Open-sourcing Ling-3.3-flash for more efficient AI agents"
source_author: "inclusionAI"
source_url: "https://developer.ant-ling.com/en/blogs/ling-3.3-flash"
tags:
  - source/summary
  - open-weights
  - sparse-attention
  - linear-attention
  - mixture-of-experts
  - agents
source_ids:
  - src-2026-12-26-inclusionai-ling-3-3-flash
status: active
---

# inclusionAI - Open-sourcing Ling-3.3-flash

## Summary

This is a first-party launch blog for **Ling-3.3-flash**, posted on Ant Ling's developer site. The
weights and harness are published under the inclusionAI organisation; the attribution is explained in
Citations. Ling-3.3-flash is described as "an open-source multimodal language model with a native
**1M-token context window**". All results are the developer's own and come without evaluation
settings.

The post presents a model that grew more capable without growing:

- "From Ling-3.1-flash through Ling-3.3-flash, the model size has stayed at about 560B parameters,
  with 25B active per token." On my arithmetic, about 4.5% of parameters are active per token.
- Its Artificial Analysis Intelligence Index score rose "from **30 to 41**" compared with
  Ling-3.2-flash.
- "Average output per task fell from 267,000 to 195,000 tokens, a **27% reduction**."

It credits three changes:

- an architecture rebuilt for long agent sessions;
- an inference engine designed alongside the architecture;
- "Large-scale reinforcement learning", which it says "helped the model complete tasks with fewer
  output tokens".

Most of the rest is "Nine demos across development, design, and office work": 3D scenes built in
code, applications made from a visual reference, Code2Video animations, and work across "editorial,
design, and legal tools". The post ends with plans, API access and download links.

## Key claims

### Results

- The model "gained 11 points on the Artificial Analysis Intelligence Index v5.1.1".
- On AA-Omniscience v1.1, accuracy rose from 31.8% to 34.0%. The "**hallucination rate fell from
  34.7% to 20.8%**, a relative reduction of 40%".
- On AutomationBench-AA v1.5, which "tests enterprise workflows", average goal completion rose "from
  **54.5% to 78.7%**, a gain of 24.2 percentage points".
- Accuracy on HLE-Diamond rose from 18.5% to 37.1%. On Terminal-Bench-Science 0.1 the model
  "completed 39% of scientific workflows, up from 19.5%".
- For coding agents:
  - Terminal-Bench 4.1 task completion rose from 35.4% to 61.1%.
  - FrontierCode-AA, which "tests open-source repository maintenance", rose "from **17.4% to
    23.9%**".
- The post also reports "gains on cybersecurity and repository-wide development tasks", without
  figures.
- A table comparing the model with other models "across coding, agent tasks, scientific reasoning,
  and vision-language benchmarks" is captured only as an image.

### Architecture

- "We replaced the MLA layers in Ling-3.2-flash with compressed sparse attention (CSA). Each block now
  contains **seven KDA layers and one CSA layer**. The indexer compresses sequences **4 to 1**, and
  dedicated CUDA kernels speed up sparse attention."
- The architecture figure is captioned "63 KDA layers and 9 CSA layers". On my arithmetic that is
  nine blocks of eight layers, 72 in all.
- The post does not expand KDA or MLA. Elsewhere in the vault KDA is Kimi Delta Attention, a linear
  attention variant (see [[MoonshotAI - FlashKDA v1 Deep Dive]]).
- Mid-training was expanded and "the training context window" extended "as we introduced sparse
  attention".

### Engine and serving

- The team "studied the sequence lengths that agents encounter during prefill and decoding on long
  tasks". It then revised "the architecture, training process, and inference engine ... while keeping
  the parameter count fixed".
- The engine work covered three areas: parallel execution for sparse attention, "fused KDA operators"
  and "optimized MoE expert routing".
- "We used W4A8 precision during post-training and trained a DSpark module for speculative decoding."
- In "code generation tests with 128K to 256K input tokens, peak request throughput reached **2.75
  times** that of the previous model on the same hardware under the same latency constraints".
  "Together, these changes delivered" that gain.
- "On eight H20-3E GPUs, average single-request generation speed exceeded 250 tokens per second at all
  six test lengths from 20K to 1M tokens."

### Release

- The model "supports text output of up to **1M tokens**". Weights are on Hugging Face and
  ModelScope.
- It "also supports T-Head’s Zhenwu AI chips, which serve production traffic for Ant Group
  applications including Ant Afu and LingGuang".
- Ling-Harness "is open source and integrates with existing code repositories and test workflows".
- The model can also be tried in Ling Studio or through an API, with a pricing page "for token rates".
- Next steps are listed under three headings:
  - "Verifying code changes", tracing "calls and data dependencies across files";
  - "Checking evidence across documents", including "linking conclusions to specific passages or
    table cells";
  - "Calibrating confidence", so the model can "distinguish verified facts from tentative conclusions
    when sources conflict".

## Why it matters

Ling-3.3-flash is a large open-weight model that the developer says was redesigned around agent
sequence lengths rather than enlarged.

- **Attention design.** The post does not expand KDA. Read as the Kimi Delta Attention layer seen
  elsewhere in the vault, its seven KDA layers per CSA layer are the highest shipped ratio of linear
  to attention layers recorded so far on [[Linear Attention and Recurrent Memory]], above the 3:1 and
  4:1 points there. Its CSA layers use an indexer that "compresses sequences 4 to 1", a design for
  [[Sparse Attention]].
- **Fewer output tokens.** The post credits "Large-scale reinforcement learning" for the 27% cut in
  output tokens and mentions no budget or length limit. That fits the learned-effort side of
  [[Reasoning Compression]].
- **Open-model context.** It joins [[Open Model Ecosystems]] as an open-weight agent model released
  with an open-source harness. It also supports T-Head's Zhenwu chips, which the post says serve
  Ant Group applications.

## Tensions / open questions

- **The results are self-reported and lack settings.**
  - Several benchmarks carry Artificial Analysis names and links, but the post does not say who ran
    them.
  - It gives no effort level, sampling or token budget.
  - The comparison with other models exists only as an image.
  - Only the Intelligence Index comparison names its baseline, Ling-3.2-flash. The throughput claim
    says "the previous model", and the other before-and-after figures name none. Presumably they
    are also Ling-3.2-flash, but that is an inference.
- **The output-token average is unanchored.** The post does not say which tasks the
  267,000 → 195,000 average covers. The RL explanation comes without an ablation.
- **The throughput gain is not separated by cause.** The 2.75× figure is "peak request throughput"
  under unstated latency constraints and on unnamed hardware. The post says "these changes"
  together delivered it: the attention change, the engine work, W4A8 and DSpark. The 250
  tokens-per-second figure does not say whether speculative decoding or W4A8 was on.
- **The release terms are unclear.**
  - The post calls the model "open-source" but names no licence.
  - W4A8 was used "during post-training". The post does not say in what precision the downloadable
    weights ship.
- **The 1M-token claims are untested in the post.** The model is said to support "text output of up
  to 1M tokens" and a 1M context, but no long-context accuracy result is given.
- **Chip support has no numbers.** Zhenwu support comes without performance figures.

## Affected pages

- [[Linear Attention and Recurrent Memory]]
- [[Sparse Attention]]
- [[Reasoning Compression]]
- [[Open Model Ecosystems]]

## Raw capture

- [[knowledge-base/raw/sources/Open-sourcing Ling-3.3-flash for more efficient AI agents]]

## Citations

- Canonical URL: <https://developer.ant-ling.com/en/blogs/ling-3.3-flash>
- Published December 26, 2026 and captured December 30, 2026. The source ID uses the publication date.
  The captured link carried a `utm_source=tldrai` parameter, removed here.
- Author: the capture's author field is empty. The attribution to inclusionAI rests on two kinds of
  evidence:
  - in the capture, the weights links (`huggingface.co/inclusionAI/Ling-3.3-flash`,
    `modelscope.cn/models/inclusionAI/Ling-3.3-flash`) and the Ling-Harness repository
    (`github.com/inclusionAI/Ling-Harness`);
  - a read-only fetch of the canonical page during ingest, which showed the byline "inclusionai".
- The capture's description field is the page's meta summary. It repeats the lead: "Ling-3.3-flash
  raises its Intelligence Index score from 30 to 41 while using 27% fewer output tokens per task."
- The post names Ant Group applications as production users of the Zhenwu deployment.
  [[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]] lists the earlier
  Ling-3.1-flash under Ant Group.

## Related pages

- [[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]]
- [[Ant Group and vLLM - Humming Quantized Inference Kernels]]
- [[MoonshotAI - FlashKDA v1 Deep Dive]]
- [[Linear Attention and Recurrent Memory]]
- [[Sparse Attention]]
- [[Reasoning Compression]]
- [[Open Model Ecosystems]]
- [[Mixture of Experts]]
- [[Speculative Decoding]]
- [[Tencent Hy Team - Hy4.1 Flash]]
