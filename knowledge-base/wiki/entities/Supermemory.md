---
type: entity
created: 2026-12-31
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - agent-memory
  - continual-learning
  - reinforcement-learning
source_ids:
  - src-2026-12-02-arjun-kumar-bitter-lesson-agent-memory
  - src-2026-12-22-supermemory-learner-1
status: active
---

# Supermemory

## What it is

A provider of agent memory infrastructure. Its cloud product uses a specialized model, Learner-1, to
turn incoming material and existing memories into updates that a separate agent can use later.

## Why it matters here

One source compares memory systems from the outside; the other varies how notes are written for a
fixed reader. They answer different questions. The name of a service in a benchmark does not
identify which version of its writer was running.

## Notes

[[Arjun Kumar - The Bitter Lesson for Agent Memory]] includes Supermemory in a comparison with search over an immutable log. It does not establish a
result specifically for Learner-1.

[[Prasanna AP and Dhravya Shah - Introducing Learner-1]] describes the company's own training and evaluation. With Claude Sonnet 5.6 answering 262
questions from notes, the Supermemory point labelled "50 results" scores 94.3% at $0.028 per task,
including writing. Three costlier entries score higher. The vendor's public-benchmark results are
for the whole system; neither comparison isolates the writer's contribution.

## Related pages

- [[Arjun Kumar - The Bitter Lesson for Agent Memory]]
- [[Prasanna AP and Dhravya Shah - Introducing Learner-1]]
- [[Agent Memory]]
- [[Continual Learning for Agents]]
- [[Reward Design for RL]]
