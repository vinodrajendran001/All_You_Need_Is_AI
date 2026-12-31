---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-23-symbolic-software-anthropic-crypto-dump
source_title: "Making Sense of Anthropic's Crypto Dump"
source_author: "Symbolic Software"
source_url: "https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/"
tags:
  - source/summary
  - cryptography
  - formal-verification
  - security
  - mathematics
source_ids:
  - src-2026-12-23-symbolic-software-anthropic-crypto-dump
status: active
---

# Symbolic Software - Making Sense of Anthropic's Crypto Dump

## Summary

This is a critical review by Symbolic Software, a cryptography audit and formal-verification firm
that promotes its own tools and audits in the same post. Its subject is an [[Anthropic]] release:
"In December 2026, Anthropic dropped 222 cryptography and mathematics notes written by Claude in a
single repository. Almost every note comes with a Lean 4 formalization". The firm says it "went
through all 222" notes, reading:

- the papers and LaTeX proofs;
- the soundness reports and raw spreadsheets;
- the hardware tests;
- the Lean 4 statements and documentation.

It presents "the ten worst cases in the repository". The capture does not link the repository, and
the vault has no Anthropic source describing this release.

The argument is that a "proved in Lean" badge often certifies less than the note's title claims. The
post finds several ways this happens:

- security bounds that are vacuous at real sizes;
- proofs about an idealized processor or an abstract cost model;
- shipped code that Lean never checks;
- formalized specifications with known gaps;
- an empirical study whose AI graders, the post says, recognized the schemes they graded.

Much of the evidence is taken from the notes' own soundness files, READMEs and tests. The firm calls
the pattern "Verification Facade" and "verification theatre", terms from its own earlier papers.

## Key claims

### Bounds that are empty at real sizes

- **Note 000007 (ML-DSA, NIST's main post-quantum signature standard).** No Lean theorem bounds the
  reductions' running time. By the note's own cost estimates in `SOUNDNESS.md`, its quantum
  reductions are slower than cracking ML-DSA directly.
  - The polynomial-oracle quantum reduction takes up to 2^165 field multiplications (2^167 for
    ML-DSA-87). That is slower than breaking MLWE at ML-DSA-44 (2^112), equal to breaking it at
    ML-DSA-65 (2^165), and slower than breaking MSIS at both levels (2^107.6 and 2^159.8).
  - The firm's verdict: "thousands of lines of real, passing formal proofs that fail to establish
    the concrete security property the title advertises."
  - Strong unforgeability at ML-DSA-44 "quietly relaxes the MSIS norm bound by 17 percent (from
    380,930 to 445,441)".
- **Note 000005 (Sylvanite, a Rust post-quantum OPRF).** Deployers are told to retire a key after
  2^55 to 2^63 requests. Yet against an attacker doing 2^128 operations, the Lean-proved quantum
  bound for password hardening goes vacuous after 2^16.3 sessions "(about 80,700 logins)". Its
  target is NIST Category 3, and the README admits that only two narrow attacks reach it and that
  "the proved bounds alone do not establish it."
- **Note 000006 (FAEST′, a modified NIST signature finalist).** Its `SOUNDNESS.md` states: "FAEST′
  is assumed to be unforgeable with seven fixed hashes. No theorem discharges that assumption or
  gives it a value." The README also says the variant is "more vulnerable to faults than FAEST". The
  firm calls the package, with its 519 Lean statements, "pure verification theatre".
- **Note 000018.** Its title promises public-key encryption from Goldreich's one-way function, but
  the scheme "never runs Goldreich's function". The function appears only "inside a 200-page proof".
  At the smallest parameters the proof covers, a key takes more than 2^(2^(2^(2^42,000))) bits,
  against about 2^266 atoms in the observable universe. The firm does not object to the mathematics:
  "Pure asymptotic complexity theory is completely legitimate when framed as pure asymptotic
  complexity theory."
- **Notes 000040 and 000041.** These follow-ups reuse the same construction. In the toy cipher of
  000041, "four rounds are already broken by linear algebra, chosen-plaintext attacks reach seven
  rounds".
- **Note 000088.** It promises "unconditional key agreement at a concrete size".
  - Alice and Bob spend 2^43 logic gates and random bits and transmit a 253-gigabyte random string
    to prove that an eavesdropper needs 7 percent more logic gates (4.65 gates per bit versus 4.34).
    The README itself says "Seven percent is worthless as protection."
  - Per the note's own `tex/attacks.tex`, a normal computer with RAM reads back 185 megabytes and
    recovers the key in 2^34 bit operations, "512 times fewer operations than Alice and Bob spent".

### Proofs about an idealized machine, or about a different program

- **Notes 000003 and 000015.** Note 000003's C and assembly implementations of ML-KEM, ML-DSA and
  SHA-3 are proved in Lean against Note 000015's processor model. That model is an idealized CPU
  that assumes away speculative execution, data-dependent prefetchers, store-bypass leakage and
  frequency throttling.
  - Note 000003's own hardware tests found that on Apple M2 the GoFetch prefetcher pulled the
    attacker's chosen cache line into cache "25 to 26 percent of the time (versus 0.2 to 0.9 percent
    for the control)", even with Data-Independent Timing enabled. The README's mitigation column
    reads "none in this code".
  - On AMD Zen 5, ML-DSA signing ran "up to 4 cycles faster" on constant or sparse secret keys.
  - The machine code compiled from the C layer is "only tested, never proved in Lean". The firm's
    line: "A constant-time proof for an imaginary CPU does not protect keys on a real one."
- **Notes 000025 and 000028.** The repository's index lists both under "Schemes that have been
  run", but their Lean proofs change the cost model.
  - Note 000028's README says: "Theorem 4.2 has the exponents given in the paper, but a different
    unit, so neither theorem formally implies the other."
  - "Lean never checks the Rust code either."

