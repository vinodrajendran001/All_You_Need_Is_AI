---
type: entity
created: 2026-12-24
updated: 2026-12-24
entity_kind: platform
tags:
  - entity
  - observability
  - evaluation
source_ids:
  - src-2026-12-17-comet-opik-guardrails
  - src-2026-12-11-cruz-opik-trace-storage
status: active
---

# Opik

## What it is

Comet's platform for tracing and evaluating language-model applications. Its guardrails check
messages against policies; its trace store records spans so a team can reconstruct a run afterwards.

## Why it matters here

The two paths put latency in different places. A policy check can delay every interaction, whereas
retrieving an old trace affects the investigation after a failure. Neither a fast classifier nor an
efficient trace store establishes that a tool call was authorised. That needs a separate control in
the application or harness.

## Evidence from the platform team

[[Aliaksandr Kuzmik and Parthiv Mathur - Opik Guardrails]]

A policy produces a scored decision on text, using fast pattern checks before specialised models. The
reported 126 ms median is for the selected policy, not a full application response. The personal-data
result also shows that a faster policy need not win on every classification task.

[[Andres Cruz - Rebuilding Opik Trace Storage]]

The tracing backend is a separate system from the policy classifier. Its live migration used a shadow
table and a final check for writes that landed during cutover. Human approval for each production step
limited the operations agent’s role; zero reported data loss was a property of that process, not a claim
of autonomous database administration.

## Related pages

- [[Agent Observability]]
- [[Table Layout Optimization]]
- [[Product Evals]]
- [[Agent Security and Governance]]
