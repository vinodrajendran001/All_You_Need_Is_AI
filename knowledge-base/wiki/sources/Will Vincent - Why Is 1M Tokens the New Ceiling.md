---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-will-vincent-1m-token-ceiling
source_title: "Why Is 1M Tokens the New Ceiling?"
source_author: "Will Vincent"
source_url: "https://wsvincent.com/why-is-1m-tokens-the-new-ceiling/"
tags:
  - source/summary
  - context-window
  - long-context
  - kv-cache
  - inference
source_ids:
  - src-2026-12-09-will-vincent-1m-token-ceiling
status: active
---

# Why Is 1M Tokens the New Ceiling?

## Summary

Will Vincent, writing on his blog, asks why flagship context windows "leveled off around 1M tokens"
after growing "roughly 2,000x" between 2018 and 2024. He answers with four constraints: memory,
compute, quality, and price. Together they make 1M look like "a practical compromise between what
agents can use and what providers can serve at a price customers will pay". He then argues that
open-weight specialists can make a different tradeoff than frontier labs, and concludes that
"context engineering beats context size". It is an explanatory essay. Its numbers are
back-of-envelope estimates or relayed vendor and benchmark figures, not new measurements.

## Key claims

### The growth and the plateau

- GPT-1 read 512 tokens, GPT-2 1,024, GPT-3 2,048. Claude 2.1 reached 200K in November 2023.
  Gemini 1.5 Pro hit 1M in February 2024 "and later offered 2M".
- "As of December 2026, Anthropic, Google, and DeepSeek list flagship context windows of 1M tokens.
  OpenAI lists GPT-6.2 Astra at 1.05M." Meta advertises 10M for the open-weight Llama 4 Scout.

### Why agents fill the window

An agent's loop of reading files, running commands, and editing keeps everything it "sees" in context. "Even a single
`pytest` failure with long tracebacks can take a few thousand tokens", and a medium-sized Django app
"can take hundreds of thousands". When the window fills, harnesses **truncate** ("often where the
original instructions live"), **compact** ("details can be lost in the summary"), or **retrieve**.

### A thought experiment: 1B tokens

With a billion tokens, an agent "could stop choosing what to remember". It could run "for weeks on one task
without compacting". Enterprise search would become context management, though "the hard part was
never just search" but connectors, freshness, and access control. "RAG and vector databases shrink to
a niche". At about 1M tokens per hour of high-resolution video, a billion tokens holds "roughly
1,000 hours of screen recordings". The author notes this would amplify privacy concerns.

### Why 1M and not 10M

- **Memory.** "For a model built like Llama 3 70B, a 16-bit KV cache at 1M tokens would take about
  328 GB, enough GPU memory to serve dozens of shorter requests."
- **Compute.** "Going from 128K to 1M tokens means about 8x as much text and roughly 64x the
  attention work for that pass." After prefill, per-token attention work grows roughly with context length.
- **Quality.** Chroma's Context Rot report "tested 18 models and found that performance became less
  reliable as inputs grew, even on simple retrieval tasks."
- **Price.** "An agent that resends a 500K-token history 20 times sends 10M input tokens." Prompt
  caching lowers the cost of repeated tokens. Anthropic charged more above 200K until March 2026,
  when it "extended standard pricing across the full 1M window for Sonnet 4.6 and Opus 4.6".
- "With full attention, a 10M-token prompt would take 10x the cache memory and roughly 100x the
  attention work of a 1M-token prompt."

### Frontier fleets versus open-weight specialists

- Frontier labs "are bounded by the promise to serve a given window to anyone who pays, at their
  scale". One fleet serves chat, reasoning, tools, images, and caching, so "the context limit is a
  fleet-wide tradeoff, not just a model spec".
- Open-weight developers "can publish a context limit and leave serving costs to whoever hosts the
  model". Meta trained Scout "at 256K tokens, lists 10M as its supported context length". Vercel's AI
  Gateway lists it at 131,072 tokens. "The context you can use depends on the host."
- A specialist (his example is a law firm reading discovery) could fine-tune an open model for long-document recall
  and accept worse general skills. Harvey "is already post-training open-weight models for legal
  agent work".
- Closed models still lead some tests. On Context Arena's eight-needle MRCR v2, Gemini 3.7 Flash
  "led the 512K and 1M context bins, scoring about 78% and 64%, respectively".

## Why it matters

[[Context Engineering]] lists an open question on how "very long context windows (1M+ tokens) change
the engineering priorities vs. practical retrieval-based approaches". Vincent's answer is that
windows are unlikely to grow much, for serving-cost and quality reasons. Truncation, compaction, and
retrieval therefore stay necessary. His KV figure matches the vault's [[KV Cache]] table (about 327
GB for LLaMA 3 70B at 1M tokens), and his 64x attention figure is the quadratic term behind the TTFT
curvature measured in [[Jason Li - Latency Scaling Differences for GPT and Claude Models]]. For
[[Open Model Ecosystems]], the Scout case gives a third gap. Besides the gap between trained and
advertised length, there is a gap between advertised length and what a host actually serves.

## Tensions / open questions

- The 328 GB and 64x/100x figures assume full attention. Sparse-attention and hybrid designs in
  [[Sparse Attention]] change both, and the essay does not discuss them. Its own MRCR result (64% at 1M) is a
  quality ceiling, separate from the cost ceiling.
- The essay argues the plateau is a serving tradeoff, but provider motives are inferred, not
  documented. Gemini's earlier 2M offer is not explained.
- [[Eric Zhang - Inference Routing]] independently says "Usually models have around 1 million tokens of
  maximum context", with agentic traffic averaging 128K. If that average holds, the ceiling binds only the long tail.

## Affected pages

- [[Context Engineering]]
- [[Open Model Ecosystems]]

## Raw capture

- [[knowledge-base/raw/sources/Why Is 1M Tokens the New Ceiling]]

## Citations

- Canonical URL: <https://wsvincent.com/why-is-1m-tokens-the-new-ceiling/>
- By Will Vincent on wsvincent.com, published December 9, 2026; captured December 10, 2026. The
  capture had no tracking parameters. Benchmark and pricing figures are relayed from the linked
  sources. A footnote gives Llama 3 70B's 80 layers.

## Related pages

- [[KV Cache]]
- [[Sparse Attention]]
- [[LLM Inference]]
- [[Retrieval-Augmented Generation]]
- [[Jason Li - Latency Scaling Differences for GPT and Claude Models]]
- [[AI Builder Club - RAG vs Long Context vs Fine-Tuning - When Each Wins]]
- [[ByteByteGo - The LLM Blindspot - Lost in the Middle]]
- [[Meta]]
- [[Vercel]]
