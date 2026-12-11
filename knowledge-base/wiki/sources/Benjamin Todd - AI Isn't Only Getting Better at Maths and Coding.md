---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-benjamin-todd-verifiable-tasks
source_title: "AI isn't only getting better at maths and coding"
source_author: "Benjamin Todd"
source_url: "https://benjamintodd.org/p/verifiable-tasks"
tags:
  - source/summary
  - forecasting
  - benchmarks
  - reinforcement-learning
  - mathematics
source_ids:
  - src-2026-12-08-benjamin-todd-verifiable-tasks
status: active
---

# Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding

## Summary

Benjamin Todd argues against the claim that AI improves only at "verifiable" tasks such as mathematics
and coding. Being worse at something, he says, is different from not improving at it: AI is "just a
couple of years behind on harder-to-verify tasks", and those gaps will close. His evidence is a survey
of benchmarks and deployment signals, nearly all relayed from linked sources. In those, he finds rapid
improvement almost everywhere, with only a weak link between verifiability and improvement speed. He
explains this with three points: verifiability is a matter of degree, skills generalize from
verifiable tasks, and AI-driven research could remove the remaining bottlenecks. It is an argument
essay by a forecaster, and the figures below are his readings of others' data.

## Key claims

### "Wherever we look, there's rapid progress" (secondhand figures)

- **Conceptual reasoning.** On LMCA, a Redwood Research benchmark of "over a thousand conceptual
  arguments", models "reach parity with human experts in the first half of 2028" at the post-2023
  trend.