### A specification library with measured gaps

- **Note 000014.** It begins: "A proof about cryptographic code is worth no more than the
  specification it is stated against."
  - It transcribes 88 standards (31 NIST publications, 55 RFCs, SEC 1 and X.690), and 13 other notes
    import it.
  - Its own self-audit found 1,711 previously missed items: 737 added to Lean and 974 documented as
    departures.
  - Capture-recapture statistics estimate that "80 to 170 undocumented missing requirements still
    remain".
  - When the authors deleted 84 real conditions as a test, "the review missed 41 of 84 (49
    percent)".

### An empirical study built on model recall

- **Note 000090.** It claims "57% of special encryption designs get broken, compared to 7% of
  generic ones". The scheme descriptions were written by "an AI that already knew which schemes had
  been broken", and two other AIs graded them.
  - "Both AI judges named all 125 of 125 competition submissions correctly, named 419 of 478
    academic proposals, and recalled the fate of 70 of the 82 broken proposals."
  - For 2026 breaks after the judges' training cutoff, an AI judge still claimed to "recall" the
    outcome of 5 of the 7 broken proposals.
  - The note's own `lean/README.md` admits that Lean never checks whether a scheme was broken or
    fairly graded. The 1,664-line Lean proof "just verifies that 37 divided by 65 is 57 percent and 4
    divided by 60 is 7 percent". The firm's verdict: "Putting circular LLM polling through a proof
    assistant does not make it science."

### The takeaway, in the firm's words

- "AI-assisted theorem proving is genuinely useful for formalizing well-scoped mathematics, and some
  of the pure-math and complexity notes in this repository check out cleanly." No count is given.
- "Dumping 222 dense notes in one release ensures that titles and 'proved in Lean' badges travel far
  faster than anyone can check the fine print. A formal proof only guarantees that a conclusion
  follows from its definitions and assumptions. Deciding whether those definitions match real
  hardware, whether the assumptions hold up, and whether the bounds mean anything at real sizes is
  still design-level cryptographic judgment."

## Why it matters

This is outside scrutiny of an AI lab's formal-verification release. It takes the statement gap
recorded for mathematics and makes it concrete for security. A Lean proof can be valid and still fail
to protect anything:

- its bounds may be vacuous at deployed sizes;
- its machine model may omit the side channel that leaks;
- the shipped code may sit outside the proof;
- the specification it relies on may be incomplete.

The post's point about bounds parallels the "galactic" argument recorded for AI attacks: asymptotic
security proofs can be as impractical as asymptotic attacks. Note 000090 shows a benchmark-style
failure. The graders were meant to judge anonymized descriptions, but they recognized the schemes,
and the post argues that reputation "steamrolled the rubric". The release volume is part of the
argument, because 222 notes arrived faster than readers could check them.

## Tensions / open questions

- **An interested critic.** Symbolic Software sells audits and tools (Verifpal, Crucible, playbooks)
  and cites its own work in most sections. It picked "the ten worst cases" from 222, so the post is
  not a representative sample. It concedes that some notes "check out cleanly" but gives no count.
- **The disclosures were the notes' own.** Much of the evidence comes from the notes' own
  `SOUNDNESS.md` files, READMEs and test folders, so the release disclosed many of its limits. The
  dispute is over titles and badges versus fine print. No Anthropic response is captured.
- **Not checkable from the vault.** The repository is not linked, so the vault cannot inspect the
  notes.
- **Not the November lattice papers, as far as the vault can tell.** The vault's earlier Anthropic
  cryptography item is the four lattice papers of November 30 in
  [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]]. This post describes a December release
  of 222 notes and does not mention those papers. Whether any of them are among the 222 is unknown.
- **Same theme, same week.** [[David Jordan - Tools for Building a Golden Library for All of Mathematics]]
  was also published by Anthropic on December 23 and raises the same definitions problem for
  mathematics. Neither post mentions the other.
- **Weak proofs, not new attacks on deployed systems.** The ten cases concern the notes' own
  constructions, implementations and proofs. Most of the attacks and leaks the post cites come from
  the notes' own soundness files, tests and attack write-ups.

## Affected pages

- [[Anthropic]]
- [[AI-Discovered Cryptographic Attacks]]
- [[AI for Mathematical Discovery]]
- [[Benchmark Optimization]]

## Raw capture

- [[knowledge-base/raw/sources/Making Sense of Anthropic's Crypto Dump]]

## Citations

- Source URL: <https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/>
- Attribution: Symbolic Software. The capture's author field is empty, so the author is taken from
  the text ("At Symbolic Software, we spent much of 2026…" and "Our position at Symbolic Software")
  and the site. A read-only fetch of the public page was used only to confirm this attribution. No
  content from the fetch is used.
- Date: published 2026-12-23 per the capture and the URL (captured 2026-12-25); the ID uses the
  publication date. A `utm_source` tracking parameter was removed from the URL.
- Exponents written as `$2^{...}$` in the capture are rendered here in plain text (for example
  2^165).

## Related pages

- [[Anthropic]]
- [[AI-Discovered Cryptographic Attacks]]
- [[AI for Mathematical Discovery]]
- [[Benchmark Optimization]]
- [[David Jordan - Tools for Building a Golden Library for All of Mathematics]]
- [[Andrew V. Sutherland - Verification Files for Lean Proofs of Langlands Reciprocity for GLn]]
- [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]]
- [[Vitalik Buterin - What AI Math Is Like]]
- [[Meta AI Research - Code Proof For Everybody]]
- [[Nikolas Göbel - Informal Verification]]
- [[LLM-as-a-Judge]]
