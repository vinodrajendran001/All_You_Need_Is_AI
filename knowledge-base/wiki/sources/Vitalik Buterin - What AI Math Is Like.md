---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-vitalik-buterin-sub-n-log-n-multiplication
source_title: "What AI math is like: a look into the sub-n-log-n multiplication algorithm"
source_author: "Vitalik Buterin"
source_url: "https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html"
tags:
  - source/summary
  - mathematics
  - algorithms
  - cryptography
source_ids:
  - src-2026-12-07-vitalik-buterin-sub-n-log-n-multiplication
status: active
---

# Vitalik Buterin - What AI Math Is Like

## Summary

A blog post dated December 7, 2026 explains in detail one AI-discovered result, a sub-n-log-n integer
multiplication algorithm from an OpenAI preprint. The author uses it to ask what AI mathematics is
like, where its impracticality comes from, and where its ceilings might be. The answer: the AI
combined decades-old building blocks into a construction far more complicated than humans can easily
hold in mind. That complexity is both why humans had not found it and why it is "galactic" (huge
constant factors, useless at practical sizes). The post then applies this to cryptography. A rumored
elliptic-curve attack may be practically meaningful, but the author predicts that most schemes will
survive with bigger parameters, and that returns from ever-more-complex AI constructions will
diminish. The closing section is self-described as "a very opinionated take".

## Key claims

### The results the post starts from

The post lists recent AI "algorithmic discoveries":

