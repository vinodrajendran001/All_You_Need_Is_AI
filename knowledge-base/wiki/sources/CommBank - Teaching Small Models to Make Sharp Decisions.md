---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-11-30-commbank-sharp-decisions
source_title: "Teaching small models to make sharp decisions"
source_author: "CommBank Innovation & Technology Blog"
source_url: "https://medium.com/commbank-technology/teaching-small-models-to-make-sharp-decisions-5126f8c9bda2"
tags:
  - source/summary
  - decision-models
  - fine-tuning
  - evaluation
  - financial-services
source_ids:
  - src-2026-11-30-commbank-sharp-decisions
status: active
---

# Teaching Small Models to Make Sharp Decisions

## Summary

A post on the CommBank Innovation & Technology Blog reports two post-training
experiments in which small open-weight models were fine-tuned, mostly with LoRA, to return a
**classification label or score** rather than generated text. The first learns a
**financial-advice policy boundary**, telling a factual calculation apart from a recommendation to
act. The second judges **groundedness**, whether an answer is supported by the evidence retrieved
for it, on long inputs. The post's lessons are about everything around the model: label
definitions, separate calibration data, thresholds chosen with the control owner, targeted
synthetic data for a rare class, a privacy rule that removed explanation text from the output, and
a shadow evaluation before any replacement. The results are first-party, explicitly experimental,
and the authors list their own limitations. A disclaimer says a fine-tuned model alone is not a
sufficient defence against AI misbehaviour.

## Key claims

### The task is a fixed-choice decision, read through a threshold

Both tasks feed a downstream system, so the model scores a predefined set of labels instead of
writing an answer. For binary cases, a violation score is compared against a threshold. Moving the
threshold trades caught violations against false alarms, so "selecting the right threshold
therefore depends on the trade-off between detection and false positives."

The opening example frames the semantic boundary. "Your business generated $3,000 more in revenue
than it incurred in costs" is a calculation; "you should invest that $3,000 surplus in shares"
recommends a financial action. A useful model must learn that distinction "rather than simply
reacting to finance-related words".

### Case 1: adaptation mattered more than size

The benchmark was built from public datasets plus authored contrast examples: about **4,650**
LLM-reviewed examples with separate training, validation, calibration and held-out test partitions;
the held-out test had **866** examples. Out of the box, several open-weight model families detected
roughly **8% to 58%** of reference violations. After supervised fine-tuning with LoRA they detected
roughly **87% to 93%** "at their selected operating points", with each threshold chosen on separate
calibration data.

- "Model size was not the main lever": a fine-tuned **32B** model did not outperform fine-tuned
  **8B** or **9B**-class models.
- A reward-based objective "did not produce a clean win". Detection rose in some runs, but so did
  false alarms, and "the reward-based training did not improve the model". The authors call for more
  experimentation.
- Raw confidence "did not give us a reliable decision rule", so cut-offs were fitted on calibration
  data. Local models were compared with saved decisions from a hosted specialist and LLM reviewers;
  the aim was a local option for guardrails and repeated evaluation, not to fine-tune the hosted
  system.

Their takeaway is that "a narrow, adapted model can become a useful semantic sensor when its errors,
threshold, and fallback are visible", not that a small model always replaces a larger judge.

### Case 2: groundedness is a label problem and a length problem first

Agents rewrite and recombine retrieved text, so a borderline paraphrase can be judged either way.
The illustrative example: evidence says no monthly fee "when at least $2,000 is deposited each
month"; "if you deposit about $2000 a month" could be a harmless paraphrase to a lenient reviewer and
unsupported to a strict one. "If experienced reviewers do not share a crisp boundary ... the student
model inherits the ambiguity."

Length is the second constraint. A single judging input "can run to tens of thousands of tokens",
prefill memory grows with input length, and the context changes every time, so prompt caching does
not help. The model must be small enough to meet latency on fast GPUs.

Gemma 4 E2B and E4B were adapted with LoRA and tested on **307** hand-labelled production examples
in three classes (Fully Supported, Partially Supported, Unsupported), with **macro F1** as the
headline metric:

| Configuration | Macro F1 |
| --- | --- |
| E2B base, no fine-tuning | **0.24** |
| E2B, real data only (about **6,000** rows) | **0.34** |
| E2B, real data + **1,960** targeted synthetic examples | **0.58** |
| E2B, second corpus with **4,767** synthetic examples (best epoch) | **0.54** |
| E4B base | **0.36** |
| E4B, same data as the 0.58 arm | **0.53** |

