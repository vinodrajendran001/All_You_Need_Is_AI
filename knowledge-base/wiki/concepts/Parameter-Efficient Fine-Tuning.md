---
type: concept
created: 2026-09-25
updated: 2026-12-31
tags:
  - concept
  - fine-tuning
  - model-training
  - efficiency
source_ids:
  - src-2026-09-23-bytebytego-model-customization
  - src-2026-10-15-li-gradient-is-covariance
  - src-2026-10-27-bytebytego-apple-on-device
  - src-2026-11-02-takehi-weight-space-programming
  - src-2026-11-03-astwei-teaching-qwen-why
  - src-2026-11-17-bytebytego-instacart-query-understanding
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-11-22-zhang-li-recursive-self-editing
  - src-2026-12-02-rnikhil-inkling-2-mini
  - src-2026-12-01-shashank-shekhar-post-training-systems
  - src-2026-12-07-huggingface-harness-adapters-for-all
  - src-2026-12-12-sid-black-base-model-reversion
  - src-2026-12-22-alphasignal-singularity-v3
  - src-2026-12-23-alphasignal-graft-graph-tsfm
status: active
---

# Parameter-Efficient Fine-Tuning

## Definition

Parameter-efficient fine-tuning (PEFT) adapts a pretrained model by training a small set of new or
selected parameters while leaving most base weights frozen. LoRA represents each update with
low-rank matrices; QLoRA adds quantized storage for the frozen base model.

## Why it matters

PEFT separates a reusable base model from many cheaper specializations. Teams can train, version,
swap, and sometimes merge adapters without storing or updating a full model copy per task.

## Current synthesis

[[ByteByteGo - How to Customize a Model to Learn New Tricks]] places PEFT after a capability test:
prompt when the behavior already exists, retrieve when knowledge changes, and fine-tune when a
behavior must recur without repeated instruction. LoRA rank is a capacity choice rather than a
quality guarantee; example ranks such as 8, 16, 32, and 64 are search points.

QLoRA reduces the frozen model's storage, commonly to 4 bits, but adapter computation, optimizer
state, activations, and runtime work remain at higher precision. Quantizing the base therefore does
not make training memory equal to raw weight bytes.

Deployment preserves another choice. Keeping adapters separate saves storage and enables switching;
merging produces a standalone model but duplicates the base across specializations. Either path still
requires held-out task evaluation and regression checks on capabilities the adaptation was not meant
to change.

## Sparse updates are not low-rank updates

[[Yingru Li - The Gradient Is a Covariance]] cites full-parameter evidence that RL fine-tuning
changes only **5–30%** of a model's parameters across seven algorithms and ten models. On-policy
distillation and SFT on near-policy data reportedly behave similarly. Li argues that which
coordinates *can* move is predictable before any reward is seen. The cited overlap is that the
top **1%** of coordinates by Fisher hold **47.40%** of the top 1% by gradient magnitude, versus
**1%** at random.

That is a different structural claim from LoRA's. Sparsity limits **how many coordinates**
change; low rank limits the **dimension** of the change. A product of two low-rank factors is
generally dense in the original coordinates. This is the vault's observation, not Li's.

The post does not test adapters, masked fine-tuning, or Fisher-selected parameter subsets. Its
empirical figures are secondhand, and they come from full-parameter post-training rather than
adapter training. A Fisher ranking is therefore a candidate rule for choosing what to tune, not
a demonstrated PEFT method.

[[Sid Black - Base Model Reversion]] measures the rank of a full post-training change directly. In
OLMo 3 7B, the difference between Instruct and its base needs rank **1,400–2,700** of 4,096 to
capture 90% of a typical matrix's squared Frobenius norm. A rank-16 approximation captures only
**2–6%**. Black says this "contradicts Morris's premise" that post-training is low-rank and so
reversible with a small LoRA. His rank-16 LoRA reversions undid essentially none of the change
(slightly negative in his table), while still closing about two thirds of the loss gap. That
separates two things this page tends to merge: a low-rank adapter can move a model's *predictions* a
long way without moving its *weights* toward any particular target. The result covers one model and
one post-training recipe (SFT, DPO and RL). The Li sparsity figures above concern which coordinates
move, not rank, so the two findings do not conflict.

