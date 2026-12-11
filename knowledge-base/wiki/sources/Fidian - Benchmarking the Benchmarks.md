---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-06-fidian-benchmarking-the-benchmarks
source_title: "Benchmarking the benchmarks"
source_author: "Fidian"
source_url: "https://fidian.ai/blog/benchmarking-the-benchmarks/"
tags:
  - source/summary
  - evaluation
  - benchmarks
  - verifiers
  - reward-hacking
source_ids:
  - src-2026-12-06-fidian-benchmarking-the-benchmarks
status: active
---

# Fidian - Benchmarking the Benchmarks

## Summary

Fidian, a company that sells an agentic verifier called Collina, audits the official graders of 20
frontier agent benchmarks against its own ground-truth "Oracle". The audit covers about 50k rollouts
from 16 models, 30,247 of them comparable across the 20-benchmark matrix. Its headline: "On average,
official graders falsely reject a valid solution 30% of the time (70% Recall), and 20% of passing
grades go to broken solutions (80% Precision)". Only 7 of 20 benchmarks clear 80% on both, and "Only
4 of the 20" also keep a faithful model ranking. The post argues that grader errors cap visible
progress, penalize stronger models, scramble leaderboards, resist manual patching, and are amplified
when the grader is used to select or train agents. The
Oracle is the vendor's own, and the post closes by promoting its product as the fix.

## Key claims

### How the Oracle was built

The Oracle is "an offline, tabular ground-truth Oracle over this fixed set of ~50k rollouts", not a
live grader. Verifier agents run inside each task sandbox to inspect files and outputs. Where they
disagree with the official verifier, "multiple independent judge models review the case without seeing
which verdict came from which grader, calibrated against human expert judgments". The post argues that
"Even if the Oracle itself has a few percent residual noise", the official verifiers' 20–30% error
rates are an order of magnitude larger. All models ran at `high` reasoning effort in their native
harnesses, and every official LLM-as-judge call used Claude Sonnet 5.5.

### Three measures of a grader

- **Precision**: "can you trust a PASS?"
- **Recall**: "does good work get credit?"
- **Paired-CI Kendall τ**: do official and Oracle rankings agree, over 66 pairs of 12 core models?

Macro averages are 80% Precision, 70% Recall and τ +0.45. Fourteen of 20 benchmarks clear 80%
Precision and 10 clear 80% Recall. Nine clear τ +0.50, and three are negative: Multi-SWE-bench (JS)
−0.05, LiveCodeBench −0.16 and Harvey LAB −0.26. The four that clear all three bars are Terminal-Bench
Science v0.1, HLE-Diamond, SWE-bench Verified and LAB-Bench2.

### Seven failure modes

| Type | Failure mode | Example from the post |
| --- | --- | --- |
| FN | Hidden Method/Solution Requirements | SciCode rejects valid Lanczos solvers for not returning `NaN` |
| FN | Hidden Format Requirements | SpreadsheetBench 2 rejects correct figures "placed one column over" |
| FN | Wrong Reference / Contradictory Spec | HLE-Diamond's key expects 2 bytes for a verified 0-byte C program |
| FN | Broken Grader Harness | LiveCodeBench accepts only one hardcoded valid permutation |
| FP | Unchecked Specs | SWE-bench Pro passes an agent "that recovered the patch from git history" |
| FP | Weak Unit Tests | LiveCodeBench small inputs pass a slow algorithm |
| FP | Missing Integration Tests | SWE-bench Verified's SQLite tests pass a patch that crashes Oracle DB |

Hidden Method/Solution Requirements is "the single largest false-negative driver on 15 of 20
benchmarks".

### Why averages do not decide rankings

For each model, official pass rate = Oracle pass rate × (Recall / Precision). Rankings survive when
that ratio is similar across models. So "MaxxBench at 37% Precision still
hits Kendall τ = +0.71, and Terminal-Bench 4.1 at 69% Recall hits τ = +0.92", while high-accuracy
graders can still reorder models.

### Recall ceilings and "too smart for brittle graders"

A perfect agent "can score no higher than the verifier’s Recall". That caps Terminal-Bench 4.1 near
69% though GPT-6.2 Astra reaches 81% on the Oracle (60% official), and Harvey LAB near 25% though
Astra solves 73% (15% official). "When a frontier benchmark seems impossible to crack past a certain
score, the ceiling may belong to the grader, not the models."

Grader errors also correlate with model behavior. On LiveCodeBench, "100%-accurate GPT-6.2 Astra
drops from 1st under Oracle to 12th officially" because fast `sys.stdin.buffer` input crashes the
harness's mock. On SWE-bench Pro, weak integration tests wipe out "37 of 44 true model separations",
and Qwen4 Max scores 97% officially (1st) against 78% on the Oracle (8th). Macro Recall is 65% for GPT-6.2 Astra and 73% for Claude Fable 5.2,
against 79% for DeepSeek V4.1 Flash.

