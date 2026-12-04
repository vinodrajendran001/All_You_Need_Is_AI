---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-12-01-david-maciver-ai-and-mathematics
source_title: "Some thoughts on AI and mathematics"
source_author: "David R. MacIver"
source_url: "https://drmaciver.com/2026/12/some-thoughts-on-ai-and-mathematics/"
tags:
  - source/summary
  - mathematics
  - formal-verification
  - automated-research
source_ids:
  - src-2026-12-01-david-maciver-ai-and-mathematics
status: active
---

# David R. MacIver - Some Thoughts on AI and Mathematics

## Summary

David R. MacIver, a software developer who did an undergraduate and master's degree in mathematics but
left before a PhD, writes a personal essay on what LLMs and the Lean proof assistant mean for
mathematics. He is both alarmed and delighted. He says he "felt the world drop out from under me when
Alpoge and Claude proved the Riemann Hypothesis", and calls the moment the first that made him think
"the singularity just started" as "more than about 30% serious". His central argument is economic:
answering mathematical questions "got vastly easier" while asking interesting ones did not, which
breaks a status system built on answering. He then describes two "understated" uses he finds more
exciting than headline proofs: routine formalization that catches errors in published mathematics,
and exhaustive "equational theories"-style projects, including his own LLM-driven topology project.
The essay is opinion plus a first-person project report. Its results are self-reported, mostly
unreviewed, and in his own words "mostly boring".

## Key claims

### Answering got cheap; asking did not

It "used to be the case that it was easier to ask interesting questions than it was to answer them".
Because mathematics "tied mathematical status to answering questions" as "the best proxy we had for
mathematical understanding", two things happen at once: the field is "strip mining" a "previous surplus
of open interesting questions", and the old incentive structure is being destroyed. He expects a new
equilibrium once "we run out of most of the existing backlog" and depend on people "metabolising
enough of the mathematical output to start asking new questions". LLMs could automate question-asking
too ("Yup, definitely"), but "not ... the entirety of it". A footnote, apparently attached here,
says he has an LLM "partially automating that" over "a very narrow domain". Another gives his bets: Collatz "lasts a while", P = NP
"falls in the next year or two", and the "long tail of relatively easy problems" goes.

### It is still mathematics, if someone understands it

He answers "is it really doing mathematics?" with "Yes": mathematics "reinvents itself on the
regular" (formalization, rigorization, calculus, algebraic notation), and computers already ended the
era of hand-calculated sums and integrals. His caveats: typing "Prove Riemann Hypothesis make no
mistakes" without understanding the *question* "seems like pointless clout chasing", and "a human has
to understand the result or it's not really doing mathematics any more".

### Routine formalization as error-catching

"a decent chunk of published mathematics is just false", he writes, citing a false result he met
"as recently as last week" that "several other papers had subsequently built on". Formalizing results
in Lean "somewhat automatically" is "kinda incredible for catching this problem", and "even without the
Lean, LLMs are really good at catching errors in published proofs." He says a social problem is "now
just solved": proofs by credible mathematicians that nobody bothers to refute. His example is Enflo's
proof of the invariant subspace conjecture for Hilbert spaces, which "has been in this state for a few
years" and is, "as expected, wrong", linking a page on his own GitHub Pages site. The capture does not
say how that refutation was produced or whether anyone else has checked it. He does not expect
mathematicians to start in Lean ("an unnatural thing to do") but expects it to become "reasonable to
expect for every published paper to be formalised".

### Exhaustive projects: equational theories and topology by example

The Equational Theories project proves or refutes every implication between magma laws "involving at
most 4 operations", which "requires proving **22,028,942** theorems". He first thought it "cute", then
concluded "now we can do this for *everything*". His own project asks LLMs, "both through their own
work and studying the existing literature", to settle which combinations of topological properties
can hold together, building on Steen and Seebach's *Counterexamples in Topology* and the pi-base
database. pi-base has **245** properties; the current count of assignments "consistent with all the
theorems I know of about these properties today" is **1,179,534,787,416,790**, which he expects to fall
"*much* lower". The output is "already at about **9MB** of lean code and barely scratching the
surface", the site's prose is all LLM-written, and it is "a bit of a disorganised mess where we're
generating a dataset before we're generating tools to understand it".

