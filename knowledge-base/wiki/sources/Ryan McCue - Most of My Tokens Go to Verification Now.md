---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-ryan-mccue-tokens-verification
source_title: "Most of my tokens go to verification now"
source_author: "Ryan McCue"
source_url: "https://ryanmccue.ca/writing/most-of-my-tokens-go-to-verification/"
tags:
  - source/summary
  - coding-agents
  - verification
  - code-review
  - testing
source_ids:
  - src-2026-12-08-ryan-mccue-tokens-verification
status: active
---

# Most of My Tokens Go to Verification Now

## Summary

Ryan McCue heard Lauren Tan say in a talk that "about 70% of her tokens go to verification", and audited
his own coding-agent logs for the week before and the week after a weekend spent adding verification
skills. He found he was already spending about three quarters of his tokens on verification, and writing
the first pass of code was under 10%. The overhaul mainly moved verification earlier (plan councils,
formal proofs) and cut post-review rework nearly in half. His biggest change was a rule for autonomous
shipping: "nobody is going to read the diff, so kept proof has to stand in for it", enforced by an
evidence block on every pull request and an independent proof check from a different AI provider. This
is a single developer's self-audit with his own classification rules, not a controlled study.

## Key claims

### Where the tokens went

He audited two weeks of T3 Code session logs on two machines, "~24.3 billion coding tokens across 13
days", classifying every turn with the same rules in both weeks:

| Bucket (all coding work) | Week before | Week after |
| --- | --- | --- |
| Direct verification | 59% | 69% |
| Rework and verification-loop overhead | 15% | 8% |
| First-pass code writing | 9% | 8% |
| Planning, research, and coordination | 17% | 15% |

- Direct verification plus rework and loop turns was "~75% of all coding tokens the week before and ~77%
  the week after"; on feature-shipping work only, "~89% to 90%".
- First-pass code was "~8% to 9% overall (~6% in the second week if you leave out a big batch of
  throwaway trial builds from a prompt experiment)".
- The overhaul's effect was where verification went: plan-review councils from 2% to 7%, formal proofs
  from 0% to ~7% (TLA+, Lean 4, and property-based checks), live QA from 5% to 7%, and a new
  independent proof check at ~2.5%. "Spending more upfront meant agents spent way less time churning on
  review fixes and failed CI runs later."

### Matching the check to the diff

Every heavy check runs in a disposable cloud sandbox ("Boat"), borrowing heavily from Lauren Tan's
`pstack` skills:

- **Performance and query changes**: back-to-back base-versus-head benchmarks in the same sandbox,
  checking CPU steal and running `EXPLAIN ANALYZE` as the real database role.
- **Parsers, state transforms, and domain math**: property-based tests (`proptest`, `fast-check`) and
  malformed-input fuzzing.
- **Interactive UI**: short Playwright invariant sweeps that click, reload, and navigate randomly.
- **Repo-local verify skills and guardrails**: feature maps and reusable driver scripts so agents stop
  rediscovering how to boot the app, and "encoding repeat mistakes into types, lints, or tests instead
  of piling on more prose rules."
- **A tighter council bar**: a target of 8/10 per seat, with a written reason for any skipped finding on
  a seat below 8.

None is exotic; the difference is that encoded in skills, with sandboxes, "they actually happen on every
change instead of getting skipped".

### Reviewing proof instead of diffs

Before, a pull request's proof "was mostly the agent's own word", such as "QA passed, 10 flows", and the
same agent wrote the code, the test plan, and the grade. Now his `full-send` and `full-stop` skills
require before-and-after evidence for every behaviour change (the bug or new test failing on base and
passing on head) and an evidence block at the top of the pull request listing each claim, who checked
it, what is "Not proven", what tests were removed or loosened, which stand-ins were on the proven path,
and how to undo. His example reads "Proof check: GPT 6.2 Astra, 5 of 5 claims proven."

The proof checker is a fresh agent from a different provider that gets the request, the diff, and the
evidence folder, "but never the builder's PR description or summary". It writes down what must be true
from the request alone, re-runs "up to three core claims itself in the live sandbox", scans for
weakened tests or "mocks pretending to be real", and rules on any skipped QA. He added the QA-skip rule
after an agent skipped QA on a broker-handoff fix as too hard to reproduce "and nothing downstream
pushed back"; now "hard to set up" is not a valid skip.

