---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-xinming-tu-compressing-the-world
source_title: "Compressing the World"
source_author: "Xinming Tu"
source_url: "https://xinmingtu.cn/blog/2026/compressing-the-world/"
tags:
  - source/summary
  - compression
  - biology
  - protein-structure
  - world-models
source_ids:
  - src-2026-12-16-xinming-tu-compressing-the-world
status: active
---

# Compressing the World

## Summary

Xinming Tu's essay, subtitled "From language to the world, with proteins as a case study", argues that "language model" is a historical name. Pretraining is moving along a **spectrum of descriptions**, from words through code and 3D scenes to raw measurements such as protein sequences, coordinate files and density maps. The further right the data, the more a model must work out on its own. His case study is that Claude Fable 5.2 and Opus 5.5 appear to have learned Protein Data Bank (PDB) coordinate files well enough to predict the next residue's geometry better than a fragment-copying baseline, and in a way that approximately respects 3D rotations.

The argument is that prediction forces compression, and compressing enough varied data forces a model to find the rules that generated it. The limit is that compression can only find what is in the data. Beyond existing records, new knowledge must come from experiments in the loop.

## Key claims

### The spectrum and the step into space

- A kitchen or a protein can be described by a word, a sentence, a scene file or a scan. For proteins, the equivalents are a name, a sequence, a PDB file and a density map.
- From code (SVG, three.js, Blender), models learned to place and rotate objects. Given a two-chain protein complex as a 3D scene with one chain moved away and a few contact clues, GPT-6.2 Astra puts it back **89%** of the time, about as often as a geometry solver (90%).
- GPT-6 Astra drove a pair of robot arms through desk tasks, finishing **7 of 100** where a dedicated robot model finished none. This is cited from The Decoder, not measured by Tu.

### Proteins: what two Claude models learned

The measured results come from two linked posts (one on xinmingtu.cn, one on phylo.bio); the essay restates them.
- **Sequence.** The share of next amino acids guessed right is higher on real than on shuffled proteins by 2 percentage points for Opus 4.5, 10 for Opus 5, 27 for Opus 5.5 and **45** for Fable 5.2. Fable beats every open protein language model the authors ran, and Opus 5.5 is level with ProtGPT3-10B.
- **Structure.** Given a partial backbone, Fable and Opus 5.5 write the next residue's coordinates directly, without thinking. Median psi-angle error is **3.8°** (Fable) and 5.7° (Opus 5.5), and 4.4° and 5.9° on proteins released after training. A baseline that copies similar known fragments scores 9.3° (12.1° on new proteins), and Opus 5 scores 10.5°. No other tested model beats the baseline.
- **Geometry, not text.** Rotating the structure changes Fable's answers by 0.3°, Opus 5's by 1.7° and open-weight models' by 12° or more. On one post-cutoff example (human ASPRV1, PDB 27JK) Fable's error is 3.7° as filed against 3.3° rotated, while the closest known fragment is off by 20.9°. Over 71 proteins the median is 3.8° "either way".
- **Representation matters.** Given the same coordinates as a plain table rather than a PDB file, both models lose their edge over the fragment baseline.

### Limits Tu reports

- The learning is local. Given a chain's start and sequence, Fable writes the rest well only when a related structure was public. Without one it reaches **0.37 lDDT**, against **0.87** for ESMFold.
- Thinking interferes. On the 57 of 123 new-protein cases where Fable chose to think, its next-residue error rose from **3.9° to 23.0°**, while a model that did not know the answer was helped.
- AlphaFold is "still well ahead" for structure. Tu believes a general model will eventually beat it, since it has no data a general model lacks, but that is a stated belief.

### What is left to compress

- Much scientific data (sequencing, single cells, spectra, star catalogs) has never been in pretraining, and it is noisy and repetitive, which Tu calls the reason it is worth compressing.
- Records are finite: the PDB adds about seventeen thousand structures a year.
- Generated data has three kinds (a model's own output, another model's output such as AlphaFold predictions, and simulator output), and "none can tell it what has never been tested in the world". In code and maths the act-and-learn loop already runs in seconds; in biology each answer takes weeks, so choosing which experiment to run matters most.

## Why it matters

The essay gives the vault a clear statement of why next-token prediction might generalise beyond language: compression into weights favours shared rules over memorised strings, unlike gzip. It ties this to measurements rather than slogans. For [[World Models]], a general LLM showing approximate rotational equivariance from text files is a data point on learned versus built-in geometry. For [[AI Drug Discovery]], it argues that labs in the loop, not more generated data, are the bottleneck. The thinking result is a counterexample for [[Test-Time Scaling]]: extra reasoning made a model that already "knew" the answer much worse. See also the proposed [[Language Modeling as Compression]] page.

## Tensions / open questions

- Much of the essay is argument and belief ("We believe models will learn this"). The measurements are a summary of linked posts not in the vault, and the model results are on unreleased or new Anthropic models that outsiders cannot easily rerun.
- The 3.8°, 4.4° and 3.9° figures come from different subsets (all proteins, post-cutoff proteins, the 123 new-protein cases), and the 71-protein set behind "3.8° either way" is not defined in the essay.
- "Most likely in pretraining" is an inference; Tu does not know Anthropic's data.
- The GPT-6 Astra robot result is secondhand, from one early benchmark.
- The capture has no published date; the URL gives only the year.

## Affected pages

- [[Language Modeling as Compression]]
- [[Anthropic]]
- [[World Models]]
- [[AI Drug Discovery]]
- [[Test-Time Scaling]]

## Raw capture

- [[knowledge-base/raw/sources/Compressing the World]]

## Citations

- Canonical URL: <https://xinmingtu.cn/blog/2026/compressing-the-world/>
- By Xinming Tu on xinmingtu.cn, 2026 (no day given on the page or in the capture); captured December 16, 2026 (tracking parameter removed). The essay writes as "we" and its linked studies are credited to X. Tu and L.T. Chen. Underlying experiments: <https://phylo.bio/research/llm-protein-structure> and <https://xinmingtu.cn/blog/2026/claude-opus-5-5-protein-sequences/>.

## Related pages

- [[Language Modeling as Compression]]
- [[Anthropic]]
- [[World Models]]
- [[AI Drug Discovery]]
- [[Test-Time Scaling]]
- [[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]]
- [[Ethan Mollick - Fable 5.2 and Jagged AGI]]
- [[Voyage AI - ilogs - 26x Faster Lossless Compression with LLMs]]
