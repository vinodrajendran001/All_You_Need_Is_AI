---
type: source-summary
created: 2026-12-11
updated: 2026-12-18
source_id: src-2026-12-08-weightspacelabs-theta
source_title: "Introducing Theta"
source_author: "Boris Knyazev, Urban Lutz, Damian Falk, David Jin, Aron Asefaw, Léo Meynent, Moritz Grävinghoff, Tobias Ettling, Konstantinos Tzevelekakis, Rico Städeli, Damian Borth (Weight Space Labs)"
source_url: "https://weightspacelabs.ai/theta/"
tags:
  - source/summary
  - weight-space
  - foundation-models
  - neural-networks
source_ids:
  - src-2026-12-08-weightspacelabs-theta
status: active
---

# Introducing Theta

## Summary

Weight Space Labs introduces **Theta**, which it calls "the first foundation model of neural
networks": a transformer autoencoder of up to **3B** parameters, trained without labels on
**50,000** open-weight models curated from more than **3.2 million** models on Hugging Face. It
compresses an arbitrary network's weights into a latent space in which, the authors say, you can
"**read and optimize**, as well as potentially **edit and generate**" networks. Three sizes are
released (Theta-200M, 1B and 3B). The post shows four uses: label-free model embeddings that group
models by domain and family; round-trip reconstruction of unseen networks; refinement of those
reconstructions in 10 gradient steps; and training a small network faster, in steps, by running Adam
on Theta's latents instead of on the weights. It explicitly positions Theta against
[[Weight-Space Programming]], where an LLM reads weights as text. All results are first-party, and
several are single runs.

## Key claims

### The motivation is cost of reading weights as text

The post credits recent weight-space programming work with showing that GPT-6 Astra could identify,
repair and write networks from raw weights, then argues the approach does not scale: an LLM agent
reads weights "at about two tokens per weight". Its footnote counts **355,201** input tokens for the
single-turn repair of the **171,664**-weight car policy (about **2.1** tokens per weight), and says
reading every weight of "even a small language model" would take "hundreds of millions to billions of
tokens" of a frontier model. The cost figures for frontier models rely on an assumed ~1T active
parameters, which the authors flag as an assumption.

### Architecture: neuron-shaped tokens and a 2× bottleneck

- **Tokens.** Every weight matrix is cut into tokens of **256** weights, "row by row, that is neuron by
  neuron". A ResNet-50 becomes roughly **100k** tokens and Llama-3.2-1B roughly **4.8M**.
- **Encoder/decoder.** Symmetric pre-norm transformers attend over windows of **2,048** tokens, which
  is **524k** weights. The design builds on SANE and a follow-up trained on hub models.
- **Bottleneck.** Each token becomes a **128**-dimensional latent, a **2×** compression; the default is
  variational (cVAE), with loss = reconstruction MSE + β·KL.
- **Conditioning.** LAPE, a "language-augmented positional embedding", embeds each tensor's name and
  shape. A text description of the model conditions every decoder block through AdaLN and is dropped
  for **10%** of samples so the decoder also works unconditionally.
- **Symmetries are learned, not built in.** Unlike earlier permutation-equivariant architectures,
  Theta learns weight-space symmetries implicitly, because the collection is too diverse: **2,345**
  architecture classes among the **41,479** models that declare one, **1,333** of them seen once.

### The data: a curated slice of a fast-growing Hub

From **934k** candidates with safetensors weights and a parameter count, the authors kept **50,000**
models scored on popularity, originality, influence and documentation, balanced across text, vision,
vision-language and "other". The collection is about **170B** weight tokens (roughly **90 TB** in
float16), median **282M** parameters, and leaves out 7B–70B LLM checkpoints. Along the way they report
Hub statistics as of November 11, 2026: new models per year are leveling off (**1.10M** in 2025,
about **1.13M** projected for 2026), but uploaded weights grew from **0.4T** tokens in 2023 to **3.3T**
in 2024, **7.5T** in 2025 and about **20T** projected for 2026; the median model grew from **125M** in
2022 to **1.5B** in 2026; and **29%** of models declare a parent (11.5% fine-tunes, 10.4% adapters,
6.3% quantized copies, 0.5% merges).

### Training: one pass, one node

Each size trains **80,000** steps (**168B** tokens, about one pass over the collection) with Muon for
weight matrices and AdamW elsewhere, on a single 8×H100 node, the 3B in fp8. Wall-clock was
**1 d 7 h / 4 d 11 h / 9 d 11 h** (**248 / 856 / 1,819** GPU-hours) for 200M/1B/3B, with final loss
**0.328 / 0.236 / 0.165**. Tokens per parameter (D/N) are **839 / 184 / 53**, far above the roughly
20 Chinchilla found compute-optimal, and a 200M model trained four times longer scored **52.3%**
after 10 refinement steps, below the 1B's **55.1%** at about the same compute. The authors conclude
the budget "is better spent on a larger Theta than on more tokens".

### Results

- **Label-free embeddings.** A model's nearest neighbour in Theta-3B's latent space shares its domain
  **94.3%** of the time and its model family **90.9%**, against **89.5%** and **86.0%** for the mean of
  raw weight tokens; chance is about **40%** and below **1%**. The authors note raw tokens already
  score high "because fine-tunes of the same base model sit next to each other in any space".
