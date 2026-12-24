---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-23-eynard-learning-from-traces
source_title: "On AI Reverse Engineering"
source_author: "Davide Eynard (Mozilla AI)"
source_url: "https://blog.mozilla.ai/on-ai-reverse-engineering/"
tags:
  - source/summary
  - local-models
  - learning
source_ids:
  - src-2026-12-23-eynard-learning-from-traces
status: active
---

# Davide Eynard - On AI Reverse Engineering

## Summary

Eynard asks what a person retains when an agent completes a task for them. His local experiments
separate the work of solving a familiar problem from creating a lesson that someone can inspect later.

## Key claims

- The author chose examples he had solved before so he had an independent way to assess what the agent
  produced.
- A second agent turned documentation and the session record into an interactive tutorial. Eynard
  chose to keep the intermediate work locally rather than leave it inside a hosted chat.
- Once the interface had been documented, the author reports a 9B model could answer a follow-up
  question. This does not show it could produce the original documentation unaided.

## Why it matters

A durable trace can serve a learner as well as an operator. Preparing an explanation from existing
evidence is a different workload from discovering it.

## Tensions / open questions

Anecdotes on familiar examples, not a comparison of models or a test of learning retention. The author
flags ownership, reuse and dependence on hosted services as unresolved concerns.

## Affected pages

- [[Agent Memory]]
- [[Model Routing]]

## Raw capture

- [[knowledge-base/raw/sources/On AI Reverse Engineering]]

## Citations

- Source URL: <https://blog.mozilla.ai/on-ai-reverse-engineering/>
- Attribution: Davide Eynard (Mozilla AI).

## Related pages

- [[Agent Memory]]
- [[Model Routing]]
- [[Noah Carl - The Strange Death of Intellectual Life]]