Reported results, all self-reported: an LLM "working for me" proved that normal Hausdorff
sigma-compact totally disconnected spaces are zero-dimensional ("not even a very useful result", but it
"cleared out a bunch of possible rows"). Formalizing the literature found that Misra's 1971 construction
of a Hausdorff connected P-space in "A topological view of P-spaces" in fact yields a totally
disconnected space, a construction he says can be repaired, and an error that "has gone unremarked in
the literature for over 50 years" "as far as I can tell". It also produced a theorem that continuous
maps from a connected, locally connected space into a biconnected Hausdorff space are constant
("probably a known folklore result") and a new "Complete Erdős dispersion space". "In terms of super
exciting results, that's about as good as it gets so far."

### Tools for "slightly posthuman" objects

The "next big thing in mathematics", he argues, will include tools for studying "these huge slightly
posthuman mathematical objects". A footnote adds that LLMs are "*great* mathematical tutors even while
kinda sucking at mathematical exposition": he says he now "basically get[s]" set-theoretic forcing.

## Why it matters

[[AI for Mathematical Discovery]] organizes its cases by what checked a result and who is responsible
for it. MacIver adds a different kind of case: high-volume, low-novelty formalization where Lean is the
checker and most theorems are dull, and where the payoff is error detection in human literature rather
than headline conjectures. He also states a strong claim (a Claude-assisted Riemann Hypothesis proof)
that the vault has no source for. His thesis that answering got cheap while asking did not is the
execution-versus-taste split from [[Automated AI Research]] stated by a practitioner in mathematics,
with the added point that status and incentives, not only capability, are what break.

## Tensions / open questions

- **The Riemann Hypothesis claim is unsourced here.** It is stated as fact with no link, checker, or
  description. The only other vault capture that mentions it, the raw capture behind
  [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]], refers to a "recently announced" proof
  and links a PDF at alpo.ge; neither source says whether the proof was formalized or reviewed. The
  vault should record it as reported, not established.
- **Statement fidelity is not discussed.** He treats Lean formalization as confidence-raising, while
  [[Nikolas Göbel - Informal Verification]] records cases where Lean code did not state the claimed
  theorem. For his literature corrections (Enflo, Misra), whether the formal statements match the
  original claims is not shown in the capture.
- **The counterexample claims are one author's, unreviewed.** He emailed "the authors of the result"
  without reply (the capture lost footnote markers, so which result is unclear), and the Misra error's
  novelty is hedged "as far as I can tell".
- **That answering "got vastly easier" is asserted**, with no measure of how many open problems fell or at
  what cost.
- His bets (P = NP falling "in the next year or two"; Collatz lasting) are explicitly personal predictions.

## Affected pages

- [[AI for Mathematical Discovery]]
- [[Automated AI Research]]

## Raw capture

- [[knowledge-base/raw/sources/Some thoughts on AI and mathematics]]

## Citations

- Canonical URL: <https://drmaciver.com/2026/12/some-thoughts-on-ai-and-mathematics/> (the captured
  link carried a `utm_source=tldrnewsletter` parameter, removed here).
- **Author recovered.** The capture's `author` field is empty. The body's footnote 15 quotes a reader
  addressing him as "David", the domain is drmaciver.com, and a read-only fetch of the canonical URL on
  2026-12-04 showed the page header "David R. MacIver's Blog" and the date 1 December 2026. No figures
  were imported from the fetch.
- Published 2026-12-01 (capture frontmatter, confirmed by the page); captured 2026-12-03. The
  `source_id` uses the publication date.
- Capture quirks: footnote markers were stripped from the body, so footnotes appear only as a list at
  the end; footnote 15's count is garbled ("all 261 $2^{61}$ $2^{61}$ assignments", most likely 2^61)
  and is not quoted as a number here.

## Related pages

- [[AI for Mathematical Discovery]]
- [[Automated AI Research]]
- [[Nikolas Göbel - Informal Verification]]
- [[PSI Research - A Proof of the Aaronson-Ambainis Conjecture]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Recursive Self-Improvement]]
- [[Reward Design for RL]]
- [[Anthropic]]
