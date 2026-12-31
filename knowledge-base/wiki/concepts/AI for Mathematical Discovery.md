---
type: concept
created: 2026-11-13
updated: 2026-12-31
tags:
  - concept
  - mathematics
  - automated-research
  - formal-verification
source_ids:
  - src-2026-11-06-psi-aaronson-ambainis-proof
  - src-2026-11-09-tillman-two-kinds-test-time-scaling
  - src-2026-11-08-alex-wang-reasoning-pathfinding
  - src-2026-10-19-naam-million-agents-superintelligence
  - src-2026-10-01-mollick-dot-swarm
  - src-2026-08-28-philipp-schmid-recursive-self-improvement
  - src-2026-07-23-latent-space-eiso-kant-poolside-model-factory
  - src-2026-11-22-nikolas-goebel-informal-verification
  - src-2026-12-01-david-maciver-ai-and-mathematics
  - src-2026-12-09-charlie-wood-ai-yang-mills
  - src-2026-12-05-zvi-mowshowitz-ai-cryptography
  - src-2026-12-07-vitalik-buterin-sub-n-log-n-multiplication
  - src-2026-12-08-benjamin-todd-verifiable-tasks
  - src-2026-12-16-epoch-inference-scaling-research-math
  - src-2026-12-14-meta-ai-research-code-proof
  - src-2026-12-22-mistral-discovery
  - src-2026-12-11-kakaes-ai-math-avalanche
  - src-2026-12-07-carl-intellectual-life
  - src-2026-12-23-symbolic-software-anthropic-crypto-dump
  - src-2026-12-23-david-jordan-golden-library-mathematics
  - src-2026-12-31-sutherland-lean-langlands-gln-verification
  - src-2026-12-30-annelies-gamble-what-ai-needs-next
status: active
---

# AI for Mathematical Discovery

## Definition

The use of AI systems to produce new mathematical results. These systems include single models,
agent teams, and automated search loops. The results include proofs of open conjectures, better
algorithms, and new constructions. This differs from solving benchmark or competition problems whose
answers are already known. The question that organizes this page is: **what checked the result, and
who is responsible for it?**

## Why it matters

Mathematics is where claims of AI research ability can be checked most directly. A proof can be
machine-checked, and an algorithm's operation count can be counted. That makes it an early signal
for [[Automated AI Research]] and [[Recursive Self-Improvement]] arguments. But the vault's records
of AI mathematics range from machine-checked proofs to self-reports with no recorded check. They
should not be read as one trend.

## Current synthesis

### A ladder of verification

The vault's cases, ordered roughly by how strongly the result has been checked:

