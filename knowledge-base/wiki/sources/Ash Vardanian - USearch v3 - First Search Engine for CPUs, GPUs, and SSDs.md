---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-01-ash-vardanian-usearch-v3
source_title: "USearch v3: First Search Engine for CPUs, GPUs, & SSDs"
source_author: "Ash Vardanian"
source_url: "https://www.unum.cloud/blog/usearch-v3-for-cpus-gpus-ssds"
tags:
  - source/summary
  - vector-search
  - ann
  - hardware
  - performance
source_ids:
  - src-2026-12-01-ash-vardanian-usearch-v3
status: active
---

# USearch v3: First Search Engine for CPUs, GPUs, and SSDs

## Summary

This is Unum's launch post for USearch v3, the next version of a vector-search library whose v2
"ended up inside ClickHouse, DuckDB, YugabyteDB, TiDB and ScyllaDB". The pitch is that search should
use the whole memory hierarchy of a modern server: "GPUs to build, RAM to update, SSDs to serve".
The post claims v3 scales "up to a trillion vectors on one machine, without glue or networking". It
covers five topics: kernel-level changes to the graph walk, three storage "residencies",
model-checked concurrency, whole-graph refinement, and a framing of vector search as sparse matrix
multiplication and attention. All performance figures are first-party vendor numbers. v3 "hasn't
reached the package registries yet"; only release candidates are available from the repository.

## Key claims

### Three residencies, one checkpoint format

- The motivation is hardware share. NVIDIA rates a DGX B300 "at about 14 kW, of which its two Xeon sockets draw 700 W".
  The rest feeds eight GPUs "with 2.3 TB of HBM3e", while the NVMe drives hold 30.7 TB. "Software
  that only uses RAM leaves most of that machine idle."
- Each index can live in **RAM** (sharded by memory domain so "no walk crosses the socket link"),
  **VRAM** (sharded per GPU, never paging to host), or **NVMe** (read in place through `io_uring`
  or SPDK "without loading the graph into memory").
- All three read and write **SafeGraphs** checkpoints, a separately maintained format the post calls
  "the SafeTensors of graphs", so "a graph built in one opens in any other".
- The NVMe walk is "a pure state machine that emits reads and consumes completions". The executor
  pumps it through blocking `pread`, Linux AIO, `io_uring`, Windows I/O Rings, or SPDK. GPUDirect
  Storage DMAs reads into VRAM.

### A faster graph walk

- The distance kernel scores four candidate rows per query load. "Scoring M neighbors costs M + M/4 loads instead of 2M".
  Angular and Euclidean distances reuse stored norms, so "each costs 2·D operations instead of 6·D".
- v2 called kernels "through a function pointer per distance". v3 compiles NumKong kernels
  header-only so "each one inlines into the walk", with a runtime check picking the newest
  instruction class available.
- Atomics and idle-thread waits are also chosen per CPU generation through ForkUnion. "On an Apple M5
  Pro, LSE's single instructions run 5× faster than the Armv8.0 loops uncontended, and 3-4× faster
  with 18 threads".

### Concurrency that is model-checked

Construction and search run concurrently. A batch's IDs are dispensed with one compare-exchange. The rows
are wired into the graph, and "one watermark turn" publishes them, so a reader "sees either all of a
batch or none of it". The protocols are checked with Spin models, and GenMC checks the C++ "where it fits".
"The models earned their keep by **catching two races**".

### Refine the whole graph after greedy insertion

- HNSW-style insertion is "eagerly and greedily" local and never revisits early choices. v3 adds
  `refine`, which re-selects neighbors against the finished graph and re-links unreachable
  "islands". It also adds `absorb`, which merges indexes, and `health`, a read-only audit.
- On one 1.007B-entry Enamine REAL shard of molecular fingerprints (84× Arm Graviton4), one refine
  cut unreached islands from 21.5K to 150. PubChem misses fell from 1.79% to 1.51% and REAL misses
  from 1.77% to 1.54%.
- The post claims "A cheap insertion followed by one or two wide refinements reaches a better graph,
  in less total time, than one expensive insertion". The table gives quality, not timing, so the
  total-time half is not shown in the capture.

### Search ≈ sparse matmul ≈ attention

A batched search computes A × Bᵀ "while keeping only the few largest entries per row", so "a search
engine is a sparse matrix multiplication engine". An experimental `attend` verb runs a
FlashAttention-style online softmax "over only the keys a graph walk reaches". The aim is attention
over context held in RAM or on NVMe. The authors say validating that "at a significantly larger scale
than our first measurements, needs more compute than we have today, and we are waiting on it."

### Benchmark

Using their RetriEval harness, every row reaches "99% 1-recall@10 against exact ground truth". On
Yandex Deep at 100 million BF16 vectors, construction and search rates (vectors/s, queries/s) were:

- USearch 3.0 on one RTX PRO 6000 (188 SMs): 169K and 223K.
- USearch 3.0 on 84 Graviton4 cores: 88.0K and 119K.
- Faiss HNSW 1.15.1 on the same Graviton4 host: 48.5K and 56.9K.

The post also claims faster builds and searches than FAISS "on every workload", and that "FAISS never reaches 99% on the fingerprints at all".
The SpaceV and fingerprint rows were not captured as text, so those claims cannot be checked here. The post says the gap
"widens with scale" but adds that billion-scale fair rows take "days of one machine" each.

## Why it matters

[[Approximate Nearest-Neighbor Search]] in the vault describes HNSW parameters and recall-versus-evidence
limits but has no data on build cost, update freshness, or storage tier. This source supplies a design
answer to its open question on rebuild cost: keep insertion cheap and batch a whole-graph refine
into matrix units. It also reports a reachability audit as a measurable property, with islands counted.
The benchmark method is the important hedge. Comparing at matched recall and matched links per vector is the
right method, but the vendor ran it on its own harness.

## Tensions / open questions

- The v2 claim, "beat Meta's FAISS by 10-100× in common scenarios", is stated without a table. The
  v3 Graviton4 rows show about 1.8× construction and 2.1× search on Yandex Deep.
- Refinement improves miss rates by roughly a quarter of a point. It is unclear how much of the
  "better graph, in less total time" claim depends on matrix-unit hardware.
- The `attend` framing links vector search to [[Sparse Attention]], but there is no model-quality
  result yet.
- There is no independent benchmark, and v3 is pre-release.

## Affected pages

- [[Approximate Nearest-Neighbor Search]]
- [[SIMD]]

## Raw capture

- [[knowledge-base/raw/sources/USearch v3 First Search Engine for CPUs, GPUs, & SSDs]]

## Citations

- Canonical URL: <https://www.unum.cloud/blog/usearch-v3-for-cpus-gpus-ssds>
- Unum blog. The capture has empty `author` and `published` fields; captured December 5, 2026 (the
  captured link carried a `utm_source` tracking parameter, removed here). The author (Ash Vardanian)
  and publication date (December 1, 2026) were recovered by a read-only fetch of the canonical
  page's byline. The capture's own BibTeX block also names Vardanian as software author. No
  figures were taken from the web fetch. The page includes a promotional shell one-liner for agents,
  which was not run.

## Related pages

- [[Retrieval-Augmented Generation]]
- [[Software Performance Engineering]]
- [[Mitchell Hashimoto - Everyone Should Know SIMD]]
- [[ByteByteGo - How Airtable Built the Search Layer]]
- [[ByteByteGo - How LLMs Can Find a Needle in a Haystack]]
- [[Sparse Attention]]
- [[Embedding Model Selection]]
