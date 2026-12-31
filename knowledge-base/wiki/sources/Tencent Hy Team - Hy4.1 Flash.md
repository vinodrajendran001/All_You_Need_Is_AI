---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-30-tencent-hy-hy4-1-flash
source_title: "Tencent-Hunyuan/Hy4.1-flash"
source_author: "Tencent Hy Team"
source_url: "https://github.com/Tencent-Hunyuan/Hy4.1-flash"
tags:
  - source/summary
  - open-weights
  - mixture-of-experts
  - sparse-attention
  - speculative-decoding
  - multimodal
source_ids:
  - src-2026-12-30-tencent-hy-hy4-1-flash
status: active
---

# Tencent Hy Team - Hy4.1 Flash

## Summary

This is the GitHub README for **Hy4.1 flash**, an open-weight model from Tencent's Hy team (the
repository sits under Tencent-Hunyuan). It reads as a model card: an architecture table, base-model
benchmarks, a few claims about the post-trained model, and deployment recipes. Every figure is the
developer's own.

The README describes the model as "our most cost-effective Hy model to date, featuring 220B total
parameters (including 64B Engram parameters) with just 12B active parameters per token". It "natively
accepts text and image inputs, generates text, and supports a context window of up to 1M tokens".

Three changes from Hy4 carry the design:

- attention that mixes selected positions with a short sliding window;
- a narrower mixture-of-experts computation (LatentMoE);
- a large n-gram lookup table (Engram).

A built-in drafter, DFly2.1, reuses the main model's attention cache for speculative decoding.

## Key claims

### Size and layout

- The parameter table splits the headline count:
  - "Total Parameters (excluding Engram, ViT, and DFly2.1)" are 155.5B;
  - Engram 63.5B, ViT 0.43B and DFly2.1 0.85B;
  - activated parameters per token are "Text 11.3B + Vision 0.43B".
- On my arithmetic the four parts sum to 220.28B and the active figures to 11.73B.
- The "42-layer language backbone consists of one dense feed-forward layer and 41 MoE layers". It uses
  "identity Hyper-Connections (iHC)" with "4 residual streams".
- The vision encoder is "adapted from SigLIP2-So400m-Patch16-Res512" and joins the backbone "through
  an MLP projector".
- The context length is "1M (1,048,576 tokens)".

### Three architecture changes

- **Hybrid attention.** "Sparse attention (IndexPool) and sliding-window attention (SWA) are
  interleaved at a 1:3 ratio."
  - The layer pattern is "2 × Sparse → 10 × (3 × SWA → Sparse)": 12 sparse and 30 SWA layers.
  - All layers use "Multi-head Latent Attention (MLA)".
  - Sparse layers select "Up to 2,048 tokens via group-level selection". SWA layers use a
    "512-token causal window (511 preceding + current)".
  - On my arithmetic, 2,048 tokens is about 0.2% of the full context.
- **LatentMoE.** "Routed experts operate in a lower-dimensional latent space. Each token activates 16
  of 512 routed experts, alongside one shared expert." The MoE latent dimension is 1,536, against a
  hidden size of 3,072.
- **Engram.** "The backbone is augmented with learned bigram and trigram representations, retrieved
  via multi-head hash lookups."
  - It sits at backbone layers "1, 11, 21, 31", with 8 hash heads per n-gram order.
  - Each head has a "Hash Vocabulary Size" of 10.3M, and each order has "768 (8 heads × 96
    dimensions)".
  - "Embedding Table Parameters" are 63.4B.
  - My arithmetic: 4 layers × 2 orders × 8 heads × 10.3M × 96 ≈ 63.3B. That is close to the table
    figure and suggests a separate table at each of the four layers, which the README does not state.

### Base-model results

- A few-shot table compares "Hy4.1 flash Base" with Hy4 Base, Hy3 preview Base,
  DeepSeek-V4-flash-Base and DeepSeek-V4-Pro-Base. "Bold marks the highest available numerical score
  in each row".
- Hy4 Base, the flagship's base, holds the bold in most rows. Hy4.1 flash Base holds it in none.
- Against DeepSeek-V4-flash-Base, Hy4.1 flash Base is mixed:
  - MMLU 88.7 against 89.7;
  - SuperGPQA 57.8 against 52.5;
  - SimpleQA 37.5 against 31.3;
  - U-MATH 69.8 against 57.4;
  - MBPP-plus 73.7 against 76.8. Its MBPP-plus score is the lowest in that row.
- The README adds a bold disclaimer: "Because our base model was exposed to a large amount of
  synthetic instruction data during mid-training, it occasionally fails to follow the expected
  answer format in few-shot evaluations, which may distort the scores."
- A bits-per-byte chart on "internal code & agent validation" is captured only as an image.

### Post-trained model

- "With scaled-up post-training, Hy4.1 flash delivers major gains in knowledge work, frontend
  development, and computer use."
  - Knowledge work: the team brought "the WorkBuddy Harness into the RL loop".
  - Frontend: the model "outperforms Hy4 on SVGs, 2D animations, Code2Img, and visual design".
  - Neither claim has a number in the text; the knowledge-work chart is an image.
- Computer use: "It achieves a 74.9% task success rate on OSWorld 2.1, up 6.8 points from Hy4 flash".
  The README adds that "multi-app coordination and specialized professional workflows remain active
  areas of improvement".
