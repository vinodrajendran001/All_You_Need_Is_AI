---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-11-cruz-opik-trace-storage
source_title: "How We Rebuilt Opik's Storage Layer for Billions of Traces and Spans, Without Turning It Off"
source_author: "Andrés Cruz (Comet)"
source_url: "https://www.comet.com/site/blog/hyperscale-trace-span-storage/"
tags:
  - source/summary
  - observability
  - clickhouse
  - storage
source_ids:
  - src-2026-12-11-cruz-opik-trace-storage
status: active
---

# Andres Cruz - Rebuilding Opik Trace Storage

## Summary

Comet reports a live ClickHouse migration of Opik’s trace and span history. The engineering problem was
to bound what a query must open and what a migration must reconcile without interrupting new writes.

## Key claims

- Use the immutable time encoded in a validated UUIDv7 to place a row in a week. An ID lookup still
  needed an explicit week predicate; a separate span-week index covers traces whose spans arrive in
  different weeks.
- Traces and spans for one project share a shard. The newest 13 weeks stay on SSD; more than half the
  bytes moved to object storage. The SSD cache served about 99% of queries involving older weeks in
  full, so fewer than one in a thousand queries overall actually fetched data from object storage.
- Engineers backfilled shadow tables in windows and reconciled late writes after swapping. A
  read-only-by-default operations agent assisted; humans approved production changes.
- In comparable production windows the team reports 14x faster p99 for trace statistics. Separately,
  it estimates about 60% lower monthly storage cost for the same data at public cloud list prices.

## Why it matters

A trace is only useful if it can be reconstructed across storage tiers and time boundaries. The lookup
path is part of the data model.

## Tensions / open questions

This is a first-party report of several simultaneous changes. The cost and tail-latency gains cannot be
assigned to partitioning alone or assumed for workloads that routinely query old data.

## Affected pages

- [[Agent Observability]]
- [[Table Layout Optimization]]
- [[ML Systems at Scale]]
- [[Opik]]

## Raw capture

- [[knowledge-base/raw/sources/How We Rebuilt Opik's Storage Layer for Billions of Traces and Spans, Without Turning It Off]]

## Citations

- Source URL: <https://www.comet.com/site/blog/hyperscale-trace-span-storage/>
- Attribution: Andrés Cruz (Comet).

## Related pages

- [[Agent Observability]]
- [[Table Layout Optimization]]
- [[ML Systems at Scale]]
- [[Opik]]
- [[Aliaksandr Kuzmik and Parthiv Mathur - Opik Guardrails]]