## Adapter reuse is a deployment-memory strategy as well as a training strategy

[[ByteByteGo - How Apple Fits an LLM on Your iPhone]] describes task-specific **rank-16
LoRA adapters stored at 16 bits**, occupying tens of megabytes around one frozen on-device
base. Several features can therefore share base-weight storage instead of each loading a
separate full model.

This extends the separate-versus-merged choice above: adapter modularity can matter at
inference even after training is over. The base's low-bit representation and the adapter's
precision are different choices, and reduced checkpoint duplication does not eliminate
activations, KV cache, switching overhead, or task-quality evaluation. The source reports the
design, not a controlled comparison of adapter ranks or whole-device performance.

The reverse choice, merging an adapter so it is no longer reused, is a latency lever. In [[ByteByteGo - How Instacart Uses LLMs for Query Understanding]],
Instacart's LoRA-tuned Llama-3 8B query tagger started at "nearly 700 milliseconds on an A100 GPU"
against a target in "the low 100s of milliseconds". Merging the LoRA adapter into the base weights cut
latency "by about 30%". With an H100 upgrade the team reached "the 300-millisecond target". The article
does not reconcile 300 ms with the low-100s target. FP8 quantization saved "another 10%", but "recall
declined slightly", and the unquantized model was deployed. Separate adapters keep one base model
serving many tasks. A merged adapter gives that up for a single hot path. The figures are Instacart's,
relayed by ByteByteGo; the same tagger's teacher-student setup is on [[Knowledge Distillation]].

## A small update can be written instead of trained

[[Rikiya Takehi et al - Sparks of Weight-Space Programming]] reaches a parameter-efficient result
with no training at all. GPT-6 Astra edited Qwen3.5-0.8B with no gradients, optimizer state or
training data. It removed one loop direction from **64** MLP output columns in each of layers 15
and 19, which is **131,072** weights or **0.016%**. On a small control policy it changed **6,073**
of **171,664** weights (**3.5%**). In the vault's reading, the Qwen edit is both sparse and low-rank
in the sense of the section above: it touches few coordinates, and subtracting a single direction
is a rank-one change within them. Neither LoRA nor a Fisher ranking chose those coordinates; the
model reasoned about what the layers computed.

The authors argue that such small edits could "avoid the catastrophic forgetting that fine-tuning
often causes". The evidence is partial. Astra's own report says accuracy on outputs that finished
before the edit was unchanged, and IFEval also rose. Retention beyond those checks was not tested,
and the edit removed a failure rather than adding a skill. On a Gemma model that rarely loops, no
edit moved MATH-500 by more than about a point. This is a preliminary single-model blog result,
not a replacement for adapters when new behavior must be learned from data.

[[Linghua Zhang and Yunhe Li - Recursive Self-Editing - LLMs Program Their Own Weight Edits]] uses
LoRA as an edit format rather than a training method. Qwen3.8-27B writes programs that build
low-rank edits to itself from closed-form tools, such as truncated SVD, rank-one projections and
LoRA operators, with "no training or gradient tool". Each module edit is capped at rank **64** and
at a Frobenius norm of **0.1** of the current weight's. Accepted edits are merged in bf16 with FP32
accumulation, and each is stored as a program plus a low-rank tensor that a human can audit or
revert. Over five generations, four merged edits raised held-out math accuracy from **76.30%** to
**77.75%** (avg@4).

Operationally, a written edit then behaves like an adapter: small, versioned and revertible. The
paper does not show that written LoRA matches trained LoRA. It reports no gradient-trained LoRA at
the same rank and norm, no retained-capability tests outside math, and a single run.

## Stage-wise LoRA has a chat-template pitfall

