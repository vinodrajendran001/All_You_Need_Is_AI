---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-24-alpha-signal-looped-transformers-local-ai
source_title: "How looped transformers are reshaping local AI"
source_author: "Alpha Signal"
source_url: ""
tags:
  - source/summary
  - recursive-architectures
  - on-device-reasoning
  - kv-cache
  - self-distillation
source_ids:
  - src-2026-12-24-alpha-signal-looped-transformers-local-ai
status: active
---

# Alpha Signal - How Looped Transformers Are Reshaping Local AI

## Summary

Alpha Signal compares two models built around a repeated middle stack with a Gemma retrofit for a
private compliance task. The newsletter argues that local hardware can accommodate more computation per
token when the extra passes reuse resident weights. The reported examples differ in whether depth is
fixed during design, chosen at inference or tuned for one application.

## Key claims

- Inkling 2 Mini runs its first and last six layers once and the middle twelve three times. That makes
  48 layer executions from 24 distinct layers, with 3.4B unique active parameters per token versus 5.4B
  when repeated use is counted.
- Dory 1.0 4B allows one, two or four passes through 20 shared layers between two eight-layer stacks.
  The newsletter reports SWE-bench Verified rising from 50.3% at one pass to 61.8% at four, while the
  weights stay fixed.
- FermiSense used a frozen teacher with extra answer information to train looped layers of Gemma 4 31B
  on the student's own outputs for 61 products. On unseen tender-compliance tasks, three passes gave
  84.7% accuracy with a 12-layer loop and 85.9% with 24 layers, against 83.1% for the base model.
- Replaying a block repeats matrix operations and usually adds separate cached keys and values for each
  pass. Dory offers a last-pass-only cache to limit that growth, with a reported but unquantified
  accuracy cost.

## Why it matters

Local deployment decisions need separate budgets for stored weights, work per token and memory per
sequence. A smaller output token count can hide a larger number of layer executions.

## Tensions / open questions

This undated newsletter capture has Alpha Signal links and image credits but no individual byline,
canonical URL or explicit capture date; the ID uses the ingest date. The examples are secondary reports,
not a common hardware test. The stated reduction to one-sixth of baseline errors does not follow from
the reported accuracy figures.

## Affected pages

- [[Recursive Architectures]]
- [[On-Device Reasoning]]
- [[KV Cache]]
- [[Alpha Signal]]

## Raw capture

- [[knowledge-base/raw/sources/How looped transformers are reshaping local AI]]

## Citations

- No canonical article URL in the clipping. Attribution is based on embedded links, not a verified byline.
- Attribution: Alpha Signal.

## Related pages

- [[Recursive Architectures]]
- [[On-Device Reasoning]]
- [[KV Cache]]
- [[Alpha Signal]]
- [[Sebastian Raschka - Mistral 5 Architecture Notes]]
