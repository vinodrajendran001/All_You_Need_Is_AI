---
type: entity
created: 2026-12-11
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - inference
  - model-routing
source_ids:
  - src-2026-11-11-openrouter-mcp-cli-skills
  - src-2026-12-06-eric-zhang-inference-routing
  - src-2026-12-08-daniel-kang-formally-verified-zdr
  - src-2026-12-04-paul-kinlan-in-browser-ai-router
  - src-2026-12-14-perplexity-collaboration-beats-routing
  - src-2026-12-28-watkins-robot-billion-tokens
status: active
---

# OpenRouter

## What it is

OpenRouter is a hosted inference aggregator: one API in front of many models and the inference
providers that serve them. It routes each request across providers serving the same model and,
through its Auto router, across models.

## Why it matters here

OpenRouter is mentioned in about two dozen vault files, mostly as a backend or a price reference.
The sources that discuss it directly give it three roles:

- **Provider and model routing.** [[Eric Zhang - Inference Routing]] relays OpenRouter's account of
  its provider routing. Service tiers, constraints such as ZDR and European governance, and
  historical metrics produce a weighted "cost" per provider, with errors folded in. Providers meeting
  the cost envelope get most of the traffic, and the rest get some by "exponential falloff", which
  Zhang says achieves "GMSR-like" results. OpenRouter Auto runs a cheap classifier (Jev) that buckets
  each request by category and estimated difficulty, then sends it to a weighted mix of models chosen
  on price and the category's benchmarks. Zhang places it in the same request-level family as
  RouteLLM, which ignores context shared earlier in the conversation. These descriptions are relayed
  from OpenRouter's blog and were not checked against it.
- **Privacy-policy enforcement.** [[Daniel Kang - Formally Verified ZDR AI Inference]] reports that
  after a November 2026 investigation found privacy failures across several inference providers,
  OpenRouter "removed 125 inference endpoints from ZDR eligibility". In the vault's reading, an
  aggregator's ZDR label therefore depends on how its providers behave.
- **Context-cost vendor research.** [[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]]
  is OpenRouter's own measurement of what MCP, CLI, and skill routes cost in input tokens on one
  GitHub task (on Claude Sonnet 5.5, **1,421** tokens through the CLI against **59,417** through the
  GitHub MCP server's default tools). It also promotes OpenRouter's Tool Search beta, which helped
  some models and hurt others, and its authors "tested one server on one task".

## Notes

- 2026-12-04: [[Paul Kinlan - In-Browser LLM Router Without Exposing API Keys]] lists OpenRouter as
  one of five provider routes (with Anthropic, OpenAI, Gemini, and local Ollama) in a browser-side
  key-custody router.
- 2026-12-18: [[Perplexity - Collaboration Beats Routing]] benchmarks OpenRouter's Auto Router on agentic tasks. Over eight models and 398 tasks it scored **38.8%** at **$3.32** per task, "more than 15 percentage points below a single run of GPT-6.1 Sol at nearly twice the cost", and below a no-choice frontier of pass@k and random mixes. Restricted to Gemini 4 Neon and DeepSeek-V4.1-Flash on 158 tasks, it scored **41.4%** at **$7.06**, against **53.1%** at **$3.32** for Neon leading Flash. This is a competitor's evaluation, run once per task, and the restriction to two models may not match how Auto is normally configured. Since Auto classifies with Jev (per [[Eric Zhang - Inference Routing]]), its result is not fully independent of the Jev Router's.
- OpenRouter's own posts are vendor sources. Its routing-policy descriptions in the vault come from
  third parties relaying its blog.

## When token volume and spending diverge

[[David Watkins - What a Robot Does with a Billion Tokens a Day]] relays a fall in average price per paid token of 84% in 2026, attributing it to caching and
efficiency. Raw token volume reportedly kept growing while paid spend was roughly flat through the
fall. The periods and denominators differ. Without the paid share and workload mix, gross tokens
processed cannot be converted directly to revenue.

## Related pages

- [[Model Routing]]
- [[Inference Serving Engines]]
- [[Confidential Computing]]
- [[Context Engineering]]
- [[Tool Roster Economics]]
- [[Model Context Protocol]]
- [[Perplexity - Collaboration Beats Routing]]
- [[Perplexity]]
- [[David Watkins - What a Robot Does with a Billion Tokens a Day]]
