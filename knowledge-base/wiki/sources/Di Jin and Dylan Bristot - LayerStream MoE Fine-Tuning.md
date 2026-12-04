---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-11-25-nebius-layerstream
source_title: "LayerStream: faster MoE fine-tuning on fewer or cheaper GPUs"
source_author: "Di Jin and Dylan Bristot (Nebius)"
source_url: "https://nebius.com/blog/posts/layerstream-moe-fine-tuning"
tags:
  - source/summary
  - mixture-of-experts
  - fine-tuning
  - training-systems
  - memory-offload
source_ids:
  - src-2026-11-25-nebius-layerstream
status: active
---

# LayerStream: faster MoE fine-tuning on fewer or cheaper GPUs

## Summary

Nebius describes **LayerStream**, its in-house training engine for full fine-tuning of large
[[Mixture of Experts|mixture-of-experts]] models. The problem it targets is that a sparse model
still has to hold training state for every parameter, so the job ends up sized by memory, not
compute. LayerStream keeps optimizer state and saved activations in **host memory**. It streams
each layer's working state through the GPU only while that layer runs.

The post benchmarks three open MoE models against Nebius's own tuned Megatron-LM-based trainer. It
reports **1.08× to 3.15×** throughput and **56% to 80%** lower GPU cost per token. It is a vendor
post that ends in a sales call to action, which is excluded here. Its own caveats are unusually
explicit, and they are preserved below.

## Key claims

### Why sparse models still need so much memory

- Under "the conventional layout used for our memory estimate", weights, gradients, a full-precision
  copy and optimizer state take "about 18 bytes per parameter".
- A **313-billion**-parameter model therefore needs "about 5.6 TB before accounting for
  activations".
- Spreading that state over more GPUs makes it fit, but can increase communication and cost; when
  experts sit on other nodes, tokens cross the network to reach them.

### Four techniques, plus kernels

1. **Layer-at-a-time state.** Optimizer running averages live in host memory and visit the GPU only
   for their layer's update. "The 16-bit working weights exist only for the layer being computed."
   Gradients are freed after use. (In the B300 configuration shown, master weights stay on the
   GPU.)
2. **In-pass updates.** Each layer's gradients are final once backward passes it, so the AdamW
   update is applied on the GPU right away, overlapped with the rest of the backward pass.
3. **Tokens stay local.** Tokens reach experts over intra-node links. Cross-node traffic "has a fixed
   size per layer, whatever the batch", and overlaps with compute.
4. **Reuse intermediate results.** Expensive forward results are kept rather than recomputed. Work
   is balanced across GPUs by modeled cost.

Kernels are tuned separately for each model and GPU, mainly attention and fused small operations.
On H100/H200, faster kernels are "a significant share" of the speed-up. On B300 the gains come from
fewer host-GPU copies, hidden communication and faster small kernels.

### Results (first-party, Nebius pricing)

Settings: full fine-tuning in BF16 on a **1,979**-conversation subset of LongAlign-10k, about
**25.8 million** tokens, contexts up to **32,768**.

| Model | Params / active | Experts |
| --- | --- | --- |
| Qwen3.8-Flash-Next | 177 B / 6.67 B | 512, 10 used |
| GLM-5.3-Flash | 313 B / 17.4 B | 288, 8 used |
| MiniMax-M3.1-Flash | 427 B / 23.5 B | 128, 4 used |

| Model | Baseline → LayerStream | Throughput | GPU cost/token | MFU |
| --- | --- | --- | --- | --- |
| Qwen3.8-Flash-Next | 16 H200 → 16 H200 | 3.15× | 68% lower | 5.2% → 16.3% |
| GLM-5.3-Flash | 24 B300 → 16 B300 | 2.97× | 78% lower | 5.3% → 23.2% |
| GLM-5.3-Flash | 24 B300 → 32 H100 | 3.1× | 80% lower | 5.3% → 27.5% |
| MiniMax-M3.1-Flash | 32 B300 → 32 H100 | 1.08× | 56% lower | 12.6% → 31.1% |

