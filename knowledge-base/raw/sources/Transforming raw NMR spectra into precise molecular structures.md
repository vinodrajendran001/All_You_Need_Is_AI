---
title: "Transforming raw NMR spectra into precise molecular structures"
source: "https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/?utm_source=tldrai"
author:
  - "[[Hadi Tavassol]]"
  - "[[Visiting Faculty Researcher]]"
  - "[[and Eric First]]"
  - "[[Software Engineer]]"
  - "[[Google Research]]"
published: 2026-12-23
created: 2026-12-25
description:
tags:
  - "clippings"
---
We introduce a scientist-guided AI system that combines rule-based chemistry, 3D machine learning, and Antigravity’s `/teamwork` multi-agent harness to decode raw NMR spectra into precise molecular structures.

In pharmaceutical development, chemical synthesis, and materials science, a compound's physical, electronic, and biological properties depend entirely on its precise two-dimensional (2D) molecular structure and three-dimensional (3D) shape. Even minor variations like a single misaligned bond connection or an inverted [stereocenter](https://en.wikipedia.org/wiki/Stereocenter) can turn a therapeutic candidate into an inactive compound, wasting years of laboratory work.

Because different molecular shapes can share the exact same weight and chemical formula, scientists use [Nuclear Magnetic Resonance (NMR) spectroscopy](https://en.wikipedia.org/wiki/Nuclear_magnetic_resonance_spectroscopy) to map out their true structures. NMR spectroscopy works by placing molecules in a strong magnetic field and measuring how their atomic nuclei absorb and re-emit radiofrequency energy, revealing the precise chemical environments and connections of individual atoms. Turning raw NMR data into a definitive 3D molecular structure is essential for chemical synthesis, drug discovery, and automated labs: as labs quickly build new drugs, rapid and highly accurate NMR testing is essential to verify candidate structures.

However, working backward from experimental NMR data to a molecule's exact structure is challenging: a single molecular formula can map to millions of possible structures, and overlapping peaks often turn a spectrum into a complex, crowded puzzle. For structurally complex molecules, even experienced chemists often need additional, time-consuming 2D NMR experiments beyond routine 1D spectra. Matching simulated spectra against measured 1D ¹H and ¹³C NMR data can help predict, rank, and resolve many of these structures with less instrument time and effort. For remaining close isomers, simulated 2D NMR spectra can pinpoint the cross-peaks expected to tell them apart, guiding a focused follow-up 2D experiment.

To address this challenge, we introduce in ” [Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](https://arxiv.org/abs/2612.28288)” an NMR elucidation AI system that combines rule-based chemistry tools, 3D machine learning, and collaborating AI agents to transform raw NMR spectra into precise molecular structures. On a tough 20-problem chemistry test, our NMR elucidation system correctly solved 95% of the molecular structures, nearly doubling the single agent baseline and outperforming frontier AI models.

## How agentic structure elucidation minimizes error

Direct prediction models that output a structure in one unverified shot struggle with the hardest NMR problems because close isomers can look nearly identical, and the small differences between their spectral peaks are easily masked by prediction errors or overlapping signals.

The agentic NMR elucidation system works entirely on its own, without looking up external databases, using a scientist-guided system built on five key pillars to eliminate errors:

### 1\. Strict chemistry rules

Using automated programming tools, this system constantly checks that every proposed molecule is chemically viable and follows the fundamental laws of structure and 3D geometry, enforcing constraints to prevent invalid configurations.

### 2\. AI teamwork and simulated testing

A specialized agents team runs several rounds of tests on dozens to hundreds of candidate 2D layouts and 3D shapes. In each round, the agents use a multi-layer simulator—combining physics principles, cheminformatics tools, scientific coding libraries, and openly released neural models ([NMRNet](https://doi.org/10.1038/s43588-025-00783-z), built on [Uni-Mol](https://openreview.net/forum?id=6K2RM6wVqKu))—to predict each candidate's NMR spectra and score how closely they match the experimental data.

![Diagram showing flow from raw experimental NMR data through an agent loop to the final predicted structure](https://storage.googleapis.com/gweb-research2023-media/images/NMR2_Process.width-1250.png)

*Starting from raw NMR data, AI agents test, critique, and refine candidate molecules in a loop, narrowing down* [*isomers*](https://en.wikipedia.org/wiki/Isomer) *until the exact structure is found (verified by canonical SMILES match; Tanimoto = 1.00, discussed below), outperforming standard model guesses.*

### 3\. Self-correcting AI "critics"

An [adversarial review](https://asdlc.io/patterns/adversarial-code-review/) team—a specialized group of AI agents that challenge and stress-test proposed molecular shapes—looks for any mismatch between the simulated and real-world data. If they spot an error, they instantly flag it, make targeted fixes to the chemical bonds or 3D shape, and send the candidate back through the loop to be re-tested.

### 4\. Final safeguards and evidence

Before finishing, chemical-reasoning judges run strict final checks to account for molecular symmetry, signal overlaps, and laboratory conditions. This produces a ranked list of candidate structures with proposed 3D stereochemistry, backed by an auditable evidence trail.

### 5\. Interactive analysis and structure ranking

Built with [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), the interactive workbench lets chemists explore spectra, test their own structures, and compare close candidates side by side. It focuses directly on the structural features and specific NMR peaks that separate look-alike isomers, showing clearly why one candidate outranks another.

![User interface of the agentic scientist workbench showing chemical structures and spectra analysis](https://storage.googleapis.com/gweb-research2023-media/images/NMR3_Workbench.width-1250.png)

*The agentic scientist workbench, built with Gemini 4 Argon, an interactive scientist workflow for comparing and ranking similar isomers.*

The agentic system unites deterministic chemistry checks, physics-informed NMR simulation, and chemical-reasoning judges inside an interactive scientist workbench. Here, chemists can compare similar structures (*C₁₃H₁₂N₂O₄ in CDCl₃ shown in this example)*, and uncover the decisive features in the winning candidates.

## Benchmark performance

We compared the agentic system (agents team of [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/)), single agent [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), [OpenAI GPT-6-Astra](https://openai.com/index/gpt-6-astra), [Gemini 4 Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/),[Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5), and [Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) on a 20-compound experimental elucidation benchmark. For each problem, the models had to figure out the exact molecular structure based on the chemical formula and lab NMR data. The benchmark consisted of 20 curated problems from the public [NMRBank](https://doi.org/10.1039/D4SC08802F) database (18 in [NMRGym](https://arxiv.org/abs/2601.15763)’s held-out test set), verified against their [PubMed Central](https://pmc.ncbi.nlm.nih.gov/) source papers, half of which were selected from the subset that proved difficult for the single agent (Gemini 4 Argon) and half randomly sampled from the remainder.

Instead of returning a single final answer, the AI systems generated a ranked list of the most likely solutions, with “Rank 1” being the top guess, “Rank 2” the second-best, and “Rank 3” the third-best. A result of “100% accuracy within the top-3 ranked candidates” indicates that the right chemical structure was always included in the top three guesses**.**

To measure how structurally similar a model's predicted molecule was to the true, correct molecule, we used the Mean Morgan Tanimoto score, which consists of:

- [Morgan fingerprints](https://www.rdkit.org/docs/Cookbook.html): A digital "fingerprint" of a molecular structure that maps out its atoms, rings, and local chemical neighborhoods.
- [Tanimoto coefficient](https://www.rdkit.org/docs/Cookbook.html): A mathematical formula that compares two molecular fingerprints and gives a similarity score between 0.0, indicating no shared structural features, and 1.0 for identical molecular fingerprints.

![Bar chart comparing Exact Match rates and Mean Morgan Tanimoto scores for different models](https://storage.googleapis.com/gweb-research2023-media/images/NMR4_Performance.width-1250.jpg)

*Per-model top-1 exact-match rates and mean Morgan Tanimoto similarity on the 20-problem inverse NMR benchmark. Within its top-3 ranked candidates, agents team reached 100.0% (20/20) exact match.*

Agent teams demonstrated exceptional precision and structural alignment across the 20 challenges in the benchmark:

- **Exact-match performance**: Achieved **95.0% (19/20) top-1** structure match, and reached a **100.0% (20/20)** exact match within its **top-3** ranked candidates.
- **Topological similarity**: Achieved a **0.98** mean top-1 Morgan Tanimoto score across all 20 problems in the benchmark, with the single top-1 misprediction having a Tanimoto similarity of 0.66.
- **Comparison with the single agent model response**: Agents team nearly doubled baseline performance and outperformed other frontier models.

![Four panels comparing NMR molecular structure predictions](https://storage.googleapis.com/gweb-research2023-media/images/NMR5_ComparisonExamples.width-1250.png)

*Comparison of molecular structures elucidated by the agents team (****left*** *card in each panel) versus standalone single agent Gemini 4 Argon responses (****right*** *card in each panel).*

## Reproducing the agentic NMR structure elucidation system in your research

You can regenerate this system on your own computer—even with minimal coding experience—by feeding our accompanying technical report into [Google Antigravity](https://antigravity.google/) and running [Teamwork](https://antigravity.google/docs/teamwork/). From your experimental NMR data, predict structures, explore close isomers and subtle structural differences, and simulate 1D and 2D NMR responses side by side. Inside the interactive workbench, you can also enter or modify custom molecules as [SMILES strings](https://en.wikipedia.org/wiki/Simplified_Molecular_Input_Line_Entry_System) to test competing hypotheses directly.

To ensure a dependable setup before you analyze your first spectrum, [Teamwork](https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature/#footnote-item-1) pairs specialized builder agents with an independent verifier that double-checks both the chemistry and the code. The NMR simulator starts right away on a standard laptop using built-in physics, and you can swap in open 3D neural models or other predictors whenever you need them. For step-by-step support, supplementary information in the [report](https://arxiv.org/abs/2612.28288) provides ready-to-use prompts, a quality-control checklist, and automated tests to help you use the pipeline reliably in your scientific tasks.

## Expanding the discovery horizon: Targeted structures and autonomous labs

Determining the exact structure of an isolated molecule is only the first step toward designing new medicines and functional materials. The next frontier is understanding how a purposefully designed molecule docks, flexes, and interacts with proteins and other biomolecules inside a living environment.

Extending iterative agentic workflows to these targeted structures and biomolecular partnerships promises to substantially reduce interpretation errors and bring new reliability to how scientists observe molecules in action. In dynamic biological systems crowded with thousands of overlapping signals, capturing these interactions remains a formidable scientific challenge that requires a tight, automated partnership between physical experiment and intelligent computation.

## Acknowledgements

*We would like to thank Shashir Reddy, Wujing Xian, Jane Shapiro, Sarvesh Bhardwaj, Yajit Jain, MohammadHossein Bateni, Vincent Cohen-Addad, Lalit Jain, Ruijie (Kelly) Zhang, Josh Abramson, and Vahab Mirrokni for their key contributions, technical insights, and continuous support throughout this project.*