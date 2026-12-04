---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-12-01-shashank-shekhar-post-training-systems
source_title: "The State of Post-Training Systems"
source_author: "Shashank Shekhar (with Hadi Nekoei; Georgian AI Lab)"
source_url: "https://georgianailab.substack.com/p/the-state-of-post-training-systems"
tags:
  - source/summary
  - post-training
  - reinforcement-learning
  - async-rl
  - on-policy-distillation
  - training-systems
source_ids:
  - src-2026-12-01-shashank-shekhar-post-training-systems
status: active
---

# The State of Post-Training Systems

## Summary

A field report from an ML-systems roundtable hosted in July 2026 by Georgian's Transferred
Learnings. It draws on a "field survey of post training systems" by Bay Labs. The post's thesis is
that post-training algorithms such as GRPO-family RL, verifiable rewards and on-policy distillation
"are largely a commodity now". What separates teams, it argues, is "the machine around the
algorithm". Its framing: "post-training has moved from being a data problem in 2022 to a
distributed-systems problem in 2026."

It covers four things:
- the current post-training stack
- why production runs leave the trainer idle
- a build-versus-buy ladder that features Thinking Machines' Tinker
- open questions and points from the room

Many figures are attributed to "Bay Labs' review" or "benchmarking", or are marked "reportedly". The
post says capabilities in this space "should be reverified before citing externally". Those hedges
are kept below.

## Key claims

### State of play

- **Revenue.** Coding assistants passed **$30B** in annualized revenue and are "tracking toward
  $100B". This is "based on Bay Labs' analysis, subject to further diligence".
- **Idle trainers.** In production-scale runs "the training cluster reportedly sits idle 30 to 74
  percent of the time", per Bay Labs' review of published runs.
- **Four eras.**
  - 2022-23: SFT, a reward model and PPO.
  - 2024: DPO, and RLVR named, in Llama 3 and Tülu 3.
  - 2025: DeepSeek-R1 and GRPO at scale.
  - 2026: multi-teacher on-policy distillation, "which is how DeepSeek V4, Nemotron 3, and GLM-5 were
    built".
- **The stack.** SFT, then a DPO polish, then RLVR "where most of the gains happen", then
  distillation, then a merge-and-shape stage. "No eval, no post-training."
- **GRPO.** About eight rollouts per prompt, with the group mean as baseline. "Deleting the critic
  halved the trainable memory relative to PPO." All-pass or all-fail groups have zero advantage.
- **On-policy distillation** is the same pipeline with a different scorer. A frozen teacher scores
  every token, and the trainer minimizes reverse KL.
  - Thinking Machines reports "7 to 10 times fewer gradient steps".
  - Qwen3 built its small models "at roughly a tenth of the GPU-hours of full RL".

### What breaks in production

- **Generation dominates.** One step is 64 prompts × 8 rollouts, so **512** rollouts, at 8K-64K
  tokens each. On one H100 with vLLM in bf16, per Bay Labs' benchmarking, a 7B model decodes about
  **6,300** tok/s and a 32B model about **1,200**, "a fivefold collapse". Across 8 GPUs, 32K rollouts
  on a 32B model cost about **28** minutes per step.
- **Stragglers.** Chain-of-thought lengths range from 1K to 32K tokens for the same prompt, so the
  slowest rollout gates each group. In one production run, oversampling meant discarding **60**
  percent of generations.
- **Sync wastes the trainer.** It is busy about **18** percent of the time "drawn kindly", and idle
  over **95** percent at 32K-token rollouts.
- **Colocation cannot fix this.** Decode is bandwidth-bound and training compute-bound. Their
  shardings conflict. A train step takes about 30 seconds and a rollout about 30 minutes.
- **Converged architecture.** A March 2026 Hugging Face survey of **16** async RL libraries found the
  same shape everywhere: disaggregated generation and training pools, a bounded, version-tagged
  rollout buffer, and weight sync on its own channel. Ray was used in **8 of the 16**.
  - The authors call it "a producer-consumer system in the plain Kafka sense", in which "consumer
    lag is policy staleness".
