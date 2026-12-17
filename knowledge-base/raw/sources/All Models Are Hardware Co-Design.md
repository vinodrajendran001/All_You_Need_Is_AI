---
title: "All Models Are Hardware Co-Design"
source: "https://ianbarber.blog/2026/12/15/all-models-are-hardware-co-design/?utm_source=tldrai"
author:
  - "[[Ian]]"
published: 2026-12-15
created: 2026-12-17
description: "There has been a lot of chatter about how frontier models are eroding hardware moats, but that significantly underestimates the compounding benefit of being the hardware researchers train on. Agents have made kernels increasingly portable, but creating a model does not happen in a vacuum."
tags:
  - "clippings"
---
There has been a lot of [chatter](https://finance.yahoo.com/technology/ai/articles/ai-written-chip-code-threatens-150743418.html?guccounter=1) about how frontier models are eroding hardware moats[^1], but that significantly underestimates the compounding benefit of being the hardware researchers train on. Agents have made kernels increasingly portable, but creating a model does not happen in a vacuum.

Sara Hooker, back in 2020, wrote about [the hardware lottery](https://hardwarelottery.github.io/):

> This essay introduces the term hardware lottery to describe when a research idea wins because it is suited to the available software and hardware and not because the idea is universally superior to alternative research directions.

Researchers have a lot more clout than in 2020, and these days they influence[^2] the decision of what hardware they get. The idea the research ideas succeed or fail *because of their match to the hardware* is no less true though.

Every model team is really tracking two curves: loss against *tokens*, and loss against *time*. Mostly, researchers are thinking about the first one: how can they reshape data, architecture, or optimization in order to help the model learn more effectively. But many of those changes are dependent on how fast you can execute them: the longer a training run takes, the fewer experiments you can do. So, if you have an idea it behooves you to try and implement it in a way the hardware is amenable to.

The number of tokens needed to validate something can be quite high. Nvidia and Red Hat had a paper recently, their [Mosaic NVFP4 study](https://arxiv.org/abs/2610.24343), about training in NVFP4. They moved the linear layers of Nemotron-H (an 8B param hybrid model) to FP4 and found the training run diverged at about 300B tokens. If you’d run, say, 100B tokens through the model you’d have got the answer quicker, just, you know, wrong.

The way I think about this is that most research baselines are pre-optimized. If regular attention trains in time `N`, then you can try out your fun attention variant at (say) `1.1N`, but definitely not at `4N`.

When the folks in the MRS team at Meta built [HSTU](https://arxiv.org/abs/2402.17152), their very good transformer-esque recommendations architecture, they needed a jagged attention implementation. Rather than define it in PyTorch (which would have been slow) they went straight to a custom Triton kernel. Porting that model onto different hardware was somewhat painful: it relied on areas where Hopper was strong, and it was hard to take advantage of the bespoke features of other accelerators. This became much easier when future model variants were intentionally [co-designed](https://arxiv.org/abs/2602.16986), such as with the [MI350X](https://arxiv.org/abs/2610.22230).

Hardware choices show up in model architectures in all kinds of ways. Right now, if you’re a Chinese lab building a frontier model, one of the architectural choices is whether to go with DeepSeek’s compressed attention recipe (MLA plus DSA), or a Moonshot-style linear attention approach (Kimi Delta Attention / Gated DeltaNet). If your chips have strong vector compute for gating and scan operations, KDA/GDN versus MLA+DSA is more of a taste decision. If you’re much heavier on matrix compute, it makes far more sense to stick to latent and sparse attention, and to go wider and shallower to cut overhead: [Xing4.1-Preview](https://arxiv.org/abs/2611.22115), from China Telecom’s (!) Xingchen AGI Lab, was trained on 8k Huawei Ascend 910Cs and made exactly those choices.

Similarly, Google’s [Ironwood TPU co-design guide](https://developers.googleblog.com/en/tpu-model-design-considerations-and-optimization-guide/) reshapes a Qwen3-30B MoE (not trained on TPU, natch) from 32 heads at 128 to 16 heads at 256. This gives much better utilization on the TPUs 256×256 tensor core. If you look at Gemma 4, which clearly was trained on TPU, its `head_dim` is 256.

DeepSeek’s brand new [v4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) was, unusually, trained on chips from both Nvidia and Huawei (the Ascend 950DT), and the mixed environment shows up in the number formats they use<sup><a href="#fn-0a490702-0217-423b-acd7-15ac2c7e9b3b">2</a></sup>. For their attention indexer they use MXFP4 (vs the Nvidia specific NVFP4), but for the KV cache quantization they used a very NVFP4-like format that is dequantized prior to attention. This means the chip can use the storage format without needing native matmul support for it.

The other day, researcher/Twitter influencer Will DePue [posted](https://unemploymentlabs.com/checkpoint-forensics) about how he identified which hardware was used to train different frontier models by looking at some abandoned embedding rows[^3]. Despite Blackwell chips being banned it seems like many of the big labs in China were using them.

Whether or not the software moat is eroding, when you give researchers the choice of hardware, even if requires smuggling it in (or, you know, renting them offshore), they’re still choosing Nvidia.

[^1]: Unless you want Fable to write you a Trainium kernel, in which case you’re out of luck.

[^2]: I mean, somewhat. I suspect the [World Labs](https://worldlabs.ai/blog/amd-announcement) folks wouldn’t get Vera Rubin, even if they wanted it a lot.

[^3]: This was actually in all the checkpoints, to be fair. I presume they have even been in this mixed training environment since v4, or they have been preparing for it.

[^4]: These embeddings are pretty useless, but they may still be there on purpose. Labs will keep in a certain number of “dead” tokens during training as placeholders special tokens, so you can add more tool call or modality tokens without having to retrain your base model. Because they aren’t trained they preserve their init pattern, which can be mapped back to SM count! For a solid replication see [Bojie Li](https://01.me/2026/11/checkpoint-forensics/).