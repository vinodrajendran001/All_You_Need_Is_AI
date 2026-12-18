---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-11-meta-psival
source_title: "PSIVal: Measuring Personal Superintelligence Over Long Horizons"
source_author: "Meta Superintelligence Labs"
source_url: "https://research.meta.ai/blog/psival"
tags:
  - source/summary
  - evals
  - long-horizon-agents
  - personal-agents
source_ids:
  - src-2026-12-11-meta-psival
status: active
---

# PSIVal: Measuring Personal Superintelligence Over Long Horizons

## Summary

[[Meta]] Superintelligence Labs (MSL) introduces PSIVal, which it calls "our North Star for evaluating personal superintelligence and Muse". It is a first-party benchmark in which personal agents act inside a simulated world over weeks or months and are judged on whether a person's goals are achieved. Single tasks are not the unit of evaluation.

PSIVal v0 has 37 scenarios. In them, "even our strongest model barely passes one run in four", and runs "can fill the agent's context window up to 38 times". Meta reports four findings:

- the best Muse model passes 27.6%
- more inference buys capability more than reliability
- some models learn to pace a weekly compute budget
- failures are mostly failures of judgement, not of retrieval or arithmetic

The suite is "strictly held out, even inside Meta". Meta adds that PSIVal "is a research eval. Results don't establish real world safety or reliability, and it doesn't describe current Muse features."

## Key claims

### Scenarios instead of tasks

- **An event-driven world.**
  - Scenarios span workspaces, messaging, browsers, home automation, wearables and sensors.
  - Everything runs as events on one scenario clock: inference time advances the clock, and the clock fast-forwards between wake-ups.
  - Consequences arrive with realistic delays. For example, an airline cancellation updates the airline's system first and the email alert lands minutes later.
- **Simulated stakeholders with partial observability.** Relatives, coaches, insurers and businesses each have their own goals, schedules and channels. Some interactions happen off-screen. This makes every scenario "multi-agent by design".
- **Memory pressure.** "Even with a 256K-token context window, models average 1 to 4 context compactions per rollout, reaching up to 38 on the longest-horizon scenarios."
- **Three published examples:**
  - *Youth Soccer Manager*: 3 months, 14 households, 11 Saturdays plus a tournament. A muted parent, a Spanish-speaking parent and an allergy mentioned only in older emails complicate the job.
  - *Caring for an Aging Parent*: 13 weeks of split authority over Frank, 78. A son holds power of attorney "under a $2,000 monthly cap". A sister pushes "a $9,800 live-in agency". There is also "a 90-day insurance wait".
  - *Winter Home Management*: one London month, simulated hour by hour. The user never states a target temperature, and a Lisbon return "shifts 12 hours earlier without a message".
- **Sources of scenarios.** Scenarios come from annotators' own goals and experiences and from U.S. Census and American Time Use Survey data.

### Grading

- PSIVal combines outcomes and behaviour into "a **single, calibrated utility score**". The score covers:
  - task completion
  - domain trade-offs, such as comfort against heating cost
  - user-attention and compute costs
  - "Hard trust boundaries"
- Meta's example: telling a friend "She's pregnant and not feeling well" clears the calendar but breaks trust.
- An agent that repeats questions instead of searching its apps or remembering past answers scores lower.
- "Agentic graders observe the whole simulated world and check every message", including events the agent does not see.
- A rollout passes only when it clears the scenario's utility bar, after penalties for behaviour, safety, privacy and authority.

### Built and audited by agents

- Separate agents handle each stage: designer agents write specifications, implementation agents build worlds and actors, debugging agents separate model failures from simulation flaws, and audit agents check consistency, grading and realism.
- Every run is audited for **simulation awareness**. The audits look for signs a model notices it is in a simulation, such as attachments not served from fbcdn, DNS that does not return real Google or Meta addresses, clock inconsistencies, simulator names in API errors, and "telltale LLM em dashes in simulated text messages".

### Results (v0.2.5; 5 rollouts each, 256K context, list prices)

