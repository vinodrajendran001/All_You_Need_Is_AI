---
title: "Teaching small models to make sharp decisions"
source: "https://medium.com/commbank-technology/teaching-small-models-to-make-sharp-decisions-5126f8c9bda2"
author:
  - "[[CommBank Innovation & Technology Blog]]"
published: 2026-11-30
created: 2026-12-07
description: "More"
tags:
  - "clippings"
---
*Lessons from two post-training approaches to specialist AI for banking.*

*Disclaimer: This article is not proposing that a fine-tuned model on its own is sufficient defence against AI misbehaviour; good security posture in all domains relies on multiple layers of defence, protection, detection, and response. The purpose of this article is to shared what we learned while tuning a classifier, not to suggest an entire approach for safe conversational AI.*

In this post, we look at two post-training experiments that explored how **small, specialist AI models** can be adapted for narrow decision-making tasks in banking. We cover what we learned from financial-advice policy classification and groundedness evaluation, including the role of fine-tuning, calibration and targeted synthetic data, as well as the privacy and operational considerations that shaped how the models were designed and tested.

Consider two responses to a customer asking about their business’s financial position:

> **Response 1:** “Your business generated $3,000 more in revenue than it incurred in costs.”
> 
> **Response 2:** “Based on the figures you provided, you should invest that $3,000 surplus in shares.”

Both responses use the same financial information, but they serve different purposes. The first presents a factual calculation, while the second uses that information to recommend a specific financial action.

A useful model must learn this subtle yet critical distinction, rather than simply reacting to finance-related words. It also needs to return a decision quickly and consistently enough to operate inside a larger system. We explored these challenges through two post-training workstreams: one focused on **financial-advice policy decisions**, and the other on **determining whether an answer is supported by retrieved evidence**.

Although the two workstreams tackled different problems, both explored whether small, fine-tuned models could reliably perform specialized classification tasks.

## From a general model to a specialist decision

Both tasks require the model to understand language but do not require generating a detailed response. Instead, we need a **classification label or confidence score** that can be used by downstream systems. We therefore experimented with fine-tuning small language models for classification tasks, where the model selects from a predefined set of labels rather than generating free-form responses.

Depending on the task, the model receives relevant information, such as a conversation, candidate response, policy question, or retrieved evidence, and assigns scores to the possible classification labels. These scores are then used to determine the classification outcome, with task-specific thresholds applied where appropriate.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*X2BA3mAHPSEe7gL-BeBpcQ.png)

*Figure 1. Example of a binary classification pipeline using a fine-tuned small language model. The model produces a violation score, s(v), that is compared against a predefined threshold to determine the predicted classification.*

For threshold-based classification, the chosen cut-off determines how the model’s scores translate into predictions. Moving it changes the balance between catching more violations and raising more false alarms. Selecting the right threshold therefore depends on the trade-off between detection and false positives.

## Case study 1: learning a financial-advice policy boundary

We built a benchmark from public datasets and authored contrast examples. The retained set contained about 4,650 LLM reviewed examples, with separate training, validation, calibration and held-out test partitions. The held-out test contained 866 examples.

We compared several open-weight model families before and after supervised fine-tuning with LoRA. LoRA leaves the base weights unchanged and trains a relatively small set of additional parameters. Out of the box, the models detected roughly **8% to 58% of the reference violations.** After adaptation, the same families detected roughly **87% to 93%** at their selected operating points.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*dd3jVJ1AyPB66o1g1HmvHQ.png)

*Figure 2. Detection must be read with false alarms; Each point shows held-out test performance at a threshold selected using separate calibration data.*

What surprised us was that model size was not the main lever. In this benchmark, a fine-tuned 32B model did not outperform the fine-tuned 8B or 9B-class models. In these experiments, adaptation mattered more than simply adding parameters.

We also tested a reward-based objective alongside, or as an alternative to, supervised training. It did not produce a clean win. Detection increased in some runs, but so did false alarms, and overall, **the reward-based training did not improve the model**. More experimentation is needed to determine whether reward-based training provides a consistent benefit for this task.

## What the fixed-choice experiments taught us

The work compared local decision models with saved decisions from a hosted specialist and LLM-based reviewers. The aim was not to fine-tune the hosted system. We wanted to know whether open-weight models could learn the same fixed-choice task and offer a local option for guardrails and repeated evaluation.

Calibration changed the practical comparison. Raw confidence did not give us a reliable decision rule, **so we fitted cut-offs on separate calibration data**. This made the trade-off explicit: a higher detection rate was useful only if the resulting false-alarm rate made sense for the control and its escalation path.

