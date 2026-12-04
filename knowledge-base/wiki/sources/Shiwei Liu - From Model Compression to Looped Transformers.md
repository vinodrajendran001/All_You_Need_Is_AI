---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-11-26-shiwei-liu-compression-to-looped-transformers
source_title: "From Model Compression to Looped Transformers"
source_author: "Shiwei Liu"
source_url: "https://shiweiliuiiiiiii.github.io/blog/2026/from-model-compression-to-looped-transformers/"
tags:
  - source/summary
  - looped-transformers
  - recursive-architectures
  - residual-connections
  - model-compression
source_ids:
  - src-2026-11-26-shiwei-liu-compression-to-looped-transformers
status: active
---

# From Model Compression to Looped Transformers

## Summary

Shiwei Liu gives a first-person account of how a research programme moved from **pruning LLMs** to
**looped Transformers**. The thread running through it is the **Curse of Depth**: in Pre-LN models,
deeper layers tend to change the representation less, which Liu links to their being easy to
prune. Liu presents it as "a personal account of that journey, rather than a survey".

Every result is from Liu's own group's papers, covering OWL, the Curse of Depth, DepthBench, LOOM,
InfiLoop and FlashLoop. That makes them first-party, with no outside replication reported. The post
is careful about scope, and its hedges are kept below.

## Key claims

### From compression to an architecture question

- **OWL** (Outlier Weighed Layerwise Sparsity) allocates pruning ratios by each layer's outlier
  distribution. Many later interior layers take more pruning than early ones, but "the pattern is
  not strictly monotonic: the final layers can be sensitive again".
- **The question it raised.** Liu turned this into an architecture question: "If the deeper layers
  are so easy to remove, what did we gain by putting them there?" He adds that compressibility
  "does not prove that a layer is useless".

### The Curse of Depth

- **The comparison.** In controlled LLaMA-130M experiments, deeper Post-LN layers became "more
  distinct and more consequential", while deeper Pre-LN layers changed the representation less.
- **The mechanism.** Residual-stream variance grows, so the normalized branch loses influence. Under
  the analysed growth conditions, the block Jacobian approaches the identity (Jℓ ≈ I). Liu adds that
  this "does not, by itself, mean the block output is exactly its input".
- **The fix.** **LayerNorm Scaling** multiplies the normalized branch input by 1/√ℓ, controlling
  variance growth while keeping Pre-LN.

### Residual design decides whether depth pays

- **Kimi's Attention Residuals** let a layer combine earlier representations with learned,
  input-dependent weights instead of one fixed-weight sum. Liu calls it "a game changer
  conceptually".
- **DepthBench** varied the width-depth trade-off at an approximately fixed **400M** parameter budget.
  - Full AttnRes and Hyper-Connections benefited from deeper, narrower shapes "much more
    consistently" than standard Pre-LN.
  - Standard Pre-LN and many normalization or scaling variants "gained little—or became worse".
  - Caveats: fixed parameters "do not make all costs identical", and Full and Block AttnRes
    "behaved differently".

### Looping: weight reuse is not useful computation

- **Three failure modes.** In Liu's experiments, uncontrolled residual accumulation in looped
  models amplified variance growth and representation drift, and in MoE models "shared routers
  could repeatedly choose similar experts".
- **LOOM** replaces full-history residual attention, whose aggregation work grows quadratically with
  depth steps, with a normalized EMA: N ← βN + o, D ← βD + 1, r = N/D. It uses fixed β = 0.5, a
  global memory and a per-loop local memory. The constant-size state applies to the residual memory
  only; it "does not make the entire model's compute, KV cache, or training memory constant".
- **LOOM results (700M, 10B tokens).** Active experts are cut as loops are added, to hold per-token
  compute approximately constant.
  - Five loops cut validation perplexity from **18.36 to 16.54** and raised zero-shot accuracy from
    **38.84% to 39.53%**.
  - Four loops also reach **39.53%**, with perplexity **16.58**, at an exactly matched FLOP proxy.
    Five loops use "about 7% more".
  - A **1.7B** model peaks near nine loops without FLOP matching.
  - Scope: the gains "belong to the complete recipe", which also includes residual scaling,
    embedding re-injection and loop-specific routers. They hold for "this tested MoE baseline".