| Case | Who did the work | What checked it | Caveat |
| --- | --- | --- | --- |
| Aaronson-Ambainis conjecture, open since 2008 ([[PSI Research - A Proof of the Aaronson-Ambainis Conjecture]]) | PSI's internal research system, using a non-public Anthropic model. A human scoped, ran, and reviewed the work. | Lean accepted the proof, and later an improved version. An advisor audited the proof. Stanford researchers are reading it. | First-party; no peer review recorded; the Lean statement and code are not shown |
| Six Erdős problems with no prior published solution: #66, #101, #104, #595, `Erdos713.parts.i`, #773 ([[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]) | GPT-6 Astra and GPT-6.2 Astra agents (independent attempts, long trajectories and swarms) with up to 32× the benchmark's $300 default per problem, about $4.5 million in total | Lean, through the Comparator checker, "robust to a submission that actively tries to cheat"; experts vetted the formal statements when the benchmark was built, and "AI did not find any exploitable misformalizations" | Run and reported by the benchmark's maker; compute is disclosed in dollars, unlike most rows; the six bring FrontierMath Erdős to 26 of 68 solved publicly; each method ran once per problem |
| Yang-Mills construction, short-distance step only ([[Charlie Wood - AI Comes for Quantum Field Theory]]) | Two groups: OpenAI, announced October 26 and handed to a committee of physicist "shepherds"; separately Ethan Sussman and Levent Alpöge (Anthropic) with Claude, extending Tadeusz Balaban's 1980s program | OpenAI: Lean code that "runs to over 1 million lines". Sussman-Alpöge: a 1,400-page proof plus a Lean version described as "certifying its correctness". Named experts assessed the short-distance step | Partial: neither construction controls long distances, and OpenAI's "proof made no progress on the mass gap"; OpenAI's long-distance step is "a bit of a cop-out" (Imbrie); who checked that the Lean statements match the claimed theorems is not reported |
| 48-multiplication algorithm for 4x4 complex matrices ([[Philipp Schmid - Recursive Self-Improvement]]) | AlphaEvolve's automated search | The result is a concrete algorithm, one multiplication fewer than Strassen's **49** | Reported through a survey |
| Formal-math benchmarks ([[Ramez Naam - Can a Million AI Agents Create Superintelligence]]) | Agent teams on predeclared theorem statements | Scored tasks: Opus 5.5 on **49** weighted statements; a Lean speed exponent | Measures scaling, not discovery |
| Navier-Stokes ([[Ramez Naam - Can a Million AI Agents Create Superintelligence]], [[Ethan Mollick - The Dot and the Swarm]], [[Charlie Wood - AI Comes for Quantum Field Theory]], [[Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding]]) | OpenAI. Naam and Mollick: about **10,000** agents over **88** hours; Mollick describes roughly **2.7 million** messages. Quanta: OpenAI announced on September 8 that "one of its AI models" had solved it, and "narrowly beat" Tristan Buckmaster and Alpöge, who were using Claude. Todd: "a team of AI agents constructed a proof about 100 pages long" | Mollick says there has been no formal acceptance yet, though the Clay Institute appears to think it is settled; Quanta and Todd describe no check | No single-agent control; Noam Brown attributes "not even 10%" to multi-agent scaling. Quanta describes the result as showing the fluid equations "could fail in certain highly contrived circumstances". The sources describe the run differently (an agent count and hours, "one of its AI models", "a team of AI agents"); the figures are not merged here |
| Sigma model with a mass gap ([[Charlie Wood - AI Comes for Quantum Field Theory]]) | OpenAI, among "more than 350 major mathematical results" released October 6 | A 250-page "slop proof", which an open group led by Roland Bauerschmidt is decoding with AI help; no formal check described | Understanding it in detail "will take months", Bauerschmidt estimates |
| Literature corrections and exhaustive topology results ([[David R. MacIver - Some Thoughts on AI and Mathematics]]) | LLMs directed by MacIver | Lean for the formalized results (the project is "about 9MB" of Lean code); how the Enflo refutation was checked is not stated | Self-reported and unreviewed; mostly "trivial" theorems; statement fidelity not shown |
| Erdős 397 ([[Latent Space - Inside the Model Factory - Eiso Kant, Poolside AI]]) | Poolside's Laguna S, per Eiso Kant | None recorded | Launch-day self-report |
| Riemann Hypothesis, reported only ([[David R. MacIver - Some Thoughts on AI and Mathematics]], [[Charlie Wood - AI Comes for Quantum Field Theory]], [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]]) | Per MacIver, "Alpoge and Claude". Per Quanta, Alpöge posted "a solution" about two months after September 8. Zvi links an earlier post of his whose URL reads "claude-and-levent-alpoge-prove-the" | None recorded in the vault | Unverified: none of the three sources describes a checker, formalization, or expert assessment; MacIver mentions it in passing with no link; the vault holds no source for the proof itself, and one other raw capture mentions only a "recently announced" proof |

The table records what each source says, not whether the result is correct.

### What a proof checker settles, and what it leaves open

[[Alex Wang - What Objective Is Reasoning Solving]] argues that RL with an answer-only verifier
rewards the final answer and does not require the intermediate reasoning to be true. A proof
assistant changes this. In PSI's description, Lean is "a proof assistant in which a computer checks
every step". *This is the vault's synthesis, not a claim made by either source:* a machine-checked
proof removes the faithfulness gap for the argument itself.

It moves trust to two other places:

- **The formal statement.** Whether the Lean statement says what mathematicians mean by the
  conjecture. PSI's capture does not show the statement, and an advisor's comments on the
  formalization are mentioned but not described.
- **Expert understanding.** The Stanford group that settled a special case in August 2026 is writing
  a shorter exposition for experts. The capture records no completed community acceptance.

[[Reward Design for RL]] already notes that math rewards are checked either by matching a boxed
answer or by a Lean proof. The difference matters more for discovery than for training.

