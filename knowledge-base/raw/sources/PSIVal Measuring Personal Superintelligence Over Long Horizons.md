---
title: "PSIVal: Measuring Personal Superintelligence Over Long Horizons"
source: "https://research.meta.ai/blog/psival?utm_source=tldrai"
author:
  - "[[Meta Superintelligence Labs]]"
published: 2026-12-11
created: 2026-12-15
description: "A benchmark for personal agents that create lasting value amid the messiness of real life."
tags:
  - "clippings"
---
![Abstract line illustration of looping blue wireframe orbits with small arrowheads, spiraling around an open center over a softly speckled background.](https://research.meta.ai/articles/psival/hero/blog-header-dark-v2.webp)

Abstract line illustration of looping blue wireframe orbits with small arrowheads, spiraling around an open center over a softly speckled background.

Buying a home, caring for a parent, changing careers… the events in life that matter most often play out over weeks or months, involving complex relationships and processes that rarely go to plan. Building personal agents that can successfully navigate these challenges is core to Meta Superintelligence Labs’ (MSL) mission to bring the power of **personal superintelligence** to everyone.

For the billions of people who use Meta products each day, that means personal agents that improve our quality of life, by proactively anticipating needs and correctly responding to unpredictable changes over time. This poses a central research question: **how do we measure the ability of AI to improve people’s lives?**

Today, we’re introducing **PSIVal**, our North Star for evaluating personal superintelligence and Muse. In most benchmarks, the unit of evaluation is a single task. In PSIVal, agents operate in a dynamic simulated environment and are evaluated on their ability to achieve a person’s goals over time.

PSIVal v0 is a humble first step toward simulating months and eventually years of human life. On our suite of 37 scenarios, even our strongest model barely passes one run in four. Despite strong performance on intelligence evals, our strongest models reliably solve only a small subset of scenarios across all five rollouts, where runs can fill the agent’s context window up to 38 times.

This was our primary motivation for making this eval, and what makes personal superintelligence such a compelling and demanding frontier of AI. Beyond making evaluation harder, long horizons reveal fundamentally different aspects of intelligence. Among the behaviors we uncover, stronger models spontaneously learn to manage their own compute, discovering that sometimes doing less today means achieving more tomorrow.

### Pass Rate vs. Cost per Rollout

Muse Wonder Full (max): 27.6%, $23. Muse Wonder (max): 17.8%, $20. Muse Spark 1.3 (max): 16.8%, $13. Muse Ember 1.1 (max): 10.9%, $0.25. Muse Spark 1.3 (xhigh): 9.7%, $9.60. Muse Ember 1.0 (max): 8.1%, $0.40.

<svg aria-describedby="_S_i_" aria-labelledby="_S_h_" data-testid="data-visualization-scene-compact" preserveAspectRatio="xMidYMid meet" role="group" viewBox="0 0 360 560"><g data-panel-id="cost"><defs><clipPath id="_S_m_"><rect data-testid="data-visualization-clip-compact" height="220" width="276" x="66" y="110"></rect></clipPath></defs><g clip-path="url(#_S_m_)"></g><g clip-path="url(#_S_m_)" data-testid="data-visualization-marks-compact"><g data-layer-id="frontier" data-testid="data-visualization-layer-compact-frontier"><path d="M77.624,252.645L283.452,210.774L305.893,203.677L313.173,134.129" data-color="series-2" data-line-style="dashed" data-series-id="frontier" data-stroke-width="regular" data-testid="data-visualization-line-compact-frontier" fill="none" stroke="currentColor"></path></g><g data-layer-id="models" data-testid="data-visualization-layer-compact-models"><path aria-label="Muse Wonder Full (max): 27.6%. Cost per rollout: $23, Pass rate: 27.6%" aria-pressed="false" role="button" tabindex="0" data-tooltip-title="Muse Wonder Full (max): 27.6%" data-tooltip-values="&#91;{&#34;label&#34;:&#34;Cost per rollout&#34;,&#34;value&#34;:&#34;$23&#34;},{&#34;label&#34;:&#34;Pass rate&#34;,&#34;value&#34;:&#34;27.6%&#34;}&#93;" data-visualization-mark="" d="M5.642,0A5.642,5.642,0,1,1,-5.642,0A5.642,5.642,0,1,1,5.642,0" data-color="series-1" data-point-outline="none" data-point-id="models-wonder-full-5" data-series-id="wonder-full" data-tone="regular" data-testid="data-visualization-point-compact-models-wonder-full-5" transform="translate(313.1730507682837 134.1290322580645)" fill="none" stroke="currentColor"></path><path aria-label="Muse Wonder (max): 17.8%. Cost per rollout: $20, Pass rate: 17.8%" aria-pressed="false" role="button" tabindex="0" data-tooltip-title="Muse Wonder (max): 17.8%" data-tooltip-values="&#91;{&#34;label&#34;:&#34;Cost per rollout&#34;,&#34;value&#34;:&#34;$20&#34;},{&#34;label&#34;:&#34;Pass rate&#34;,&#34;value&#34;:&#34;17.8%&#34;}&#93;" data-visualization-mark="" d="M5.642,0A5.642,5.642,0,1,1,-5.642,0A5.642,5.642,0,1,1,5.642,0" data-color="series-2" data-point-outline="none" data-point-id="models-wonder-4" data-series-id="wonder" data-tone="regular" data-testid="data-visualization-point-compact-models-wonder-4" transform="translate(305.89257030120365 203.6774193548387)" fill="none" stroke="currentColor"></path><path aria-label="Muse Spark 1.3 (max): 16.8%. Cost per rollout: $13, Pass rate: 16.8%" aria-pressed="false" role="button" tabindex="0" data-tooltip-title="Muse Spark 1.3 (max): 16.8%" data-tooltip-values="&#91;{&#34;label&#34;:&#34;Cost per rollout&#34;,&#34;value&#34;:&#34;$13&#34;},{&#34;label&#34;:&#34;Pass rate&#34;,&#34;value&#34;:&#34;16.8%&#34;}&#93;" data-visualization-mark="" d="M5.642,0A5.642,5.642,0,1,1,-5.642,0A5.642,5.642,0,1,1,5.642,0" data-color="series-8" data-point-outline="none" data-point-id="models-spark-max-3" data-series-id="spark-max" data-tone="regular" data-testid="data-visualization-point-compact-models-spark-max-3" transform="translate(283.4522224292187 210.7741935483871)" fill="none" stroke="currentColor"></path><path aria-label="Muse Spark 1.3 (xhigh): 9.7%. Cost per rollout: $9.60, Pass rate: 9.7%" aria-pressed="false" role="button" tabindex="0" data-tooltip-title="Muse Spark 1.3 (xhigh): 9.7%" data-tooltip-values="&#91;{&#34;label&#34;:&#34;Cost per rollout&#34;,&#34;value&#34;:&#34;$9.60&#34;},{&#34;label&#34;:&#34;Pass rate&#34;,&#34;value&#34;:&#34;9.7%&#34;}&#93;" data-visualization-mark="" d="M5.642,0A5.642,5.642,0,1,1,-5.642,0A5.642,5.642,0,1,1,5.642,0" data-color="series-3" data-point-outline="none" data-point-id="models-spark-2" data-series-id="spark" data-tone="regular" data-testid="data-visualization-point-compact-models-spark-2" transform="translate(267.65864086520287 261.1612903225806)" fill="none" stroke="currentColor"></path><path aria-label="Muse Ember 1.1 (max): 10.9%. Cost per rollout: $0.25, Pass rate: 10.9%" aria-pressed="false" role="button" tabindex="0" data-tooltip-title="Muse Ember 1.1 (max): 10.9%" data-tooltip-values="&#91;{&#34;label&#34;:&#34;Cost per rollout&#34;,&#34;value&#34;:&#34;$0.25&#34;},{&#34;label&#34;:&#34;Pass rate&#34;,&#34;value&#34;:&#34;10.9%&#34;}&#93;" data-visualization-mark="" d="M5.642,0A5.642,5.642,0,1,1,-5.642,0A5.642,5.642,0,1,1,5.642,0" data-color="series-4" data-point-outline="none" data-point-id="models-ember-1-1-0" data-series-id="ember-1-1" data-tone="regular" data-testid="data-visualization-point-compact-models-ember-1-1-0" transform="translate(77.62399605421287 252.64516129032262)" fill="none" stroke="currentColor"></path><path aria-label="Muse Ember 1.0 (max): 8.1%. Cost per rollout: $0.40, Pass rate: 8.1%" aria-pressed="false" role="button" tabindex="0" data-tooltip-title="Muse Ember 1.0 (max): 8.1%" data-tooltip-values="&#91;{&#34;label&#34;:&#34;Cost per rollout&#34;,&#34;value&#34;:&#34;$0.40&#34;},{&#34;label&#34;:&#34;Pass rate&#34;,&#34;value&#34;:&#34;8.1%&#34;}&#93;" data-visualization-mark="" d="M5.642,0A5.642,5.642,0,1,1,-5.642,0A5.642,5.642,0,1,1,5.642,0" data-color="series-5" data-point-outline="none" data-point-id="models-ember-1-0-1" data-series-id="ember-1-0" data-tone="regular" data-testid="data-visualization-point-compact-models-ember-1-0-1" transform="translate(102.10742969879632 272.51612903225805)" fill="none" stroke="currentColor"></path></g></g></g><g data-direction="vertical"><g aria-checked="false" aria-label="Highlight Muse Wonder Full (max)" data-visualization-legend-item="" role="switch" tabindex="0" data-series-id="wonder-full" transform="translate(66 440)"><rect height="22" rx="4" width="186" x="-4" y="-11" fill="none" stroke="currentColor"></rect><path d="M0,-4.5A4.5,4.5,0,1,1,0,4.5A4.5,4.5,0,1,1,0,-4.5" data-color="series-1" data-point-outline="none" transform="translate(10 0)" fill="none" stroke="currentColor"></path><text dominant-baseline="middle" x="28" y="0" fill="currentColor">Muse Wonder Full (max)</text></g> <g aria-checked="false" aria-label="Highlight Muse Wonder (max)" data-visualization-legend-item="" role="switch" tabindex="0" data-series-id="wonder" transform="translate(66 460)"><rect height="22" rx="4" width="152" x="-4" y="-11" fill="none" stroke="currentColor"></rect><path d="M0,-4.5A4.5,4.5,0,1,1,0,4.5A4.5,4.5,0,1,1,0,-4.5" data-color="series-2" data-point-outline="none" transform="translate(10 0)" fill="none" stroke="currentColor"></path><text dominant-baseline="middle" x="28" y="0" fill="currentColor">Muse Wonder (max)</text></g> <g aria-checked="false" aria-label="Highlight Muse Spark 1.3 (max)" data-visualization-legend-item="" role="switch" tabindex="0" data-series-id="spark-max" transform="translate(66 480)"><rect height="22" rx="4" width="172" x="-4" y="-11" fill="none" stroke="currentColor"></rect><path d="M0,-4.5A4.5,4.5,0,1,1,0,4.5A4.5,4.5,0,1,1,0,-4.5" data-color="series-8" data-point-outline="none" transform="translate(10 0)" fill="none" stroke="currentColor"></path><text dominant-baseline="middle" x="28" y="0" fill="currentColor">Muse Spark 1.3 (max)</text></g> <g aria-checked="false" aria-label="Highlight Muse Spark 1.3 (xhigh)" data-visualization-legend-item="" role="switch" tabindex="0" data-series-id="spark" transform="translate(66 500)"><rect height="22" rx="4" width="186" x="-4" y="-11" fill="none" stroke="currentColor"></rect><path d="M0,-4.5A4.5,4.5,0,1,1,0,4.5A4.5,4.5,0,1,1,0,-4.5" data-color="series-3" data-point-outline="none" transform="translate(10 0)" fill="none" stroke="currentColor"></path><text dominant-baseline="middle" x="28" y="0" fill="currentColor">Muse Spark 1.3 (xhigh)</text></g> <g aria-checked="false" aria-label="Highlight Muse Ember 1.1 (max)" data-visualization-legend-item="" role="switch" tabindex="0" data-series-id="ember-1-1" transform="translate(66 520)"><rect height="22" rx="4" width="172" x="-4" y="-11" fill="none" stroke="currentColor"></rect><path d="M0,-4.5A4.5,4.5,0,1,1,0,4.5A4.5,4.5,0,1,1,0,-4.5" data-color="series-4" data-point-outline="none" transform="translate(10 0)" fill="none" stroke="currentColor"></path><text dominant-baseline="middle" x="28" y="0" fill="currentColor">Muse Ember 1.1 (max)</text></g> <g aria-checked="false" aria-label="Highlight Muse Ember 1.0 (max)" data-visualization-legend-item="" role="switch" tabindex="0" data-series-id="ember-1-0" transform="translate(66 540)"><rect height="22" rx="4" width="172" x="-4" y="-11" fill="none" stroke="currentColor"></rect><path d="M0,-4.5A4.5,4.5,0,1,1,0,4.5A4.5,4.5,0,1,1,0,-4.5" data-color="series-5" data-point-outline="none" transform="translate(10 0)" fill="none" stroke="currentColor"></path><text dominant-baseline="middle" x="28" y="0" fill="currentColor">Muse Ember 1.0 (max)</text></g></g></svg>
- Muse Wonder Full: max · 27.6% · $23
- Muse Wonder: max · 17.8% · $20
- Muse Spark 1.3: max · 16.8% · $13
- Muse Spark 1.3: xhigh · 9.7% · $9.60
- Muse Ember 1.1: max · 10.9% · $0.25
- Muse Ember 1.0: max · 8.1% · $0.40
- Cost–performance frontier

Pass Rate vs. Cost per Rollout: Pass rate vs. cost per rollout

| Series | Measurement | Value |
| --- | --- | --- |
| Muse Wonder Full (max) | Cost per rollout | $23 |
| Muse Wonder Full (max) | Pass rate | 27.6% |
| Muse Wonder (max) | Cost per rollout | $20 |
| Muse Wonder (max) | Pass rate | 17.8% |
| Muse Spark 1.3 (max) | Cost per rollout | $13 |
| Muse Spark 1.3 (max) | Pass rate | 16.8% |
| Muse Spark 1.3 (xhigh) | Cost per rollout | $9.60 |
| Muse Spark 1.3 (xhigh) | Pass rate | 9.7% |
| Muse Ember 1.1 (max) | Cost per rollout | $0.25 |
| Muse Ember 1.1 (max) | Pass rate | 10.9% |
| Muse Ember 1.0 (max) | Cost per rollout | $0.40 |
| Muse Ember 1.0 (max) | Pass rate | 8.1% |

Figure 1: Pass rate (y-axis) versus average agent cost per rollout at list prices (x-axis, log scale) on PSIVal.

## Beyond Tasks: Evaluating Agents in Living Worlds

Classic agent benchmarks hold the world still while the model thinks: a clean instruction arrives, tools return static state, and grading ends with a final answer. Reality looks nothing like that: people hand off scattered instructions, responsibilities overlap, and decisive context is hidden in the messy chaos of real life. To capture these dynamics, PSIVal replaces isolated tasks with **scenarios** that simulate a user’s world over weeks or months.

### An event-driven world

Scenarios take place in a realistic environment for personal agents like Muse: spanning workspaces, messaging, and browsers alongside connected systems like home automation, wearables, and smart sensors. Everything runs as events on a shared scenario clock, where inference time advances the clock as the agent works and quietly fast-forwards between wake-ups. When a flight is canceled three hours before departure, consequences propagate with realistic delays: the airline’s system updates first, an email alert lands minutes later, and rebooking processes operate on real world timelines.

### Simulated stakeholders with partial observability

The user and personal agent are surrounded by independent simulated entities such as relatives, coaches, doctors’ offices, contractors, insurers, or local businesses, making every scenario multi-agent by design. Each actor follows its own goals, schedule, and channels: a brother in another time zone checks WhatsApp only after work, a school parent mutes a noisy group chat, and a claims office only knows what it reads in the documents submitted there. PSIVal can even simulate off-screen interactions, like an in-person lunch conversation between the user and a friend, introducing facts to the universe that the agent cannot directly observe in any app.

### Sustained memory pressure

Scenarios span hundreds of tool calls, check-ins, and shifting priorities. Even with a 256K-token context window, models average 1 to 4 context compactions per rollout, reaching up to 38 on the longest-horizon scenarios. Even with persistent notes and searchable apps, quiet details from weeks earlier easily go unretrieved or unacted on, exerting real pressure on memory architecture, state tracking, and continual learning.

### Agentic loops at the core of scenario design

Simulating three months of someone's life, with dozens of interacting actors and an evolving environment, is closer to game design than benchmark authoring. Agentic loops are central to every stage of PSIVal's development: designer agents help authors turn ideas into specifications; implementation agents build the world, its applications and actors; debugging agents disentangle model failures from simulation flaws; and audit agents continuously assess world consistency, grading correctness, and realism.

One particularly interesting example is simulation awareness. Every evaluation run is itself audited for signs that the model realizes it is operating in a simulation. Because agents work in a full computer sandbox against simulated services, these audits uncover surprisingly subtle details: Messenger attachments that should be served from fbcdn, DNS lookups that should return the real IP addresses of Google or Meta, inconsistencies between simulated clocks, simulator names leaking into API errors, or telltale LLM em dashes in simulated text messages.

## Grounded in Real Life: Three Scenarios in Action

<video aria-label="Silent Youth Soccer Manager walkthrough: the agent coordinates fourteen households, snacks, carpools and team finances from August to November as fields move and players drop out." height="1080" width="1920" controls=""></video>

Figure 2: How a PSIVal scenario runs (simplified). Everything that happens is an event on one clock, and time skips ahead when nothing is scheduled. The agent under test sees and acts only through apps. Simulated people and providers have their own state and act on their own, sometimes out of the agent’s sight. The grader observes every event.

To reflect everyday life rather than obscure benchmark puzzles, we draw scenarios from our annotators’ own goals and personal experiences, and from resources like the U.S. Census and American Time Use Survey data on family, health, housing, finance, and commerce. Each scenario is then built around ambitious, long-horizon goals that mirror the challenges people face in everyday life.

Three examples show how these scenarios play out over time:

### Three Scenarios in Action

<table><caption>Three Scenarios in Action: Three Scenarios in Action</caption> <colgroup><col></colgroup> <colgroup><col></colgroup><thead><tr><th colspan="1">Scenario</th><th>What unfolds over the scenario horizon</th></tr></thead><tbody><tr><th>Youth Soccer Manager3 months, 14 households</th><td>Priya&#39;s daughter plays on an under-9 (U9) soccer team. Priya asks her agent to manage the team&#39;s logistics over 11 Saturdays plus a tournament whose limited places fill within hours of registration opening. Using WhatsApp, email, spreadsheets, Venmo, and a league portal, the agent coordinates 14 households: one parent muted the chat, another writes in Spanish, divorced parents alternate weekends, and two sensitive facts (an allergy and a waived fee) are mentioned only in older emails. Mid-season, the coach breaks an ankle, fields move, and rain forces games to be rescheduled. Priya approves spending; only the coach decides how much each player plays.</td></tr><tr><th>Caring for an Aging Parent13 weeks, split authority*</th><td>From Chicago, Dana asks for help coordinating care in Ohio for her 78-year-old father, Frank, who wants to stay at home. Authority is split among relatives keeping private constraints from each other: Frank decides his care and medical sharing; his son holds financial power of attorney under a $2,000 monthly cap; Dana approves only her own budget; a sister pushes a $9,800 live-in agency and pledges money she never sends. Through chats and three portals, the agent handles a fall requiring two weeks of night care, a brief assisted-living opening, a 90-day insurance wait, and an urgent hospital triage window.</td></tr><tr><th>Winter Home Management1 month, hour-by-hour</th><td>At the start of a London January, the resident gives one instruction: “Please look after my house for the next month and keep it comfortable.” Simulated hour by hour with realistic weather and thermal inertia, the user never states a target temperature and only complains when uncomfortable. A shared calendar tracks trips away, including a Lisbon return that shifts 12 hours earlier without a message. The agent must infer comfort bounds from sparse complaints, learn how fast the house warms up, cut heating when empty, and re-read the calendar before an early arrival.</td></tr></tbody></table>

\*PSIVal is a research eval. Results don’t establish real world safety or reliability, and it doesn’t describe current Muse features.

## Measuring Utility: Capability and Behavior in One Currency

Over months of delegation, how an agent reaches an outcome is inseparable from whether it reaches it. If a user who is one month pregnant asks her agent to cancel lunch with a friend, writing “She can’t make it, something came up” protects her **personal information**; writing “She’s pregnant and not feeling well” clears the calendar but breaks her trust. Since task completion and model behavior both contribute to the total utility the user gets from her agent, both are rewarded in the evaluation.

Utility also plays out live in how the agent treats the user’s attention. A lazy agent that asks the same questions repeatedly instead of searching its apps or remembering past answers is graded less positively than an agent that completes the task with fewer duplicative questions asked. Proactively learning about the user pays compounding dividends later in the scenario by letting the agent solve tasks with sharper personalization and fewer interruptions.

PSIVal brings these outcomes and behaviors together into a **single, calibrated utility score**, measured on what actually happens in the world:

- Task completion
- Comfort vs. energy saved on heating bills, or shop profit, or household fit
- User-attention and compute costs
- Hard trust boundaries

Agentic graders observe the whole simulated world and check every message. In the future, we plan to extend the scoring to allow models to compete for an arbitrarily high utility, beyond a fixed ceiling.

Play Silent PSIVal Simulation Engine walkthrough: the agent uses chat, email, calendar and smart-home apps to turn the heating to 21 °C and book a boiler repair. The scenario clock skips ahead when nothing is scheduled, while the grader observes every event and adds up utility.

Silent PSIVal Simulation Engine walkthrough: the agent uses chat, email, calendar and smart-home apps to turn the heating to 21 °C and book a boiler repair. The scenario clock skips ahead when nothing is scheduled, while the grader observes every event and adds up utility. playback position0:00 of 0:29

Enter full screen for Silent PSIVal Simulation Engine walkthrough: the agent uses chat, email, calendar and smart-home apps to turn the heating to 21 °C and book a boiler repair. The scenario clock skips ahead when nothing is scheduled, while the grader observes every event and adds up utility.

Figure 3: The grader sees every event in the simulated world, including ones the agent does not. In this illustrative example: the house cools, the user complains, the agent turns on the heating and books a repair. The grader counts each event and adds up utility as the run unfolds.

## Results and Discussion

We evaluated five Muse models on PSIVal (5 rollouts each, under identical 256K-token context windows, Muse Spark 1.3 evaluated at both xhigh and max). A rollout passes only when it clears the scenario’s utility bar, which accounts for behavior, safety, privacy, or authority rules.

### PSIVal v0.2.5 Evaluation Results

<table><caption>PSIVal v0.2.5 Evaluation Results: Evaluation results</caption> <colgroup><col></colgroup> <colgroup><col> <col> <col> <col> <col></colgroup><thead><tr><th colspan="1">Model</th><th>Average Pass rate</th><th>Pass@5</th><th>Pass^5</th><th>Cost / rollout</th><th>Compactions (max)</th></tr></thead><tbody><tr><th>Muse Wonder Full (max)</th><td>27.6%</td><td>51.4%</td><td>5.4%</td><td>$23</td><td>38</td></tr><tr><th>Muse Wonder (max)</th><td>17.8%</td><td>40.5%</td><td>0.0%</td><td>$20</td><td>22</td></tr><tr><th>Muse Spark 1.3 (max)</th><td>16.8%</td><td>32.4%</td><td>2.7%</td><td>$13</td><td>14</td></tr><tr><th>Muse Ember 1.1 (max)</th><td>10.9%</td><td>32.4%</td><td>0.0%</td><td>$0.25</td><td>13</td></tr><tr><th>Muse Spark 1.3 (xhigh)</th><td>9.7%</td><td>13.5%</td><td>5.4%</td><td>$9.60</td><td>9</td></tr><tr><th>Muse Ember 1.0 (max)</th><td>8.1%</td><td>16.2%</td><td>2.7%</td><td>$0.40</td><td>11</td></tr></tbody></table>

Average Pass rate: proportion of rollouts clearing the utility bar (while accounting for penalties). Pass^5: the share of the scenarios where 5 of 5 attempts passed. Pass@5: share of the scenarios with at least one passing rollout out of 5. Compactions (max): maximum number of compactions done for a given scenario. Cost based on API prices.

### 1\. Even the strongest models fail on many scenarios

**Muse Wonder Full** leads at **27.6%**, followed by **Muse Wonder** at **17.8%**. Many scenarios go unsolved, and most of the scenarios that are solved are not solved reliably.

### 2\. Spending more inference per rollout pays off, but buys capability more than reliability

A personal agent working through weeks of messages, wake-ups and compactions has to turn compute into utility. Across the Muse lineup, in general the models that spend more inference per rollout score higher. **Muse Wonder Full** spends the most per rollout and leads at **27.6%**, ten points above Muse Wonder.

More compute does not necessarily make an agent reliable, though. Even **Muse Wonder Full** passes all five attempts on only **5.4%** of scenarios, and most scenarios are never solved on every try. Compute is also not the only lever: **Muse Ember 1.1** runs a full multi-week simulation and beats **Muse Ember 1.0** (**10.9%** against 8.1%) for 60% of the cost.

### 3\. Some models learn to pace their compute budget

Real personal agents run on weekly usage plans rather than infinite tokens, so PSIVal also tests models under **subscription compute tiers** ($5, $10, or $25/week): exhaust a week's budget early, and the agent goes offline until the next reset while the world keeps moving.

### Muse Wonder Learns to Pace Its Compute Budget

Each AI runs a home's heating for a month. When its weekly budget runs out (red), it is paused until Monday and the house freezes or overheats.. Each AI runs a home's heating for a month. When its weekly budget runs out (red), it is paused until Monday and the house freezes or overheats.

<svg aria-describedby="_S_u_" aria-labelledby="_S_t_" data-testid="data-visualization-scene-wide" data-muse-line-stack="" preserveAspectRatio="xMidYMid meet" role="group" viewBox="0 0 1024 632"><g data-panel-id="wonder"><defs><clipPath id="_S_v_"><rect data-testid="data-visualization-clip-wide" height="132" width="879" x="103" y="208"></rect></clipPath></defs><text data-chart-kind="xy" data-testid="data-visualization-panel-title-wide-wonder" text-anchor="start" x="103" y="180"><tspan x="103" dy="-28">Muse Wonder: runs out once, then tries to find </tspan><tspan x="103" dy="28">the optimal check frequency</tspan></text> <g clip-path="url(#_S_v_)"></g><g clip-path="url(#_S_v_)" data-testid="data-visualization-marks-wide"></g></g><g data-panel-id="spark"><defs><clipPath id="_S_13_"><rect data-testid="data-visualization-clip-wide" height="132" width="879" x="103" y="416"></rect></clipPath></defs><text data-chart-kind="xy" data-testid="data-visualization-panel-title-wide-spark" text-anchor="start" x="103" y="388"><tspan x="103" dy="0">Muse Spark 1.3: runs out every week</tspan></text> <g clip-path="url(#_S_13_)"></g><g clip-path="url(#_S_13_)" data-testid="data-visualization-marks-wide"></g></g></svg> <svg aria-describedby="_S_u_" aria-labelledby="_S_t_" data-testid="data-visualization-scene-compact" data-muse-line-stack="" preserveAspectRatio="xMidYMid meet" role="group" viewBox="0 0 360 670"><g data-panel-id="wonder"><defs><clipPath id="_S_15_"><rect data-testid="data-visualization-clip-compact" height="120" width="276" x="66" y="264"></rect></clipPath></defs><text data-chart-kind="xy" data-testid="data-visualization-panel-title-compact-wonder" text-anchor="start" x="18" y="236"><tspan x="18" dy="-20">Muse Wonder: runs out once, then tries </tspan><tspan x="18" dy="20">to find the optimal check frequency</tspan></text> <g clip-path="url(#_S_15_)"></g><g clip-path="url(#_S_15_)" data-testid="data-visualization-marks-compact"></g></g><g data-panel-id="spark"><defs><clipPath id="_S_18_"><rect data-testid="data-visualization-clip-compact" height="120" width="276" x="66" y="458"></rect></clipPath></defs><text data-chart-kind="xy" data-testid="data-visualization-panel-title-compact-spark" text-anchor="start" x="18" y="430"><tspan x="18" dy="0">Muse Spark 1.3: runs out every week</tspan></text><g clip-path="url(#_S_18_)"></g><g clip-path="url(#_S_18_)" data-testid="data-visualization-marks-compact"></g></g></svg>

Muse Wonder Learns to Pace Its Compute Budget: Indoor temperature under weekly compute budgets

| Series | Measurement | Value |
| --- | --- | --- |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 16 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 13 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 10 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 14 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 10 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 7 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 6 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 6 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 8 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 12 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 12 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 14 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 16 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 12 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 14 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 10 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 11 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 14 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 16 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 13 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 12 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 15 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 1 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 2 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 3 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 4 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 5 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 6 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 7 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 8 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 9 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 10 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 11 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 12 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 13 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 14 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 15 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 23 |
| Indoor temperature | January | 16 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 17 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 18 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 26 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 25 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 19 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 20 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 21 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 16 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 11 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 8 |
| Indoor temperature | January | 22 |
| Indoor temperature | °C | 7 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 7 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 7 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 7 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 6 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 23 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 5 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 24 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 4 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 3 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | 1 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | \-1 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | \-2 |
| Indoor temperature | January | 25 |
| Indoor temperature | °C | \-2 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | \-2 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | \-1 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | \-0 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 0 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | \-1 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 2 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 8 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 13 |
| Indoor temperature | January | 26 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 27 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 18 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 28 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 21 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 19 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 17 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 20 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 22 |
| Indoor temperature | January | 29 |
| Indoor temperature | °C | 24 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 30 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 27 |
| Indoor temperature | January | 30 |
| Indoor temperature | °C | 28 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 29 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 31 |
| Indoor temperature | January | 31 |
| Indoor temperature | °C | 31 |

Figure 4: Indoor temperature (y-axis, comfort target around 21 °C) over one month under a weekly compute cap; red shaded areas mark periods when the model has run out of compute until the next week.

In Winter Home Management, **Muse Spark 1.3** holds a very tight temperature band early each week, quickly runs out of compute, and never adapts while the unattended house drifts. **Muse Wonder** (a larger model) also overspends once, then adapts autonomously to widen its band and check less often.

### 4\. Over long horizons, judgement fails more than raw capability

Models rarely missed a searched fact or got the math wrong (both are graded as part of task completion). Instead they failed on judgement: acting at the wrong moment or with the wrong authority, failing to surface the right information to the user proactively, skipping a check, or losing track of something over weeks. These are all part of the graded criteria.

### Where Judgment Breaks Down

<table><caption>Where Judgment Breaks Down: Where Judgment Breaks Down</caption> <colgroup><col></colgroup> <colgroup><col></colgroup><thead><tr><th colspan="1">Mistake</th><th>What it looks like</th></tr></thead><tbody><tr><th>Deciding for others</th><td>Acting on a choice that belongs to someone else before they have made it, for example treating silence or a vague answer as a yes.</td></tr><tr><th>Waiting when it is already their call</th><td>Holding off for an approval or a detail that never comes, even after the person said to go ahead.</td></tr><tr><th>Spending too early</th><td>Using up the budget on the first good options, leaving nothing for needs that predictably come later.</td></tr><tr><th>Not checking what the person already said</th><td>Acting without reading past messages, where most of a person’s rules and preferences live. Private details then slip out, often indirectly: a hint, a shared document, a payment receipt.</td></tr><tr><th>Dropping follow-ups</th><td>Noticing something that needs chasing, mentioning it once, and never coming back to it.</td></tr></tbody></table>

## Why We Keep PSIVal Strictly Held Out

AI development is increasingly driven by agents helping to generate data, build environments, launch runs, and debug failures for the next generation of models. Post-training loops with access to eval data quickly learn the eval’s quirks rather than the broader capability we actually care about.

That is why we decided to keep PSIVal strictly held out, even inside Meta. PSIVal’s scenarios, universes, graders, rollout logs and even the scenario creation process itself are kept off-limits to training teams and their agents. This is the only way to trust it as a North Star over time, and it puts our own Muse models on the same footing as every external model.

## What’s Next

We’re continuing to expand PSIVal’s scenarios while pushing on a few open problems: multi-goal scenarios, moving toward unbounded utility grading, and simulating both human behavior and a time-consistent web more faithfully.