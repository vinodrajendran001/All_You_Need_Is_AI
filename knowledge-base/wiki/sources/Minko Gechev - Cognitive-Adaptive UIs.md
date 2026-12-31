---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-23-gechev-cognitive-adaptive-uis
source_title: "Cognitive-Adaptive UIs"
source_author: "Minko Gechev"
source_url: "https://blog.mgechev.com/2026/12/23/cognitive-adaptive-ui-system1-system2/"
tags:
  - source/summary
  - generative-ui
  - adaptive-interfaces
  - privacy
  - prototype
source_ids:
  - src-2026-12-23-gechev-cognitive-adaptive-uis
status: active
---

# Minko Gechev - Cognitive-Adaptive UIs

## Summary

A **prototype write-up and idea essay** from Minko Gechev's blog (attribution recovered from evidence;
see Citations). The author, "Working on UI infra across Google", asks whether a web framework could
infer a user's current mode of thinking from browser behaviour and adapt the interface to it. The
signals are "pointer kinematics, scroll rhythm, text selections, navigation loops, and optionally
`getUserMedia` facial cues", and the classifier is paired "with Gemini Flash Live to adapt the interface
over multiple interactions". The frame is Kahneman's System 1 (fast, intuitive) and System 2 (slow,
analytical). The author flags the risk at once: "Needless to say, this can quickly get very creepy.
This article explains an idea and shares a prototype." The essay reports **no accuracy or user-study
evaluation** of the classifier. Its percentages are illustrative UI states, and its timings (`1 ms`,
"~220 ms", `200-400 ms`) are stated without a measurement method.

## Key claims

### The cognitive frame

The essay draws on *Thinking, Fast and Slow* (2011). System 1 "never turns off", producing "instant
aesthetic trust and perceptual fluency in under 50 milliseconds" even when System 2 is engaged. The
author notes that "several flashy priming effects and the claim that hard-to-read fonts improve
reasoning failed large-scale replications". It builds only on three ideas that, the author says, "have
held up strongly":

- **Evaluability**: a lone figure such as `0.18%` THD or `-42 dB` noise cancellation means little, but
  side-by-side on a shared scale it becomes meaningful.
- **WYSIATI and base rates**: System 1 builds a confident story from what is visible, without asking
  what is missing.
- **Working-memory limits**: sudden visual changes clear the reader's "mental scratchpad".

### Design rules for adaptation

In System 2 mode, cards align attributes on proportional bars. "System 1 always sees honest total
prices, return windows, and concise caveats (never hidden traps)", while System 2 expands the maths,
review counts and limitations. "layout and typography never shift mid-read"; changes apply at the next
view. Each site keeps its brand. The author admits "I've exaggerated some of these visual differences"
for the demo; in practice they "might be more subtle".

### The prototype

"a client-side TypeScript framework paired with three five-screen web applications (an audio
storefront, a weekend travel platform, and an independent science publication)", with a live demo and
public code. In System 2 the storefront shows price and noise-cancellation sliders and total cost of
ownership. The travel site shows fare breakdowns and cancellation cutoffs. The publication shows
evidence grades, confidence intervals, sample sizes and DOIs.

### The behavioural model

"Classification runs in a lightweight 4-layer client-side pipeline in under `1 ms` inside the browser
tab". The diagram's layers are browser signals, a Log-EWMA and log-likelihood-ratio stage, a Bayesian
HMM with 3 states (System 1, Balanced, System 2), and Flash Live. Five design decisions:

- Opt-in camera: an on-device MediaPipe face landmarker takes a "3-second resting baseline" and scores
  changes above it, "without video frames ever leaving the browser".
- No feedback loops: DOM zones describe content (`fine-print`, `item-specs`, `pricing-breakdown`), not
  the current mode, so showing System 2 detail does not feed more System 2 evidence back in.
- Missing signals stay neutral: they "contribute `[0, 0, 0]` log-likelihood ratios", so absent sensors
  never skew the result.
