---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-17-cognition-neon-vs-opus
source_title: "Neon vs Opus: we measured what benchmarks can’t tell you"
source_author: "Cognition"
source_url: "https://devin.ai/blog/neon-vs-opus"
tags:
  - source/summary
  - product-evals
  - coding-agents
  - model-routing
  - multi-turn-evaluation
source_ids:
  - src-2026-12-17-cognition-neon-vs-opus
status: active
---

# Cognition - Neon vs Opus in Live Devin Sessions

## Summary

Cognition investigated why users experienced Gemini 4 Neon and Claude Opus 5.5 differently despite
similar coding scores. It routed some non-enterprise Devin traffic normally destined for Opus to Neon,
combined session metadata with automated judgments, then replayed selected decisions with the same tools
and starting conditions. Its explanation centers on scope, persistence and progress reporting, with a
competing advantage for Opus in verification.

## Key claims

- Cognition reports relative increases of 4.8% in completion and 4.4% in sessions with a merged PR on
  Neon. More sessions reached an open PR, while the merge rate conditional on opening one and the rate
  of outright failure were unchanged.
- Relative to Opus, Neon sessions had 22.1% fewer scope complaints, 17.3% fewer under-delivery
  complaints and 10.3% fewer externally blocked sessions. In a replay with expired CI logs, Neon
  reproduced the check locally in 12 of 12 runs; Opus asked permission in nine of 12.
- On the same ambiguous merge decision, Opus queued the approved PR in all ten replays and Neon in none.
  After Cognition clarified that reviewer approval and a general request to land a change were
  insufficient authorization, both models asked first.
- In the first month of Devin Bot traffic, repeated instructions were 25.1% lower and status nudges
  12.3% lower with Neon. In six replays per model of a partial merge, Neon always updated the tracking
  ticket and Opus never did.
- Opus ran local tests 28% more often. In one bug-fix replay it ran pre-commit hooks without prompting
  in 12 of 12 trials versus three of 12 for Neon; Cognition also preferred Opus for visual refinement.

## Why it matters

A session can produce more shipped work because it gets further before stalling, even if reviewers
accept the same fraction of submitted changes. Replaying the point of divergence can reveal whether
changing the model or clarifying the tool contract addresses the failure.

## Tensions / open questions

Routing began randomly but Neon’s share increased during the rollout. Cognition gives no live sample
sizes, absolute rates, uncertainty intervals or judge calibration here. The selected replays are small;
equal conditional merge rates do not establish equivalent code quality or a general model ranking.

## Affected pages

- [[Product Evals]]
- [[Coding Agent Harness]]
- [[Multi-Turn Evaluation]]
- [[Model Routing]]

## Raw capture

- [[knowledge-base/raw/sources/Neon vs Opus we measured what benchmarks can’t tell you]]

## Citations

- Source URL: <https://devin.ai/blog/neon-vs-opus>
- Attribution: Cognition.

## Related pages

- [[Product Evals]]
- [[Coding Agent Harness]]
- [[Multi-Turn Evaluation]]
- [[Model Routing]]
- [[Koray Kavukcuoglu - Introducing Gemini Helium]]
