---
type: entity
created: 2026-10-30
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - edge-ai
  - privacy
source_ids:
  - src-2026-10-27-bytebytego-apple-on-device
  - src-2026-12-08-apple-simplefold2
  - src-2026-12-14-stratechery-ai-computers
  - src-2026-12-24-troughton-smith-end-of-an-era
status: active
---

# Apple

## What it is

Apple is represented here through a secondary account of its on-device foundation-model stack
and Private Cloud Compute (PCC), [[ByteByteGo - How Apple Fits an LLM on Your iPhone]], and through a
first-party research release, SimpleFold2.

An outside strategy essay, [[Stratechery - AI Computers]], adds a critique of Apple's AI product
direction. It is opinion, not a source of product facts.

## Why it matters here

The case links five deployment decisions that are often discussed separately: a small shared
base, low-bit weight storage, cross-layer KV sharing, task-specific LoRA adapters, and routing
to a remote service when local capability is insufficient.

The memory numbers refer to different objects. The earlier approximately 3B model's **3.7-bit
average** gives about **1.39 GB of weights**, not a whole-application footprint. A later recipe
uses **2-bit decoder weights / 4-bit embeddings**; the reported **37.5% saving** instead
concerns KV-cache memory. Adapter storage and operating-system requirements remain separate.

## Open research models with MLX support

[[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]] is a first-party GitHub README from Apple's `apple-aiml-research` organization. It releases
SimpleFold2, a [[Flow Matching]] model that predicts all-atom structures of protein, DNA, RNA and
ligand complexes using "standard transformer blocks". It ships five structure models in four sizes,
from 155M to 3.3B parameters (two 3.3B variants differ in training data), plus a 3.5B confidence
model. It runs with PyTorch on GPUs and natively with MLX on Apple silicon. On an M2 Max MacBook Pro
with 64 GB, the 3B model predicted a 330-token kinase example in "about 85 s once the weights are
downloaded" (the first run took 110 s). The README says "the MLX backend gives the same structures as
PyTorch on the CPU" for a given seed. This is Apple releasing research models that run locally on its
hardware, separate from the on-device product stack above. The README reports no accuracy
benchmarks, and the timing is a single example without MSAs. See [[Transformer Architecture]].

## An outside strategy critique: the iPhone as access point, not hub

[[Stratechery - AI Computers]] disputes CEO John Ternus's September keynote framing of the iPhone as
an "intelligent personal hub", calling it "deeply, profoundly wrong" and comparing it to how Microsoft
described Windows CE (1996) and Windows Mobile 6 (a month after the iPhone was announced). Its
diagnosis: "Siri is designed to work with apps", and Apple's attempt to make Siri work with the app
ecosystem "is a millstone around its neck". "Apps were Apple's biggest advantage in the deterministic
software era; they are their biggest obstacle in the probabilistic one." The proposed remedy is to
make Siri an agent that does not depend on apps, and to "dramatically expand the number of hardware
devices it makes": glasses, Homeviews, "mics and cameras and everything in between". That is "one AI
with tons of devices". This is opinion. Its product details (iPhone Duo, Air, Handoff, the CEO
change) appear only in this essay. Its cloud-agent premise pulls against the on-device and Private
Cloud Compute stack described above. See [[Generative User Interface]].

## An app developer separates experiments from shipping work

[[Steve Troughton-Smith - End of an Era]] describes moving new side projects out of a hand-written Xcode workflow and using coding agents
for Swift applications and emulation. The developer still works by hand on his production apps. His
call for an agent-driven Xcode is a prediction about tooling, not an Apple announcement or evidence
that the experiments could ship unchanged.

## Evidence boundary

The ByteByteGo account supplies mechanisms, not measured battery, thermal, or sustained-latency outcomes.
Its closing AFM 3 specifications and PCC placement on NVIDIA/Google Cloud lack claim-specific
supporting references and are not treated here as verified product facts. PCC also changes the
trust boundary rather than making cloud processing on-device: the account relies on verified
authorized software and encrypted delivery.

## Related pages

- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
- [[ByteByteGo]]
- [[On-Device Reasoning]]
- [[Small Language Models]]
- [[Model Quantization and Efficiency]]
- [[KV Cache]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Confidential Computing]]
- [[Apple - SimpleFold2 - Efficient Biomolecular Co-folding with Transformers]]
- [[Flow Matching]]
- [[Transformer Architecture]]
- [[Stratechery - AI Computers]]
- [[Generative User Interface]]
- [[Steve Troughton-Smith - End of an Era]]
