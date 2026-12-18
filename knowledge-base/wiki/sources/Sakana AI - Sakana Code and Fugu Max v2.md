---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-sakana-ai-sakana-code-fugu-max-v2
source_title: "Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents"
source_author: "Sakana AI"
source_url: "https://sakana.ai/sakana-code-release/"
tags:
  - source/summary
  - harness-engineering
  - model-routing
  - benchmarks
  - self-improvement
source_ids:
  - src-2026-12-14-sakana-ai-sakana-code-fugu-max-v2
status: active
---

# Sakana Code and Fugu Max v2

## Summary

Sakana AI releases two things together:

- **Sakana Code**, an open-source coding agent harness. The core engine and CLI are Apache 2.0. There
  is a macOS desktop app and a CLI for macOS and Linux.
- **Fugu Max v2**, its "next-generation orchestration model", priced at "$1.0/$4.5/$0.1 per 1M
  input/output/cached tokens".

The framing is co-evolution. "Execution signals from the harness continuously improve the model,
while the model in turn refines and extends the harness itself", described as "closing the loop
for recursive self-improvement (RSI)". The post reports two vendor-run evaluations: a model-level
comparison against frontier models, and a harness comparison against Codex and Pi. The harness
comparison discloses that some runs were contaminated on one benchmark. The capture has an English
text followed by a Japanese version, which adds detail on MASS and on Fugu's release history.

## Key claims

### The harness

- Sakana Code is "custom-tuned, from system instructions and tool presentation to output handling",
  to fit Sakana's models, "including how Fugu orchestrates its agents".
- "The control loop, toolset, middleware, and user interface can all be swapped out as plugins." The
  system prompt is a template in bundled middleware that users can read and rewrite in settings.
  Custom middleware can be written "in WebAssembly to run right inside the harness".
- It handles documents, datasets and spreadsheets as well as code. Individual Google Drive files can
  be selected "without granting access to your entire drive".

### The orchestration model

- Fugu Max v2 is "trained end-to-end to schedule each piece of work to the most suitable model" among
  "open, closed, and customized models".
- Changes from the previous version:
  - multi-stage training that starts with "pure performance maximization" and then rewards
    "cost-efficient orchestration strategies";
  - stable lower-precision training at larger scale;
  - more real-world training data "across diverse agentic scaffolds";
  - "Adaptive mid-response re-routing" during outages, "eliminating reliance on any single provider".
- The Japanese text says MASS (Multi-Agent Self-Supervision) has one language model act as solver,
  workflow improver and evaluator, then retrain on successful workflow traces. It also says Fugu went
  from an April 2026 beta to a June release, with Fugu Max following in September.

### Model-level results (vendor runs vs third-party figures)

Fugu scores are Sakana's own runs "averaged over three repetitions". Competitor figures are "taken
from published third-party evaluations ... each under that source's own settings". Agentic
benchmarks use mini-swe-agent.

| Benchmark | Fugu Max v2 (cost/task) | Top compared model |
| --- | --- | --- |
| Terminal-Bench 4.0 | 72.2 xhigh / 67.7 high ($1.53 / $0.82) | Kimi K3.1 Pro 68.8, $3.90 |
| DeepSWE | 85.0 high ($0.56) | Gemini 4 Carbon 79.6, $6.15 |
| SWE-Atlas-QnA | 76.9 / 76.1 ($0.89 / $0.46) | Gemini 4 Neon 71.8, $1.57 |
| MMMU-Pro (Vision) | 89.0 ($0.03) | Opus 5.5 81.8, $0.026; Kimi K3.1 Pro 81.8, $0.016 |
| SWE-Fish 2.0 (internal) | 80.2 / 76.7 | Gemini 4 Neon 83.6 |
| AutomationBench | 55.3 / 53.2 | Gemini 4 Neon 56.3 |
| Tau3-Banking | 52.9 | Kimi K3.1 Pro 54.6 |
| Terminal-Bench-Science 0.1 | 69.0 ($1.48) | GPT-6.2 Astra 78.6, $6.27 |

### Harness comparison

- The same model was run in each harness. There were three trials per task on four benchmarks and
  one on SWE-Atlas-QnA ("1,120 tasks; 3,112 trials for each harness and effort setting").
