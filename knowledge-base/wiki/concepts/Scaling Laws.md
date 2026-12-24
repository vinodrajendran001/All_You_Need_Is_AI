---
type: concept
created: 2026-12-18
updated: 2026-12-24
tags:
  - concept
  - scaling
  - llm-training
source_ids:
  - src-2026-12-16-cai-roberts-malladi-end-to-end-scaling-laws
  - src-2026-06-02-dwarkesh-reiner-pope-flashcards
  - src-2026-06-24-bytebytego-llm-vs-slm
  - src-2026-12-08-weightspacelabs-theta
  - src-2026-11-30-ai2-olmicro
  - src-2026-12-22-prime-intellect-intellect-5-mini
  - src-2026-12-21-meister-et-al-in-scaling-we-trust
status: active
---

# Scaling Laws

## Definition

Scaling laws are empirical power-law fits that predict how a model's loss or accuracy changes with compute, parameter count and training tokens. Their main practical use is choosing a **compute-optimal** model size for a fixed budget. The standard method fits IsoFLOP curves: at each compute budget, train several sizes, find the size with the lowest loss, and fit how that optimum moves with compute (Chinchilla, with compute C ≈ 6ND for N parameters and D tokens).

## Why it matters

The fitted optimum decides how big a model a lab trains and on how many tokens. Several vault sources now argue that the pretraining-only optimum is the wrong target, either because inference cost dominates over a model's lifetime or because the stages after pretraining change the answer.

## Current synthesis

- [[Ziyang Jack Cai et al - How to Fit End-to-End Scaling Laws]] fits matched IsoFLOP curves after pretraining, SFT and RL on Delphi/Marin checkpoints from 3×10¹⁸ to 3×10²⁰ FLOPs. The exponent stays near 0.35–0.40 at every stage, but the optimum shrinks: at 10²¹ FLOPs, ~3.4B for pretraining, ~1.7B after SFT and ~1.1B after RL. Out of sample, new 998M and 1.6B models beat every pretraining-optimal 3.4B seed by 6–8 points of pass@1 after identical post-training. An appendix puts the optimal RL share near 15–23% of total compute, well above the few percent of compute used by standard runs that give RL 1% of pretraining tokens, which the authors call "strongly under-allocated". The scale is small and the RL-share optimum sits near the sweep's edge.
- Deployment economics push the same direction. [[Dwarkesh Patel - Reiner Pope Flashcards]] argues that counting pretraining, RL and inference together can make it rational to pretrain far past Chinchilla-optimal data. [[ByteByteGo - Large Language Models vs Small Language Models]] describes deliberate overtraining of small models. See [[Small Language Models]].
- The opposite case appears in [[Weight Space Labs - Introducing Theta]]: at tokens-per-parameter ratios far above Chinchilla's ~20, a smaller model trained longer scored below a larger one at about the same compute, so the authors conclude the budget "is better spent on a larger Theta than on more tokens". Theta is a transformer autoencoder over network weights, not a language model, so the comparison is indirect.
- [[Ai2 - Introducing Olmicro]] uses a fit across four smaller models to predict its 2.7B model's base score "to within 0.3 points", a size-ladder use of the same idea.

## Checkpoint comparisons and the cost of choosing poorly

[[Prime Intellect - INTELLECT-5-mini and Automated Pretraining Research]]

Prime Intellect reports a fitted compute multiplier separately from the first averaged checkpoint to
match each target loss. Twenty-four of 81 targets remained predictions only. Repricing other models at a
common tokens-per-parameter ratio changes the denominator without measuring what loss those models would
reach on shorter runs.

[[Clara Meister et al - In Scaling We Trust]]

A size ladder can predict loss along a fixed tokens-per-parameter ratio without identifying the best
allocation. In the authors' example, two Chinchilla fits agree exactly at 20 tokens per parameter yet
prescribe 91B versus 36B tokens at 10²¹ FLOPs. Varying allocation at fixed compute tests the distinction
that the decision requires.

## Open questions

- Does the 2–3× post-training shift hold at frontier scale, or under multi-task RL mixtures?
- How should RL compute be counted when rollout search dominates for weak models and falls below half of RL compute for strong ones?
- How do the training-side shift and the inference-cost argument combine, since both favour smaller models on more tokens?

## Related pages

- [[LLM Training Pipeline]]
- [[Small Language Models]]
- [[Reinforcement Learning]]
- [[Test-Time Scaling]]
- [[Ziyang Jack Cai et al - How to Fit End-to-End Scaling Laws]]
- [[Dwarkesh Patel - Reiner Pope Flashcards]]
- [[ByteByteGo - Large Language Models vs Small Language Models]]
- [[Weight Space Labs - Introducing Theta]]
- [[Ai2 - Introducing Olmicro]]
