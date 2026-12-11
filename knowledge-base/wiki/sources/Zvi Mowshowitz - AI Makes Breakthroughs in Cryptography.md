---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-05-zvi-mowshowitz-ai-cryptography
source_title: "AI Makes Breakthroughs in Cryptography"
source_author: "Zvi Mowshowitz"
source_url: "https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography"
tags:
  - source/summary
  - cryptography
  - security
  - mathematics
  - ai-governance
source_ids:
  - src-2026-12-05-zvi-mowshowitz-ai-cryptography
status: active
---

# Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography

## Summary

Zvi Mowshowitz's roundup, published December 5, 2026, covers ten days in which AI-found mathematics
reached deployed cryptography. Two things happened, and the post keeps them apart. [[Anthropic]]
published four lattice-cryptography papers whose headline attack is quantum and impractical at real
key sizes. Separately, the NSA, US agencies, and a coalition of large companies urged an accelerated
move to post-quantum cryptography (PQC). Per FT and The Information reporting that Zvi links, that
urgency was triggered by **distinct, non-public** findings from both [[OpenAI]] and Anthropic. Most of the post is quotation
(lab threads, agency statements, cryptographers, journalists, social posts) plus Zvi's commentary on
communication and risk. Nearly every factual claim here is secondhand through Zvi; none of the
undisclosed findings is described anywhere in the capture.

## Key claims

### The timeline as Zvi lays it out

- **November 25.** Scott Aaronson posts that he is virtually certain the labs are sitting on
  cryptographic bombshells.
- **November 29 to 30.** Charles Hoskinson, saying he was briefed, posts the Anthropic paper's title as
  an unsalted hash; it is reversed the next morning.
- **November 30, 6pm.** Anthropic posts the papers (on GitHub under `anthropics/formal-math`) and the
  Cryptography Incident Review Group (CIRG), "a group of 20+ cryptographers formed that weekend",
  says there is no short-term danger.
- **December 2.** The NSA advisory and a joint ONCD/NSA/CISA statement; that evening Filippo Valsorda's
  analysis and a joint industry statement.
- **December 3.** Google and Mozilla announce migration away from P-256.
- **December 4.** Martin Shkreli trolls the internet claiming a proof of P=BQP; OpenAI's Mark Chen denies it.

### What Anthropic released (first-party, quoted)

- The main result is an algorithm that "in theory" solves some math problems behind ML-KEM and ML-DSA
  on quantum computers asymptotically faster, but "only for very large key sizes". CIRG describes it
  as "a *quantum, quasi-polynomial-time* algorithm for attacking certain module-lattice problems,
  including some versions of Ring- and Module-LWE".
- "For real-world key sizes, the method is still dramatically slower than the methods that already
  exist." The results "lower our long-term confidence in structured lattices", while "the other three
  papers" raise confidence in unstructured lattices.
- They "were found using unreleased Claude models" and shared in draft with outside cryptographers and
  the US government.
- CIRG recommends continuing the PQC transition, choosing "the highest security level each application
  can support", hybrids across mathematical foundations, and agile systems.
- Zvi notes the disclosure "did not go great" and followed "a prior months-old incident" in which
  Anthropic's disclosure methods "were seen as reckless".

### The separate, undisclosed findings (secondhand)

- Zvi, linking FT and The Information reporting, writes that the NSA alert was triggered by
  "non-public advancements found by both OpenAI and Anthropic", distinct from the released papers. In
  the FT, one person said the lattice research "was not a big deal, and it's getting conflated with the more serious disclosures."
- The joint government statement says AI companies "have disclosed discoveries that impact the
  security of some cryptography currently in use" and that these "do not present an immediate and
  widespread threat", while urging acceleration. It cites Executive Order 14412, signed in June.
- Per The Information, Mark Chen recently told OpenAI researchers to stop using its AI on problems
  "that might break cryptography". On Nov. 12 he told employees a breakthrough involving encryption
  could "melt the internet", and OpenAI put such research on a "need-to-know" basis. Per the NYT, the NSA asked the labs to pause cryptography research.

### Reading the advisory (opinion, secondhand)

Filippo Valsorda's reading of the NSA text:

1. "256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly
   weaker than we thought".
