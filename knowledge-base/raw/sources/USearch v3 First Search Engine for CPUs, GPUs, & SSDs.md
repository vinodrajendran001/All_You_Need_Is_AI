---
title: "USearch v3: First Search Engine for CPUs, GPUs, & SSDs"
source: "https://www.unum.cloud/blog/usearch-v3-for-cpus-gpus-ssds?utm_source=tldrnewsletter"
author:
published:
created: 2026-12-05
description: "Friends don't let friends build search on object stores. So we rewrote the search engine inside your favorite databases for the whole memory hierarchy: GPUs to build, RAM to update, SSDs to serve. And one graph walk now runs search, sparse matrix multiplication at supercomputer scale, and, experimentally, attention over billion-token contexts."
tags:
  - "clippings"
---
[USearch](https://github.com/unum-cloud/USearch) v2 ended up inside [ClickHouse](https://clickhouse.com/docs/whats-new/cloud#vector-search-using-vector-similarity-indexes-early-access), [DuckDB](https://duckdb.org/2024/05/03/vector-similarity-search-vss), [YugabyteDB](https://www.yugabyte.com/blog/yugabytedb-vector-indexing-architecture/), TiDB and [ScyllaDB](https://www.scylladb.com/2025/10/08/building-a-low-latency-vector-search-engine/), some AI labs, and government agencies around the globe. It never leaned on BLAS, carried [its own SIMD kernels](https://www.unum.cloud/docs/numkong) for more hardware than almost any library, and beat Meta’s [FAISS](https://github.com/facebookresearch/faiss) by 10-100× in common scenarios. Yet, **compared to v3, the v2 is an absolute toy**.

A big part of modern software still runs on one CPU core at a time. Most of the rest scales poorly, and still believes thread pools and task queues are the same thing… And almost all of it keeps its data in RAM, which is neither the largest pool of memory in your computer, nor the fastest. v3 is **by far the most hardware-friendly software** we have ever written. It still searches vectors on CPUs, NUMA node by NUMA node, but more importantly:

- It **parallelizes** better, from CPU cores to GPUs with thousands of them.
- It **scales** further, onto SSD pools beside RAM and VRAM, up to a trillion vectors on one machine, without glue or networking.
- It **navigates** more, from dense vectors to 3D shapes, string-like sequences, and geospatial data, out of the box.

This post tours our biggest innovations. If you’d rather ask your agent what v3 can do for you, feed it this:

```sh
curl -sL https://www.unum.cloud/docs/usearch/llms.txt | claude -p "Let's learn more about USearch v3!"
```

## Bandwidth Is in GPUs, Scale Is on SSDs, and RAM Has Neither

A modern server is a **hierarchy of memories**, and the CPU is rarely the largest part of it. NVIDIA rates a [DGX B300](https://www.nvidia.com/en-us/data-center/dgx-b300/) at about 14 kW, of which its two Xeon sockets draw 700 W. The rest feeds eight GPUs with 2.3 TB of HBM3e between them, while the largest pools of bytes sit on the NVMe drives. Software that only uses RAM leaves most of that machine idle.

Power ≈ 14.0 kW

Capacity ≈ 35.0 TB

- 8 × B300 · HBM3e 12.8 kW · 2.3 TB
- 2 × Xeon 6776P · DDR5 1.0 kW · 2.0 TB
- 8 × E1.S · NVMe 0.2 kW · 30.7 TB

One DGX B300. Power splits NVIDIA's ≈ 14.0 kW rating by Intel's 350 W TDP per Xeon, ≈ 300 W of DIMMs and ≈ 25 W per drive, so the GPU share includes NVLink switches, NICs and fans.

**Each tier asks for a different program**. CPUs handle irregular, latency-bound work well, but have few cores and modest bandwidth next to the accelerators beside them. GPUs bring tens of thousands of lanes and terabytes per second, but only over their own memory, and a graph walk is the opposite of the dense, regular work they were designed for. SSDs hold orders of magnitude more than either, but turn every hop of a walk into a separate read with tens of microseconds of latency.

USearch v2 picked RAM and stayed there. v3 treats all three as places an index can live, which we call **residencies**, and shards each along the hardware it is made of:

- **RAM** shards follow memory domains, so on a dual-socket server no walk crosses the socket link.
- **VRAM** shards follow devices, one or more per GPU, and never page to the host.
- **NVMe** views follow checkpoint parts, read in place through `io_uring` or [SPDK](https://spdk.io/), without loading the graph into memory.

Sharding partitions the entries rather than replicating the graph, and all three residencies read and write the same [SafeGraphs](https://github.com/safegraphs/SafeGraphs) checkpoints, so a graph built in one opens in any other:

Python · RAM

```python
from usearch import Arena, DenseIndex, DenseMetric, Executor, Scalar

pool = Executor.for_ram()                       # threads pinned to memory domains
index = DenseIndex.init_ram(96, DenseMetric.EUCLIDEAN, Scalar.BF16, connectivity=64)
index.on(pool).insert(keys, vectors)            # one shard per memory domain
index.on(pool).refine()

matches = index.on(pool).search(queries, 10, Arena(pool))
```

Python · VRAM

```python
from usearch import Arena, DenseIndex, DenseMetric, Executor, Scalar

pool = Executor.for_vram(devices=range(8))      # one stream per GPU
index = DenseIndex.init_vram(96, DenseMetric.EUCLIDEAN, Scalar.BF16, connectivity=64, devices=range(8))
index.on(pool).insert(keys, vectors)            # one shard per GPU
index.on(pool).refine()
index.on(pool).save("deep.safegraphs.json")     # one part per shard

matches = index.on(pool).search(queries, 10, Arena(pool))
```

Python · NVMe

```python
from usearch import Arena, DenseIndex, DenseMetric, Executor, Scalar

pool = Executor.for_nvme(paths=["/mnt/nvme0", "/mnt/nvme1"])  # one ring per worker
index = DenseIndex.view_nvme("deep.safegraphs.json", executor=pool)  # read-only, in place

matches = index.on(pool).search(queries, 10, Arena(pool))
```

Rust · RAM

```rust
use usearch::*;

let options = DenseOptions { dimensions: 96, metric: DenseMetric::Euclidean, quantization: Scalar::BF16,
                             connectivity: 64, ..DenseOptions::default() };
let pool = Executor::for_ram(&[], None, 0)?;                       // threads pinned to memory domains
let index = DenseIndex::init_ram(&options, &[])?;
index.on(&pool).insert(&keys, &rows(&vectors, 96)?)?;               // one shard per memory domain
index.on(&pool).refine(DenseRefineConfig::default())?;

let mut arena = Arena::new_in(&pool)?;
let matches = index.on(&pool).search(&rows(&queries, 96)?, 10, &mut arena)?;
```

Rust · VRAM

```rust
use usearch::*;

let options = DenseOptions { dimensions: 96, metric: DenseMetric::Euclidean, quantization: Scalar::BF16,
                             connectivity: 64, ..DenseOptions::default() };
let gpus = [0, 1, 2, 3, 4, 5, 6, 7];
let pool = unsafe { Executor::for_vram(&gpus, None, &[], 0)? };     // one stream per GPU
let index = DenseIndex::init_vram(&options, &gpus)?;
index.on(&pool).insert(&keys, &rows(&vectors, 96)?)?;               // one shard per GPU
index.on(&pool).refine(DenseRefineConfig::default())?;
index.on(&pool).save("deep.safegraphs.json")?;                      // one part per shard

let mut arena = Arena::new_in(&pool)?;
let matches = index.on(&pool).search(&rows(&queries, 96)?, 10, &mut arena)?;
```

Rust · NVMe

```rust
use usearch::*;

let pool = Executor::for_nvme(&["/mnt/nvme0", "/mnt/nvme1"], None, 0)?;  // one ring per worker
let index = DenseIndex::view_nvme("deep.safegraphs.json")?;                // read-only, in place

let mut arena = Arena::new_in(&pool)?;
let matches = index.on(&pool).search(&rows(&queries, 96)?, 10, &mut arena)?;
```

C++ · RAM

```cpp
#include <usearch/dense_index.hpp>
namespace us = unum::usearch;

auto [pool, pool_status, pool_message] = us::executor_t::for_ram();      // threads pinned to memory domains
auto [index, index_status, index_message] = us::dense_index_t::init_ram({
    .metric = usearch_dense_metric_euclidean_k, .quantization = usearch_scalar_bf16_k,
    .dimensions = 96, .connectivity = 64});
index.insert({.count = count, .keys = {keys, sizeof(usearch_key_t)},
              .vectors = {vectors, sizeof(float) * 96, 96, usearch_scalar_f32_k}}, pool); // one shard per memory domain
index.refine({}, pool);

auto [arena, arena_status, arena_message] = us::arena_t::make({.executor = pool.handle()});
auto [matches, status, message] = index.search(
    {.count = queries_count, .queries = {queries, sizeof(float) * 96, 96, usearch_scalar_f32_k}, .wanted = 10},
    arena, pool);
```

C++ · VRAM

```cpp
#include <usearch/dense_index.hpp>
namespace us = unum::usearch;

auto bytes = [](std::string_view text) {
    return usearch_bytes_view_t {reinterpret_cast<usearch_byte_t const*>(text.data()), text.size()};
};
std::int32_t const gpus[] = {0, 1, 2, 3, 4, 5, 6, 7};
usearch_vram_options_t const vram = {.devices = gpus, .devices_count = 8};
auto [pool, pool_status, pool_message] = us::executor_t::for_vram({.vram = vram});  // one stream per GPU
auto [index, index_status, index_message] = us::dense_index_t::init_vram({
    .metric = usearch_dense_metric_euclidean_k, .quantization = usearch_scalar_bf16_k,
    .dimensions = 96, .connectivity = 64, .vram = vram});
index.insert({.count = count, .keys = {keys, sizeof(usearch_key_t)},
              .vectors = {vectors, sizeof(float) * 96, 96, usearch_scalar_f32_k}}, pool); // one shard per GPU
index.refine({}, pool);
index.save({.path = bytes("deep.safegraphs.json")}, pool);                // one part per shard

auto [arena, arena_status, arena_message] = us::arena_t::make({.executor = pool.handle()});
auto [matches, status, message] = index.search(
    {.count = queries_count, .queries = {queries, sizeof(float) * 96, 96, usearch_scalar_f32_k}, .wanted = 10},
    arena, pool);
```

C++ · NVMe

```cpp
#include <usearch/dense_index.hpp>
namespace us = unum::usearch;

auto bytes = [](std::string_view text) {
    return usearch_bytes_view_t {reinterpret_cast<usearch_byte_t const*>(text.data()), text.size()};
};
usearch_bytes_view_t const drives[] = {bytes("/mnt/nvme0"), bytes("/mnt/nvme1")};
usearch_nvme_options_t const nvme = {.paths = drives, .paths_count = 2};
auto [pool, pool_status, pool_message] = us::executor_t::for_nvme({.nvme = nvme});  // one ring per worker
auto [index, index_status, index_message] = us::dense_index_t::view_nvme(
    {.path = bytes("deep.safegraphs.json"), .nvme = nvme}, pool);          // read-only, in place

auto [arena, arena_status, arena_message] = us::arena_t::make({.executor = pool.handle()});
auto [matches, status, message] = index.search(
    {.count = queries_count, .queries = {queries, sizeof(float) * 96, 96, usearch_scalar_f32_k}, .wanted = 10},
    arena, pool);
```

The second handle in every snippet is the **executor**, and it is pinned to a residency just like the index. For RAM it is a pool of threads pinned to memory domains, which overlap many independent walks. For VRAM it is one stream per device, driven by a single host thread, where the warps of a GPU cooperate on the candidates and vector fragments of one walk. For NVMe it is one submission ring per worker, which keeps many walks pending while their reads complete. Every verb names its executor, several indexes can share one, and USearch never starts threads of its own.

**This changes the economics of search**. GPU memory, HBM or GDDR, goes where it matters most: bulk indexing, where thousands of cores build a graph many times faster than the CPUs beside them. RAM takes the work that is irregular or larger than VRAM: incremental updates in small batches, analytics and sampling over the whole collection, and refinements of graphs that outgrow the devices. And large deployments serve from NVMe, reading the same checkpoint in place, without paying for hot memory around the clock.

None of this pays off unless each residency actually **saturates the hardware it runs on**, which is what the rest of the engine is built around.

## Faster Compute: SIMD, Atomics, & Unrolling

We have been **religiously avoiding loop unrolling**, everyone’s favorite first “performance optimization” pull request. Naive unrolling looks great in microbenchmarks, but in reality it bloats the binaries, and in lightweight, memory-bound vector-vector operations it yields no gains. But what if we unrolled the vector math not along the depth of a dot product, but **across independent candidates** coming from random memory locations, saturating the CPU’s load ports with deeply integrated prefetching?

That’s what v3 does on every hop of a walk, scoring one query against four candidates at once:

```cpp
// Simplified from `invoke_scores_` in USearch `include/usearch/dense/ram_metric.hpp` at `840374af`
for (std::size_t dim = 0; dim < dimensions; dim += simd_width) {
    load(query + dim, &query_slice);                          // loaded & upcast once for four lanes
    for (std::size_t lane = 0; lane != 4; ++lane)             // four rows from four random addresses
        load(candidates[lane] + dim, &candidate_slices[lane]);
    for (std::size_t lane = 0; lane != 4; ++lane)
        accumulate(&accumulators[lane], query_slice, candidate_slices[lane]);
    for (std::size_t lane = 0; lane != 4; ++lane)             // the next four rows, at the same depth
        prefetch(next_candidates[lane] + dim);
}
reduce(accumulators, &dot_products);                          // one horizontal reduction for four lanes
distances = from_dot_products(metric, dot_products, query_norm, candidate_norms);
```

Every line of it pays for something:

- The query half of each product is loaded and upcast **four times less often**, so scoring M neighbors costs M + M/4 loads instead of 2M, which matters most for mini-floats like `e4m3` that upcast on every load.
- The horizontal reduction, the most expensive part of a short dot product on x86, is shared by four lanes.
- The next four rows stream in while the current four are scored, and stay out of L1 and L2, which belong to the traversal’s own state.
- Angular and Euclidean distances fall out of the inner product and two norms stored at insertion, so each costs 2·D operations instead of 6·D.

In the real code the lanes unroll through `std::index_sequence`, so one body compiles to both the 1-to-1 and the 1-to-4 kernel, and scans over many queries at once switch to **tiled matrix engines**, like Intel AMX.

SIMD also changed. v2 reached its kernels through a function pointer per distance. v3 compiles [NumKong](https://www.unum.cloud/docs/numkong)’s kernels header-only into every hardware class it targets, so **each one inlines into the walk**, and a runtime check picks the newest class the machine admits.

<table><thead><tr><th rowspan="2">Kernel family</th><th colspan="9">x86</th><th colspan="12">Arm</th><th colspan="5">NVIDIA</th><th colspan="3">AMD</th><th colspan="2">Apple</th></tr><tr><th>haswell</th><th>skylake</th><th>icelake</th><th>alder</th><th>sierra</th><th>genoa</th><th>sapphireamx</th><th>graniteamx</th><th>diamond</th><th>neon</th><th>neonsdot</th><th>neonfhm</th><th>neonbfdot</th><th>neonfp8</th><th>sve</th><th>svehalf</th><th>svesdot</th><th>svebfdot</th><th>sme</th><th>smef64</th><th>smebi32</th><th>ampere</th><th>ada</th><th>hopper</th><th>blackwell</th><th>blackwellrtx</th><th>cdna3</th><th>cdna4</th><th>cdna5</th><th>apple9</th><th>apple10</th></tr></thead><tbody><tr><th>Floats</th></tr><tr><th>Float64</th><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>fallback</td><td>fallback</td><td>fallback</td><td>unavailable</td><td>unavailable</td></tr><tr><th>Float32</th><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>fallback</td><td>fallback</td><td>fallback</td><td>unavailable</td><td>unavailable</td></tr><tr><th>Float16</th><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr><tr><th>BFloat16</th><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr></tbody><tbody><tr><th>Float8, Float6 &#38; Float4</th></tr><tr><th>Float8 E5M2</th><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated vector kernels, matrix units unused</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr><tr><th>Float8 E4M3</th><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated vector kernels, matrix units unused</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr><tr><th>Float6 E3M2</th><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated vector kernels, matrix units unused</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr><tr><th>Float6 E2M3</th><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated vector kernels, matrix units unused</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr><tr><th>Float4 E2M1</th><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>fallback</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated vector kernels, matrix units unused</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td></tr></tbody><tbody><tr><th>Integers &#38; binary</th></tr><tr><th>Int8</th><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>fallback</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>fallback</td><td>dedicated</td></tr><tr><th>UInt8</th><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>fallback</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>fallback</td><td>dedicated</td></tr><tr><th>Int4</th><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>fallback</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>fallback</td><td>dedicated</td></tr><tr><th>UInt4</th><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>fallback</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>older tier</td><td>dedicated</td><td>dedicated</td><td>dedicated</td><td>fallback</td><td>dedicated</td></tr><tr><th>UInt1</th><td>dedicated</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>older tier</td><td>dedicated</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td><td>unavailable</td></tr></tbody></table>

- Dedicated kernels, on tile or matrix units too where the chip has them
- Dedicated vector kernels; the chip’s tile or matrix units unused
- Reuses an older tier to its left
- Portable fallback
- Unavailable

Dot-product kernels by stored type and NumKong tier, merged from the vector and matrix dispatch lists; GPU columns count a vendor's generic kernel as the portable fallback.

Beyond SIMD, we also multi-version the “atomics” and the “waiters”. The kit a walk runs under carries the atomics that publish new nodes and the instructions idle threads wait on, each picked per CPU generation through [ForkUnion](https://www.unum.cloud/docs/forkunion). The rules behind them are simple to state and hard to follow: **mutexes are avoided like the plague**, **compare-and-swap is treated as expensive**, and as much logic as possible becomes single read-modify-writes that cannot fail. An insertion claims capacity with one fetch-sub and storage with one fetch-add, hands out a whole batch of identities in one step, and publishes by advancing a watermark, while ForkUnion’s fork-join dispatches a parallel loop without a single compare-and-swap.

What’s left is making each of those **one instruction on every CPU**. Arm’s LSE replaces exclusive load-store loops with single `ldadd`, `cas` and `swp` instructions, x86 adds `cmpccxadd` for conditional adds and RAO-INT’s `aadd`, which executes at the shared cache instead of pulling the line, and RISC-V brings its `amo` forms and `amocas`. Idle workers sleep on `tpause`, `wfe`, `wfet` or `wrs` instead of spinning, so a waiting executor burns neither power nor a sibling hyper-thread’s cycles. Here is what each CPU generation executes for the operations the index relies on:

Scroll horizontally to explore →

<table><thead><tr><th rowspan="2">Operation</th><th colspan="2">x86</th><th colspan="2">Arm</th><th colspan="2">RISC-V</th></tr><tr><th>x86-64</th><th>+ RAO-INT</th><th>v8.0</th><th>v8.1+</th><th>RV64A</th><th>+ Zacas</th></tr></thead><tbody><tr><th>Fetch-add</th><td><code>lock xadd</code></td><td><code>lock xadd</code></td><td><code>ldaxr · add · stlxr</code> ↺</td><td><code>ldaddal</code></td><td><code>amoadd.d.aqrl</code></td><td><code>amoadd.d.aqrl</code></td></tr><tr><th>Add, no result</th><td><code>lock add</code></td><td><code>aadd</code></td><td><code>ldaxr · add · stlxr</code> ↺</td><td><code>staddl</code></td><td><code>amoadd.d x0</code></td><td><code>amoadd.d x0</code></td></tr><tr><th>Compare-swap</th><td><code>lock cmpxchg</code></td><td><code>lock cmpxchg</code></td><td><code>ldaxr · cmp · stlxr</code> ↺</td><td><code>casal</code></td><td><code>lr.d · sc.d</code> ↺</td><td><code>amocas.d</code></td></tr><tr><th>Add if at most</th><td><code>mov · lock cmpxchg</code> ↺</td><td><code>cmpccxadd</code></td><td><code>ldaxr · cmp · stlxr</code> ↺</td><td><code>ldar · casal</code> ↺</td><td><code>lr.d · sc.d</code> ↺</td><td><code>ld · amocas.d</code> ↺</td></tr><tr><th>Acquiring load</th><td><code>mov</code></td><td><code>mov</code></td><td><code>ldar</code></td><td><code>ldapr</code></td><td><code>ld · fence</code></td><td><code>ld · fence</code></td></tr><tr><th>Wait for a store</th><td><code>pause</code> ↺</td><td><code>umonitor · umwait</code></td><td><code>ldaxr · wfe</code></td><td><code>wfet</code></td><td><code>pause</code> ↺</td><td><code>lr · wrs.sto</code></td></tr></tbody></table>

The instructions ForkUnion emits for the operations the index's counters, flags and waits use, picked per CPU generation at runtime. The newer columns add CMPccXADD, RAO-INT and WAITPKG on x86, LSE, RCpc and WFxT on Arm, and Zacas and Zawrs on RISC-V; ↺ marks a retry loop. On an Apple M5 Pro, LSE's single instructions run 5× faster than the Armv8.0 loops uncontended, and 3-4× faster with 18 threads on one word.

The standard libraries of C++, Rust and Zig **expose none of this**. Their `atomic_ref` lowers to whatever the translation unit’s target flags allow, which in a portable binary means the oldest instruction the build supports.

## Faster I/O: SPDK, GPUDirect Storage, & io\_uring

For most of the history of databases, the operating system sat between the application and the drive, and it could afford to. A spinning disk took milliseconds per read, so a few microseconds of system calls, interrupts and copies disappeared in the noise. NVMe changed that arithmetic in the second half of the 2010s: once one SSD answered hundreds of thousands of random reads per second, **the software around each read became the bottleneck**. Two projects set out to remove it from opposite ends. Intel’s [SPDK](https://spdk.io/), open-sourced in 2015, moved the NVMe driver into user space and polls the device directly, skipping the kernel altogether. NVIDIA’s [GPUDirect Storage](https://developer.nvidia.com/gpudirect-storage), introduced in 2019, kept the kernel but let the drive write straight into GPU memory, so analytics on the GPU stopped bouncing every byte through the host.

<svg role="img" aria-label="Five routes from the application. libc passes userspace buffers, the page cache and the block I/O layer; mmap joins at the page cache; io_uring with O_DIRECT and GPUDirect Storage both reach the block layer and the kernel NVMe driver; SPDK reaches the NVMe device from user space. For GPUDirect Storage the device writes by peer-to-peer DMA into VRAM." viewBox="-1 -1 1024 256"><g style="--order: 0;"><path pathLength="1" d="M 54.9 110 C 64.9 204 124.4 234 200.4 234" fill="none" stroke="currentColor"></path><path d="M 193.4 229 l 7 5 l -7 5" fill="none" stroke="currentColor"></path></g><g style="--order: 1;"><path pathLength="1" d="M 361 234 C 421 234 451 172 507 172" fill="none" stroke="currentColor"></path><path d="M 500 167 l 7 5 l -7 5" fill="none" stroke="currentColor"></path></g><g style="--order: 2;"><path pathLength="1" d="M 85.8 110 C 95.8 160 149.8 160 507 160" fill="none" stroke="currentColor"></path><path d="M 500 155 l 7 5 l -7 5" fill="none" stroke="currentColor"></path></g><g style="--order: 3;"><path pathLength="1" d="M 613 166 C 643 166 765.46 166 765.46 114" fill="none" stroke="currentColor"></path><path d="M 760.46 121 l 5 -7 l 5 7" fill="none" stroke="currentColor"></path></g><g style="--order: 4;"><path pathLength="1" d="M 109.8 100 C 129.8 100 129.8 114 149.8 114 H 650.96 C 670.96 114 670.96 100 690.96 100" fill="none" stroke="currentColor"></path><path d="M 683.96 95 l 7 5 l -7 5" fill="none" stroke="currentColor"></path></g><g style="--order: 5;"><path pathLength="1" d="M 109.8 84 C 129.8 84 129.8 70 149.8 70 H 650.96 C 670.96 70 670.96 84 690.96 84" fill="none" stroke="currentColor"></path><path d="M 683.96 79 l 7 5 l -7 5" fill="none" stroke="currentColor"></path></g><g style="--order: 6;"><path pathLength="1" d="M 835.96 92 C 855.96 92 967.1 92 967.1 40" fill="none" stroke="currentColor"></path><path d="M 962.1 47 l 5 -7 l 5 7" fill="none" stroke="currentColor"></path></g><g style="--order: 7;"><path pathLength="1" d="M 54.9 74 C 70.9 18 114.9 18 164.9 18 H 908.2" fill="none" stroke="currentColor"></path><path d="M 901.2 13 l 7 5 l -7 5" fill="none" stroke="currentColor"></path></g><g><rect rx="8" height="36" x="0" y="74" width="109.8" fill="none" stroke="currentColor"></rect><text x="54.9" y="97" fill="currentColor">Application</text></g> <g><rect rx="8" height="36" x="204.4" y="216" width="156.6" fill="none" stroke="currentColor"></rect><text x="282.7" y="239" fill="currentColor">Userspace buffers</text></g> <g><rect rx="8" height="36" x="511" y="148" width="102" fill="none" stroke="currentColor"></rect><text x="562" y="171" fill="currentColor">Page cache</text></g> <g><rect rx="8" height="36" x="694.96" y="74" width="141" fill="none" stroke="currentColor"></rect><text x="765.46" y="97" fill="currentColor">Block I/O layer</text></g> <g><rect rx="8" height="36" x="912.2" y="0" width="109.8" fill="none" stroke="currentColor"></rect><text x="967.1" y="23" fill="currentColor">NVMe device</text></g> <g><rect height="28" rx="14" x="77.30000000000001" y="193.25" width="51.2" fill="none" stroke="currentColor"></rect><text x="102.9" y="211.25" fill="currentColor">libc</text></g> <g><rect height="28" rx="14" x="115.28840960000002" y="136.24440000000004" width="51.2" fill="none" stroke="currentColor"></rect><text x="140.88840960000002" y="154.24440000000004" fill="currentColor">mmap</text></g> <g><rect height="28" rx="14" x="318.28" y="100" width="168.2" fill="none" stroke="currentColor"></rect><text x="402.38" y="118" fill="currentColor">io_uring + O_DIRECT</text></g> <g><rect height="28" rx="14" x="512.95" y="4" width="51.2" fill="none" stroke="currentColor"></rect><text x="538.5500000000001" y="22" fill="currentColor">SPDK</text></g> <g><rect height="28" rx="14" x="326.08" y="56" width="152.6" fill="none" stroke="currentColor"></rect><text x="402.38" y="74" fill="currentColor">GPUDirect Storage</text></g></svg>

Each call from the application enters the stack at the layer below it

1. Application
2. libc
3. Userspace buffers
4. mmap
5. Page cache
6. io\_uring + O\_DIRECTGPUDirect Storage
7. Block I/O layer
8. SPDK
9. NVMe device

Every layer between the application and the drive is another copy, lock or context switch. io\_uring with O\_DIRECT stops at the block layer. GPUDirect Storage skips host memory, not the kernel: the drive DMAs reads into VRAM. SPDK skips the kernel, not host memory.

The NVMe residency treats these as **interchangeable engines** under one walk. The walk itself is a pure state machine that emits reads and consumes completions, and the executor pumps them through whichever engine the machine allows: blocking `pread` as the portable reference, Linux AIO where cloud images block `io_uring`, `io_uring` over registered buffers or as NVMe passthrough, I/O Rings on Windows, or SPDK. GPUDirect Storage, in turn, moves checkpoints between the drives and the GPUs without a stop in host memory.

All of these paths read and write the same files. v3 saves its graphs as [SafeGraphs](https://github.com/safegraphs/SafeGraphs), a format we maintain as its own project, **the SafeTensors of graphs**. A checkpoint holds keys, values and neighbor lists, and nothing about how the graph was built or how it will be searched, either as one memory-mappable `.safegraphs` monolith or as a `.safegraphs.json` manifest over one file per shard. So whether a graph was built on eight GPUs, refined in RAM, or will be served from a rack of SSDs, it travels as **the same documented bytes**, readable by tools that never link USearch, and designed from the start as an exchange layer between NSW, CAGRA and similar graph indexes.

## From C99 to Mojo 1.2, One Shared Library Behind Every SDK

In v2, every binding was its own port of the C++ templates. In v3, the [C interface](https://www.unum.cloud/docs/usearch/c) is the one place types are erased, and every binding, Python included, links the same pre-instantiated shared library. That interface follows one convention throughout: **every verb takes a single argument struct named after it**, so `usearch_dense_search` takes a `usearch_dense_search_t`, and every struct opens in the same order, with the handle, the `executor`, the `outcome` and the `completion` first, then the inputs, the outputs and the `arena` they land in, and last the knobs. With C99’s [designated initializers](https://en.cppreference.com/w/c/language/struct_initialization), a call names only the fields it sets, and everything else takes its zero default:

```c
// Adapted from USearch `c/README.md` at `840374af`
// Two independent shards, each with its own executor & arena, e.g. one per NUMA node
usearch_matches_view_t matches[2];
usearch_outcome_t outcomes[2] = {{0}};
for (size_t shard = 0; shard != 2; ++shard) // submit both searches, neither blocks
    usearch_dense_search(&(usearch_dense_search_t) {
        .index = shards[shard], .executor = executors[shard], .outcome = &outcomes[shard],
        .completion = usearch_completion_deferred_k, .count = 32,
        .queries = {queries, 128 * sizeof(float), 128, usearch_scalar_f32_k},
        .matches = &matches[shard], .arena = arenas[shard], .wanted = 10});
while (usearch_outcome_status(&outcomes[0]) == usearch_status_deferred_k ||
       usearch_outcome_status(&outcomes[1]) == usearch_status_deferred_k)
    do_other_work(); // polling alone finishes both, each on its own node
merge_by_distance(&matches[0], &matches[1], 10); // the application's own join, in one place
```

The same convention settles asynchrony, so **no verb has an asynchronous twin**. A call blocks by default, or, marked deferred, returns once submitted, the way an [`io_uring`](https://man7.org/linux/man-pages/man7/io_uring.7.html) entry does, and finishes on its executor without allocating or queueing. `usearch_outcome_status` polls the result and `usearch_outcome_wait` blocks on an atomic wait, and those two calls are all a binding needs beneath its own futures, promises or coroutines.

[Rust](https://www.unum.cloud/docs/usearch/rust) and [Mojo](https://www.modular.com/mojo) get a disproportionate share of the new software spanning CPUs and GPUs, and Mojo is now a **first-party integration point** for us. Every Unum engine ships a Mojo SDK, [USearch](https://www.unum.cloud/docs/usearch/mojo), [UStore](https://www.unum.cloud/docs/ustore/mojo), [UForm](https://www.unum.cloud/docs/uform/mojo) and [UCall](https://www.unum.cloud/docs/ucall/mojo) alike, each opening the stable C API through `dlopen`, so a consumer needs no linker flags. Since no SDK compiles a kernel, their build pipelines are independent of the engine’s, which ships as one shared library per platform.

That library builds two ways. A **multiversioned** build, the default for every package, compiles each CPU class above an `-march` floor and picks the best one at runtime, while a **monoversioned** build, `USEARCH_MULTIVERSIONED=OFF` with `USEARCH_MARCH=native`, compiles exactly one class for one machine. Both export the same C ABI, so an application built around one runs unchanged against the other.

## Search During Updates with Atomic Guarantees & without Mutexes

Few search indexes offer database-grade guarantees, and the protocol behind ours is the part of v3 we rewrote the most times. Construction and search run at once: every node’s neighbor list carries that node’s own lock in its leading slot, so locks never share a cache line, and the rest of the bookkeeping is a handful of atomic counters. `remaining_capacity_` is what a batch claims storage against, `last_allocated_id_` marks the rows that physically exist, `next_dispensed_id_` hands out identities, and `last_visible_id_` is the **publication watermark**, below which every node is fully wired.

<svg role="img" aria-label="IDs below the watermark are published. Batch A, dispensed first, is still being wired; batch B, dispensed after it, is already wired but waits. The first turn moves the watermark past A, the second past B, so readers see each batch whole." viewBox="-1 -1 1024 98"><rect rx="4" y="30" height="30" x="3" width="334.66666666666663" fill="none" stroke="currentColor"></rect><text y="49" x="170.33333333333331" fill="currentColor">published</text> <rect rx="4" y="30" height="30" x="343.66666666666663" width="249.5000000000001" fill="none" stroke="currentColor"></rect><text y="49" x="468.4166666666667" fill="currentColor">A · being wired</text> <rect rx="4" y="30" height="30" x="599.1666666666667" width="164.33333333333326" fill="none" stroke="currentColor"></rect><text y="49" x="681.3333333333334" fill="currentColor">B · wired, waits</text> <rect rx="4" y="30" height="30" x="769.5" width="249.5" fill="none" stroke="currentColor"></rect><text y="49" x="894.25" fill="currentColor">allocated, free</text> <text y="22" x="337.66666666666663" fill="currentColor">last_visible_id_</text> <text y="22" x="763.5" fill="currentColor">next_dispensed_id_</text> <text y="22" x="1019" fill="currentColor">last_allocated_id_</text> <line y1="74" y2="74" x1="343.66666666666663" x2="587.1666666666667" stroke="currentColor" stroke-opacity="0.2"></line><path d="M 593.1666666666667 74 L 585.1666666666667 70 L 585.1666666666667 78 Z" fill="none"></path><text y="92" x="468.4166666666667" fill="currentColor">turn 1 · A</text> <line y1="74" y2="74" x1="599.1666666666667" x2="757.5" stroke="currentColor" stroke-opacity="0.2"></line><path d="M 763.5 74 L 755.5 70 L 755.5 78 Z" fill="none"></path><text y="92" x="681.3333333333334" fill="currentColor">turn 2 · B</text></svg>

Simplified from the publication protocol of USearch's dense RAM index at 840374af, which Spin checks as watermark\_turn.pml and dense\_ram\_index\_batches.pml.

**A batch publishes whole**. One compare-exchange dispenses its rows’ IDs as one range, the rows are wired against the graph, and one watermark turn files their keys and makes all of them visible at once. Turns run in the order IDs were dispensed, never in the order wiring finished, so a reader never steps onto a half-wired node, and sees either all of a batch or none of it.

What users get from this is **two-phase insertion**. Every step that can fail, the capacity claim, scratch allocation and key translation, happens before the first identity is dispensed, and after that nothing can fail, so a rejected batch publishes nothing. That makes the index a safe half of a transaction: [UStore](https://www.unum.cloud/engines/ustore) stages and validates the documents, USearch links their vectors, and readers filter candidates to committed keys during the walk, so a hit never arrives without its document.

None of this rests on reasoning alone: every protocol above is **model-checked**. The [verification folder](https://github.com/unum-cloud/USearch/blob/main/verification/README.md) holds the [Spin](https://spinroot.com/) models, from the watermark turn and the capacity counters to the sharded commits and the NVMe rings, and [GenMC](https://github.com/MPI-SWS/genmc) checks the C++ itself against the real headers where it fits. The models earned their keep by **catching two races**: a refinement sweep must count with `fetch_add`, since a relaxed add is posted under RAO-INT and can pass the executor’s await in flight, and a turn’s waiters must re-read the watermark after arming, or the store that ends the turn can slip past them.

## Add Greedily, Then Refine the Whole Graph

v2 built its graph the way HNSW does: **eagerly and greedily**, one insertion at a time, each node choosing its neighbors from the graph as it stood at that moment and never revisiting them. Nothing ever looked at the index as a whole, to ask whether every node was still reachable, or whether the earliest nodes kept the neighbors they had picked from a nearly empty graph.

v3 keeps insertion online and cheap, and adds **macro-level operations** that judge the graph as a whole. `refine` re-selects neighbors for entries already in the graph against the finished graph, then closes with a reachability audit that re-links any island no search reaches. `absorb` folds donor indexes into one, re-selecting only the entries along the new seams, and `health` runs the same audit read-only.

A refinement improves the graph in two ways a single search never sees. It restores **reachability**: greedy insertion strands some entries in islands no walk from the landmarks can enter, and the audit finds and re-links every one of them. And it improves **navigability**: entries re-select neighbors against the finished graph, so walks take fewer wrong turns and recall rises at the same search effort.

Here is what one refine round does to a billion-entry graph of molecular fingerprints:

Unreached islands count PubChem misses % REAL misses %

Enamine REAL, one shard 1.007B fingerprints Inserted84× Arm Graviton4 21.5K 1.79 1.77 After one refine84× Arm Graviton4 150 1.51 1.54

Islands are the unreached groups a refine round audits as it opens and closes · misses are the queries whose true nearest neighbor is absent from the top 10, at search expansion 512 against exact Hamming top-10, ties counted, for 2,000 held-out PubChem molecules and 2,000 REAL probes · 84× Arm Graviton4

A cheap insertion followed by one or two wide refinements reaches a better graph, in less total time, than one expensive insertion, and the difference in kind matters as much as the difference in quality. Nothing waits on a refinement’s answers, so it can afford kernels a search cannot: seeing many nodes at once, it batches its distance work into tiles for the **matrix units of modern chips**, AMX on Intel, SME on Arm and tensor cores on GPUs, instead of scoring one pair at a time. And on the NVMe residency, where parts are immutable, a refinement writes new parts from old ones in target order, turning a walk’s random reads into near-sequential scans of the neighbor columns, which drives serve at full bandwidth.

## Vector Search ≈ Sparse Matrix Multiplication ≈ FlashAttention

Underneath, every vector search engine solves **maximum inner product search**. Batch the queries into $A$ and the stored rows into $B$, and a search computes $A \times B^T$ while keeping only the few largest entries per row, so a search engine is a sparse matrix multiplication engine, and the question is which part of the product it gets to skip.

A product can be **sparse along three axes**: along $M$, when only some queries need answers, along $N$, when each query needs only its best-scoring rows, which is exactly what a graph walk finds, and along $K$, when vectors carry few non-zero coordinates, as learned sparse retrieval does. Machine learning has been converging on the same picture from the other side:

Dense GEMM

100%

2:4 structured

50%

Mixture-of-Experts

top-2 ≈ 12.5%

Sparse attention

~2% of keys

Proximity graph

O(log N) hops

The same product, skipped along different axes, from every cell of a dense GEMM to the few a graph walk reaches.

USearch covers $M$ and $N$ **out of the box**, through `search`, `multiply` and `maxsim`, and pro users can add $K$ through the [`basic/` templates](https://github.com/unum-cloud/USearch/tree/main/include/usearch/basic), scoring any payload with a metric of their own.

**Attention** is the same product with a softmax in the middle. [FlashAttention](https://arxiv.org/abs/2205.14135) made it tractable on GPUs by never storing the score matrix, keeping per query only a running maximum $m$, a sum of exponentials $l$ and a partial output $o$, and folding in each key with score $s$ and value $v$:

$$
m' = \max(m, s), \quad l' = l \cdot e^{m - m'} + e^{s - m'}, \quad o' = \frac{l \cdot e^{m - m'} \cdot o + e^{s - m'} \cdot v}{l'}
$$

`attend` runs this **online softmax** over only the keys a graph walk reaches, since softmax weights decay exponentially with the score and the keys a walk skips carry almost nothing. Its state $(m, l, o)$, the **carry**, also merges partial results exactly, so a dense window of recent tokens and a graph over everything before it combine into one output.

We are exploring how to make this part of [UForm](https://www.unum.cloud/engines/uform), our neural network project, so that a model attends over a context held in **external memory**, in RAM or on NVMe, far beyond what fits in its accelerators. Validating that experimentally, at a significantly larger scale than our first measurements, needs more compute than we have today, and we are waiting on it.

## The New State of the Art in Every Residency

We benchmark USearch with [RetriEval](https://github.com/ashvardanian/RetriEval), a harness that drives USearch, FAISS, cuVS and standalone databases through one interface, and compares engines only at **matched recall**. Every row below reaches 99% 1-recall@10 against exact ground truth, on the same host for every pair it compares. At 100 million vectors, where in-memory graphs start to strain one machine, the comparison spans three workloads, from Yandex Deep embeddings in BFloat16 through Microsoft SpaceV in Int8 to binary molecular fingerprints in UInt1:

Construction vectors/s Search queries/s

Yandex Deep 96 dimensions · BFloat16 USearch 3.0188× NVIDIA SM120 169K 223K USearch 3.084× Arm Graviton4 88.0K 119K Faiss HNSW 1.15.184× Arm Graviton4 48.5K 56.9K

1-recall@10 ≥ 0.990 · N× counts the cores or GPU multiprocessors a run used · pairs on one host give both engines 64 edges per vector

On the same Graviton4 host, USearch builds and searches **faster than FAISS on every workload**, and FAISS never reaches 99% on the fingerprints at all. The rows marked 188× NVIDIA SM120 are a single RTX PRO 6000, whose 188 streaming multiprocessors build the same graphs faster still. And the gap **widens with scale**: as graphs grow to billions of entries and beyond, the distance between USearch and the alternatives grows rather than shrinks.

Rows at larger scales take far longer to earn than the builds themselves. A fair row needs each engine’s **whole recall curve**, swept over search breadth on one saved graph, so the two are read at the same recall rather than at the same knob, and it needs their **memory matched**, with as many links per vector on both sides, because a graph allowed more links buys its recall with RAM. At a billion vectors, every point on those curves is a build of many hours, after exact ground truth that has to be computed first, so each fair comparison takes days of one machine.

## Try It Yourself

USearch v3 hasn’t reached the package registries yet, so `pip install usearch` and its siblings on crates.io and npm still bring v2. The release candidates live in the [repository](https://github.com/unum-cloud/USearch), where you can build them and experiment with dense vectors and the **other modalities** alike, with every residency, verb and binding above documented in the [docs](https://www.unum.cloud/docs/usearch). The fastest way to see what it does for your data is to hand those docs to your coding agent, with the commands right below this article, and let it **explore, validate and benchmark** on your own workload.

Before we fold the release candidates into the final release, we want to hear what they do on your hardware and your data. Come to our [Discord](https://discord.com/invite/4mxGrenbNt) to **discuss and report your findings**, the wins and the regressions alike, and stay tuned for the next wave of articles, which cover those other modalities one by one.

To cite USearch:

```bibtex
@software{Vardanian_USearch,
  author = {Vardanian, Ash},
  title = {{USearch: One Proximity Graph for Search, Sparse Products \& Attention across RAM, VRAM \& NVMe}},
  doi = {10.5281/zenodo.7949415},
  url = {https://github.com/unum-cloud/USearch},
  license = {Apache-2.0}
}
```