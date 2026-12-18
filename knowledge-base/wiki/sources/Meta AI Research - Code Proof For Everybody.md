---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-meta-ai-research-code-proof
source_title: "Code Proof For Everybody"
source_author: "Meta AI Research"
source_url: "https://research.meta.ai/blog/code-proof-for-everybody"
tags:
  - source/summary
  - formal-verification
  - code-verification
  - software-reliability
  - lean
source_ids:
  - src-2026-12-14-meta-ai-research-code-proof
status: active
---

# Code Proof For Everybody

## Summary

A team at Meta Superintelligence Labs, including Peter O'Hearn and Mark Harman, introduces
**Leanified Hoare Logic (LHL)** and a set of open-source tools for having an LLM write proofs about
code that the Lean proof checker then verifies. The post opens with a proof about a patched Apache
path-traversal bug, explains LHL, and describes three methods used on real code at [[Meta]]: **Cert**,
which uses a certified semantics of C; **Flight**, which generates a semantics for one program; and
**Breeze**, which translates a program into LHL itself. An appendix compares two proof methods and
argues that a proof is only as good as the model of the program it is about. This is a first-party
research post. It also promotes Meta's Muse Code harness and Muse Wonder model, and the internal
results are reported without released data.

## Key claims

### A proof about a real patch

- In 2021 a path traversal bug in Apache HTTP Server (CVE-2021-41773) let requests escape the mapped
  directory. The 2.4.50 fix was "incomplete" (CVE-2021-42013), and 2.4.51 patched it again. The
  post asks how anyone knows the second patch "does more than block the examples we already know
  about?"
- Using Muse Code with the Muse Wonder Full model, the team built a proof about the 2.4.51 C code
  and checked it in Lean. It shows that a matching request yields the alias directory followed by a
  suffix with no `.` or `..` segments. The authors limit the claim themselves: it is "a guarantee
  about the path string Apache builds, not about how the filesystem resolves it (for example, by
  following symbolic links)."
- The proof shows that one security property holds "for every input in scope, not that the code does
  everything it was intended to do." Ruling out one kind of bad behaviour can be easier than
  specifying the code's full intent. The key step is a loop invariant: the normalized path written
  so far behaves like a stack of directory names.

### LHL: Hoare triples written directly in Lean

- A Hoare triple `{precondition} code {postcondition}` means: "For all terminating executions of the
  code, if the precondition is true of the start state then the postcondition is true of the end
  state and there are no runtime errors along the way." The guarantee covers terminating runs only.
- LHL is a small language "essentially as in Hoare's original paper" (while loops, assignment and
  arrays), represented as data in Lean and given a meaning by an interpreter also written in Lean.
  This is a standard technique called a deep embedding, and the authors say LHL "is not a fancy new
  theory". Muse Code with Muse Wonder proved an implementation of `quicksort()` correct for all
  inputs.

### Three ways to apply it to real code

- **Cert** uses the CompCert semantics of C, which experts developed and reviewed independently. The
  ProofCert verifier handles sequential C only, and "support for concurrency is under development".
  It has verified the Apache patch, "numerous other CVE patches", Karatsuba multiplication,
  Dijkstra's shortest path and Heapsort. For fastLZ, it showed that compressor and decompressor match
  reference specs without undefined behaviour.
- **Flight** has an LLM generate a semantics for one particular program and checks it against compiler
  conformance tests. It was used on **Project Z**, an internal C++ service: a slice of **~62k LOC** of
  C++ became **~252k LOC** of Lean. It found "numerous bugs — some high severity". It proved that
  "every range is copied to a new owner before it is deleted", and getting there required fixing
  critical bugs in the range logic. The team took two lessons from this: explicit modularization makes
  proofs much more automatic, and human review of verification assumptions is still time-consuming.
  Mutation testing (the released **muta-assist** tool) and function-by-function refinement proofs
  against ARM64 machine-code semantics (a subset of sail-arm, LNSym, and standalone models) add
  confidence. They "complement" rigorous, human-reviewed semantics rather than replace it. Flight
  "covers 14 programming languages at the moment."
