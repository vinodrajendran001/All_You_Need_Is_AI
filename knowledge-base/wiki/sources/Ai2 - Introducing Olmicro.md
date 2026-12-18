---
type: source-summary
created: 2026-12-04
updated: 2026-12-18
source_id: src-2026-11-30-ai2-olmicro
source_title: "Introducing Olmicro: Small, efficient hybrid models built in the open"
source_author: "Ai2"
source_url: "https://allenai.org/blog/olmicro"
tags:
  - source/summary
  - small-language-models
  - hybrid-architecture
  - linear-attention
  - open-models
  - kv-cache
source_ids:
  - src-2026-11-30-ai2-olmicro
status: active
---

# Introducing Olmicro: Small, efficient hybrid models built in the open

## Summary

Ai2 releases **Olmicro**, a suite of five fully open base language models at **275M, 450M, 810M,
1.4B and 2.7B** parameters. The release includes the models, intermediate checkpoints, training data,
code and evaluation results. Ai2 frames it as an update of Pythia's idea, one recipe across several
sizes so that researchers can study how models learn, for a newer generation of models. It notes
that Pythia's largest model "scores around chance on MMLU" and supports only **2,048** tokens of
context.

All five models are hybrids: **80%** recurrent Gated DeltaNet layers and **20%** full-attention
layers. They repeat a block of four Gated DeltaNet layers and one attention layer, and they use no
positional encodings. Ai2 argues that the design cuts long-context memory, simplifies context
extension, and gives post-training experiments a cheap starting point. Every result in the post is
first-party.

## Key claims

### Architecture and recipe

- **A 4:1 ratio.** Olmicro raises its predecessor Olmo Hybrid's ratio of Gated DeltaNet to
  full-attention layers "from 3:1 to 4:1", so "only one in five layers requires a growing KV cache".
  The post gives no ablation showing why 4:1 beats 3:1.
- **No positional encodings.** Recurrent layers process tokens in sequence, so Ai2 drops explicit
  positional encodings such as RoPE. Ai2 argues that this means nothing needs rescaling when the
  context is extended, and the architecture stays the same across all three training stages.
- **A three-stage recipe** shared by all sizes:
  - pretraining on **423 billion to 5.07 trillion** tokens, depending on size
  - mid-training on **100 billion** curated tokens
  - long-context extension on another **100 billion** tokens, reaching a **64k** context
- **Cost.** Pretraining the 275M takes "about a day on a single eight-GPU NVIDIA B300 node". The
  2.7B takes about a week on **16** such nodes.
- **Checkpoints.** Ai2 releases **1,707** intermediate checkpoints, saved every **1,000** steps (every
  **5,000** during long-context extension for models smaller than 2.7B).

### Base-model results (first-party)

- Olmicro was evaluated alongside **37** other open base models on OlmoBaseEval, Ai2's own suite.
- Olmicro 2.7B averages **56.5** across the five task clusters, against **56.7** for SmolLM3 3B, on
  **5.27 trillion** training tokens versus **11.2 trillion**. In Ai2's compute estimate for
  non-distilled models with published token counts, "only Falcon-H1 scored higher" at a similar
  budget.
- A log-linear fit to the four smaller models predicts the 2.7B's score "to within 0.3 points".
  The chart runs from **27.4** at 275M to **56.5** at 2.7B.
- Generative QA (DROP, SQuAD, CoQA and others): 2.7B scores **68.6**, against **67.8** for SmolLM3 3B
  and **64.5** for Qwen2.5 3B. Ai2 concedes that Olmicro "trails some base models trained with a
  greater emphasis on math and code".

### Long-context memory

- At **65,536** tokens, Ai2 *estimates* that the 2.7B needs **1.55 GiB** of context memory. That
  compares with **7.50 GiB** for an equivalent all-attention model, **4.50 GiB** for SmolLM3 3B and
  **7.00 GiB** for Llama 3.2 3B. A figure labels this "79% less", and the prose says "roughly a
  fifth". At that length the context memory is smaller than the weights.
- At **32,768** tokens, Qwen3.5, Gemma 4 and Granite 4.0 H "achieve higher aggregate long-context
  scores at similar or lower memory costs". Olmicro 2.7B beats Qwen3.5 4B and Gemma 4 E4B on
  long-document QA and in-context learning.

### Post-training as a testbed

- **RL straight from the base.** RL with rewards for correct math answers, and no instruction
  tuning, "at least doubled" MATH-500 accuracy at every size within **400** steps.
  - Olmicro 2.7B went from **37.4%** to **77.3%** on MATH-500, and from **1.5%** to **14.5%** pass@1
    on AIME 2026.
  - Runs for models up to 1.4B took "under seven hours on a single GPU node".
  - The figure caption adds three caveats. It shows the best run per size. The 275M and 450M runs
    filter constant-reward groups. Prompt pools differ across sizes.
- **SFT.** After SFT on Dolci 3 Think SFT, the 2.7B reaches **35%** on AIME 2026, against **38.9%**
  for Qwen3.5 4B. The 810M beats the 1.4B on several math benchmarks, an exception to the
  size trend that Ai2 does not explain.

## Why it matters

Olmicro adds the vault's first shipped **4:1** hybrid. The ratios recorded so far are 3:1, in Qwen3.8
and in Kimi K3's macrocycles. Olmicro also comes with something those entries lacked: checkpoints and
data that would let an outsider measure the ratio question. The memory figures turn the hybrid argument into one concrete number: one KV-carrying
layer in five. The RL results show that a small open base can serve as a post-training
testbed; for models up to 1.4B, runs took under seven hours on one node.

## Tensions / open questions

- Like Qwen3.8's 3:1, the 4:1 ratio is one lab's choice with no published ablation curve. The post
  says Olmo Hybrid used 3:1 but does not say what moving to 4:1 cost or gained.
- The memory numbers are estimates, and against newer hybrid or sliding-window models Olmicro is
  behind on aggregate long-context scores at similar or lower memory.
- The RL results show the best run per size, with filtering and prompt pools that differ by size.
  They are not a controlled scaling comparison.
- Every result is first-party, run by Ai2; the base-model scores use Ai2's own OlmoBaseEval
  suite.

## Affected pages

- [[Linear Attention and Recurrent Memory]]
- [[KV Cache]]
- [[Small Language Models]]
- [[Open Model Ecosystems]]
- [[Ai2]] (proposed entity)
- [[Scaling Laws]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Olmicro Small, efficient hybrid models built in the open]]

## Citations

- Canonical URL: <https://allenai.org/blog/olmicro>
- Published by Ai2 on November 30, 2026; captured December 3, 2026. The capture names no individual
  author. The post links a technical report, which was not ingested here.
- Ai2 says this is the first of four releases in its "Beyond the Model" series.

## Related pages

- [[Linear Attention and Recurrent Memory]]
- [[KV Cache]]
- [[Small Language Models]]
- [[Open Model Ecosystems]]
- [[Group Relative Policy Optimization]]
- [[LLM Training Pipeline]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Qwen]]
