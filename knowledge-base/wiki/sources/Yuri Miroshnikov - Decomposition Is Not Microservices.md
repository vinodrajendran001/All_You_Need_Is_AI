---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-23-miroshnikov-decomposition
source_title: "Decomposition is not microservices"
source_author: "Yuri Miroshnikov"
source_url: "https://read.mir0n.pro/decomposition/"
tags:
  - source/summary
  - performance
  - system-design
source_ids:
  - src-2026-12-23-miroshnikov-decomposition
status: active
---

# Yuri Miroshnikov - Decomposition Is Not Microservices

## Summary

Miroshnikov tests whether a software boundary needs to be a network boundary. In the Esquire back-office
framework, eight programs became five without combining their codebases or changing who owns each table.

## Key claims

- Wrappers run compatible modules in one process and substitute a local channel for the network
  transport. Accounting, audit and the browser-facing host stay separate.
- With eight synchronous callers, the measured root-tree read fell from 24.8 to 16.0 ms and the
  user-tree read from 5.3 to 2.9 ms. These are the paths where the gateway and cache stopped making a
  remote round trip.
- The user-service path kept its remote call despite repackaging. Its throughput changed by about 1% for
  reads and 0% for updates.

## Why it matters

The unchanged path is a useful comparison: a smaller deployment is not the mechanism. The benefit comes
from removing work on a hot path.

## Tensions / open questions

One warmed lab workload, not tail latency under open-loop arrivals. Independent release, scaling and
fault isolation may outweigh a saved hop; a bundled cache also has to warm on every replica. Publication
date not specified.

## Affected pages

- [[Software Performance Engineering]]
- [[Kubernetes]]

## Raw capture

- [[knowledge-base/raw/sources/Decomposition is not microservices]]

## Citations

- Source URL: <https://read.mir0n.pro/decomposition/>
- Attribution: Yuri Miroshnikov.

## Related pages

- [[Software Performance Engineering]]
- [[Kubernetes]]
- [[Drake Williams and Maya Wang - Choose the Right Topology for AI Agents]]
