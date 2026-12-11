---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-zhixin-huo-vllm-sleep-whole-gpu
source_title: "vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB"
source_author: "Zhixin Huo (Alibaba Cloud), Nils Matteson (Inferact), NVIDIA Team, Ao Shen (Inferact), Pengrong Xie (SJTU)"
source_url: "https://vllm.ai/blog/2026-12-07-sleep-whole-gpu"
tags:
  - source/summary
  - inference
  - reinforcement-learning
  - gpu-memory
  - vllm
source_ids:
  - src-2026-12-07-zhixin-huo-vllm-sleep-whole-gpu
status: active
---

# vLLM Sleep Now Gives the Trainer the Whole GPU

## Summary

In colocated reinforcement learning, the inference engine and the trainer share the same GPUs. vLLM
"sleeps between rollouts so the trainer can use the GPUs", and "Anything vLLM leaves on a GPU while
asleep is memory the trainer doesn't get." This first-party vLLM blog post was written with NVIDIA and Alibaba Cloud. It
takes one setup, DeepSeek-V4.1-Flash with DP4EP4 on a GB300 node (driver 610), from **16,730 MiB**
on the busiest GPU during a level-1 sleep down to **3 MiB**. "After the first cycle, sleep takes
3–6 s and wake 4–7 s, and accuracy doesn't change."

There are four steps. Release what vLLM owns. Use the CUDA driver to checkpoint each worker's remaining
GPU memory to host RAM. Remove a 128 MiB residue left by NVIDIA's UVM driver. Then extend checkpointing
beyond single-node tensor parallelism. Only part of this is merged. "What runs on main today is
single-node TP without expert parallelism, on driver 610." The DeepSeek DP+EP results need patches
from the authors' fork and open NCCL PRs.

## Key claims

### What the freed memory buys

- A 46B dense model (Qwen3 architecture) was trained with FSDP2 at sequence length 8,192 on the
  same four GPUs. With vLLM holding 16.3 GiB, micro-batch 1 reached 3,041 tokens/s. At 12.6 GiB,
  4.8 GiB, and 3–129 MiB, micro-batch 2 reached 3,235, 3,236, and 3,257. "Micro-batch 2 fits once
  vLLM keeps 12.6 GiB or less, which is worth 6–7%. Freeing more adds under 1%."
- Waking beats restarting. A restart reloads weights (135–175 s) and recaptures 118 CUDA graphs
  (79–118 s, 9 GiB per GPU). After the first cycle a wake takes 2–7 s and keeps the graphs. "the first
  wake with checkpoint took up to 17.1 s."
- On Qwen3-8B with vLLM TP4 and a 4-rank PyTorch trainer, sleep took 1.7 s and wake 2.2–3.0 s.
  vLLM's log-probabilities after each weight sync "matched the trainer's".

### The four steps

1. **Release what vLLM owns (→ 4,887 MiB).** Two fixes free 3,779 MiB on the busiest GPU, "3,410
   MiB of it CUDA contexts that sat on GPU0 only". API servers no longer create CUDA contexts, and host
   weight backups use locked `cudaHostAlloc`.
2. **Checkpoint each worker (4,887 → 3 MiB).** The CUDA driver copies a process's remaining GPU
   memory to host RAM and restores it "at the same addresses, so captured graphs keep working". A
   checkpoint cannot contain "links", meaning anything pointing into another process, GPU or NIC. The
   merged `CUDACheckpointExecutor` (vllm#64186) therefore turns off custom all-reduce, NVLS and
   symmetric memory. The authors instead release links before checkpoint and rebuild them after.
   The remaining 3 MiB (2.5 MiB measured) is UVM driver state that no process owns.
3. **Remove the 128 MiB residue.** It appeared on "24 of 28" GPUs in early runs. Pinned staging cut that
   to "6 of 40". A NUMA memory policy gave "0 of 88 GPUs ... against 5 of 24 without" on low-pressure nodes.
   Loading `nvidia_uvm` with `uvm_disable_sam_migration=1` removed it completely: "3 MiB in all 132
   GPU samples, 33 sleeps on two nodes". That setting needs a module reload, "so vLLM can't do it for you".
4. **Beyond single-node TP.** DP+EP, cross-node IB/RoCE, MNNVL, NVLS, custom all-reduce and
   driver 580 each broke checkpoint differently. An IMEX bug after Restore is fixed in driver r620. On
   610 the fix is an unofficial `LD_PRELOAD` shim. NCCL's dev branch adds
   `ncclCommSuspend(comm, NCCL_SUSPEND_GPU)`. NVLS on driver 580 is "blocked in the driver".

### Accuracy and speed

- On the full 1,319 gsm8k questions, scores "move by about ±0.01–0.02 between runs of the same
  engine, with or without sleep (one standard error is 0.008)". The 200-question runs vary by about
  ±0.04. The authors "read all of these as unchanged".
- Turning off custom all-reduce, which the merged executor requires, "makes TP4 decode 41% slower
  at concurrency 1 (6.02 vs 4.26 ms per token)". Fork patch #220 restores custom all-reduce (5.03
  ms). #239 also keeps the fused all-reduce/mHC kernel, "matching the default (4.20 ms)".