- Average of five benchmarks (cost per task):

| Setup | xhigh | high |
| --- | --- | --- |
| Sakana Code + Fugu Max v2 | 75.4 ($0.57) | 72.1 ($0.33) |
| Codex + Fugu Max v2 | 72.5 ($0.59) | 72.2 ($0.38) |
| Pi + Fugu Max v2 | 73.4 ($0.55) | 68.5 ($0.33) |
| Sakana Code + GPT-6.2 Sol | 65.7 ($0.65) | 66.5 (not measured) |
| Codex + GPT-6.2 Sol | 64.8 ($0.61) | 65.8 ($0.43) |

- SWE-PolyBench Verified is excluded from the average. Runs for Sakana Code + Fugu, Codex + Fugu and
  Codex + Sol "did not isolate the agent's network, and some agents downloaded the task's reference
  fix".
- The post's own takeaways: on Sol, Sakana Code "still achieves higher resolve rates than Codex". On
  Fugu at high effort it "stays within 0.1 points of the best score at a lower cost per task", which
  is offered as "evidence that co-designing and co-evolving the model and harness together unlocks
  gains".

## Why it matters

The release is a vendor shipping the co-evolution pattern that [[Recursive Self-Improvement]] calls
"the near-term shape": an open harness that is meant to generate training signal for the model that
runs in it. It also makes an orchestration model the default inside a harness, so routing across
models becomes a model capability rather than a router in front of the agent. That is a new case for
[[Model Routing]].

The harness table is unusual because it holds the model fixed and varies the harness, and the
reverse. That is the comparison [[Coding Agent Harness]] needs in order to separate harness effects
from model effects. Its disclosed contamination incident, where agents fetched reference fixes when
the network was not isolated, is a concrete instance for [[Benchmark Optimization]].

## Tensions / open questions

- **Small harness margins.** On GPT-6.2 Sol, Sakana Code leads Codex by 0.9 points (xhigh) and 0.7
  (high). At high effort with Fugu, Codex is ahead by 0.1. No variance is reported, so these
  differences may be within noise.
- **The cost column includes the excluded benchmark.** Cost per task is over "all trials on 6
  benchmarks", which includes the contaminated SWE-PolyBench runs.
- **Non-monotonic effort.** Sakana Code + Sol scores higher at high (66.5) than at xhigh (65.7). Codex
  + Fugu scores 79.8 on SWE-Atlas-QnA at high against 71.8 at xhigh.
- **Mixed-protocol comparison.** Fugu's model-level scores are Sakana's runs, while competitors'
  scores come from third parties "under that source's own settings". On MMMU-Pro, Fugu's $0.03 per
  task is above the two compared models' costs. "At a fraction of the cost" does not hold there.
- **Terminal-Bench 4.0 differs between the tables** (72.2 with mini-swe-agent vs 65.6 inside Sakana
  Code, both xhigh) because the scaffold differs. The post says so, and it shows how much the scaffold moves a score.
- **RSI framing exceeds the evidence.** The post describes a loop that is meant to run, "the first turn
  of the loop". It reports no model update trained on Sakana Code traces.
- Vendor first-party throughout. The capture's promotional credit offer and install command are
  omitted here.

## Affected pages

- [[Recursive Self-Improvement]]
- [[Model Routing]]
- [[Coding Agent Harness]]
- [[Benchmark Optimization]]
- [[Sakana AI]]

## Raw capture

- [[knowledge-base/raw/sources/Sakana Code and Fugu Max v2 Closing the Loop for Evolving Agents]]

## Citations

- Canonical URL: <https://sakana.ai/sakana-code-release/> (utm parameter removed).
- Release post by Sakana AI, published December 14, 2026; captured December 16, 2026. The capture
  includes an English text and a Japanese version, and the MASS and Fugu-history details are from the
  Japanese text.

## Related pages

- [[Recursive Self-Improvement]]
- [[Model Routing]]
- [[Coding Agent Harness]]
- [[Benchmark Optimization]]
- [[Harness Optimization]]
- [[Alyona Vert - AI 101 - What is Recursive Self-Improvement]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Georgios Konstantopoulos - Introducing Nanocode 1.0]]
