---
type: source-summary
created: 2026-12-18
updated: 2026-12-31
source_id: src-2026-12-11-fermion-research-phonon-nano
source_title: "Introducing Phonon Nano"
source_author: "Fermion Research"
source_url: "https://www.fermionresearch.com/research/phonon-nano/"
tags:
  - source/summary
  - speech-recognition
  - on-device
  - small-models
  - benchmarks
source_ids:
  - src-2026-12-11-fermion-research-phonon-nano
status: active
---

# Introducing Phonon Nano

## Summary

Fermion Research launches **Phonon Nano**, an **8.4 MB** English automatic speech recognition (ASR) model. The post notes that "one minute of CD-quality audio takes more space than the entire model". It is "our first pretrain. The network is our own design, and we trained it from scratch."

On the seven public English test sets of the Open ASR Leaderboard it averages **14.59%** word error rate (WER) with cased, punctuated output. That beats Whisper-tiny.en (**15.85%**), Moonshine-tiny (**15.87%**) and Cactus Whistle (**16.01%**), "models nine, six and two times its size". The launch also claims three more results:
- On the AMI meeting corpus it beats both 145 MB Whisper-base checkpoints "at one seventeenth of their size".
- It emits nothing on digital silence.
- It transcribes an hour of audio in **1.8 s** on an M5 MacBook.

Every number is first-party. The size comparisons use fp16 weights for Whisper and Moonshine. The post also shows a smaller-than-Whisper-base model with clearly lower WER (VoxNexus), which bounds the "nine times its size" headline.

## Key claims

### Accuracy per megabyte

- The leaderboard sets are AMI, Earnings22, GigaSpeech, SPGISpeech, URGENT 2024, Voice Arena Monsoon and VoxPopuli. Every model ran "with its default decoder" and was scored with the leaderboard's normaliser and scoring code. "Sizes for Whisper and Moonshine are their fp16 weights."
- Word accuracy per MB (100 minus WER, divided by size):
  - Phonon Nano **10.2**
  - Cactus Whistle **5.0** (16.9 MB)
  - VoxNexus-ASR-en-24M **3.0** (31.1 MB, **91.76%** word accuracy)
  - Moonshine-tiny **1.6**
  - Whisper-tiny.en and Whisper-tiny **1.1** (75 MB)
  - Moonshine-base **0.7** (123 MB)
  - Whisper-base.en and Whisper-base **0.6** (145 MB)
- "To get a lower average WER from any model we tested, you need one more than three times its size."
- Phonon Nano is "the smallest model on the accuracy-to-size Pareto frontier of every model we tested". At the other end sits Phonon-2.5 English at **158 MB**. Phonon-2.5-en and Niagara 19M are plotted at their official leaderboard scores, and Cactus Whistle's AMI and SPGISpeech scores are Cactus's own.
- Figure 2 adds quantised builds: whisper.cpp tiny.en Q5_1, Moonshine-tiny Q8_0 and VoxNexus INT8. It also gives one minute of 16-bit, 44.1 kHz stereo PCM as **10.6 MB**.

### Hard audio

- AMI (meetings): **16.97%**, against Whisper-base.en **17.34%**, Whisper-base **19.00%** and Cactus Whistle **22.87%**.
- Earnings22: **19.73%**, against Whisper-tiny.en **20.57%**, Moonshine-tiny **21.34%**, Cactus Whistle **22.06%** and Whisper-tiny **25.64%**.
- Noise test: 500 LibriSpeech test-other utterances mixed with MUSAN at 10, 5 and 0 dB. Phonon Nano has the lowest WER at all three levels against the tiny and base Whisper checkpoints, Moonshine-tiny and Cactus. At 0 dB it scores **22.48%**, against **23.73%** for Whisper-base.en, **41.07%** for Whisper-tiny and **23.66%** for Moonshine-base.
- URGENT 2024 (real degraded audio): **25.32%**, against **26.69%** for Whisper-base.en.

### Hallucination on non-speech

- On **100** clips of digital silence, Phonon Nano "returned an empty transcript for all 100". Four Whisper checkpoints "returned text for all 100".
- On **1,200** ESC-50 clips (100 minutes of non-speech sound), it returned empty transcripts for **98.1%** of clips with beam search and **99.5%** with greedy decoding. Whisper-base.en returned text for all 1,200.

