---
type: entity
created: 2026-12-31
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - agent-frameworks
  - coding-agents
  - context-engineering
source_ids:
  - src-2026-08-07-paul-iusztin-bare-bones-coding-agent-loop
  - src-2026-12-24-maan-trustworthy-agent-primitives
status: active
---

# Pydantic

## What it is

The team behind Pydantic AI, used to build agents, and the Pydantic AI Harness SDK and Pax terminal
agent. The sources distinguish the framework a developer builds on from a complete harness.

## Why it matters here

A harness has to choose both when to deliver an input and how to represent its authority. Waiting
for the right turn protects an in-flight tool call. Preserving the source of the message tells the
next model what it may treat as an instruction.

## Notes

[[Paul Iusztin - The Bare-Bones Coding Agent Loop]] uses Pydantic AI in Decode. The application buffers new user messages until the next model
request or a would-stop boundary. These queues and the approval gates are design choices in Decode,
not documented defaults of the framework.

[[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]] presents Pydantic's own approach: attach a source and an authority level to message parts, state
and capabilities, including skills and MCP tools. The essay announces the Harness and Pax 1.0
release. It does not measure how reliably different model APIs preserve those distinctions.

## Related pages

- [[Paul Iusztin - The Bare-Bones Coding Agent Loop]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
- [[Coding Agent Harness]]
- [[Context Engineering]]
- [[Agent Security and Governance]]
- [[Model Context Protocol]]
