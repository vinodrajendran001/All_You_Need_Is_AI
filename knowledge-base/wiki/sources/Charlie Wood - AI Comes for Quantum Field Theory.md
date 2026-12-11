---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-charlie-wood-ai-yang-mills
source_title: "AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem"
source_author: "Charlie Wood"
source_url: "https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/"
tags:
  - source/summary
  - mathematics
  - formal-verification
  - automated-research
source_ids:
  - src-2026-12-09-charlie-wood-ai-yang-mills
status: active
---

# Charlie Wood - AI Comes for Quantum Field Theory

## Summary

A Quanta Magazine feature by Charlie Wood reports that, in November 2026, two groups using internal
models from [[OpenAI]] and [[Anthropic]] announced rigorous but **partial** constructions of the
Yang-Mills quantum field, the object of one of the Clay Mathematics Institute's seven Millennium Prize
Problems. Neither construction solves the full problem: both control the field over short distances,
neither pins it down over long distances. OpenAI's proof made no progress on the "mass gap"; the
article does not say whether the Sussman–Alpöge construction does. The article also reports a
complete OpenAI proof for a simpler warm-up field, the sigma model, released in October.
Most of the piece is about what happened next. The AI output arrived as million-line Lean code and
hundreds of pages of hard-to-read "slop" prose, and mathematicians reorganized into open, AI-assisted
collaborations to decode it. The article reports researchers' assessments; it does not check any proof.

## Key claims

### The mathematical target, in plain terms

Physicists compute with renormalization, which Feynman called "hocus pocus"; Wilson, Kadanoff, and
Fisher later explained it as averaging, but physicists "never fully proved that renormalization works".
Constructing a field means proving its statistical measurements settle to unique values:

- **Step one (short distances).** Give space a tiny "Lego brick" resolution, compute averaged
  statistics, then shrink the bricks to zero and show the statistics converge.
- **Step two (long distances).** Grow the patch to fill space and show the statistics still converge.
- **The mass gap.** Separately, show that making a wave in the field requires a minimum energy.

In the 1980s Tadeusz Balaban spent "Eight years and hundreds of
pages of dense, unreadable mathematics" nearly completing step one; the program then stalled until
Wojciech Dybalski, Jonathan Dimock, and others revived it in the past decade.

### The 2026 sequence as reported

- **August 23.** Levent Alpöge of Anthropic posted "a nearly 100-page mathematical proof, largely
  composed by Claude". (The article does not say what it proved.)
- **September 8.** OpenAI announced that a model had solved the Navier-Stokes Millennium problem, which
  "involved showing that the equations capturing flowing fluids could fail in certain highly contrived
  circumstances". OpenAI "narrowly beat" Tristan Buckmaster and Alpöge, who were using Claude.
- **October 6.** OpenAI released "more than 350 major mathematical results", including a sigma-model
  proof with a mass gap. Its "slop proof" runs to 250 pages.
- **October 26.** OpenAI announced in a blog post that a model had constructed Yang-Mills theory, a
  partial result from trying "all of the Millennium Problems". It gave the work to an independent
  committee of senior physicists to "shepherd" rather than releasing it.
- **About two months after September 8.** Alpöge posted "a solution to a second Millennium problem: the
  Riemann hypothesis". The article gives no account of how it was checked.
- **November 9 to 25.** Sussman and Alpöge posted their English proof (November 9) and a Lean version
  "certifying its correctness" (November 20). The shepherds posted OpenAI's Lean code on GitHub
  (November 10) and its English proof (November 25).

### Two partial constructions, assessed by experts

Ethan Sussman had estimated that a Yang-Mills construction might need **1,000** pages. For scale, the
article notes that Fermat's Last Theorem "ran to about 130 pages" and took Andrew Wiles "more than
seven years". After seeing Alpöge's proof, Sussman proposed using Claude to finish Balaban's program.
Alpöge fed Claude Balaban's work and its modern rewritings; Claude "produced a 1,000-page outline",
and the pair had it fill the gaps. Their proof "swelled to 1,400 pages". Like OpenAI's, it constructs
a unique field over short distances but not over long ones.

The shepherds' summary says OpenAI's proof shows that the statistics "do approach unique values as the
Lego bricks vanish". Dybalski called this step-one progress "quite substantial"; John Imbrie, who
worked with Balaban, called it a "huge accomplishment". On step two, OpenAI showed only that the
statistics stay "within some range": "a bit of a cop-out" (Imbrie), a "soft" method (Antti Kupiainen).
"The proof made no progress on the mass gap." The shepherds did not respond to requests for comment.

### De-slopification: AI output needs AI to read

