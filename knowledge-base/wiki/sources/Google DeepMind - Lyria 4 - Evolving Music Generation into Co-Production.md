---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-15-google-lyria-4
source_title: "Lyria 4: Evolving music generation into co-production"
source_author: "The Lyria Team (Google DeepMind)"
source_url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/"
tags:
  - source/summary
  - generative-audio
  - music
  - watermarking
  - product-launch
source_ids:
  - src-2026-12-15-google-lyria-4
status: active
---

# Google DeepMind: Lyria 4, Music Generation as Co-Production

## Summary

Google introduces Lyria 4, its "newest music model, built to work like a collaborator in the
studio". The post argues that earlier AI music models skipped the back-and-forth of real songwriting:
"You typed a prompt, got a clip, and started over if anything was off." Lyria 4 changes three
things. It "plans a song before it generates", it "builds around your own recordings", and it "lets
you change a single section or instrument while keeping everything that already works". The model
appears across Google Flow Music, the Gemini API, Google AI Studio, the Gemini app, Gemini for business
and YouTube Dream Track. Every generated or edited track carries a SynthID audio watermark.

This is a first-party product launch post from the Google blog's Google DeepMind section, with no
benchmarks, listening tests or comparisons with other music models. The capabilities below are
Google's descriptions.

## Key claims

### A timestamped song plan comes first

When Lyria 4 analyzes audio, "it breaks the track into timestamped sections and identifies the
instruments, transitions, tempo (BPM), styling, and lyrics in each part". Before generating it drafts
"a structured song outline". The outline covers sections "from intro and build-up to verse, chorus,
bridge, and outro", with BPM, instrumentation, styling and lyrics, "for tracks from 45 seconds up to
five minutes". Because the plan "stays structured and timestamped, you can steer the direction
conversationally and revise specific sections, instruments, or lyrics after you listen". The example
plan graphic shows a 48-second, 92 BPM track.

### Your own recordings as anchors

Users can "upload a single stem — like a drum beat, guitar loop, synth line, or vocal take — and
layer new instruments or vocals around it one by one, or generate a full track anchored to that
clip". A "hummed melody or 5-to-20-second style clip" can also serve as an anchor. Lyria 4 can
"transform a hummed melody or vocal riff into an instrument", or "start from a voice recording to
generate an original song in that vocal style". These three capabilities carry footnote markers
(1–3) whose text is missing from the capture.

### Editing is native to the model

Because generation is tied to the timestamped outline, users can "rework specific moments instead of
regenerating from scratch":

- **Section editing.** Rework one window, such as a section's lyrics or an instrumental passage,
  "while keeping the rest of the song unchanged".
- **Prompt-controlled stem editing.** "Extract, swap, or re-orchestrate instruments around vocals or
  melodies", or create covers "that preserve the vocals while replacing the backing arrangement".
- **Genre swap.** For example, "moving an Island Pop groove into R&B, or turning an acoustic ballad
  into an electronic club mix".

### Lyrics, languages and audio quality

Lyrics are meant to "avoid predictable phrasing while helping to stay locked to rhythm and meter".
Lyric translation works "across languages, including English, Spanish, French, Italian, Portuguese,
and Japanese, while keeping the singer's vocal timbre, melody, and rhythmic cadence intact". Tracks
render in "48kHz audio" at lengths "up to five minutes". A "15-second synth motif or hummed hook" can
be extended into a complete arrangement.

### Availability

- **Google Flow Music**: a collaborative studio, available now, with export "into a DAW workflow".
- **Gemini API, Google AI Studio (Music Playground) and Gemini for business**: generation and
  editing, "including instrumental uploads (vocal uploads coming soon)". Gemini for business is in
  private preview.
- **Gemini app**: an "early preview for eligible Google AI Ultra subscribers". Editing and broader
  access come "in the coming months".
- **YouTube**: Dream Track soundtracks, "rolling out now in Shorts and soon in Studio".

### Responsibility claims

- **Watermark.** "Every generated or edited track carries an imperceptible SynthID audio watermark".
  Anyone can check it in the Gemini app or at synthid.com. Google says it supports "interoperable
  provenance standards".
- **Training data.** Training uses "materials that YouTube and Google has a right to use under our
  terms of service, partner agreements, and applicable law".
- **Artist names.** A prompt naming an artist is taken "as broad inspiration", and "filters ... check
  outputs against existing content".
- **History.** The post cites Magenta "a decade ago", YouTube's Music AI Incubator and Music AI
  Sandbox.

### Stated limitations

"Very short local tweaks inside a dense mix, fine-grained mixing adjustments, complex time-signature
shifts, and lyric pronunciation across certain languages are still improving."

## Why it matters

This is the vault's first music-generation source. Its design claim connects to themes recorded
elsewhere. Lyria 4 produces an editable intermediate plan (structure, tempo, instrumentation, lyrics)
before rendering, so later edits target one part of the plan rather than regenerating everything. The
same pattern of planning first and editing locally runs through agentic tools. On provenance it takes
a clear position: every output is watermarked, including edits of user material. That is the opposite
stance from the open TTS model in [[Neural Text-to-Speech]], which ships no watermark because in an
open-source pipeline it would be "trivial to remove". Both claims can hold. A watermark is meaningful
in a closed, hosted service and weak in an open one. Together they define the trade-off rather than
settle it. The voice-style feature (an original song "in that vocal style" from a voice recording)
also brings voice cloning into music, which is the misuse concern [[Real-Time Voice AI]] and
[[Neural Text-to-Speech]] track for speech.

## Tensions / open questions

- **No evaluation.** There are no quality metrics, human preference studies or comparisons. "Strong
  results" is a self-assessment.
- **Missing qualifiers.** Footnotes 1–4 qualify vocal uploads, hummed melodies, voice-style
  generation and artist-name handling, which are the most sensitive features, but their text is
  absent from the capture. The musician testimonials after "Here is what musicians ... are saying"
  are also missing, presumably embedded media.
- **Watermark robustness.** The post claims imperceptibility and checkability but gives no evidence
  that SynthID survives re-recording, stem extraction or remixing. Those are exactly the operations
  the model now makes easy.
- **Voice consent.** "Generate an original song in that vocal style" from a voice recording leaves
  open whose voice may be used. The relevant footnote is missing, and API vocal uploads are "coming
  soon", not yet available.
- **Training-data language.** "Has a right to use under our terms of service" is a legal framing, not
  disclosure of the corpus or of artist opt-in.

## Affected pages

- [[Google DeepMind]]
- [[Neural Text-to-Speech]]

## Raw capture

- [[knowledge-base/raw/sources/Lyria 4 Evolving music generation into co-production]]

## Citations

- Canonical URL: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/>
  (the captured link carried a `utm_source` tracking parameter, removed here).
- Published December 15, 2026 on the Google blog under the Google DeepMind section (capture
  frontmatter); captured December 17, 2026. The author field is "The Lyria Team".

## Related pages

- [[Google DeepMind]]
- [[Neural Text-to-Speech]]
- [[Real-Time Voice AI]]
- [[Neural Audio Codec]]
