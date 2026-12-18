---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-epoch-inference-scaling-research-math
source_title: "Testing the limits of inference scaling for research mathematics"
source_author: "Tom Adamczewski (Epoch AI)"
source_url: "https://epoch.ai/publications/inference-scaling-research-mathematics"
tags:
  - source/summary
  - test-time-scaling
  - mathematics
  - multi-agent
  - benchmarks
source_ids:
  - src-2026-12-16-epoch-inference-scaling-research-math
status: active
---

# Epoch AI: Testing the Limits of Inference Scaling for Research Mathematics

## Summary

[[Epoch AI]] reports what it calls "the largest inference-scaling experiment with disclosed
budgets". It spent "about $4.5 million at API prices" on FrontierMath Erdős, a benchmark of 68 Erdős
problems that were open in August 2026. Thomas Bloom chose them from the 652 open problems on
erdosproblems.com as ones whose human solution "would merit a paper in a top journal". The benchmark's
default budget is $300 per problem. Epoch gave GPT-6 Astra and GPT-6.2 Astra **32 times** that and
spent it three ways at equal cost per problem: 32 independent attempts (best-of-32), one long
trajectory, or a 32-agent swarm. Proofs are checked in Lean. Along the way the models solved **six
problems with no previous published solution**: #66, #101, #104, #595, `Erdos713.parts.i` and #773.

There are four headline results. Returns to long trajectories and swarms did not plateau within the
budget range (independent attempts did). For GPT-6.2 Astra a swarm was at least as
effective as the other two methods, with no measurable parallelization penalty. One $300 attempt by
the newer model beat the older model at $9,600 per problem. And the cost of solving the same problem
varied 2–10× between attempts.

## Key claims

### Setup

- **Budget.** $9,600 per problem for GPT-6 Astra (released September 3, 2026). GPT-6.2 Astra was
  released November 17, 2026 and cost less at release prices because prerelease runs were repriced.
- **Long trajectories.** The median trajectory "ran for 21 days and produced about 80 million tokens
  of output, the length of about 600 novels". For GPT-6 Astra, 50 million of those were reasoning
  tokens, and about 3 billion tokens in total were used, mostly cached input.
- **Leaderless swarm.** 32 identical agents with $300 each, communicating "through a shared virtual
  filesystem they can use as a message board". They lacked programmatic access to the board, which
  Epoch expects "reduced swarm performance somewhat".
- **Verification.** Every proof is checked in Lean with Comparator, a checker from the Lean FRO that
  is "robust to a submission that actively tries to cheat". Experts vetted the formal statements, and
  "AI did not find any exploitable misformalizations".

### 1. Returns to inference compute did not plateau

The share solved rises roughly linearly in log budget. "For both models and both methods, the last
tenfold increase in budget solved at least as many problems as the one before it." Independent
attempts are the exception. They match long trajectories "up to about $1,500 per problem for GPT-6.2
Astra and $2,500 for GPT-6 Astra" and then plateau. Epoch reads this as evidence that "only the
hardest problems benefit from conditioning on previous work".

A "naive extrapolation" for GPT-6.2 Astra puts solving half the problems at a budget of "about
$1–$30 million per benchmark problem", or about $0.7–$17 million in actual spending, since solved
problems stop early. Solving all of them would take "tens of billions of dollars per problem".

### 2. Swarms showed no parallelization penalty

Toby Ord models swarm returns with a "stepping on toes" exponent. (The Greek symbol is stripped
throughout the capture; the vault writes λ.) With λ = 1 there is no penalty. From OpenAI's GPT-5.6 Sol
swarm results, Ord estimates values between 0.48 and 0.68.

- **GPT-6.2 Astra.** The swarm solved **25%** and the long trajectory **21%**, and "every problem
  solved by the long trajectory was also solved by the swarm".
- **GPT-6 Astra.** The swarm solved 7% and the long trajectory 9%, "differing on a single problem".
- **Statistics.** Exact McNemar tests do not separate the two (p = 0.25 and p = 1). If λ were 0.5,
  the swarm should match a long trajectory at $1,076 of spend. At that point the long trajectory had
  solved 12% against the swarm's 25% (p = 0.004), so GPT-6.2's results "reject at the 5% level"
  values as low as Ord's.

Organization had "no clear effect". A *leader swarm*, where leadership is set by the prompt alone,
was run only on 16 easier problems. Both it and the leaderless swarm "solved all 16, at similar
costs". A *tree swarm* had a strictly enforced hierarchy: a root, 5 managers and 26 members, with no
shared board. Compared up to $4,280 per problem, it was "essentially the same" as leaderless. The
leaderless swarm solved all 11 of the tree's problems "and 3 more" (p = 0.25).

### 3. Waiting 75 days beat 32-fold scaling

