---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-24-matsakis-rust-runtime-safety
source_title: "Rust in 2027: Runtime safety as the new normal"
source_author: "Niko Matsakis"
source_url: "https://smallcultfollowing.com/babysteps/blog/2026/12/24/runtime-safety/"
tags:
  - source/summary
  - rust
  - formal-verification
  - coding-agents
  - opinion
source_ids:
  - src-2026-12-24-matsakis-rust-runtime-safety
status: active
---

# Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal

## Summary

A **proposal and vision essay** from the "baby steps" blog, attributed to Niko Matsakis from evidence
in the capture (see Citations). The author writes about Rust's design decisions in the first person
plural. The essay argues that Rust should make **proven runtime safety** "the new normal". "Proven"
means proving that all unsafe code is sound. "Runtime safety" means also proving that *safe* code
"avoids errors like integer overflows, out-of-bounds indices, and failed assertions that can make it
panic". The author coined the term ("I made it up. But I like it!"). The case for doing it now rests on
agents: they make proofs cheaper to produce and make the remaining gaps more dangerous. The essay walks
through a Verus example, surveys other Rust verifiers, weighs two ways to ship verification with Rust,
and lists language work it would need. It reports no measurements, adoption figures or benchmarks.

## Key claims

### Two loopholes in memory safety

Rust's compiler "**assumes** that unsafe code is **sound**". Checking that falls to human reviewers,
and "humans have a poor track record with such audits". AI review skills such as Google's
`unsafe_rust_review` "can really help, but I'd like to be able to check that argument with a theorem
prover". The second loophole is panics: a program "can *panic* and still be perfectly memory safe". The
example is "the Cloudflare outage where a worker called `Result::unwrap` on an error". Proving that
call panic-free would mean showing the worker "could only get an `Ok` there".

### Why the old compromise no longer holds

"Panics in Rust were always a pragmatic compromise." Static prevention of overflows "requires complex
machinery", and Rust's designers held back because "the borrow checker was already complex enough".
The essay's core claim is that "the tradeoffs are different now. It's both *easier* to achieve runtime
safety, since agents are doing the heavy lifting, and *more important*, since agents will happily p0wn
your server if you don't plug those gaps."

### The goal and its requirements

"As a starting goal, we want to have every widely used Rust library proven to be runtime safe." That
starts with the standard library and extends "to things like Tokio and regex", as properties "checked
in CI so that they remain valid for every PR". The tooling "has to be easy and effective. Agents seem
able to work with common tools, so that helps." It "must work on stable so that libraries can integrate
it into their CI". Signatures need richer annotations such as contracts, but "Consumers that aren't
trying to use verification should be able to ignore these contracts."

### A worked Verus example

Verus needs a pinned toolchain, but only in the CI job that verifies. It checks one function at a time,
and "Modular checking is an absolute must for scalability". That means signatures must carry more
information. In the toy example, `degrees_until_boiling` computes `100 - reading` from
`read_temperature`; if that returns 101, the subtraction underflows. With `requires` and `ensures`
contracts Verus proves the code safe. "Try deleting the `ensures` line" and Verus reports
"error: possible arithmetic underflow/overflow" ("1 verified, 1 errors"). The same bound can live in a
type invariant, so `Temperature::new(101)` returns `None` even for ordinary Rust callers. Proposed
pattern types would express it in "an imaginary Rust signature". A specification predicate costs
nothing at runtime: "there's no extra call to `valid_temperature` at runtime".

### Contracts for the standard library

Verus's `vstd` library gives contracts for parts of `std`. For `slice::split_at` it checks the caller's
`mid <= slice.len()` and "then trusts the standard library implementation". The author wants such
contracts to live in Rust itself, building on the verify-rust-std project, so that promises in doc
comments "go from random English text into actual, formalized constructs".

### Proofs could pay for themselves