Our takeaway was not that a small model always replaces a larger judge. **It was that a narrow, adapted model can become a useful semantic sensor** when its errors, threshold, and fallback are visible.

## Case study 2: groundedness is a label problem and a context-length problem before it is a model problem

Groundedness asks **whether an answer is supported by the evidence retrieved for it**. The definition is clear, but applying it in practice is not. A conversational agent rarely repeats retrieved text verbatim, instead it rewrites, condenses and recombines it. In doing so, it can hallucinate, overgeneralise or add a detail that the evidence does not contain. As a result, judging whether a reworded answer is still grounded can be subjective.

### A simplified groundedness example

> **Retrieved evidence:** “The account has no monthly fee when at least $2,000 is deposited each month.”
> 
> **Supported:** There is no monthly fee when at least $2,000 is deposited each month.”
> 
> **Hallucinated:** “The account has no international transaction fees.”
> 
> **Overgeneralised:** “The account has no fees.”
> 
> **Borderline:** “The account has no monthly fee if you deposit about $2000 a month.” A lenient reviewer could reasonably see “about” as a harmless paraphrase. A stricter reviewer would call it unsupported.

*The example is illustrative.*

This is why **the label definition matters**. If experienced reviewers do not share a crisp boundary between supported and unsupported claims, the student model inherits the ambiguity.

**The second problem is length**. In production, a single judging input can run to tens of thousands of tokens, and longer evidence tends to contain many facts to check. Before producing any output, the model must process the whole input, a step called prefill, and the memory required grows with input length. In addition, the context changes every single time and cannot be cached to make inference more efficient — prompt caching is a very useful trick that saves compute by reusing the repeated parts of an input.

Hence, the model must be deployed on fast GPUs and sufficiently small to attain the required response latency while still being accurate.

Our experiments used **Gemma 4 E2B and E4B models** adapted with LoRA, evaluated on a held-out test set of **307 hand-labelled production examples**. Each answer was labelled with one of the three classes: Fully Supported, Partially Supported and Unsupported.

The real training set contained about **6,000 rows**, but partially unsupported class was poorly represented, so we generated synthetic examples to target them. We used **macro F1** as the headline metric because it gives each class equal weight.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*hTlFaOX9CvLDARWT_iJCEg.png)

*Figure 3. Point estimates with 95% bootstrap intervals. Overlapping intervals do not establish a difference.*

*Figure 3* shows macro **F1 on the 307-example test set**. The base **E2B model without fine-tuning scored 0.24**. Fine-tuning on real data alone **raised this to 0.34**, and adding targeted synthetic examples **raised it to 0.58**. Synthetic data **added about 0.24** on top of real data, more than **twice the 0.09** that real-data training gave over the base model.

The **bigger E4B model**, trained on the same data, scored **lower than E2B (0.53 against 0.58)**; however, with confidence intervals of about **±0.06**, the gap was not significant. E4B started from a stronger base **(0.36 against 0.24)** but gained less from fine-tuning. On this test set, **the larger model gave no measurable advantage**, which favours E2B because it is smaller and therefore cheaper and faster to run on long inputs.

**More synthetic data did not help further**. The arm in *Figure 3* adds **1,960 targeted synthetic examples** to the **6,000 real ones**. A second corpus with **4,767 synthetic examples** scored **0.54** at its best epoch, **against 0.58**. This highlights the importance of checkpointing and carefully selecting data.

## Targeted synthetic data helped close a coverage gap

Since our labelled data mirrors production traffic, rare classes stay rare in training, and *unsupported* claims were the rarest. Our model saw too few of them to learn the pattern well, so we used synthetic data to increase their number in the training set. Because we were creating these examples rather than finding them, we could produce as many as we needed.

We picked the retrieved evidence from a real conversation, then wrote a new answer such that the label was *unsupported*, and to make sure the label was correct, we used an independent model to make sure the intended label was correct. Obviously, we lost some of the realism because the agent answer was generated by a model, which is why we kept our test set entirely real.

We repeated this process a few times until improvements stopped. The biggest learning was that **what mattered was boosting the class that was underrepresented, not generating more data overall.**

## A privacy control changed the model’s output

This is an example of a control shaping the model’s design rather than being added after the model was built. Our original design included claim-level reasoning that explained why a claim was unsupported. That explanation would help a downstream rewriter, but free-text output carries a risk when the training data contains personal information: the model could reproduce or infer such information and expose it in its explanation.

As a financial institution, that is a risk we will not take with customer data. Privacy and Risk concerns led us to restrict the model, to **outputting a fixed label with no reasoning text.** Data masking also removed personal information from the training data but because it is not a perfect model, some private and personal data can remain.

