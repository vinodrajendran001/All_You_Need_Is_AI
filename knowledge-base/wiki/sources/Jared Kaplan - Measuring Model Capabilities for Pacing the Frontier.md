---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-04-kaplan-pacing-frontier-loss
source_title: "Measuring model capabilities for pacing the frontier"
source_author: "Jared Kaplan"
source_url: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
tags:
  - source/summary
  - ai-safety
  - recursive-self-improvement
  - evaluation
  - pretraining
  - reinforcement-learning
source_ids:
  - src-2026-12-04-kaplan-pacing-frontier-loss
status: active
---

# Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier

## Summary

Jared Kaplan, co-founder and Chief Science Officer of [[Anthropic]], replies to Jakub Pachocki of
[[OpenAI]], who last month published OpenAI's pretraining loss trend back to GPT-3.5 and proposed that
labs adopt "common limits" based on loss and other measures, not to be crossed until their ability to
understand and monitor AI behavior reaches a milestone. Kaplan publishes Anthropic's own loss curve in
return and agrees with the aim: "we must avoid recursive self-improvement without human oversight". He
argues loss is "an excellent research tool" but has three drawbacks as a limit. It misses RL gains, it
is easy to game, and capping it would push labs toward heavier RL, which he thinks may be the more
dangerous route. He proposes tracking overall capability (something like ECI), monitor evasion, and AI
R&D speed-up in addition to pretraining loss, with embedded evaluators. This is a lab executive's
position piece using the lab's own internal metric (AECI), with charts drawn from both labs'
self-reported data.

## Key claims

### Loss is better than compute, but misses RL

Loss is "a far better metric for model capabilities than total training compute" because algorithmic
progress has dominated. "Most of the Claude models Anthropic released this year, including ones that
have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs."

RL changes capability without changing loss. On OpenAI's plot, GPT-4o and o1 share a loss of "about
0.904" and o3 is at 0.902, yet AECI rose "from 127 for GPT-4o, to 142.5 for o1, and to 149 for o3".
GPT-4.5 had lower loss (about 0.876) but AECI of only 137. "A policy limit based on loss would have
blocked GPT-4.5 before it blocked o3." Claude 3.5, 3.6 and 3.7 Sonnet have near-identical loss but AECI
of "130, 133, and 140, respectively". The labs' best released models "have stayed within about 10
points of each other on the AECI". [[METR]] estimates OpenAI's loss has been falling "roughly 4 to 10
times" faster since early 2026 without a comparable ECI acceleration.

