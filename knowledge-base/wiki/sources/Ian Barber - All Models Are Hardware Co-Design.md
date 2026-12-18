---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-15-ian-barber-hardware-co-design
source_title: "All Models Are Hardware Co-Design"
source_author: "Ian Barber"
source_url: "https://ianbarber.blog/2026/12/15/all-models-are-hardware-co-design/"
tags:
  - source/summary
  - hardware
  - accelerators
  - model-architecture
  - low-precision
source_ids:
  - src-2026-12-15-ian-barber-hardware-co-design
status: active
---

# All Models Are Hardware Co-Design

## Summary

Ian Barber argues that the talk of frontier models "eroding hardware moats" misses a compounding
advantage: being "the hardware researchers train on". Agents "have made kernels increasingly
portable, but creating a model does not happen in a vacuum." Model teams iterate against the speed of
the hardware they have, so architectures end up fitted to that hardware. He takes Sara Hooker's 2020
"hardware lottery" as the frame and gives examples from NVIDIA, Meta, Chinese labs, Google and
DeepSeek. He ends by citing Will DePue's checkpoint forensics: researchers, given the choice, "are
still choosing Nvidia." This is a short opinion post. It reports no experiments of its own, and every
example rests on a linked paper, guide or model release.

## Key claims

### Two curves, and the baseline is already optimized

"Every model team is really tracking two curves: loss against *tokens*, and loss against *time*."
Changes to data, architecture or optimization are tried at whatever speed the hardware allows, so
"the longer a training run takes, the fewer experiments you can do." In his phrasing, "most research
baselines are pre-optimized": if regular attention trains in time `N`, "you can try out your fun
attention variant at (say) `1.1N`, but definitely not at `4N`."

### Validation needs many tokens

He cites Nvidia and Red Hat's Mosaic NVFP4 study. It moved the linear layers of Nemotron-H ("an 8B
param hybrid model") to FP4, and the training run "diverged at about 300B tokens". "If you'd run,
say, 100B tokens through the model you'd have got the answer quicker, just, you know, wrong." Slow
hardware makes long validation runs harder to afford.

### Architecture follows the chip

- **Meta HSTU.** Meta's MRS team wrote HSTU's jagged attention as a custom Triton kernel instead of in
  PyTorch. Porting it to other hardware "was somewhat painful" because "it relied on areas where
  Hopper was strong". Porting got easier when later variants were co-designed, for example with the
  MI350X.
- **Chinese labs' attention choice.** The choice is DeepSeek-style MLA plus DSA or Moonshot-style
  linear attention (Kimi Delta Attention / Gated DeltaNet). With strong vector compute, the choice "is
  more of a taste decision". On chips heavier on matrix compute it "makes far more sense to stick to
  latent and sparse attention, and to go wider and shallower". Xing4.1-Preview, from China Telecom's
  Xingchen AGI Lab, "was trained on 8k Huawei Ascend 910Cs" and made those choices.
- **TPU head dimension.** Google's Ironwood co-design guide reshapes a Qwen3-30B MoE "from 32 heads at
  128 to 16 heads at 256" for better use of the TPU's 256×256 tensor core. Gemma 4, "which clearly was
  trained on TPU", has `head_dim` 256. This is Barber's inference from the config.
- **DeepSeek's number formats.** He describes v4.1-Flash-1214 as "unusually, trained on chips from
  both Nvidia and Huawei (the Ascend 950DT)". The attention indexer uses MXFP4 rather than "the Nvidia
  specific NVFP4". KV-cache quantization uses "a very NVFP4-like format that is dequantized prior to
  attention", so a chip can use the storage format "without needing native matmul support for it."

### The forensic coda

He cites DePue's identification of training hardware "by looking at some abandoned embedding rows".
A footnote explains that labs keep untrained "dead" placeholder tokens so they can add tool-call or
modality tokens later. Because those rows "aren't trained they preserve their init pattern, which can
be mapped back to SM count". He points to a replication by Bojie Li. His conclusion: "even if requires
smuggling it in (or, you know, renting them offshore), they're still choosing Nvidia." A footnote adds
that you're "out of luck" if you want Fable to write you a Trainium kernel.

## Why it matters

The post points to a moat that kernel portability does not touch: the architecture itself.
[[Accelerator Software Externalization]] and [[AI-Generated Kernels]] track whether agents make
non-NVIDIA kernels cheap. Barber argues that even cheap kernels leave a model designed around its
training hardware's tile shapes, vector/matrix balance and number formats. That fits the vault's
existing note that tile geometry constrains architecture, in [[AI Accelerator Architecture]] and
[[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]. It adds the training-side version:
which experiments are cheap enough to run. The Mosaic divergence point is a concrete data point for
[[Low-Precision Training]]. The DeepSeek format split speaks directly to an open question on
[[DeepSeek]].

## Tensions / open questions

- **Footnote numbering in the capture does not line up.** The DeepSeek paragraph carries an inline
  "2" whose content appears as footnote 3 ("mixed training environment since v4"). The DePue
  paragraph's "[^3]" matches the content of footnote 4 (dead tokens and SM count). This summary pairs
  them by content.
- **Conflict with the vault's forensic record.** Barber presumes DeepSeek has been in "this mixed
  training environment since v4". [[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]]
  reports that "No signature was found in DeepSeek-V4.1-Flash 'despite an exhaustive search'", and
  that the forensics identify the *initialization* hardware, not the training hardware. Barber's
  "trained on" wording goes further than the report.
- "Abandoned embedding rows" and the placeholder-token explanation are Barber's reading. The vault's
  [[Checkpoint Forensics]] describes initialization layout and has not yet recorded the dead-token
  account or the Bojie Li replication.
- The Mosaic study, the Ironwood guide and the Xing4.1 paper are all secondhand here. The post gives
  no time-to-train or utilization numbers for any of the reshaped models.
- Mixed-vendor training, if accurate, works against the conclusion "they're still choosing Nvidia".
  Barber does not reconcile the two.

## Affected pages

- [[Accelerator Software Externalization]]
- [[AI Accelerator Architecture]]
- [[Low-Precision Training]]
- [[Checkpoint Forensics]]
- [[DeepSeek]]
- [[NVIDIA]]

## Raw capture

- [[knowledge-base/raw/sources/All Models Are Hardware Co-Design]]

## Citations

- Canonical URL: <https://ianbarber.blog/2026/12/15/all-models-are-hardware-co-design/>
- By Ian Barber on ianbarber.blog, published December 15, 2026; captured December 17, 2026. The
  capture's author field reads only "Ian"; the surname comes from the blog's domain. The captured link
  carried a `utm_source` parameter, removed here.
- Linked works relayed but not in the vault: Sara Hooker's "The Hardware Lottery" (2020), the Mosaic
  NVFP4 study (arXiv 2610.24343), Meta's HSTU (arXiv 2402.17152), Xing4.1-Preview (arXiv 2611.22115),
  Google's TPU model design guide, and Bojie Li's replication.

## Related pages

- [[Accelerator Software Externalization]]
- [[AI Accelerator Architecture]]
- [[AI-Generated Kernels]]
- [[Low-Precision Training]]
- [[Checkpoint Forensics]]
- [[Sparse Attention]]
- [[Linear Attention and Recurrent Memory]]
- [[DeepSeek]]
- [[NVIDIA]]
- [[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]]
- [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
- [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]
