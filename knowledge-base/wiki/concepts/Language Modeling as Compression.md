---
type: concept
created: 2026-12-18
updated: 2026-12-24
tags:
  - concept
  - compression
  - language-models
source_ids:
  - src-2026-12-15-voyage-ai-ilogs
  - src-2026-12-16-xinming-tu-compressing-the-world
  - src-2026-12-21-jaff-language-model-built-by-hand
status: active
---

# Language Modeling as Compression

## Definition

A model that predicts the next token well can be turned into a lossless compressor. Arithmetic coding turns a model's next-symbol probabilities into a code: each token costs about −log₂ p bits, where p is the probability the model gave it, so text the model predicts well costs very little to store. Shannon showed that a source's entropy bounds how short any lossless code can be, and arithmetic coding gets close to that bound. The decompressor must run the same model to recover the same probabilities, so in this precise sense compression and prediction are the same task.

The idea is also used loosely: training a model to predict data compresses that data into its weights, and compressing enough varied data forces the model to find the rules that generated it.

## Why it matters

The precise version gives a practical tool. In the comparison reported by [[Voyage AI - ilogs - 26x Faster Lossless Compression with LLMs]], the highest compression ratios come from language-model compressors, at a large compute cost. The loose version is one of the main arguments for why pretraining generalises, and for extending pretraining to data other than language.

## Current synthesis

- **The precise version, engineered for agent logs.** [[Voyage AI - ilogs - 26x Faster Lossless Compression with LLMs]] pairs Qwen3-0.6B-Base, pruned from 28 to 13 layers, with arithmetic coding. A compression engine turns long repeats into copies, sends timestamps, IDs and numbers to LZMA-coded side streams, and drafts repeated output during unzip as in speculative decoding. Custom integer GPU kernels keep the coder on the GPU. On the authors' eval set it reaches **12.6×** at about **19 minutes per GB** of zip plus unzip. Earlier LM compressors took hours to weeks per GB on an H100. ilogs is still "much slower than classical tools like gzip", its ratios exclude the **400 MB** model, and its integer arithmetic makes archives byte-identical across an H100 and a laptop (see [[Inference Determinism]]). All results are first-party, on a small eval set extrapolated to 1 GB.
- **The model's size is part of the bill, or not.** ilogs leaves the model out of its ratios. The Hutter prize and the large text-compression benchmark, which ilogs cites, count the size of the decompressor, model included. The two conventions answer different questions: the cost of storing many archives with a shared model, against the cost of describing one corpus from scratch.
- **The loose version, argued from proteins.** [[Xinming Tu - Compressing the World]] argues that not every kind of compression finds rules: "gzip shortens a PDB file by finding repeated strings, and none of that helps with the next protein". A model that compresses too much data to memorise must instead learn the rules that generate it, and a rule shared by many kinds of data is learned once. His evidence is that Claude Fable 5.2 predicts the next residue's geometry from PDB files better than a fragment-copying baseline, and its answers barely change when the structure is rotated (see [[World Models]]). He also states the limit: "Compressing harder can only find what is in the data", so new knowledge needs experiments (see [[AI Drug Discovery]]).
- **Prior work, cited but not read.** ilogs cites Delétang et al. (2023) for showing that large language models used this way are general compressors, and Huang et al. (2024) for finding that how well an LLM compresses text tracks its benchmark scores "almost linearly". Neither paper is in the vault.

The two sources approach the idea from opposite ends. ilogs uses a model's predictions to store data and cares only about bits. Tu treats compression into weights as the reason a model understands anything, but the understanding he measures is local: without a related known structure, Fable 5.2 reaches 0.37 lDDT against ESMFold's 0.87.

## A hand-programmed byte predictor with score feedback

[[Geby Jaff - A Language Model Built by Hand]]

A hand-written reader assigned far fewer bits to a repeated fictitious name yet generated poor prose.
Its 1.54 bits per byte on enwik8 measures the cost implied by predictions with a shared model, unlike an
actual archive benchmark that also exercises coding and decoding.

## Open questions

- Does better compression of a domain's data reliably mean better understanding of it, or only better local prediction? Tu's own results are local.
- When should a compressor's fixed model size count? ilogs excludes its 400 MB model from its ratios; the Hutter prize counts it.
- Can LM compression become cheap enough for routine log retention, given that ilogs is still much slower than classical tools?

## Related pages

- [[Inference Determinism]]
- [[Agent Observability]]
- [[Speculative Decoding]]
- [[Small Language Models]]
- [[World Models]]
- [[AI Drug Discovery]]
- [[Voyage AI - ilogs - 26x Faster Lossless Compression with LLMs]]
- [[Xinming Tu - Compressing the World]]