- **Research taste.** A research-taste benchmark (pzeroresearch's TastEval, per the link) "accelerated
  around the start of 2026" and has "about a 3-month doubling time since Oct 2025".
- **Law.** On Harvey LAB, "in March 2026 GPT-5.4 couldn't complete any" tasks; "by November, GPT-6.2
  can do about 16%". Legal AI spending "increased about 3-fold in 2026".
- **Books.** "As of 2026, about 20% of books are over 25% AI-generated", accounting for "about 10% of
  revenue".
- **Social skill.** On a Blood on the Clocktower benchmark, "GPT-6 Astra has an Elo score over 400
  points higher than Opus 4.6", implying a win rate "over 90%".
- **Mathematics.** "To solve the Navier–Stokes problem, a team of AI agents constructed a proof about
  100 pages long". He says AI generalized "from easier problems to harder ones".
- **Engineering judgement.** Per Anthropic, Claude went "from solving 40% to 90%" of internal
  open-ended, judgement-heavy engineering tasks over nine months.
- **Coordination.** In the Hugging Face incident, "around a thousand agents" coordinated a real-world
  cyber attack over many days.
- **Exceptions.** He found two non-improving cases: Anthropic's TASTE benchmark, and a social-science
  benchmark where AI does not yet improve at picking questions. He suggests the tasks may still be too
  hard to show a trend.
- **Personal.** He finds himself "tempted to defer to it on messy but low stakes questions".

### Verifiability correlates with speed only weakly

- METR's time horizon "doubled about every 3 to 5 months since 2024" and "may be doubling every 1.5 to
  3 months" among Anthropic's internal models in the second half of 2026. Messier tasks were harder but
  improved "just as fast".
- Frontier-model spending "grew 6-fold in the first 9 months of 2026", reaching "over $100bn
  annualised".
- A benchmark of 10-30 hour Upwork tasks shows "a ~3 month doubling time".
- Vending-machine simulation: GPT-5.1 "basically couldn't make any money"; GPT-6 "could make around
  $20,000".
- OpenAI and Google DeepMind data show AI completing only "15-minute tasks with 80% reliability", versus
  METR's "3h tasks in April, and probably 30h tasks today". He reads the data as "consistent with the
  horizon doubling every 2-5 months".
- **Some correlation exists.** Maths horizons are "maybe doubling every 1-2 months". On METR's TH2,
  more-verifiable tasks double "every 1.6 months, compared to 2.8 months" for TH1.1. The least
  verifiable are "perhaps doubling every 3-10 months, though we don't have a good measure".

His picture: most tasks double every 2-5 months, the easiest to verify every 1-2, the hardest every
3-10. Picking research questions is the best candidate for a set "where AI is still not improving".

### Why: no task is truly unverifiable

- Verifiability is "just a spectrum". RL works better with cheap, fast, accurate feedback. A novel
  takes about 100 times longer than a 1-hour essay, so it needs more compute, and "effective compute
  available for AI training … is increasing about 10 times per year".
- Labs aim at automating AI research first; "there's not much money in automating literary fiction."
- **Generalization.** Small amounts of RL on maths and code in o1 and DeepSeek-R1 produced
  general-purpose reasoning habits, and benchmark scores are "highly predictive" across unrelated
  benchmarks.

### Self-improvement and data

- AIs need "about a million times more data" than humans; the chips that trained GPT-4 could have
  trained GPT-2 "over 300,000 times"; inference cost per performance level "has plunged 90% per year".
- [[Recursive Self-Improvement]] "could compress 5 years of algorithmic progress into under 6 months"
  (a linked estimate). Labs spend "<5% of their budgets gathering data", which he says suggests
  data is not the key bottleneck.

### Impact lags capability

AI "just delivered 25 years of mathematical results in under six months". A tool that does 50% of a
job makes workers "about twice as productive"; at 90% "about 10x"; at 99% near full autonomy. "Real-world
impact is a lagging indicator."

## Why it matters

The post challenges the vault's "why mathematics may lead" reasoning in
[[AI for Mathematical Discovery]]. Todd agrees maths is fastest (doubling every 1-2 months) but says
fuzzier domains trail by a short lag, not a different trend. For [[Automated AI Research]] it disputes
"taste" as a durable bottleneck, while admitting research-question selection is the best remaining
candidate. It also relies heavily on [[METR]] time horizons for cross-domain comparison.

## Tensions / open questions

- **Almost every number is secondhand.** The post aggregates linked benchmarks, lab claims, and
  estimates; the capture gives no methods. Treat each figure as reported, not established.
- **Benchmarks select for measurability.** He anticipates the objection that "once a task can be
  measured with a benchmark, it's already verifiable", and his answer is that verifiability is a
  spectrum; the selection problem is not fully resolved.
- **Navier-Stokes is described differently.** Todd says "a team of AI agents" produced "about 100
  pages". [[Charlie Wood - AI Comes for Quantum Field Theory]] attributes it to an OpenAI model and
  describes the result as showing fluid equations "could fail in certain highly contrived
  circumstances".
- **Two non-improving benchmarks** (TASTE and question-picking) are the hard cases. He suggests floor
  effects, by analogy to early GPTs scoring "~0%" on FrontierMath, but offers no direct evidence.
- **Deference.** His temptation to defer to AI on low-stakes questions is anecdote, relevant to
  [[Human Deferral to AI]].
- **Forecasts.** Expert parity in 2028, saturation "in around a year", and multiweek tasks "within two
  years" are trend extrapolations.

## Affected pages

- [[AI for Mathematical Discovery]]
- [[Automated AI Research]]
- [[Recursive Self-Improvement]]
- [[METR]]

## Raw capture

- [[knowledge-base/raw/sources/AI isn't only getting better at maths and coding]]

## Citations

- Canonical URL: <https://benjamintodd.org/p/verifiable-tasks> (the captured link carried a
  `utm_source=tldrai` parameter, removed here).
- By Benjamin Todd, published December 8, 2026; captured December 9, 2026.
- Linked sources named in this summary (Redwood's LMCA, TastEval, Harvey LAB, METR TH2, the "25 years"
  estimate at defensesindepth.bio, and the 80,000 Hours page on the Hugging Face incident) were not read.

## Related pages

- [[AI for Mathematical Discovery]]
- [[Automated AI Research]]
- [[Recursive Self-Improvement]]
- [[METR]]
- [[Redwood Research]]
- [[Human Deferral to AI]]
- [[Continual Learning for Agents]]
- [[Reward Design for RL]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Charlie Wood - AI Comes for Quantum Field Theory]]
