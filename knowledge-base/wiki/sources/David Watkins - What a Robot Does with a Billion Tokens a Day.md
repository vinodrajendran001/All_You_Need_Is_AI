---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-28-watkins-robot-billion-tokens
source_title: "What a Robot Does with a Billion Tokens a Day"
source_author: "David Watkins"
source_url: "https://whattotelltherobot.com/p/what-a-robot-does-with-a-billion"
tags:
  - source/summary
  - robotics
  - inference
  - cost
  - opinion
source_ids:
  - src-2026-12-28-watkins-robot-billion-tokens
status: active
---

# David Watkins - What a Robot Does with a Billion Tokens a Day

## Summary

David Watkins writes a first-person analysis essay. His starting point is Micron's "Robot RAM" pitch: its
December earnings presentation says high-end humanoid robots "require over 100 GB of DRAM and multiple
terabytes of storage".

He argues that this pitch and "the AI industry's sudden interest in robotics are really about the same
problem". The industry "needs a new source of rapid, compounding compute demand, and robotics is the next
market segment positioned to fill that role".

He then estimates how many tokens a deployed robot would consume. The answer depends almost entirely on
architecture:

- **Continuous frontier loop.** Roughly 800 million to a billion tokens in an assumed 16-hour shift.
- **Compile or distill once.** No frontier model calls in the deployed control loop.

He cites research that already front-loads model calls into development and then ships frozen policies.
His conclusion: "Micron might be right about the memory and the frontier labs might be wrong about the
tokens."

The demand statistics are relayed from others: Apollo, the Ramp AI Index, OpenRouter, Micron and
CoreWeave. The token scenarios are labelled "illustrative". Watkins says their "context sizes,
intervention frequencies, and sustained utilization rates are assumptions".

## Key claims

### The token-demand problem, as relayed

- **Micron.** Micron posts "gross margins north of 86%" while tightening supply on consumer memory. It
  pitches humanoid robots to investors as the reason memory prices stay high. Watkins says he has
  "personally seen in robotics companies" that the 100 GB figure is "a likely reality".
- **Debt-financed data centers.** Companies financing data centers with debt are "depreciating GPUs over
  five or six years". He links CoreWeave's 10-K for this.
- **Saturation.** The core market of developers and knowledge workers "is starting to look saturated".
  Longer agent loops yield "incremental growth", which "does not justify trillion-dollar infrastructure
  buildouts".
- **Apollo, citing the Ramp AI Index.** U.S. business spending on AI tokens slowed "to 1% to 3% a month
  between August and November 2026, down sharply from 87% monthly growth in March 2025". Median AI spend
  per employee "ticked down slightly to $16.10 a month in November".
- **OpenRouter.** "raw token volume kept climbing", but "paid spend held roughly flat through the fall
  because caching and efficiency drove the average price per paid token down 84% in 2026".
- **Apollo's note.** Apollo's analysts titled a note "Slowing Token Spend Shows Compute Demand Isn't
  Unlimited".

### Three ways to program a robot

Watkins names three overlapping approaches:

- **Vision-Language-Action (VLA) models.** These map observations and language to actions, "typically
  running locally on the robot".
- **Code as Policies (CaP) and agentic harnesses.** Here, frontier models "write, test, and compose
  executable control code".
- **Model Predictive Control (MPC) and classical modeling.**

All three can use sim2real and real2sim2real pipelines. His bet is "we are going to use all three
together". The question for AI labs is "whether that frontier model needs to be called every time the
robot folds another shirt".

He notes that the approach labs "need to dominate the narrative" is "the one that keeps their models in
the loop".

### The arithmetic, with stated assumptions

The essay draws on two benchmarks:

- **ACE-CaP-0 (November 2026).** It developed a charger-insertion policy "using between 730,000 and 1.09
  million output tokens over 2.6 to 3.7 hours".
- **CaP-Bench.** The multi-turn CaP-Agent0 configuration "allowed up to 66 language and vision-language
  model calls per trial", and cube-stacking trials averaged "113.6 seconds".

From these, the essay's figure estimates daily token demand per robot:

| Case | Daily tokens | Basis |
| --- | --- | --- |
| Best, for labs (continuous frontier loop) | ~800M to 1B | ~66 calls per 2-minute task at ~25k to 30k tokens per call, for 16 hours |
| Medium (reusable intermediates plus corner cases) | ~5M to 12M | ~30 to 50 interventions per shift at ~150k to 250k tokens each |
| Worst, for labs (compile or distill once) | Zero at runtime | ~1M output tokens (~20M total) in development |

He describes the best case as "Every robot is worth dozens of heavy software engineering users on an API
bill". The medium case is "two orders of magnitude smaller". The worst case for labs "is actually a great
outcome for robotics engineers".

### Frozen policies already exist

"Systems like RHO and ACE-CaP-0 front-load the LLM search during development and ship frozen policies
that achieve 70% to 92% success with zero LLM calls in the control loop."

Watkins adds that simulation rollouts can "distill compact VLAs, which is something I have seen firsthand
with Ti0.1 and π₀-style work". This turns "expensive frontier reasoning into lightweight, generalizable
intermediates that run locally at low cost".

### The most tokens bought the worst result

Figure 4 of the ACE-CaP-0 report compares three ways of developing a policy for the same charger-insertion
task:

