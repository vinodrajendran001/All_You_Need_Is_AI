---
title: "How to Fit End-to-End Scaling Laws"
source: "https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/?utm_source=tldrai"
author:
published: 2026-12-16
created: 2026-12-18
description: "How pretraining, supervised fine-tuning, and reinforcement learning together change the compute-optimal model size."
tags:
  - "clippings"
---
## 1\. Introduction: Can Scaling Laws Predict End-to-End Training?

Frontier LLMs are typically trained in separate stages. A pretraining team fits a [Chinchilla](https://arxiv.org/abs/2203.15556) scaling law on validation cross-entropy to pick a compute-optimal base model; post-training teams then take that frozen checkpoint through supervised fine-tuning (SFT) and reinforcement learning with verifiable rewards (RLVR), where the model learns from sparse pass/fail feedback on its own rollouts. Because these stages are optimized independently, a model sized for next-token prediction need not remain optimal once SFT and RL are added.

As RL post-training claims a growing share of total compute—approaching or exceeding pretraining in recent frontier runs—choosing the wrong base model size wastes a substantial fraction of the training budget. The natural solution is to fit scaling laws directly to the full pipeline, but RL is widely assumed to break small-scale predictability: binary rewards are sparse, small models often fail to solve verifiable problems at all, and post-training gains are often treated as emergent.

In this post, we show that pretraining, SFT, and verifiable RL on code and math obey the same IsoFLOP scaling laws as pretraining alone—and we test our small-scale forecasts out of sample by pretraining new models from scratch at 10<sup>21</sup> FLOPs. Our main result:

**End-to-end scaling favors models 2–3× smaller (on more tokens) than pretraining scaling laws predict—beating the pretraining-optimal 3.4B baseline by 6–8 points on pass@1 at 10<sup>21</sup> FLOPs.**

Three further results follow from our sweeps:

- **Post-training preserves the Chinchilla power-law form and exponent.** Even after SFT and sparse on-policy RL, fixed-compute runs trace U-shaped IsoFLOP curves whose optima follow the same power-law slope *N*<sup>∗</sup>(*C*) ∝ *C*<sup>b</sup> as pretraining.
- **Unlike supervised learning, RL splits compute into rollout search and gradient updates.** Gradient-update FLOPs scale proportionally with pretraining compute, whereas rollout search consumes ~90% of RL compute on weak models and falls below learning compute once stronger base models solve prompts reliably.
- **Standard small-budget RL is under-allocated ([Appendix B](#appendix-b)).** Extending RL well past 1% of *D* at matched total compute lets us trade pretraining compute against RL directly; joint 2D fits place the optimal RL share around **15–23% of total compute**.

A second-domain replication on verifiable Tool Use confirming the same 2–3× model-size shift appears in [Appendix A](#appendix-a).

## 2\. Setup: Baseline and Measuring Sparse RL

We start from the public [Delphi](https://www.openathena.ai/blog/delphi/) / [Marin](https://github.com/marin-community/marin) checkpoints spanning seven pretraining compute budgets from 3×10<sup>18</sup> to 3×10<sup>20</sup> FLOPs (*C* ≈ 6 *ND*, where *N* is parameters and *D* is training tokens). Fitting IsoFLOP parabolas to pretraining cross-entropy reproduces standard Chinchilla scaling (*b* ≈ 0.38) and extrapolates accurately to Delphi's 3.4B model at 10<sup>21</sup> FLOPs (Figure 1a, e). We then pass every checkpoint at every compute budget through identical SFT and verifiable RL stages.

Turning those post-RL checkpoints into scaling laws across two orders of magnitude in compute requires the right evaluation metric. During pretraining, every position has a single ground-truth token and softmax keeps probabilities strictly positive, so cross-entropy E\[−log *p* (*x*)\] is smooth and finite. In verifiable math and coding tasks, many distinct solutions pass the same checker. The natural quantity is instead the model's **coverage** of the solution set—the total probability mass *p* (*x*) that policy *π* places on valid completions for prompt *x*, which is the inverse of the *π*<sup>∗</sup>/ *π* coverage ratio studied in RL theory.

Aggregating *p* (*x*) across a validation set is tricky because two standard summaries break down across wide compute ladders:

- **Raw pass@1 E\[p\] saturates at both ends.** Because E\[*p*\] is bounded in \[0, 1\], early gains near zero barely register while mid-range gains look large, distorting power-law scaling into an S-curve.
- **Per-problem log-loss E\[−log p(x)\] blows up on unsolved prompts.** Whenever a model gets 0/32 rollouts right on a prompt, −log *p̂* (*x*) is infinite; adding a smoothing floor imposes an arbitrary ceiling and flattens smaller compute curves.

We therefore use **−log E\[p\]**—the negative log expected single-sample pass@1 over the validation set—as our primary metric, estimated from 32 rollouts per prompt at temperature 1.0 on 512 held-out code and math problems. Averaging pass probabilities before taking the log keeps the metric finite with no smoothing hyperparameters, stays strictly monotonic in the RL reward E\[*p*\], and yields smooth IsoFLOP parabolas at every compute scale.

One limitation remains: because E\[*p*\] averages linearly across prompts, raising an already-easy prompt from 0.5 to 1.0 improves −log E\[*p*\] as much as lifting four unsolved prompts from 0.0 to 0.125, even though RL exploration and multi-sample inference depend on pushing unsolved prompts above ~1/ *k* (the regime targeted by [TailSFT](https://arxiv.org/abs/2608.25756), Malladi et al., 2026). Below, we use −log E\[*p*\] as our primary scaling metric and track **−log E\[pass@k\]** across *k* = 1, 4, and 32 alongside it to verify that post-RL gains reflect genuine capability rather than pure policy sharpening.

## 3\. End-to-End Scaling Laws and 1021-FLOP Validation

Starting from every checkpoint across the seven pretraining compute rungs, we run unified SFT on [Dolci-Instruct-SFT](https://huggingface.co/datasets/allenai/Dolci-Instruct-SFT) for 0.5% of each model's pretraining tokens *D*, followed by verifiable code-and-math RL with [DAPO](https://arxiv.org/abs/2503.14476) / [GRPO](https://arxiv.org/abs/2402.03300) and [AdamH](https://arxiv.org/abs/2606.16899) for 1% of *D* in trained tokens (details in [Appendix C](#appendix-c)). Figure 1 summarizes the resulting IsoFLOP curves across all three stages, showing two main patterns: the scaling exponent stays nearly unchanged, while the optimal model size drops by 2–3×.

[![IsoFLOP curves and optimal model sizes across pretraining, SFT, and RL.](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-1.png)](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-1.png)

*Figure 1: Matched pretraining, SFT, and RL IsoFLOP curves across seven compute budgets, stage-by-stage optimal model size frontiers, and 10<sup>21</sup>\-FLOP test runs. Joint IsoFLOP fits achieve high R<sup>2</sup> at every stage (see panel insets). At 10<sup>21</sup> FLOPs, dark squares (■) mark the pretraining-optimal Delphi 3.4B baseline while orange circles and filled stars (★) mark our new models and optimal post-training sizes.*

### 3.1 Post-training preserves the power-law form and exponent

Even after SFT and on-policy RL over sparse binary rewards, fixed-compute runs trace U-shaped IsoFLOP parabolas whose minima follow a straight power law at every stage (Figure 1e). Across pretraining cross-entropy, SFT validation loss, post-SFT capability, and post-RL capability, the scaling exponent remains in a narrow band near *b* ≈ 0.35–0.40, and multi-sample pass@4 and pass@32 follow the same slope. Fitting each compute budget independently rather than assuming a power law upfront yields minima that still align on log-log axes ([Appendix C](#appendix-c)).

### 3.2 Compute-optimal model size drops by 2–3×

While the slope barely moves, the frontier shifts sharply downward. At fixed compute, post-training favors smaller models trained on more pretraining tokens: moving from pretraining cross-entropy to SFT cuts optimal model size roughly in half, and adding 1% RL pushes it to about **3× smaller** than the pretraining optimum at our largest fitted compute budget, even as RL gains grow with scale (Figure 1e–f).

Figure 1 indexes each curve by pretraining compute *C*<sub>pre</sub> so model-size scaling stays separate from the extra compute spent generating RL rollouts. Refitting on true constant total compute *C*<sub>tot</sub> = *C*<sub>pre</sub> + *C*<sub>SFT</sub> + *C*<sub>train</sub> + *C*<sub>search</sub> shifts the exponent by less than 0.01 and nudges *N*<sup>∗</sup> slightly smaller ([Appendix C](#appendix-c)); we examine rollout compute directly in [Section 4](#learning-vs-search).

### 3.3 Testing the forecast at 1021 FLOPs

Extrapolating these small-scale frontiers half an order of magnitude upward to 10<sup>21</sup> FLOPs yields very different size prescriptions: pretraining cross-entropy selects ~3.4B, SFT loss selects ~1.7B, and post-RL −log E\[*p*\] selects ~1.1B.

To test that forecast out of sample, we pretrained three new models (998M, 1.6B, and 2.5B parameters) from scratch at 10<sup>21</sup> FLOPs using Delphi's exact recipe, then ran identical SFT and RL on all four sizes alongside multiple seeds of Delphi's 3.4B model. None of these 10<sup>21</sup> runs entered any fit.

[![Held-out tests comparing four model sizes with the scaling forecasts.](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-2.png)](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-2.png)

*Figure 2: Held-out validation at 10<sup>21</sup> FLOPs across four model sizes (■ = pretraining-optimal 3.4B Delphi baseline; ★ = optimal model at each stage). (a) SFT validation loss IsoFLOP curve. (b) Post-RL −log E\[p\] IsoFLOP curve against the ladder-extrapolated forecast. (c) Post-RL pass@1 and pass@32 accuracy (mean bars with individual RL seeds).*

The held-out 10<sup>21</sup> runs confirm the forecast:

- **SFT matches its forecast before RL starts.** SFT validation loss and post-SFT capability both bottom out at 1.6B (Figure 2a), matching the ~1.7B SFT forecast while 3.4B lags behind.
- **The pretraining-optimal 3.4B model is too large after RL.** Both 998M and 1.6B beat every 3.4B seed by **6–8 percentage points** on pass@1 and also lead on pass@32 (Figure 2c), ruling out a pure sharpening artifact. Even 2.5B trails 1.6B.
- **998M and 1.6B sit near the optimum.** Across repeated seeds, 998M and 1.6B tie within noise around our ~1.1B–1.5B forecast (Figure 2b); testing a sub-1B model at 10<sup>21</sup> FLOPs would map the left branch of the U-curve.

## 4\. Learning vs. Search: Separating Rollouts from Gradient Updates

[Section 3](#scaling-laws) fixed RL updates at 1% of pretraining tokens, yet the actual FLOPs required to run RL varied substantially with base-model scale. In supervised learning, that cannot happen: every batch arrives with ground-truth tokens, so acquiring supervision and learning from it stay in a fixed ratio regardless of model quality.

In reinforcement learning, by contrast, the compute needed to find useful gradient signal depends directly on the model's current competence. Even in basic policy gradient (REINFORCE), an update can draw any number of rollouts; on a prompt with pass probability *p*, finding a valid solution takes roughly 1/ *p* rollouts in expectation.

Under dynamic group filtering (DAPO), groups where all rollouts fail or all succeed have zero reward variance and are discarded and resampled until enough mixed-reward groups fill a batch. Under unfiltered GRPO, rollout count stays fixed per step, but the same asymmetry appears on the learning side: zero-variance groups contribute zero gradient, shrinking the effective batch size and slowing weaker models down.

We track RL compute analytically by splitting it into two components:

- **Search (acquiring supervision):** Generating rollout trajectories until enough mixed-reward prompt groups are collected for an update.
- **Learning (absorbing supervision):** Computing log-probabilities and running gradient updates on the kept trajectories.
[![As pretraining compute grows, search falls from about 90% to under half of RL compute.](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-3.png)](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-3.png)

*Figure 3: Search vs. Learning compute across pretraining scale on Code+Math. Left: search share of total RL compute drops steadily with base scale from ~90% down below 50%. Right: learning FLOPs scale linearly with pretraining compute while search FLOPs start an order of magnitude higher and fall below learning FLOPs at large scale.*

Figure 3 tracks both components across our Code+Math sweep. Learning compute stays a fixed fraction of pretraining compute across every scale, while search compute falls steeply as stronger base models solve more prompts out of the box. On the smallest models, weak SFT checkpoints fail on nearly every prompt, so **search consumes roughly 90% of total RL compute**; at large scale, search drops below half of RL compute. Within each compute budget, oversized, data-starved models also pay higher search overhead, compounding the 2–3× model-size shift from [Section 3](#scaling-laws).

In easier regimes where SFT already solves most prompts (such as Tool Use, [Appendix A](#appendix-a)), search overhead can also rebound at high accuracy as RL sharpening turns easy prompts into all-pass groups. Across regimes, base-model quality governs RL's search efficiency, while the learning side follows standard Chinchilla scaling once useful trajectories are found.

## 5\. Discussion and Future Work

Across pretraining, SFT, and verifiable RL, downstream capability follows IsoFLOP scaling laws whose small-scale fits accurately extrapolate to 10<sup>21</sup> FLOPs. Sizing a base model for pretraining cross-entropy alone is suboptimal once post-training is included, costing 6–8 percentage points of pass@1 at 10<sup>21</sup> FLOPs. **Pretraining and post-training need to be sized jointly.**

Several open questions remain for future work:

- **Task and mixture dependence.** Our 2–3× shift holds on both Code+Math and verifiable Tool Use ([Appendix A](#appendix-a)). How much that shift moves under multi-task RL batches mixing diverse capabilities remains open.
- **Jointly sizing SFT.** All runs here fix SFT at 0.5% of pretraining tokens *D*. Optimizing pretraining, SFT, and RL budgets together—including coverage-preserving objectives such as [TailSFT](https://arxiv.org/abs/2608.25756)—is a natural next step.
- **Pinning down the optimal RL share.** Our extended-RL fits on Code+Math ([Appendix B](#appendix-b)) point to an optimal RL share around **15–23% of total compute**, well above standard 1%-of- *D* runs. Because rollout search costs vary strongly with model size during long RL, future extended sweeps should allocate RL budgets directly in **FLOPs** rather than token percentages so every curve lies on constant total compute and extends past 35% RL compute to resolve the upper tail.
- **Multi-sample coverage vs. pass@1.** As shown in [Appendix A](#appendix-a), once SFT already covers most valid Tool Use trajectories, RL sharpening splits the scaling exponent between pass@1 and pass@32. Post-training scaling studies therefore need to track multi-sample coverage alongside single-sample accuracy.

## Appendix

### A. Second-Domain Replication: Verifiable Tool Use

To verify that the 2–3× downward shift is not specific to math and coding, we ran the same SFT-and-RL pipeline on verifiable **Tool Use** (dataset construction in [Appendix C](#appendix-c)). Because SFT teaches tool-calling syntax directly, there is no cold-start bottleneck, and larger models achieve strong format compliance and high multi-sample accuracy immediately after SFT. At 0.5% of *D*, total RL compute stays under 1% of pretraining compute across model sizes, so constant-token and constant-total-compute curves agree closely.

[![Tool Use scaling curves and optimal sizes for pass@1 and pass@32.](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-a1.png)](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-a1.png)

*Figure A1: Second-domain replication on verifiable Tool Use. (a) Matched IsoFLOP curves in −log E\[p\] at 0.5% RL across seven compute budgets. (b) Optimal size frontier N<sup>∗</sup>(C) comparing pretraining, after-SFT −log E\[p\], and 0.5%-RL pass@1 vs. pass@32.*

Before RL, Tool Use closely mirrors Code+Math: SFT loss and post-SFT capability follow power laws with *b* ≈ 0.35 across *k* and reproduce the same **~2.7×** downward shift in optimal model size relative to pretraining (Figure A1b).

During RL, however, Tool Use highlights the [Section 2](#setup) coverage trade-off directly. Because larger models already cover most solvable prompts after SFT, GRPO boosts pass@1 largely by sharpening solutions the model already knew while pass@32 dips slightly. That sharpening splits the scaling frontier across *k* (Figure A1b): single-sample pass@1 flattens toward *b* ≈ 0.2 (favoring even smaller models), whereas multi-sample pass@32 steepens toward *b* ≈ 0.4–0.5 (favoring larger models).

### B. Extending RL: Allocating Compute Between Pretraining and RL

Our main sweep fixes RL at 1% of pretraining tokens *D* (only a few percent of total compute). Given a fixed total budget *C*<sub>tot</sub> = *C*<sub>pre</sub> + *C*<sub>RL</sub>, where *C*<sub>RL</sub> = *C*<sub>search</sub> + *C*<sub>learn</sub> includes both rollout search and gradient updates, how much should go to RL instead of pretraining?

To study this trade-off directly, we extended Code+Math RL across our four largest fitted compute budgets (up to ~8–10% of *D*) using asynchronous GRPO with truncated importance sampling. Because rollout search varies strongly with model size during long RL, counting budgets in tokens mixes different total compute along the same curve. We therefore interpolate every run's learning curve to exact constant-RL-compute slices *C*<sub>RL</sub> = *f* · *C*<sub>pre</sub>—reaching **up to 20% of pretraining compute** across sizes—so every IsoFLOP curve has fixed total compute *C*<sub>tot</sub> = (1 + *f*) *C*<sub>pre</sub>.

[![Extended RL curves and the trade-off between pretraining and RL compute.](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-a2.png)](https://sadhikamalladi.github.io/blog/2026/12/16/end-to-end-scaling/images/figure-a2.png)

*Figure A2: Extended Code+Math RL scaling and joint compute allocation at constant total compute. Top: IsoFLOP U-shapes in −log E\[p\] at constant RL compute C<sub>RL</sub> = 4%, 8%, and 20% of C<sub>pre</sub>. Bottom left: optimal model size N<sup>∗</sup>(C<sub>tot</sub>) shifts upward as RL grows while remaining ~2× below pretraining optimality. Bottom right: trading C<sub>pre</sub> against constant-C<sub>RL</sub> slices points to a ~15–23% optimal RL compute share.*

Figure A2 shows three main results:

- **IsoFLOP U-shapes hold and optimal model size shifts partway back up.** U-shaped curves persist under exact constant-total-compute slicing (Figure A2a–c) while pass@32 keeps rising alongside pass@1. Larger models benefit more from sustained RL, pulling *N*<sup>∗</sup> upward as the RL share grows—yet even at 20% of *C*<sub>pre</sub>, optimal model size stays roughly half of the pretraining optimum (Figure A2d).
- **1% of *D* is strongly under-allocated to RL.** Shifting compute from pretraining into RL reaches the same accuracy using roughly **a third less total compute** (Figure A2e): dropping one pretraining compute rung while raising RL to 20% of *C*<sub>pre</sub> matches the larger rung's 4%-RL accuracy at roughly two-thirds the total FLOPs.
- **Joint 2D fits point to a ~15–23% optimal RL share.** Fitting additive and saturating multiplicative 2D surfaces over (*C*<sub>pre</sub>, *C*<sub>RL</sub>) across constant-RL-compute slices yields a nearly scale-invariant **15–23%** optimum (Figure A2e). Because the minimum sits near the upper edge of our upper-rung sweep (which reaches 20% of *C*<sub>pre</sub>), tighter bounds require extending those rungs past 35% total RL compute to map the upward bend past the optimum.

### C. Experimental Setup and Scaling-Law Methodology

#### Training Hyperparameters

All runs use the Qwen3-architecture Delphi/Marin checkpoints (3×10<sup>18</sup> to 3×10<sup>20</sup> FLOPs for fitting; 10<sup>21</sup> FLOPs held out) with the Llama-3 tokenizer (4,096-token context) and the Delphi v0 chat template.

- **Unified SFT (Code+Math and Tool Use):** Token budget equal to 0.5% of pretraining tokens *D* (~64k tokens per step), assistant-only cross-entropy loss, Complete(d)-AdamH optimizer (lr multiplier 0.1), warmup-stable-decay schedule, per-group gradient clipping at 0.1, and z-loss weight 10<sup>−7</sup>. For Tool Use, Dolci-Instruct-SFT is re-tokenized with ~176k tool-use conversations included, holding out 25k disjoint conversations for RL (~18.5k train prompts and 512 held-out validation prompts covering single-call, parallel-call, and multi-turn histories, verified by exact multiset JSON matching).
- **Main verifiable RL (1% of *D*, Code+Math & Tool Use):** DAPO/GRPO with no KL penalty, per-group reward standard-deviation normalization, asymmetric clipping (0.2 / 0.28), token-mean loss aggregation, and dynamic zero-variance group filtering. Each update uses 32 prompts × 16 rollouts (temperature 1.0, top-p 1.0, max prompt 1,024 tokens, max response 1,536 tokens) in verl + vLLM, with Complete(d)-AdamH (lr multiplier 0.004, 10% linear warmup followed by constant learning rate).
- **Validation evaluation:** 512 held-out problems per domain × *K* = 32 rollouts (temperature 1.0, top-p 1.0, max response 1,536 tokens).
- **Extended Code+Math RL ([Appendix B](#appendix-b)):** Same DAPO/GRPO and AdamH recipe with asynchronous rollout generation, truncated importance sampling, and a 10% replay buffer of recently solved prompts.

#### Scaling-Law Fitting Methodology

**Pretraining and SFT validation loss:** Following [Chinchilla Approach 2](https://arxiv.org/abs/2203.15556) (Hoffmann et al., 2022), we fit independent quadratics in (log<sub>10</sub> *N*, log loss) to each fixed-compute IsoFLOP curve and fit a weighted power law across the minima:

log<sub>10</sub> *N*<sup>∗</sup>(*C*) = *a* + *b* · log<sub>10</sub> *C*

**Post-SFT and post-RL optimal size (−log E\[*p*\] and −log E\[pass@ *k*\]):** We use a joint IsoFLOP extension of [Chinchilla Approach 2](https://arxiv.org/abs/2203.15556) with per-budget floors *y*<sub>0,</sub>*<sub>r</sub>*, per-budget curvatures *k<sub>r</sub>*, and vertices constrained to a power-law frontier:

log(−log E\[*p*\]) = *y*<sub>0,</sub>*<sub>r</sub>* + *k<sub>r</sub>* · (log<sub>10</sub> *N* − log<sub>10</sub> *N*<sup>∗</sup>(*C<sub>r</sub>*))<sup>2</sup>

log<sub>10</sub> *N*<sup>∗</sup>(*C*) = *x*<sub>0</sub> + *b* · (log<sub>10</sub> *C* − 20)

Cross-checking against unconstrained per-budget quadratics finds no significant curvature in log<sub>10</sub> *N*<sup>∗</sup> vs. log<sub>10</sub> *C* (AICc favors a straight line at every stage). Uncertainty combines paired bootstrapping over the 512 validation problems with empirical variance across repeated RL seeds.

**Total-compute robustness check:** Refitting the 1%-of- *D* Code+Math sweep on true constant total compute *C*<sub>tot</sub> = *C*<sub>pre</sub> + *C*<sub>SFT</sub> + *C*<sub>train</sub> + *C*<sub>search</sub> (counted analytically in non-embedding model FLOPs, matching Delphi's pretraining convention) changes the scaling exponent by less than 0.01 and nudges *N*<sup>∗</sup> slightly smaller (by a few percent at the smallest rung, vanishing below 1% at large scale). At 10<sup>21</sup> FLOPs, total compute agrees within 0.1% across all runs.

**2D level extrapolation (10<sup>21</sup> FLOPs):** To forecast performance levels on unseen 10<sup>21</sup>\-FLOP runs, we fit the 5-parameter [Chinchilla Approach 3](https://arxiv.org/abs/2203.15556) surface in log space under Huber loss (δ = 10<sup>−3</sup>) with multi-start L-BFGS optimization following [Besiroglu et al. (2024)](https://arxiv.org/abs/2404.10102) (<5% mean absolute percentage error on unseen 10<sup>21</sup> post-RL −log E\[*p*\]), and cross-check in our paper against coupled [Skaling](https://arxiv.org/abs/2608.07222) surfaces (Videau et al., 2026):

*L* (*N*, *D*) = *E* + *A* · *N*<sup>−α</sup> + *B* · *D*<sup>−β</sup>

**2D pretraining vs. RL compute allocation ([Appendix B](#appendix-b)):** Across the extended Code+Math sweep (four pretraining compute rungs, five model sizes per rung), we track cumulative analytic RL compute *C*<sub>RL</sub> = *C*<sub>search</sub> + *C*<sub>learn</sub> (excluding validation rollouts), linearly interpolate each run's post-RL −log E\[*p*\] onto a dense grid of constant RL-to-pretraining shares *f* = *C*<sub>RL</sub> / *C*<sub>pre</sub> (2% to 42%, with no extrapolation beyond evaluated coverage), and optimize out model size on every (*C*<sub>pre</sub>, *f*) slice with at least three model sizes via *y*<sup>∗</sup> = min *<sub>N</sub>* (−log E\[*p*\]). Raw pretrained checkpoints are never evaluated on −log E\[*p*\].

Normalizing compute by 10<sup>20</sup> FLOPs, we fit two candidate 2D surfaces via nonlinear least squares on log-residuals log *f* (*C*<sub>pre</sub>, *C*<sub>RL</sub>) − log *y*<sup>∗</sup>: an additive [Chinchilla-style](https://arxiv.org/abs/2203.15556) surface (M1, 4 parameters) and a saturating multiplicative surface (M2, 6 parameters, dashed curve in Figure A2e):

M1 (additive): *f* (*C*<sub>pre</sub>, *C*<sub>RL</sub>) = *A* · *C*<sub>pre</sub><sup>−</sup>*<sup>a</sup>* + *B* · *C*<sub>RL</sub><sup>−</sup>*<sup>b</sup>*

M2 (saturating): *f* (*C*<sub>pre</sub>, *C*<sub>RL</sub>) = *A* · *C*<sub>pre</sub><sup>−</sup>*<sup>a</sup>* · \[ *r*<sub>∞</sub> + (1 − *r*<sub>∞</sub>) · (1 + *C*<sub>RL</sub> / (*c*<sub>0</sub> · *C*<sub>pre</sub>*<sup>g</sup>*))<sup>−</sup>*<sup>d</sup>* \]

For any fixed total compute budget *C*<sub>tot</sub>, setting *C*<sub>pre</sub> = (1 − *s*) *C*<sub>tot</sub> and *C*<sub>RL</sub> = *s* *C*<sub>tot</sub> and minimizing over the RL share *s* equalizes marginal returns ∂ *f* / ∂ *C*<sub>pre</sub> = ∂ *f* / ∂ *C*<sub>RL</sub>:

*s*<sup>∗</sup>(*C*<sub>tot</sub>) = argmin *<sub>s</sub>*<sub>∈(0,1)</sub> *f* ((1 − *s*) *C*<sub>tot</sub>, *s* *C*<sub>tot</sub>)

Across the upper compute range, M2 places the optimum near 15–18% and M1 near 22–27%, giving the ~15–23% range in Figure A2e; the spread reflects that upper rungs stop at 20% of *C*<sub>pre</sub> before bending sharply upward.

## References

- **Chinchilla:** Hoffmann, J., Borgeaud, S., Mensch, A., et al. (2022). [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556). *NeurIPS 2022*.
- **Kaplan et al.:** Kaplan, J., McCandlish, S., Henighan, T., et al. (2020). [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361). *arXiv:2001.08361*.
- **Delphi / Marin:** Held, W., & Marin Community (2026). [Scaling Laws That Extrapolate 300× past the Fit](https://www.openathena.ai/blog/delphi/) (Delphi scaling suite; [marin-community/marin](https://github.com/marin-community/marin) framework; [Hugging Face checkpoints](https://huggingface.co/marin-community)).
- **Dolci-Instruct-SFT (Olmo 3):** Team Olmo (2025). [Olmo 3](https://arxiv.org/abs/2512.13961). *arXiv:2512.13961*; dataset [allenai/Dolci-Instruct-SFT](https://huggingface.co/datasets/allenai/Dolci-Instruct-SFT).
- **TailSFT:** Malladi, S., Jelassi, S., Foster, D. J., Ash, J. T., & Krishnamurthy, A. (2026). [TailSFT: Filtered Fine-Tuning Improves Post-Training Performance](https://arxiv.org/abs/2608.25756). *arXiv:2608.25756*.
- **GRPO:** Shao, Z., Wang, P., Zhu, Q., et al. (2024). [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300). *arXiv:2402.03300*.
- **DAPO:** Yu, Q., Zhang, Z., Zhu, R., et al. (2025). [DAPO: An Open-Source LLM Reinforcement Learning System at Scale](https://arxiv.org/abs/2503.14476). *arXiv:2503.14476*.
- **AdamH (Hyperball):** Wen, K., Dang, X., Lyu, K., Ma, T., & Liang, P. (2026). [Fantastic Pretraining Optimizers and Where to Find Them II: Hyperball Optimization](https://arxiv.org/abs/2606.16899). *arXiv:2606.16899*.
- **Besiroglu et al.:** Besiroglu, T., Erdil, E., Barnett, M., & You, J. (2024). [Chinchilla Scaling: A Replication Attempt](https://arxiv.org/abs/2404.10102). *arXiv:2404.10102*.
- **Skaling:** Videau, M., Youbi-Idrissi, B., Lopez-Paz, D., & Ahuja, K. (2026). [Skaling: Chinchilla's Exponents Meet Kaplan's Coupling](https://arxiv.org/abs/2608.07222). *arXiv:2608.07222*.