[[Charlie Wood - AI Comes for Quantum Field Theory]] (Quanta) shows the second of those places becoming the bottleneck once a checker has
run. OpenAI's Yang-Mills Lean code "runs to over 1 million lines". Scott Armstrong set "teams of
dozens of agents" on it and within "a few days" had a 287-page English "slop" proof, which Martin
Hairer's project is trying to "humanize" further. For the 250-page sigma-model proof, Roland
Bauerschmidt's open group meets weekly; "You definitely have to use agents to decode what's written,"
he says. The article reports researchers' assessments and checks no proof. Who checked that the Lean
statements match the claimed theorems is not reported, which is the gap described in the next
subsection.

The same two-place shift appears when the proof is about software. [[Meta AI Research - Code Proof For Everybody]] calls it the "semantic gap": a Lean proof "ties together an idealized program and an idealized intent, neither of which is the physical system or the human thinking behind it." For code, the formal statement has a second unchecked layer, the semantics of the programming language. Meta's options run from a certified C semantics (CompCert) to semantics an LLM "vibes" for a single program and tests against compiler conformance suites. The authors expect these vibed, tested semantics to serve as "a placeholder" until more rigorous, CompCert-style semantics exist. Their appendix also reports a small proof-method comparison on one program: on Quicksort, a direct semantic proof used **1.38M tokens** and a VCGen proof **1.08M tokens**, "a modest win for VCGen". The work is first-party. See also [[Nikolas Göbel - Informal Verification]].

### The statement gap is reported, not hypothetical

[[Nikolas Göbel - Informal Verification]] supplies outside evidence for the first of those two places.
The essay is about software verification; it opens by calling formal verification "both cool and
practical now" and then argues that a formal proof moves the risk to the formalization. It quotes Alan
Perlis ("one can't proceed from the informal to the formal by formal means"), notes that questions
arose in 2025 about which statement an AI-generated Lean proof of Erdős problem #124 had established,
and quotes a Xena Project post: "of the 290 OpenAI theorems which come with Lean code, around 38 of
them have the property that the Lean code does not even state, let alone prove, the main theorem of
the paper." These are secondhand; the vault has not read the Xena post or the Erdős #124 discussion,
and #124 is unrelated to the Erdős 397 claim in the table.

Göbel's own alternative is informal: decompose an argument into steps small enough for a model checker
to accept, a rule he traces to the Mizar checker, which accepts only "obvious inferences". He accepts
"a higher error rate when checking the proof" in exchange for avoiding the translation step, and
frames formal and informal proof as complementary. For this page the essay sets a requirement rather
than a result: an accepted Lean proof still needs someone to check that its statement says what the
paper claims.

### Why mathematics may lead

[[James Tillman - Two Kinds of Test-Time Scaling]] argues that compute spent beyond a model's training
budget should reach higher ceilings "on tasks where it is easy to recognize incremental progress, like
math or cyber". His cleanest evidence is a competition-math result (AIME25). This
agrees with the "Verifier's law" framing recorded in [[Automated AI Research]]: automation advances
fastest where outcomes can be checked. PSI's run fits the long-run pattern. The proof came during
the third day, and the system went on to improve the result twice. However, PSI reports no compute
figures, so it cannot be used to measure Tillman's ceiling or slope (see [[Test-Time Scaling]]).

The checkability that favors mathematics also covers cryptanalysis. [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]] writes, citing Eliezer
Yudkowsky on the Riemann Hypothesis, that "AI will be very good at anything you can definitely test",
and adds: "Cryptography counts." The
undisclosed findings reportedly behind an NSA advisory are the vault's first case of AI mathematics
apparently changing deployed systems: Chrome intends to stop trusting ECDSA P-256 CA keys
"As of March 15, 2027", though Google did not explain why. The late-2026 lattice papers are not that
case: Anthropic's own statement, as quoted by Zvi, says "The results do not have practical, real-world
consequences for today’s security systems." Everything there is secondhand through Zvi. See
[[AI-Discovered Cryptographic Attacks]].

[[Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding]] agrees that mathematics leads but disputes how far. He cites maths time horizons "maybe doubling
every 1-2 months", and [[METR]]'s TH2, where more-verifiable tasks doubled "every 1.6 months, compared
to 2.8 months" for an extended version of the original benchmark (TH1.1). Yet he finds the link
between verifiability and improvement speed weak: most tasks double every 2-5 months, and the least
verifiable "perhaps" every 3-10, "though we don't have a good measure". On this view mathematics is
ahead on the same road, not on a different one. He also says AI "just delivered 25 years of
mathematical results in under six months". These figures are his readings of linked sources; his
Navier-Stokes description is recorded in the table above.

