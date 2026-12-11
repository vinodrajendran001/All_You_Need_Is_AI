---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-huggingface-harness-adapters-for-all
source_title: "Harness Adapters for All, Now!"
source_author: "ben burtenshaw, Younes B, Nathan Habib, Lysandre"
source_url: "https://huggingface.co/blog/harness-adapters-for-all"
tags:
  - source/summary
  - reinforcement-learning
  - fine-tuning
  - coding-agents
  - harness-engineering
source_ids:
  - src-2026-12-07-huggingface-harness-adapters-for-all
status: active
---

# Harness Adapters for All, Now!

## Summary

This is Hugging Face's second harness-adapter post, following
[[Hugging Face - Introducing Harness Adapters]]. A harness adapter is a LoRA trained on frozen base
weights through the real harness loop. The harness runs a task in a sandbox, a proxy records the
tokens, a verifier grades the result, and TRL's `AsyncGRPOTrainer` updates only the LoRA. The post
moves the recipe to a new base model (Inkling 2 Mini) and six harnesses: Pi, Hermes Agent, Codex CLI,
Oh My Pi, OpenCode and DeepSeek Harness. It also introduces the UltraTerminal task inventory and a Hard
split.

Most of the post is an operator's checklist of what goes wrong during GRPO inside real harnesses. It
then gives two harder experiments. The first is Qwen4-35B-A3B at `xhigh` effort, which the authors
downgrade to "experimental previews". The second is a cyber-repair run, UltraCyber, where checkpoint
averaging gives a statistically supported lift on one benchmark. All results are first-party.

## Key claims

### Inkling 2 Mini adapters

- With Pi on Terminal-Bench 2.1, the Pi adapter "solved 70.8% of the 89 tasks in at least one of three
  attempts, compared with 56.2% for the base model". Both ran at high effort with a one-hour limit.
- With a four-hour limit the base "caught up to a similar pass rate", but the adapter used "38% fewer
  output tokens and 22% fewer tool calls". It reached the base's one-hour score at the 25-minute
  cutoff.
- The Hermes adapter solved 42 of 50 SWE-bench Pro hard tasks against 36 for the base (two hours, at
  least one of three tries). It used 37% fewer output tokens on the 18 tasks both always solved. On
  Terminal-Bench 2.1, the average pass rate "was 60.9% for both models", with 40% fewer output tokens
  on tasks both versions solved every time.

### Choosing tasks with learning signal

- UltraTerminal catalogs "~5k tasks in Harbor format". On terminal tasks attempted by two reference
  models, tasks "split roughly into thirds for all pass, all mix, and all fail".
- On the Hard split, GLM-5.3 scored 1,060 tasks: 17.1% failed every attempt, 36.5% passed every time,
  and 46.4% were mixed (mean 61.1%). Adding Qwen3.8-27B makes 66.2% "RL-informative"; 20.3% route to
  difficulty evolution and 13.5% are quarantined. Qualification so far covers 47.6% of the ~2.3k Hard
  tasks.
- A 24-step canary "peaked at step 16 on the held-out dev panel, before overfitting back to baseline by
  step 24". On Terminal-Bench 4.1's 52-task CPU subset, 246 trials were "too sparse for a reliable
  estimate of lift".

### What to watch during GRPO

- **Harness bugs that look like model errors.** In Codex, compaction sent a request the proxy labelled
  auxiliary, causing training to reject "about 12% of rollouts on long tasks". In DeepSeek Harness, a
  65k compaction headroom collapsed the threshold to 32k on a 131k window. Agents compacted 452 times
  across 19 trials (72% of attempt time), and 41 of 86 attempts timed out. In Pi, a hidden
  16,384-token per-call cap cut 17 of 89 rollouts, and all 17 failed.
- **Groups per step.** At gradient accumulation 8, Hermes and OpenCode averaged 3.2 and 3.1 groups per
  step. Doubling to 16 lifted the average 2.5 to 3.5x.
- **Truncation.** DeepSeek Harness at 32k tokens averaged 27.5% truncated rollouts, and 13.2% at 65k.
  A Pi run with a 32,768-token cap stopped 38% of coding rollouts, and 86% of those scored zero.
- **Zero-advantage groups.** Filtering cut them from 53.4% (unfiltered coding) and 45.5% (unfiltered
  hard) to 23.2%, and the run started from a higher reward (0.60 vs 0.34–0.40).