- sub-n-log-n integer multiplication (an `openai/math` preprint dated September 23, 2026);
- matrix multiplication in O(n<sup>9/4</sup>) (an `openai/math` preprint dated October 2, 2026);
- "disproving the exponential time hypothesis" (linked to an OpenAI blog post);
- a "quantum quasi-polynomial attack on lattices" (Anthropic's, per the linked report).

It adds that "the most-feared is a rumored O(n<sup>1/3</sup>) attack on elliptic curves", which would
put some deployments "into the realm of (albeit very very expensive) practical attackability".
"Most - but not all - of the results appear 'galactic'".

### How the algorithm works (author's explainer)

- **Baseline.** Classic FFT multiplication is O(n·log(n)<sup>1+ε</sup>): an FFT of width about
  n/log(n), depth about log(n), with modular multiplications costing O(log(n)<sup>1+ε</sup>).
- **FFT from Walshes.** The FFT width is a product of distinct primes. Reordering the values into a
  k-dimensional hyper-rectangle turns the transform into per-axis prime-size FFTs, done with Rader's (or
  Bluestein's) algorithm. Butterflies are run in parallel across dimensions and replaced by
  k-dimensional Walsh transforms.
- **Walshes slightly faster.** Values are tracked by "type" (the paper's "frame"). Pairs of values swap
  roles through "shears", using non-axis "directions" that must be odd-weight and even-intersection.
  With weight-3 directions there are about d³/6 of them. Go-between "side wires" and d+1 "center
  wires" carry the values, using a standard reversible-computing trick. This saves a step on each of
  the about d³/6 pairs at the cost of 2d(d+1) extra center-wire steps.
- **Tensor and recurse.** Three shears make a swap, so the construction is tensored in a cube and then
  recursed by replacing the inner √NOT with a Walsh. The result: N Walshes in
  O(N·log(N)<sup>log<sub>m</sub>(l)</sup>), which "In practice" is roughly
  O(N·log(N)<sup>1−2<sup>−182</sup></sup>).

### Five lessons (opinion)

1. **Old building blocks.** Breaking one super-linear task into fewer super-linear pieces plus linear
   work "is the fundamental trick behind Karatsuba and Strassen".
2. **Complicated.** Algorithm design is like Lego: "Human math is doing that with the constraint that
   we humans are only able to keep 5-9 objects in our heads at once. AI math is the same, using the
   same basic Lego bricks, but keeping 6089 objects in its head at once instead".
3. **Complexity is the source of galacticness.** "The complexity of the algorithm is both what put it
   slightly outside our reach to invent before the bots came, *and* what makes it impractical in real
   life." He sees the same pattern in indistinguishability obfuscation.
4. **Diminishing returns.** Schoolbook O(n²) multiplication lasted hundreds of years and FFT-based
   multiplication about sixty. Matrix multiplication went from O(n³) to Strassen's O(n<sup>≈2.8</sup>),
   to O(n<sup>≈2.37</sup>), to "an AI-driven leap to O(n<sup>2.25</sup>) - but in reality, only Strassen
   ended up useful". The jump from "smart high school student" to "2000-era human frontier" is
   "plausibly more meaningful" than from there to "superintelligent god math".
5. **An inverse Busy Beaver.** Asymptotic complexity may be "an incomputable infimum over an infinite
   set of algorithms". Few "elegant" algorithms have appeared since 2000, and AI has "merely" continued
   and accelerated that trend.

### Applying this to cryptography (prediction)

An O(n<sup>1/3</sup>) elliptic-curve break could be "meaningful" and non-galactic, because with
exponential asymptotics "it's much easier for better asymptotics to overcome worse constant factors".
The precedent is factoring: trial division, then 1970s O(n<sup>1/3</sup>) algorithms, the quadratic
sieve, then GNFS, whose gain over the quadratic sieve was smaller than the sieve's gain over trial
division, despite a large complexity increase. His predictions:

- "I believe that P ≠ NP."
- Few deployed algorithms will be "*fully* broken"; many will be broken "*at current parameter
  settings*", forcing parameter bumps. He predicts "lattice-based signatures will become less concretely
  efficient than hash-based signatures".
- "the gains from going from 5 to 15 lego bricks will be greater than the gains from going from 15 to
  1000 lego bricks."
- Reactions will mostly be "I could have invented that" given IQ-boosting drugs, all prior art, and
  "another 8720 years". Progress will feel like acceleration but "ultimately continuous".

## Why it matters

The post looks at the content of an AI-found result, not at headlines or checks. That gives
[[AI for Mathematical Discovery]] a picture of what such discoveries are like: recombination at a
scale of complexity humans cannot hold, with the same complexity making the result impractical. Its
cryptography predictions belong with [[AI-Discovered Cryptographic Attacks]]: the threat it describes
is parameter erosion, not total breaks, with exponential-time attacks the likeliest to matter in
practice.

## Tensions / open questions

- **Internal inconsistency on the latest bound.** The lessons section says "the latest result" reaches
  O(n·log(n)<sup>0.5+ε</sup>), but that link points to an earlier post on obfuscation, while the
  explainer derives an exponent of about 1−2<sup>−182</sup>. Which bound the AI preprint proves is not
  settled by the capture. Separately, the post says the algorithm is "already not optimal", linking a
  third-party site.
- **"6089 objects"** is a rhetorical figure, not a measurement.
- **The elliptic-curve attack is "rumored".** Compare [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]],
  where the advisories suggest 256-bit curves may be weakened but no attack is described.
- **Lattices versus hash-based signatures.** His prediction resembles Nic Carter's reading, which Zvi
  says is "not what the papers, CIRG or the NSA are saying". This post is about long-run concrete
  efficiency, not a current break.
- **Continuity versus discontinuity.** His "ultimately continuous" view sits against the vault's
  [[Recursive Self-Improvement]] material; he bases it on diminishing returns to complexity, not on
  compute.
- **No verification is discussed.** He does not say whether the preprint was formally checked.

## Affected pages

- [[AI for Mathematical Discovery]]
- [[AI-Discovered Cryptographic Attacks]]

## Raw capture

- [[knowledge-base/raw/sources/What AI math is like a look into the sub-n-log-n multiplication algorithm]]

## Citations

- Canonical URL:
  <https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html>
  (the captured link carried a `utm_source=tldrnewsletter` parameter, removed here).
- **Date.** The capture's `published` field is empty. December 7, 2026 comes from the body header
  ("2026 Dec 07") and the URL path. Captured December 9, 2026.
- **Author recovered, not stated.** The capture's `author` field is empty and the body has no byline.
  Attribution to Vitalik Buterin rests on the vitalik.eth.limo domain and the post's links to earlier
  posts on the same domain (on FFTs and obfuscation). A read-only fetch of the canonical page showed the same date
  and title, also without a byline.
- The capture is mostly inline SVG diagrams and base64 images; only the prose was summarized.

## Related pages

- [[AI for Mathematical Discovery]]
- [[AI-Discovered Cryptographic Attacks]]
- [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]]
- [[Charlie Wood - AI Comes for Quantum Field Theory]]
- [[David R. MacIver - Some Thoughts on AI and Mathematics]]
- [[OpenAI]]
- [[Recursive Self-Improvement]]
