---
type: source-summary
created: 2026-12-04
updated: 2026-12-31
source_id: src-2026-12-02-arjun-kumar-bitter-lesson-agent-memory
source_title: "The bitter lesson for agent memory"
source_author: "Arjun Kumar"
source_url: "https://hatchery.build/blog/the-bitter-lesson-for-agent-memory"
tags:
  - source/summary
  - agent-memory
  - benchmarks
  - agentic-search
  - continual-learning
source_ids:
  - src-2026-12-02-arjun-kumar-bitter-lesson-agent-memory
status: active
---

# The Bitter Lesson for Agent Memory

## Summary

Arjun Kumar, writing on the Hatchery blog, argues that agent memory needs much less engineering than
current memory products assume. The team gave an agent no memory-writing step at all: every turn is
appended verbatim to an immutable event log in SQLite, and the agent retrieves by running read-only
SQL and SQLite FTS5 full-text search over that log. On five memory benchmarks, the post reports that this
"raw-log" setup "beats or matches" bare in-context learning and specialised memory systems on cost and
accuracy, and that its scores rise with model capability. Adding an after-task "dreaming" pass that
writes a wiki helped smaller models and gave nothing on the strongest ones.

The thesis borrows Richard Sutton's Bitter Lesson. Memory systems that extract facts or summaries
compress history before anyone knows the future question, and so lose task-relevant detail. Searching
the log "defers compression until query time", and a stronger model searches better. The post then
proposes, without building it, a memory design made of derived views over the immutable log.

All results are **first-party** (the authors' own system, run by them, with a product plug for
Hatchery at the end). Competitor figures come from the benchmark's own leaderboard files, one of them
marked self-reported. The code is published in a linked repository.

## Key claims

### A taxonomy: encode, consolidate, retrieve, each open- or closed-loop

The survey splits memory into **encoding** (experience → store), **consolidation** (store → better
store, usually during idle "sleep time") and **retrieval** (store → context), and borrows control
theory's distinction between **open-loop** steps, which act on fixed rules without feedback, and
**closed-loop** steps, where the agent acts, observes, and adjusts. Mem0 (per-turn fact extraction,
`top_k` vector search), Supermemory, Mastra, and plain compaction are open-loop throughout; Codex is
open-loop except for agent reads of its summaries and transcripts; Letta and Claude write memory with
shell or file tools (closed-loop) and consolidate offline. The tested system has no encoding or
consolidation and only closed-loop retrieval ("agentic FTS5 + SQL").

### The setup

For cross-session benchmarks, a Tardigrade "sessions" library exposed four tools (`sessions_list`,
`sessions_search`, `sessions_read`, `sessions_query`), each past session being its own SQLite log
with FTS5. For single-session benchmarks, a `log` library exposed `describe`, `search`, and `query`.
The "dreaming" arm, modelled after "Anthropic's approach", ran a reflection agent after every task
that wrote wiki pages with citations back to journal events. Benchmarks were DolphinBench (600
tasks, ~500K tokens), LongMemEval V1 (S ~115K and M ~1.5M, 500 questions each), LongMemEval V2
(451 questions), BEAM (100K to 10M tokens), and Continual Learning Bench (40 `database_exploration`
episodes).

### Results the post reports

- **DolphinBench, leaderboard model GPT-5.6 Luna:** raw logs **85.7% at $4.73**, against Graphon
  V1 **84.0% at $11.84** (self-reported), Mem0 **70.7% at $96.21**, Hindsight **69.5% at $84.65**,
  Honcho **68.5% at $142.85**, the built-in memory **65.7% at $61.48**, and Supermemory **59.2% at
  $345.64**. The chart caption gives "high effort", a GPT-5.6 Sol judge, and "$0 ingest" without
  saying which systems the last applies to.
- **LongMemEval V1:** **94.6%** on S and **92.2%** on M; the post says it "leads" there and on all
  four BEAM sizes, without giving competitor numbers in the capture.
- **LongMemEval V2:** **79.8%**, "close behind AgentRunbook-C at 81.2%", which also searches raw
  transcripts (`grep` over files).
- **Scaling on DolphinBench:** GPT-6 Luna, GPT-6.1 Terra, and GPT-6.1 Sol score **87.2% ($2.47)**,
  **90.5% ($20.32)**, and **93.8% ($36.38)**, against bare 500K in-context learning at **74.0%
  ($23.66)**, **82.8% ($152.22)**, and **91.7% ($309.15)**.
- **Larger histories widen the model gap:** Luna→Sol gains of **+6.4** points on BEAM-100K, **+9.9**
  on BEAM-1M, and **+13.8** on BEAM-10M (**53.2% to 67.0%**), and **+8.8** to **+10.8** from
  LongMemEval V1-S to V1-M. "Stronger models are better at writing SQL queries."
- **Continual Learning Bench** (medium effort, means over 5 runs, 3 for Sonnet 5.5 raw logs): raw
  logs lift mean reward from **0.422 to 0.768** on Opus 5.5 and **0.282 to 0.727** on GPT-6.1 Terra.
  The wiki adds **+0.227** (Sonnet 5.5), **+0.134** (Haiku 5.5), **+0.118** (GPT-6 Luna), **+0.039**
  (GPT-6.1 Sol, "within run-to-run spread"), **-0.004** (GPT-6.1 Terra), and **-0.011** (Opus 5.5).
  "Wikis act as a scaffold for weaker models."

