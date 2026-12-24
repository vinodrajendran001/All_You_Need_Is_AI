---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-11-13-aq-software-factory-claude-code-codex
source_title: "Build a Software Factory with Claude Code and Codex"
source_author: "AQ"
source_url: "https://aq.dev/guides/build-a-software-factory-with-claude-code-and-codex/"
tags:
  - source/summary
  - software-factory
  - agent-delegation
  - code-review
  - loop-engineering
source_ids:
  - src-2026-11-13-aq-software-factory-claude-code-codex
status: active
---

# AQ - Build a Software Factory with Claude Code and Codex

## Summary

AQ describes a path from a tracker issue to a human-approved merge, first on its own platform and then
using two headless coding agents in CI. The guide makes the work between model calls explicit: who
decides what the business rule means, which changes can proceed in parallel, how a reviewer gets
evidence, and what invalidates approval. Its evidence consists of small command-line trials and an AQ
review of the guide itself.

## Key claims

- Intake needs a testable outcome, repository context, product rules, a worked example or preview that
  someone will inspect, and a named approver. In a checkout trial, specifying the post-discount
  threshold and both boundary cases produced the two requested tests and three passing tests in total.
- AQ's plan gate delays delegated builders but does not prevent the lead from editing. Separate
  worktrees help independent slices; recurring conflicts indicate that ownership overlaps and the steps
  may need sequencing.
- Each handoff records the goal, decisions and reasons, acceptance check, and permitted files. This
  gives the next worker enough information to resume even if the lead has lost the earlier conversation.
- Review is preferentially routed to another vendor. AQ says its merge control rejects stale reviews,
  unknown heads and outstanding or failed checks; repository protection is still needed for merges
  outside AQ.
- In the standalone slug example six tests passed, but the reviewer initially reported a blocked review
  because its sandbox could not start. Given the task and diff alone it reported no findings. On AQ a
  separate review of the draft guide returned five findings in 6 minutes 8 seconds.

## Why it matters

The workflow separates deciding what counts as correct from testing the implementation and authorizing a
particular revision. Those decisions survive a change of agent vendor or orchestration product.

## Tensions / open questions

This is vendor guidance, not an end-to-end evaluation. AQ explicitly tested only the review stage on its
own platform for the guide, and the standalone examples each involved a single function. The capture
includes December examples despite its November publication date. It gives no comparison of defect rates
with and without cross-vendor review.

## Affected pages

- [[AI-Native Software Development Lifecycle]]
- [[Agent Delegation]]
- [[AI Code Review]]
- [[Loop Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/Build a Software Factory with Claude Code and Codex]]

## Citations

- Source URL: <https://aq.dev/guides/build-a-software-factory-with-claude-code-and-codex/>
- Attribution: AQ.

## Related pages

- [[AI-Native Software Development Lifecycle]]
- [[Agent Delegation]]
- [[AI Code Review]]
- [[Loop Engineering]]
- [[Addy Osmani - Testing for Coding Agents]]