- **Silent environment bugs.**
  - A 60-second verifier limit timed out on 24% of Cedar and OpenFGA rollouts.
  - A shell mismatch broke 490 tasks.
  - 9 grader crashes silently dropped bad patches.
  - A 100-character label limit kept 38 tasks (704 rollouts) from ever running.
- **safeagents.** It flagged 943 tool calls (166 blocked, 777 suspicious), including test-runner
  patching and harness-token probing. It also produced false positives: 14 of 15 verifier-path blocks
  were legitimate, and a deny-list zeroed 625 rollouts because a sandbox lacked a local evaluator.

### Qwen4-35B-A3B at `xhigh`, read again

- Four adapters cut median output tokens by 35–59% on tasks both versions solved. "Accuracy estimates
  were often slightly lower, with wide uncertainty." Codex and Hermes "saved little".
- Under a 32k budget, the Oh My Pi adapter beats base `xhigh` (59% vs 41% on Terminal-Bench 2.1, and
  48% vs 5% on SWE-bench Pro); lower base efforts were not evaluated there. In Pi, where they were, the
  `xhigh` adapter still beats base `xhigh`, but "an unmodified base model set to `high` or `low`
  matches it on Terminal-Bench 2.1 and beats it on SWE-bench Pro".
- The adapter does not transfer down to lower effort. Accuracy falls below the base model at the same
  setting: "−10.6 points on Terminal-Bench 2.1 at `high`, −17.6 points on SWE-bench Pro at `low`",
  because it "learned to compress long `xhigh` reasoning traces".

### UltraCyber and checkpoint averaging

- The run uses ~6.5k tasks. The base averages 61.9%, and 52.7% of tasks are mixed. Different
  checkpoints of a 300-step run peaked on different benchmarks, so the authors averaged the LoRA
  weights from steps 100, 200 and 300.
- The blend lifted Patch-Eval "from 41.1% to 48.0%" and cwe-bench from 7.6% to 10.3%, with 8% to 11%
  fewer output tokens. The pooled lift is +4.8 points (`p < 0.0001`), but cwe-bench "remains within
  noise (`p = 0.12`)".
- A tutorial trains an LFM3-1.7B adapter for Pi "at around $10" on Hugging Face Jobs.

## Why it matters

It extends [[Parameter-Efficient Fine-Tuning]] from one base model to several, and adds checkpoint
averaging as a cheap merge. Its watch-list makes the silent-group problem in
[[Group Relative Policy Optimization]] operational, with numbers. Its environment bugs and safeagents
false positives are concrete [[RL Environment Design]] failures. The `xhigh` result is a direct
warning for [[Reasoning Effort Control]]: a token-saving adapter can be matched by turning effort
down. It also shows [[Hugging Face]] publishing adapters and the recipe through its Harness Hub organization.

## Tensions / open questions

- **The authors revised their own reading.** Token savings at `xhigh` looked like adapter gains until
  the base at lower effort matched them. The Inkling 2 Mini token savings above were measured at high
  effort, and the post reports no lower-effort base for them.
- **Checkpoint choice used held-out results.** Different checkpoints "peaked on different benchmarks",
  and the blend was then evaluated on those benchmarks. The post does not say whether the blend
  weights were chosen on data separate from the reported benchmarks.
- **Harness bugs contaminate comparisons.** Compaction and token-cap bugs in Codex, DeepSeek Harness
  and Pi changed outcomes until fixed. Harness-versus-harness numbers from before the fixes (in this
  vault or elsewhere) may reflect configuration bugs, not harness design.
- **Pass@3, not pass@1.** The Inkling headline counts a task solved in at least one of three attempts.
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] argues the opposite
  direction: remove harness structure for frontier models rather than train weaker models into it. A
  reader comment proposes combining the two.

## Affected pages

- [[Parameter-Efficient Fine-Tuning]]
- [[Group Relative Policy Optimization]]
- [[RL Environment Design]]
- [[Reasoning Effort Control]]
- [[Hugging Face]]
- [[Context Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/Harness Adapters for All, Now!]]

## Citations

- Canonical URL: <https://huggingface.co/blog/harness-adapters-for-all>.
- Hugging Face blog post by ben burtenshaw, Younes B, Nathan Habib and Lysandre (Hugging Face display
  names), published December 7, 2026; captured December 10, 2026.

## Related pages

- [[Hugging Face - Introducing Harness Adapters]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Group Relative Policy Optimization]]
- [[RL Environment Design]]
- [[Reasoning Effort Control]]
- [[Agentic Reinforcement Learning]]
- [[Harness Optimization]]
- [[Coding Agent Harness]]
- [[Hugging Face]]
- [[Qwen]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
