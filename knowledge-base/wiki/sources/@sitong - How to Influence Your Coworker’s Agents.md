---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-20-sitong-influence-coworkers-agents
source_title: "How to influence your coworker’s agents"
source_author: "@sitong"
source_url: "https://www.sitongpeng.com/writing/how-to-influence-your-coworkers-agents"
tags:
  - source/summary
  - context-engineering
  - static-analysis
  - coding-agents
source_ids:
  - src-2026-12-20-sitong-influence-coworkers-agents
status: active
---

# @sitong - How to Influence Your Coworker’s Agents

## Summary

Writing as @sitong, the author describes how to change a convention across a shared repository when each
contributor uses a different agent session. The case is a TypeScript test cleanup: reusable examples
made the preferred approach easier to copy, and a CI rule stopped the backlog growing while old examples
were removed.

## Key claims

- Private corrections do not travel to coworkers' sessions. The author argues that nearby code and
  diagnostics at the point of failure are more reliable ways to teach a recurring convention than adding
  another standing instruction.
- The team brought tests under the TypeScript compiler and supplied reusable typed mocks before
  prohibiting the common workaround of asserting types.
- A baseline recorded the existing violation count per file. A lint diagnostic directed contributors to
  find or add a typed mock, allowing cleanup to proceed without treating every old violation as a new
  regression.
- The author reports clearing 24,000 type assertions from tests, previously growing by 3,000 per
  month, during a normal working week while development continued. Removing the old examples also changed what future
  agents would see when searching for a precedent.

## Why it matters

A migration can make the desired pattern easier to find before enforcing it. The same cleanup then
improves both the code and the examples that later contributors retrieve.

## Tensions / open questions

One practitioner reports a count of removed assertions, not a measured change in agent compliance,
defects or long-term recurrence. A per-file count can also stay flat when one violation replaces
another. This does not establish that all repository instructions are ineffective.

## Affected pages

- [[Context Engineering]]
- [[AI-Native Software Development Lifecycle]]
- [[Lauren Tan]]

## Raw capture

- [[knowledge-base/raw/sources/How to influence your coworker’s agents]]

## Citations

- Source URL: <https://www.sitongpeng.com/writing/how-to-influence-your-coworkers-agents>
- Attribution: @sitong.

## Related pages

- [[Context Engineering]]
- [[AI-Native Software Development Lifecycle]]
- [[Lauren Tan]]
- [[Luke Hsiao - My Favorite Software in 2026]]
