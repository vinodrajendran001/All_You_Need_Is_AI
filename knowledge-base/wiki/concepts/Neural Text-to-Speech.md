---
type: concept
created: 2026-08-30
updated: 2026-12-31
tags:
  - concept
  - speech
  - on-device
  - open-models
source_ids:
  - src-2026-08-30-halo-research-sopro-v2
  - src-2026-08-31-docmilanfar-lagrangian-flow-matching
  - src-2026-11-12-liquid-ai-liquidcodec
  - src-2026-12-15-google-lyria-4
  - src-2026-12-31-facebookresearch-stem-fission
status: active
---

# Neural Text-to-Speech

## Definition

Neural text-to-speech (TTS) converts text into a waveform using learned models, typically in three
stages: a text encoder, an acoustic model that predicts an intermediate audio representation such as
a mel spectrogram, and a vocoder that renders that representation as audio. Voice cloning conditions
the acoustic stage on a short reference sample of a target speaker.

## Why it matters

TTS is the output half of any voice interface, and it is where the latency budget in
[[Real-Time Voice AI]] is usually spent. It is also one of the clearest cases where a small,
locally-run model is genuinely competitive with a hosted one — which makes privacy and offline
operation available rather than aspirational.

## Current synthesis

### A modern small TTS stack, component by component

[[Halo Research - Sopro V2 On-Device Text-to-Speech]] documents a 120M-parameter open voice-cloning
model and, unusually, records what was *replaced* and why.

| Component | Earlier choice | Replacement | Reason |
| --- | --- | --- | --- |
| Text vocabulary | Llama 128k | SentencePiece 8,192 | The inherited 384-dimensional embedding table consumed ~49M parameters; a smaller vocabulary reduces overhead |
| Backbone | Convolutional | Transformer decoder | Long-range consistency |
| Acoustic head | Discrete codebooks | Mel-based flow matching | A continuous target avoids codebook quantization artifacts |
| Speech tokenizer | WavLM-distilled Mimi | ASR-aligned FSQ warm-started from Whisper large-v3 | Removed a **7% WER floor** imposed by the distilled tokenizer |
| Vocoder | — | Vocos, plus a causal 3-frame-lookahead variant | Streaming with bounded latency |

The vocabulary finding is the sharpest lesson for small models generally: inheriting an LLM's
tokenizer can spend half the parameter budget on capability the task does not use. See
[[Small Language Models]].

### Training recipe: teacher, preference optimization, distillation, reflow

1. Train a **0.5B teacher**.
2. Run **three rounds of DPO**. GRPO **destabilized the model**, so preference optimization was used
   instead — a data point against [[Group Relative Policy Optimization]] in continuous-output domains,
   though the mechanism is not diagnosed.
3. **Distil to 120M.** The student was reported as **more stable than its teacher**, which cuts
   against the usual assumption that distillation only loses.
4. **Reflow the acoustic flow-matching solver from 32 steps to two** — a reported **16x
   acoustic-head speedup**, not a 16x end-to-end TTS result. Near-parity after reflow is the
   authors' claim; the published base/Turbo tables also change model size.

The reflow step is the structural analogue of the token-budget reductions in
[[Reasoning Effort Control]]: a large inference saving obtained entirely during training, by changing
what the model needs to compute rather than how fast it computes.

### Performance and the limits of the quality claim

Reported for **120M Sopro V2 Turbo**: **0.24 real-time factor on an M3 CPU** offline,
**~300 ms time-to-first-audio on M3** streaming, and **0.07 RTF on an H100 offline**.
All are **single-stream PyTorch, default settings, no batching**. On Seed-TTS test-en the model
**beats ground-truth WER** — synthesized speech
transcribed more accurately than the original human recordings.

That last number is easy to over-read. Beating ground-truth WER reflects clarity *and* the noisiness
of the reference audio; it says nothing about naturalness or speaker fidelity, which WER cannot
measure. The vault's [[Real-Time Voice AI]] page already records that voice quality lacks a good
single metric, and this is the same gap seen from the synthesis side.

### The watermarking refusal

Sopro V2 ships **no watermark, deliberately**. The argument: in an open pipeline a watermark is
trivially removable, so shipping one provides **false safety** rather than real provenance. This is an
honest position and worth recording as such — but it leaves voice-cloning misuse entirely
unaddressed, and the source offers no alternative mitigation.