- The team is also shipping a Hy4 update "that reduces overthinking and improves token efficiency".
- "Hy4.1 flash is priced the same as Hy4 flash, and Hy4 pricing is unchanged."
- `reasoning_effort` takes `"high"` (the default, thinking on) or `"no_think"`. The recommended
  sampling is `temperature=0.9`, `top_p=1.0`.

### DFly2.1 drafter

- DFly2.1 is "a built-in 5-layer drafter" of 0.85B parameters. It is "trained with AngelSpec".
- It is "built directly on the target model's **Top-k Sparse KV**". Each draft layer shares the KV
  cache ("KV Share") and "the compressed indexer's selection of up to 2,048 positions" ("Index
  Share") with its matching sparse layer. Three claimed advantages follow:
  - "**Constant cost**: each draft token attends to at most ~2K keys, regardless of context length."
  - "**Zero extra KV memory**: no separate KV cache is maintained for the drafter."
  - "**PD-disaggregation ready**: not involved in prefill; the prefill-to-decode transfer adds only
    one last-layer hidden state."
- The vLLM recipe sets `"num_speculative_tokens":7`. The SGLang recipe sets
  `--speculative-dfly-block-size 8`.

### Release

- "We release **Hy4.1 flash** and **Hy4.1 flash-INT4** as open-weight models" on Hugging Face,
  ModelScope and AtomGit. The header also links a GGUF build under AngelSlim.
- The model "is released under the **Tencent Hy License**"; the capture does not include its terms.
- Transformers support "will be merged into the `transformers` main branch soon". Until then the
  README installs from pull request 50903.
- Both serving recipes run the INT4 checkpoint across eight-way tensor parallelism.

## Why it matters

- **Parameter accounting.** Hy4.1 flash adds another data point to the accounting problem on
  [[Mixture of Experts]]. Its 220B headline includes a 63.5B lookup table, about 29% of the total on
  my arithmetic. The 155.5B "Total Parameters" row leaves that table out. DeepSeek's 1214 package
  likewise counts its Engram table outside the backbone.
- **Attention.** For [[Sparse Attention]], it combines two selection styles that page lists
  separately, fixed windows and indexer selection, in one released model. Its 2,048-token selection budget
  matches the figure recorded for Qwen4's sparse layer.
- **Drafting.** For [[Speculative Decoding]], DFly2.1 claims a long-context drafter with no private
  cache. That is the cost the vault warns a drafter can reintroduce.
- **Release.** It joins [[Open Model Ecosystems]] with an INT4 checkpoint and a GGUF build, under a
  custom licence.

## Tensions / open questions

- **The Engram count appears three ways:** "64B" in the introduction, 63.5B as "Engram
  Parameters" and 63.4B as "Embedding Table Parameters". The README does not explain the 0.1B gap.
- **"Total" means two things.** "220B total parameters" and a table row labelled "Total
  Parameters" of 155.5B are different quantities. "12B active" is presumably 11.3B text plus 0.43B
  vision, rounded; the README does not say so.
- **The headline ratio is for the repeating unit.** "1:3" describes the repeating unit. Across the
  backbone the count is 12 sparse to 30 SWA layers.
- **The base table does not favour the release.**
  - Hy4.1 flash Base leads no row. On several it trails Hy3 preview Base, for example MBPP-plus
    73.7 against 77.4.
  - Hy4 flash's base is not in the table.
  - The disclaimer says mid-training data "may distort the scores".
  - Text rows "use the accuracy metric reported by our evaluation suite".
- **Post-training gains are mostly unquantified.** OSWorld 2.1 is the only post-training figure in
  the text. WorkBuddy, the harness used in RL, is also where computer use "is now available".
- **DFly2.1 comes without speed figures.** The README gives no acceptance rate or speedup.
  - "Constant cost" bounds the keys each draft token reads, not the drafter's full cost.
  - "Zero extra KV memory" still leaves 0.85B parameters of drafter weights.
- **Some release facts are missing.** The licence terms, the hardware and the memory behind the
  eight-way recipes are not in the capture, and Transformers support was not yet merged.

## Affected pages

- [[Mixture of Experts]]
- [[Sparse Attention]]
- [[Speculative Decoding]]
- [[Open Model Ecosystems]]

## Raw capture

- [[knowledge-base/raw/sources/Tencent-HunyuanHy4.1-flash]]

## Citations

- Canonical URL: <https://github.com/Tencent-Hunyuan/Hy4.1-flash>. The captured link carried a
  `utm_source=tldrai` parameter, removed here.
- Author: the capture's author field is empty. The README ends "Hy4.1 flash is developed by the Tencent
  Hy Team."
- Date: the capture has no published date. The source ID uses the capture's created date,
  December 30, 2026.

## Related pages

- [[Alpha Signal - Unsloth Runs DeepSeek Flash 1214 From SSD]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Aleksandr Samarin - Speculative Decoding - The Art of Guessing Well]]
- [[inclusionAI - Open-sourcing Ling-3.3-flash]]
- [[Mixture of Experts]]
- [[Sparse Attention]]
- [[Speculative Decoding]]
- [[Open Model Ecosystems]]
- [[KV Cache]]
- [[Computer Use Agents]]
- [[DeepSeek]]
