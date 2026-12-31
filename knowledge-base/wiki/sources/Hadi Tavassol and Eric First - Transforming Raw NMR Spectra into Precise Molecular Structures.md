---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-23-tavassol-first-nmr-structure-elucidation
source_title: "Transforming raw NMR spectra into precise molecular structures"
source_author: "Hadi Tavassol and Eric First"
source_url: "https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/"
tags:
  - source/summary
  - chemistry
  - multi-agent
  - benchmarks
  - drug-discovery
source_ids:
  - src-2026-12-23-tavassol-first-nmr-structure-elucidation
status: active
---

# Hadi Tavassol and Eric First - Transforming Raw NMR Spectra into Precise Molecular Structures

## Summary

This is a first-party Google Research blog post. It is by Hadi Tavassol, a Visiting Faculty
Researcher, and Eric First, a Software Engineer, both at Google Research, and it announces a paper,
"Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data" (arXiv
2612.28288). The post introduces "a scientist-guided AI system that combines rule-based chemistry,
3D machine learning, and Antigravity's `/teamwork` multi-agent harness to decode raw NMR spectra
into precise molecular structures."

The task is structure elucidation. Different molecules can share the same weight and chemical
formula, so chemists use nuclear magnetic resonance (NMR) spectroscopy to work out which structure a
sample actually has. Working backward is hard, because "a single molecular formula can map to
millions of possible structures, and overlapping peaks often turn a spectrum into a complex, crowded
puzzle." The stakes, per the post: "a single misaligned bond connection or an inverted stereocenter
can turn a therapeutic candidate into an inactive compound, wasting years of laboratory work."

The headline result: "On a tough 20-problem chemistry test, our NMR elucidation system correctly
solved 95% of the molecular structures, nearly doubling the single agent baseline and outperforming
frontier AI models." The post's case is that one-shot prediction fails on the hard cases. A system
that proposes, simulates, critiques and re-tests candidates under hard chemistry rules does better.

## Key claims

### Why one-shot prediction falls short

- Direct prediction models "that output a structure in one unverified shot struggle with the
  hardest NMR problems because close isomers can look nearly identical, and the small differences
  between their spectral peaks are easily masked by prediction errors or overlapping signals."
- Matching simulated spectra against measured 1D ¹H and ¹³C data can help rank and resolve many
  structures "with less instrument time and effort". For remaining close isomers, simulated 2D
  spectra can point to the cross-peaks that would tell them apart, "guiding a focused follow-up 2D
  experiment."

### The system's five pillars

The post says "The agentic NMR elucidation system works entirely on its own, without looking up
external databases", using five pillars:

1. **Strict chemistry rules.** Automated tools check "that every proposed molecule is chemically
   viable" and enforce structural and 3D-geometry constraints.
2. **AI teamwork and simulated testing.** "A specialized agents team runs several rounds of tests on
   dozens to hundreds of candidate 2D layouts and 3D shapes." A multi-layer simulator predicts each
   candidate's spectra and scores the match to the experimental data. It combines physics
   principles, cheminformatics tools, scientific coding libraries and openly released neural models
   (NMRNet, built on Uni-Mol).
3. **Self-correcting critics.** An "adversarial review" team of agents looks for "any mismatch
   between the simulated and real-world data", makes targeted fixes and sends the candidate back
   through the loop.
4. **Final safeguards and evidence.** Final "chemical-reasoning judges" check for molecular
   symmetry, signal overlaps and laboratory conditions. The output is "a ranked list of candidate
   structures with proposed 3D stereochemistry, backed by an auditable evidence trail."
5. **An interactive workbench.** It is "Built with Gemini 4 Argon" and lets chemists explore
   spectra, test their own structures and compare close candidates side by side.

### The benchmark

- **Systems compared.** The "agents team of Gemini 4 Argon" was compared with single-agent Gemini 4
  Argon, OpenAI GPT-6-Astra, Gemini 4 Carbon, Claude Opus 5.5 and Gemini 4 Neon. Each had to find
  "the exact molecular structure based on the chemical formula and lab NMR data."
- **The problems.** "20 curated problems from the public NMRBank database (18 in NMRGym's held-out
  test set), verified against their PubMed Central source papers, half of which were selected from
  the subset that proved difficult for the single agent (Gemini 4 Argon) and half randomly sampled
  from the remainder."
- **Scoring.** Systems returned a ranked list of likely structures, scored at the top guess (top-1)
  and within the top three (top-3). Exact match is "verified by canonical SMILES match; Tanimoto =
  1.00". Similarity is measured as the mean Morgan Tanimoto score, which compares molecular
  fingerprints on a scale from 0.0 to 1.0.

### Results (first-party)

- The agents team achieved "**95.0% (19/20) top-1** structure match". It reached "**100.0%
  (20/20)** exact match within its **top-3** ranked candidates".
