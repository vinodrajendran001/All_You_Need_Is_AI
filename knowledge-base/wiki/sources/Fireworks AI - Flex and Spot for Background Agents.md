---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-22-fireworks-flex-spot
source_title: "Cost-efficient inference for background agents with Flex and Spot"
source_author: "Fireworks AI"
source_url: "https://fireworks.ai/blog/flex-spot-generally-available"
tags:
  - source/summary
  - inference-cost
  - model-routing
  - background-agents
source_ids:
  - src-2026-12-22-fireworks-flex-spot
status: active
---

# Fireworks AI - Flex and Spot for Background Agents

## Summary

Fireworks announces two serverless pricing options for jobs whose users are not waiting for a reply.
Flex exchanges generation speed for a discount, while Spot sells spare capacity to callers that can wait
or retry. The launch post uses a price table, aggregate traffic and customer examples to argue that the
right comparison for background agents is useful work completed by a deadline per dollar.

## Key claims

- Flex runs requests more slowly without preempting them once started. Fireworks puts DeepSeek V4.1
  Flash 1214 Flex at about 100 tokens per second.
- Spot prioritizes existing sessions when capacity is scarce, so new ones may have to wait. At launch it
  was available to Tier 3 and higher and Enterprise accounts; stacking Spot with Flex halves the Flex
  rates.
- For Flash 1214, Standard charges $0.003 for cached input, $0.15 for new input and $0.60 for output per
  million tokens. Flex makes hits free and halves new input to $0.075 but leaves output at $0.60. Flex
  Spot charges $0, $0.0375 and $0.30 respectively.
- Fireworks reports a 94% cache-hit share across its DeepSeek tokens. Its example long-context turn
  costs 68% less on Flex and 84% less on Flex Spot than DeepSeek's peak price, a different baseline from
  Fireworks Standard.

## Why it matters

A router can change when work runs and how fast it runs without changing the model. The value depends on
how much of a turn is reused input and how long the job can wait.

## Tensions / open questions

The price list and traffic figures come from the provider. The aggregate hit share need not hold for one
agent, and the post gives no admission-delay distribution or measured cost of retries and fallback. The
headline discount is not a uniform cut to all token classes.

## Affected pages

- [[Model Routing]]
- [[LLM Application Resilience]]
- [[Serving Benchmarks and Goodput]]
- [[Inference Efficiency Frontier]]

## Raw capture

- [[knowledge-base/raw/sources/Cost-efficient inference for background agents with Flex and Spot]]

## Citations

- Source URL: <https://fireworks.ai/blog/flex-spot-generally-available>
- Attribution: Fireworks AI.

## Related pages

- [[Model Routing]]
- [[LLM Application Resilience]]
- [[Serving Benchmarks and Goodput]]
- [[Inference Efficiency Frontier]]
- [[Eaternity - From AWS to Hetzner in Three Weeks]]
