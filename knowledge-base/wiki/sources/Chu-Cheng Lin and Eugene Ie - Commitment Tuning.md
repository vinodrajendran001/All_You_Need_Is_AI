---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-04-lin-ie-commitment-tuning
source_title: "Commitment tuning: Training reasoning models without annotated rationales"
source_author: "Chu-Cheng Lin and Eugene Ie"
source_url: "https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/"
tags:
  - source/summary
  - post-training
  - reinforcement-learning
  - reasoning
source_ids:
  - src-2026-12-04-lin-ie-commitment-tuning
status: active
---

# Commitment Tuning: Training Reasoning Models Without Annotated Rationales

## Summary

A Google Research blog post by Chu-Cheng Lin and Eugene Ie introduces **commitment tuning**, a
family of post-training losses (written *J*<sub>Q</sub>) built on the Tsallis q-logarithm. One
scalar, the **commitment** *q* between 0 and 1, slides the objective from reinforcement learning
from verifiable rewards (RLVR, at *q* = 0) to the log-likelihood of the correct answer with the
reasoning trace treated as a hidden variable (at *q* = 1), which is the objective that supervised
fine-tuning (SFT) on annotated rationales lower-bounds. The authors use this single axis to explain
why the usual recipe runs SFT before RL. They then propose **GARL** (Gradient-Amplified RL), which
trains a reasoning model in one stage from question-answer pairs alone, with no annotated
rationales and no task prompt. The experiments are text question answering (FinQA, HotPotQA,
MuSiQue) on Qwen 3 0.6B, Qwen 3 8B and Gemma 4 E4B. All results are first-party, and many are single
runs. The underlying paper is arXiv 2604.25907.

## Key claims

### One axis, one gradient direction, a per-example amplifier

The post says every point on the *q* axis "shares the same gradient direction". What *q* changes is
a per-example scaling factor: the model's current success probability on that example raised to
the power **−*q***. Examples the model currently finds unlikely get the largest pull. A global
learning rate cannot do this, because it scales every example's step together. On a log-log plot
of gradient relative to REINFORCE (*q* = 0) against success probability, each loss is a straight
line of slope −*q*, "a weighting preserved under adaptive optimizers like Adam".

The worked numbers: at cold start, unprompted Qwen 3 0.6B has an initial success probability of
**≤ 10⁻⁸** across benchmark questions. At **10⁻⁹**, *q* = 0.75 amplifies the gradient
"~**5.6 million**-fold" and *q* = 1 "by one **billion**-fold" relative to RL.

The authors call commitment "the training-time counterpart of inference temperature": temperature
sets how sharply the model commits to its own distribution at sampling time, and commitment sets
how strongly each update is pulled toward supervision the model does not yet produce, including
supervision that contradicts it.

### Why SFT comes before RL

The two ends differ in how long they take to escape **cold start**, the regime in which the model
almost never answers correctly:

- **High commitment** escapes fast. Escape time "grows only logarithmically" as initial success
  probability falls toward zero, but the loss fits the training signal exactly, errors included.
- **Low commitment** is noise-robust because its bounded loss filters corrupted supervision, but
  its escape time "grows at least as the inverse of the initial success probability".

So SFT (high *q*) lifts the model off the ground, and RLVR (low *q*) is useful second, once its
noise robustness has something to work on. Run in reverse, the model "barely escapes cold start at
*q* = 0, and then becomes exposed to noise memorization at *q* = 1". The authors derive this
ordering from the escape/noise asymmetry, which their phase-transition and noise experiments support
("The empirical observations align with our theoretical predictions"); the post reports no experiment
comparing the two stage orders, and the escape-time bounds themselves are in the paper, not the post.

### GARL: one intermediate setting instead of two stages

GARL samples reasoning traces from the model and multiplies the RL gradient on them by the
per-example factor. At *q* = 1 this "amounts to SFT on the model's own sampled traces, each weighted
by how likely it is to lead to the correct answer"; at *q* = 0 it reduces to the VeriFree
algorithm. The claim is that one intermediate *q* keeps enough amplification to escape cold start
while staying noise-robust, so no annotated rationales are needed.

### A predicted, sharp cold-start threshold

Trained cold (question-answer pairs only, no prompts, no rationales), plain RLVR with GRPO
"never gets off the ground on any of our three models", scoring **zero** on all three benchmarks.
GARL shows a threshold in *q* rather than a gradual falloff:

| Model | GARL escapes cold start at |
| --- | --- |
| Qwen 3 0.6B | *q* = 0.75 and above on all three benchmarks; *q* ≤ 0.5 stays at zero |
| Qwen 3 8B | threshold rises to *q* = 0.85 |
| Gemma 4 E4B | *q* = 0.5 on FinQA and HotPotQA; *q* = 0.75 on MuSiQue |

The authors' explanation is that escape time grows rapidly as commitment shrinks, so a fixed
training budget implies a critical *q*. Qwen 3 0.6B results "average up to three seeds; the rest are
single runs".

