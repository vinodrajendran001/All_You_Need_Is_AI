---
type: concept
created: 2026-12-11
updated: 2026-12-11
tags:
  - concept
  - cryptography
  - security
  - mathematics
source_ids:
  - src-2026-12-05-zvi-mowshowitz-ai-cryptography
  - src-2026-12-07-vitalik-buterin-sub-n-log-n-multiplication
status: active
---

# AI-Discovered Cryptographic Attacks

## Definition

Algorithms or mathematical results, found with substantial help from AI models, that lower the cost of
attacking a cryptographic primitive (lattices, elliptic curves, factoring-based schemes). The page
tracks what was disclosed, what was withheld, how defenders reacted, and how practical the attacks
are. That last point matters because most AI algorithmic results so far are asymptotic and may be
impractical.

## Why it matters

Cryptanalysis is a domain with definite checks, the kind where AI capability is expected to rise
fastest (see [[AI for Mathematical Discovery]]). Zvi, invoking Eliezer Yudkowsky's remark about the
Riemann hypothesis, says AI "will be very good at anything you can definitely test", and adds in his
own words: "Cryptography counts." Unlike most AI mathematics, a result here can force
immediate changes to deployed infrastructure, and it raises the stakes of model-weight security and of
how labs disclose dual-use findings.

## Current synthesis

### The late-2026 episode, as relayed by Zvi Mowshowitz

[[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]] separates two events:

- **Disclosed.** On November 30, [[Anthropic]] released four lattice papers "found using unreleased
  Claude models". The main result is a quantum, quasi-polynomial-time algorithm for "certain
  module-lattice problems, including some versions of Ring- and Module-LWE", relevant to ML-KEM and
  ML-DSA only "for very large key sizes". At real sizes it is "dramatically slower than the methods
  that already exist". Anthropic says it lowers "long-term confidence in structured lattices" while
  the other three papers raise confidence in unstructured ones. CIRG, a group of 20+ cryptographers,
  said there was no short-term danger and recommended continuing the PQC transition.
- **Undisclosed.** Per FT and The Information reporting that Zvi links, the NSA advisory was
  triggered by distinct, "non-public advancements found by both OpenAI and Anthropic". A joint ONCD/NSA/CISA statement said
  these "do not present an immediate and widespread threat" but urged acceleration. Filippo Valsorda
  reads the advisory as saying "256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are
  likely broken or significantly weaker than we thought" and infers a classical attack. That is
  inference from wording, not a disclosed result.

### Defender reactions reported

Chrome intends to stop trusting ECDSA P-256 CA keys "As of March 15, 2027", an estimated "about 23%
of websites with non-expired certificates". Mozilla and Microsoft Edge announced related changes.
Cloudflare's full upgrade is due by Q2 2027 (per Haseeb Qureshi); Zvi adds that the earlier target
was 2029. Per The Information, [[OpenAI]] put cryptography research on a "need-to-know" basis after Mark Chen warned a breakthrough
could "melt the internet". Per the NYT, the NSA asked labs to pause such research.

### How practical will such attacks be?

[[Vitalik Buterin - What AI Math Is Like]] argues that most AI algorithmic results are "galactic":
their complexity is what makes them both hard for humans to find and impractical. Exponential-time
problems are the exception, where "it's much easier for better asymptotics to overcome worse constant
factors". A rumored O(n<sup>1/3</sup>) elliptic-curve attack could therefore be meaningful. His
prediction: few schemes "*fully* broken", many broken "*at current parameter settings*", with
parameter bumps and diminishing returns from ever more complex attacks. He predicts lattice-based
signatures will become less concretely efficient than hash-based ones. This is opinion.

## Open questions

- What are the undisclosed findings, and is the inferred elliptic-curve weakening classical or
  quantum? No source in the vault describes them.
- Does RSA need to move too? Filippo says the NSA did not call it out; Cloudflare's CEO said to
  "Assume anything that uses RSA or Elliptic Curve cryptography".
- What disclosure norm should labs follow? The episode included hash-posted leaks, vagueposting
  executives, and a reported NSA-requested pause.
- How long until open-weight models reach these capabilities? Zvi argues the world "does not have until
  2031".
- Will AI attacks stay mostly galactic, as Vitalik predicts, or will practical breaks recur?

## Related pages

- [[AI for Mathematical Discovery]]
- [[Agent Security and Governance]]
- [[Anthropic]]
- [[OpenAI]]
- [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]]
- [[Vitalik Buterin - What AI Math Is Like]]
