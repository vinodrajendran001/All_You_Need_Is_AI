---
type: entity
created: 2026-12-31
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - local-inference
  - model-compression
  - speech-recognition
source_ids:
  - src-2026-12-11-fermion-research-phonon-nano
  - src-2026-12-27-alphasignal-fermion-neutrino-2
  - src-2026-12-23-fermion-research-neutrino-2
status: active
---

# Fermion Research

## What it is

A developer of small speech-recognition models and compressed language models for local inference.
The two releases here reach small footprints in different ways.

## Why it matters here

Phonon Nano was trained from scratch. Neutrino-2 compresses an existing reasoning model and ships a
runtime for the packed weights. A download size alone says little about either system's working
memory or speed.

## Notes

[[Fermion Research - Introducing Phonon Nano]] describes an 8.4 MB English speech recognizer. Fermion reports a 14.59% average word error rate
across seven public English test sets with cased, punctuated output.

[[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] starts from [[Thinking Machines]]' Inkling-2-Mini. The weight file occupies 4.80 GB, against
19.53 GB for the official release and 52.14 GB for 16-bit weights. Fermion reports 6.3 GB total RAM
with a 131,072-token context using its compressed cache. The optional draft head and the output
format matter to its speed results.

[[Alpha Signal - Fermion Squeezes a 26B Reasoner Into 4.80 GB]] explains the release four days later. Its figures come from the same launch, not an independent
run.

## Related pages

- [[Fermion Research - Introducing Phonon Nano]]
- [[Alpha Signal - Fermion Squeezes a 26B Reasoner Into 4.80 GB]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[On-Device Reasoning]]
- [[Real-Time Voice AI]]
- [[Model Quantization and Efficiency]]
- [[KV Cache]]
- [[Speculative Decoding]]
