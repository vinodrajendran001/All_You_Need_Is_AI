---
title: "How We Rebuilt Opik's Storage Layer for Billions of Traces and Spans, Without Turning It Off"
source: "https://www.comet.com/site/blog/hyperscale-trace-span-storage/?utm_source=newsletter&utm_medium=email&utm_campaign=dlw&utm_content=hyperscale-trace-span-storage"
author:
  - "[[Andrés Cruz]]"
published: 2026-12-11
created: 2026-12-20
description: "We migrated billions of rows, live, on the same cluster, with no maintenance window. Ingestion never stopped, and our users didn't need to change a thing."
tags:
  - "clippings"
---
Every time an AI agent calls a model, picks a tool or retrieves a document, Opik records it as a span. Spans roll up into traces, and traces are how teams debug, evaluate and improve their LLM applications. That data grows fast: the number of spans Opik stores each week on Comet’s cloud has grown more than **7x**, and it keeps climbing. Growth like that is the real test of a system: can it keep taking on more customers, more traffic and more data without slowing down, getting more expensive per unit, or hitting a wall?

Over the last weeks, we rebuilt the storage layer underneath all of it, so the answer stays yes. In six production milestones, we gave Opik’s two largest tables, traces and spans, three new capabilities:

1. **Partitioning by time**, so the database reads, merges and manages data one week at a time.
2. **Sharding**, so Opik can scale out across machines without changing its schema.
3. **Tiered storage**, so older data moves automatically from local SSD to object storage, at a fraction of the cost.

We migrated billions of rows, live, on the same cluster, with no maintenance window. Ingestion never stopped, and our users didn’t need to change a thing. In the end, what they got was faster queries, on a system built to keep scaling.

## At a glance

- **Built to scale:** about **40% less database CPU** for the same span volume, and each terabyte of SSD now covers **about 5x** as much history
- **14x faster** p99 for trace statistics, **10x** for fetching a span by id, **5.6x** for listing traces
- **50% to 56% less disk** for the same data, thanks to a new on-disk layout
- **68% less SSD** used per database replica, even as ingestion kept growing
- **More than half** of all trace and span bytes now live on object storage, yet **fewer than 1 in 1,000 queries** has to fetch anything from it
- **~60% lower** storage bill for the same data: **72% less** on database storage and **55% less** on backups
- Nightly backups **less than half the size** the old layout would need, and **about 3x faster**
- **Zero downtime**, zero data loss and no noticeable impact on users: every migration step was reconciled, and every week moved to object storage was verified with content fingerprints
- Built and operated by our engineers together with **our own AI operations agent**, under strict guardrails

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-26-1.png)

## Why we did it

Opik stores traces and spans in [ClickHouse](https://clickhouse.com/), a columnar database built for exactly this kind of workload: huge volumes of append-mostly events, queried with fast aggregations.

Opik’s original table layout has served the product and our customers well for more than two years, through a period of remarkable growth. It was deliberately simple: one sorted table per entity, with no partitions. That simplicity carried us a long way.

By scalability we mean that a system takes on more customers, more traffic and more data without getting slower, without its costs growing faster than its usage, and without running into a hard limit. As Opik grew, several of its storage costs grew with *everything Opik had ever stored*, not only with what people were actively using: the SSD it needed, the size of its largest data parts, the work behind deletes and backups. Costs like that are what eventually turn into walls. So we set out to build the layout for Opik’s next order of magnitude, with four goals:

- **Smaller, mergeable units of data.** ClickHouse stores data in immutable “parts” and keeps merging smaller parts into bigger ones in the background. In a single unpartitioned table, the largest parts keep growing until they outgrow the size ClickHouse merges by default. Time-based partitions keep every part at a healthy, mergeable size.
- **Efficient data lifecycle management.** Retention policies and storage management work best when data can be handled one week at a time, instead of across an entire table.
- **The right storage for the right data.** Recent traces are read constantly, older ones rarely. They don’t need to live on the same premium SSDs.
- **Room to scale out**, not only up.

We could have tackled each goal separately. Instead we chose to do them together, because they shared one expensive step: **rewriting the tables**. You can’t add partitions to an existing ClickHouse table; you have to copy every row into a new one. So we set ourselves a rule: *pay the rewrite once*, and make it carry everything we wanted to change.

## Six milestones, one table at a time

We split the work by table and by capability: partitioning, sharding and tiered storage. Each capability ran on traces first, then on spans.

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-26.png)

