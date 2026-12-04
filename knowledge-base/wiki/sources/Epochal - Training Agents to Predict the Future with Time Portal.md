---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-12-01-epochal-time-portal-forecasting
source_title: "Training agents to predict the future with Time Portal"
source_author: "Epochal"
source_url: "https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal"
tags:
  - source/summary
  - reinforcement-learning
  - environments
  - forecasting
  - search-agents
  - evaluation
source_ids:
  - src-2026-12-01-epochal-time-portal-forecasting
status: active
---

# Training Agents to Predict the Future with Time Portal

## Summary

Epochal, the company that sells Time Portal, describes how it turns already-resolved events into
reinforcement-learning environments for forecasting agents. The core problem is a dilemma. Future
events cannot be scored until they resolve, which "can often be months or years later". Past events
can be scored at once, but an agent searching today's web "can simply look up the answer". Time
Portal is Epochal's answer: the agent's search and page-fetch tools are routed through "a view of
the internet as it existed at a chosen timestamp". Search returns only pages that existed by that
cutoff, and a fetch returns the archived version from that moment.

The post then reports one demonstration run. **Qwen3.5-9B** was trained on about **10,000** time-gated
environments built from past prediction-market events (Kalshi and Polymarket are named), with reward
`1 - Brier Score`. Its forecasting skill on **600** later test events rose from **12.4** to **24.0**,
above **Qwen3.5-27B**'s **20.7** with the same tools. A control run trained with live search pushed
training reward toward 1 but "performs poorly" on the time-gated test set. All results are first-party
and self-reported by the vendor of the tool being shown. The post reports one training run per
condition, gives no confidence intervals, and labels the ungated test curve with no values.

## Key claims

### Why past events need a time gate

A forecasting environment gives the agent "1) an event to forecast and 2) web tools to research the
event." The outcome must be known so the forecast can be scored, "yet remain hidden from the agent
during web searches". The post illustrates the leak with one query about the Federal Reserve's June
2026 decision. Live search returns post-decision articles, labelled "Leaks the outcome". Time Portal
set to March 22, 2026 returns only March articles, with the label "No leak: only what existed on
March 22." The past becomes a scalable source of environments "*only if the agent's version of the
web is gated to what existed before each event resolved*".

### The training recipe

Training "follows the standard agentic RL recipe": the agent researches each event several times, each
forecast is scored, and the model learns from the rewards. The post does not name the RL algorithm. The
reward `1 - Brier Score` "ranges from 0 for a fully confident wrong one to 1 for a fully confident
correct forecast", and the post argues it rewards calibration because confident mistakes are penalized
more heavily. A pseudocode loop opens a portal at each event's `as_of` time ("a moment before the event
resolved"), runs `k` rollouts with only `portal.search` and `portal.fetch`, and scores each with
`1 - brier(f, event.outcome)`. The prompt in the published traces tells the agent its tools "return
only material published before the current date and time, and there is no other network access".

### Temporal split and the skill metric

"To prevent leakage", the training environments come from events resolved by March 2026 and the **600**
test environments from events resolved between May and August 2026. Forecasting skill is measured
against "a uniform prediction that spreads probability evenly across the options, where 0 is no better
and 100 is perfect". The exact formula is not given.

### Measured results (self-reported, single run)

- **Gated run:** training reward rose from **0.72** to **0.77**. Test skill rose from **12.4** to
  **24.0**, described as "nearly double". The post says the trained model "scores higher than
  Qwen3.5-27B, a model three times its size, given the same tools (20.7)". The 27B model is a fixed
  untrained baseline, not a 27B model trained the same way.
- **Ungated control:** "the same model with the same recipe", with live search during training and Time
  Portal at test time. Training reward rose from **0.85** to **0.97**. The post's explanation is that
  the agent "learned to search for the answer directly" and then forecast "with near-certainty". Its
  test skill is described only as "performs poorly".

### What the agent learned, shown on one event

