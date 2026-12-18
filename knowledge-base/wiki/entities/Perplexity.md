---
type: entity
entity_kind: organisation
created: 2026-05-13
updated: 2026-12-18
tags: [entity, search, ai, ai-agents, llm]
source_ids:
  - src-2026-04-22-perplexity-search-augmented-lm
  - src-2026-12-14-perplexity-collaboration-beats-routing
status: active
---

# Perplexity

An AI company building search products powered by language models. Their research arm (Perplexity Research) publishes work on training search-augmented LLMs, focusing on the intersection of retrieval, reinforcement learning, and multi-objective optimisation.

## Why it matters to this vault

Perplexity published a detailed technical article on their post-training pipeline for web search agents, providing one of the most concrete public descriptions of how search-augmented LLMs are trained with RL in production. The article introduces several reusable techniques: gated reward aggregation, anchored efficiency penalties, rubric-based rewards, and synthetic multi-hop QA construction.

A second source moves Perplexity into the vault's routing and delegation debates. [[Perplexity - Collaboration Beats Routing]] is vendor research arguing that a strong lead delegating to a cheap partner beats whole-task model routing on agentic work; see [[Model Routing]] and [[Agent Delegation]].

## Key contributions referenced

- Two-stage SFT → RL pipeline for search agents
- Gated reward aggregation to prevent reward hacking
- Anchored, group-relative efficiency penalties
- Synthetic verifiable QA via sequential expansion
- Rubric-based reward design for non-verifiable tasks
- Routing evaluation and lead-partner collaboration ([[Perplexity - Collaboration Beats Routing]], December 2026). The post shows that the single-run look-ahead oracle overstates routing gains (**78.2%**, falling to **57.9%** on fresh runs), introduces cross-fit oracles and a no-choice frontier, and reports that Gemini 4 Neon leading DeepSeek-V4.1-Flash scores **53.1%** at **$3.32** per task, against **41.4%** and **40.9%** for [[OpenRouter]]'s Auto Router and [[TypeSafe AI]]'s Jev Router restricted to the same two models. The largest savings come on Perplexity's own WANDR research benchmark, and pairs and routers ran once per task. The authors are Kunal Goyal, Claire Beamer, Jeremy Yang and Denis Yarats.

## Related pages

- [[Perplexity - Advancing Search-Augmented Language Models]]
- [[Search-Augmented Language Models]]
- [[Reward Design for RL]]
- [[Group Relative Policy Optimization]]
- [[Reinforcement Learning]]
- [[AI Knowledge Base Overview]]
- [[Perplexity - Collaboration Beats Routing]]
- [[Model Routing]]
- [[Agent Delegation]]
- [[OpenRouter]]
- [[TypeSafe AI]]