"A single $300 attempt by GPT-6.2 Astra solved 12% of problems, more than GPT-6 Astra solved with
$9,600 per problem by any method (at most 9%, with a long trajectory)." In absolute terms, scaling
helped the stronger model more: from 9% to 25% (+16 points) against 3% to 9% (+6 points). Here
GPT-6.2's 9% baseline is one of its roughly $200 independent attempts. In relative terms the gains
were similar: odds multiplied by 3.5 for GPT-6 Astra and 3.3 for GPT-6.2 Astra. An item-response-style
logistic model fits this pattern. In it, a better model equals "a constant multiple of budget (about
40 times, comparing a single attempt of each model)", and absolute gains peak mid-curve.

### 4. Solve cost is highly variable

Among the 32 independent attempts, "the cost of a successful attempt on the same problem varied
2–10×".

### Context against other work

- **Larger and harder than earlier runs.** AlphaProof Nexus ran on all 353 formalized open Erdős
  problems; Epoch uses "roughly the hardest 10% (68 of 652)". Prominent developer scaling plots
  (o1, the unit-distance disproof, AI co-scientist, Aletheia, Navier–Stokes) "do not label the
  compute axis with units".
- **METR comparison.** Findings are "mostly contrasting" to [[METR]]'s Q4 2026 swarm experiments.
  METR found swarms helped consistently on one task, long runs "plateaued early and did worse than
  best-of-k", and a self-appointed coordinator hurt. Here swarms and long trajectories both beat
  best-of-k, and imposed structure did not matter.
- **Public solve count.** Before this report, 20 of the 68 problems had been solved publicly: 5 by
  GPT-6 Astra at the benchmark's release (only #74 and #126 counted toward its 3% score), 13 by
  OpenAI in October–November releases, and 2 by other researchers with AI help (#97, #1057). With the
  six new ones the total is 26.
- **OpenAI's compute figure.** OpenAI's "three hours of ChatGPT Pro thinking compute" per result
  covers only successes, so Epoch calls it "too vague to allow a meaningful comparison".
- **Code.** The experiments are in the LeanOpenProblems repository and ran on Meridian Labs' Inspect
  Swarm.

## Why it matters

This is the first source in the vault to report a matched-dollar comparison of width (samples),
depth (one long trajectory) and collaboration (swarms) on unsolved, machine-verified research
problems, at thousands of dollars per problem. It informs three vault debates.
[[Test-Time Scaling]] asks whether the payoff flattens; here it does not, within range, except for
plain resampling. [[Multi-Agent Coordination]] asks whether teams pay a coordination tax; here one
model shows none. [[AI for Mathematical Discovery]] gets six Lean-checked, expert-vetted new results
with disclosed cost. The 75-day finding is also a concrete conversion rate between model progress and
inference spend.

## Tensions / open questions

- **Against Zanichelli.** In [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]], teams scored
  below a single agent. Epoch finds the opposite for GPT-6.2. Differences in tasks (unbounded
  research vs bounded benchmarks), budgets and harnesses may explain it, but the vault cannot yet
  isolate the cause. The capture does not describe how a 21-day trajectory manages its context
  (compaction or restarts).
- **Thin samples.** Each method ran once per problem. GPT-6 Astra's 32× results "rest on only four to
  six solved problems", and Epoch says GPT-6 "solved too few problems to be informative" on λ.
- **Extrapolation range.** The $1–$30 million range is an explicitly naive log-linear extrapolation
  from budgets topping out near $9,600.
- **Contamination.** The knowledge cutoffs (April 30 and May 18, 2026) predate the benchmark, but
  Epoch notes it is "ambiguous" whether they cover post-training.
- **Capture gaps.** The "Our key findings:" list is empty in the capture. Figure 2 (GPT-6.2's
  4-member swarms: 14 runs at $1,200, 56× the default budget), Figure 4's per-method counts and
  Appendices A–C (including the repricing) are missing. One #647 trajectory was stopped at $5,361 when
  prerelease access ended and is counted as unsolved.
- **Single-domain.** Proof search has a crisp verifier and no partial-progress signal. Epoch itself
  contrasts this with METR's decomposable tasks. Whether "no parallelization penalty" carries beyond
  verifiable mathematics is open.

## Affected pages

- [[Test-Time Scaling]]
- [[Multi-Agent Coordination]]
- [[AI for Mathematical Discovery]]
- [[Epoch AI]]
- [[METR]]

## Raw capture

- [[knowledge-base/raw/sources/Testing the limits of inference scaling for research mathematics]]

## Citations

- Canonical URL: <https://epoch.ai/publications/inference-scaling-research-mathematics>
  (the captured link carried a `utm_source` tracking parameter, removed here).
- Published December 16, 2026 by Tom Adamczewski, Epoch AI (capture frontmatter); captured December
  18, 2026. The capture is about 314 KB, mostly inline SVG chart markup; the summary uses the prose
  and footnotes.

## Related pages

- [[Test-Time Scaling]]
- [[Multi-Agent Coordination]]
- [[AI for Mathematical Discovery]]
- [[Epoch AI]]
- [[METR]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Agent Delegation]]