A hosted music model takes the opposite position. [[Google DeepMind - Lyria 4 - Evolving Music Generation into Co-Production]] says "every generated or edited track carries an imperceptible SynthID audio watermark", which anyone can check in the Gemini app or at synthid.com. It also offers to "start from a voice recording to generate an original song in that vocal style". The two positions need not conflict. A watermark applied by a closed service the user cannot bypass is a different object from one in an open pipeline that "trivially" strips it. Neither source shows the watermark's robustness. Google gives no evidence that SynthID survives re-recording, stem extraction or remixing, the edits Lyria 4 itself makes easy. The footnote governing voice-recording use is missing from the capture.

## A reported acoustic-head gain is not a proof of a general geometric mechanism

Sopro's flow-matching component predicts mel spectrograms; its **Vocos vocoder is a separate
component**. The earlier description of this result as a flow-matching vocoder conflated the two.

[[@docmilanfar - A Lagrangian View of Flow Matching]] proposes a target-drift explanation for
few-step generation, but its advection identity does not force straight paths or guarantee
uncertainty elimination. The source summary records a curved-flow counterexample. Sopro's
reported subsystem result neither proves those implications nor makes solver steps the only
source of streaming latency.

[[Flow Matching]] now keeps the training-path intuition, the mathematical limits, and this
first-party engineering result separate. Measure acoustic-head work, full-pipeline latency,
intelligibility, and speaker similarity rather than substituting any one for all the others.

## The codec underneath the acoustic model

[[Liquid AI - LiquidCodec High-Fidelity Audio Tokenization]] makes the speech tokenizer the variable
in a controlled TTS experiment. It trains TTS models on four codecs with fixed data (**101,000** hours
across six languages), identical batches and the same compute. Each model uses an LFM3-1.7B backbone
plus a six-layer depth decoder. Models trained on LiquidCodec tokens score the highest UTMOSv2
naturalness on all eight test sets. The text claims the best WER/CER on four of eight, though the
table bolds a LiquidCodec row on five, counting a Q4_0 win on FLEURS French. NanoCodec wins FLEURS
Mandarin and Korean, and X-Codec 2 wins Japanese. Like Sopro V2 in the table above, LiquidCodec
replaces a Mimi tokenizer with FSQ, here the grouped form, so that codebooks can be predicted in
parallel. Unlike Sopro V2, it keeps a discrete generation target rather than moving to a continuous
mel head. This is a vendor comparison with three seeds. It does report naturalness alongside WER,
which partly answers this page's first open question. See [[Neural Audio Codec]].

## An open separation model makes one watermark question testable

[[facebookresearch - Stem Fission]] describes a music separator that produces vocals, bass, drums and other stems. It is not a
speech synthesizer. It matters here because a provenance claim about a mixed track and a claim about
a separated vocal are different. The README gives no watermark evaluation, so it supplies no
evidence either way about the survival of the marks discussed above.

## Open questions

- What metric should replace WER for TTS quality? Naturalness and speaker fidelity are the properties
  that matter and neither is captured. LiquidCodec's TTS comparison reports UTMOSv2 naturalness
  alongside WER, but still no speaker-fidelity metric for its TTS models.
- Why did GRPO destabilize training where DPO worked? If this generalizes to continuous-output
  domains it matters well beyond speech.
- Why was the distilled student more stable than its teacher? If distillation is acting as a
  regularizer, that is a general result being reported as an aside.
- Is there any provenance mechanism for open-weight voice cloning that is not trivially defeated?
- How do these latency figures hold up across device thermal states and longer utterances? Single
  configuration numbers with no variance are reported.

## Related pages

- [[Real-Time Voice AI]]
- [[Small Language Models]]
- [[On-Device Reasoning]]
- [[Knowledge Distillation]]
- [[Diffusion Models]]
- [[Direct Preference Optimization]]
- [[Model Quantization and Efficiency]]
- [[Open Model Ecosystems]]
- [[Halo Research - Sopro V2 On-Device Text-to-Speech]]
- [[Flow Matching]]
- [[@docmilanfar - A Lagrangian View of Flow Matching]]
- [[@docmilanfar]]
- [[Neural Audio Codec]]
- [[Liquid AI - LiquidCodec High-Fidelity Audio Tokenization]]
- [[Liquid AI]]
- [[Google DeepMind - Lyria 4 - Evolving Music Generation into Co-Production]]
- [[Google DeepMind]]
- [[facebookresearch - Stem Fission]]
