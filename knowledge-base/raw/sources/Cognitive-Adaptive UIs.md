---
title: "Cognitive-Adaptive UIs"
source: "https://blog.mgechev.com/2026/12/23/cognitive-adaptive-ui-system1-system2/?utm_source=tldrnewsletter"
author:
published:
created: 2026-12-30
description: "Working on UI infra across Google, I’ve spent a lot of time thinking about building useful and engaging user interfaces. For example, I have explored predictive user experiences on the web before - in Machine Learning-Driven Bundling and Guess.js, we used navigation graphs to predict which page a visitor would open next and prefetch its bundles ahead of time. Today, given that we can generate software with inference-speed, I want to explore behavioral-based UI."
tags:
  - "clippings"
---
Working on UI infra across Google, I’ve spent a lot of time thinking about building useful and engaging user interfaces. For example, I have explored predictive user experiences on the web before - in [Machine Learning-Driven Bundling](https://blog.mgechev.com/2018/03/18/machine-learning-data-driven-bundling-webpack-javascript-markov-chain-angular-react/) and [Guess.js](https://blog.mgechev.com/2018/05/09/introducing-guess-js-data-driven-user-experiences-web/), we used navigation graphs to predict which page a visitor would open next and prefetch its bundles ahead of time. Today, given that we can generate software with inference-speed, I want to explore behavioral-based UI.

Almost every web application we build today still serves the exact same interface to every visitor - regardless of their headspace at that moment. Yet the same person interacts with software in dramatically different ways depending on context. Late on a Friday evening, you might be relaxed, browsing intuitively, and drawn to atmosphere and quick impressions. Ten minutes later, comparing two expensive products or reading an unfamiliar refund policy, you become skeptical, methodical, and detail-oriented.

That led me to prototype the next step in predictive UIs: what if a web framework could infer a user’s current cognitive mode directly from subtle browser behavioral signals - pointer kinematics, scroll rhythm, text selections, navigation loops, and optionally `getUserMedia` facial cues - and pair that classifier with Gemini Flash Live to adapt the interface over multiple interactions?

Needless to say, this can quickly get very creepy. This article explains an idea and shares a prototype. If we want to productionize such a solution, we need to put a lot of emphasis on user privacy, compliance, and ethics.

Instead of a single one-shot layout decision, the application could continuously sense how someone is thinking and tailor visual density, contrast, copy framing, and evaluation tools to match - making the website genuinely more useful so you get the most value out of it in your current state of mind.

Casual browsing

LUMINA Collection · Compare · Bag

Lumina Aura One

ON-DEVICE MODEL → System 1

S1 *81%*

Bal *12%*

S2 *7%*

Gemini

Flash Live

To test the idea beyond toy demos, I built a client-side TypeScript framework paired with three five-screen web applications (an audio storefront, a weekend travel platform, and an independent science publication). You can try the [live demo](https://mgechev.github.io/cognitive-adaptive-ui/) or inspect the [code on GitHub](https://github.com/mgechev/cognitive-adaptive-ui).

## System 1 and System 2

The cognitive frame for this experiment comes from Daniel Kahneman’s *[Thinking, Fast and Slow](https://en.wikipedia.org/wiki/Thinking,_Fast_and_Slow)* (2011). Kahneman organizes human cognition around two interacting modes of thought:

- **System 1 (Fast, Intuitive, Associative)** - operates automatically with little conscious effort. In System 1, we rely on impressions, visual fluency, holistic aesthetics, and emotional resonance. We are more lighthearted, open to exploration, and less nitpicky about granular breakdowns - as long as the core story feels coherent and trustworthy.
- **System 2 (Slow, Analytical, Effortful)** - allocates working memory to deliberate verification, comparison, and error checking. In System 2, we are more skeptical, harsh, and methodical. We actively hunt for what is missing from the picture - denominators, sample sizes, hidden fees, trade-offs, and concrete benchmarks.

A crucial nuance from *Thinking, Fast and Slow* is that System 1 and System 2 are not opposing aesthetic personas. System 1 never turns off. It continues generating instant aesthetic trust and perceptual fluency in under 50 milliseconds even when System 2 is fully mobilized.

Not every study cited in *Thinking, Fast and Slow* has aged equally well - several flashy priming effects and the claim that hard-to-read fonts improve reasoning failed large-scale replications. Three core ideas from the book, however, have held up strongly and map directly to how people experience interfaces:

- **Joint vs. separate evaluation (evaluability)** - when you look at a single item in isolation (separate evaluation), unfamiliar numbers are hard to judge. Seeing `0.18%` total harmonic distortion (`THD`) or `-42 dB` noise cancellation on its own tells most people very little, so the brain falls back on easy cues like photography or styling. When items are shown side by side on a shared reference scale (joint evaluation), those same technical numbers immediately become meaningful.
- **WYSIATI (*What You See Is All There Is*) and base rates** - System 1 tends to build a confident story strictly from whatever information is currently visible, without asking what is missing. Seeing a headline price or a generic badge feels complete until System 2 wakes up and starts looking for base rates and missing context: sample sizes, fee breakdowns, confidence intervals, and caveats.
- **Working-memory limits and surprise disruption** - System 2 runs on a small, fragile working-memory buffer. While you are reading or comparing options, your brain holds spatial landmarks in place. Any sudden visual interruption triggers an involuntary attention shift that clears that mental scratchpad.

## Translating research into adaptive interfaces

Applying those three mechanisms directly shapes how the prototype adapts a page:

- **Evaluability through aligned visual scales** - in System 2, cards align the same attributes on proportional bars so trade-offs are readable at a glance without spreadsheets.
- **Countering WYSIATI with denominators and proof** - System 1 always sees honest total prices, return windows, and concise caveats (never hidden traps), while System 2 expands the underlying math, verified review counts, and limitations.
- **Protecting working memory at navigation boundaries** - layout and typography never shift mid-read; adaptations apply cleanly when moving to the next view.
- **Preserving brand identity and contrast** - every site keeps its own polarity, legibility, and layout grammar while shifting intentionally between warm atmospheric serif galleries (System 1) and crisp, left-aligned high-contrast workbenches with tabular metrics (System 2).

For the purposes of this demo, I’ve exaggerated some of these visual differences to make them more obvious. In practice, System 1 and System 2 UI differences might be more subtle.

### E-Commerce

In System 1, the website opens as a warm alabaster gallery: centered Fraunces serif display typography, a bronze primary call to action (CTA), generous product photography, and mood filters. In System 2, the hero shifts into a crisp left-aligned split layout on cool white with hairline dividers, live Max Price and Min ANC dB sliders, proportional Isolation and Low-Distortion bars, 3-year total cost of ownership, and explicit product trade-offs.

![E-commerce website in System 1 mode: warm stone atelier layout with centered serif headline and bronze CTA](https://blog.mgechev.com/assets/dualmind-adaptive-ui/lumina-s1.jpg)

System 1 - Warm atelier spotlight

![E-commerce website in System 2 mode: crisp white split hero, price and ANC sliders, and aligned metric bars](https://blog.mgechev.com/assets/dualmind-adaptive-ui/lumina-s2.jpg)

System 2 - Acoustic workbench

### Travel

The UI shifts from sunlit linen cards with rounded `4:3` editorial photography and escape mood pills in System 1 to a structured fare workbench in System 2. Every System 2 card aligns a proportional fare waterfall bar (base airfare, taxes, and mandatory resort fee), live group total for 1-4 travelers, airport transit minutes, spring rain probability, and cancellation cutoffs.

![Travel UI in System 1 mode: sunlit linen background, serif titles, and rounded editorial travel cards](https://blog.mgechev.com/assets/dualmind-adaptive-ui/meridian-s1.jpg)

System 1 - Editorial escape cards

![Travel UI in System 2 mode: budget and guest workbench with stacked fare waterfalls and cancellation cutoffs](https://blog.mgechev.com/assets/dualmind-adaptive-ui/meridian-s2.jpg)

System 2 - Fare & route workbench

### News

The web app transitions from a warm ivory literary broadsheet with an italic Fraunces masthead and sweeping serif headlines in System 1 to a crisp clinical evidence workbench in System 2 with evidence-grade filtering (`A`, `A-`, `B+`), search across claims and caveats, inline 95% confidence-interval tracks, sample sizes, and DOIs.

![News web app in System 1 mode: warm ivory literary broadsheet with italic serif nameplate](https://blog.mgechev.com/assets/dualmind-adaptive-ui/pulse-s1.jpg)

System 1 - Literary broadsheet

![News web app in System 2 mode: crisp evidence review with grade filters and visual 95% CI tracks](https://blog.mgechev.com/assets/dualmind-adaptive-ui/pulse-s2.jpg)

System 2 - Evidence workbench

## The behavioral model

Classification runs in a lightweight 4-layer client-side pipeline in under `1 ms` inside the browser tab:

<svg viewBox="0 0 720 232" role="img" aria-label="DualMind 4-layer cognitive model diagram"><defs><marker id="dm-arr" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5" markerHeight="5" orient="auto"><path d="M1,1.2 L7,4 L1,6.8" fill="none" stroke="#cbd5e1" stroke-width="1.4" stroke-linecap="round"></path></marker></defs><path d="M 160 100 L 192 100" fill="none" stroke="#cbd5e1" stroke-width="1.4" marker-end="url(#dm-arr)"></path><path d="M 336 100 L 368 100" fill="none" stroke="#cbd5e1" stroke-width="1.4" marker-end="url(#dm-arr)"></path><path d="M 538 100 L 570 100" fill="none" stroke="#cbd5e1" stroke-width="1.4" marker-end="url(#dm-arr)"></path><g tabindex="0" role="button" aria-label="Browser Signals"><rect x="14" y="20" width="146" height="158" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"></rect><text x="26" y="40" fill="#0f172a" font-size="11" font-weight="700">Browser Signals</text> <text x="26" y="53" fill="#94a3b8" font-size="9">On-device</text></g> <g tabindex="0" role="button" aria-label="Log-EWMA + LLR"><rect x="194" y="46" width="142" height="106" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"></rect><text x="206" y="66" fill="#0f172a" font-size="11" font-weight="700">Log-EWMA + LLR</text> <text x="206" y="79" fill="#94a3b8" font-size="9">Debiased</text></g> <g tabindex="0" role="button" aria-label="Bayesian HMM"><rect x="370" y="20" width="168" height="158" rx="10" fill="#f8fafc" stroke="#0f4c81" stroke-width="1.4"></rect><text x="382" y="40" fill="#0f172a" font-size="11" font-weight="700">Bayesian HMM</text> <text x="382" y="53" fill="#94a3b8" font-size="9">3 states</text></g> <g tabindex="0" role="button" aria-label="Flash Live"><rect x="572" y="46" width="134" height="106" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"></rect><text x="584" y="66" fill="#0f172a" font-size="11" font-weight="700">Flash Live</text> <text x="584" y="79" fill="#94a3b8" font-size="9">Pre-warmed UI</text></g> <circle cx="30" cy="77" r="3" fill="#cbd5e1"></circle><text x="40" y="80.5" fill="#94a3b8" font-size="9.5" font-weight="400">Pointer · Scroll</text> <circle cx="30" cy="102" r="3" fill="#0f4c81"></circle><text x="40" y="105.5" fill="#0f172a" font-size="9.5" font-weight="600">Select · Zoom</text> <circle cx="30" cy="127" r="3" fill="#0f4c81"></circle><text x="40" y="130.5" fill="#0f172a" font-size="9.5" font-weight="600">A ↔ B Nav</text> <circle cx="30" cy="152" r="3" fill="#0f4c81"></circle><text x="40" y="155.5" fill="#0f172a" font-size="9.5" font-weight="600">Opt-in Cam</text> <text x="206" y="103" fill="#94a3b8" font-size="9" font-family="ui-monospace,monospace">S1</text> <rect x="230" y="97" width="92" height="6" rx="3" fill="#f1f5f9"></rect><rect x="230" y="97" width="6" height="6" rx="3" fill="#b45309"></rect><text x="206" y="120" fill="#94a3b8" font-size="9" font-family="ui-monospace,monospace">Bal</text> <rect x="230" y="114" width="92" height="6" rx="3" fill="#f1f5f9"></rect><rect x="230" y="114" width="11" height="6" rx="3" fill="#94a3b8"></rect><text x="206" y="137" fill="#94a3b8" font-size="9" font-family="ui-monospace,monospace">S2</text> <rect x="230" y="131" width="92" height="6" rx="3" fill="#f1f5f9"></rect><rect x="230" y="131" width="75" height="6" rx="3" fill="#0f4c81"></rect><line x1="408" y1="132" x2="454" y2="82" stroke="#e2e8f0" stroke-width="1" stroke-dasharray="2 3"></line><line x1="454" y1="82" x2="500" y2="132" stroke="#e2e8f0" stroke-width="1" stroke-dasharray="2 3"></line><line x1="408" y1="132" x2="500" y2="132" stroke="#e2e8f0" stroke-width="1" stroke-dasharray="2 3"></line><circle cx="408" cy="132" r="11.8" fill="#b45309" fill-opacity="0.13" stroke="#b45309" stroke-width="1"></circle><text x="408" y="131" text-anchor="middle" fill="#0f172a" font-size="9" font-weight="700">S1</text> <text x="408" y="141" text-anchor="middle" fill="#b45309" font-size="8.5" font-family="ui-monospace,monospace" font-weight="700">6%</text> <circle cx="454" cy="82" r="12.6" fill="#64748b" fill-opacity="0.15" stroke="#64748b" stroke-width="1"></circle><text x="454" y="81" text-anchor="middle" fill="#0f172a" font-size="9" font-weight="700">Bal</text> <text x="454" y="91" text-anchor="middle" fill="#64748b" font-size="8.5" font-family="ui-monospace,monospace" font-weight="700">12%</text> <circle cx="500" cy="132" r="21.7" fill="#0f4c81" fill-opacity="0.30" stroke="#0f4c81" stroke-width="1.8"></circle><text x="500" y="131" text-anchor="middle" fill="#0f172a" font-size="9" font-weight="700">S2</text> <text x="500" y="141" text-anchor="middle" fill="#0f4c81" font-size="8.5" font-family="ui-monospace,monospace" font-weight="700">82%</text> <rect x="586" y="94" width="106" height="26" rx="13" fill="#eff6ff"></rect><text x="639" y="111" text-anchor="middle" fill="#0f4c81" font-size="10.5" font-weight="700">System 2</text> <text x="14" y="210" fill="#64748b" font-size="9.5" font-weight="600">Orthogonal Friction</text> <rect x="132" y="203" width="420" height="6" rx="3" fill="#f1f5f9"></rect><rect x="132" y="203" width="67" height="6" rx="3" fill="#94a3b8"></rect><text x="564" y="210" fill="#64748b" font-size="9.5" font-family="ui-monospace,monospace" font-weight="700">16%</text></svg>

Five decisions did most of the heavy lifting:

- **Opt-in camera signals via `getUserMedia`** - when the user explicitly enables the camera, an on-device face landmarker (MediaPipe) captures a 3-second resting baseline and scores only subtle changes above it, such as brow knitting or narrowed eyes during intense reading, without video frames ever leaving the browser.
- **Avoiding feedback loops** - DOM zones describe intrinsic content (`fine-print`, `item-specs`, `pricing-breakdown`), never the currently rendered mode, so expanding System 2 details does not artificially feed more System 2 dwell back into the classifier.
- **Missing signals stay neutral** - unobserved signals (such as mouse trajectories on mobile or an opt-in camera left off) contribute `[0, 0, 0]` log-likelihood ratios and add no weight to confidence, so missing sensors never skew the classification.
- **Activity-conditioned 3-state Hidden Markov Model (HMM)** - a probabilistic sequence model tracking belief across System 1, Balanced, and System 2 over time. Rhythmic scroll progression preserves System 2 belief while you read; 20+ seconds of true inactivity diffuses gently toward `Balanced`.
- **Separating confusion from analytical thinking** - hesitation, rage-scrolling, and repeated edits are tracked in a separate friction score instead of pushing the user into System 2. When someone looks stuck or frustrated, the UI simplifies the copy rather than adding denser specs.

### Live generation sequence with Gemini Flash Live

In a real-world app, you do not want a sudden layout jump mid-read or a round-trip spinner when the user clicks to the next screen. Pairing the cognitive classifier with route prediction (similar to Markov-chain prefetching in Guess.js) lets the client pre-warm Gemini Flash Live in the background as soon as the HMM crosses threshold - caching the adapted UI directive so the next view renders instantaneously on navigation:

<svg viewBox="0 0 720 422" role="img" aria-label="UML sequence diagram of predictive pre-warming with Gemini Flash Live"><defs><marker id="seq-arr-muted" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto"><path d="M1,1.2 L7,4 L1,6.8" fill="none" stroke="#cbd5e1" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path></marker><marker id="seq-arr-active" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto"><path d="M1,1.2 L7,4 L1,6.8" fill="none" stroke="#0f4c81" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path></marker><marker id="seq-arr-flash" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto"><path d="M1,1.2 L7,4 L1,6.8" fill="none" stroke="#7c3aed" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path></marker></defs><line x1="572" y1="12" x2="572" y2="412" stroke="#e9d5ff" stroke-dasharray="4 4" stroke-width="1.2"></line><text x="286" y="18" text-anchor="middle" fill="#94a3b8" font-size="8.5" font-family="ui-monospace,monospace" font-weight="700">ON-DEVICE</text> <text x="642" y="18" text-anchor="middle" fill="#8b5cf6" font-size="8.5" font-family="ui-monospace,monospace" font-weight="700">CLOUD</text> <line x1="74" y1="56" x2="74" y2="410" stroke="#e2e8f0" stroke-width="1" stroke-dasharray="3 4"></line><text x="74" y="44" text-anchor="middle" fill="#334155" font-size="11" font-weight="700">User / DOM</text> <line x1="214" y1="56" x2="214" y2="410" stroke="#e2e8f0" stroke-width="1" stroke-dasharray="3 4"></line><text x="214" y="44" text-anchor="middle" fill="#334155" font-size="11" font-weight="700">Sensors</text> <line x1="356" y1="56" x2="356" y2="410" stroke="#0f4c81" stroke-width="1.2" stroke-dasharray="3 4"></line><text x="356" y="44" text-anchor="middle" fill="#0f4c81" font-size="11" font-weight="700">HMM Engine</text> <line x1="498" y1="56" x2="498" y2="410" stroke="#e2e8f0" stroke-width="1" stroke-dasharray="3 4"></line><text x="498" y="44" text-anchor="middle" fill="#334155" font-size="11" font-weight="700">UI Stage</text> <line x1="642" y1="56" x2="642" y2="410" stroke="#7c3aed" stroke-width="1.2" stroke-dasharray="3 4"></line><text x="642" y="44" text-anchor="middle" fill="#7c3aed" font-size="11" font-weight="700">Flash Live</text> <g tabindex="0" role="button" aria-label="1. Scroll, highlight, A↔B"><rect x="16" y="70" width="688" height="34" fill="transparent"></rect><path d="M 78 94 L 208 94" fill="none" stroke="#cbd5e1" stroke-width="1.1" stroke-dasharray="none" marker-end="url(#seq-arr-muted)"></path><text x="143" y="83" text-anchor="middle" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">1. Scroll, highlight, A↔B</text></g> <g tabindex="0" role="button" aria-label="2. Clamped LLR window"><rect x="16" y="111" width="688" height="34" fill="transparent"></rect><path d="M 218 135 L 350 135" fill="none" stroke="#cbd5e1" stroke-width="1.1" stroke-dasharray="none" marker-end="url(#seq-arr-muted)"></path><text x="284" y="124" text-anchor="middle" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">2. Clamped LLR window</text></g> <g tabindex="0" role="button" aria-label="3. HMM update → P(S2) ≥ 0.65"><rect x="16" y="152" width="688" height="34" fill="transparent"></rect><path d="M 359 166 L 391 166 L 391 180 L 361 180" fill="none" stroke="#cbd5e1" stroke-width="1.1" marker-end="url(#seq-arr-muted)"></path><text x="399" y="176" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">3. HMM update → P(S2) ≥ 0.65</text></g> <g tabindex="0" role="button" aria-label="4. Predict next route"><rect x="16" y="193" width="688" height="34" fill="transparent"></rect><path d="M 359 207 L 391 207 L 391 221 L 361 221" fill="none" stroke="#cbd5e1" stroke-width="1.1" marker-end="url(#seq-arr-muted)"></path><text x="399" y="217" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">4. Predict next route</text></g> <g tabindex="0" role="button" aria-label="5. Pre-warm({ mode, nextRoute })"><rect x="16" y="234" width="688" height="34" fill="transparent"></rect><path d="M 360 258 L 636 258" fill="none" stroke="#7c3aed" stroke-width="2" stroke-dasharray="none" marker-end="url(#seq-arr-flash)"></path><text x="498" y="247" text-anchor="middle" fill="#0f172a" font-size="10" font-weight="700" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">5. Pre-warm({ mode, nextRoute })</text></g> <g tabindex="0" role="button" aria-label="6. Cached UI directive (~220 ms)"><rect x="16" y="275" width="688" height="34" fill="transparent"></rect><path d="M 638 299 L 362 299" fill="none" stroke="#cbd5e1" stroke-width="1.1" stroke-dasharray="5 4" marker-end="url(#seq-arr-muted)"></path><text x="500" y="288" text-anchor="middle" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">6. Cached UI directive (~220 ms)</text></g> <g tabindex="0" role="button" aria-label="7. Navigate to next page"><rect x="16" y="316" width="688" height="34" fill="transparent"></rect><path d="M 78 340 L 492 340" fill="none" stroke="#cbd5e1" stroke-width="1.1" stroke-dasharray="none" marker-end="url(#seq-arr-muted)"></path><text x="285" y="329" text-anchor="middle" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">7. Navigate to next page</text></g> <g tabindex="0" role="button" aria-label="8. Render cached UI"><rect x="16" y="357" width="688" height="34" fill="transparent"></rect><path d="M 360 381 L 492 381" fill="none" stroke="#cbd5e1" stroke-width="1.1" stroke-dasharray="none" marker-end="url(#seq-arr-muted)"></path><text x="426" y="370" text-anchor="middle" fill="#64748b" font-size="10" font-weight="500" style="paint-order:stroke;stroke:#ffffff;stroke-width:4px;stroke-linejoin:round">8. Render cached UI</text></g></svg>

## Wrapping up

Cognitive-adaptive UIs fit best in multi-screen, high-consideration web apps - commerce, travel booking, financial tools, technical documentation, and long-form publications - where the same person naturally shifts between casual browsing and careful verification across a session. For focused single-purpose utilities (a calendar, a code editor, a spreadsheet), a fixed, muscle-memory layout is almost always better.

Even where the pattern fits well, several practical limitations need to be engineered around before shipping it in production:

- **Latency and caching** - even a fast Flash-class model adds `200-400 ms` per generation. Keeping navigation snappy requires background pre-warming paired with next-route prediction, deterministic local fallbacks on cache misses, and locked structural layout slots so late copy updates never cause layout shifts.
- **User privacy** - fine-grained behavioral signals (scroll cadence, reading hesitation, and especially opt-in `getUserMedia` facial cues) are sensitive telemetry. All sensing and classification should remain 100% on-device inside the browser tab, with camera input strictly opt-in and only compact, non-identifying state and route metadata sent to the LLM.
- **Cold start and noisy inference** - new visitors have no personal baseline yet, and mobile browsers expose fewer interaction signals than desktop. Hysteresis, neutral handling of missing modalities, and an easy manual view toggle keep misclassifications harmless.
- **Spatial stability** - changing an interface too often breaks muscle memory. Limiting adaptation to a small set of discrete modes applied at navigation boundaries keeps the experience predictable.

As a next step, the classifier itself should move from hand-tuned priors to empirical calibration. By collecting privacy-preserving, opt-in telemetry - aggregated behavioral feature windows, route transitions, and explicit manual overrides whenever someone switches views - we can measure which behavioral signals actually correlate with System 1 vs. System 2 intent across real sessions, run deterministic offline replays, and fit calibrated likelihood weights and switching thresholds directly from data.

Bringing predictive path modeling together with on-device cognitive classification points toward web apps that are simply more useful: calm and uncluttered when you are exploring, structured and verifiable the moment you need to dig in, and ready before you even click the next link.