### Speed

- All figures are end-to-end real-time factor (RTFx) from 16 kHz PCM to punctuated text.
- M5 MacBook (Metal): **2,023×** greedy and **1,564×** beam. "An eight-hour working day of audio takes about 14 seconds."
- 16-core AMD EPYC, no GPU: **477×** with 16 workers, ahead of "every faster-whisper and Moonshine ONNX configuration (int8) we measured".
- One H100, batched greedy: **4,348×**, "7 times the throughput of Moonshine and 10 times that of faster-whisper", with each model on "its fastest published engine". "These are first-release kernels."
- Browser demo: single-threaded WebAssembly, about **36×** with beam search on an M5, after an **8.7 MB** download.

### Distribution and licence

- `pip install -U fermion-research` on Apple silicon. Word timestamps are available from version 0.2.18. The weights are on Hugging Face.
- "The Apple silicon kernels are open today in pip". CUDA, x86, Core ML, mobile and embedded kernels "ship in the Phonon SDK", a commercial product.
- Fermion Community License 1.0:
  - free for research and personal use
  - free for companies under **US$1M** revenue and under **US$1M** funding, with registration
  - a commercial licence for larger companies
- A multilingual Phonon Nano "is coming soon".

## Why it matters

Phonon Nano moves the speech-recognition side of [[Real-Time Voice AI]] in the same direction the vault already records for synthesis: small, local and fast. At 8.4 MB it fits phones, wearables, embedded boards and a browser tab. That extends [[On-Device Reasoning]] past text models to a model small enough to treat as a library dependency.

The silence and ESC-50 results answer a known weakness of Whisper-family models, which emit fluent text on non-speech input. Those results matter more for always-on voice agents than a fraction of a WER point. The licence and the SDK split also show the open-weights-plus-paid-runtime pattern that [[Open Model Ecosystems]] tracks.

## Tensions / open questions

- **The "nine times its size" headline is bounded by the launch's own table.** The description says "lower average WER than models up to nine times its size". VoxNexus-ASR-en-24M, at **31.1 MB** (about 3.7×), has **8.24%** WER. Moonshine-base and the Whisper-base checkpoints, all larger, also have lower WER. The post's own line ("one more than three times its size") is the accurate one.
- **Size ratios use fp16 baselines.** Against the quantised builds in Figure 2, the gap narrows: whisper.cpp tiny.en Q5_1 is about 32 MB rather than 75 MB.
- **Benchmark fitting.** [[Hume AI - Measuring Benchmark Optimization in Speech Recognition]] found that open ASR models appear to recognise which benchmark they are being tested on and apply its transcription policy. It probed VoxPopuli and LibriSpeech, and Phonon Nano's evidence uses both: VoxPopuli in the leaderboard average, LibriSpeech test-other in the noise test. The launch gives no training-data disclosure that would rule this out (see [[Benchmark Optimization]]).
- **Everything is first-party.** Competitor scores are partly reported rather than rerun: Cactus's AMI and SPGISpeech scores, and the leaderboard scores for Phonon-2.5-en and Niagara 19M.
- **The hallucination comparison is narrow.** The silence test is against Whisper checkpoints only. ESC-50 is reported for Whisper-base.en only.

## Affected pages

- [[Real-Time Voice AI]]
- [[On-Device Reasoning]]
- [[Benchmark Optimization]]
- [[Small Language Models]]
- [[Fermion Research]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Phonon Nano]]

## Citations

- Canonical URL: <https://www.fermionresearch.com/research/phonon-nano/>
- By Fermion Research, published December 11, 2026; captured December 15, 2026 (the captured link carried a `utm_source=tldrai` parameter, removed here). Weights at `huggingface.co/FermionResearch/Phonon-Nano` per the capture.

## Related pages

- [[Real-Time Voice AI]]
- [[On-Device Reasoning]]
- [[Hume AI - Measuring Benchmark Optimization in Speech Recognition]]
- [[Hume AI]]
- [[Benchmark Optimization]]
- [[Small Language Models]]
- [[Model Quantization and Efficiency]]
- [[Open Model Ecosystems]]
- [[Neural Text-to-Speech]]
- [[Apple]]
- [[Fermion Research]]