| Approach | Output tokens | Development time | Real-world success |
| --- | --- | --- | --- |
| Real-world only | 730K | 3.7 hours | 86.7% |
| Sequential real2sim2real | 1.86M | 3.5 hours | 0% |
| Simulation on demand | 1.09M | 2.6 hours | 100% |

The approach that used the most tokens "failed every single real-world evaluation". The reason given:
"The simulated environment provided cleaner visual and depth information than the physical robot could
actually observe, and the resulting policy failed to grasp the plug."

Watkins draws a general lesson: "How you structure the learning problem, what information you make
available to the agent, and when you choose to use simulation can matter considerably more than how much
inference you throw at the problem."

### Mechanism design and the hype loop

- **Mechanism design.** Asked to design mechanisms, models "seem much more comfortable with legs and
  bicycles than with mechanisms for manipulating objects". His guess is that they "may have benefited
  from internal test harnesses for locomotion".
- **A gripper test.** He proposes a manipulation equivalent: peg insertion on a NIST board, with a
  controller trained for each candidate gripper. That would mean a development-time burst of tokens with
  "little recurring demand from the deployed fleet".
- **The feedback loop.** Robotics startups' genuine excitement leads AI labs to cite their activity as
  proof of token demand. "Valuations climb", and memory makers repeat the DRAM story.
- **The closing irony.** Every robot "might need a workstation's worth of DRAM precisely because we
  figured out how to stop paying a frontier model to fold every shirt".

## Why it matters

The essay connects four vault threads.

- **[[Robot Training Data]].** The ACE-CaP-0 comparison shows a simulator blind spot in *sensing*, not
  only in physics. The simulated robot saw cleaner visual and depth data than the real one. The same
  task also succeeded when simulation was used on demand. That suggests how simulation is used can
  matter as much as whether it is used.
- **[[Knowledge Distillation]].** A practitioner frames distillation as the economic off-switch for
  frontier inference. This echoes the Workspace Models argument already on that page, that it "might be
  more efficient if agents don't actually control robots".
- **[[Enterprise AI Adoption]].** The Ramp-via-Apollo figures counter the "exploding AI spend" framing on
  that page. Spending growth slowed sharply, and the median per-employee spend "ticked down slightly".
- **[[OpenRouter]].** Watkins reports that the average price per paid token fell 84% in 2026. He
  describes rising raw volume but roughly flat paid spend through the fall. The time periods and
  denominators differ.

## Tensions / open questions

- **The best case rests on a maximum.** CaP-Bench allowed up to 66 calls per trial. The essay uses
  that limit on every task. Taking its assumptions literally gives 480 two-minute tasks in 16 hours;
  480 × 66 calls at 25,000 to 30,000 tokens each gives 792 million to 950.4 million tokens
  (vault arithmetic). The headline is a rounded scenario, not a measured average or a ceiling for
  deployed robots.
- **Two different ranges.** The opening estimate of 730,000 to 1.09 million output tokens covers
  the two methods with nonzero success in Figure 4. The failed sequential approach used 1.86
  million. The shorter range does not cover all three methods.
- **One task, unknown trials.** The Figure 4 comparison is a single charger-insertion task. The number
  of trials behind 86.7%, 0% and 100% is not in the capture.
- **Unspecified range.** The capture does not say which tasks, or how many trials, produced the "70% to
  92%" range.
- **Secondhand statistics.** The demand figures come from Apollo and Ramp, a chain of relays. Spend
  growth measures money, not tokens, so falling prices can hide rising use, as the OpenRouter point
  itself shows.
- **Firsthand but undocumented.** The claims about distilling VLAs (Ti0.1, π₀-style), Watkins's support
  for Micron's 100 GB DRAM figure and models' mechanism-design comfort are firsthand impressions or
  guesses, with no data.
- **No deployment measurement.** No real robot's token consumption is measured. Watkins also says that
  frontier models synthesizing policies is "a real technical step forward". The argument therefore
  concerns where and how often the models are called, not whether they help.
- **Name clash.** "Apollo" here is the publisher of a data-center outlook. It is not the AI-safety
  organization of a similar name that appears elsewhere in the vault.

## Affected pages

- [[Robot Training Data]]
- [[Knowledge Distillation]]
- [[Enterprise AI Adoption]]
- [[OpenRouter]]

## Raw capture

- [[knowledge-base/raw/sources/What a Robot Does with a Billion Tokens a Day]]

## Citations

- Source URL: <https://whattotelltherobot.com/p/what-a-robot-does-with-a-billion> (the `utm_source`
  parameter has been removed).
- Attribution: David Watkins (byline in the capture).
- Date: published 2026-12-28 (captured 2026-12-30). The ID uses the publication date.
- Relayed, not captured:
  - Micron's December earnings presentation;
  - CoreWeave's FY25 10-K;
  - Apollo's 2027 Data Center Outlook and the Ramp AI Index;
  - OpenRouter's 2026 state-of-AI page;
  - the ACE-CaP-0 report (arXiv 2611.16872) and CaP-Bench (arXiv 2603.22435);
  - RHO;
  - a Gamers Nexus video from December 24.

## Related pages

- [[Robot Training Data]]
- [[Knowledge Distillation]]
- [[Enterprise AI Adoption]]
- [[OpenRouter]]
- [[Brian Potter - How to Train Your Robot]]
- [[Alex Shipps - A New Form of Memory Helps Robots Learn Complex Skills]]
- [[swyx - The Case for AI Systems Engineering]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Inference Efficiency Frontier]]
- [[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]]
- [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
