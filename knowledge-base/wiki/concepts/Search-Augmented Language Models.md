---
type: concept
created: 2026-05-13
updated: 2026-12-18
tags: [concept, search, rag, ai-agents, llm, retrieval]
source_ids:
  - src-2026-04-22-perplexity-search-augmented-lm
  - src-2026-05-04-bytebytego-llm-tool-use-mcp
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-05-18-rag-architecture-comparison
  - src-2026-05-21-bytebytego-batch
  - src-2026-05-28-doordash-llm-judge
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-12-01-epochal-time-portal-forecasting
  - src-2026-12-08-dan-shapiro-search-smuggling
status: active
---

# Search-Augmented Language Models

LLMs that use web search (or other retrieval tools) as part of their generation pipeline, moving beyond pure parametric knowledge to ground answers in real-time or up-to-date information.

## Core idea

A search-augmented LM is not just an LLM with a search API bolted on. The model must learn **when** to search, **what** to query, and **how** to synthesise retrieved evidence into a final answer — all while balancing accuracy, efficiency, and user preferences. This makes search augmentation a multi-objective optimisation problem.

## Training approaches (Perplexity pipeline)

Perplexity Research describes a two-stage post-training recipe:

1. **SFT stage** — establishes deployment-critical behaviours (guardrails, instruction following, language consistency) using preference-oriented examples and production-format tool-use trajectories. Base models: Qwen3.5 family.

2. **RL stage** — uses [[Group Relative Policy Optimization]] (GRPO) with a composite reward:
   - **Baseline correctness** — binary signal: did the answer match ground truth (QA) or satisfy all rubrics (chat)?
   - **Preference score** — Bradley-Terry model trained on human and cross-model preference data.
   - **Efficiency penalty** — group-relative, anchored penalties for excessive tool calls and verbose responses.
   - Correctness gates preference credit (gated aggregation), preventing reward hacking.

## Broader training context

Perplexity's pipeline is one specialized application of a broader post-training stack. [[The Pocket - PocketFlow Tutorial Docs]] supplies the first-principles background for that stack across pretraining, SFT, RLHF + PPO, DPO, LoRA, and policy gradients; see [[LLM Training Pipeline]] for the synthesized version.

[[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] generalizes this page's RL picture from search agents to [[Agentic Reinforcement Learning]] broadly. Search is one environment/tool family; the same training issues recur for web navigation, code execution, databases, operating systems, shopping environments, and synthetic tool worlds: isolated rollouts, step-level trajectories, outcome/process rewards, action masks, and context-management rules.

## Key challenges

- **Multi-objective tension** — optimising accuracy alone causes tool overuse; optimising brevity sacrifices reliability.
- **Tool-use efficiency** — more tool calls have diminishing returns (plateaus around budget=7 across benchmarks). Anchored penalties regularise tool use relative to successful solutions rather than imposing hard limits.
- **Reward hacking** — without gating, strong preference signals can compensate for factual failures.
- **Training-inference mismatch** — KL divergence drifts upward at extended training steps; token-level importance sampling helps but may not scale indefinitely.

## Search smuggling: the guess written into the query

[[Dan Shapiro - Search Smuggling]] measures a failure that tool-use penalties do not address: "guessing
an answer, then searching for websites that support your guess." Asked for the 95th percentile of
Seattle therapist rates, 11 models in Codex, Claude Code and Antigravity smuggled a price into their
searches in **579 of 1,075** runs (**13,248** searches logged). The **861** comparable estimates
averaged **$274**, against the author's benchmark of **$447** (CMS Medicare 95th percentile; FAIR
Health shows $299 at the 90th). Clicking citations will not catch it, because the pages are real:
"The citations check out. The search was rigged." The author's advice is to inspect the raw queries.
In a footnote test, adding the post to the prompt cut smuggled queries from "42/131" to "0/190". This
is one author's experiment on one main question, with spot checks on a dozen others. See
[[Sycophancy]].

## Search tools that depend on time

[[Epochal - Training Agents to Predict the Future with Time Portal]] adds a variant this page has not covered: a search tool whose index is fixed to a timestamp. Epochal's Time Portal returns only pages that existed by a chosen cutoff, and its fetch returns "the archived version from that moment". This lets resolved events serve as forecasting tasks without the answer being searchable. The trained agent's behaviour changes are about *when* evidence dates from, not about how much it searches. After training, Qwen3.5-9B looked for "the latest news instead of only general background" and trusted "the newest evidence over stale reports". In one worked example, it found an injury withdrawal and moved a forecast from Yes **7%** to Yes **72%** on an event that resolved yes. This extends the multi-objective picture above: for forecasting, freshness of evidence is itself a learned retrieval policy. The results are vendor-reported, from a single run and one chosen example, and the post does not say how page dates are established. The decisive report in that example may have been published on the cutoff day, near the edge of the gate.

## Relationship to RAG

Search-augmented LMs can be seen as a production-grade evolution of [[Reinforcement Learning|RL]]-trained retrieval-augmented generation, where the model actively decides its retrieval strategy rather than following a fixed retrieve-then-generate pipeline.

More specifically, they are a concrete form of [[Retrieval-Augmented Generation|Agentic RAG]]: retrieval is no longer a single preprocessing step but a learned, iterative policy over search actions, evidence gathering, and answer synthesis.

## Production retrieval parallels

Netflix and Instacart are useful non-chatbot reference points for this concept. Netflix’s multimodal search stack fuses annotations offline, then serves hybrid keyword-plus-vector retrieval over time buckets. Instacart similarly blends lexical retrieval with ANN-based semantic search and uses relational filters such as inventory availability before ranking.

These systems are not themselves search-augmented LMs, but they show the **production retrieval patterns** that agentic search systems inherit: hybrid retrieval, pre-filtering, candidate narrowing, and careful latency management around embeddings.

## Evaluation has to scale too

Production search systems also need evaluation loops that move at production speed. [[DoorDash - LLM-as-a-Judge for Search Evaluation]] shows one durable pattern: convert vague relevance labels into explicit binary facets, calibrate a judge against a golden set, then run that evaluator continuously for monitoring and regression testing.

That makes [[LLM-as-a-Judge]] relevant to search-augmented systems even when the serving stack looks different from Perplexity's web-search agent. If search quality depends on synonym handling, constraint satisfaction, and multi-intent parsing, the evaluation system becomes part of the product loop rather than a separate annotation afterthought.

## Relationship to tool use

Search is a specific instance of [[Tool Use and Function Calling]]. The model issues structured `search_web` calls, and the [[Agentic Loop]] handles execution and result integration. The efficiency penalties described here directly address the cost of unnecessary tool invocations.

## Related pages

- [[Perplexity - Advancing Search-Augmented Language Models]]
- [[ByteByteGo - System Design and AI at Scale (May 2026 Batch)]]
- [[ML Systems at Scale]]
- [[DoorDash - LLM-as-a-Judge for Search Evaluation]]
- [[LLM-as-a-Judge]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[ByteByteGo]]
- [[Reward Design for RL]]
- [[Agentic Reinforcement Learning]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[LLM Training Pipeline]]
- [[Reinforcement Learning]]
- [[Tool Use and Function Calling]]
- [[Agentic Loop]]
- [[Retrieval-Augmented Generation]]
- [[Perplexity]]
- [[Epochal - Training Agents to Predict the Future with Time Portal]]
- [[Dan Shapiro - Search Smuggling]]
- [[Sycophancy]]