**Traces** led each step deliberately. It’s the smaller of the two tables: spans is four to five times larger, whether you count rows or bytes. That made every traces step a full-size production dress rehearsal for the bigger table. Each milestone went through development, staging and a **production clone** (a separate environment restored from a real production backup) before it ran in production. Between milestones we ran soak gates: a period of observing production against written pass criteria before moving on.

Before any of this, a foundations phase upgraded ClickHouse to a recent LTS release, built a load-test harness that replays real production traffic, and added a safety net we’ll come back to: a deletion-events bridge.

## Idea 1: partition by the time the id already knows

To partition by time you need a timestamp that never changes for a row. That’s harder than it sounds. Columns like `created_at` can be rewritten on an update, and if a row’s partition value changes, the same row ends up in two partitions. ClickHouse’s deduplication silently breaks, and reads that look for the row in the wrong week can silently miss data.

Opik had an answer hiding in plain sight: **every trace and span id is a** [**UUIDv7**](https://www.rfc-editor.org/rfc/rfc9562.html#name-uuid-version-7). The first 48 bits of a UUIDv7 are a millisecond Unix timestamp. The id is the row’s identity, so it can never change, and it already encodes when the row was born.

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-26-1536x556.png)

So we let ClickHouse derive the partition from the id itself:

```python
id_at DateTime64(0, 'UTC') MATERIALIZED UUIDv7ToDateTime(toUUID(id)),
...
-- partition key: the week's Monday
PARTITION BY toYYYYMMDD(toDate32(id_at) - toIntervalDay(toDayOfWeek(id_at, 1)))
ORDER BY (workspace_id, project_id, id)
```

Because `id_at` is `MATERIALIZED`, application code can’t set it, even by mistake. A row’s partition is a pure function of its id, so an update always lands in the same partition as the original. A whole class of bugs becomes impossible by construction.

Data quality starts at ingestion. Opik’s ingestion API validates incoming ids: each one must be a UUIDv7 whose embedded time is current, and anything else is rejected with a clear error. That keeps the partition layout bounded and predictable: new data always lands in a current week, never in a week that has already moved to object storage.

We chose **weekly** partitions rather than the monthly partitioning ClickHouse commonly recommends. At our volume a monthly spans partition would be far too large to merge comfortably, and daily partitions would pile up seven times faster, past the partition counts ClickHouse recommends within a few years. Weekly sits between the two, and it suits the way people actually browse traces.

### Partitioning alone doesn’t make queries faster

This was the most instructive lesson of the project. ClickHouse prunes partitions using predicates on the partition column. It can’t see that a filter on id implies a filter on id\_at, since one is a function of the other. On the first table we migrated, some queries that looked up traces by id had to open every weekly partition.

The fix uses the same UUIDv7 trick, this time in the application. Our Java code computes each id’s week, and the query carries it as an explicit predicate:

```python
WHERE workspace_id = :workspace_id
  AND id IN :ids
  -- the weeks, derived from the UUIDv7s in Java
  AND <partition expression> IN :weeks_of_those_ids
```

For reads keyed by something other than the span’s own id, such as “all spans of these traces”, the week can’t be derived from the id: the spans of one trace can fall in a different week than the trace itself. So we built a small index for it, with a classic ClickHouse pattern: a narrow table kept in sync by a materialized view.