- It scored "a **0.98** mean top-1 Morgan Tanimoto score across all 20 problems in the benchmark,
  with the single top-1 misprediction having a Tanimoto similarity of 0.66."
- "Agents team nearly doubled baseline performance and outperformed other frontier models." The
  comparison models' scores appear only in a chart image. The captured text gives no number for any
  of them.

### Reproduction and next steps

- Readers can "regenerate this system on your own computer—even with minimal coding experience—by
  feeding our accompanying technical report into Google Antigravity and running Teamwork."
- Teamwork "pairs specialized builder agents with an independent verifier that double-checks both
  the chemistry and the code." The simulator "starts right away on a standard laptop using built-in
  physics". The report's supplement provides "ready-to-use prompts, a quality-control checklist, and
  automated tests".
- The authors see the next frontier as understanding how a designed molecule "docks, flexes, and
  interacts with proteins and other biomolecules inside a living environment."

## Why it matters

The vault's drug-discovery evidence so far covers three stages: generating data, gathering evidence
and ranking what to test. This post adds a different stage: checking that a molecule that was made
has the intended structure. The post calls this essential "as labs quickly build new drugs".

It is also a multi-agent design in which the roles separate generation from checking:

- deterministic chemistry rules;
- a spectrum simulator that scores candidates against measured data;
- adversarial critics;
- final judges;
- an independent verifier when the system is rebuilt.

*Vault reading:* the answer is checkable, since exact match is defined by canonical SMILES, so the
domain has the kind of definite test the vault associates with fast AI progress.

The evaluation design is also a useful case for [[Benchmark Optimization]]. The post discloses that
half the problems were picked from the subset the single-agent baseline found difficult. On the
vault's reading, that choice lowers the baseline by construction, so "nearly doubling" it partly
reflects how the test was built.

## Tensions / open questions

- **Small and first-party.** The benchmark has 20 problems, so the 95.0% top-1 figure rests on a
  single miss. The post reports no variance, repeated runs or confidence intervals.
- **A selection effect favours the team.** Half the problems were chosen from those that "proved
  difficult" for the single agent the team is compared against. *Vault reading:* this likely widens
  the team-versus-single-agent gap. It does not explain the team's own 19 of 20.
- **No matched-compute control.** The post reports no token or time budget for the team or the
  baselines, and no single agent given the team's budget or restarted in fresh sessions. In
  [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]], such a restarted agent erased an apparent
  swarm gain. The team also has tools and a simulator; whether the baselines had them is not stated.
- **Contamination is possible.** The problems come from a public database and their source papers
  are on PubMed Central. "Without looking up external databases" rules out retrieval at run time, not
  memorization in training. NMRGym's held-out split covers 18 of the 20.
- **Autonomy is described two ways.** The system is called "scientist-guided" but also said to work
  "entirely on its own". The benchmark presumably runs unattended, but the capture does not say.
- **The baselines cannot be checked from the text.** Other models' scores are only in a chart, so the
  vault cannot check "outperforming frontier AI models" or "nearly doubling".
- **What a rebuild reproduces.** A user's Antigravity rebuild from the technical report is new code
  written by agents, and may not match the authors' system.
- **Not a clinical result.** Like the vault's other drug-discovery sources, this stops short of the
  clinic. It verifies isolated molecules, and protein interactions are named as future work.

## Affected pages

- [[AI Drug Discovery]]
- [[Multi-Agent Coordination]]
- [[Benchmark Optimization]]

## Raw capture

- [[knowledge-base/raw/sources/Transforming raw NMR spectra into precise molecular structures]]

## Citations

- Source URL: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>
- Attribution: Hadi Tavassol (Visiting Faculty Researcher) and Eric First (Software Engineer),
  Google Research.
  - The capture's author field lists five items: "Hadi Tavassol", "Visiting Faculty Researcher",
    "and Eric First", "Software Engineer" and "Google Research". These are a byline split into
    pieces, and the captured body has no byline.
  - A read-only fetch of the public page confirmed the byline "Hadi Tavassol, Visiting Faculty
    Researcher, and Eric First, Software Engineer, Google Research". No content from the fetch is
    used.
- Date: published 2026-12-23 (captured 2026-12-25); the ID uses the publication date. A `utm_source`
  tracking parameter was removed from the URL.
- Paper: "Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data",
  arXiv 2612.28288 (not in the vault).

## Related pages

- [[AI Drug Discovery]]
- [[Multi-Agent Coordination]]
- [[Benchmark Optimization]]
- [[Agentic Testing]]
- [[LLM-as-a-Judge]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Joe Shirey et al - Designing Better Loops for Multi-Agent Coding]]
- [[Google DeepMind - AlphaFold Kinome - Mapping the Internal Wiring of the Cell]]
- [[Elliot Hershberg - What If Everything Goes Right]]