- A second model on main, MiniMax-M3.1-Flash TP4, reached 3 MiB on every GPU with additional PRs.
  Each checkpoint and restore took 0.9–2.0 s per worker, "well inside main's 30 s deadline". A normal
  start took 270–350 s. "Turning off the fused finalize kernel costs 5.8–6.1% output throughput".

### Why the first wake is slow

On Grace, the GPU reads host memory through the CPU's page tables. Kernel reclaim "ages" registered
host memory, and Restore then pays a TLB and SMMU flush for every aged page. In a test program, aging 16 GiB took
Restore "from 0.41 s to 2.43 s". Strict NUMA binding "makes things worse: 8 of 14 strict runs had
a slow first wake, against 0 of 8 with soft binding". Locking memory at startup helps but is not
complete: "2 of 32 runs on four nodes still had a slow first wake".

## Why it matters

[[Agentic Reinforcement Learning]] lists "disaggregated training and inference engines with
separate resource pools" as a common rollout pattern. This source documents the opposite choice,
colocation, and its memory cost. It also shows where the gain levels off. The trainer table's step change came from crossing one
threshold (micro-batch 2 at ≤12.6 GiB). The last 4.8 GiB to near-zero added under 1%. The 3 MiB
headline matters less than the threshold a given trainer needs. For [[Inference Serving Engines]], it is a case where engine state
(CUDA graphs, NCCL communicators, peer mappings) must survive a sleep. Each fast-path feature,
including custom all-reduce, NVLS, and symmetric memory, then becomes a compatibility problem.

## Tensions / open questions

- The 41% decode slowdown applies to what is merged. Only the fork patches restore default speed,
  so main users pay either the speed cost or the GPU memory.
- The results are first-party and come from one hardware family (GB300/Grace) and two driver
  branches. The residue and slow-wake mechanisms are specific to Grace page tables, so transfer to
  x86 hosts is not shown.
- The 200-question gsm8k checks vary by ±0.04, so they can detect only large accuracy changes. The
  stronger evidence is the 1,319-question runs and the log-probability and top-5 token matches.
- "This is an in-place sleep on the same host, not migration." Cross-node NCCL symmetric memory
  "has to stay off".

## Affected pages

- [[Agentic Reinforcement Learning]]
- [[Inference Serving Engines]]
- [[NVIDIA]]

## Raw capture

- [[knowledge-base/raw/sources/vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB]]

## Citations

- Canonical URL: <https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>
- vLLM blog, published December 7, 2026; captured December 9, 2026 (the captured link carried a
  `utm_source` tracking parameter, removed here). The captured byline lists Zhixin Huo (Alibaba
  Cloud), Nils Matteson (Inferact), NVIDIA Team, Ao Shen (Inferact), and Pengrong Xie (SJTU), with
  "(alphabetical order)" attached to the last name in the capture's author field. Figures are
  first-party.

## Related pages

- [[LLM Training Pipeline]]
- [[Mixture of Experts]]
- [[Group Relative Policy Optimization]]
- [[RadixArk - Miles v0.1 Production-Level Post-Training]]
- [[DeepSeek]]
- [[KV Cache]]