### Latent overthinking and InfiLoop

- **Latent overthinking.** A looped model can reach a correct state and then overwrite it, because
  the "carry-last" rule makes the newest state the one carried forward.
- **Sudoku-Extreme results** (InfiLoop paper, Figure 1):
  - TRM peaks at **62.2%** exact accuracy at **468** executed layers, then falls to **58.1%** at
    **1,872**. InfiLoop reaches **90.9%** at that depth.
  - TRM loses **19.7%** of solutions after **36** further updates; InfiLoop keeps all of them over
    the measured window.
- **InfiLoop's mechanism.** It learns β and adds content weights eₜ, so it can suppress unreliable
  proposals.
- **Longer runs.** It keeps improving "beyond 20,000 effective steps", counted as executed layers.
  Liu says this does "not establish unlimited improvement on every task".

### Back to efficiency

- **FlashLoop** is training-free. It uses token-sparse updates, loop-aware sparse attention and
  KV-residual quantization.
- It reports "up to **1.64× end-to-end speedup**" and "roughly **6× KV-cache memory reduction**",
  "while largely preserving accuracy".
- **Open directions** Liu lists:
  - looped diffusion decoding
  - adaptive loop allocation
  - learned forgetting
  - the parameter-versus-depth budget split
  - co-designing compression and recurrence

## Why it matters

The post connects three of the vault's threads. One is compressibility as evidence that depth is
underused. Another is the residual pathway as the lever that decides whether depth pays. The third is
looping as a way to buy depth without parameters. Its LOOM result is another compute-matched
looping win, alongside the SMELT result on [[Recursive Architectures]]. "Latent overthinking" names a
failure mode the vault had not recorded: extra loops destroying a solution already found.

## Tensions / open questions

- **TRM's Sudoku-Extreme accuracy.** [[Recursive Architectures]] records TRM at **87.4%** on
  Sudoku-Extreme, via [[Alpha Signal - The Return of Recursion]]. Here, TRM peaks at **62.2%** exact
  accuracy. The settings, metric definitions or model variants probably differ; neither source
  reconciles the two.
- **KV-cache savings.** [[Recursive Architectures]] notes that looping saves no KV cache, because
  Nanbeige's cache-sharing attempt hurt. FlashLoop's ~6× KV reduction comes from training-free
  sparsity and quantization across loops, and its accuracy cost is described only as "largely
  preserving".
- **Different FLOP regimes.** LOOM's near-iso-FLOP win swaps active experts for loops. It is a
  different comparison from the dense "N× larger vs N loops" baseline recorded from
  @neural_avb.
- **No outside replication.** Every result comes from the author's group.

## Affected pages

- [[Recursive Architectures]]
- [[Transformer Architecture]]
- [[Model Quantization and Efficiency]]

## Raw capture

- [[knowledge-base/raw/sources/From Model Compression to Looped Transformers]]

## Citations

- Canonical URL:
  <https://shiweiliuiiiiiii.github.io/blog/2026/from-model-compression-to-looped-transformers/>.
  The captured link carried `utm_source=tldrai`, removed here.
- By Shiwei Liu, published November 26, 2026; captured November 28, 2026.
- The post's papers are cited by the author and were not ingested: OWL (arXiv 2310.05175), Curse
  of Depth (2502.05795), Attention Residuals (2603.15031), DepthBench (2609.32534), LOOM
  (2610.01153), InfiLoop (2610.11570) and FlashLoop (2609.29812).

## Related pages

- [[Recursive Architectures]]
- [[Transformer Architecture]]
- [[Model Quantization and Efficiency]]
- [[Latent-Space Reasoning]]
- [[Mixture of Experts]]
- [[KV Cache]]
- [[Alpha Signal - The Return of Recursion]]
- [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
- [[Yifan Zhang - Recurrent Looped Transformer]]
- [[Alyona Vert - AI Concepts and Techniques in 2026]]