- **Reconstruction.** From encoder latents alone, decoded networks average **37.9% → 47.7% → 55.0%**
  top-1 for 200M/1B/3B, against **77.7%** for the originals; ImageNet ResNet-50 reaches **60.4%**
  with the 3B (original 76.3%), while ImageNet ViT-S is not recovered (**0.8%** with the 3B).
- **Refinement.** Ten Adam steps on the latents through the frozen decoder raise the average to
  **44.6% → 55.1% → 65.3%**, ResNet-50 to **67.4%** and ViT-S to **30.6%** with the 3B. A small
  GPT-2-style model's next-token loss moves from 6.5–7.7 to 5.8–6.3 (original **4.75**; uniform guess
  **10.8**). These are single runs, and BatchNorm statistics are recomputed before evaluation.
- **Training in latent space.** On a **14,666**-weight CIFAR-10 CNN with a **66%** target (median of
  10 seeds), Adam on Theta-200M's latents with a "shell constraint" needs **2,822** steps against
  **7,934** for Adam on the weights at the published rate (**2.8×**); without the constraint it needs
  **3,534** (**2.2×**). Tuned Adam needs **5,804**. Theta-3B needs **1.2×** fewer steps than tuned Adam
  on a tiny ViT and a Higgs MLP. Replacing the decoder with a fixed random map is level with or
  slower than tuned Adam, so "the trained decoder is what helps". But a latent step costs **4–6×** an
  Adam step with the 200M, **10–15×** with the 1B and about **40×** with the 3B: the gains are in
  steps, "not time".
- **The KL term matters.** Under added noise at a = 0.2, a network decoded by Theta-3B scores **46.8%**
  with the KL term against **29.2%** without; without noise the two are close (**66.2%** against
  **64.2%**). With KL, latent optimization reaches the target in **3,766** steps against **4,456**.

### Against an LLM writing the weights

On the same CNN, Claude Opus 5.5 in Claude Code wrote every weight with no optimizer, using **23** model
calls and about **38,500** generated tokens, and "plateaued at **31.8%** test accuracy". The post
estimates those calls at **10¹⁷–10¹⁸** FLOPs, against under **10¹⁵** for Adam on Theta's latents:
"hundreds of times less compute, and a better neural network".

## Why it matters

[[Weight-Space Programming]] so far records LLM agents reading and writing weights as text. Theta is
the first source in the vault to propose a dedicated learned model for that job and to put a compute
price on the comparison. It also gives [[Neural Network Fundamentals]] a concrete case of weights
written through a learned decoder rather than by the usual training loop, and gives
[[Open Model Ecosystems]] and [[Hugging Face]] measured Hub growth and lineage figures that no other
vault source reports.

## Tensions / open questions

- **The LLM comparison has internal inconsistencies.** The text says the agent "plateaued at 31.8%",
  but the figure's final frame reads "version 5 of 5 · test acc. 29.1%" while the setup describes "six
  recorded versions". Footnote 8 gives "≈ 10¹⁷–2·10¹⁸ FLOPs" over "0.05–1M processed tokens" while the
  same footnote says the task "would read roughly 0.5–1M input tokens" and the body says 10¹⁷–10¹⁸.
  The frontier-model size behind all of it is an assumption.
- **The comparison is not like for like.** Theta's figure counts only optimization compute, not the
  **248** GPU-hours of Theta-200M pretraining (**1,819** for Theta-3B), and the agent's 31.8% came
  from formulas and class averages with no gradients.
- **Steps, not wall-clock.** At 4–40× per step, the step speedups may vanish or reverse in time. The
  **2.8×** headline is measured against Adam at the published rate; against tuned Adam
  (**5,804** steps) the same run is about 2×.
- **Speedups do not scale cleanly with size.** The authors say "the gains do not yet grow uniformly
  with Theta's size"; Theta-3B (2.1×) is behind the 200M on the CNN.
- **Reconstruction is far from lossless.** The average 3B reconstruction trails the originals by
  about 23 points before refinement, and **682** training models reconstruct with R² below zero,
  mostly time-series and Florence-2 models.
- **Embedding gains are a few points over a strong raw-weight baseline**, which itself benefits from
  fine-tunes sitting near their base models.
- **"Edit and generate"** are stated as potential uses; no editing or generation results are shown.
- **Capture quirks.** Exponents are flattened ("1021" means 10²¹), and in-text footnote numbers do
  not always match the reference list.

## Affected pages

- [[Weight-Space Programming]]
- [[Neural Network Fundamentals]]
- [[Open Model Ecosystems]]
- [[Hugging Face]]
- [[Scaling Laws]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Theta]]

## Citations

- Canonical URL: <https://weightspacelabs.ai/theta/>
- The capture has no published-date field. The page's own suggested citation reads "Weight Space
  Labs: Blog, December 8, 2026", which is used for the source ID; captured 2026-12-10.
- Authors are the eleven listed on the page, all of Weight Space Labs; the work acknowledges SPRIND
  funding. Released checkpoints are on Hugging Face under `weightspacelabs/theta-200M`, `theta-1B` and
  `theta-3B`.
- The capture is about 396 KB, mostly SVG and chart markup; numbers here come from the prose and
  tables only.

## Related pages

- [[Weight-Space Programming]]
- [[Neural Network Fundamentals]]
- [[Open Model Ecosystems]]
- [[Hugging Face]]
- [[Rikiya Takehi et al - Sparks of Weight-Space Programming]]
- [[Checkpoint Forensics]]
- [[Mechanistic Interpretability]]
- [[Parameter-Efficient Fine-Tuning]]