[[astwei et al - Teaching Qwen Why]] trains each stage as a new LoRA adapter (rank **64**, alpha
**128**, all linear layers) that is merged into the model before the next stage begins. The Qwen 2.5
base checkpoint's chat-template special tokens have untrained, identical embedding rows, which made
fine-tuned models end replies with junk tokens; the fix was adding the embedding layer and output
head to the LoRA targets. The authors also list LoRA, which "is less comparable to full finetuning
on pretraining-style data like SDF than on SFT data", as one possible reason the stories effect
plateaued. That explanation is a hypothesis, not a tested result.

## One adapter per harness, and a concatenated merge when the updates are orthogonal

[[Hugging Face - Introducing Harness Adapters]] gives this page's interference question a measured
case. [[Hugging Face]] trained one LoRA adapter per coding-agent harness (pi, Hermes and OpenCode)
on a frozen Qwen3.8-27B; the training side is on [[Harness Optimization]]. Compared layer by layer,
the cosine similarity between any two of the weight updates was about **0.01-0.02**: "each adapter
pushed the model in a nearly orthogonal direction during training", which the authors call the best
case for merging. They concatenated the adapters along the rank dimension (PEFT's
`combination_type="cat"`), giving a rank-**96** adapter (3 × 32) that applies one weight w to the
sum of the three updates. Prior merging work finds that scaling each update below 1 works best, so
they compared three weights on Terminal-Bench 2.1. The plain sum (w = 1) over-applied the updates:
agents became very short (**13.4** tool calls per task against **49.2** for the base), Hermes peaked
at **62.8%**, and pi fell to **40.2%**, the base model's level. The average (⅓) diluted each update,
and **½** gave the best mean, **52.5%** against **43.3%** for the base.

The result separates two questions this page had run together. Low interference made a single merged
adapter possible: with thinking off it improved on the base model on all six harness-benchmark pairs
(mean **39.5%** to **49.0%**). It did not make the merge free. The harnesses' own adapters stayed
ahead on four of six pairs, by the most under pi (**64.0%** against **46.0%** on SWE-bench Pro), so
the authors advise using the specialist when only one harness is in use and thinking is off. The
orthogonality is measured; that it explains why the merge works is the authors' reading. The ½
weight was chosen on Terminal-Bench 2.1, so the authors call those numbers "slightly optimistic".
This complements the separate-versus-merged choice above: Apple and Instacart weigh keeping one
adapter apart from the base against merging it in, while here three adapters are merged with one
another into a single adapter.

## Averaging one run's checkpoints, and adapters that do not carry across effort levels

[[Hugging Face - Harness Adapters for All]] adds two adapter results. First, a merge within one run.
In a 300-step cyber-repair run, "Different checkpoints peaked on different benchmarks", so the authors
averaged the LoRA weights from steps 100, 200 and 300 (0.50·S300 + 0.35·S200 + 0.15·S100). The blend
lifted Patch-Eval "from 41.1% to 48.0%" and cwe-bench from 7.6% to 10.3%. The pooled lift is +4.8
points (`p < 0.0001`), but cwe-bench alone "remains within noise (`p = 0.12`)". The checkpoints were
chosen after seeing held-out peaks, and the post does not say the blend weights were fixed on
separate data, so the blend was evaluated on the benchmarks whose peaks motivated it.

Second, an adapter is specific to the effort level it was trained at. A Qwen4-35B-A3B adapter trained
at `xhigh` scored below the base model at the same lower effort: "−10.6 points on Terminal-Bench 2.1
at `high`, −17.6 points on SWE-bench Pro at `low`". The authors explain that it "learned to compress long `xhigh`
reasoning traces". Effort therefore joins harness as a dimension an adapter is fitted to (see
[[Reasoning Effort Control]]). The results are first-party.

## A hosted LoRA, distilled through sampling and exported to a laptop

[[Nikhil - Playing with Inkling-2-Mini]] shows the full life of a small LoRA outside a lab.
- **Training.** The author trained on **619** rough-notes-to-tweet pairs through
  [[Thinking Machines]]' Tinker API. The original author's adapter could be sampled but not
  downloaded. So he kept the **567** sampled drafts that passed a slop checker and trained **2** more
  passes on them mixed with the real tweets, an informal distillation from a closed checkpoint.
