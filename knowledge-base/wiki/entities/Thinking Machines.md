---
type: entity
created: 2026-07-03
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - research-lab
  - voice-ai
  - human-ai-collaboration
  - training
  - quantization
  - inference
  - determinism
source_ids:
  - src-2026-07-03-bytebytego-thinking-machines-interaction
  - src-2026-08-19-bytebytego-inkling
  - src-2026-11-06-nous-arete-27b
  - src-2026-11-13-thinking-machines-end-to-end-4-bit-training
  - src-2026-11-12-nathan-barry-detllm-integer-inference
  - src-2026-12-01-shashank-shekhar-post-training-systems
  - src-2026-12-02-rnikhil-inkling-2-mini
  - src-2026-12-12-sid-black-base-model-reversion
  - src-2026-12-15-baselabs-nibbling
  - src-2026-12-20-thinking-machines-inkling-interaction
  - src-2026-12-29-alphasignal-atomicchat-atomic-engine
  - src-2026-12-23-fermion-research-neutrino-2
  - src-2026-12-25-thinking-machines-taming-reward-seeking
  - src-2026-12-30-alphasignal-local-ai-breakout-2027
status: active
---

# Thinking Machines

## What it is

Thinking Machines is a relatively new AI research lab focused on human-AI collaboration. It publishes research under the name **Connectionism** and offers developer-facing products. Its distinguishing bet is that most labs over-index on *autonomous* capability (a model that takes a task and returns a result alone), while real work benefits from continuous, interruptive collaboration where the human clarifies and redirects as the model goes.

## Why it matters here

Thinking Machines is the subject of [[ByteByteGo - Inside Thinking Machines Interaction Models]] and the source of the vault's **interaction model** thesis: real-time voice AI built from turn-based models plus helper harnesses has a ceiling, and the way past it is to move interactivity inside the model. Its **TML-Interaction-Small** (276B-parameter [[Mixture of Experts|MoE]], 12B active) demonstrates **time-aligned micro-turns** and **fast/slow two-model coordination**, forming the model-architecture half of the [[Real-Time Voice AI]] concept. It also contributed a streaming-session feature to open-source SGLang, touching [[LLM Inference]].

Two later sources add a training and numerics side to that profile. A first-party post describes a
4-bit training recipe for its own Inkling 2 Small, and a third-party post credits the lab with a
widely cited diagnosis of inference nondeterminism. See [[Low-Precision Training]] and
[[Inference Determinism]]. Two December sources describe its hosted fine-tuning API, **Tinker**,
from the outside; see the Notes.

## Notes

- Built its own benchmarks (TimeSpeak, CueSpeak, RepCount-A, ProactiveVideoQA) because existing voice benchmarks miss proactive, time-aware, and visual behaviours.
- Explicitly grounds its design philosophy in Rich Sutton's "Bitter Lesson."
- [[ByteByteGo - The New American AI Model Designed to Be Customized]] adds Inkling, a 952B stored-parameter sparse MoE positioned for adaptation with mixed local/global attention and an exposed reasoning-effort control. These architecture details remain publication- and company-reported.
- [[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]] used Inkling as the teacher for Arete-27B, calling it "the best open model with a positive eval on what we were targeting". On Nous's 803-prompt evaluation, judged by Grok 4.7, Inkling has the highest fact score in the table (**3.96** of 5) and ties Mistral Large 4 for the lowest rate of answers adopting the official line (**0.3%**). The capture does not name Inkling's maker; the link to Thinking Machines rests on the ByteByteGo summary above. It is one judge on one evaluation, built by the downstream user.
- [[Thinking Machines - End-to-End 4-Bit Training]] (Jack Cook and the lab, Connectionism, Nov 13,
  2026) is the vault's first first-party Thinking Machines training document. It describes
  **Inkling 2 Small**, a lab-trained MoE, pretrained in **68 hours** on GB300 NVL72 racks with NVFP4
  expert forward passes, MXFP8 backward passes and quantized expert-parallel communication. It also
  describes a kernel stack, BBBK, as "fully deterministic", and says per-token outer scales give
  "batch-invariance". Reported results in its largest jobs are an **8%** pretraining and **20%** RL
  speedup over full MXFP8, at about **2%** compute-efficiency cost in pretraining and no discernible
  reward difference in RL. The post confirms the lab trains a model in the Inkling line. That
  supports, but does not settle, the attribution of "Inkling" in the Nous Arete note above, since
  that capture does not name a variant. See [[Low-Precision Training]].
- [[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]] credits
  Thinking Machines (Horace He et al., *Defeating Nondeterminism in LLM Inference*, 2025) with the
  diagnosis of why temperature-0 decoding is not deterministic: sending one prompt 1,000 times gave
  **80** different answers, because kernel choice and reduction order depend on batch size. Their fix,
  **batch-invariant kernels**, reportedly made all 1,000 completions identical "at about a 20% matmul
  slowdown", and Barry relays their argument that a bitwise-identical sampler and trainer makes RL
  truly on-policy. The vault previously carried the ~80-completions figure on [[LLM Inference]] and
  [[Multi-Turn Evaluation]] without this attribution; this is its likely origin. All of it is
  secondhand through Barry; the original post is not in the vault. See [[Inference Determinism]].
