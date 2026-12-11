---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-apple-simplefold2
source_title: "apple-aiml-research/ml-simplefold"
source_author: "Apple (apple-aiml-research)"
source_url: "https://github.com/apple-aiml-research/ml-simplefold/blob/main/README.md"
tags:
  - source/summary
  - biology
  - flow-matching
  - transformers
  - on-device
source_ids:
  - src-2026-12-08-apple-simplefold2
status: active
---

# Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers

## Summary

This is the README for SimpleFold2, an open-source biomolecular structure model from [[Apple]]'s
`apple-aiml-research` GitHub organization. Its paper is "SimpleFold2: Efficient Biomolecular
Co-folding with Transformers" by Yuyang Wang\*, Rohit Dilip\*, Joshua M. Susskind, and Miguel Ángel
Bautista (\* joint first authors). The model is a [[Flow Matching]] generator for "biomolecular
co-folding": it predicts the all-atom structure of complexes of proteins, DNA, RNA, and ligands. The
design claim is that it uses only standard transformer blocks, without the specialized machinery of
AlphaFold-style models. The README is mostly usage documentation: installation, a five-model card,
the input format, MSA handling, outputs, and confidence scores. It runs on GPUs with PyTorch and
natively on Apple silicon with MLX, and gives one Mac timing. It reports **no accuracy benchmarks**.
Those would be in the arXiv paper, which was not read.

## Key claims

### Architecture (first-party)

- SimpleFold2 "is a flow-matching model for biomolecular co-folding built exclusively from
  general-purpose transformers". It generates structures "with standard transformer blocks, without
  the pair representations, triangle updates, deep MSA encodings, or equivariant modules of
  AlphaFold-style models".
- "Because every layer is ordinary attention or an MLP, SimpleFold2 inherits the efficiency and scaling
  behavior of modern transformers."
- **Sampler.** Every structure takes "200 steps of SimpleFold2's sampler, which follows AlphaFold3's
  diffusion sampler (noise schedule with rho 7, step scale 1.5)".
- **Inputs.** Queries use the OpenFold3 JSON format: protein, DNA, RNA, and ligand chains (CCD codes or
  SMILES), modified residues, covalent bonds, and optional unpaired MSAs. FASTA is also accepted.
  "Paired MSAs and templates are accepted but ignored, with a warning." Language-model weights are
  ESMC-6B and E1.

### Model card

| Model | Parameters | Training data |
| --- | --- | --- |
| SimpleFold2-3B | 3.3B | PDB + OpenFold3 monomer distillation |
| SimpleFold2-3B-PDB-only | 3.3B | PDB |
| SimpleFold2-850M | 856M | as 3B |
| SimpleFold2-410M | 411M | as 3B |
| SimpleFold2-155M | 155M | as 3B |
| SimpleFold2-Confidence | 3.5B | trunk of 3B + head trained on its predictions |

### Running on a Mac (first-party, single example)

- On "a MacBook Pro with an M2 Max (12-core CPU, 30-core GPU) and 64 GB of memory", the CDK2 kinase
  example with ATP and Mg²⁺ "takes about 85 s once the weights are downloaded". That is SimpleFold2-3B
  "(fp32, 200 sampling steps) on 330 tokens" in single-sequence mode (no MSA). The first run took
  "110 s".
- "For a given seed, the MLX backend gives the same structures as PyTorch on the CPU, and the same
  confidence scores (pLDDT within 0.001)."
- `--offload-plm` lowers peak GPU memory "for SimpleFold2-3B by about 12 GiB" at some cost in speed.
  Under MLX, `--bf16-weights` "halves" the structure model's weight memory.

### Confidence model

- SimpleFold2-Confidence uses the 3B trunk plus "an AlphaFold3-style confidence head (pAE, pDE, a
  distogram and per-atom pLDDT)". Its outputs include AlphaFold3's ranking score, "0.8 ipTM + 0.2 pTM
  … + 0.5 `fraction_disordered` − 100 `has_clash`".
- The head "was trained and evaluated on structures of SimpleFold2-3B"; on other models' outputs, "its
  scores on them have not been evaluated".
- "Unlike the structure models, the head has a pair representation with triangle multiplicative
  updates". It only reads finished structures, so predictions are the same with or without it.

### Data handling

- MSA mode `auto` runs chains without an MSA in single-sequence mode, "which is usually less accurate
  for proteins".
- The optional ColabFold MSA server "sends the sequences to a third-party service". For sequences that
  "should not leave your machine", the README points to running ColabFold search locally.
- E1 by default uses a PyTorch RMSNorm, "which in our tests also made repeated runs bitwise
  reproducible".

## Why it matters

For [[Flow Matching]] this is a concrete case of the method applied to scientific structure
generation, with a sampler borrowed from diffusion models (AlphaFold3's). For
[[Transformer Architecture]] it is a lab's claim that plain attention-and-MLP blocks can replace
domain-specific geometric modules, and so inherit the transformer's "efficiency and scaling behavior".
For [[Apple]] it is the vault's first record of Apple releasing a research model with MLX support, as
distinct from on-device product features. A 3B structure model runs locally on a laptop in about 85
seconds for one 330-token example.

## Tensions / open questions

- **No accuracy evidence in this capture.** The README makes efficiency and design claims but shows no
  benchmark numbers, comparisons with AlphaFold3 or other co-folding models, or error analysis. Whether
  the simpler architecture matches specialized models is unestablished here.
- **"Exclusively" transformers, with one exception.** The structure models avoid pair
  representations and triangle updates, but the confidence head uses them.
- **Single timing.** The 85 s figure is one example on one machine, without MSAs, which the README says
  are "usually" more accurate for proteins.
- **Confidence scope.** Scores for the 155M-850M models and the PDB-only model are unevaluated, by the
  README's own statement.
- **Privacy default.** `auto` does not call the server; `server` sends sequences to a third party, a
  consideration for proprietary sequences.
- **No drug-discovery claim** is made; applications are not discussed.

## Affected pages

- [[Apple]]
- [[Flow Matching]]
- [[Transformer Architecture]]

## Raw capture

- [[knowledge-base/raw/sources/apple-aiml-researchml-simplefold]]

## Citations

- URL: <https://github.com/apple-aiml-research/ml-simplefold/blob/main/README.md>.
- **No published date.** The capture's `published` field is empty and the README states none. The
  `source_id` date 2026-12-08 is the capture's `created` date, which matches the raw file's git-add date
  in the vault. The paper is cited as arXiv:2612.08478 (2026), and the identifier suggests a December
  2026 posting.
- **Author.** The capture's `author` field is empty. Attribution is to Apple's `apple-aiml-research`
  organization, with paper authors from the README's header image alt text.
- Related prior work cited: "SimpleFold: Folding Proteins is Simpler than You Think" (ICLR 2026).
  The earlier model lives on the repository's `simplefold1` branch.
- Licenses (code and model) are referenced but not captured.

## Related pages

- [[Apple]]
- [[Flow Matching]]
- [[Transformer Architecture]]
- [[Diffusion Models]]
- [[On-Device Reasoning]]
- [[AI Drug Discovery]]
- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
