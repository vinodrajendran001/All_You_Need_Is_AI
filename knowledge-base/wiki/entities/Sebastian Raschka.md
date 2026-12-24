---
type: entity
created: 2026-07-03
updated: 2026-12-24
entity_kind: person
tags:
  - entity
  - person
  - educator
  - local-llm
  - coding-agents
source_ids:
  - src-2026-07-03-sebastian-raschka-local-coding-agents
  - src-2026-07-20-raschka-reasoning-effort
  - src-2026-09-02-raschka-astra-looped-transformers
  - src-2026-09-09-raschka-astra-looped-hidden-reasoning
  - src-2026-09-29-raschka-text-classification-jev
  - src-2026-12-18-raschka-mistral-5-architecture
status: active
---

# Sebastian Raschka

## What it is

Sebastian Raschka (PhD) is an AI researcher and educator, author of the *Build a Large Language Model (From Scratch)* and *Build a Reasoning Model (From Scratch)* books and the *Ahead of AI* / *Sebastian Raschka Magazine* newsletter. He is known for from-scratch, implementation-first explanations of LLM internals, training, and reasoning models.

## Why it matters here

Raschka is the author of [[Sebastian Raschka - Using Local Coding Agents]], the vault's most practical guide to running open-weight models in local coding harnesses. His perspective — implement the stack yourself to understand it, then choose the serving engine, harness, and permission model deliberately — anchors the [[Coding Agent Harness]] concept and connects the local-model side ([[Small Language Models]], [[On-Device Reasoning]]) to the agent-tooling side ([[Agentic Loop]], [[Tool Use and Function Calling]]).

## Notes

- Uses a Mac Mini (M4) and an NVIDIA DGX Spark as his local hardware, alternating Codex and Claude Code as daily drivers while testing local setups.
- Publishes reproducible evaluation code (e.g., the `local-coding-agent-evals` repository) alongside his articles.

## Reasoning effort as a training artifact

[[Sebastian Raschka - Controlling Reasoning Effort in LLMs]] extends his role in this vault from
practical local-model guidance into post-training mechanics. It surveys six models' approaches
(DeepSeek V4, Nemotron 3 Ultra, Kimi K2.5, GLM-5, Qwen3, Inkling) to learned modes, external
trace budgets, and token-efficient policies, not six identical low/medium/high selectors.
Its `<think>` distinction is between format delimiters and reasoning ability, not proof that
traces are irrelevant to computation. It anchors [[Reasoning Effort Control]].

Characteristically, he marks the boundary of his own evidence: GPT-5.6's internals are unknown, and
his proposed diagram is labelled "a possible implementation, not a confirmed description." That
labelling discipline is why his posts are usable as reference material in this vault.

## Debunking as a contribution

[[Sebastian Raschka - OpenAI Astra and Looped Transformers]] is a different kind of post from his usual
implementation-first explainers, and useful to this vault for that reason: it is a **short corrective written
against press coverage.** The claim under repair was that OpenAI's Astra uses a "recurrent depth" technique that
obscures the model's chain of thought. His reply separates two things the coverage had merged — that looping is
*"just reusing layers,"* and his hypothesis that greater per-token capacity could reduce explicit
reasoning without recurrence, since *"we would get the same effect if we were scaling up the model size."*

The characteristic discipline is intact. He states what he is reasoning from (published models described
similarly, not Astra itself), relays Nanbeige's **~75% token-efficiency retention at two passes** as the
publisher's figure rather than as verified, allows that the journalist may have meant a different technique, and
labels the latent-computation account as *"the only plausible interpretation"* rather than as fact. His verdict
is proportionate rather than dismissive: *"Astra may be a really good model, but this shouldn't be about this
'looped transformer aspect,' which is just a tiny architectural tweak."*

He anchors [[Recursive Architectures]] with this vault's first shipped configuration for layer reuse, and
supplies the correction that reframes [[Chain-of-Thought Monitoring]].

## The September 2026 Astra analysis: looped transformers and hidden reasoning

[[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]] is the longer Substack
treatment that follows his shorter September 2 note, and it is characteristic of how he reads a model
release: separate what the lab claimed from what the architecture implies, and say which parts are
unverified.

The analysis holds two things apart that the release conflated. **Looping** — reusing the same weights for
multiple passes to buy depth without parameters — is an architectural claim with its own literature.
**Hidden reasoning** — reasoning that does not surface as readable tokens — is a monitorability claim. The
discipline of the piece is that it records Astra's **monitorability regression as real but not attributed
to looping**; the two arrived together, which is not evidence that one caused the other.

That restraint is why the source is useful to the vault: the monitorability result propagates to
[[Chain-of-Thought Monitoring]] as a measured regression, while the causal story stays an open question on
[[Recursive Architectures]] and [[Latent-Space Reasoning]].

## Independent classification evidence and a calibration distinction

[[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
combines a historical classification tutorial with an unaffiliated, self-funded
**jev-1.13.0 evaluation on 25,000 IMDb reviews**. Choice scores **96.47%**, but nondeterminism,
unknown contamination, and task scope prevent a general model ranking.

His methodological contribution is to keep typed output, probability semantics, calibration,
and policy separate. Choice concentration `confidence` is not the winning probability, and the
published RLCR method he explains is not Jev's undisclosed RLCD. Both cross-entropy and Brier loss
are proper scoring rules; a plausible architecture reconstruction remains a hypothesis. This
continues the author's distinction between observed results and proprietary-recipe speculation.

## Reading an architecture alongside a memory measurement

[[Sebastian Raschka - Mistral 5 Architecture Notes]]

Raschka's local model comparisons separate allocated context from actual input. Replaying a 30,720-token
prompt at two window settings showed that about half the 20.7 GiB difference came from llama.cpp compute
buffers, a cost a cache-only estimate would miss.

## Related pages

- [[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
- [[Typed Probabilistic Decision Models]]
- [[TypeSafe AI]]
- [[Reward Design for RL]]

- [[Sebastian Raschka - Using Local Coding Agents]]
- [[Coding Agent Harness]]
- [[Small Language Models]]
- [[On-Device Reasoning]]
- [[AI Knowledge Base Overview]]
- [[Reasoning Effort Control]]
- [[Reasoning Compression]]
- [[Test-Time Scaling]]
- [[Sebastian Raschka - Controlling Reasoning Effort in LLMs]]
- [[Sebastian Raschka - OpenAI Astra and Looped Transformers]]
- [[Recursive Architectures]]
- [[Chain-of-Thought Monitoring]]
- [[Latent-Space Reasoning]]
- [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