- **The index table.** `span_weeks` holds one row per workspace, project, trace and week, with no payloads at all. A projection pre-aggregates it per project, so “which weeks does this project use?” is just as fast.
- **The materialized view.** A ClickHouse materialized view on `spans` runs on every insert. It computes each new span’s week from its UUIDv7 id and writes it to `span_weeks`. No application code has to remember to keep the index up to date: ClickHouse does it on every write. A one-off backfill covered the existing history.
- **The read.** Queries turn trace ids into the exact weeks to scan with a subquery against the index:
```python
AND <partition expression> IN (
    SELECT id_week FROM span_weeks
    WHERE workspace_id = :workspace_id AND trace_id IN :trace_ids)
```

The whole index is less than a tenth of a percent of the size of the spans table, and it answers in milliseconds. It’s designed to err on the side of checking an extra week rather than missing one. With these bounds in place, a typical span list reads a couple dozen parts instead of scanning every partition.

## Idea 2: sharding, built into the data model

Sharding splits data across machines, so a cluster can grow sideways instead of up. It’s also where many systems pay their biggest complexity bill: cross-shard queries and data rebalancing. We designed Opik’s sharding to keep the common path simple.

Every revamped table is now a pair:

- `spans_local` holds the data on each shard.
- `spans` is a ClickHouse [Distributed](https://clickhouse.com/docs/reference/engines/table-engines/special/distributed) table in front of it. It routes every row by `sipHash64(project_id)`.

The key decision is that **traces and spans share the same sharding key**, and so will every table we move to the new layout. A project’s traces and spans always live together on the same shard, so project-scoped queries and joins stay local: no cross-shard reshuffling, and no query rewrites. Our existing queries moved behind the Distributed table essentially as they were.

Putting the Distributed layer in place was the quickest step of the migration, but one of the most rigorous. A single `RENAME` statement swaps the table names in milliseconds. Startup checks make sure every backend pod agrees on the table topology before it takes traffic.

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-26.png)

Capacity now grows by adding shards. That needs no schema change and no table rewrite: the schema, the sharding key and the queries stay exactly as they are, and the data is rebalanced project by project.

## Idea 3: hot data on SSD, history on object storage

With data partitioned by week, a week of data becomes a natural unit to move. Each ClickHouse node now has a two-tier storage policy:

- **Hot:** the last **13 weeks** stay on local SSD, where most reads happen.
- **Cold:** older weeks move automatically to **object storage**, driven by a ClickHouse TTL rule (`id_at + INTERVAL 13 WEEK TO DISK 'cold'`).
- **Cache:** a local SSD read-through cache sits in front of object storage, so repeated reads of older data are served locally.

Because the partition boundaries and the TTL boundaries line up, data moves week by week, part by part. Moves run in the background while the system keeps serving reads and writes.

The results:

