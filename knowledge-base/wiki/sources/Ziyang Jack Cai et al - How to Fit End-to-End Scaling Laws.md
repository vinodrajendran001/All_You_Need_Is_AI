---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-cai-roberts-malladi-end-to-end-scaling-laws
source_title: "How to Fit End-to-End Scaling Laws"
source_author: "Ziyang Jack Cai, Nicholas Roberts, Sadhika Malladi"
source_url: "https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/"
tags:
  - source/summary
  - scaling
  - llm-training
  - post-training
  - reinforcement-learning
source_ids:
  - src-2026-12-16-cai-roberts-malladi-end-to-end-scaling-laws
status: active
---

# How to Fit End-to-End Scaling Laws

## Summary

Compute-optimal model sizes are usually chosen from pretraining loss alone (Chinchilla-style IsoFLOP fits). This blog post asks what happens if the target is the model's accuracy *after* supervised fine-tuning and reinforcement learning. Fitting matched IsoFLOP curves at each stage on public Delphi/Marin checkpoints, the authors find that the end-to-end optimum is **2–3× smaller, trained on more tokens**, than pretraining predicts.

They test the forecast out of sample at 10²¹ FLOPs by pretraining new models. A 998M and a 1.6B model beat every seed of the pretraining-optimal 3.4B by **6–8 points of pass@1** after identical SFT and RL. An appendix argues that the usual RL budget is far too small: the optimal RL share is around **15–23%** of total compute.

## Key claims

### Method

- Starting points are Delphi/Marin checkpoints across seven pretraining budgets from 3×10¹⁸ to 3×10²⁰ FLOPs (C ≈ 6ND). Pretraining IsoFLOP fits reproduce standard Chinchilla scaling (exponent b ≈ 0.38).
- Each checkpoint gets unified SFT on Dolci-Instruct-SFT for **0.5%** of its pretraining tokens D, then verifiable code-and-math RL (DAPO/GRPO with the AdamH optimizer) for **1%** of D.
- The post-RL metric is −log E[p], the negative log of the mean solve probability, estimated from 32 rollouts on each of 512 problems. The authors note its limitation: raising an easy prompt from 0.5 to 1.0 counts as much as lifting four unsolved prompts to 0.125, though exploration depends on unsolved prompts.
- Stage exponents stay close, 0.35–0.40, so the shift is mostly a constant factor.

### The optimum shrinks at each stage

- Extrapolated to 10²¹ FLOPs, pretraining cross-entropy selects **~3.4B**, SFT loss **~1.7B** and post-RL −log E[p] **~1.1B**.
- Out-of-sample test: new 998M, 1.6B and 2.5B models pretrained at 10²¹ FLOPs with Delphi's recipe, then identical SFT and RL alongside multiple 3.4B seeds. None of these runs entered any fit.
  - SFT loss bottoms out at 1.6B, matching the ~1.7B forecast.
  - 998M and 1.6B beat every 3.4B seed by 6–8 points on pass@1 and also lead on pass@32, which the authors say rules out "a pure sharpening artifact". Even 2.5B trails 1.6B.
  - 998M and 1.6B tie within noise "around our ~1.1B–1.5B forecast".

### Search versus learning in RL

- RL compute splits into rollout **search** and gradient **learning**. Learning FLOPs are a fixed fraction of pretraining compute. Search takes roughly **90%** of RL compute on the weakest models, which fail almost every prompt, and falls **below half** at the largest scale as stronger bases solve prompts out of the box.

### Appendices

- **Tool Use replication (Appendix A):** SFT loss and capability follow power laws with b ≈ 0.35 and give the same **~2.7×** downward shift. After RL, pass@1 and pass@32 frontiers diverge (b ≈ 0.2 against 0.4–0.5). These RL runs used 0.5% of D, not the 1% of the main sweep.
- **RL share (Appendix B):** extending RL at matched total compute shows 1% of D is "strongly under-allocated". Dropping one pretraining rung while raising RL to 20% of pretraining compute matches the larger rung's accuracy at "roughly two-thirds the total FLOPs". Joint 2D fits put the optimum near **15–23%**. Even then the optimal model stays ~2× below pretraining optimality.
- Counting search FLOPs in total compute changes the exponent by less than 0.01. A Chinchilla Approach-3 surface forecasts the unseen 10²¹ post-RL −log E[p] with under 5% mean absolute percentage error.

## Why it matters

The vault already argues, from deployment economics, that models should be trained past Chinchilla-optimal token counts ([[Small Language Models]]; the Reiner Pope flashcards in [[LLM Training Pipeline]]). This source gives a separate, training-side reason: the stages after pretraining favour smaller models on more tokens, even before inference cost is counted. It also gives [[Reinforcement Learning]] a measured split between search and learning compute, and gives labs a concrete claim that RL budgets of 1% of D are far below optimal. It is the first source to propose a fitted method rather than a rule of thumb, and supports creating a [[Scaling Laws]] page.

## Tensions / open questions

- The scale is small: fits stop at 3×10²⁰ FLOPs and the test is one half-decade above, at 10²¹. Whether a 2–3× shift holds at frontier scale is untested.
- The 15–23% headline sits near the edge of the sweep, which stops at 20% of pretraining compute; one fitted model puts the optimum at 22–27%. The authors say tighter bounds need runs past 35%.
- SFT is fixed at 0.5% of D throughout; joint sizing of SFT, and multi-task RL mixtures, are left open.
- The point forecast is ~1.1B, but the text also gives "~1.1B–1.5B"; no sub-1B model was tested at 10²¹, so the left side of the U-curve is unmapped.
- The post cites the authors' own TailSFT as the next step for coverage-preserving SFT.

## Affected pages

- [[Scaling Laws]]
- [[LLM Training Pipeline]]
- [[Small Language Models]]
- [[Reinforcement Learning]]

## Raw capture

- [[knowledge-base/raw/sources/How to Fit End-to-End Scaling Laws]]

## Citations

- Canonical URL: <https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/>
- Blog post dated December 16, 2026 on Sadhika Malladi's site; captured December 18, 2026 (tracking parameter removed). The capture's author field is empty. The authors were recovered from the canonical page: Ziyang Jack Cai and Nicholas Roberts (equal contribution, Princeton) and Sadhika Malladi.

## Related pages

- [[Scaling Laws]]
- [[LLM Training Pipeline]]
- [[Small Language Models]]
- [[Reinforcement Learning]]
- [[Group Relative Policy Optimization]]
- [[Test-Time Scaling]]
- [[Dwarkesh Patel - Reiner Pope Flashcards]]
- [[Weight Space Labs - Introducing Theta]]
- [[Ai2 - Introducing Olmicro]]
