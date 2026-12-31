---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-25-deepseek-3fs
source_title: "deepseek-ai/3FS: A high-performance distributed file system designed to address the challenges of AI training and inference workloads."
source_author: "DeepSeek"
source_url: "https://github.com/deepseek-ai/3FS"
tags:
  - source/summary
  - storage
  - kv-cache
  - distributed-systems
  - deepseek
source_ids:
  - src-2026-12-25-deepseek-3fs
status: active
---

# DeepSeek - Fire-Flyer File System 3FS

## Summary

This is a first-party project README: the `vnext` branch of the `deepseek-ai/3FS` repository on
GitHub. The claimant is [[DeepSeek]], which publishes the code and reports figures from its own
clusters ("In our production LLM serving deployment"). No outside party measured anything.

The Fire-Flyer File System (3FS) is "a high-performance distributed file system designed to address
the challenges of AI training and inference workloads". It "leverages modern SSDs and RDMA networks to
provide a shared storage layer". The README covers four things:

- the design;
- two production measurements, one from a training-side cluster and one from a dedicated KV cache
  instance;
- build and deployment instructions;
- the MIT license.

The branch note matters for inference. Compared with `main`, `vnext` "adds erasure coding (EC) support
and a dedicated KVCache client". "Whereas KVCache was previously stored as regular files, the new
client accesses the storage service directly via its chunk API."

## Key claims

### Design

- **Disaggregated architecture.** 3FS "Combines the throughput of thousands of SSDs and the network
  bandwidth of hundreds of storage nodes, enabling applications to access storage resources in a
  locality-oblivious manner."
- **Strong consistency** through Chain Replication with Apportioned Queries (CRAQ), "making application
  code simple and easy to reason about".
- **Metadata.** Stateless metadata services are "backed by a transactional key-value store (e.g.,
  FoundationDB)". The interface is the ordinary file interface, so "There is no need to learn a new
  storage API."
- **I/O interfaces.** FUSE and USRBIO (user-space ring-based I/O), plus native filesystem and blob
  clients "for applications that need direct access without a FUSE mount".

### Workloads named

- Data preparation.
- Dataloaders: 3FS "Eliminates the need for prefetching or shuffling datasets by enabling random access
  to training samples across compute nodes."
- High-throughput parallel checkpointing.
- KVCache for inference: "a cost-effective alternative to DRAM-based caching, offering high throughput
  and significantly larger capacity".

### Training-side cluster, one day

- A 240-node production cluster, measured while post-training and evaluation jobs ran concurrently.
- Each storage node has "a 96-core CPU, 12×96GB DDR5 6400 MHz RAM, 20×30.72TB PCIe 5.0×4 SSDs, and
  2×400Gbps RDMA NICs".
- Aggregate read bandwidth averages **0.96 TiB/s**, peaking at **4.67 TiB/s**. Write bandwidth averages
  **0.25 TiB/s**, peaking at **3.23 TiB/s**.
- "every 20 minutes, write bandwidth bursts to around 3 TiB/s for about 6 seconds during checkpoint
  writes".

### KV cache instance

- "a dedicated 300-node 3FS instance stores ~100 PiB of KVCache".
- Over one day it sustains an average aggregate read bandwidth of **6.3 TiB/s** (peak **10.8 TiB/s**).
  Average write bandwidth is **530 GiB/s** (peak **858 GiB/s**), "with a 14.7 ms median read latency
  per request".
- Hit rates average "~95.0% for DeepSeek-V4-Flash and 97.6% for DeepSeek-V4-Pro". The TTLs are
  "day-level TTLs (at least 2.7 days for API and 7.7 days for chatbot) across a full week".
- The accompanying chart is titled "KVCache hit rate and observed TTL lower bound over one week".

### Building and running it

- Target hosts need SSE4.2 and AVX2 on x86_64, or ARMv8-A with LSE on ARM64.
- A full `RelWithDebInfo` build with tests needs "roughly 32 GiB of RAM and 60 GiB of free disk space".
- FoundationDB is not in the component images. It is pinned to `7.1.11` on x86_64 and `7.3.68` on
  ARM64.
- Binaries built with different `std::shuffle` implementations "may be incompatible", so
  `HF3FS_SHUFFLE_METHOD` must match across a cluster's builds.
- A KVCache demo writes and reads values "with chain replication and erasure coding".

## Why it matters

The vault's [[DeepSeek]] page says it "holds no first-party DeepSeek technical document". Its KV cache
material arrived secondhand. [[Eric Zhang - Inference Routing]] says DeepSeek's DeepInfer engine "is
known to solely keep KV cache in 3FS". [[Mehul Gupta - What is DeepSeek DeepInfer]] reports that the
released DeepInfer repository lacks a complete KV cache system.

This README is DeepSeek's own account of the storage side. It describes a production serving
deployment whose KV cache lives on a 300-node SSD file system, sized in petabytes and holding entries
for days. It also publishes the client that talks to that tier.

## Tensions / open questions

- The README never mentions DeepInfer. It confirms 3FS as a KV cache store in "our production LLM
  serving deployment", but not that DeepInfer is that engine, nor that the cache lives "solely" in 3FS.
  "alternative to DRAM-based caching" is suggestive, not a statement that no DRAM tier exists.
- The KV Cache page reconciles Zhang and Gupta with the reading that "the 3FS cache layer is
  unreleased". The storage-side KVCache client is now public on `vnext`. Whether the engine-side cache
  management that Gupta found missing is also public is not shown.
- The hit rate is not defined (token or request level). The TTL figures are a lower bound. The models
  are DeepSeek-V4-Flash and V4-Pro, not the V4.1 checkpoints other vault sources discuss.
- "cost-effective" comes with no cost figure. The 14.7 ms latency is a median with no tail figure.
  Hardware is specified only for the 240-node cluster, not the 300-node KV instance.
- All figures are self-reported over one day or one week. The linked paper PDF was not captured.

## Affected pages

- [[KV Cache]]
- [[DeepSeek]]
- [[ML Systems at Scale]]

## Raw capture

- [[knowledge-base/raw/sources/deepseek-ai3FS A high-performance distributed file system designed to address the challenges of AI training and inference workloads]]

## Citations

- Source URL: <https://github.com/deepseek-ai/3FS> (the captured link carried a `utm_source` tracking
  parameter, removed here). The README shown is the `vnext` branch, per its own note and its links.
- Attribution: the capture has no author field. The repository belongs to the `deepseek-ai` GitHub
  organisation, and the text speaks of "our production LLM serving deployment" serving DeepSeek models.
  It is therefore attributed to DeepSeek as an organisation; no individual is named.
- Date: the capture has no publication date and the URL carries none. The source ID uses the capture
  `created` date, December 25, 2026. The README describes the branch's state on that date, not a
  release date.

## Related pages

- [[KV Cache]]
- [[DeepSeek]]
- [[ML Systems at Scale]]
- [[Inference Serving Engines]]
- [[Eric Zhang - Inference Routing]]
- [[Mehul Gupta - What is DeepSeek DeepInfer]]
- [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]
- [[Alpha Signal - How DeepSeek Made a Bigger Model Cheaper to Run]]
- [[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]]
