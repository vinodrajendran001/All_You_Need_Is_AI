---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-21-jaff-language-model-built-by-hand
source_title: "A Language Model Built by Hand"
source_author: "Geby Jaff"
source_url: "https://www.vals.ai/research/hand-built-language-model"
tags:
  - source/summary
  - weight-space-programming
  - language-modeling
  - compression
  - multi-agent-coordination
source_ids:
  - src-2026-12-21-jaff-language-model-built-by-hand
status: active
---

# Geby Jaff - A Language Model Built by Hand

## Summary

Jaff gave two teams of 100 Codex agents a fixed byte-level Transformer engine and a
100-million-parameter budget, including zeros. Over 73 hours they wrote a language predictor and
task-specific solvers whose weights could be traced to source code. The experiment prohibited fitting
weights or importing corpus counts, but allowed prior knowledge, practice examples and repeated
aggregate scores. Jaff compares the resulting model with conventional compressors and probes whether its
programs work outside the original tests.

## Key claims

- The final network was 1,024 layers deep, 463 channels wide and 96.4% zeros. It combined a register
  machine and private scratch tokens for solving problems with hand-priced tables and checks of earlier
  predictions for reading text.
- On the final 5 MB of enwik8, its predicted probabilities implied 1.54 bits per byte, versus 1.85 for a
  PPMd archive of the same bytes. The model reset after at most 4,095 text bytes; PPMd could use the
  entire stream.
- The model solved all 400 arithmetic items and 94.3% of the sampled BIG-Bench Hard questions, but only
  about 39% on each hidden code benchmark and 28.4% on GSM8K. Routing by question format and keywords
  helps explain why the same Python tasks passed 27/40 in one prompt format and 34/40 in another.
  One instruction also appeared in the practice set with different tests.
- After the run, it solved 100/100 larger arithmetic tests and 32/40 new, relatively easy word problems.
  A repeated invented name fell from 39.5 to 6.2 bits on second mention without any weight change, yet
  unconstrained generation often degenerated into repetition.

## Why it matters

The experiment separates what a Transformer can execute from how a useful program gets into its weights.
Some apparent learning within a passage can be engineered as a fixed rule for reusing recent evidence.

## Tensions / open questions

The builders were trained models with prior knowledge. One team could compile programs, and both could
revise designs against repeated scores on the same tests. Jaff's source scan cannot exclude all leakage.
The bit estimate excludes model distribution and is not a measured archive size; random bytes cost 25
bits each, against 8 for uniform guessing.

## Affected pages

- [[Weight-Space Programming]]
- [[Language Modeling as Compression]]
- [[Mechanistic Interpretability]]
- [[Multi-Agent Coordination]]

## Raw capture

- [[knowledge-base/raw/sources/A Language Model Built by Hand]]

## Citations

- Source URL: <https://www.vals.ai/research/hand-built-language-model>
- Attribution: Geby Jaff.

## Related pages

- [[Weight-Space Programming]]
- [[Language Modeling as Compression]]
- [[Mechanistic Interpretability]]
- [[Multi-Agent Coordination]]
- [[Clara Meister et al - In Scaling We Trust]]
