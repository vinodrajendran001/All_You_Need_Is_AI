---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-10-google-deepmind-alphafold-kinome
source_title: "AlphaFold Kinome: Mapping the internal wiring of the cell"
source_author: "AlphaFold Kinome team (Google DeepMind)"
source_url: "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/"
tags:
  - source/summary
  - scientific-ai
  - biology
  - protein-structure
  - calibration
source_ids:
  - src-2026-12-10-google-deepmind-alphafold-kinome
status: active
---

# AlphaFold Kinome: Mapping the Internal Wiring of the Cell

## Summary

[[Google DeepMind]] announces AlphaFold Kinome, a molecular biology model "built on AlphaFold 3" that
predicts which kinase attaches a phosphate tag to which site on a target protein. Kinases, collectively
the kinome, are the enzymes that flip proteins on and off to pass signals such as growth cues or DNA
damage through a cell. The post says that for "more than 95% of known protein phosphate sites across
species, scientists still do not know which kinase flips the switch", so the cell's signaling
"wiring diagram" is mostly missing. With EMBL-EBI, the team is releasing "more than 150 million kinase
signaling predictions across six species" in the AlphaFold Database, free for non-commercial research,
plus an AlphaFold Kinome Science Skill for Google Antigravity.

The post is a first-party launch announcement. It links a preprint ("Structure-based prediction of
kinase signalling across evolution") that the vault has not read, so every benchmark figure below is
the developer's own and is not independently reproduced.

## Key claims

### The mechanism: model the whole interacting unit in 3D

The existing routes are slow. Confirming which kinase modifies a protein "requires a complex and
time-consuming wet-lab assay". The faster approximation tests kinases one by one against short protein
fragments (peptides), which is still "time-intensive and costly" and misses how full-length proteins
fold and meet. Static structure predictors also do not show transient interactions.

AlphaFold Kinome instead models "the kinase, full-length target protein, and essential chemical
cofactors together in 3D space". Because it treats them as one interacting unit, the post says it can
capture effects peptide screening misses, "including distant docking interactions between the kinase
and protein substrate". For each site it ranks every candidate kinase from most to least likely.

### Ranking accuracy on human sites

The evaluation uses "unseen human sites against all 372 active human serine and threonine kinases",
the enzymes that add "more than 90% of the cell's phosphate tags". The metric is where the
highest-ranked known kinase lands in the model's list. The text says a known kinase "typically appears
in the top 12 predictions for tested sites, compared to the top 33 for wet-lab peptide screens", which
"would cut the typical shortlist" a biologist needs to test "by nearly two-thirds". A figure heading
says the model outperforms wet-lab peptide screens, sequence-based models, and general-purpose
AlphaFold 3.

### Confidence scores that allow abstention

Two scores accompany each ranking:

- **Pairwise interaction probability**: how strongly one kinase matches one target site.
- **Site trust score**: an estimate of how many true kinase partners appear in a site's top 10,
  sorted into five tiers from Very Low to Very High.

The top four tiers "contain roughly 80% of catalogued human protein sites". In the human Very High
tier, the true kinase reaches "a median rank of 5, approaching ground-truth accuracy". A chart shows
the true-kinase rank falling across tiers (diamonds labelled 50, 31, 17, 8 and 5) while accuracy in
the top 10 rises from about 20% to 80%. On Very Low sites the tier "flags predictions for abstention
rather than pushing scientists to rely on a weak guess". The post adds that, across human
mass-spectrometry measurements, low trust scores "correlated with noisy lab detections", so
abstention may also steer scientists away from experimental artifacts.

### Zero-shot transfer to fission yeast, checked in live cells

The model was "trained only on human and mouse data". On the fission yeast *Schizosaccharomyces
pombe*, which diverged from mammals "more than 1 billion years ago", with "zero yeast training
examples", it placed the true kinase "at a median rank of 4 across all 109 active yeast kinases" and
beat peptide-screening predictions. The post says this recovered canonical yeast pathways "from
scratch" and spotted missing links in a conserved cell-division pathway.

Sir Paul Nurse's laboratory at the Francis Crick Institute engineered live yeast so that Ark1, an
essential cell-division kinase, could be switched off on demand. "Within minutes", newly predicted
targets lost their phosphate tags, including previously unlinked targets in chromosome separation and
nuclear RNA processing. This is the post's one wet-lab confirmation, and it concerns one kinase.

### Release and the agent layer

Precomputed predictions cover humans, mouse, fruit fly, nematode worm, budding yeast, and fission
yeast. The post concedes that 3D chemistry says only whether a kinase *can* modify a target; in a cell
both proteins "must also meet in the right tissue, compartment, and moment in time". The Antigravity
skill is meant to close that gap by letting agents combine the predictions with expression and
localization data and models such as AlphaGenome. In one demonstration a Gemini agent combined
AlphaFold Kinome with public cancer datasets and traced how tumor-suppressor mutations link through
kinase signaling to a metabolic regulator, recovering "a biologically established pathway whose kinase
link is easily missed by peptide-screen models". That is a single, unquantified example. The post
closes by framing the work as a step toward a "virtual cell".

## Why it matters

The vault's [[AI Drug Discovery]] page separates two layers: manufacturing new biological
measurements and training agents to gather existing evidence. AlphaFold Kinome is a third kind of
contribution: a structure-based predictor that turns an unmapped space into ranked, testable
hypotheses, with a wet-lab follow-up as the check. Its most reusable design choice is the trust tier
that recommends abstention, a calibrated "don't use this" signal rather than a forced answer. The
release also shows a domain model distributed as an [[Agent Skill]] inside a general agent product,
not only as a database or API. It extends the AlphaFold 3 lineage that
[[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]] uses as its reference
sampler.

## Tensions / open questions

- **All figures are first-party.** No independent replication, and the preprint is not captured.
- **"Typically" versus "on average".** The text says a known kinase "typically" appears in the top 12;
  the figure caption says "top 12 out of 372 candidates on average". The capture does not say whether
  this is a mean, a median, or something else.
- **Chart text differs.** One alt text says the rank falls "from 50 to 5", another "from about 60 to
  5"; both say accuracy rises from 20% to 80%.
- **"Approaching ground truth" is undefined.** Known kinase assignments are themselves incomplete,
  since more than 95% of sites lack one, so the ranking metric only tests against the known minority.
- **Abstention coverage.** The trusted tiers cover about 80% of catalogued human sites, leaving roughly
  a fifth flagged as low-confidence; the post does not give yeast or other species' coverage.
- **Possible, not actual.** The post itself notes that predicted chemistry does not establish
  co-location in a cell; the live-cell check covers one kinase in one species.
- **From signaling to therapy.** The post mentions cancer mechanisms and faster screening but reports no
  drug-discovery outcome.

## Affected pages

- [[Google DeepMind]]
- [[AI Drug Discovery]]
- [[Agent Skill]]

## Raw capture

- [[knowledge-base/raw/sources/AlphaFold Kinome Mapping the internal wiring of the cell]]

## Citations

- Canonical URL: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/>
  (the captured link carried a `utm_source` tracking parameter, removed here).
- Published December 10, 2026 on the Google DeepMind blog (capture frontmatter); captured December
  14, 2026. The capture's author field is "AlphaFold Kinome team"; the publisher is Google DeepMind,
  per the URL and the acknowledgements, which also credit the Francis Crick Institute, EMBL-EBI, and
  "broader support" from Isomorphic Labs.

## Related pages

- [[Google DeepMind]]
- [[AI Drug Discovery]]
- [[Agent Skill]]
- [[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]]
- [[Daphne Koller - Getting Data to Grow in a Dish]]
- [[Bojan Jakimovski - Teaching an Open Model to Do Science]]
- [[Transformer Architecture]]
- [[Automated AI Research]]