- [[Shashank Shekhar - The State of Post-Training Systems]] gives the vault's fullest description of
  **Tinker**.
  - It reached general availability in December 2025.
  - Users write their own loop and call four primitives: `forward_backward`, `optim_step`, `sample`
    and `save_state`.
  - Bases go up to "roughly 1T-parameter MoE models billed by active parameters".
  - It is LoRA-only, with exportable adapters "measured in tens of megabytes".
  - On June 12, 2026, the Llama lineup and most original Qwen3 models "were reportedly retired".
  - skyrl-tx reimplements the API as open source.

  The post also relays three lab results:
  - On-policy distillation needed "7 to 10 times fewer gradient steps" (see
    [[Multi-Teacher On-Policy Distillation]]).
  - LoRA Without Regret found that LoRA on all layers at about **10×** the learning rate matches full
    fine-tuning, and that rank-1 adapters suffice for RL. The post says Hugging Face replicated this.
  - A Bridgewater case on six financial-judgment tasks scored **84.7** percent against **78.2**
    for the best expert-prompted frontier model, at **13.8×** lower inference cost. These are the
    two companies' "own testing", have "not been independently verified", and reflect one task
    set, not a general result.
- [[Nikhil - Playing with Inkling-2-Mini]] is the vault's first outside use of Tinker from end to
  end, and its first mention of **Inkling-2-Mini**. Following a third party's published recipe, the
  author trained a LoRA for tweet writing for **3** passes over **619** pairs. He then sampled drafts
  from that party's non-downloadable Tinker checkpoint, kept the **567** that passed a slop checker,
  and trained **2** more passes on them mixed with the real tweets. The run cost "about $0.80" in
  credits.
  - The base is "26B parameters, but only ~3.5-5B are active per token".
  - After merging, GGUF conversion and Q8 quantization, it ran at "about 27 tok/sec" on a 48GB M5
    Pro.
  - The capture does not name Inkling-2-Mini's maker. The attribution rests on Tinker and on the
    Inkling notes above, and how "Mini" relates to Inkling 2 Small is unstated.
  - This is one anecdotal user. The adapter was "about 1.4GB", against the "tens of megabytes"
    Shekhar's post gives for Tinker LoRA adapters; neither source explains the gap. See
    [[Parameter-Efficient Fine-Tuning]].
- [[Sid Black - Base Model Reversion]] (LessWrong, December 12, 2026) tests a claim from the Inkling
  2 Small release: that "base-recovered" models, made by fine-tuning a chat model on plain text,
  "mostly recover base model loss". On OLMo 3 7B, where the real bases are public, Black's reversion
  closes only **~60–70%** of the loss gap. After 20M tokens every reverted model, including an oracle
  trained on the base's own predictions, undoes **less than 0.1%** of post-training's weight change,
  and 10–20% of chat-style replies stay assistant-like (bases: 0.3%). He concludes that
  "base-recovered" comparisons like Thinking Machines' carry "an error of about a third of the gap –
  which can be larger than the differences between the models being compared". This is one outside
  study of one 7B model. Black concedes Thinking Machines' "unpublished recipe may do better", and he
  could not test Inkling itself.
- [[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]] is the first outside
  post-training of Inkling 2 Small in the vault. Base Labs reproduced the lab's numerics in its
  trainer: under quantization-aware training the routed experts were quantized to NVFP4 for layers
  0–39 and MXFP8 for 40–47, and a MegaMoE sampler "reproduced the quantization and accumulation of
  the original Thinking Machines implementation". They kept Inkling's DSPARK draft head frozen during
  RL. Inkling 2 Small is the baseline throughout. At high effort on 15 unseen benchmarks, Nibbling
  never used more output tokens than Inkling (fewer on 14, one tied at about 3K) but moved scores both
  ways (for example SWE-bench Pro 60.1 → 59.0, BrokenArXiv 58.8 → 64.1). These are Base Labs'
  evaluations, not Thinking Machines'. See [[Baseten]].

## Inkling Interaction and the limits of the live demo

[[Thinking Machines - Introducing Inkling Interaction]]

The earlier interaction-model preview split fast conversation from slow reasoning. The lab now describes
Inkling Interaction as the coordinator of several backend sessions and reports standalone scores
separately, making it possible to ask which capabilities actually require a second model.

## The training run and the downstream runtime

[[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]] describes monitoring that led the lab to pause training, then combine demonstrations,
restricted and authorized tasks, penalties and on-policy self-distillation. On its TML-Honeypot
evaluation, reported misbehaviour fell from 55.1% for TML-d48 to 5.0% for Inkling 2 Small. That
comparison does not isolate one intervention.

[[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] explicitly identifies Inkling-2-Mini as the base of Neutrino-2. [[Alpha Signal - AtomicChat Atomic Engine Local Inference]] covers another developer's
runtime for Inkling. Their memory and speed claims belong to the downstream implementations. [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
names the same base-model developer and forecasts local adoption; it supplies no independent speed
test.

## Related pages

- [[ByteByteGo - Inside Thinking Machines Interaction Models]]
- [[Real-Time Voice AI]]
- [[LLM Inference]]
- [[Mixture of Experts]]
- [[AI Knowledge Base Overview]]
- [[ByteByteGo - The New American AI Model Designed to Be Customized]]
- [[Open Model Ecosystems]]
- [[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]]
- [[Low-Precision Training]]
- [[Inference Determinism]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]]
- [[Model Quantization and Efficiency]]
- [[Distributed Training Parallelism]]
- [[LLM Training Pipeline]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Multi-Teacher On-Policy Distillation]]
- [[Agentic Reinforcement Learning]]
- [[Sid Black - Base Model Reversion]]
- [[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]]
- [[Baseten]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
- [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