- **Qwen.** **60.7k** vs **19.2k** tokens/s; one pass takes **7.1** minutes instead of **22.4**.
- **GLM on fewer GPUs.** **76.2k** vs **25.7k** tokens/s. One B300 node delivers **80%** of the
  three-node baseline throughput at **0.41×** its GPU cost per token.
- **GLM on H100.** For the 25.8M-token workload this works out to about 5 minutes and USD 13, versus
  about 17 minutes and USD 64.
- **Extrapolation, not measured.** About USD 500 versus USD 2,460 per billion tokens. Nebius labels
  these "GPU-only estimates at the stated prices, not measured billion-token runs".
- **MFU caveat.** Part of the MFU gain on rows that move from B300 to H100 "comes from the H100's
  lower peak".
- **Prices.** Nebius on-demand rates dated November 16, 2026: H100 USD 4.50, H200 USD 5.40, B300
  USD 9.50 per GPU-hour.

### The GLM baseline is not controlled

The GLM throughput and cost baseline is a Megatron run from "the training phase of a
reinforcement-learning run on different data with an RL loss", with different batch sizes. Nebius
says to "treat them as configuration comparisons, not a controlled same-data measurement".

### Loss parity on matched data

The matched-data check trained GLM-5.3-Flash for one epoch (**25.8 million** tokens, **18** steps)
on identical packs.

- **Loss.** From the first update on, the two trainers stay within **0.003** of each other. Before
  it they differ by at most **0.005**, from forward kernels alone.
- **Optimizer precision.** With 16-bit optimizer state, LayerStream stays within **0.0022** of
  Megatron with 32-bit state. With 32-bit state, its AdamW update performs the same operations in
  the same order as PyTorch's reference AdamW, "so every updated weight is bit-identical".
- **Step time.** A separate timing run on the same 16 B300 measured **32** s per step against
  **126** s, "about 3.9× longer". Megatron's CPU optimizer had 12 threads per rank.
- **Limits.** All runs train without gradient clipping. Updating layers before the global gradient
  norm exists means "exact global gradient clipping is not supported". The checks "do not establish
  equivalent downstream task quality or convergence over longer training runs".

## Why it matters

LayerStream treats MoE fine-tuning as a memory-placement problem rather than a sharding problem. It
offloads optimizer state to the host and keeps expert traffic inside a node, so a model can fit on
fewer, older or cheaper GPUs. That bears on the vault's account of the expert-parallel placement
rule in [[Distributed Training Parallelism]], and on the economics of post-training open MoE models.

## Tensions / open questions

- **18 vs 16 bytes.** The vault's standard figure for mixed-precision Adam is **16** bytes per
  parameter. Nebius's **18** comes from its own "conventional layout"; the source does not give the
  breakdown.
- **No gradient clipping.** Exact global clipping is impossible under in-pass updates. Whether
  long runs tolerate this is untested.
- **Weak baselines.** The baseline MFUs (**5.2%-12.6%**) are low, so part of the speed-up may
  reflect a weak baseline as much as the design. The headline GLM figures inherit the
  different-data baseline.
- **Prior work.** The core idea is credited to NexTron from Physion Labs. The post gives no
  comparison with other offload trainers.

## Affected pages

- [[Mixture of Experts]]
- [[Distributed Training Parallelism]]

## Raw capture

- [[knowledge-base/raw/sources/LayerStream faster MoE fine-tuning on fewer or cheaper GPUs]]

## Citations

- Canonical URL: <https://nebius.com/blog/posts/layerstream-moe-fine-tuning>. The captured link
  carried a `utm_source=tldrai` parameter, removed here.
- By Di Jin (VP, AI Training at Nebius) and Dylan Bristot (Product Marketing, Token Factory). The
  post was published November 25, 2026 and captured November 28, 2026.
- The source ID uses the publisher slug, `nebius`, because the post has two authors.
- Excluded: the "Discuss your training workload with Nebius" sales section.

## Related pages

- [[Mixture of Experts]]
- [[Distributed Training Parallelism]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Xuewen Yang - Parallelism for LLM Training, with Numbers You Can Check by Hand]]
- [[Neural Network Fundamentals]]
- [[Low-Precision Training]]
- [[Z.ai]]
- [[Qwen]]