The cost was the explanation a rewriter agent could have used. The gain was a classifier that is easier to control and test. A generative judge can explain more, but it needs stronger controls on training data, memorisation risk and downstream use.

**Whether a model explains or only classifies is a design decision that should be made from the start**, not a control added at the end.

## Delivering the adapter was not the end of the work

After training, we merged the LoRA adapter into the base weights, prepared the model for efficient serving, tested E2B and E4B candidates, packaged the model for pre-production, connected it to the serving path and prepared a shadow evaluation.

A shadow evaluation runs the candidate on production traffic without letting it change customer outcomes. It lets us compare latency, output-parsing reliability and disagreement with the existing judge before considering a replacement.

Offline scores show how a model performs on a fixed test set; they say nothing about how it behaves in a live system. Our goal was not only the highest score but a deployable, reusable pattern, with its operational costs and failure points understood before any decision to replace the existing judge.

## What we’d carry into the next experiment

**Spend more time defining the decision before touching the model.** Some of the hardest problems came from ambiguous label boundaries, not model capacity.

**Keep training, validation, calibration and test separate.** Checkpoint selection, threshold fitting and final comparison answer different questions.

**Use synthetic data to close a specific coverage gap.** In groundedness, targeted augmentation helped; simply enlarging the corpus did not establish another gain.

**Choose the threshold with the control owner.** Detection and false alarms moved together, so the operating point was a product and risk decision supported by calibration. The technically optimal threshold is not necessarily the operationally useful one: the acceptable balance depends on what happens after a positive decision.

**Treat a specialist as a sensor, not an authority.** Deterministic policy, authoritative state, escalation and monitoring still decide how the signal is used.

**Plan privacy and serving constraints before training.** Those constraints changed the groundedness output, model packaging and shadow design.

## Interpreting the results

These are experimental results, not a universal recipe. The financial-advice labels were AI-reviewed rather than adjudicated by human policy experts. The groundedness benchmark was small and imbalanced, and some classes were too sparse for stable metrics. Some training comparisons changed more than one variable.

**We also do not assume that success transfers between tasks.** Groundedness required a different taxonomy, context treatment and data strategy from financial-advice classification. **Specialisation concentrates capability, but it also concentrates dependence on the exact task and evaluation set.**

## The questions we’re now asking

Neither experiment suggested that smaller models are always better. What they showed us is that **for a narrow task, specialisation can matter more than scale.**

The harder questions are often elsewhere: have we defined the decision clearly, tested the difficult boundaries, calibrated the operating point and designed the right controls around the model?

So rather than asking **“*which model is best?*”**, we now ask: ***“What is the smallest system whose behaviour we can demonstrate for the decision at hand?”***

## About the authors

***Dr Hongxu Chen*** *is a Chief Data Scientist at CommBank working on the research and development of advanced AI systems. His research interests include Agentic AI, large language models, reinforcement learning, and graph machine learning, with a focus on translating cutting-edge AI research into real-world applications.*

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*XnOL3fsnIvxd8ipUSOrenw.png)

*Dr Hongxu Chen*

***Andrea* Nicastro** *is a Chief Data Scientist, specialising in post-training Small Language Models (SLMs), with a focus on improving their capabilities, efficiency, and real-world applications.*

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*FM0fy18UNdGq-K_Xoo6O6g.png)

*Andrea* Nicastro

***Ray Liu*** *is a Senior Associate Data Scientist in CommBank’s AI Labs, with research interests in reinforcement learning for automated LLM red-teaming, adversarial attack generation, and guardrail robustness evaluation.*

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*2k91x3H_P75crACq3APbAw.png)

*Ray Liu*

***Leon Viti*** *is a Data Scientist in CommBank’s AI Labs, focused on advancing AI capabilities and safety. His work spans Reinforcement Learning, LLM red teaming, and adversarial evaluation to improve the robustness and reliability of AI systems.*

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*qMWsmZ_wlovK8-N8cUdgSQ.png)

*Leon Viti*

***Akshay Sharma*** *is a Principal Data Scientist in CommBank’s Chief AI Office, leading work across LLM and agentic AI advancement, adoption, optimisation and risk management.*

![Akshay Sharma](https://miro.medium.com/v2/format:webp/1*mhQ2ixi4M13r2ZUknb92ww.png)

*Akshay Sharma*

***Arun Lenin*** *is an AI Researcher at CommBank’s AI Labs and a Kaggle Grandmaster. His work spans post-training small language models, knowledge representation in AI systems, and user vulnerability in agentic systems.*

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*2SpBqA6SXAdhPZTu5rQ_6A.png)

*Arun Lenin*