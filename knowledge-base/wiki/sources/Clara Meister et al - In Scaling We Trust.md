---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-21-meister-et-al-in-scaling-we-trust
source_title: "In Scaling We Trust?"
source_author: "Clara Meister, Ayush Tarun and Sean McLeish"
source_url: "https://cimeister.github.io/blog/in-scaling-we-trust/"
tags:
  - source/summary
  - scaling-laws
  - experimental-design
  - pretraining
  - statistical-inference
source_ids:
  - src-2026-12-21-meister-et-al-in-scaling-we-trust
status: active
---

# Clara Meister et al - In Scaling We Trust

## Summary

Meister, Tarun and McLeish reanalyze public training runs and simulations to ask what a fitted scaling
law actually licenses a researcher to conclude. Four case studies separate three questions: whether the
experiments constrain the target quantity, whether the uncertainty calculation respects the sampling
process, and whether the formula remains adequate where it will be used. The authors test each
conclusion against its intended use, from interpreting a coefficient to choosing a data recipe.

## Key claims

- When all checkpoints from 21 Gemstones runs were treated as independent, a nominal 5% test found
  a significant width-to-depth effect in 92% of 300 random reassignments of the ratios. Two methods
  accounting for dependence within a run reduced that share to 9% and 3%. On Porian et al.'s data,
  even a clustered test could mistake size-dependent formula errors for an effect of a placebo assigned
  per model size.
- For roughly equal original compute on Delphi AdamH, seven runs near a fixed token-to-parameter ratio
  gave only 0.04% fit error but recommended 38–43% of the reference token count at three held-out
  budgets. Varying the allocation across 39 runs at four lower budgets kept recommendations within 7% of
  the reference at all seven budgets.
- At 10²³ FLOPs, a Chinchilla fit to all 81 smaller AdamH runs overpredicted observed loss by 11.3%,
  whereas fitting the estimated minimum loss at each of seven budgets gave a 0.2% error. None of ten
  uncertainty procedures for the Chinchilla fit covered the observations at the three larger budgets.
- Error bands derived from smaller extrapolations covered 226 of 239 observations when the target scale
  multiplier was no larger than one already tested. Coverage fell to 100 of 137 for multipliers up to
  ten times the validated distance and 2 of 18 beyond that.
- In DataDecide, choosing between 300 pairs of recipes for 1B models using C4 log perplexity through 20M
  parameters yielded 112 mistakes with separate fitted size curves versus 26 by ranking the 20M models
  directly. A different power law cut errors to 49. Results were less decisive on the Pile and task
  accuracy.

## Why it matters

A useful scaling experiment starts with the decision and the error large enough to change it. Repeating
seeds, varying the allocation of compute and extending the range of validated forecasts resolve
different uncertainties.

## Tensions / open questions

These are retrospective comparisons, not universal error rates. Placebo assignments reuse the same runs,
the longest extrapolation group covers just two suites, and the reference optima are estimated from
finite grids. Recipe rankings use three seeds at 1B; the methods matched maximum size and seeds but the
full ladders cost 1.3–2.9 times as much compute.

## Affected pages

- [[Scaling Laws]]
- [[LLM Training Pipeline]]
- [[Model Factory]]
- [[Automated AI Research]]

## Raw capture

- [[knowledge-base/raw/sources/In Scaling We Trust]]

## Citations

- Source URL: <https://cimeister.github.io/blog/in-scaling-we-trust/>
- Attribution: Clara Meister, Ayush Tarun and Sean McLeish.

## Related pages

- [[Scaling Laws]]
- [[LLM Training Pipeline]]
- [[Model Factory]]
- [[Automated AI Research]]
- [[Geby Jaff - A Language Model Built by Hand]]
- [[Prime Intellect - INTELLECT-5-mini and Automated Pretraining Research]]