- Time-aware state: rhythmic scrolling preserves System 2 belief while the user reads, while "20+
  seconds of true inactivity diffuses gently toward `Balanced`".
- Confusion is not analysis: hesitation, rage-scrolling and repeated edits feed "a separate friction
  score". A stuck user gets simpler copy, not denser specs.

### Generation off the critical path

Gemini Flash Live is pre-warmed "as soon as the HMM crosses threshold", using route prediction like
Guess.js's Markov-chain prefetching, so the next view renders from a cached directive. The sequence
diagram labels the threshold "P(S2) ≥ 0.65" and the reply "Cached UI directive (~220 ms)". Demo and
diagram readouts, such as the opening demo's System 1 at 81%, are illustrative states, not results.

### Where it fits, and its limits

It suits "multi-screen, high-consideration web apps" such as commerce, travel, finance, documentation
and long-form publishing. For "a calendar, a code editor, a spreadsheet", "a fixed, muscle-memory
layout is almost always better". Limits:

- Latency: "even a fast Flash-class model adds `200-400 ms` per generation", hence pre-warming,
  deterministic local fallbacks and locked layout slots.
- Privacy: sensing and classification "should remain 100% on-device", with camera strictly opt-in and
  "only compact, non-identifying state and route metadata sent to the LLM".
- Cold start and noise: new visitors have no baseline and mobile exposes fewer signals. Hysteresis and
  "an easy manual view toggle" keep misclassifications harmless.
- Spatial stability: a few discrete modes applied at navigation boundaries.

The next step is to move "from hand-tuned priors to empirical calibration", using opt-in telemetry and
manual overrides to learn which signals actually track intent.

## Why it matters

For [[Generative User Interface]] this prototype adapts the generated view to an inferred state of mind
rather than to an explicit request. That raises a consent question: the user never asked for the
change. Its safeguards line up with the page's concern for what generated interfaces must preserve:
honest totals in every mode, no mid-read layout shifts, brand consistency, and a manual override. The
pre-warming design is also a concrete answer to generation latency, keeping the model off the
navigation path.

## Tensions / open questions

- The classifier is unvalidated. Its priors are hand-tuned, and the essay offers no evidence that the
  signals predict System 1 or System 2 intent; calibration is the stated next step.
- Inferring mental state from pointer and face data is sensitive even on-device. The author's own
  word is "creepy", and productising it needs "a lot of emphasis on user privacy, compliance, and
  ethics".
- Mode switches that change which details appear first could be used to steer users. The honest-total
  rule guards against hidden prices, but nothing enforces it beyond the design.
- The essay says its three Kahneman ideas "have held up strongly" but cites no replication evidence for
  them, and mapping them onto pointer and scroll signals is the author's own step.

## Affected pages

- [[Generative User Interface]]

## Raw capture

- [[knowledge-base/raw/sources/Cognitive-Adaptive UIs]]

## Citations

- Source URL: <https://blog.mgechev.com/2026/12/23/cognitive-adaptive-ui-system1-system2/>
  (`utm_source` removed).
- Author: the capture has no author field. Attribution to Minko Gechev rests on evidence in the
  capture: the blog.mgechev.com domain, links to the author's own earlier posts on Machine
  Learning-Driven Bundling and Guess.js, and demo and code links under `mgechev` on GitHub. A read-only
  fetch of the canonical page recovered the page title "Cognitive-Adaptive UIs · Minko Gechev's blog"
  and the date "Dec 23, 2026". No web-only content is used as evidence.
- Date: ID date 2026-12-23 from the URL (`2026/12/23`). Captured 2026-12-30.
- Not read: the live demo, the GitHub code, and the earlier Guess.js and bundling posts.

## Related pages

- [[Generative User Interface]]
- [[Andrew Chen and Ethan Kay - How We Built Intelligent UI in ChatGPT]]
- [[Speculative Tool Execution]]
- [[Human Deferral to AI]]
- [[Google DeepMind]]
