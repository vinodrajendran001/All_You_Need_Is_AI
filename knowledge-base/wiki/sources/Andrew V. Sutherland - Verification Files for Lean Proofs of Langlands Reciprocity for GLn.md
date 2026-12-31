---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-31-sutherland-lean-langlands-gln-verification
source_title: "Verification files for Lean proofs of Langlands reciprocity for GLn and related results"
source_author: "Andrew V. Sutherland"
source_url: "https://math.mit.edu/~drew/gln/"
tags:
  - source/summary
  - mathematics
  - formal-verification
  - lean
source_ids:
  - src-2026-12-31-sutherland-lean-langlands-gln-verification
status: active
---

# Andrew V. Sutherland - Verification Files for Lean Proofs of Langlands Reciprocity for GLn

## Summary

This is a technical verification record by Andrew V. Sutherland at the Massachusetts Institute of
Technology: a web page of files, logs and results rather than an essay. It documents an independent
check of a very large Lean library against "the author's comparator challenge". The library is the
repository constantterm/gln at commit `2e2c0bfdd88e` "(129,496 Lean files, 18,164,373 lines; Lean
v4.34.1, Mathlib at its tag v4.34.1)". The page does not name the library's author or say how the
library was produced. Its acknowledgment says: "The checks were run with Claude Code."

The bold status line reads: "Status: 6 of 8 checks passed (comparator with a changed
memory-allocator setting for Lean's kernel, see below); 2 gave no verdict (the export is too large
for con-ron). Nothing was rejected."

The page is explicit about what the checks do not establish: "The statements checked are those of
the author's challenge file. Whether they say what their names suggest is a separate question, which
these checks do not answer: the challenge defines everything its statements use on top of Mathlib,
in 37,779 lines." The record therefore separates three questions:

1. Are the proofs valid Lean? Kernels answer this.
2. Do they prove exactly the challenge's statements? Comparator and the `--compare` checks answer
   this.
3. Do those statements mean what their names suggest? Nothing here answers this.

## Key claims

### What was checked

- **The challenge.** The author's `comparator.json` names 3,858 theorems: "the 29 theorems of the
  namespace `Results`" plus "3,829 auxiliary ones" ("3,337 of them are proofs that Lean generates
  inside definitions").
  - Each is stated with `sorry` in place of its proof.
  - The solution module must prove each with exactly the same statement.
  - Only the axioms `propext`, `Classical.choice` and `Quot.sound` are permitted.
  - The challenge file imports only Mathlib.
- **The 29 `Results` theorems.** Most are conjunctions of clauses, and "The clauses are propositions
  defined in the challenge file". Examples:
  - `Results.section_conjecture_theorem` is "a conjunction of 62 clauses";
  - `Results.riemann_hypothesis_standard_and_pairs` has 14 clauses;
  - `Results.grandRiemann` is the conjunction of the two Riemann-hypothesis theorems.
- **What the names suggest.** *Vault reading:* several names point to famous results and
  conjectures. The page explicitly declines to say whether the statements match them.

### How it was checked

- **Two isolated machines.** The check follows an earlier published procedure, "Verifying a Lean
  proof on two isolated machines".
  - A build machine built and exported the library with its network cut.
  - A fresh check machine "never receives the library's sources".
  - The build machine was terminated at 28 Dec 18:58 UTC. The check machine, in another zone, was
    created at 18:59 UTC.
  - The check machine is an AWS instance with "1.5 TB of memory". Its network was cut from outside
    and its passwordless sudo removed before the checks.
- **The export.** It holds every declaration the challenge theorems depend on, Mathlib and Lean's
  library included: 2,314,919 declarations, "12.2 GB compressed; 99.7 GB uncompressed". "With it
  anyone can check the proofs without building the library."
- **Why an export can be trusted.** "An export is untrusted data: nothing about how it was made
  matters, because a kernel rechecks every declaration in it from scratch, and comparator checks that
  each theorem has exactly the statement of the challenge, built independently from the challenge
  file, and uses no other axioms."
- **The eight checks.**
  - The challenge export.
  - Comparator (Lean v4.36.0). It checks that "every constant the challenge's statements use is
    identical in the solution, each theorem has exactly the challenge's statement and uses only the
    permitted axioms, and Lean's kernel accepts the solution".
  - `con-leche --compare` and `con-ron --compare`.
  - "four more kernels, each rechecking every declaration": Lean paranoid, nanoda, con-leche and
    con-ron.
- **Why newer tools.** The comparator available with Lean v4.34.1 loads the library's `.olean`
  files, "which would run the library's code on the machine that judges it". The record uses Lean
  v4.36 tools on the exports instead.

### Results, with the caveats the record discloses

- **Comparator.** Its first run started at 28 Dec 19:22 UTC, with "its kernel steady at about 110
  GB". It was still going "when the check machine was removed 42 h 02 min later", so it gave no
  verdict.
  - With `MIMALLOC_GENERIC_COLLECT=1000000`, Lean's kernel is "several times faster on a large
    export (in an earlier run of ours on a 62 GB export: 9 hours in place of 48)".
  - Comparator clears its sandbox's environment. A second run, started at 29 Dec 18:31 UTC, used "a
    four-line wrapper in the place of `bwrap`" to pass that one variable in; "comparator, its config,
    the two exports and Lean's kernel were the same".
  - It ended at 30 Dec 13:01 UTC, "after 18 h 30 min", with `Lean default kernel accepts the
    solution` and `Your solution is okay!`.
  - An earlier attempt, with exit code 143, "is not a verdict".
