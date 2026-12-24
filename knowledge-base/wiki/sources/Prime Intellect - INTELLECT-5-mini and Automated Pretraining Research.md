---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-22-prime-intellect-intellect-5-mini
source_title: "INTELLECT-5-mini: Automating Pretraining Research"
source_author: "Elie Bakouch, Sebastian Müller and Garrett Goon (Prime Intellect)"
source_url: "https://www.primeintellect.ai/pretraining"
tags:
  - source/summary
  - pretraining
  - automated-ai-research
  - scaling-laws
  - gpu-fleet-reliability
source_ids:
  - src-2026-12-22-prime-intellect-intellect-5-mini
status: active
---

# Prime Intellect - INTELLECT-5-mini and Automated Pretraining Research

## Summary

Prime Intellect's three-person pretraining team reports how it used agents to run experiments and
operate a cluster while training INTELLECT-5-mini from scratch. The team compares 82 checkpoints with 27
other open base models on filtered public documents and also reports a separate internal code
evaluation. Its efficiency argument depends on estimated training budgets, so the report distinguishes
fitted predictions from loss targets actually reached during training.

## Key claims

- The 87B-parameter model activates 3.6B parameters per token. Training consumed 5.5 trillion tokens in
  5.5 days on 1,024 H100s. An operator agent monitored training, investigated anomalies and coordinated
  recovery; the team reports 91.6% goodput without human infrastructure intervention.
- The team excluded documents with significant training-text overlap or a loss drop of at least 5%
  between consecutive checkpoints relative to typical changes in their category. This left 5,525 of
  7,500 UncheatableEval documents, including 894 of 2,000 code files, for all 28 models.
- On that subset INTELLECT-5-mini reached 0.5540 bits per byte overall and 0.3485 on code. Ten models
  had lower overall loss; nine of those used more than twelve times the training compute by the authors'
  estimates.
- A curve fitted to smaller runs and anchored to the final unaveraged checkpoint predicted a 32.9-fold
  compute advantage at Marin Mochi's code loss. Averaged weights first matched it at 3.02 trillion
  tokens, implying 38.5-fold under the same budget estimates. Across evaluations the run reached only 57
  of 81 targets.
- The internal benchmark weighted whole private files and recent public edits equally. The model ranked
  tenth of 28 at 0.3467 bits per byte. In a separate comparison across 17 repositories every model
  tested had higher loss on late-2026 code than on early-2025 code.

## Why it matters

Saving intermediate checkpoints makes it possible to investigate both compute-to-target claims and
sudden changes after exposure to related text. A final loss alone cannot distinguish either effect.

## Tensions / open questions

The frontier is for base-model prediction on selected texts, not downstream coding performance. Training
FLOPs use six times active parameters times tokens, with partial or imputed token counts for some
competitors. Filtering was informed by Prime Intellect's own corpus and losses, not equivalent access to
competitors' data. The private test and agent operations are first-party reports without a matched
manual run.

## Affected pages

- [[Automated AI Research]]
- [[GPU Fleet Reliability]]
- [[Scaling Laws]]
- [[Model Factory]]

## Raw capture

- [[knowledge-base/raw/sources/INTELLECT-5-mini Automating Pretraining Research]]

## Citations

- Source URL: <https://www.primeintellect.ai/pretraining>
- Attribution: Elie Bakouch, Sebastian Müller and Garrett Goon (Prime Intellect).

## Related pages

- [[Automated AI Research]]
- [[GPU Fleet Reliability]]
- [[Scaling Laws]]
- [[Model Factory]]
- [[Clara Meister et al - In Scaling We Trust]]
