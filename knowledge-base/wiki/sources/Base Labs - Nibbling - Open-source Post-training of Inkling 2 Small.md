---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-15-baselabs-nibbling
source_title: "Nibbling: Open-source post-training of Inkling 2 Small"
source_author: "Harry Partridge, Charles O'Neill, Paras Stefanopoulos, Yuhang Yang, Ali Taha (Base Labs)"
source_url: "https://labs.baseten.co/articles/nibbling-open-source-post-training"
tags:
  - source/summary
  - post-training
  - reinforcement-learning
  - distillation
  - reasoning-effort
  - training-systems
source_ids:
  - src-2026-12-15-baselabs-nibbling
status: active
---

# Nibbling - Open-source Post-training of Inkling 2 Small

## Summary

Base Labs, publishing on [[Baseten]]'s labs site, post-trained [[Thinking Machines]]' open Inkling 2 Small using only audited public tasks plus six synthetic environments of its own, and published the recipe, ablations and environments. The result, **Nibbling**, comes from three RL-trained domain teachers (software engineering, knowledge work, STEM) merged by [[Multi-Teacher On-Policy Distillation]] (MOPD), with per-environment length penalties at each reasoning effort.

On held-out tasks from the training distribution, Nibbling at low effort beats Inkling 2 Small at xhigh with about a fifth of the tokens. On 15 unseen benchmarks, the authors report that "efficiency generalized quite well" but "the accuracy gains were largely erased". Weights are released to researchers under a non-commercial research license, "not a commercial product".

## Key claims

### Auditing public tasks

- Most public RL tasks failed the bar of 20–50% solve rate plus a trustworthy grader. They kept 663 of 7,364 SWE-rebench tasks (**9.0%**) and 739 of 2,661 mimo-v2-6-rl tasks (27.8%). Across three collections (with Abundant SWE-gen) they kept **1,568 of 13,698 (11.4%)**, training on 1,491 and holding out 77. They also used 124 cyber tasks (114 train).
- Reviewers missed subtle grading errors, so they built a **debate** audit: after each attempt the sandbox is forked and three agents argue the reward should be higher, lower or unchanged, before an adjudicator decides.
- Six synthetic environments (Causal Structure Lab, Graph Navigation, Visual Block Counting, Exact Math, Parametric CAD, Structured Authoring) can be made harder as the model improves. HealthBench and MultiChallenge, with hardened graders, became training environments; the knowledge-work teacher saw 5,955 prompts.

### Infrastructure

- Each run used up to **400 B200s**: a trainer on 8–24 nodes of eight B200s and up to 40 8×B200 inference replicas "depending on the run". They ran a modified MILES with quantization-aware training matching Inkling's NVFP4/MXFP8 layout.
- Kernel work: a split attention backward (~3× faster on full-attention layers); fused score centering (peak memory 157.5 → 112.8 GiB); a MegaMoE sampler with 1.9–3.6× decode throughput; a once-fine-tuned DSPARK draft head (+2.4% throughput). Moving ~1 KB of metadata per token off the critical path cut update time 652 → 254 s (2.6×).
- Rollouts range from 727 tokens to 2.3 million, so they added a latency lane for long rollouts (16 requests with 200K prefixes: 227 tok/s per request, 367 per GPU, against 120 and 1,500 for the 128-request lane).
- Weight sync sends a compressed XOR delta: ~5 GB per update for 394 GB of weights, median **23.2 s** (p99 51.8). Over 188 updates mean reward rose from 0.42 to a peak of 0.77, median KL 0.00256.
- Pausing idle sandboxes saved about **80%** of CPU time.

### Rewards, effort and compaction

