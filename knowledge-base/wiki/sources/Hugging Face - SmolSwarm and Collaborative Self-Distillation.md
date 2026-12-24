---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-17-hugging-face-smolswarm
source_title: "SmolSwarm: learning to collaborate through self-distillation"
source_author: "Loubna Ben Allal, Lewis Tunstall, Edward Beeching, Carlos Miguel Patiño, Amine Dirhoussi and Leandro von Werra (Hugging Face)"
source_url: "https://huggingface.co/blog/smolswarm"
tags:
  - source/summary
  - multi-agent-coordination
  - self-distillation
  - test-time-scaling
  - supervised-fine-tuning
source_ids:
  - src-2026-12-17-hugging-face-smolswarm
status: active
---

# Hugging Face - SmolSwarm and Collaborative Self-Distillation

## Summary

Hugging Face trained Qwen3.5-9B on selected examples of its own four-agent math collaborations. Each
agent had a private Python environment and a shared message board, with no prescribed hierarchy. The
authors compare the resulting model against independent votes, longer solo runs, larger untrained teams
and a version trained on correct individual solutions. Their main score averages teammates' separate
answers rather than selecting a winner.

## Key claims

- Prompts encouraging early sharing and independent verification reduced the fraction of silent agents
  from 84% to 37% and raised four-agent AoPS accuracy by 12.6 percentage points before training.
  Subsequent base and trained swarms used the same refined prompt.
- The team retained 4,119 of 18,098 trajectories after checking individual and team correctness,
  interaction and trace quality. Of 102.4 million tokens, 52.6 million contributed to the loss because
  tool outputs and other agents' messages served only as context.
- On 400 held-out AoPS problems, four trained agents averaged 76.0% accuracy using 75,600 output tokens
  per problem. Sixteen base agents scored 74.6% using about 360,000 tokens. On 600 SmallMath problems,
  four-agent accuracy rose from 80.5% to 85.2% despite training only on AoPS.
- With the team's combined output budget, serial reasoning scored 65.0% on AoPS and 80.3% on SmallMath.
  Four collaborating trained agents beat those scores and independent voting, with more than a 2.4-fold
  speedup over serial reasoning under a fixed-speed replay.
- Training instead on solo solutions raised individual AoPS accuracy from 50.5% to 54.2% but lowered
  four-agent accuracy from 69.8% to 60.6%. The fraction of agents that never posted rose to 79.1%,
  versus 14.8% after collaborative training.

## Why it matters

Selecting training traces for interaction changes what the model practices. A model can get better at
solving the task alone while becoming less useful to peers, so solo accuracy is a poor proxy for team
selection.

## Tensions / open questions

These are two verifiable math benchmarks with one model family and a particular message-board protocol.
Latency replays fixed prefill and decode rates with measured tool times, not live serving delays. The
solo training control had more supervised tokens. Follow-up shared-reward reinforcement learning was
preliminary and its training curve plateaued.

## Affected pages

- [[Multi-Agent Coordination]]
- [[Knowledge Distillation]]
- [[Test-Time Scaling]]
- [[Hugging Face]]

## Raw capture

- [[knowledge-base/raw/sources/SmolSwarm learning to collaborate through self-distillation]]

## Citations

- Source URL: <https://huggingface.co/blog/smolswarm>
- Attribution: Loubna Ben Allal, Lewis Tunstall, Edward Beeching, Carlos Miguel Patiño, Amine Dirhoussi and Leandro von Werra (Hugging Face).

## Related pages

- [[Multi-Agent Coordination]]
- [[Knowledge Distillation]]
- [[Test-Time Scaling]]
- [[Hugging Face]]
- [[Andrew Hall et al - The Political Economy of Multi-Agent Governance]]
