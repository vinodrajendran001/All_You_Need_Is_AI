---
type: entity
entity_kind: organization
created: 2026-09-18
updated: 2026-12-31
tags: [entity, organization, ai-research]
source_ids:
  - src-2026-09-14-li-long-context-latency
  - src-2026-10-02-epoch-agent-population
  - src-2026-10-15-potter-how-to-train-your-robot
  - src-2026-11-09-zvi-ai-rd-acceleration-rsi
  - src-2026-12-04-kaplan-pacing-frontier-loss
  - src-2026-12-06-eric-hartford-local-ai-daily-driver
  - src-2026-12-17-hamel-husain-ai-benchmarks
  - src-2026-12-10-anthropic-ai-rd-risk-update
  - src-2026-12-16-epoch-inference-scaling-research-math
  - src-2026-12-23-epoch-josh-you-nvidia-rubin
  - src-2026-12-30-alphasignal-local-ai-breakout-2027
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

[[Anthropic - AI R&D Risk Update December 2026]] revises AECI and documents its sensitivities. The model is an IRT fit with a logistic link over 500 versions of 206 benchmarks. It uses internal release dates and fits only frontier-advancing models. The central slope increase is 2.17× (95% CI 1.74× to 2.67×). Applying the August method (released models, public release dates, Model 2 included) to today's data would give 1.9× instead; that is Anthropic's own sensitivity check, and it only coincides in value with METR's separate 1.9× estimate above. The report calls the scores "not directly comparable" to earlier ones. Two points involve Epoch directly:

- An audit found that "Epoch's runs for recent models had a cap on output replies of 128,000" tokens. Most of Anthropic's own runs had no such cap. Rerunning eight recent models under the limit on more than 20 evaluations lowered their AECI "by up to about three points on average". Runs are now scored with and without the cap separately.
- The index is losing resolution at the top. "Only four of the benchmarks shown" are estimated to be harder than Model 7's AECI score, and near Model 7 the benchmarks are "about one-fourth as sensitive" as they are around AECI 150.

The capture still has no Epoch statement of its own. This remains Anthropic's downstream use of the method.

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

## Benchmark reviews as a verdict registry

[[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]] cites Epoch AI's benchmark reviews as the place that "audits public AI benchmarks and curates previously discovered issues". Its table of 19 reviewed benchmarks gives:

- **12 "Flawed"**, including OSWorld 2.1, Terminal-Bench 4.0.0, SWE-bench Verified, SWE-Bench Pro and Humanity's Last Exam
- **7 "Verified"**, including GPQA Diamond, SimpleQA Verified and PostTrainBench v1.1

Reviews are dated between Aug 11 and Nov 16, 2026. The authors' trace-reading heuristics draw partly on Epoch's review methodology.

A footnote also relays Epoch's interview-based market figures, from 18 industry interviews: "typical prices of $200 to $2,000 per task (up to $20,000 for complex software)", quarterly contracts of six to seven figures, and exclusive deals "4x to 5x higher".

The table is a snapshot as relayed by the post. The review documents themselves were not captured, so the vault holds only the verdicts. See [[Benchmark Optimization]] and [[Product Evals]].

## A $4.5 million inference-scaling experiment on open Erdős problems

[[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] is an Epoch experiment rather than a citation. Tom Adamczewski reports "the largest inference-scaling experiment with disclosed budgets": "about $4.5 million at API prices" on FrontierMath Erdős, Epoch's benchmark of 68 Erdős problems open in August 2026, chosen by Thomas Bloom from 652. Two OpenAI models got 32 times the $300 default per problem. Results:

- Returns showed no plateau for long trajectories or swarms.
- GPT-6.2 Astra's swarm was at least as effective as a long trajectory (25% against 21%).
- A single $300 attempt by the 75-days-newer model beat the older one at $9,600.
- Six problems were solved with no prior published solution, all checked in Lean.

Epoch criticizes developer scaling plots that "do not label the compute axis with units" and reports its budgets in dollars per problem. The code is public (LeanOpenProblems), and swarms ran on Meridian Labs' Inspect Swarm. Each method ran once per problem, so the comparisons rest on thin samples. Epoch reads its swarm results as "mostly contrasting" with [[METR]]'s Q4 2026 swarm experiments.

## Hardware equivalence and model age use different indices

[[Epoch AI - What Nvidia's Rubin Means for AI Compute Growth]] estimates Rubin shipments from revenue and prices, then asks how many GB300s a Rubin
represents. Epoch's Inference Performance Index puts it around 2.2, while peak FP8 gives 3.5. The
workload and per-user speed target matter to the inference comparison.

[[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]] cites a different measure, the Epoch Capabilities Index, for an approximately eleven-month lag
between sub-40B models and frontier scores. That newsletter interpretation says nothing about the
speed of a particular laptop. The underlying analysis is not reproduced in the clipping.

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
- [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]
- [[Anthropic - AI R&D Risk Update December 2026]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Product Evals]]
- [[Benchmark Optimization]]
- [[AI for Mathematical Discovery]]
- [[Epoch AI - What Nvidia's Rubin Means for AI Compute Growth]]
- [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