### Three deep dives

- **Terminal-Bench 4.1.** 27 deterministic test patches lift the 13-model mean pass rate "from 43% →
  55% (+12 pp)" and Recall from 71% to 80% (Precision 91% → 87%). GPT-6.2 Sol moves from 7th to 1st
  on the patched suite (2nd on the Oracle).
- **DeepSWE 1.1.** Sparse unit tests give 52% Precision; "1,327 of 2,529 official passes disagree with
  the Oracle". DeepSeek V4.1 Flash is inflated 10 positions (14th Oracle to 4th official).
- **Harvey LAB.** The All-Pass rubric grader has 38% Precision and 29% Recall and inverts the top of
  the leaderboard. By the post's count, "upstream rubric or corpus defects drive 86% of false positives and 76% of false negatives". Only 3–5% of
  disagreements were harness or LLM-judge artifacts.

### Patching does not keep up, and selection amplifies errors

Fidian wrote 84 test patches for Terminal-Bench 4.1 and DeepSWE 1.1, froze them, and re-graded fresh
rollouts. Patches resolved 34–50% of disagreements, left "50%–66% unresolved", and introduced "8%–16%
new regressions".

Under Best-of-*n* selection, official pass rates "climb +13–15 pp at Best-of-5 (and up to +41 pp at
larger *n*)", while Oracle quality gains only +4 pp on DeepSWE 1.1, +4 pp on Harvey LAB and +9 pp on
Terminal-Bench 4.1. On DeepSWE, DeepSeek V4.1 Flash goes from 12% to 15% on the Oracle against 97%
official. The post argues that as *n* grows without limit, true Best-of-*n* quality is capped at the
verifier's Precision, and that low Recall multiplies sample cost by about 1/*R*.

## Why it matters

It turns several existing claims on
[[Benchmark Optimization]] into measured rates across 20 benchmarks: verifiers accept wrong answers,
and model-graded scores inherit their grader's blind spots. Its Best-of-*n* result is a measured,
non-adversarial version of the warning on [[Reward Design for RL]] that scaling RL "fuzzes" the
verifier and finds its false-accept regions. Its seven failure modes are a checklist for
[[RL Environment Design]]. Its finding that one-shot judges guess from a summary, and that rubric
defects dominate Harvey LAB's errors, bears on [[LLM-as-a-Judge]]. The finding that stronger models are
penalized more also qualifies any capability index built on these benchmarks, including the AECI
argument in [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]].

## Tensions / open questions

- **Conflict of interest.** Fidian sells Collina, which the post's figures show recovering the Oracle
  ranking (DeepSWE τ +0.95 against official +0.52). Terminal-Bench-fn is Fidian's own benchmark. The
  Oracle is also built from agents and judge models with "targeted human verification", so its "ground
  truth" is a better-resourced grader, not an independent human labelling of every rollout.
- **Internal inconsistencies.** Precision is 80% in the TL;DR and Appendix A but 79% in the visual
  guide. Ranking flips are "up to 10 spots" in the answer to Question 1 but "up to 11 spots" later in the body. SWE-bench Pro is
  "87% Precision" in the text but 86.4% in the table. The figure labels give SWE-bench Verified τ +0.88, and Figure 3 gives its Recall as 93.7%, while
  Appendix A and the Figure 2 list give +0.91 and 93.4%. Appendix A, "Sorted by paired-CI
  Kendall τ descending", lists MaxxBench (+0.71) above ProgramBench (+0.72). Appendix B's rows for
  Terminal-Bench 4.1 and DeepSWE 1.1 use an older taxonomy snapshot, as the post notes.
- **Effort setting.** Every run used `high` reasoning effort; other settings are untested.
- **"Clean" is not "faithful".** SWE-bench Pro and Terminal-Bench-fn are labelled clean by Precision and
  Recall yet have τ of +0.32 and +0.39.

## Affected pages

- [[Benchmark Optimization]]
- [[Reward Design for RL]]
- [[RL Environment Design]]
- [[LLM-as-a-Judge]]

## Raw capture

- [[knowledge-base/raw/sources/Benchmarking the benchmarks]]

## Citations

- Canonical URL: <https://fidian.ai/blog/benchmarking-the-benchmarks/>
- Published by Fidian on December 6, 2026; captured December 8, 2026. Tracking parameter removed.
- The capture is about 360 KB, mostly inline SVG charts. Prose, tables and appendices were read in
  full; values taken from figure labels are marked as such.

## Related pages

- [[Benchmark Optimization]]
- [[Reward Design for RL]]
- [[RL Environment Design]]
- [[LLM-as-a-Judge]]
- [[Agentic Testing]]
- [[Reinforcement Learning]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
- [[METR]]
