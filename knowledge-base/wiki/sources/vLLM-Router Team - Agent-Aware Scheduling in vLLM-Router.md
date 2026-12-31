---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-28-vllm-router-agent-aware-scheduling
source_title: "From Requests to Programs: Agent-Aware Scheduling in vLLM-Router"
source_author: "vLLM-Router Team"
source_url: "https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling"
tags:
  - source/summary
  - inference
  - serving
  - kv-cache
  - agents
  - scheduling
source_ids:
  - src-2026-12-28-vllm-router-agent-aware-scheduling
status: active
---

# vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router

## Summary

This is a first-party engineering post on the vLLM blog, bylined "vLLM-Router Team". The claimants
are the router's developers. They built the scheduler, chose the baselines and ran the benchmarks.
The post does not report an independent reproduction.

The post opens with a question: "With a 95% prefix cache hit rate, why would a request still spend
nearly 20 seconds in a queue?" A coding agent's later turns return to the replica that holds their
KV cache. When several sessions come back to the same replica after their tools finish, "every
request can hit the cache and still have to queue there while other replicas have compute to
spare". vLLM-Router's answer is to schedule "entire multi-turn programs as well as individual
requests", combining four mechanisms:

- a two-level tokenizer cache;
- Agent-Aware admission control at the level of a "Program";
- KV-aware load balancing;
- session affinity.

The headline run replays [[SemiAnalysis]]'s AgentX Full trace on 16 NVIDIA H20-3e GPUs with 128
concurrent sessions and colocated prefill and decode. The prefix cache hit rate was "about 95%" for
both the 0.1.15 release and the experimental build. With 0.1.15, requests averaged 19.58 seconds in
the engine queue. For the experimental build the authors "estimate **14.14 seconds of queueing
across the gateway and engine combined**". Clients got the first token 5.58 seconds sooner (15.65
vs 21.23 seconds). Mean end-to-end latency fell 1.71%, and output throughput was "effectively
unchanged (+0.14%)".

## Key claims

### The workload (SemiAnalysis's AgentX 256k traces)

- 68,266 model requests across 393 sessions. Of these, 28,444 came directly from the main agent
  ("top-level requests"), a median of 48 per session.
- On turn 40 of one session, 129,408 of 131,264 input tokens matched the previous turn's prefix
  (98.6%).
- Of 28,051 inter-turn gaps, 79.3% lasted at most 10 seconds. Gaps over a minute were 12.3% of
  intervals but 89.2% of total time between turns. The median gap was 2.40 seconds.
- 52.5% of consecutive top-level pairs shared more than 128,000 tokens.
- In a round-robin simulation with no eviction, 3.1% of input tokens fell outside the locally matched
  prefix when a session stayed on one replica, against 11.2% when rotating across four replicas.

### Mechanisms

- **Tokenizer cache.** L1 reuses the longest matching prefix "up to a verified tokenizer boundary".
  Against two mock gRPC workers returning 8 tokens per request, it "reduced median frontend time from
  58–70 ms to 3.2–3.5 ms" and cut median client TTFT by 46.8%–49.0%.
- **Admission by program.** A Program ID links one agent's turns; subagents can hold their own IDs.
  Admission checks KV for the current turn plus growth headroom, estimated "by multiplying the
  expected number of remaining turns by the average tokens added per turn".
- **Progress-TTL.** The scheduler fits a log-normal distribution to the replica's recent inter-turn
  gaps. It keeps a program admitted for the period with the highest "Expected net benefit =
  probability that the next turn arrives before expiry × recomputation time − mean retention time",
  up to 10 seconds by default. On expiry the program "releases its logical capacity"; "The engine
  manages the physical KV blocks and their eviction."
- **KV-aware load balancing.** Worker KV events arrive over ZeroMQ and feed a per-replica prefix
  index. Hits in host memory or external storage are discounted by the cost of moving the blocks.
- **Disaggregated P/D.** A session keeps its decode (D) replica while prefill (P) is chosen each turn
  from streamed prefill progress. With "Prefill Bypass", an idle D holding a cached prefix computes the
  missing suffix itself when the uncached fraction is small or the candidate P is busy.
- **Affinity is not pinning.** "A binding does not pin KV blocks in memory. Reuse still depends on a
  matching prefix and resident blocks."

### Setup

- DeepSeek-V4.1-Flash-1017 on vLLM 0.32.0 with DSpark speculative decoding.
- Two servers per platform: H20-3e (TP4 × DP2 per node) and Ascend 910C (W4A8, DP4 × TP4, colocated
  only).
- AgentX Full (393 sessions, 98,827 model requests), replayed by the InferenceX AgentX Harness 1.0.14.
  "each data point came from a single replay with a one-hour measurement window and random seed 42".
