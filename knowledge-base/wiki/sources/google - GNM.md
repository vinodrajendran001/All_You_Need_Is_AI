---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-25-google-gnm
source_title: "google/GNM: An open ecosystem of parametric human models and perception stacks, starting with GNM Head."
source_author: "google (repository owner)"
source_url: "https://github.com/google/GNM"
tags:
  - source/summary
  - computer-vision
  - open-weights
  - model-release
source_ids:
  - src-2026-12-25-google-gnm
status: active
---

# google - GNM

## Summary

This is the README of the `google/GNM` GitHub repository, for the "GNM Ecosystem". GNM stands for
"Generative aNthropometric Model" and is "pronounced as genome … in reference to the human genome". The
README says GNM "strives to be the most accurate and complete 3D parametric human model".

The field is 3D Morphable Models (3DMMs), which the README describes as "widely used across computer
vision, computer graphics, and generative AI for representing human geometry and appearance". GNM
"introduces a state-of-the-art family of parametric statistical human models and its associated
perception stack".

The current open-source release has two parts:

- **GNM Shape.** This covers **GNM Head**, "our high-fidelity statistical 3D model of the human head",
  and a preview of **GNM Body**, "our unified 3D model of the full human body, head, and hands".
- **GNM Head Prediction.** This is "our monocular inference and fitting suite".

Everything is "released under the Apache 2.0 permissive license suitable for both non-commercial and
commercial applications".

The capture contains no accuracy figures, comparisons or dataset description. The quality claims rest
on a technical report that is linked but not captured.

On attribution, the README never names Google or Google DeepMind. The repository sits in the `google`
GitHub organization and its project page is on `google.github.io`. The 32 authors in the GNM Head citation
are listed without affiliations.

## Key claims

### Packages

- **GNM Head.** "head and face geometry with controllable skin, eyeballs, teeth, and tongue, plus
  semantic parameter sampling". Its technical report is "GNM Head: A Generative aNthropometric Model of
  the human head" (arXiv 2607.23687).
- **GNM Body (Preview).** "unified full body, head, and hands geometry with decoupled skeletal and
  soft-tissue identity, facial expressions, and articulated pose".
- **GNM Shape backends.** It "Includes multi-framework backend support for **NumPy**, **JAX**,
  **PyTorch**, and **TensorFlow**."
- **GNM Head Prediction.** An "Inference and optimization suite" that "converts unconstrained RGB
  images and monocular video into expressive 3D GNM Head meshes". Its teaser image goes from input
  video to 2D landmarks, to a fitted 3D GNM Head, to an OpenXR character.

### A staged release with a roadmap

The News section dates the pieces:

| Date | Release |
| --- | --- |
| 2026-07-28 | "Official technical report for the GNM Head" |
| 2026-12-17 | GNM Prediction, "the very first release in our perception stack" |
| 2026-12-21 | A "preview of the human body model" |

The roadmap is broader than what has shipped: "a comprehensive suite of statistical models complemented
by perception and analysis technology". The project's title calls it an ecosystem "starting with GNM
Head".

### Practical requirements

- **Python.** Python 3.12+ ("tested with Python 3.12 and 3.13").
- **Rendering.** GNM Prediction renders meshes and avatars with Mitsuba. By default Mitsuba runs on Dr.Jit's
  `llvm_ad_rgb` CPU backend, which needs LLVM, "unless you pass `device=RenderDevice.GPU` on an NVIDIA
  CUDA GPU". Platform notes cover Linux, macOS and Windows. On Windows, the PyPI wheels "do not bundle
  `LLVM-C.dll`".
- **Video and checkpoints.** The video examples need `ffmpeg`. Loading checkpoints from Kaggle
  (`GNMRemoteSource.KAGGLE`) is optional and needs `kagglehub`.
- **Installation.** The whole ecosystem installs from a clone with `pip install -e ".[all]"`. Components
  can also be installed separately.

## Why it matters

For [[Open Model Ecosystems]], GNM is an open release outside language models. It is also explicitly
framed as an ecosystem rather than a single checkpoint. Several of that page's forces show up:

- **Adaptability.** It has a permissive license that names commercial use, and it invites external
  contributions.
- **Deployability across runtimes.** The same shape models are offered in four numerical frameworks.
- **A stack beyond the weights.** The perception part depends on a renderer, Mitsuba with Dr.Jit and
  LLVM, plus `ffmpeg`. These are runtime prerequisites installed separately, with different steps
  per platform.

It also shows that openness can arrive in stages. A technical report came first, in July. The fitting
suite and a body-model preview followed in mid-December, and the roadmap promises more. What is "open"
at any moment is therefore a subset of what is announced.

The vault has no page on 3D human modeling or 3DMMs. This summary records the release without creating
one.

## Tensions / open questions

- **No figures.** The "state-of-the-art" and "most accurate and complete" claims carry no metrics,
  baselines or datasets in the capture. The arXiv report would need to be read to check them.
- **Training data not described.** A statistical model of human heads and bodies is built from data
  about people. The README does not say what data was used, how consent was handled, or how diverse
  the subjects were.
- **Preview status.** GNM Body is a "preview", and the README does not say what may change before a
  full release.
- **Inconsistent naming.** The perception component is called both "GNM Head Prediction" and "GNM
  Prediction".
- **Attribution.** The `google` organization and `google.github.io` domain are the only evidence of who
  built it. No team, lab or affiliation is named, so this summary does not link it to [[Google DeepMind]]
  or any other entity page.

## Affected pages

- [[Open Model Ecosystems]]

## Raw capture

- [[knowledge-base/raw/sources/googleGNM An open ecosystem of parametric human models and perception stacks, starting with GNM Head]]

## Citations

- Source URL: <https://github.com/google/GNM> (the `utm_source` parameter has been removed).
- Attribution: google (repository owner). The README names no organization or lab as the author. The
  technical report lists 32 authors, from S. Ploumpis to S. Zafeiriou, without affiliations.
- Technical report (cited, not captured): "GNM Head: A Generative aNthropometric Model of the human
  head", arXiv 2607.23687, 2026.
- Date: no publication date is given. The ID uses the capture's `created` date, 2026-12-25. The README's
  latest News entry is dated 2026-12-21.

## Related pages

- [[Open Model Ecosystems]]
- [[facebookresearch - Stem Fission]]
- [[Hugging Face - State of Open Models Summer 2026]]
