---
type: entity
entity_kind: organization
created: 2026-09-18
updated: 2026-12-11
tags: [entity, organization, ai-research]
source_ids:
  - src-2026-09-14-li-long-context-latency
  - src-2026-10-02-epoch-agent-population
  - src-2026-10-15-potter-how-to-train-your-robot
  - src-2026-11-09-zvi-ai-rd-acceleration-rsi
  - src-2026-12-04-kaplan-pacing-frontier-loss
  - src-2026-12-06-eric-hartford-local-ai-daily-driver
status: active
---

# Epoch AI

## What it is

Epoch AI is an AI research organization. In this vault it contributes external measurements of
frontier-model behavior when providers do not disclose their serving architecture, and explicitly
conditional models of compute supply and serving capacity.

## Why it matters here

[[Jason Li - Latency Scaling Differences for GPT and Claude Models]] measures long-context API
latency with three statistical estimators and reports different curvature for GPT-5.6 and Claude 5.
The work is useful because it separates observed behavior from architectural certainty: API latency
can suggest a quadratic component without revealing whether attention, routing, caching, or serving
policy caused it.

## Agent population as a supply scenario

[[Jason Li - How Many AI Agents Could We Run]] combines agent traces, API-price normalization,
reference serving deployments, and HBM shipment estimates. Its modeled population is concurrent
sessions under deployment, full-allocation, service-rate, and cost assumptions, not observed
agents, unique users, or productive human equivalents.

The closed-model economic model and the alternative DeepSeek V4 Pro throughput model use
different quality assumptions. Likewise, output streaming targets omit first-token delay, and
the annual API-equivalent spending scenario is not a provider margin or break-even estimate.
The contribution is an inspectable chain of assumptions; individual outputs should travel with
that chain rather than become an unconditional forecast.

## Text-data trends, cited secondhand

[[Brian Potter - How to Train Your Robot]] uses two Epoch findings as the baseline for robotics'
data gap: language-model training datasets have doubled in size about every six months since the
early 2010s, and Epoch's 2024 estimate puts the total stock of quality, accessible text at around
**300 trillion tokens**. The vault records these as Potter's citations; the underlying Epoch reports
have not been ingested. Both figures describe text. The robot side has no comparable stock estimate,
which is the contrast the essay builds on; see [[Robot Training Data]].

## Anthropic's version of the Capabilities Index

[[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]] reports that [[METR]]'s
assessment of AI R&D acceleration at [[Anthropic]] centers its public case on AECI, Anthropic's
version of the Epoch Capabilities Index computed on internal benchmarks; Zvi notes that the
information METR relies on most is largely redacted. Charles Foster (METR) notes that each ECI point
multiplies a model's odds of success on every benchmark, and that historically each 5-point increase
corresponded to roughly a doubling in time horizon. Anthropic's AECI has grown 1.9x its pre-October
2025 rate (95% CI 1.5-2.8x), or 1.4x with non-Anthropic models included. This is a downstream use of
Epoch's method, not Epoch's public index, and the capture has no Epoch statement. It bears on
[[Ramez Naam]]'s forecast, which names the public index (see [[Recursive Self-Improvement]]).

[[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]] proposes an ECI-like measure of overall capability as a pacing metric, and publishes Anthropic's
AECI values for both labs' models. AECI rose "from 127 for GPT-4o, to 142.5 for o1, and to 149 for o3"
at near-constant loss. Claude 3.5, 3.6 and 3.7 Sonnet scored "130, 133, and 140, respectively", and
the best released models "have stayed within about 10 points of each other". The chart shows Fable
5.2 at 179.4, GPT-6.2 Astra at 176.4 and an internal Anthropic model in November 2026 at 186.3.

These are Anthropic's own index values, not Epoch's. The chart labels (for example o3 at 148.8)
differ slightly from the prose, and the caption says Claude models were tested "at their best
internal settings" while OpenAI's come from public settings, "so the two lines are not
like-for-like".

## The consumer-GPU lag, cited for local AI

[[Eric Hartford - Local AI Is Going to Be the Daily Driver]] builds its case on an August 2025 Epoch analysis by Venkat Somala and Luke Emberson: the time for
frontier performance to become runnable on one consumer GPU (modelled on an RTX 5090 with 32 GB)
averaged **6.3 months** on the Artificial Analysis Intelligence Index, **7.3** on MMLU-Pro, **7.4** on
GPQA Diamond and **12.4** on LMArena Elo. He also relays Epoch's open-versus-closed lag of **3.5
months** (90% CI **1.1–5.3**) and a May 2026 update of "roughly four months since January 2026".
These are secondhand citations; the Epoch reports themselves have not been ingested, and the
capture's links are wrapped in search redirects. His agent-population thought experiment (**10,000**
agents per person, **80 trillion** agents) is his own arithmetic, separate from the supply model in
[[Jason Li - How Many AI Agents Could We Run]].

## Related pages

- [[Brian Potter - How to Train Your Robot]]
- [[Robot Training Data]]
- [[Jason Li - How Many AI Agents Could We Run]]
- [[AI Accelerator Architecture]]
- [[Inference Efficiency Frontier]]
- [[AI Agents in Production]]
- [[ML Systems at Scale]]

- [[Jason Li - Latency Scaling Differences for GPT and Claude Models]]
- [[LLM Inference]]
- [[Serving Benchmarks and Goodput]]
- [[OpenAI]]
- [[Anthropic]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
- [[METR]]
- [[Ramez Naam]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
- [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