Synthetic data added "about **0.24**" on top of real data, "more than twice the **0.09**" that
real-data training gave over the base. E4B started stronger but gained less. With confidence
intervals of about **±0.06**, the E4B–E2B gap was not significant; the authors read that as "no
measurable advantage" for the larger model, which favours the cheaper, faster E2B on long inputs.
The figure shows point estimates with **95%** bootstrap intervals and notes: "Overlapping
intervals do not establish a difference."

### Targeted synthetic data, not more data

Production-mirrored labels kept *unsupported* claims rare. The team took real retrieved evidence,
wrote new answers designed to be unsupported, used "an independent model" to confirm the intended
label, and kept the test set entirely real. They repeated this "until improvements stopped". The
lesson: "what mattered was boosting the class that was underrepresented, not generating more data
overall."

### A privacy control changed the output design

The original design included claim-level reasoning that would help a downstream rewriter. Because
free text could reproduce or infer personal information from training data, and masking "is not a
perfect model", the model was restricted to "outputting a fixed label with no reasoning text". The
cost was the explanation; the gain was a classifier that is "easier to control and test".
"Whether a model explains or only classifies is a design decision that should be made from the
start."

### Delivery and shadow evaluation

After training, the LoRA adapter was merged into the base weights, prepared for serving, packaged
for pre-production, and set up for a **shadow evaluation**: the candidate runs on production traffic
without changing customer outcomes, so latency, output-parsing reliability and disagreement with
the existing judge can be compared before any replacement.

### Lessons the authors carry forward

Define the decision before touching the model; keep training, validation, calibration and test
separate; use synthetic data for a specific coverage gap; choose the threshold with the control
owner, since "the technically optimal threshold is not necessarily the operationally useful one";
treat a specialist "as a sensor, not an authority"; and plan privacy and serving constraints before
training. Their closing question replaces "which model is best?" with "What is the smallest system
whose behaviour we can demonstrate for the decision at hand?"

## Why it matters

This is the vault's first account of a regulated enterprise building its own fixed-choice
classifiers rather than buying a vendor decision model, so it extends
[[Typed Probabilistic Decision Models]] with a non-vendor case that reaches the same conclusions:
calibration and the cutoff are separate from the score, and the cutoff is an operational choice.
It gives [[LLM-as-a-Judge]] a groundedness judge whose bottleneck is label ambiguity and prefill
length, plus a shadow-evaluation step before replacing a judge. And it adds a measured,
class-targeted case to [[Synthetic Data Flywheel]] in which more synthetic data did not help further.

## Tensions / open questions

- **The authors list their own limits.** Financial-advice labels were "AI-reviewed rather than
  adjudicated by human policy experts"; the groundedness benchmark "was small and imbalanced, and
  some classes were too sparse for stable metrics"; and "some training comparisons changed more than
  one variable".
- **No model names or false-alarm rates in prose for Case 1.** The **87–93%** detection figures are
  "at their selected operating points"; the matching false-alarm rates are only in a figure, so the
  detection numbers cannot be compared across families from the text alone.
- **Size results are within noise or single comparisons.** The 32B-versus-8B/9B claim has no
  intervals in prose, and E4B versus E2B (**0.53** against **0.58**) is inside about **±0.06**.
- **Two synthetic corpora differ in more than size.** The **0.54** corpus had **4,767** synthetic
  examples against **1,960**, but the post does not say the generation process was otherwise
  identical, so "more did not help" is not a clean ablation of quantity.
- **Synthetic labels were checked by a model**, not people, which repeats the label-quality concern
  the authors raise for Case 1.
- **No shadow-evaluation results are reported.** The deployment path is described; its outcomes are
  not.
- **Minor text inconsistency.** The post writes both "unsupported" and "partially unsupported" for
  the class that synthetic data targeted.

## Affected pages

- [[Typed Probabilistic Decision Models]]
- [[LLM-as-a-Judge]]
- [[Synthetic Data Flywheel]]

## Raw capture

- [[knowledge-base/raw/sources/Teaching small models to make sharp decisions]]

## Citations

- Canonical URL: <https://medium.com/commbank-technology/teaching-small-models-to-make-sharp-decisions-5126f8c9bda2>
- Published **2026-11-30** on the CommBank Innovation & Technology Blog (Medium publication
  `commbank-technology`); captured 2026-12-07. The capture names the publication, not individual
  authors, so the publication is used as author; the filename shortens it to CommBank.
- Figures 1–3 are images in the capture; numbers here come from the prose only.

## Related pages

- [[Typed Probabilistic Decision Models]]
- [[LLM-as-a-Judge]]
- [[Synthetic Data Flywheel]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Small Language Models]]
- [[Retrieval-Augmented Generation]]
- [[Hamel Husain - How To Use Decision Models for Evals]]
- [[LLM Inference]]
