---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-31-facebookresearch-stem-fission
source_title: "facebookresearch/stem-fission: Stem Fission is a state of the art audio source separation model. It takes a song as input, and splits it into vocals, bass, drums, and other instruments."
source_author: "facebookresearch (repository owner)"
source_url: "https://github.com/facebookresearch/stem-fission"
tags:
  - source/summary
  - audio
  - open-weights
  - model-release
source_ids:
  - src-2026-12-31-facebookresearch-stem-fission
status: active
---

# facebookresearch - Stem Fission

## Summary

This is the README of the `facebookresearch/stem-fission` GitHub repository. Stem Fission is "a music
source separation model": it "takes a song and splits it into vocals, bass, drums, and other
instruments".

The README makes two quality claims:

- "At the time of release, it's state-of-the-art, providing extremely high quality results."
- "Human listeners rate the quality of its outputs just as highly as ground truth stems (on average)."

Neither claim comes with figures, a test set or a listening protocol in the capture. The README cites an
arXiv paper, "Stem Fission: Source Separation Using Pre-learned Embeddings" (Reuben Dunn, Labinot Polisi,
Zhentian Qian, Jiahui Cheng and Gene-Ping Yang, 2026), but the paper is not in the capture.

The repository ships three checkpoints, reference inference code, a command-line tool and a Python API.
Code and weights are MIT-licensed. Weights download from the Hugging Face repository
`facebook/stem-fission` on first use.

On attribution, the README never names Meta. Crediting the release to [[Meta]] rests on the
`facebookresearch` GitHub organization and the `facebook` Hugging Face namespace.

## Key claims

### Three checkpoints with published hardware needs

The README's table:

| Model | Input | Stems | Total parameters | Storage | vRAM at bf16 |
| --- | --- | --- | --- | --- | --- |
| `v1-Large` (default) | Song | vocals, drums, bass, other | 1034M | 4.1 GB | 7 GB |
| `v1-Small` | Song | vocals, drums, bass, other | 444M | 1.8 GB | 4 GB |
| `dereverb-v1-Large` | Isolated vocals | vocals, reverb | 909M | 3.6 GB | 7 GB |

Notes on the checkpoints:

- **v1-Large.** "our highest quality model".
- **v1-Small.** "our smaller model for on-device inference, and it runs around 40x faster than the large
  model". The README recommends it "when you need fast results, or when you need to run on consumer
  hardware".
- **dereverb-v1-Large.** Removes reverb from isolated vocals, "such as the vocals stem of the other
  models".

The "40x" figure has no stated hardware or quality setting. The two models default to different quality
settings: `v1-Small` to `medium` and the others to `highest`.

### A reference implementation, not a fast one

"This repository contains the reference inference code for the model." The README says inference "can be
optimized much further using tuned kernels". Those kernels "are not provided here, but are relatively
easy to create given this implementation".

Other requirements and behavior:

- Python 3.11 or later; "A GPU is strongly recommended."
- WAV works out of the box. FLAC and MP3 need TorchCodec system libraries.
- Output stems are "32-bit float files with the length and sample rate of the song".
- The Python API accepts one or two channels "at any sample rate" and returns stereo tensors.

### Quality settings trade passes for time

Songs are separated "in overlapping chunks of 8 seconds", and `v1-Large` "can refine its estimates in
several passes". The `--quality` setting controls both the overlap and the number of passes:

| Quality | Passes (`v1-Large` only) | Chunks per sample | Time, `v1-Large` | Time, `v1-Small` |
| --- | --- | --- | --- | --- |
| `medium` | 1 | 2 | 1× | 1× |
| `high` | 3 | 2 | 3× | 1× |
| `highest` | 3 | 4 | 6× | 2× |

"`v1-Large` runs one network per stem, so separating *only* the vocals (or bass, or drums) takes one third
of the time." `v1-Small` "separates everything jointly", so that saving does not apply to it.

### Residual stems

