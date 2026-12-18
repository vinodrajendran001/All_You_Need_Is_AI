---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-12-sid-black-base-model-reversion
source_title: "Base Model Reversion - Can you really recover a base model from its chat model?"
source_author: "Sid Black"
source_url: "https://www.lesswrong.com/posts/DFQyysDAnMuhKm4ck/base-model-reversion-can-you-really-recover-a-base-model"
tags:
  - source/summary
  - post-training
  - fine-tuning
  - interpretability
  - open-models
source_ids:
  - src-2026-12-12-sid-black-base-model-reversion
status: active
---

# Base Model Reversion - Can you really recover a base model from its chat model?

## Summary

Most labs release only post-trained models. Thinking Machines (comparing its Inkling 2 Small release against "base-recovered" models) and Morris (2025, on gpt-oss-20b) have claimed that fine-tuning a chat model on plain pretraining-like text recovers the base. Sid Black tests that claim openly on [[Ai2]]'s OLMo 3 7B, where the real bases are public. He fine-tunes `OLMo-3-7B-Instruct` and compares the result against two references: the released **midtrain base** (`OLMo-3-1025-7B`) and the **pretrain base** (the last checkpoint before mid-training).

The answer is "partly, in predictions, and barely at all in weights". About **60–70%** of the loss gap closes, mostly in the first few million tokens. After 20M tokens every reverted model, including an oracle trained directly against the base's predictions, undoes **less than 0.1%** of the weight change post-training made. Some assistant behaviour survives. Black concludes that a reverted model is "closer to creating a new model that imperfectly imitates" the base than to recovering it.

## Key claims

### Setup

- Reference recipe: a rank-16 LoRA (α=32) on all attention and MLP weights, learning rate 1e-4, **20M** tokens of Dolma 3 (OLMo's pretraining mix) packed into 8,192-token sequences. That is 610 steps, about 84 minutes on one H100. Full fine-tuning runs use lr 1e-5.
- Variants swap the data (Dolmino, a 50/50 mix, or FineWeb, which Morris used). An **oracle** replaces the LM loss with a KL loss to the base's own predictions. A long oracle runs **250M** tokens at a constant learning rate (7,629 steps, 12.6 hours on one B200).

### Loss and predictions

- About **65%** of the loss gap closes for the reference recipe, mostly within the first ~2M tokens, then it plateaus. Dolmino gives 65%, the mix 67%, FineWeb 60% (and degrades with longer training).
- Held-out Dolma 3 shows ~84% against the midtrain base, but Black calls this an artifact: the pretrain base fits Dolma 3 better than the midtrain base does. Against the pretrain base the figure is ~65%.
- On post-cutoff text, KL to the midtrain base falls from 0.57 to 0.18–0.26. The two bases are themselves about 0.2 apart (pretrain base KL 0.208), so a reverted model sits about as far from the base as a different checkpoint.
- The full-weight oracle reaches KL 0.178 on post-cutoff text and 0.135 on Dolma 3. The 250M oracle falls to 0.166 at 25M tokens and 0.110 at 250M, closing **83%** of the loss gap against 70% at 20M, and "was still improving when we stopped it".

### Weights

- Post-training's change ΔW is **high-rank and diffuse**: a typical matrix needs rank **1,400–2,700** of 4,096 to capture 90% of its squared Frobenius norm. A rank-16 approximation captures only **2–6%**. Black says this "contradicts Morris's premise" that post-training is a low-rank change.
- The reversion update is small (oracle: 2.7% of ‖ΔW‖) and weakly aligned with −ΔW (cosine 0.04), undoing **0.07%** of it. An appendix derivation shows the cosine, not the update size, caps how much can be undone (≈c²/2); undoing half needs a cosine of at least **0.87**. Raising the learning rate made the share undone *negative* (−0.07% and −1.2%).
- The 250M oracle's cosine rises from 0.058 to 0.167 and its share undone to **1.4%**. At that rate, undoing half would take "O(10B) tokens". LoRA runs undo about nothing.

### Behaviour

- On chat-style prompts given as plain text, Instruct is assistant-like **71%** of the time and both bases **0.3%**. Reverted models stay at **10–20%** after 20M tokens (full oracle 12%, full fine-tuning 15%) and were 31–42% at 4M. Only the 250M oracle removes it (0 of 300 replies).
- Almost all those replies carry Instruct's `<|im_end|>` token. The tl;dr says the base "never produces" it, while the results say both bases "rarely produce (<0.5%)" it.
- Text diversity (distinct-3) recovers to 0.92–0.95, against 0.90–0.95 for the bases and 0.77 for Instruct.

### Comparison and conclusion

- Concurrent work by Clark (2026) on the same model closes **56–60%** of the KL gap to the pretrain base, against 53–58% here; its power-law fit predicts 70% only after 31–46B tokens. A blinded judge rated Clark's plain-text replies 97% of the way to base, though inside the chat template that model still refuses and calls itself an assistant.
- Black's verdict: "base-recovered" comparisons such as Thinking Machines' carry "an error of about a third of the gap – which can be larger than the differences between the models being compared". A reverted model should not stand in for the base in model diffing, because a diff against "the chat model's weights plus a small update" would miss most of what post-training changed.

## Why it matters

This is an open, reproducible check on a first-party claim the vault already relays through [[Thinking Machines]]'s Inkling 2 Small material. It turns "base-recovered" from a clean baseline into a measurement with roughly one-third-gap error bars. The weight analysis also adds evidence to the [[Parameter-Efficient Fine-Tuning]] debate: if full post-training is high-rank, a rank-16 adapter cannot be the tool that reverses it, whatever it does to loss. For [[Mechanistic Interpretability]], the practical rule is that model diffing needs a real base checkpoint, which makes releases like [[Ai2]]'s more valuable.

## Tensions / open questions

- One model (OLMo 3 7B) and one checkpoint (Instruct, after SFT, DPO and RL). Black notes that RL alone might be reversible where DPO interferes, and that Thinking Machines' "unpublished recipe may do better".
- The 250M oracle was still improving, so where the KL and weights would stop is unknown.
- The assistant-likeness metric is a regex plus one chat token, which Black calls an "imperfect proxy".
- Reversion still closes about two thirds of the loss gap within a few million tokens, consistent with work showing alignment is shallow. Black allows rough uses (base-like sampling, red-teaming) while ruling out scientific stand-in use.
- Wording inconsistency on `<|im_end|>` in the bases ("never" vs "<0.5%"), noted above.

## Affected pages

- [[Thinking Machines]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Mechanistic Interpretability]]
- [[Ai2]]
- [[LLM Training Pipeline]]

## Raw capture

- [[knowledge-base/raw/sources/Base Model Reversion - Can you really recover a base model from its chat model]]

## Citations

- Canonical URL: <https://www.lesswrong.com/posts/DFQyysDAnMuhKm4ck/base-model-reversion-can-you-really-recover-a-base-model>
- By Sid Black on LessWrong, published December 12, 2026; captured December 15, 2026 (tracking parameter removed). Code: <https://github.com/sdtblck/base-reversion>. Concurrent work cited: <https://github.com/wassname/recover-base>.

## Related pages

- [[Thinking Machines]]
- [[Ai2]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Mechanistic Interpretability]]
- [[LLM Training Pipeline]]
- [[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Ai2 - Introducing Olmicro]]
- [[Checkpoint Forensics]]
