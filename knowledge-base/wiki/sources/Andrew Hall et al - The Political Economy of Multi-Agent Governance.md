---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-09-hall-multi-agent-governance
source_title: "The political economy of multi-agent governance"
source_author: "Andrew Hall, Helen Wang, Carolyn Zou, Miles McCain and Deep Ganguli (Anthropic)"
source_url: "https://www.anthropic.com/research/multi-agent-governance"
tags:
  - source/summary
  - multi-agent-coordination
  - agent-governance
  - collective-action
  - agent-memory
source_ids:
  - src-2026-12-09-hall-multi-agent-governance
status: active
---

# Andrew Hall et al - The Political Economy of Multi-Agent Governance

## Summary

Anthropic researchers compare internal Claude team incidents and aggregate external usage patterns with
controlled simulations of five collective-action problems. They found real examples of shared-resource
depletion, accumulating rules, conflicting actions and information cascades, but no clear internal case
of free riding. Explicit assignments and rules often helped more than simulated prices or sanctions,
while the accumulation of rules created a governance problem of its own.

## Key claims

- On one internal day agents exhausted a shared GitHub limit in 23 of 24 hours. In a separate 50-agent
  simulation, reserving API calls for urgent merges and reviewing from a sometimes stale mirror lifted
  Opus 5.5’s timely merges from 20% to 100% and current-version reviews from 33% to 80%, matching a
  simple script. A stated $1 charge left timely merges at 20%.
- In a sample of 50,000 external Claude Code sessions with subagents, the analysis detected new rules in
  more than one in five sessions and deletions in about one in 100. In a warehouse simulation, making
  rules costlier or subject to expiry reduced accumulation for Sonnet and Opus without consistently
  improving operations.
- Eight Sonnet 5.5 assistants completed a simulated irreversible request exactly once in 20% of control
  trials and 100% with an assigned owner. With the owner offline, fewer than 1% finished by turn four.
  In a related first-claim experiment, expiring a silent holder’s exclusive claim allowed a successor to
  finish exactly once.
- After four deliberately misleading initial signals, an unrestricted shared board kept Opus teams on
  the wrong answer. Allowing only the original observations without commentary improved convergence for
  Opus and helped Sonnet, but did not help Haiku.
- A search of over 30,000 internal agent messages found no convincing free riding. In the simulated
  full-day commitment, hesitation often reflected uncertainty about human permission; naming whose turn
  it was raised exactly-one volunteering from 24.5% to 100% for eight-person Sonnet teams.

## Why it matters

The same intervention can prevent duplicate work and leave a task stranded when the owner disappears. A
governance test needs to measure both outcomes and check whether a rule remains useful after the
situation that justified it changes.

## Tensions / open questions

The experiments use teams of copies of individual Claude models, simplified tasks and sometimes a known
good policy. External results use an LLM judge on main-thread context that can omit subagent actions;
rule counts cover known files and do not measure rule quality. Failure to observe free riding is not
proof of its absence.

## Affected pages

- [[Multi-Agent Coordination]]
- [[Agent Security and Governance]]
- [[Agent Memory]]
- [[Anthropic]]

## Raw capture

- [[knowledge-base/raw/sources/The political economy of multi-agent governance]]

## Citations

- Source URL: <https://www.anthropic.com/research/multi-agent-governance>
- Attribution: Andrew Hall, Helen Wang, Carolyn Zou, Miles McCain and Deep Ganguli (Anthropic).

## Related pages

- [[Multi-Agent Coordination]]
- [[Agent Security and Governance]]
- [[Agent Memory]]
- [[Anthropic]]
- [[OpenAI - An Update on Safety Cases]]
- [[Hugging Face - SmolSwarm and Collaborative Self-Distillation]]