"if you know the user is building with Verus at each step, you could remove bounds checks, eliminate
overflow checks, remove assertions, and so forth. This is a small win, but it's also the kind of small
win that can unlock other *big wins*." The next sentence begins "Each, removing overflow checks may
enable vectorization" (sic; the first word is probably a typo for e.g.). No measurement is offered.

### Pick a winner, or bring your own prover

The essay names Anneal, Creusot, Aeneas, Prusti and Kani. It also names Anthropic's Rattle, a
"Rust-like, dependently-typed language", where "you can't just grab libraries off of crates.io". One
path is to "bundle Verus or Anneal together with rustc", which "makes me nervous". The other makes
rustc an extensible platform, but "the specifics of how contracts work differ from tool to tool". "I
honestly don't know which one is better." The author expects "a lot of innovation in the space of
formal methods over the next few years as people explore what agents are capable of."

### Next steps

Work the author calls "obviously good" includes pattern types and a richer effect system that
generalises the const-generics machinery. It also includes better ways for tools to query compiler
state, since Clippy currently touches internals that "change regularly". "Oli, Yara-blue and I" laid
out a plan for this based on reflection work.

## Why it matters

For [[AI Code Review]] the proposal scales the "Review the proof, not the diff" idea to a whole
ecosystem. Humans and agents review contracts, a prover checks the code against them, and CI keeps the
proofs valid "for every PR". For [[Software Performance Engineering]] it is a rare argument that a
correctness proof can pay for itself at runtime by deleting checks, though the essay measures nothing.
It also adds a first-person voice from Rust's design work to the vault's verification thread, next to
[[Daniel Kang - Formally Verified ZDR AI Inference]] (also Verus) and
[[Meta AI Research - Code Proof For Everybody]].

## Tensions / open questions

- A proof shows that code meets its contract, not that the contract is right. The essay does not
  discuss wrong `ensures` clauses, the oracle problem raised on [[Agentic Testing]].
- `vstd` "trusts the standard library implementation", so the chain of trust has a gap until contracts
  are checked inside Rust itself.
- The optimisation payoff is conditional ("if you know the user is building with Verus at each step")
  and unmeasured.
- "Agents seem able to work with common tools" is the only evidence that agents can write such proofs
  at library scale.
- "Pick a winner" versus "bring your own prover" is left open.

## Affected pages

- [[AI Code Review]]
- [[Software Performance Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/Rust in 2027 Runtime safety as the new normal]]

## Citations

- Source URL: <https://smallcultfollowing.com/babysteps/blog/2026/12/24/runtime-safety/>.
- Author: the capture has no author field. Attribution to Niko Matsakis rests on evidence in the
  capture: the smallcultfollowing.com "babysteps" blog, an image hosted on `hedgedoc.nikomatsakis.com`,
  a link to the author's earlier "Rust in 2027" post on the same blog, and first-person accounts of Rust
  design work ("Oli, Yara-blue and I"). A read-only fetch of the canonical page recovered the blog name
  "baby steps", Niko Matsakis's social links and the date "24 December 2026". No web-only content is
  used as evidence.
- Date: ID date 2026-12-24 from the URL (`2026/12/24`). Captured 2026-12-25.
- Not read: the earlier "Rust in 2027" post, the Cloudflare outage report, the Verus guide, the Rust
  project goal pages and the linked tool repositories.

## Related pages

- [[AI Code Review]]
- [[Software Performance Engineering]]
- [[Agentic Testing]]
- [[Daniel Kang - Formally Verified ZDR AI Inference]]
- [[Meta AI Research - Code Proof For Everybody]]
- [[Nikolas Göbel - Informal Verification]]
- [[Ayo Adedeji - Agents That Prove, Not Guess]]
- [[Sergey Tselovalnikov - Software Innovation from Removing Layers]]
- [[Cloudflare]]
- [[Anthropic]]
- [[Philip Zeyliger - Let Your Browser Tests Heal Themselves]]
- [[David Jordan - Tools for Building a Golden Library for All of Mathematics]]