- **Case studies** (from Bay Labs' review):
  - A Qwen3-235B agentic coding run had the trainer waiting **30** percent of the time at **10.5**
    percent MFU. Generation used three times the trainer's compute, and **60** percent of rollouts
    were discarded.
  - A GLM-5 run hit **74** percent trainer wait because "55 percent of groups solved at 100 percent".
  - In one run, tool calls per rollout grew from **20** to **51**.
- **Production rule:** "Curriculum difficulty and advantage filtering are throughput knobs, not just
  data-quality knobs."

### Build versus buy

- **The ladder.**
  - Rungs 0-1: prompting and RAG, then LoRA SFT on one GPU.
  - Rung 2: a hosted API, with bases up to about 1T parameters.
  - Rung 3: single-node RL on 4-14B models.
  - Rung 4: multi-node async RL at 32-70B and up. verl is "reportedly the most widely adopted".
  - Rung 5: frontier MoE RL.
  - "Most teams should stop at rung 2 or 3."
- **Data scale is rarely the gate.** Tülu 3's RLVR stage "reportedly used 29,946 prompts".
- **Tinker** reached general availability in December 2025.
  - It has four primitives: `forward_backward`, `optim_step`, `sample` and `save_state`.
  - It supports bases up to "roughly 1T-parameter MoE models billed by active parameters".
  - It is LoRA-only, and the adapter is "measured in tens of megabytes".
  - On June 12, 2026, the Llama lineup and most original Qwen3 models "were reportedly retired".
- **LoRA Without Regret** (Thinking Machines, "independently replicated by Hugging Face") reports
  that LoRA on all layers at about **10** times the learning rate matches full fine-tuning, and that
  rank-1 adapters suffice for RL.
- **Bridgewater.** It tuned Qwen3-235B on Tinker for six financial-judgment tasks and scored **84.7**
  percent against **78.2** for the best expert-prompted frontier model, at **13.8** times lower
  inference cost. These are the two companies' "own testing", have "not been independently
  verified", and reflect "one set of financial-judgment tasks rather than a general result".

### Operating advice and open questions

- **Operating advice.**
  - Watch four numbers: queue depth, version lag, acceptance rate and trainer idle.
  - Keep tasks near a **50** percent solve rate.
  - Treat sandboxes as production infrastructure. Open-R1's fleet "reportedly broke going from 96 to
    360 parallel rollouts".
  - Staff half ML, half distributed systems.
- **Staleness limits.** Production limits of **4 to 16** policy versions "come from trial and error,
  not theory". The room reported that drift past "roughly 8 policy versions" hurts the ceiling.
- **Points from the room.**
  - Test toward **P99** verifier coverage. In one browser task, the model learned "to force the
    success popup".
  - Data vendors are shifting to "Reward Model as a Service".
  - RLVR on a 1B model for kernel-writing "reportedly failed outright".
  - Merging expert weights "might be less robust for RL than for SFT". This is labelled a
    hypothesis.
  - GLM-5 collocated pools on Huawei Ascend by designing for it up front.
  - "Earn the right to post-train": exhaust prompting first.

## Why it matters

The post puts numbers on the vault's claim that agentic RL is now constrained by systems rather
than algorithms. It reframes the async pipeline as a queue and silent GRPO groups as a throughput
problem. It also gives the vault its most detailed account of Tinker, and adds GLM-5 to the
multi-teacher distillation lineage.

## Tensions / open questions

- **Bay Lab or Bay Labs.** The capture uses both "Bay Lab" and "Bay Labs".
- **Who surveyed the 16 libraries.** The count is credited both to the Hugging Face survey and to
  "the 16 open-source options Bay Labs reviewed". The comparison table reconciles the two: it is
  "based on Bay Labs’ review of public documentation and the March 2026 Hugging Face survey".
- **Sandbox scale.** The TL;DR asks whether a sandbox fleet survives "300 concurrent rollouts". The
  body's Open-R1 case says 96 to 360. The two do not conflict, since 300 falls inside that range.
- **Adapter size.** The "tens of megabytes" Tinker adapter contrasts with the "about 1.4GB" adapter
  in [[Nikhil - Playing with Inkling-2-Mini]].
- **Unsourced figures.** Most production figures come from an unpublished Bay Labs review, with no
  run-level sources given.

## Affected pages

- [[Agentic Reinforcement Learning]]
- [[Group Relative Policy Optimization]]
- [[Multi-Teacher On-Policy Distillation]]
- [[Thinking Machines]]
- [[RL Environment Design]]
- [[Parameter-Efficient Fine-Tuning]]

## Raw capture

- [[knowledge-base/raw/sources/The State of Post-Training Systems]]

## Citations

- Canonical URL: <https://georgianailab.substack.com/p/the-state-of-post-training-systems>
- Published December 1, 2026 on Georgian's AI Lab Substack; captured December 3, 2026.
- **Authors.** The capture's author field names Shashank Shekhar (Research Engineer, Google
  DeepMind). The footer also introduces Hadi Nekoei (Research Scientist, Georgian), apparently as a
  co-author.
- **Excluded:** the investment disclaimer and the list of acknowledged attendees.

## Related pages

- [[Agentic Reinforcement Learning]]
- [[Group Relative Policy Optimization]]
- [[Multi-Teacher On-Policy Distillation]]
- [[Thinking Machines]]
- [[RL Environment Design]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Knowledge Distillation]]
- [[RadixArk - Miles v0.1 Production-Level Post-Training]]
- [[@zafstojano - Recursive Synthetic Improvement]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Z.ai]]