"The `other` stem of `v1-Large` and the `reverb` stem of `dereverb-v1-Large` are the residuals after
subtracting the other stems, rather than a model output specifically for other instruments."

This fits the one-third figure above: `v1-Large` has three dedicated networks and a residual fourth stem.
That reading is an inference from the README, which does not state it.

### License and provenance

"The code and the weights are released under the MIT license." The audio-encoder weights
(`stem-fission-*-encoder-*.pt`) "are derived from PupuM2D", a separate GitHub project (`sizigi/PupuM2D`).
They are "also covered by its MIT license". The capture does not describe the method behind the paper
title's "Pre-learned Embeddings".

## Why it matters

For [[Meta]], this is another research release, alongside the Lean code-proof work already on that page.
The evidence is thinner, though: a README with self-described quality and an uncaptured paper, rather
than a first-party post with internal results.

For [[Open Model Ecosystems]], the release does several things that page cares about:

- **It ships the pieces together.** Code, weights and a citable paper arrive in one release, under a
  permissive license.
- **It states deployability up front.** The publisher gives storage and vRAM at bf16 for each
  checkpoint, plus a smaller model aimed at on-device use.
- **It leaves speed to others.** The tuned kernels that would make inference fast are left to
  downstream users. Practical speed therefore depends on the ecosystem, not the release.
- **It discloses a derivative.** It states that part of its weights derives from a third-party MIT
  project. The derivative relationship is disclosed in the README's license section.

For [[Neural Text-to-Speech]], the link is the watermark question. That page records that Google gives no
evidence SynthID survives "re-recording, stem extraction or remixing". A freely licensed, locally runnable
separator, which its makers call state of the art, makes stem extraction an ordinary operation. The
README says nothing about watermarks, so whether separation preserves or removes such marks remains
untested in the vault.

## Tensions / open questions

- **Quality claims without figures.** The "state-of-the-art" claim and parity with ground-truth stems
  "(on average)" come with no metric, listener count, test set or comparison models in the capture. The
  arXiv paper would need to be read to check them.
- **"At the time of release".** The claim is explicitly time-bound.
- **Unclear speed basis.** The "around 40x" speed-up is unqualified. It might compare models at their
  different default quality settings, but the README does not say.
- **Residual stems.** The `other` stem of `v1-Large` and the `reverb` stem of `dereverb-v1-Large` are
  residuals, so errors in the dedicated stems plausibly end up in them. The README does not quantify
  this.
- **Downstream use.** Clean, dereverberated vocals are the kind of reference audio voice cloning needs.
  The README has no use policy or provenance discussion. It does not discuss misuse either way.
- **Attribution.** Meta is not named in the README. The organization and Hugging Face names are strong
  evidence, but the paper's affiliations are not in the capture.

## Affected pages

- [[Meta]]
- [[Open Model Ecosystems]]
- [[Neural Text-to-Speech]]

## Raw capture

- [[knowledge-base/raw/sources/facebookresearchstem-fission Stem Fission is a state of the art audio source separation model. It takes a song as input, and splits it into vocals, bass, drums, and other instruments]]

## Citations

- Source URL: <https://github.com/facebookresearch/stem-fission> (the `utm_source` parameter has been
  removed).
- Attribution: facebookresearch (repository owner). The README never names Meta. The weights are hosted
  at `huggingface.co/facebook/stem-fission`. The TorchCodec link to `meta-pytorch` is a dependency, not
  evidence of authorship.
- Paper (cited in the README, not captured): Dunn, Polisi, Qian, Cheng and Yang, "Stem Fission: Source
  Separation Using Pre-learned Embeddings", arXiv 2612.27694, 2026.
- Date: no publication date is given. The ID uses the capture's `created` date, 2026-12-31.

## Related pages

- [[Meta]]
- [[Open Model Ecosystems]]
- [[Neural Text-to-Speech]]
- [[Google DeepMind - Lyria 4 - Evolving Music Generation into Co-Production]]
- [[Hugging Face]]
- [[google - GNM]]