The post says the trained agent learned to look for "the latest news instead of only general
background" and to trust "the newest evidence over stale reports". One test question is shown: "Will
any man other than Alcaraz and Sinner win a 2026 Grand Slam?", forecast as of Apr 24, 2026, 18:22 UTC,
resolved yes. Before training, the agent searched season previews and went "with the betting
favorites", giving Yes **7%**. After training, it searched `April 2026 tennis updates French Open
2026`, found a report that Alcaraz had pulled out of the Rome Masters and French Open with a wrist
injury, and gave Yes **72%**. The text introduces "each example below", but the capture contains only
this one.

### Scaling argument (argued, not measured)

The post closes by saying that "prediction markets alone provide at least hundreds of thousands" of
events. In its view, environments stop being "the limiting factor", and forecasting can scale "with
stronger base models, many more environments, and longer research".

## Why it matters

This is the vault's first source on forecasting as an agentic RL task. It is also a clean case of an
environment property deciding what RL teaches. With an ungated search tool, the outcome is inside the
agent's action space, so the reward pays for looking up the answer. That matches the shortcut failure
mode on [[RL Environment Design]]. Here the shortcut is time leakage rather than a weak verifier, and
the fix is a restriction on the tool, not a stricter grader. The source adds a proper scoring rule used
directly as an RL reward to [[Reward Design for RL]]. It gives
[[Search-Augmented Language Models]] a search tool whose index depends on time. For
[[Benchmark Optimization]], it shows that one test set had to be gated in two ways: by a temporal split
and by gating the evaluation tools too. It is another Qwen-based training result for [[Qwen]].

## Tensions / open questions

- **Vendor demonstration.** Epochal sells Time Portal. The post reports one run per condition, no seeds
  or intervals, no comparison with prediction-market prices or human forecasters, and no trained 27B
  baseline. The "three times its size" comparison sets a trained 9B model against an untrained 27B
  model.
- **Gate fidelity is assumed, not audited.** The post does not say how page dates are established, or
  how pages that were updated, mis-dated, or later edited are handled. Any page that slips through
  would teach the lookup shortcut that the ungated control shows. The decisive Alcaraz report says the
  update was shared "on Friday". Apr 24, 2026 was a Friday, so this evidence may have been published
  on the cutoff day, near the edge of the gate; the capture shows no publication date.
- **Parametric leakage is not discussed.** Gating search does not hide outcomes the base model saw in
  pretraining. For the May to August 2026 test events this is less likely, because the vault records
  Qwen3.5 models in use by April 2026 ([[Perplexity - Advancing Search-Augmented Language Models]]).
  Training events resolved by March 2026 could still overlap the base model's pretraining data, and
  the post does not address this.
- **Chart details do not fully match the text.** The charts' x-axis, "Training environments", runs past
  **12k**, while the text says about **10,000**. Possible explanations include repeated passes or
  counted rollouts, but the post does not say. The ungated test-skill chart has no values. A vault
  reading of its SVG coordinates (approximate, not stated by the source) puts its first checkpoint
  near 16 and later points mostly near 9-14. The gated run's first checkpoint is 12.4. The post does
  not explain why the same base model starts at different values, which may reflect noise in 600-event
  evaluations. Read the same way, the gated run's next-to-last checkpoint is about 21.7, so the
  headline 24.0 is the final single evaluation.
- **One worked example.** The before-and-after tennis case is one chosen event. The behaviour claims
  ("latest news", "newest evidence") are observations, not measured rates.
- **Metric opacity.** "Skill" is defined relative to a uniform forecast, but no formula is given. The
  test set's question types and class balance are not described.

## Affected pages

- [[RL Environment Design]]
- [[Reward Design for RL]]
- [[Search-Augmented Language Models]]
- [[Benchmark Optimization]]
- [[Qwen]]

## Raw capture

- [[knowledge-base/raw/sources/Training agents to predict the future with Time Portal]]

## Citations

- Canonical URL: <https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal> (the
  captured link carried a `utm_source=tldrai` tracking parameter, removed here).
- By Epochal on its company blog, published December 1, 2026; captured December 3, 2026. Author and
  date come from the capture's frontmatter. Nothing was fetched from the web.
- The post links an earlier Epochal post, "Introducing Time Portal", which is not captured in the
  vault.
- Chart values beyond those in the text and chart labels (0.72, 0.77, 0.85, 0.97, 12.4, 24.0, 20.7) are
  vault readings of SVG coordinates and are marked as approximate.

## Related pages

- [[RL Environment Design]]
- [[Reward Design for RL]]
- [[Search-Augmented Language Models]]
- [[Benchmark Optimization]]
- [[Qwen]]
- [[Agentic Reinforcement Learning]]
- [[Typed Probabilistic Decision Models]]
- [[Perplexity - Advancing Search-Augmented Language Models]]
- [[Tool Use and Function Calling]]
- [[Small Language Models]]