### Division of labor

The clearest case keeps humans at both ends of the work.

- **Before the run.** PSI's David Turturean built the system, scoped the problem, and ran it.
- **After the run.** He prompted the model to draft the paper, reviewed it, and "is responsible for
  the paper's correctness". One advisor audited the proof, and another commented on the Lean
  formalization.

This matches the execution-versus-taste split in [[Automated AI Research]]: the system searched, and
a human chose the problem. The Navier-Stokes record cuts the other way for agent count. Brown's
attribution, and the absence of a single-agent control, mean the vault has no evidence that the
number of agents was what mattered (see [[Multi-Agent Coordination]]).

The Yang-Mills cases in [[Charlie Wood - AI Comes for Quantum Field Theory]] raise the same question from the prior-work side. Sussman credits
Balaban with "a giant chunk of the ideas, maybe all the key ones", and Claude's 1,000-page outline was
built from Balaban's work and its modern rewritings. OpenAI's internal process is not described.

### What AI-found algorithms look like

[[Vitalik Buterin - What AI Math Is Like]] works through one AI result, a sub-n-log-n integer multiplication algorithm from an OpenAI
preprint, to show what AI mathematics is like. The algorithm is "made up of building blocks that have
existed for decades" (in his words, "the fundamental trick behind Karatsuba and Strassen"),
stacked into a far more complicated construction: FFTs built from Walsh transforms, then shears,
go-between wires, cube tensoring, and recursion. His analogy: humans keep "5-9 objects in our heads
at once", while AI keeps "6089", a rhetorical figure rather than a measurement. He argues the
complexity is both why humans missed it and why it is "galactic", with constant factors too large to
matter at practical sizes. Matrix multiplication is his example of diminishing returns: AI's
O(n<sup>2.25</sup>) followed earlier gains, "but in reality, only Strassen ended up useful". He
expects progress to feel like acceleration but stay "ultimately continuous". The post calls itself
"a very opinionated take", and it is internally inconsistent about the bound: its lessons section
cites O(n·log(n)<sup>0.5+ε</sup>) for "the latest result", while its explainer derives an exponent of
about 1−2<sup>−182</sup>. The capture does not settle which bound the preprint proves, and the post
does not say whether the preprint was formally checked.

### Volume formalization: dull theorems, old errors

[[David R. MacIver - Some Thoughts on AI and Mathematics]] adds a different kind of case: exhaustive
projects in which most results are minor and the value lies in coverage. The Equational Theories
project "requires proving 22,028,942 theorems". MacIver's own LLM-driven project tries to settle which
assignments of pi-base's **245** topological properties can occur. **1,179,534,787,416,790**
assignments are currently consistent with the theorems he knows, and he expects the true number to be
"*much* lower". He calls most of its theorems "trivial" and many of the rest "tedious".

Its reported payoff is error detection. Formalizing the literature found that Misra's 1971
construction of a Hausdorff connected P-space in fact yields a totally disconnected space (one he says
can be repaired), an error that "has gone unremarked in the literature for over 50 years" "as far as I
can tell". He also says Enflo's proof of the invariant subspace conjecture for Hilbert spaces is "as
expected, wrong", without saying in the capture how that was established. He expects it to become
"reasonable to expect for every published paper to be formalised", and he keeps a human at the end of
the work: "a human has to understand the result or it's not really doing mathematics any more". All of
this is one author's self-report, and the statement-gap requirement above applies to each correction:
whether the Lean statements match the original papers' claims is not shown.

The same essay states, in passing, that "Alpoge and Claude proved the Riemann Hypothesis". The vault
has no source for that claim and records it only as MacIver's unverified report (see the table above
and the open questions below).

## What was released and who can check it

[[Mistral - Mistral Discovery and Open Science]]

The reported four laptop-generated Erdős solutions have a cost figure but no documented novelty or
verification procedure in the capture. The separately described model grading of IMO and Putnam attempts
cannot supply that missing check or establish discovery.

[[Konstantin Kakaes - The AI Avalanche Continues to Sweep Over Math]]

The December reports add a time dimension to the verification ladder. A formal statement can precede its
proof, and a separate release may supply code for only some overlapping results. Record which artifact
was checked and when, rather than promoting a whole batch.

[[Noah Carl - The Strange Death of Intellectual Life]]