2. RSA and P-384 "*might* be fine as an interim solution" but "can only be a stopgap".
3. ML-DSA and ML-KEM are "what we need to move to ASAP".

He infers "this is a classical attack", since a quantum algorithm alone would not be a significant
threat without quantum-computer progress. Zvi annotates one of Filippo's claims: "Claude says this
specific claim is wrong but that the conclusion is right." Cloudflare CEO Matthew Prince, by contrast,
said "Assume anything that uses RSA or Elliptic Curve cryptography", which Zvi notes effectively
calls out RSA where Filippo says the NSA did not.

### Concrete actions reported

- Chrome intends to stop trusting ECDSA P-256 CA keys "As of March 15, 2027"; one estimate says this
  affects "about 23% of websites with non-expired certificates". Google's own CA is pausing ECDSA
  issuance; Mozilla and Microsoft Edge announced related changes.
- Cloudflare's timeline is a "full upgrade by Q2 2027" (per Haseeb Qureshi), which Zvi notes is "up
  from a previous target of 2029".
- Bitcoin "is now down 20%", per Zvi.

### Zvi's position

- On communication: there is no way to make people notice, not panic, and not get angry at once.
  "There really, really is no winning. There is only less losing." Yet "People need to panic more."
- Citing Eliezer Yudkowsky on the Riemann Hypothesis: "AI will be very good at anything you can
  definitely test. Cryptography counts."
- "Open models will eventually get similarly capable to today's internal models", so "the world most
  definitely does not have until 2031", the UK NCSC's target. Model-weight security and export controls
  matter more if models can break encryption.
- Nic Carter read the lattice result as pushing toward hash-based schemes; Zvi says this "is not what
  the papers, CIRG or the NSA are saying".

## Why it matters

This is the vault's first case where AI-found mathematics forced deployed-security changes: browser
trust rules, CA issuance, and vendor timelines. It pairs with [[AI for Mathematical Discovery]]: the
domains where AI is strongest are those with definite checks, and cryptanalysis is one. It also shows
a lab disclosure regime under strain: labs hold findings back, brief government and industry, and
publish only the less dangerous part. Restricting research internally is the "contain the capability"
choice that safety discussions usually leave abstract.

## Tensions / open questions

- **The decisive findings are undisclosed.** What broke, and how badly, is inferred from advisory
  wording. Filippo's classical-attack inference and Qureshi's P=BQP guess (which Zvi calls
  "inconsistent with the NSA advisory") are both speculation.
- **Experts disagree on RSA.** Filippo says RSA was not called out; Prince says to assume it is
  affected.
- **"Immediate and widespread" is ambiguous.** Filippo reads it as possibly "immediate but not
  widespread".
- **Fact-checking by model.** Zvi's correction of an expert rests on what "Claude says", unverified.
- **Disclosure norms are unsettled.** Hash-posted leaks, vagueposting CEOs, and a reportedly
  NSA-requested pause all appear; no standard is described.
- **The Riemann Hypothesis link.** Zvi links an earlier post of his whose URL reads
  "claude-and-levent-alpoge-prove-the"; this capture adds no detail on verification.

## Affected pages

- [[AI-Discovered Cryptographic Attacks]]
- [[Anthropic]]
- [[OpenAI]]
- [[AI for Mathematical Discovery]]

## Raw capture

- [[knowledge-base/raw/sources/AI Makes Breakthroughs in Cryptography]]

## Citations

- Canonical URL: <https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography> (the captured
  link carried a `utm_source=tldrnewsletter` parameter, removed here).
- By Zvi Mowshowitz, published December 5, 2026; captured December 8, 2026.
- Mostly a quotation roundup. Claims attributed to the FT, The Information, the NYT, Filippo Valsorda,
  CIRG, and named social-media posters are reproduced from Zvi's quotes; the originals were not read.
  Banter (Product Hunt, roon, and similar replies) is omitted.

## Related pages

- [[AI-Discovered Cryptographic Attacks]]
- [[Anthropic]]
- [[OpenAI]]
- [[AI for Mathematical Discovery]]
- [[Vitalik Buterin - What AI Math Is Like]]
- [[Charlie Wood - AI Comes for Quantum Field Theory]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
- [[Agent Security and Governance]]