### What the proof checks caught

In the first four days: 148 proof checks (88 first-pass, 60 re-checks), about 2.5% of tokens. Results:
78 `PROVEN`, 66 `GAPS` or `FAIL`, and 4 incomplete. Examples:

- A QA pass "marked all green by hand even though its scripted probes had actually timed out."
- A performance change claimed as passing, re-measured at p95 latency of "1.61x baseline against a 1.5x
  limit."
- A very large valid retry-delay header that overflowed and triggered an early retry.
- A WebSocket reconnect fix proven only with a fake unit socket, and a reload guard proven with a
  synthetic `beforeunload` event that "left three requested user flows untested."
- A "three-transaction deadlock cycle still left open after a lock-order fix", and a rebuild test that
  stopped before the retried turn ran.

For `full-send` runs the agent merges once the gate passes, watches the deploy, checks the changed flow
live, and reverts if it broke.

### Why more verification is faster, and the catch

If you still read every line, "your throughput caps out at how fast you can read diffs." Reviewing proof
(what changed for the user, what failed before and passed after, what an independent model re-ran, what
is not proven) moves the human to a cheaper check. "There is a real catch though... This only works once
you've got the codebase dialed in": clean sandboxes, "fast and honest test suites", and guardrails.
Otherwise extra verification "just burns compute and gives you false confidence."

## Why it matters

This gives [[Agentic Testing]] a rare token-level measurement of where verification spend goes, and a
concrete version of the independent evaluator: different provider, no access to the builder's narrative,
live re-runs, and a rule against stand-ins for the changed part. For [[AI Code Review]] it is a worked
example of human review moving from the diff to an evidence artifact, the same shift
[[Nikolas Göbel - Informal Verification]] argues for as "a reviewable argument". The catch list is
evidence that self-reported agent QA is unreliable in exactly the ways the vault's oracle discussion
predicts: hand-marked results, fake stand-ins, and stopping before the case that matters.

## Tensions / open questions

- **"Nearly half of first-pass" does not follow from the numbers given.** The text says nearly half of
  first-pass proof checks caught a real problem, but the 66 `GAPS`/`FAIL` results are out of all 148
  runs (about 45%), including 60 re-checks; no first-pass breakdown is given.
- **Time bases differ.** Proof checks are said to take "~2.5% of the week's tokens" but were measured
  over four days; the shipping-only figures (75%/14%/11% in the article's chart) and the overall figures
  use different subsets.
- **Self-classified buckets.** One author's rules decide what counts as verification; the 70% reference
  line is borrowed from another person's talk.
- **Provider diversity versus same-model review.** His checker is deliberately a different provider;
  [[Michal Przadka - I Am a Factory Worker Now]] uses reviewers on the coder's own model. Neither
  measures the difference.
- **Precondition.** The method assumes a "dialed in" codebase; how much setup that takes, and whether it
  pays off on messier repositories, is not shown.

## Affected pages

- [[Agentic Testing]]
- [[AI Code Review]]
- [[Lauren Tan]]

## Raw capture

- [[knowledge-base/raw/sources/Most of my tokens go to verification now]]

## Citations

- Canonical URL: <https://ryanmccue.ca/writing/most-of-my-tokens-go-to-verification/> (the captured link
  carried a `utm_source=tldrnewsletter` parameter, removed here).
- Published December 8, 2026; captured December 10, 2026. The capture's `author` field is empty; the
  author is taken from the site domain (ryanmccue.ca).
- Lauren Tan's talk is linked as YouTube `O_zcc6Xl12g`; her `pstack` skills as
  `github.com/cursor/plugins/tree/main/pstack`. Neither was opened during ingest.
- Chart text in the capture (the "Shipping work only" split and the pipeline diagram) was used only where
  it matches the prose; the prose and table are preferred.

## Related pages

- [[Agentic Testing]]
- [[AI Code Review]]
- [[Lauren Tan]]
- [[LLM-as-a-Judge]]
- [[Agent Skill]]
- [[Agent Workflow Maturity]]
- [[Loop Engineering]]
- [[Nikolas Göbel - Informal Verification]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Michal Przadka - I Am a Factory Worker Now]]
- [[Kieran Gill - The State of Agentic Engineering]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