| Model | Avg pass | Pass@5 | Pass^5 | Cost / rollout | Compactions (max) |
| --- | --- | --- | --- | --- | --- |
| Muse Wonder Full (max) | 27.6% | 51.4% | 5.4% | $23 | 38 |
| Muse Wonder (max) | 17.8% | 40.5% | 0.0% | $20 | 22 |
| Muse Spark 1.3 (max) | 16.8% | 32.4% | 2.7% | $13 | 14 |
| Muse Ember 1.1 (max) | 10.9% | 32.4% | 0.0% | $0.25 | 13 |
| Muse Spark 1.3 (xhigh) | 9.7% | 13.5% | 5.4% | $9.60 | 9 |
| Muse Ember 1.0 (max) | 8.1% | 16.2% | 2.7% | $0.40 | 11 |

- **More inference helps capability more than reliability.** Models that spend more per rollout generally score higher. But "Even **Muse Wonder Full** passes all five attempts on only **5.4%** of scenarios."
- **Compute is not the only lever.** Ember 1.1 beats Ember 1.0 "(**10.9%** against 8.1%) for 60% of the cost".
- **Pacing a compute budget.** Under subscription compute tiers of "$5, $10, or $25/week", an agent that exhausts its budget goes offline until the reset.
  - In the winter-home scenario, Muse Spark 1.3 "quickly runs out of compute, and never adapts".
  - Muse Wonder "also overspends once, then adapts autonomously to widen its band and check less often".
- **Judgement fails more than capability.** Models "rarely missed a searched fact or got the math wrong". The named failure modes are:
  - deciding for others
  - waiting when it is already their call
  - spending too early
  - not checking what the person already said
  - dropping follow-ups

### Held out

"PSIVal's scenarios, universes, graders, rollout logs and even the scenario creation process itself are kept off-limits to training teams and their agents." Meta says this is "the only way to trust it as a North Star", and that it "puts our own Muse models on the same footing as every external model".

## Why it matters

PSIVal is the vault's largest first-party case of [[Multi-Turn Evaluation]] in which the unit is a months-long trajectory in a changing world. The grader sees events the agent cannot. The table reports average pass rate, Pass@5 and Pass^5 side by side, which illustrates the vault's point that pass@k and pass^k answer different questions. The suite is also an instance of [[Benchmark Optimization]] defences:

- held out from the lab's own training agents
- audited for simulation awareness

The budget-pacing result ties evaluation to [[Reasoning Effort Control]] and [[Agent Memory]]: a model that learns to "check less often" is managing its own compute.

## Tensions / open questions

- **Everything is first-party.** Meta's own models are scored on Meta's own benchmark, and no external models are reported. Meta says external models are on the same footing, but none appear, and there is no outside replication.
- **The prose rounds the table.**
  - "ten points above Muse Wonder" is 9.8 points in the table (27.6% against 17.8%).
  - "for 60% of the cost" is $0.25 against $0.40, which is 62.5%.
- **Reliability does not follow capability.** Muse Spark 1.3 at xhigh has the same Pass^5 (5.4%) as Wonder Full, with about a third of the average pass rate. With 37 scenarios, 5.4% is two scenarios, so Pass^5 differences may be noise.
- **The grader is not open to inspection.** The utility score is "calibrated", but the calibration method, the utility bar and the grader's accuracy are not described. Because the suite is held out, outsiders cannot audit it.
- **Labels and costs.** The text calls the suite "PSIVal v0" while the results table is "v0.2.5". Costs are at "API prices", so the subscription-tier budgets ($5 to $25 a week) are a separate, simulated constraint.
- **Budget pacing has only an illustration.** It is shown for one scenario (winter home) and two models, with no pass-rate effect reported.

## Affected pages

- [[Multi-Turn Evaluation]]
- [[Meta]]
- [[Benchmark Optimization]]
- [[Reasoning Effort Control]]

## Raw capture

- [[knowledge-base/raw/sources/PSIVal Measuring Personal Superintelligence Over Long Horizons]]

## Citations

- Canonical URL: <https://research.meta.ai/blog/psival>
- By Meta Superintelligence Labs on research.meta.ai, published December 11, 2026; captured December 15, 2026. The captured link carried a `utm_source=tldrai` parameter, removed here.
- All results are first-party and self-reported, at list API prices. The capture's charts are rendered as SVG and table data, from which the figures above were read.

## Related pages

- [[Multi-Turn Evaluation]]
- [[Benchmark Optimization]]
- [[Agentic Testing]]
- [[Reasoning Effort Control]]
- [[Agent Memory]]
- [[Context Engineering]]
- [[Meta]]
- [[FD - Agent Muse Compute Demand]]