- **Deployment.** The "about 1.4GB" adapter would not load in Ollama natively. It had to be merged
  into the base, converted to GGUF and quantized to Q8. This is the merge-for-deployment path noted
  above, forced by tooling rather than chosen.
- **Results.** **58** of **71** test tweets from unseen authors passed the checker, against **62**
  for the original. It "does sometimes make up facts", and it is good only at short text.

The evidence is anecdotal. The post refers only to "the checker", which in context is most likely
the slop checker used to filter the training data, so it is probably not an independent measure.
Compare the "tens of megabytes" adapter size given in
[[Shashank Shekhar - The State of Post-Training Systems]] (and for Apple's rank-16 adapters above).
That post also relays Thinking Machines' claim that LoRA on all layers at about **10×** the learning
rate matches full fine-tuning, which it says Hugging Face replicated.

## Motion gains and reference fidelity

[[Alpha Signal - Singularity V3 for Motion and Dialogue]]

The Singularity V3 recipe separates reusing parameters from learning updates: it transplants selected
components of blocks 25–49 from a sibling checkpoint and targets particular attention projections for tuning. Copying
compatible quantized tensors avoids another rounding pass, but the report gives no trainable fraction or
evidence that the result came from an adapter alone.

## Train the missing graph rather than the temporal backbone

[[Alpha Signal - Graft Adds Graph Awareness to Frozen Time-Series Models]] reports that Graft keeps the time-series encoder and prediction head frozen. A trainable path
projects information from connected nodes into the forecast representation, and a gate controls the
correction. The fit can therefore learn relationships between stations without updating the entire
forecaster.

The frozen path still runs. The article reports lower GPU memory use than full fine-tuning but gives
no memory figures. Its 27.6% error reduction is a single PEMS-BAY comparison with no clear baseline
or horizon, not a typical saving across datasets.

## Open questions

- How should adapter rank and target modules be selected under a fixed data and compute budget?
- When do multiple adapters interfere enough to justify a merged or fully fine-tuned model?
- Which retained-capability tests best detect catastrophic specialization?
- Could a Fisher ranking computed on the model's own samples choose target modules or sparse
  parameter subsets as well as rank and module heuristics do?
- Can reasoned, data-free weight edits add behavior, or only remove failures that a short
  fine-tune would also fix, and how do they compare on retained capability?
  The first self-editing loop reports small held-out math gains but no comparison with a trained
  LoRA at the same rank.
- Hugging Face's three harness adapters were nearly orthogonal (cosine about 0.01-0.02), yet after
  merging the specialists still led on four of six pairs. Does weight-space cosine predict how much
  a merge loses, or does the loss come mainly from the shared scaling weight?
- Why would one Tinker LoRA adapter be "about 1.4GB" when the service's adapters are described as
  "tens of megabytes"? Rank, target modules or save format could explain it; neither source says.

## Related pages

- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
- [[Apple]]
- [[On-Device Reasoning]]
- [[Yingru Li - The Gradient Is a Covariance]]
- [[Reinforcement Learning]]
- [[Rikiya Takehi et al - Sparks of Weight-Space Programming]]
- [[Mechanistic Interpretability]]

- [[LLM Training Pipeline]]
- [[Model Quantization and Efficiency]]
- [[Knowledge Distillation]]
- [[Direct Preference Optimization]]
- [[ByteByteGo - How to Customize a Model to Learn New Tricks]]
- [[astwei et al - Teaching Qwen Why]]
- [[ByteByteGo - How Instacart Uses LLMs for Query Understanding]]
- [[Weight-Space Programming]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Hugging Face]]
- [[Harness Optimization]]
- [[Qwen]]
- [[Linghua Zhang and Yunhe Li - Recursive Self-Editing - LLMs Program Their Own Weight Edits]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
- [[Thinking Machines]]
- [[Open Model Ecosystems]]
- [[Hugging Face - Harness Adapters for All]]
- [[Reasoning Effort Control]]
- [[Sid Black - Base Model Reversion]]
- [[Alpha Signal - Graft Adds Graph Awareness to Frozen Time-Series Models]]