- **More than half** of all trace and span bytes now live on object storage: about two thirds for traces and half for spans.
- The local SSD cache serves about **95%** of the bytes read from older weeks. Around **99%** of the queries that touch an older week are answered entirely from the cache, typically in about a tenth of a second, and **fewer than 1 in 1,000 queries** overall has to fetch anything from object storage.
- **Every week moved to object storage was verified**, across every part move: per-week row counts and content fingerprints, computed before and after the move, matched on every replica.
- Ingestion latency didn’t move.
- Tiering alone cut nightly backup time by about **a third**, because data already on object storage is backed up with a server-side copy instead of being streamed off local disks.
![](https://www.comet.com/site/wp-content/uploads/2026/12/image-26.png)

### 13 weeks is the conservative choice

We rolled tiering out conservatively: first moving data older than 26 weeks, measuring, then stepping to 13 weeks. Thirteen weeks is a comfortable margin, not a limit. We analyzed millions of production queries to see which weeks they actually read, and the data says we can go considerably further.

With an **8-week** hot window:

- About **two thirds** of all trace and span bytes would live on object storage, up from just over half today. Spans alone would go from half to about 62%, traces from two thirds to about three quarters.
- The SSD footprint would shrink by **another quarter**, and database storage would cost about **13% less** than today, or about 75% less than the old layout.
- The share of queries touching an older week would rise by only about **2.5 percentage points**, and those reads are fast: today, around 99% of them are answered entirely from the local SSD cache, typically in about a tenth of a second.
![](https://www.comet.com/site/wp-content/uploads/2026/12/image-27.png)

## The rewrite paid for itself: same data, half the disk

Since we were rewriting every row anyway, we used the opportunity to modernize the table layout for the next few years:

- **Per-column compression codecs**, chosen by benchmarking on real production samples, not synthetic data. For example, `ZSTD(3)` on large text payloads such as prompts and completions, and `CODEC(Delta, ZSTD(1))` on timestamps. Real data mattered: a synthetic-only benchmark would have led us to several wrong choices.
- **Microsecond timestamps** instead of nanosecond. None of Opik’s SDKs produce sub-microsecond precision, and the change nearly doubled timestamp compression.
- **No more** **`Nullable`** **columns.** “Not finished yet” is now stored as a sentinel (the Unix epoch for times, `NaN` for durations) and translated back to `null` at the API boundary. That removes a hidden null-mask file per column from every read.
- **Index granules and skip indexes sized for wide LLM payloads**, so a lookup by id typically reads a single granule instead of dozens.
- **A leaner sort key for spans.** We dropped a mutable column that complicated deduplication.

The result, measured in production on identical rows:

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-28.png)

Less data also means less work in the background: on the traces table, total CPU spent on merges fell by **55%**.

## Changing the engine in flight

The hardest part of the project wasn’t the design. It was moving live production data, under full load, with no maintenance window. Each table went through the same choreography:

1. **Shadow table.** Create the new partitioned table next to the live one.
2. **Backfill.** Copy history week by week while the live table keeps taking writes. Every window is reconciled by count before moving on, and the copy can resume from any week.
3. **Delta.** Copy everything written or updated since the backfill started.
4. **Deletion replay.** A delete doesn’t change a row’s version, so a version-based delta can’t see deletes. A **deletion-events bridge** logged every delete during the migration and replayed it onto the new table.
5. **Swap.** `EXCHANGE TABLES` swaps the old and new tables atomically.
6. **Reconcile.** Sweep the old table after the swap for anything written during those last seconds, and copy it over. This step converges by construction, because nothing writes to the old table anymore.
7. **Wrap.** Put the Distributed table in front.
8. **Retire.** Drop the old table only after thorough verification.

A few things made this safe rather than lucky:

- **Rehearsal on a production clone.** We ran every step, and every rollback path, at full production size in a separate environment restored from a production backup. Each table also taught us something for the next, without users ever noticing. Traces showed that writes landing in the final seconds before the swap can slip between the tables. We recovered them, and every swap is now followed by a reconcile step that catches them automatically. The spans rehearsal showed that a delete touching every weekly partition at once would exceed ZooKeeper’s request size limit, so deletes are now issued one partition at a time.
- **Every rollback path rehearsed.** Undoing the Distributed layer took seconds. Swapping back to the old table, including replaying deletes in reverse, was exercised end to end.
- **Guardrails while copying.** The spans backfill ran alongside full production traffic, paced against user-facing latency. Pre-agreed rules stopped a step whenever p95 latency stayed above a threshold for a few minutes, or free disk ran low. They did trigger a few times; each time we let the system settle and resumed at a gentler pace.
- **Least privilege.** Migration writes ran through version-pinned scripts under a dedicated database user with exactly the grants they needed. In production, we dropped the user and removed its credentials as soon as the work was done.
- **Verification at every step.** After the spans swap, reconciliation reported **zero** missing, stale or mismatched rows. Independent QA compared **tens of millions of spans** field by field across representative projects; the only differences were documented ties between equal versions. We retired the old table only after key-level and content-level checks came back clean.

Did anything wobble? A little, and we’d rather say so. Replaying deletes onto a multi-terabyte table caused a handful of short latency bumps, each lasting minutes and visible mostly in tail latencies, before things settled back to normal. Dropping the old spans table caused another two-minute bump. There was no outage, no data loss, no noticeable impact on users, and no change they needed to make.

## An AI agent on the team

Opik exists to help teams build and run AI agents with confidence, and we operate our own production the same way. Throughout this project, an **internal AI operations agent** worked alongside our engineers. It’s one of several AI agents we run across Comet’s engineering and operations.

What it did:

- **Watched every rollout.** For each production step it built and ran purpose-made monitors: snapshots of latency, errors, merges, disk and cache every few minutes, with alerts on pre-agreed thresholds.
- **Verified the data, not just the dashboards.** Before and after every move to object storage, it fingerprinted each week of data on every replica and confirmed the results matched.
- **Paced the heaviest steps.** During the copies and the deletion replays, it watched user-facing latency against the agreed rules, stopped a step when a rule tripped, and proposed how to resume.
- **Turned production evidence into decisions.** It analyzed millions of production queries to find full-scan paths before we enabled tiering, and to choose the hot window. The query-age analysis behind the 13-week decision, and the 8-week option above, came from it.
- **Wrote code and reports.** It found bugs and proposed fixes as pull requests, which engineers reviewed and merged, and it drafted the evidence report for every milestone.

How we keep it safe:

- **Read-only by default.** Its production access is a read-only cloud role and a read-only database account with per-query read limits. It cannot change infrastructure, and it is built to keep secrets out of its output.
- **Writes are narrow, approved exceptions.** For the migration steps that had to write, it received an exception scoped to one task in one environment, with a dedicated least-privilege database user and pinned migration scripts. A second engineer reviews and approves every exception before it takes effect, and it’s revoked, with evidence, as soon as the task is done.
- **Humans decide.** Engineers approved every production step. The agent never merges its own code or publishes changes on its own.

It let us watch everything closely and verify everything twice, while still moving fast.

## The results

### Built to scale

Scalability is easy to claim and hard to see, so let’s start with the question that opened this post. The costs that used to grow with everything Opik had ever stored now each grow with something far smaller:

| **As Opik grows** | **Old layout** | **New layout** |
| --- | --- | --- |
| SSD needed | Every byte of history | Only the recent weeks; history moves to object storage |
| Background merges | Parts keep growing, some past the size ClickHouse merges | Every part stays within the merge limit |
| Deletes | Touch the whole table | Touch only the weeks involved |
| Nightly backups | Stream every byte off SSD | History is copied server-side within object storage |
| More capacity | A bigger machine | More shards |

What this looks like in production:

- **Storage headroom.** Each terabyte of SSD now covers about **5x** as much trace history as it did with the old layout. Only the recent weeks live on SSD; every older week moves to object storage instead of competing for it.
- **More capacity from the same hardware.** On weeks with about the same number of spans arriving as before the migration, and more bytes, the database nodes now use about **40% less CPU**, both on average and in their busiest minutes. On a typical day they use well under a fifth of their CPU on average, and about a quarter at their busiest.
- **Faster writes and deletes.** Single-span inserts and updates got **5x to 10x faster** at the p95, and deletes got **4x to 8x faster** at the median, because they now touch only the weeks they need.
![](https://www.comet.com/site/wp-content/uploads/2026/12/image-29.png)

We didn’t take any of this on faith; we benchmarked it before committing to the layout:

- **Load tests with real traffic shapes.** A capture-and-replay harness took scrubbed production traffic from our busiest workspaces and replayed it at around 50x its volume into test environments, to validate the database upgrades this work depends on.
- **Partition scale.** A dedicated benchmark showed ClickHouse staying stable at 17,000 weekly partitions, centuries’ worth of weeks. Ingestion into the current week was essentially unaffected, and week-bounded lookups kept scaling under concurrency to more than 5x the throughput of unbounded ones.
- **Real data, not synthetic.** Every codec choice was benchmarked on production samples, and the write and merge cost of the new layout was measured in production.

The result is a structural change: the costs that used to grow with Opik’s entire history now grow with recent activity. The history itself lives on object storage, which scales without practical limits, and when one machine is no longer enough, capacity grows by adding shards.

### Faster queries

Partition pruning, week bounds and the new layout made the most common Opik queries faster, most dramatically in the tail. We compared the same production query shapes on the old and new layouts, over matched windows of comparable load, so the numbers reflect the layout rather than the traffic:

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-29.png)

Medians improved as well; for example, fetching a single span by id became twice as fast. Even our heaviest recurring trace export, whose data now mostly lives on object storage, runs faster at the p99 than it did before tiering.

### Much less SSD

Below is the journey of SSD used on each production replica, indexed to the start of the spans migration. Each step takes it further down, even as the data kept growing, ending **68% below** where we started.

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-30.png)

