---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-11-williams-wang-agent-topology
source_title: "Choose the right topology for AI agents"
source_author: "Drake Williams and Maya Wang"
source_url: "https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents"
tags:
  - source/summary
  - agent-infrastructure
  - kubernetes
  - sandboxing
  - multi-agent-coordination
source_ids:
  - src-2026-12-11-williams-wang-agent-topology
status: active
---

# Drake Williams and Maya Wang - Choose the Right Topology for AI Agents

## Summary

Williams and Wang distinguish two ways of placing a single reasoning loop relative to its tools from a
separate question: when should a second principal take over? Their Google Cloud architecture guide maps
these choices to GKE, Agent Substrate and the Agent Executor (AX) developer preview, using locality,
network reachability and separation of duties as selection criteria.

## Key claims

- Running a CLI and its tools in the same sandbox keeps file-heavy operations local. A host gateway can
  attach credentials to approved requests using workload identity, while checkpointing lets idle work
  release compute without losing its workspace.
- An external planner can drive several isolated workspaces while keeping its model keys and policy
  outside untrusted execution. In a private network the planner can initiate connections; where it
  cannot reach the cluster, the sandbox can connect only to the planner.
- Independent verification calls for separate identities, permissions, budgets and audit trails. The
  verifier takes over clean disk state after the producer stops, or receives a frozen copy-on-write
  snapshot alongside a brokered task description, without sharing a live process.
- Agent Substrate supplies sandbox execution and lifecycle management. AX describes a task and a
  reusable prepared workspace independently of the target cluster, with platform budget enforcement and
  explicit verification inputs described as future work.

## Why it matters

The number of sandboxes does not establish how many independent decision makers exist. Separating
workspace placement from authority makes it possible to trade off latency and containment without
mistaking parallelism for independent review.

## Tensions / open questions

This is first-party design guidance, not a measured comparison of latency, isolation or recovery. The AX
preview and roadmap should not be treated as equivalent to deployed controls.

## Affected pages

- [[Kubernetes]]
- [[Google Cloud]]
- [[Agent Security and Governance]]
- [[Multi-Agent Coordination]]

## Raw capture

- [[knowledge-base/raw/sources/Choose the right topology for AI agents]]

## Citations

- Source URL: <https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents>
- Attribution: Drake Williams and Maya Wang.

## Related pages

- [[Kubernetes]]
- [[Google Cloud]]
- [[Agent Security and Governance]]
- [[Multi-Agent Coordination]]
- [[Yuri Miroshnikov - Decomposition Is Not Microservices]]