### Why: compression guesses the future question

A worked example has a migrated table with three price columns (`prc`, `prc_usd`, `prc_v2`). Sonnet
5.5 with logs and wiki used four database queries and guessed wrong because its notes had not saved
the post-migration column; Opus 5.5 with raw logs searched "electronics price", found `items_g2` and
`prc_v2` near event positions 67-68, read the post-migration tail, and answered in one query. This
is a single illustrative trace. The post also relays Letta's sleep-time compute paper: precomputed
memory helped most when queries were predictable, and test-time compute over raw context won at
higher budgets.

### Proposal: memory as cache and index over the log

Because searching every turn costs latency, the post reframes a memory store as something that
maximises the "epistemic value" of search over the log: a **cache** of frequently needed facts (zero
hops, e.g. the user's location with references to the log events it came from, invalidated when a
newer event contradicts it) and an **index** that raises "information scent" so search needs fewer
hops and the agent gives up less often. The design is **L0** hot cache, **L1** index of high-scent
pointers, **L2** lossless event log. "This essay doesn't go deeper into an implementation of this
approach and how it performs."

## Why it matters

This is the vault's largest multi-benchmark case for keeping raw history and letting the model search
it, and it points against the strongest memory result recorded so far. In [[Agent Memory]],
MemCurrent found derived memory did "most of the work" (**66.1%** versus **35.8%** for raw episodic
traces), while MemoryTax found Pi searching a raw conversation reached **99%**. This source sides with
the second reading, over histories up to 10M tokens rather than one LoCoMo conversation, and adds a
mechanism: retrieval quality tracks the model's skill at querying. It also adds a measured answer to
whether consolidation is worth running in [[Continual Learning for Agents]] (it helps weak models and
not strong ones on one benchmark), extends [[Direct Corpus Interaction]] from shell tools to SQL over
an event table, and is a direct challenge to the premise of [[Persistent Wiki]].

## Tensions / open questions

- **Headline versus table.** The capture's description claims "SOTA in all major memory benchmarks",
  but on LongMemEval V2 raw logs score **79.8%** against AgentRunbook-C's **81.2%**. "Beats or
  matches" is the more accurate phrasing, and the closest competitor also searches raw transcripts.
- **Cost ratio stated two ways.** The prose says raw logs beat bare ICL "for roughly a tenth of the
  cost"; the chart caption says "~8-10x lower cost". From the reported dollars the ratios are about
  9.6x (Luna), 7.5x (Terra), and 8.5x (Sol), so Terra falls outside both statements.
- **"Increases as context size grows" is not monotonic.** The gain chart also shows **+4.9** points at
  BEAM-500K, smaller than **+6.4** at BEAM-100K; the prose omits it.
- **Which model is "strongest" shifts.** DolphinBench ranks GPT-6.1 Sol above Terra, but on
  Continual Learning Bench Sol's raw-log score (**0.676**) is below Terra's (**0.727**), and the "no
  gain on the strongest models" sentence names Terra and Opus 5.5.
- **Comparability.** Competitor DolphinBench figures are leaderboard result folders, Graphon's is
  self-reported, and the post does not say whether its own run used the same runner. Its prompts for
  BEAM were tuned on 20 BEAM-100K questions, which the post calls standard practice. It says it
  compared against Anthropic's results on Continual Learning Bench but the capture gives no Anthropic
  figures.
- **Latency is unmeasured.** The post concedes search per query may be impractical where latency
  matters, which is the case its L0-L2 design is meant for, and that design is untested.
- The post does not state how Hatchery, the Tardigrade libraries, and the `clavia-labs` code
  repository relate.

## Affected pages

- [[Agent Memory]]
- [[Continual Learning for Agents]]
- [[Direct Corpus Interaction]]
- [[Persistent Wiki]]
- [[Supermemory]]

## Raw capture

- [[knowledge-base/raw/sources/The bitter lesson for agent memory]]

## Citations

- Canonical URL: <https://hatchery.build/blog/the-bitter-lesson-for-agent-memory> (the captured link
  carried a `utm_source=tldrai` parameter, removed here).
- By Arjun Kumar on the Hatchery blog, published December 2, 2026 (the capture's `published` field and
  the post's own citation block agree); captured December 4, 2026.
- Figures above were read from the post's prose, tables, chart labels, and chart captions; the chart
  values are embedded in the capture as SVG labels.

## Related pages

- [[Agent Memory]]
- [[Continual Learning for Agents]]
- [[Direct Corpus Interaction]]
- [[Persistent Wiki]]
- [[Databricks AI Research - MemCurrent Persistent Memory for Production Agents]]
- [[Alpha Signal - The Hidden Memory Tax in AI Agents]]
- [[William Hu - Building Always-On Agents]]
- [[Context Engineering]]
- [[Linear Attention and Recurrent Memory]]
- [[Test-Time Scaling]]
- [[Retrieval-Augmented Generation]]
- [[Supermemory]]
