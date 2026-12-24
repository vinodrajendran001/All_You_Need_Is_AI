---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-18-kavukcuoglu-gemini-helium
source_title: "Introducing Gemini Helium"
source_author: "Koray Kavukcuoglu"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
tags:
  - source/summary
  - gemini
  - reasoning-effort
  - coding-agents
source_ids:
  - src-2026-12-18-kavukcuoglu-gemini-helium
status: active
---

# Koray Kavukcuoglu - Introducing Gemini Helium

## Summary

Google presents Gemini Helium as a successor to Hydrogen for high-volume automation, coding and parallel
work under a larger coordinating model. Kavukcuoglu combines public benchmark scores with internal
coding trials to argue that fewer generated tokens, repeated reads and unwanted edits can lower the cost
of getting a task accepted. The comparisons span several thinking settings and two different coding
harnesses.

## Key claims

- Google lists a one-million-token window, $1.50 per million input tokens and $7.50 per million output
  tokens, and restores a minimal thinking option for latency-sensitive API requests.
- At default effort Helium reportedly matches Hydrogen's best intelligence score with over 40% fewer
  output tokens. At xhigh, Google reports 55 versus 50 on Artificial Analysis Intelligence Index v5.1.
- In internal live coding trials Google estimates 20–30% lower cost at medium effort and up to twice the
  turn speed at xhigh. It also reports 54% fewer repeated file reads and 40% fewer cancellations or
  reverts by developers.
- On SWE-sweep at xhigh, Helium versus Hydrogen scored 9.1% versus 5.3% in mini-SWE and 18.9% versus
  13.5% in Antigravity CLI with parallel subagents.
- Google reports 52.0% on AutomationBench v1.5 and 86.8% on GraphWalks at 256K–1M tokens, up from
  Hydrogen's 58.5% on the latter.

## Why it matters

Cost per accepted change can fall when an agent takes fewer unnecessary actions. That effect is worth
measuring separately from both token price and peak benchmark quality.

## Tensions / open questions

The live coding results are internal and the post omits sample sizes and workload composition. The
medium-cost and xhigh-speed claims are different comparisons. The two SWE-sweep setups change the
harness as well as access to parallel workers, so their gap cannot be attributed to delegation alone.

## Affected pages

- [[Google DeepMind]]
- [[Reasoning Effort Control]]
- [[Coding Agent Harness]]
- [[Agent Delegation]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Gemini Helium]]

## Citations

- Source URL: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>
- Attribution: Koray Kavukcuoglu.

## Related pages

- [[Google DeepMind]]
- [[Reasoning Effort Control]]
- [[Coding Agent Harness]]
- [[Agent Delegation]]
- [[Cognition - Neon vs Opus in Live Devin Sessions]]