A result can pass formal verification while changing incentives for researchers. Carl cites negative
reactions among 268 early-career mathematicians; the survey concerns anticipated participation, not
observed departures or proof quality.

## Three questions behind a checked theorem

**Does the proof check, and against which statement?** [[Andrew V. Sutherland - Verification Files for Lean Proofs of Langlands Reciprocity for GLn]] reports six passes and two checks
without a verdict. None rejected the library. The comparison is with the author's challenge file.
The record names Claude Code as a tool used to run checks, not as the author of the library.

**Does the statement match the mathematics?** [[David Jordan - Tools for Building a Golden Library for All of Mathematics]] describes an independent role extracting examples
from the literature before seeing the authored definitions. Held-back tests and deliberately planted
errors check whether a plausible formalization has drifted from its source. The kernel alone cannot
decide that.

**How typical is the result?** [[Symbolic Software - Making Sense of Anthropic's Crypto Dump]] selected ten cases for criticism after reviewing a release. That
is not a prevalence estimate. [[Annelies Gamble - What AI Needs Next]] repeats a year-end tally of Erdős problems without a problem list
or a specific benchmark. A count of announcements cannot substitute for an inventory of statements,
artifacts and independent reviews.

## Open questions

- How much of the PSI result came from the model, how much from the system design, and how much from
  human scoping? The capture does not say. It names neither the model nor the number of earlier
  attempts.
- When will a result in this vault be accepted through the normal mathematical process, such as an
  expert exposition, a replication, or a publication? The independent check of the Langlands challenge above covers the formal statements,
  not their correspondence with the literature.
- Do mathematical results feed back into AI R&D? AlphaEvolve also sped up a Gemini training kernel
  (see [[Automated AI Research]]), but the vault has no comparable case for proofs.
- Tillman asks what the first sign would be that test-time scaling beyond training budgets reaches
  "algorithmic taste and machine learning research". Mathematics, where problem choice is still
  human, is one place to look.
- How often does the Lean statement of an AI-produced result fail to state the claimed theorem? The
  only figure in the vault, about 38 of 290 OpenAI theorems, is a quotation in
  [[Nikolas Göbel - Informal Verification]] from a post the vault has not read, and PSI's capture does
  not show its statement.
- MacIver writes that "Alpoge and Claude proved the Riemann Hypothesis" without a link or a
  description of any check. What checked it, and has it been formalized or reviewed? Until a source
  answers, the vault records it as reported only. [[Charlie Wood - AI Comes for Quantum Field Theory]] adds that Alpöge was
  "posting a solution", and [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]] links an earlier Zvi post on it; neither describes a check.

## Related pages

- [[PSI Research - A Proof of the Aaronson-Ambainis Conjecture]]
- [[James Tillman - Two Kinds of Test-Time Scaling]]
- [[Alex Wang - What Objective Is Reasoning Solving]]
- [[Ramez Naam - Can a Million AI Agents Create Superintelligence]]
- [[Ethan Mollick - The Dot and the Swarm]]
- [[Philipp Schmid - Recursive Self-Improvement]]
- [[Latent Space - Inside the Model Factory - Eiso Kant, Poolside AI]]
- [[Automated AI Research]]
- [[Recursive Self-Improvement]]
- [[Test-Time Scaling]]
- [[Reward Design for RL]]
- [[LLM Reasoning]]
- [[Multi-Agent Coordination]]
- [[Anthropic]]
- [[Ethan Mollick]]
- [[Google DeepMind]]
- [[Nikolas Göbel - Informal Verification]]
- [[David R. MacIver - Some Thoughts on AI and Mathematics]]
- [[Charlie Wood - AI Comes for Quantum Field Theory]]
- [[Zvi Mowshowitz - AI Makes Breakthroughs in Cryptography]]
- [[Vitalik Buterin - What AI Math Is Like]]
- [[Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding]]
- [[AI-Discovered Cryptographic Attacks]]
- [[OpenAI]]
- [[METR]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Epoch AI]]
- [[Meta AI Research - Code Proof For Everybody]]
- [[Meta]]
- [[Symbolic Software - Making Sense of Anthropic's Crypto Dump]]
- [[David Jordan - Tools for Building a Golden Library for All of Mathematics]]
- [[Andrew V. Sutherland - Verification Files for Lean Proofs of Langlands Reciprocity for GLn]]
- [[Annelies Gamble - What AI Needs Next]]
