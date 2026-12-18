---
type: entity
entity_kind: organization
created: 2026-10-27
updated: 2026-12-18
tags: [entity, organization, inference, prompt-caching, model-routing, code-review]
source_ids:
  - src-2026-10-20-cloudflare-inference-bill
  - src-2026-07-03-bytebytego-openai-voice
  - src-2026-10-20-husain-decision-model-evals
  - src-2026-08-20-jeremy-morrell-extensible-software
  - src-2026-10-08-talekar-decision-model-gold-rush
  - src-2026-09-28-bytebytego-agents-can-pay
  - src-2026-12-10-cloudflare-security-audit-skill
  - src-2026-12-11-cloudflare-clef-2
status: active
---

# Cloudflare

## What it is

Cloudflare is the company whose engineering blog published the vault's first captured source, a post on
cutting the cost of its internal AI code reviewer. There it appears as an operator of production agents:
a coordinator hands each merge request to specialist reviewer agents, and risk tiers decide how
intensive the review is. The reviewer runs on OpenCode v2, and the team reports experimenting with
running it on Durable Objects. The internal standards reviewer that Cloudflare calls Codex is its own
agent, not OpenAI's product.

## Why it matters here

[[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]] is a detailed
first-party account of an agent fleet's cost per run being taken apart and rebuilt. It contributes:

- a prompt-cache failure hidden by a healthy aggregate hit rate, fixed by changing the byte layout of
  each session's first request, to [[Semantic Caching]];
- randomized model and effort splits showing that cost per run, not price per token, is the number to
  compare, to [[Model Routing]] and [[Reasoning Effort Control]];
- two quality checks on a cheaper agent, author follow-through and blinded model judges, weighed on
  [[Reasoning Effort Control]].

The source summary also records small harness fixes, such as removing a tool the reviewers could not
use. [[Tool Roster Economics]], [[Context Engineering]], and [[LLM-as-a-Judge]] are related topics but do
not yet cite this source.

Cloudflare also appears in secondary roles elsewhere in the vault: its Clef decision models in
[[Swapnil Talekar - The Decision Model Gold Rush]] and
[[Hamel Husain - How To Use Decision Models for Evals]], Dynamic Workers as one possible deployment
substrate in [[Jeremy Morrell - Extensible Software in the Age of LLMs]], signaling steering in
[[ByteByteGo - How OpenAI Delivers Low-Latency Voice AI]], a cited report that automated systems generate
around 57.5% of HTTP requests to web content in [[ByteByteGo - AI Agents Can Think, Now They Can Pay]],
and a system-design case listed as 55 million requests per second on 15 Postgres clusters in
[[ML Systems at Scale]].

## An open-source security-audit skill and agentic bug hunting

Cloudflare's Red Team released a second version of `security-audit-skill`, which "has since become the
most-starred security skill on GitHub, with over 80,000 stars". Internally it runs "on every merge
request across our internal repositories". Each audit runs in its own container "with the code
read-only and the network locked down", and patch pipelines hand fixes "to a human to review". The post
argues that agent-written code breaks the assumptions behind accepted-risk bugs, and reports
"AI-driven exploitation in our own bug bounty reports". Results are first-party, and the author is
unnamed. The post's closing promotion of a paid service is excluded. See
[[Cloudflare - Open-Sourcing the New Security-Audit Skill]], [[AI Code Review]] and [[Agent Skill]].

## Open-weight decision models on Workers AI

[[Cloudflare - Introducing Clef 2 on Workers AI]] records Cloudflare as a model builder, not only a host. It launched the Clef and Clef-flash decision models in October, and Clef 2 (`@cf/cloudflare/clef-2`) follows on a mixture-of-experts Qwen4 backbone, with weights on Hugging Face under Apache 2.0. It keeps the "System One" API that TypeSafe introduced for Jev (question types `noul`, `choice` and `score`; a 64-question limit). It accepts up to 32 images per request and costs $0.24 per million input tokens with no output charge. Audio and video go to a separate Clef-omni. All benchmark numbers are Cloudflare's own runs set against rivals' reported figures (see [[Typed Probabilistic Decision Models]]), and the post's prose claims run ahead of its own tables in places, so only the tabled figures are carried here. See also [[Qwen]] and [[TypeSafe AI]].

## Boundaries

For the inference-bill post, the headline 68% is the average cost of one review against the two most expensive weeks, not the
company's whole inference bill, and the post uses several slightly different baselines. Cost attribution
compares hours before and after each change and is not a controlled experiment; only the model and
effort comparisons were randomized. The quality checks are imperfect proxies on small samples, the
evidence is self-reported telemetry from one workload, and the author is not named in the capture.

## Related pages

- [[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]]
- [[Semantic Caching]]
- [[Model Routing]]
- [[Reasoning Effort Control]]
- [[Tool Roster Economics]]
- [[LLM-as-a-Judge]]
- [[Context Engineering]]
- [[Coding Agent Harness]]
- [[Anthropic]]
- [[Inference Efficiency Frontier]]
- [[Cloudflare - Open-Sourcing the New Security-Audit Skill]]
- [[AI Code Review]]
- [[Agent Skill]]
- [[Cloudflare - Introducing Clef 2 on Workers AI]]
- [[Typed Probabilistic Decision Models]]
- [[Qwen]]
- [[TypeSafe AI]]