Just as important as the drop is the shape: the hot tier now grows with **13 weeks** of data, not with the entire history of every project.

### Smaller, faster backups

Every night we take a full backup of Opik’s ClickHouse data and keep a rolling history of several months. That makes backups a multiplier: every byte saved in the database is saved again in every backup we keep. So the new compressed layout didn’t only shrink our database storage; it shrank every backup we take.

The night the new spans layout went live, the nightly backup shrank by **more than 40%**. Once tiering was in place, despite continued growth, it was still **about 30% smaller** than before the migration, and **less than half** the size the old layout would need.

Backups got much faster, too. The smaller layout cut the time a nightly backup takes almost in half, and tiering cut it by about another third. Backups that used to take **8 to 10 hours now finish in a little over 3**, which also means far fewer hours of heavy disk I/O on the production database every night.

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-31.png)

### A 60% lower storage bill

We priced today’s traces and spans data in four scenarios, at typical public cloud list prices:

- in the old layout, with the database all on SSD,
- in the new layout, with the database all on SSD,
- in the new layout with tiering, as it runs today,
- in the new layout with an 8-week hot window.

Each scenario includes every database replica and the full backup history we retain. The prices, per GB-month: about $0.08 for SSD block storage, about $0.02 for object storage, and under half a cent for the archive tier that holds our backups.

