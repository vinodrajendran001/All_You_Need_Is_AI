---
type: entity
created: 2026-12-18
updated: 2026-12-18
entity_kind: organization
tags:
  - entity
  - organization
  - ai-lab
  - model-routing
  - harness-engineering
source_ids:
  - src-2026-12-14-sakana-ai-sakana-code-fugu-max-v2
  - src-2026-06-18-alyona-vert-recursive-self-improvement
status: active
---

# Sakana AI

## What it is

Sakana AI is an AI lab that, in this vault, appears mainly through its Fugu orchestration models and its Sakana Code harness. In December 2026 it released Sakana Code, an open-source coding agent harness (core engine and CLI under Apache 2.0) whose "control loop, toolset, middleware, and user interface can all be swapped out as plugins". Alongside it came Fugu Max v2, an orchestration model "trained end-to-end to schedule each piece of work to the most suitable model" among "open, closed, and customized models", priced at "$1.0/$4.5/$0.1 per 1M input/output/cached tokens". The Japanese release text dates the first Fugu to an April 2026 beta and a June release, with Fugu Max following in September ([[Sakana AI - Sakana Code and Fugu Max v2]]).

## Why it matters here

- **Co-evolving harness and model.** Sakana frames the pair as a loop in which "Execution signals from the harness continuously improve the model, while the model in turn refines and extends the harness itself", which it calls "closing the loop for recursive self-improvement (RSI)". The Japanese text describes MASS (Multi-Agent Self-Supervision), in which one model acts as solver, workflow improver and evaluator, then retrains on successful workflow traces. The release calls itself "the first turn of the loop" and reports no model update trained on Sakana Code traces, so this is a stated plan rather than a measured result. See [[Recursive Self-Improvement]].
- **Routing as a model capability.** Fugu Max v2 puts the choice of model inside a trained orchestrator that is the default in the harness, rather than in a router in front of the agent. See [[Model Routing]].
- **A harness comparison that holds the model fixed.** On a five-benchmark average, Sakana Code + Fugu Max v2 scored 75.4 at xhigh against 72.5 for Codex + Fugu and 73.4 for Pi + Fugu, but at high effort Codex + Fugu (72.2) edged Sakana Code (72.1). Runs for one benchmark were excluded because agents without network isolation downloaded reference fixes, though the cost column still includes them. These are vendor runs with no reported variance. See [[Coding Agent Harness]] and [[Benchmark Optimization]].

## Notes

- An earlier Turing Post explainer, [[Alyona Vert - AI 101 - What is Recursive Self-Improvement]] (June 2026), names Sakana AI with Anthropic and Recursive as early signals of RSI in its introduction. The captured version does not preserve its detailed section on Sakana.
- Fugu's model-level comparisons mix Sakana's own runs (averaged over three repetitions) with competitor figures from third parties "under that source's own settings".

## Related pages

- [[Recursive Self-Improvement]]
- [[Model Routing]]
- [[Coding Agent Harness]]
- [[Benchmark Optimization]]
- [[Harness Optimization]]
- [[Sakana AI - Sakana Code and Fugu Max v2]]
- [[Alyona Vert - AI 101 - What is Recursive Self-Improvement]]
