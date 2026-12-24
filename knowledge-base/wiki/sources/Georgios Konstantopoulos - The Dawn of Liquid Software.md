---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-17-georgios-konstantopoulos-liquid-software
source_title: "The Dawn of Liquid Software"
source_author: "Georgios Konstantopoulos"
source_url: "https://www.paradigm.xyz/writing/liquid-software"
tags:
  - source/summary
  - extensible-software
  - generative-ui
  - software-verification
  - continuous-delivery
source_ids:
  - src-2026-12-17-georgios-konstantopoulos-liquid-software
status: active
---

# Georgios Konstantopoulos - The Dawn of Liquid Software

## Summary

Konstantopoulos asks what must stay fixed if agents can frequently regenerate software. Starting with a
design system for editable interfaces and a constrained generator his team already uses, he proposes
sharing verified properties and comparing candidate service implementations against a pinned incumbent.
The essay distinguishes the implementation an agent may change from the rules and infrastructure that
decide whether it replaces the old one.

## Key claims

- A stable design system can give a model reusable visual constraints while leaving individual screens
  open to change. The author doubts that every user will want to take on interface design.
- In the team's reported example, only an input generator changes during a run. The executor, corpus and
  checks stay fixed, and a worse candidate can be rolled back.
- The author predicts that shared conformance tests, properties and proofs could support diverse
  implementations. A missing requirement in a widely reused specification would still produce correlated
  failures across those implementations.
- The proposed service architecture puts traffic decisions outside the candidate. A diff oracle and
  property verifier compare outputs, check invariants and measure latency. The proxy shifts traffic
  in stages only if the isolated candidate beats the pinned incumbent without breaking an invariant.
  On regression, users stay on the incumbent and the failure trace goes back for repair.
- Replaceable binaries do not make stored data replaceable. Stable state or an explicit migration
  remains necessary, as do boundaries around privileged operations and external effects.

## Why it matters

The proposal gives a concrete test for whether a system can safely regenerate part of itself: who owns
the specification, who can move traffic and what state survives a rollback?

## Tensions / open questions

This is an architectural forecast, not a production evaluation of continuously rewritten services. The
author supplies no comparative costs or reliability figures; a proof cannot catch an omitted
requirement, and output comparisons alone do not establish safe state migration.

## Affected pages

- [[LLM-Native Extensible Software]]
- [[Generative User Interface]]
- [[Legacy Code Modernization with AI Agents]]
- [[Loop Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/The Dawn of Liquid Software]]

## Citations

- Source URL: <https://www.paradigm.xyz/writing/liquid-software>
- Attribution: Georgios Konstantopoulos.

## Related pages

- [[LLM-Native Extensible Software]]
- [[Generative User Interface]]
- [[Legacy Code Modernization with AI Agents]]
- [[Loop Engineering]]
- [[Andrew Chen and Ethan Kay - How We Built Intelligent UI in ChatGPT]]
