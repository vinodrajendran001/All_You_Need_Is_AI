---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-20-addy-osmani-testing-coding-agents
source_title: "Testing for coding agents"
source_author: "Addy Osmani"
source_url: "https://addyo.substack.com/p/testing-for-coding-agents"
tags:
  - source/summary
  - agentic-testing
  - coding-agent-harness
  - agent-delegation
  - property-based-testing
source_ids:
  - src-2026-12-20-addy-osmani-testing-coding-agents
status: active
---

# Addy Osmani - Testing for Coding Agents

## Summary

Osmani argues that a team's ability to delegate changes depends on whether an agent can detect and
repair its own mistakes before returning the work. This practical guide uses checkout and job-queue
examples to distinguish quick local checks, real service integration, protected user journeys, generated
test cases and formal models of concurrent behavior.

## Key claims

- A useful inner-loop check runs unattended in one step, produces a definite verdict and an actionable
  failure, and is fast and predictable enough to repeat. A flaky check can reward retries without a
  repair.
- Supplying expected results on either side of a boundary prevents code and tests from silently adopting
  the same interpretation. A reproduction that fails before the change gives evidence that the test is
  sensitive to the original defect.
- Real dependencies expose integration mismatches hidden by mocks. For critical journeys, isolated seed
  data, user-facing selectors and waits for observable events make browser checks more repeatable;
  confirming both checkout and order history tests more than a success screen.
- Generated inputs can expose edge cases and shrink failures, but a single invariant may be vacuous: an
  always-zero cart passes non-negativity. An independent arithmetic rule excludes that implementation.
- A bounded TLA+ model can expose dangerous interleavings such as an expired worker completing after
  reassignment. The design still needs implementation checks, and a hook that protects tests through
  selected editor tools still needs CI and human review of changes to those tests.

## Why it matters

A test suite converts tacit release knowledge into evidence available to every worker. The agent can
vary the implementation more freely when people own the expected behavior and can tell whether the
checks would notice a regression.

## Tensions / open questions

This is prescriptive guidance with worked examples, not a controlled measurement of how many agents a
suite supports. Selected journeys do not establish product value, design quality, security or
maintainability, and a model checker verifies only the specified model.

## Affected pages

- [[Addy Osmani]]
- [[Agentic Testing]]
- [[Agent Delegation]]
- [[Coding Agent Harness]]

## Raw capture

- [[knowledge-base/raw/sources/Testing for coding agents]]

## Citations

- Source URL: <https://addyo.substack.com/p/testing-for-coding-agents>
- Attribution: Addy Osmani.

## Related pages

- [[Addy Osmani]]
- [[Agentic Testing]]
- [[Agent Delegation]]
- [[Coding Agent Harness]]
- [[AQ - Build a Software Factory with Claude Code and Codex]]
