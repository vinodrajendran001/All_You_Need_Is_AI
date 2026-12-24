---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-21-borischerny-software-singularity
source_title: "We are entering the software singularity"
source_author: "borischerny.com"
source_url: "https://borischerny.com/ai/2026/12/21/software-singularity.html"
tags:
  - source/summary
  - ai-native-sdlc
  - claude-code
  - product-planning
  - code-review
source_ids:
  - src-2026-12-21-borischerny-software-singularity
status: active
---

# borischerny.com - We Are Entering the Software Singularity

## Summary

A first-person essay on borischerny.com describes software development at Anthropic as an example of a
narrower singularity: a team can implement a product decision faster than it can decide what to build
next. The author compares prompting with earlier shifts in programming languages and uses Claude Code's
changing planning cycle, internal adoption figures and a missed regression to argue that verification
and organizational decisions increasingly set the pace.

## Key claims

- The essay uses the effort of expressing a program as a proxy for friction between intent and
  execution. It argues that higher abstractions expand the set of projects worth attempting, including
  work previously too expensive for small teams.
- The author reports Claude's share of code merged at Anthropic rising from low single digits at the
  February 2025 launch of Claude Code to over 80% fifteen months later and nearly all by publication.
  These figures concern authorship, not independent delivery.
- The proposed feedback mechanism is that models help write both products and the tooling used to
  review, merge and release them. The author also credits broad ownership and fewer organizational
  approvals, and explicitly distinguishes product engineering from model research.
- A change that impaired Claude's memory for two weeks escaped human and automated checks. The author
  says a full-context replay was still missed by Opus 4.6 but caught by Opus 4.7, making the incident a
  concrete case for testing subsequent reviewers.
- Successive six-month Claude Code roadmaps reportedly took four to six months, two to three months and
  then one month to deliver. The team shifted toward shared goals and shorter individual decisions,
  while major migrations and cross-team coordination remained slower.

## Why it matters

The claim can be examined by comparing how long decisions, verification and implementation actually
take. An increase in generated code alone says little about which stage now limits delivery.

## Tensions / open questions

The capture has no author field value or explicit byline, so attribution is to the publishing site. The
author writes as the person who started the Claude Code team. The claimed 10–100-fold product-engineer
output is an insider estimate without a comparable workload or measurement method here, not evidence of
a general singularity or equivalent AI research acceleration.

## Affected pages

- [[Anthropic]]
- [[AI-Native Software Development Lifecycle]]
- [[Product Evals]]

## Raw capture

- [[knowledge-base/raw/sources/We are entering the software singularity]]

## Citations

- Source URL: <https://borischerny.com/ai/2026/12/21/software-singularity.html>
- Attribution: borischerny.com.

## Related pages

- [[Anthropic]]
- [[AI-Native Software Development Lifecycle]]
- [[Product Evals]]
- [[Siddhant Khare - What Happens After an Agent Pull Request Merges]]
