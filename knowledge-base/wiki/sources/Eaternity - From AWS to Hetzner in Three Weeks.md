---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-23-eaternity-aws-hetzner
source_title: "How we moved from AWS to Hetzner in three weeks"
source_author: "Eaternity Team"
source_url: "https://eaternity.org/blog/aws-to-hetzner-in-three-weeks/"
tags:
  - source/summary
  - infrastructure
  - migration
  - adoption
source_ids:
  - src-2026-12-23-eaternity-aws-hetzner
status: active
---

# Eaternity - From AWS to Hetzner in Three Weeks

## Summary

Eaternity describes a 22-day move of its food-footprint platform to dedicated servers. Agents wrote much
of the provisioning and migration code. The team separates the projected bill from the operational
obligations it took on.

## Key claims

- A replay of production traffic returned no errors across 199,964 requests, but only 97% of the CO2
  results matched. At 99.95% agreement in a later test, one request type still took up to twice as
  long as on AWS. The team fixed the slowdown before cutover.
- The team parallelised the initial database copy, built indexes afterwards and left catch-up to
  PostgreSQL. The test copy fell from 5.9 hours to 46 minutes; the actual service interruption was about
  eleven minutes.
- The new system supports about 640 concurrent calculations rather than 1,600. The team can schedule its
  peak batch. A second database server at the same site follows asynchronously; losing the whole
  site would require restoring from backups.
- The 84% estimate compares $2,540 per month on Hetzner with October’s $15,427 AWS bill, not the
  roughly $12,700 projected after further AWS tuning. It excludes an estimated one to one and a half
  engineer-days per week of operations.

## Why it matters

Agent-assisted implementation can make a migration feasible without making the resulting operating model
cheaper. The peak workload and the value of recovery time determine the trade.

## Tensions / open questions

A retrospective from the operators, not a controlled agent productivity study. The December invoice and
a full year of maintenance were still outstanding; reverting after cutover would lose intervening
writes.

## Affected pages

- [[Kubernetes]]
- [[Enterprise AI Adoption]]
- [[AI-Native Software Development Lifecycle]]

## Raw capture

- [[knowledge-base/raw/sources/How we moved from AWS to Hetzner in three weeks]]

## Citations

- Source URL: <https://eaternity.org/blog/aws-to-hetzner-in-three-weeks/>
- Attribution: Eaternity Team.

## Related pages

- [[Kubernetes]]
- [[Enterprise AI Adoption]]
- [[AI-Native Software Development Lifecycle]]
- [[Fireworks AI - Flex and Spot for Background Agents]]