- **con-ron.** It stopped "after about seven minutes" with `declined: arena: expr constructor at
  capacity`. The export, "with 99.7 GB and 1,714,615,667 lines", exceeds its capacity. That is "a
  size limit of the checker and not a verdict on the proofs".
  - Probes on prefixes of the export showed "con-ron has accepted the first 72% of the declarations,
    but has not checked the rest".
  - Splitting the export into smaller exports "has not been done".
- **Older checkers.** The con-leche and con-ron bundled with Lean v4.36.0 stopped with `declined:
  in-process model of Hironaka.PrincCert: reflexive member`; "this is not a rejection". The table
  reports the v4.37.0-rc2 versions.
- **Two changes to build the library.** These were made after a first build pass "failed on six
  modules".
  - "Five lines of the sources as we first received them are not in the repository". They were
    commands that needed doc comments, and "None of them adds or changes a declaration."
  - The build ran without `LEAN_ABORT_ON_PANIC`. Four `GaussianModel` modules printed 942 PANIC
    messages from Lean's own simproc dispatcher. "A panic in a tactic cannot make a wrong proof
    pass", and the export itself was made with `LEAN_ABORT_ON_PANIC=1`.
- **Build machine restart.** A restart gave the build machine passwordless sudo again. It was used
  once and then removed. "Its network stayed cut throughout".
- **Resources.** "con-leche and nanoda needed 70 to 90 GB of memory for it, and Lean's kernel uses
  105 to 135 GB".
- **Limits of a kernel.** "A kernel checks that the export is a valid Lean environment; it does not
  say what the theorems state."
- **Funding.** "This work was supported in part by the Renaissance Philanthropy AI for Math Fund and
  the DARPA expMath program."

## Why it matters

The record shows what independent checking of an 18-million-line Lean library involves in practice.
The checker never runs the library's code, works from a hashed export on a separate machine, and
uses several independent kernels. Every judgment call is disclosed, with logs and hashes so that
outsiders can repeat the checks:

- two source changes needed to build the library;
- an allocator setting that comparator needed to finish;
- a checker that hit a size limit.

It also marks the limit of such checking. The result certifies that the proofs establish the
challenge file's statements, but not that 37,779 lines of challenge definitions match the
mathematics the theorem names suggest. That is the definitions problem
[[David Jordan - Tools for Building a Golden Library for All of Mathematics]] puts at the centre of
AI formalization. It is also the critique's core point in
[[Symbolic Software - Making Sense of Anthropic's Crypto Dump]]: "A formal proof only guarantees
that a conclusion follows from its definitions and assumptions."

Jordan's footnote says a proof "can be run through several" independent kernels. This record does
that and shows the practical costs: memory above 100 GB, a 42-hour run without a verdict, and a
checker that could not hold the export.

## Tensions / open questions

- **The library's origin.** Who wrote the library, and how, is not stated. The checks were run with
  Claude Code, so the checking pipeline was itself operated by an AI agent. Auditability rests on the
  published scripts, logs and hashes.
- **What "6 of 8" includes.** Comparator passed only with the changed allocator setting; the default
  run gave no verdict. con-ron checked 72% of the declarations and made no comparison with the
  challenge.
- **The statements are not checked.** Statement fidelity is explicitly out of scope. No source in the
  vault says whether the 29 `Results` statements match the published theorems or conjectures their
  names suggest.
- **Dates.** The page has no publication date and asks to be cited with the date 29 December 2026.
  It reports a comparator result at 30 Dec 13:01 UTC, so it was updated after that date.
- **Lost table headers.** The results table lost its header row in the capture, so per-check
  completion times cannot be matched to checks reliably. This summary relies on the prose.
- **Names that should not be merged.**
  - `Hironaka.PrincCert` is a declaration in this library. Nothing in the record connects it to the
    Lean proof of Hironaka's resolution of singularities that Jordan's audit lists.
  - "Comparator" here is `lake comparator`.
    [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] describes
    "Comparator, a checker from the Lean FRO"; they are likely related, but the capture does not say
    so.

## Affected pages

- [[AI for Mathematical Discovery]]
- [[Agentic Testing]]

## Raw capture

- [[knowledge-base/raw/sources/Verification files for Lean proofs of Langlands reciprocity for GLn and related results]]

## Citations

- Source URL: <https://math.mit.edu/~drew/gln/>
- Attribution: Andrew V. Sutherland, Massachusetts Institute of Technology. The name comes from the
  capture's author field, the byline and the page's own citation line.
- Date: the capture has no published date. The ID uses the capture's `created` date (2026-12-31),
  per the batch rule. The page asks to be cited as "29 December 2026" but reports a result from 30
  December. A `utm_source` tracking parameter was removed from the URL.

## Related pages

- [[AI for Mathematical Discovery]]
- [[Agentic Testing]]
- [[David Jordan - Tools for Building a Golden Library for All of Mathematics]]
- [[Symbolic Software - Making Sense of Anthropic's Crypto Dump]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Meta AI Research - Code Proof For Everybody]]
- [[Nikolas Göbel - Informal Verification]]