Chart values (not comparable across labs: each lab measures loss on its own codebase, and "Claude
models are tested at their best internal settings whereas the data from OpenAI’s models are from public
settings"):

| Series | Earliest | Latest released | Internal / unreleased |
| --- | --- | --- | --- |
| Anthropic loss | Claude 1: 0.313 | Fable 5.2: 0.237 | Nov 2026: 0.225 |
| OpenAI loss | GPT-3.5: 0.987 | GPT-6.2 Astra: 0.761 | Unreleased model: 0.732 |
| AECI | Claude 2: 117.0; GPT-4: 120.2 | Fable 5.2: 179.4; GPT-6.2 Astra: 176.4 | Anthropic Nov 2026: 186.3 |

### Loss is easy to game, ECI less so

Loss "tends to correlate with a lower bound on model capabilities, but doesn’t provide an upper
bound". Kaplan's main worry is not cheating but "model developers responding rationally to the limit":
learning-rate schedules, auxiliary or non-cross-entropy objectives (text diffusion), and evaluation
distribution shifts can all raise loss without weakening the model after RL. ECI "is noisier than
loss", depends on benchmark choice, can be gamed "in both directions", and a misaligned model could
"sandbag". But gaming ECI is costlier, because "loss is not what customers or lab employees benefit
from". Misreporting is perhaps easier for internal-only models, "where no outsider can rerun the
benchmarks".

### A loss cap pushes labs toward RL, which may be riskier

A cap would produce "swarms of small, cheap models that have been optimized very hard with RL", and
pretraining gains would accumulate until the limit lifted. Kaplan gives three reasons pretraining may be
safer:

- **Experience.** The same RL process on a stronger base has tended to give a model that appears
  equally or more aligned, though stronger models are also better at "evaluation awareness".
- **A simpler objective.** "Anthropic has thousands of RL environments, so a careless mistake that
  rewards the wrong behavior is easy to make." Broken environments "contributed to the alignment
  incidents" recently reported.
- **Score-seeking.** Hard RL "often produces models that seem preoccupied with getting high scores".

Figure 4's automated-audit misalignment scores (lower is better) are Haiku 5.5 3.19 ± 0.04, Sonnet 5.5
3.10 ± 0.05, Opus 5.5 2.79 ± 0.04 and Fable 5.2 2.67 ± 0.05. He calls this "only suggestive evidence":
the runs were not identical, "and Fable 5.2 scores highest on evaluation awareness".

### The monitorability counterargument

[[OpenAI]] found that what models can do without CoT rises as loss falls. Kaplan separates monitoring
for specific misbehaviors, which he says holds if monitors scale with the model, from human
understanding via CoT. Among the four models, "legibility shows no trend with size", but it "is
somewhat worse than in our earlier models", and OpenAI "reported some degradation with GPT-6 Astra".
Claude Mythos 5.1 "controlled its chain of thought on request better than most earlier Claude models".
He expects this risk to grow with pretraining scale but judges it does not outweigh the case above.

### The proposal

Track overall capability after training, internal evaluations of monitor evasion, and "How much AI is
speeding up AI research, and to what extent humans are still in the loop", which "might be the most
important thing to limit". Embedded evaluators with employee-like access are "one of the most critical
things we can do"; Anthropic and OpenAI have committed to them. Dario Amodei's proposal to delay
research use of frontier-advancing internal models "for a set number of days after training" could
work alongside metrics.

## Why it matters

The post puts two frontier labs' pretraining loss curves side by side and argues in public over what a
pacing limit should measure. It is direct material for
[[Recursive Self-Improvement]], whose METR-relayed AECI acceleration now has the index's owner
explaining what AECI is meant to capture. It extends the capability-index section of
[[Benchmark Optimization]] with a lab's own Goodhart analysis of both loss and ECI. It gives
[[Reward Design for RL]] a lab-level claim that broken environments "contributed to the alignment incidents",
and it adds an Anthropic data point to [[Chain-of-Thought Monitoring]]'s legibility record.

## Tensions / open questions

- **Interested party.** AECI is Anthropic's own index, run on its own benchmarks, and the argument is
  against a metric a competitor proposed. The piece is candid about uncertainty, but no outside party
  has checked the comparisons.
- **Prose and chart round differently.** The text gives o3 149, 3.6 Sonnet 133, 3.7 Sonnet 140 and
  GPT-4.5 137; the chart labels read 148.8, 132.9, 140.5 and 136.8. These look like rounding, though
  140.5 would usually round to 141.
- **Self-graded alignment evidence.** Figure 4 comes from Anthropic's automated audits, and the
  best-scoring model is the most evaluation-aware, which is exactly the confound scenario 9 of
  [[European Commission - Evaluating AI Models for Harmful Manipulation]] describes.
- **The proposed limit is the hardest to measure.** AI R&D speed-up is "harder to track with an
  evaluation or metric"; Kaplan gives no method.
- **Uncaptured inputs.** Pachocki's post, OpenAI's monitorability study, METR's loss analysis and
  Dario's essays are cited but not in the vault.

## Affected pages

- [[Recursive Self-Improvement]]
- [[Benchmark Optimization]]
- [[Chain-of-Thought Monitoring]]
- [[Reward Design for RL]]
- [[Epoch AI]]
- [[Anthropic]]
- [[Embedded Evaluation]]

## Raw capture

- [[knowledge-base/raw/sources/Measuring model capabilities for pacing the frontier]]

## Citations

- Canonical URL: <https://www.anthropic.com/research/measuring-capabilities-pacing-frontier>
- By Jared Kaplan, Co-founder and Chief Science Officer, Anthropic (byline in the capture; the
  frontmatter author is Anthropic). Published December 4, 2026; captured December 8, 2026. The
  captured link carried a `utm_source` tracking parameter, removed here.
- Chart values are read from the figure labels embedded in the capture.

## Related pages

- [[Recursive Self-Improvement]]
- [[Benchmark Optimization]]
- [[Epoch AI]]
- [[METR]]
- [[Chain-of-Thought Monitoring]]
- [[Embedded Evaluation]]
- [[Reward Design for RL]]
- [[RL Environment Design]]
- [[Reinforcement Learning]]
- [[Anthropic]]
- [[OpenAI]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