The result: at list prices, the monthly storage bill for the same data is **about 60% lower**.

- **Database storage costs about 72% less**: compression halves the bytes, and tiering moves more than half of what’s left to object storage. An 8-week hot window would take that to about **75%** less.
- **Backups cost about 55% less**, because every nightly copy is smaller.

Request costs stay tiny next to storage, because the cache keeps reads from object storage rare.

![](https://www.comet.com/site/wp-content/uploads/2026/12/image-32.png)

The savings also grow with the data. Every week of history older than the hot window is stored at object storage prices instead of SSD prices, and every nightly full backup copies the smaller, compressed data.

## What we learned

- **Make correctness structural.** Deriving the partition from the immutable UUIDv7 id removed a whole category of bugs that code review alone would have had to catch forever.
- **Partitioning is a contract with every query.** It only pays off when queries say which partitions they need. Expect to touch many read paths, and measure parts read per query, not just latency.
- **Rehearse at full size, then roll out in steps.** A production clone finds what smaller environments can’t. 26 weeks, then 13. Traces, then spans. Fingerprints before and after every move. Boring, and exactly what made it work.
- **Put AI agents to work, with guardrails.** An agent that is read-only by default, with narrow, human-approved exceptions, let us run a large migration with more verification, not less.

## What’s next

The new storage layer gives Opik room to grow without another rewrite. Next on our list:

- **Shorten the hot window.** The 8-week option above is a configuration change away.
- **Cheaper storage for the oldest data**, by moving it to an archive tier.
- **Make the rare reads of older data faster.** Teach the remaining time-filtered searches to skip weeks they don’t need.
- **Bring the same layout to the rest of Opik’s tables**, and to self-hosted deployments.

## Thank you

This was a team effort. Thank you to the Opik engineering team, DevOps, Deployment, QA, Comet Engineering leadership and many more who designed, built, reviewed, tested, deployed and supported this work along the way.

Opik is open source. If you’re building LLM applications or agents, you can [try Opik on Comet](https://www.comet.com/site/products/opik/) or [star it on GitHub](https://github.com/comet-ml/opik). And if problems like these sound like fun, [keep an eye on our careers page](https://www.comet.com/site/about-us/careers/).