- Length penalties: for knowledge work and STEM, only output tokens were charged. For SWE, the model learned to view large files and stretch tool time, so each new input token was charged as 0.2 output tokens and each second of tool time as 50. STEM budgets start at the 75th percentile of Inkling's rewarded rollout lengths.
- Compaction triggers at 200K tokens, after which the model continues for a further 32K.
- SWE teacher: mean output per attempt fell **41K → 28K** (xhigh 67K → 42K) while mean score rose 0.64 → 0.67.
- Knowledge-work teacher: at low effort it scored **0.67 with 1.3K tokens** against Inkling at xhigh **0.53 with 5.4K**; at matched effort, +7–16 points with 6–34% fewer tokens. Structured Authoring went 0.46 → 0.70 at high effort; MultiChallenge 0.72 → 0.89. "About 50 updates" of on-policy distillation gave most of the gain.
- STEM: going from medium to xhigh effort cost 24K more tokens for +0.02 score. Training at two efforts improved the three untrained efforts by 0.21, 0.13 and 0.17.
- Teachers were trained with full fine-tuning at roughly 1K batch size, score centering and importance weights truncated at 2, with no KL penalty or entropy bonus. The post contrasts this with MOPD: "With GRPO every token in a rollout gets the same advantage", whereas MOPD gives positive advantage to each token the teacher found more likely than the student.
- MOPD: β = 0.2, teacher log-probability of the sampled token only, 384 rollouts per update, 262,144-token context with compaction, score centering off.

### Results

- In-distribution: Nibbling at low effort scored **69.3** with 8.0K output tokens; Inkling at xhigh scored **61.3** with 43.4K. At high effort Inkling scored 62.0, the teachers 74.7, Nibbling **74.0**, with 40% fewer tokens than Inkling.
- Out-of-distribution (Table 3, high effort): SWE-bench Pro 60.1 (53K) → 59.0 (34K); SWE-Atlas RF 50.0 → 44.6; Terminal-Bench 4.0 16.7 (226K) → 18.2 (149K); BrokenArXiv 58.8 → 64.1; GDP.pdf v2 17.0 → 21.0; HLE-Diamond 22.7 → 21.6. Tokens fall or hold on every row (EnterpriseOps-Gym stays at 3K); scores move both ways.

## Why it matters

This is the vault's most complete public account of a frontier-scale MOPD run on an open model, including the infrastructure costs that usually go unreported. It shows token cost can be trained down across effort levels while in-distribution scores rise, and that the efficiency transfers while the accuracy mostly does not. It gives [[RL Environment Design]] a measured audit yield (about 11% of public tasks usable) and [[Reasoning Effort Control]] a case where low effort after training beats the base's highest effort.

## Tensions / open questions

- All results are first-party, from a company that sells the platforms used (Sandboxes, Training Jobs, Delivery Network). Held-out sets are small (77 SWE tasks; 440 tasks across five environments).
- The conclusion concedes most tasks "are not realistic representations" of user queries, that per-environment penalties are theoretically sub-optimal, that staleness tolerance was not ablated, and that only one compaction strategy was used.
- The 400-B200 cap is below the maxima of its parts (24 trainer nodes plus 40 replicas is 512 GPUs); the maxima presumably never coincided, but the post does not say.
- Whether the OOD accuracy loss reflects narrow tasks, length penalties or MOPD itself is not separated.

## Affected pages

- [[Baseten]]
- [[Thinking Machines]]
- [[Multi-Teacher On-Policy Distillation]]
- [[RL Environment Design]]
- [[Reasoning Effort Control]]
- [[Agentic Reinforcement Learning]]

## Raw capture

- [[knowledge-base/raw/sources/Nibbling Open-source post-training of Inkling 2 Small]]

## Citations

- Canonical URL: <https://labs.baseten.co/articles/nibbling-open-source-post-training>
- By Harry Partridge, Charles O'Neill, Paras Stefanopoulos, Yuhang Yang and Ali Taha, Base Labs, published December 15, 2026; captured December 17, 2026 (tracking parameter removed). Weights on request: <https://huggingface.co/baselabs/nibbling>.

## Related pages

- [[Baseten]]
- [[Thinking Machines]]
- [[Multi-Teacher On-Policy Distillation]]
- [[RL Environment Design]]
- [[Reasoning Effort Control]]
- [[Reasoning Compression]]
- [[Agentic Reinforcement Learning]]
- [[Group Relative Policy Optimization]]
- [[Benchmark Optimization]]
- [[Base Labs - Mammoth-1 and Elephant-1 Decision Models]]
- [[Sid Black - Base Model Reversion]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
