---
type: entity
created: 2026-12-04
updated: 2026-12-18
entity_kind: organization
tags:
  - entity
  - organization
  - open-models
source_ids:
  - src-2026-11-30-ai2-olmicro
  - src-2026-12-12-sid-black-base-model-reversion
status: active
---

# Ai2

## What it is

Ai2 (the Allen Institute for AI) is a research institute that publishes fully open language models.
It releases weights together with training data, code, intermediate checkpoints and evaluations.
Its model lines named in [[Ai2 - Introducing Olmicro]] are:
- **Olmo**, including Olmo 3 and the Olmo Hybrid architecture
- **Olmicro**, a small hybrid suite

## Why it matters here

Ai2 is the vault's clearest case of openness of *method and training history*, not only of
weights. [[Ai2 - Introducing Olmicro]] releases five base models from 275M to 2.7B with **1,707**
intermediate checkpoints, training data, code and evaluation results. They use a 4:1 Gated
DeltaNet-to-attention hybrid with no positional encodings, raised from Olmo Hybrid's 3:1. Ai2
presents the suite as an updated Pythia for research on modest compute: pretraining the 275M takes
"about a day on a single eight-GPU NVIDIA B300 node". See [[Open Model Ecosystems]],
[[Linear Attention and Recurrent Memory]] and [[Small Language Models]].

The same release ties Olmicro to Olmo 3. It is evaluated on OlmoBaseEval, the suite Ai2 introduced
with Olmo 3, and its SFT experiments use Dolci 3 Think SFT, the dataset behind Olmo 3's supervised
reasoning training.

## Notes

- Olmicro is the first of four "Beyond the Model" releases. All its results are first-party; the
  base-model scores are on Ai2's own OlmoBaseEval suite.
- Ai2 says recipe improvements validated on Olmicro feed into "upcoming Olmo training runs".
- Ai2's long-context memory figures for Olmicro are estimates, and it concedes that, at 32,768
  tokens, newer hybrid or sliding-window models score higher on aggregate long-context benchmarks
  at similar or lower memory. See [[KV Cache]].
- [[Sid Black - Base Model Reversion]] uses Olmo 3 7B because Ai2 publishes both its bases: the
  midtrain base (`OLMo-3-1025-7B`) and the last pretraining checkpoint before mid-training. That made
  it possible to check, against ground truth, whether fine-tuning `OLMo-3-7B-Instruct` on Dolma 3
  recovers the base. It mostly does not: ~60–70% of the loss gap closes, and the weights barely move
  back. The study also shows a quirk of having two bases. Held-out Dolma 3 suggested ~84% recovery
  against the midtrain base, but Black attributes that to the pretrain base fitting Dolma 3 better;
  against the pretrain base the figure is ~65%. The two bases differ from each other by about 0.2 KL
  on post-cutoff text. See [[Mechanistic Interpretability]].

## Related pages

- [[Ai2 - Introducing Olmicro]]
- [[Open Model Ecosystems]]
- [[Small Language Models]]
- [[Linear Attention and Recurrent Memory]]
- [[KV Cache]]
- [[Sid Black - Base Model Reversion]]
- [[Mechanistic Interpretability]]