### Predicted noise robustness, the mirror image

For 20% of FinQA training examples, the answer was replaced with another training question's
answer. Qwen 3 0.6B was trained from cold start at *q* = 1 and *q* = 0.75:

- At *q* = 1, pass@1 fell **29%** relative (**21.9 → 15.6**), pass@16 by **12%**, and majority
  vote @16 by **19%**.
- At *q* = 0.75, the same corruption cost "at most **3%** relative on any metric".

Error bars are ±1 s.d. over 3 seeds for some bars; "all other bars are single runs". The authors'
reading: *q* = 1 escapes but fits noise, *q* ≤ 0.5 cannot escape at this scale, and *q* = 0.75 gets
both.

### Cold-start GARL against prompted, reward-shaped GRPO

With *q* chosen on validation data, GARL scored higher than GRPO trained **with** task prompts and a
reshaped reward on majority vote @16 and pass@16 "for every model and benchmark we tried",
"although GRPO trains directly on the reward we evaluate with". The
majority-vote lead was **+1.5 to +2.0** points on Qwen 3 0.6B, **+3.7 to +6.9** on Qwen 3 8B and
**+2.8 to +29.7** on Gemma 4 E4B; the pass@16 lead was **+3.6 to +43.6**.

## Why it matters

The vault has two accounts of why outcome-reward RL stalls. [[Group Relative Policy Optimization]]
records that GRPO, past a horizon, "does not train slowly — it does not start", and
[[Reinforcement Learning]] records [[Alex Wang - What Objective Is Reasoning Solving]]'s identity
that a REINFORCE step is fine-tuning on the model's own successful samples scaled by the current
success rate. Commitment tuning is a dial on exactly that scaling. *Vault reading:* multiplying by
success probability to the power −1 cancels the success-rate factor in Wang's identity, which is
consistent with the post's statement that *q* = 1 is SFT on the model's own sampled traces. It also
gives [[LLM Training Pipeline]] a mechanism for the SFT-then-RL order rather than only a convention,
and a route for domains where rationales cannot be written down, such as robot waypoints, app
clicks or reaction mechanisms, though the experiments here are text-only.

## Tensions / open questions

- **Only text QA was tested.** The motivation is robotics, cross-modal control and science, where
  traces are hard to annotate; no experiment covers those.
- **Single runs and few seeds.** Phase-transition results outside Qwen 3 0.6B are single runs, the
  0.6B results average only "up to three seeds", and the noise test (0.6B only) includes single-run
  bars, so the exact thresholds (0.75, 0.85, 0.5) carry unknown variance.
- **The best *q* is model- and task-specific** and was chosen on validation data. Choosing *q* is a
  new hyperparameter search; the post does not say how it would be set without a validation split.
- **Metrics reported for the GRPO comparison.** The lead over prompted GRPO is reported on
  majority vote @16 and pass@16 only; pass@1 differences for that comparison are not given in the
  post.
- **Noise robustness was tested only at 20% swapped labels**, on one dataset and one model, and only
  for *q* = 1 and *q* = 0.75. Whether *q* = 0.75 stays robust at higher noise rates or on the 8B model
  is not shown.
- **GRPO is not plain REINFORCE.** The *q* = 0 end is described as RLVR/REINFORCE, while the
  baseline is GRPO with group normalization; the post does not separate how much of the gap comes
  from the amplifier versus other differences between GARL and GRPO.
- **The theory is summarized, not shown.** The logarithmic and inverse escape-time bounds are
  asserted in the post with no derivation; check the paper before citing them as proved.

## Affected pages

- [[Reinforcement Learning]]
- [[LLM Training Pipeline]]
- [[Group Relative Policy Optimization]]

## Raw capture

- [[knowledge-base/raw/sources/Commitment tuning Training reasoning models without annotated rationales]]

## Citations

- Canonical URL: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>
  (a `utm_source=tldrai` tracking parameter was removed).
- Published on the Google Research blog on **2026-12-04**; captured 2026-12-08.
- The capture's author field is a garbled byline split into separate entries: "Chu-Cheng Lin",
  "Software Engineer", "and Eugene Ie", "Senior Engineering Director", "Google Cloud". This summary
  reads it as Chu-Cheng Lin (Software Engineer) and Eugene Ie (Senior Engineering Director), both of
  Google Cloud; the role strings are not authors.
- Underlying paper: arXiv 2604.25907, linked from the post and not read for this summary.

## Related pages

- [[Reinforcement Learning]]
- [[LLM Training Pipeline]]
- [[Group Relative Policy Optimization]]
- [[LLM Reasoning]]
- [[Reward Design for RL]]
- [[Staged Reinforcement Learning Curriculum]]
- [[Long-Horizon Credit Assignment]]
- [[Alex Wang - What Objective Is Reasoning Solving]]
- [[Preston Fu - Progressive Point Matching]]