OpenAI's Lean code "runs to over 1 million lines". Scott Armstrong set "teams of dozens of agents" on
it and within "a few days" had a **287**-page English "slop" proof. A photo caption calls AI proofs in
Lean "impossible to read". Martin Hairer started a project to further "humanize" that text with human
and AI input. Dybalski, Kasia Rejzner, and colleagues launched a collaboration to reach an independent
proof using "publicly available AI models".

Roland Bauerschmidt launched an open group for the 250-page sigma-model proof; "Dozens joined", meeting
weekly. "You definitely have to use agents to decode what's written," he said. AI prose is described
as "atrocious"; one AI fragment read "If B<sub>cream</sub> is the Cream's original attainment price …",
prompting a colleague to ask "Is this real or satire?" The group has only a high-level sense of the
proof, and understanding it in detail will take months by Bauerschmidt's estimate. Hairer notes that
Balaban's program "petered out in the '80s" because his work was too hard to read.

### Consequences researchers describe

- Shu-Heng Shao likens it to learning, after living in a building for 70 years, that its foundation
  is solid. Some had doubted that the sigma model has a mass gap; "Now they know it does."
- Bauerschmidt wants mathematics to "become more like open-source software"; Kupiainen likens picking
  apart AI output to "mining". Nathan Seiberg says the shift feels bigger than calculators.

## Why it matters

This is the strongest third-party case so far for [[AI for Mathematical Discovery]]: a science
magazine reporting named experts' assessments of AI-built constructions, with Lean code for both
partial Yang-Mills results. Once a checker accepts a proof, the bottleneck becomes human
understanding: million-line Lean files, 250- to 1,400-page AI-written proofs, and "atrocious" prose,
with agents translating the work of other agents. The release dispute also adds a governance dimension to [[OpenAI]]'s
mathematics work: a lab routed a result through chosen "shepherds" rather than publishing it.

## Tensions / open questions

- **Partial, not solved.** The headline says "Partially Solving". OpenAI's proof made no progress on
  the mass gap, the actual Millennium requirement, and the article does not say whether the
  Sussman–Alpöge construction does. Long-distance uniqueness is unproven in both constructions.
- **What the Lean actually states is not described.** The article says Lean "can essentially certify
  whether a proof is right", but the vault's [[Nikolas Göbel - Informal Verification]] records cases
  where Lean code did not state the claimed theorem. For OpenAI's result, experts are working from the
  shepherds' English summary and AI translations; who checked the formal statement is not reported.
- **The Riemann hypothesis is still reported, not checked.** This is the first article in the vault to
  report Alpöge posting a solution, after [[David R. MacIver - Some Thoughts on AI and Mathematics]]
  mentioned it in passing. It describes no verification, formalization, or expert assessment.
- **Navier-Stokes is described differently across sources.** Quanta frames it as showing the equations
  can fail "in certain highly contrived circumstances". The vault's other records describe agent counts
  and hours, not the result's content.
- **The release model is contested.** The move "angered many mathematicians"; per the article, Armstrong
  wrote that they did not need shepherds. An OpenAI spokesperson said the company is "experimenting
  with different strategies". The sigma-model results were released on October 6.
- **Who did the mathematics?** Sussman credits Balaban with "a giant chunk of the ideas, maybe all the
  key ones". OpenAI's internal process is not described.

## Affected pages

- [[AI for Mathematical Discovery]]
- [[OpenAI]]
- [[Anthropic]]

## Raw capture

- [[knowledge-base/raw/sources/AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem]]

## Citations

- Canonical URL:
  <https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/>
  (the captured link carried a `utm_source=tldrai` parameter, removed here).
- By Charlie Wood for Quanta Magazine, published December 9, 2026; captured December 10, 2026.
- Repositories named in the article (not read for this summary): `github.com/yang-mills-group/YM`
  (OpenAI's Lean code), `github.com/scottnarmstrong/yang-mills-informalization`,
  `github.com/hairer/humanise-yang-mills`, `github.com/Mathematical-QFT/YM-UV-Regularity`, and
  `github.com/bauerscr/nlsm`.

## Related pages

- [[AI for Mathematical Discovery]]
- [[OpenAI]]
- [[Anthropic]]
- [[David R. MacIver - Some Thoughts on AI and Mathematics]]
- [[Nikolas Göbel - Informal Verification]]
- [[PSI Research - A Proof of the Aaronson-Ambainis Conjecture]]
- [[Ramez Naam - Can a Million AI Agents Create Superintelligence]]
- [[Ethan Mollick - The Dot and the Swarm]]
- [[Automated AI Research]]
- [[Multi-Agent Coordination]]