- **Breeze** "vibes" a program and candidate specs directly into LHL, as if LHL were a compiler's
  intermediate language. It was used on **Project J**, which a coding agent was producing by
  hillclimbing against tests, a loop too fast to run Flight every round. Breeze found "hundreds of
  bugs in the first iteration". Fixes were reviewed by humans, "We frequently found that the fixes
  introduced further bugs", and once Breeze stopped finding bugs the team upgraded to Flight. The
  release includes cases where Breeze succeeds but Flight still finds a bug, "highlighting the coarse
  nature of purely vibed formalizations".

### Proof methods and the semantic gap

- On Quicksort, a direct "semantic" proof took **1.38M tokens** and a VCGen proof **1.08M tokens**, "a
  modest win for VCGen". The tech report extends the comparison. The authors were surprised by how
  well pure semantic reasoning worked, which they attribute to recent LLMs. They therefore start
  from semantic reasoning and add stronger proof methods with humans and LLMs working together.
- "A proof is airtight, but only within its own world": it relates an idealized program to an
  idealized intent. Proof changes "not whether but *where* testing must look", toward the models and
  specifications. That is "a huge reduction in attack surface, though not its elimination."
- Released artifacts: the LHL repo with a tech report (arXiv 2612.19763), the ProofCert verifier for C,
  and an agent skill, **code-proof**, which packages ProofCert, the Flight and Breeze modes,
  muta-assist, and sample proofs.

## Why it matters

The vault's material on verification has mostly been about tests, reviewers and judges, which sample
inputs. This post describes machine-checked proof as a practical tool for agents, with a sliding
scale of rigor: a certified language semantics, a semantics generated and tested for one program, or
a quick translation into a toy language. It moves the review question for [[AI Code Review]] and
[[Agentic Testing]] from "is this diff right?" to "is the model of the program and the property
right?" The Project J result, where agent fixes kept adding bugs, is a direct observation of what
happens when a hillclimbing coding agent is checked by something stronger than its own tests. The
"semantic gap" mirrors the statement gap discussed in [[AI for Mathematical Discovery]]: Lean can
certify a proof without certifying that the formal statement means what people think.

## Tensions / open questions

- **First-party and promotional.** Results are Meta's own and partly internal. Project Z and Project J
  are pseudonyms, bug counts are qualitative ("numerous", "hundreds"), and the post ends with "Try
  Muse Code".
- **Vibed semantics is a placeholder.** Flight and Breeze prove properties "with respect to the
  inferred semantics". The authors say the time-consuming human review of assumptions remains, and
  their own examples show Breeze passing where Flight finds a bug.
- **Scope limits stated by the authors.** The triple covers terminating executions only, ProofCert is
  sequential C only, and the Apache proof does not cover symbolic links.
- The token comparison is a single program. The broader comparison is in the tech report, which the
  vault has not read.
- Who reviews the specifications? Breeze "vibes candidate specs at the same time", so a weak spec can
  be proved as easily as a strong one.

## Affected pages

- [[Agentic Testing]]
- [[AI Code Review]]
- [[AI for Mathematical Discovery]]
- [[Meta]]

## Raw capture

- [[knowledge-base/raw/sources/Code Proof For Everybody]]

## Citations

- Canonical URL: <https://research.meta.ai/blog/code-proof-for-everybody> (the captured link carried a
  `utm_source` tracking parameter, removed here).
- Meta AI Research blog, published 2026-12-14; captured 2026-12-16. The capture's author field is
  "Meta AI Research"; the contributor list names a Meta Superintelligence Labs team including Peter
  O'Hearn, Sacha-Élie Ayoun, Mark Harman, and others.

## Related pages

- [[Meta]]
- [[Agentic Testing]]
- [[AI Code Review]]
- [[AI for Mathematical Discovery]]
- [[Agent Skill]]
- [[Nikolas Göbel - Informal Verification]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