- Baselines: vLLM-Router 0.1.15 (consistent hashing), Dynamo v1.7.0 and SMG v1.15.0. Protocols,
  tokenizer caches and policies differ, "so the measurements cannot isolate the effect of any one
  feature".

### Results ("we treat small differences as practical ties")

- **H20-3e colocated, C64:** 1,788.05 output tokens/s, +5.51% over 0.1.15, +12.41% over Dynamo and
  +1.50% over SMG. At C128 its mean TPOT was the highest of the four (65.31 ms vs 57.86 ms for 0.1.15).
- **H20-3e colocated, C128, matched requests:** of 6,727 requests, 1,232 were first turns and
  5,495 were follow-ups. Mean TTFT on those first turns was 14.54 seconds, against 37.85 with
  Dynamo. The new router's mean for the follow-ups was 17.40 seconds.
- **Ascend 910C colocated, C64:** 994.85 tokens/s, +25.47% over 0.1.15, +5.87% over Dynamo and
  +19.91% over SMG. Mean E2E was 26.45% and P99 33.39% lower than 0.1.15. At C96 all four systems slowed;
  vLLM-Router's mean TPOT rose from 63.72 to 216.49 ms.
- **H20-3e disaggregated:** lowest mean TTFT at all four concurrencies. At C128 it delivered 2,275.10
  tokens/s with the lowest mean and P99 E2E (56.20 and 266.56 seconds). At C64 SMG had the highest
  throughput and lowest mean E2E. At C8–C64 vLLM-Router's P99 E2E was higher than all three baselines'.
- **Where the queue went (disaggregated, C128):** against 0.1.15, engine queue time fell from 29.27
  to 14.88 seconds on P and from 6.98 to 1.58 on D. But "Gateway wait averaged an estimated 16.87
  seconds", 14.90 of them waiting for the target D. With soft affinity on P, Dynamo kept the same P
  across all 6,093 observed consecutive pairs.

## Why it matters

[[Inference Serving Engines]] already argues that cache affinity and load can disagree. This post
measures the disagreement on an agent trace. Hit rates stayed near 95% under both builds; what changed
was where requests waited. It also adds to that page's "who generates the requests" axis. Quail knows
its future workload because a query planner generates it. vLLM-Router estimates an agent's future
from gap statistics and per-turn growth, and makes the program, not the request, the unit of admission.

## Tensions / open questions

- Everything is first-party, from one replay per point, against baselines the authors configured.
  Complete systems are compared, and no feature is ablated.
- The 14.14-second total is an estimate that sums "the unrounded stage means, which cover slightly
  different sets of requests". The 16.87-second gateway wait and the disaggregated totals (33.33 vs
  36.25 seconds) are also labelled estimates.
- Gains are uneven. Several points are ties; colocated C128 had the highest TPOT; disaggregated
  C8–C64 had worse P99 E2E. "More concurrent sequences alone did not predict higher output
  throughput."
- The trace analysis uses AgentX 256k (68,266 requests). The benchmarks replay AgentX Full (98,827
  requests).
- Progress-TTL retains admission, not KV, so a resuming program may find its blocks evicted.
- After short gaps, Dynamo had the lowest mean TTFT (15.56 vs 17.72 seconds). After long gaps,
  vLLM-Router did (24.27 seconds). "The two groups contain different requests", so gap length is not
  isolated.
- In the disaggregated runs, only vLLM-Router used extra worker patches (prefill progress on P, a KV
  budget check for bypass on D). Pieces have since merged: vLLM PR #68044 and router PRs #469, #579
  and #797.

## Affected pages

- [[Inference Serving Engines]]
- [[Prefill-Decode Disaggregation]]
- [[Serving Benchmarks and Goodput]]
- [[KV Cache]]
- [[SemiAnalysis]]

## Raw capture

- [[knowledge-base/raw/sources/From Requests to Programs Agent-Aware Scheduling in vLLM-Router]]

## Citations

- Canonical URL: <https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling> (the capture's
  `utm_source` parameter removed).
- Byline "vLLM-Router Team" on the vLLM blog; published 2026-12-28; captured 2026-12-31. The
  acknowledgments thank the Inferact team, InferMatrix, Yanchang Niu and a China Merchants Bank
  development team. Code: `vllm-project/router` on GitHub.

## Related pages

- [[Inference Serving Engines]]
- [[Prefill-Decode Disaggregation]]
- [[Serving Benchmarks and Goodput]]
- [[KV Cache]]
- [[SemiAnalysis]]
- [[Modal - Hitting a Billion Tokens per Minute on One GPU]]
- [[Eric Zhang - Inference Routing]]
- [[Rahul Ranganathan - Inference Gateway on GKE]]
- [[Sunita Nadampalli and Nicolò Lucchesi - Push-Based KV Transfer in vLLM]]
- [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]]
- [[DeepSeek - Fire-Flyer File System 3FS]]
