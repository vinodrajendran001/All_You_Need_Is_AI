---
type: concept
created: 2026-08-12
updated: 2026-12-31
tags:
  - concept
  - recommendation-systems
  - retrieval
  - embeddings
source_ids:
  - src-2026-08-12-bytebytego-semantic-feed-retrieval
  - src-2026-05-21-bytebytego-batch
  - src-2026-07-28-bytebytego-delivery-llm-search
  - src-2026-10-08-bytebytego-netflix-genrec
  - src-2026-11-17-bytebytego-instacart-query-understanding
  - src-2026-11-24-vllm-gr-announcement
  - src-2026-12-31-bytebytego-doordash-store-ranking-transformer
status: active
---

# Semantic Recommendation Systems

## Definition

Semantic recommendation systems retrieve, generate, or rank candidate items using representations of content meaning and user interests, often combined with historical engagement or collaborative behavior.

## Why it matters

Behavioral engagement is scalable but easy to game and weak during cold start. Semantic models can connect users and items before interaction history exists, retrieve long-tail content, and encode topic relationships that surface matching cannot capture.

## Current synthesis

### Shared two-stage shape

Large feeds usually separate:

1. **retrieval**, which cheaply narrows an enormous corpus;
2. **ranking**, which spends more compute on the survivors.

Semantic retrieval changes candidate generation but does not remove ranking, integrity, diversity, or policy objectives.

### Three production architectures

[[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]] compares:

- **Unified dual-encoder retrieval:** LinkedIn maps member and post representations into one embedding space and uses nearest-neighbor search.
- **Specialized ranking funnel:** Meta progressively applies more expensive models while keeping objectives separately tunable.
- **Generative retrieval:** YouTube PLUM generates content-derived semantic IDs, reducing reliance on a large item embedding table while introducing invalid-ID and catalog-update problems.

### Representation is part of the model

Structured features must be encoded in forms the model can use. Raw popularity counts may be meaningless tokens; ranked buckets, temporal sequences, and model-legible metadata can substantially change retrieval quality.

### Proxy replacement is not objective alignment

Moving from engagement to semantics reduces one class of gaming but does not make relevance equal quality. Semantic systems can amplify stereotypes during cold start, reward topic-shaped bait, or consolidate several failure modes into one model.

## Three production answers to the same question

[[ByteByteGo - Three LLM Search Architectures for Delivery Platforms]] is a useful control on this page's enthusiasm, because it shows three large marketplaces adding LLMs to search and arriving at three different architectures — none of which replaces the retrieval stack:

- **DoorDash** constrains LLM query parsing to its existing taxonomy, so the model resolves ambiguity but cannot invent categories the catalog does not have.
- **Instacart** pairs cached contextual query rewriting for head traffic with online handling for the long tail, spending model calls only where caching cannot reach.
- **Uber Eats** fine-tunes LLM embeddings and serves them through two-tower ANN retrieval — the dual-encoder shape described above, with the encoder upgraded rather than the architecture replaced.

The durable pattern is **LLM augmentation under product constraints**: use the model where it resolves ambiguity or representation mismatch, keep deterministic catalogs and rankers, and let the system already in place shape the design. The article says the infrastructure each company already had "is what determined the answer" and that the specific model was secondary; head-versus-tail traffic encouraged Instacart's cache-plus-online split. That there is no single right answer here is the finding, not a gap in the reporting. See [[DoorDash]] and [[Retrieval-Augmented Generation]].

## Instacart typed its rewrites by relationship

[[ByteByteGo - How Instacart Uses LLMs for Query Understanding]] adds mechanism to the Instacart
line above, again as a secondary account "based on publicly shared details". Categories use a
three-part split. Purchase history proposes candidate category paths, the LLM re-ranks them with
catalog context ("vegan roast" → Meat → Meat Alternatives), and an embedding guardrail drops pairs
below a similarity threshold whose value is not given. Rewrites failed under "a general prompt"
(illustratively, "1% milk" might become "one percent milk"). They worked once split into
**synonym**, **broader**, and **substitute** tasks with separate prompts, examples, and reasoning
guidance, followed by post-processing checks and semantic filters, moving coverage from "about 50%"
of traffic "to over 95%, with more than 90% precision across all three types".

**The two Instacart relays disagree on what 2% and 6% describe.**
[[ByteByteGo - Three LLM Search Architectures for Delivery Platforms]] relays the real-time model
improving "the bottom 2% of queries (the cold-start tail), cutting scroll depth by 6%". The newer
capture separates the two figures: 2% is Instacart's estimate of the share of queries that "required
real-time model inference" (the rest are served from the cache), and the "6% reduction in average
scroll depth" comes from an A/B test on "the tail queries", whose traffic share is not given. Both
are ByteByteGo relays of Instacart's "Building the Intent Engine" post (the earlier one also cites a
second Instacart post, "Supercharging Discovery in Search with LLMs"), neither of which was read, so
the vault records the newer, separated reading without settling which framing matches the original;
one is likely a conflation. The "under 300ms" and "50% to over 95%" figures agree across the two.
Despite its title ("Make People Buy More"), the newer article reports no purchase or revenue metric.
The serving side of the same system is on [[Knowledge Distillation]] and
[[Parameter-Efficient Fine-Tuning]].

## A language-model ranker need not generate a recommendation list

[[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]] adds a different use of an LLM
from YouTube's semantic-ID generation: **GenRec interprets text, then scores existing catalog
items**. A verbalizer selects viewing events and metadata, the model pools a contextual
representation, and a learned head combines it with item embeddings. It can score the whole
catalog or a supplied candidate set; a separate retrieval stage is not mandatory for this design.

The output contract removes one failure mode of open-ended generation: an item outside the scored
set cannot be produced by the ranking head. It does not guarantee fresh eligibility, a useful
ranking, or calibrated satisfaction probabilities. Softmax normalization and semantic correctness
are distinct, just as they are for [[Typed Probabilistic Decision Models]].

The engineering work moves into the input and objectives rather than disappearing. Domain
adaptation is followed by more frequent recommendation post-training, with ranking, language
modeling, and reward-weighted engagement signals. Selecting stronger events, compacting repetition,
and adding richer cold-start metadata reportedly leave about one third of the original context
tokens and a similar serving-cost fraction.

Offline Mean Reciprocal Rank and live product outcomes answer different questions. The secondary
account reports a four-week A/B test on approximately 10% of traffic, with **0.115%** improvement
in an unnamed short-term homepage metric and **0.006%** in an unnamed long-term core metric.
Netflix calls both significant; the capture gives no confidence intervals or metric definitions.
The printed percentages should not be relabelled as percentage-point gains or retention estimates,
and the combined result is not a causal ablation of each component.

## A serving engine for generated semantic IDs

[[vLLM-GR Team - Announcing vLLM-GR]] is the serving side of the generative-retrieval branch above, the
design YouTube PLUM represents. A generative recommender such as OneRec-1.7B reads a user's
interaction history and generates semantic IDs, each only a few tokens long, through a wide beam
search; the post's example returns **128 candidate SIDs** for one feed request. vLLM-GR, built on vLLM,
runs that whole search inside the engine, shares the history's KV cache across beams, and can restrict
generation to IDs present in the item catalog, rejecting any prefix that no catalog item starts with.
Per-stage beam widths and per-parent limits let a service explore more partial IDs than it returns.

The catalog constraint is a partial answer to the invalid-ID problem PLUM raised. It makes every
returned ID an existing item, but it does not make the item eligible, fresh or relevant, and the post
asserts "support for model and catalog updates" without describing how a constraint table is
refreshed. The contrast with Netflix GenRec above is now two-sided: GenRec avoids invalid IDs by
scoring a known candidate set, while vLLM-GR keeps generation and filters it. The evidence is
first-party P99 latency only, with no throughput, recall or recommendation-quality result, and the
production deployments named in its acknowledgements are not quantified.

## What ordered history adds before ranking

[[ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First]] describes a homepage system that still retrieves eligible stores and scores them with existing
multi-task layers. The new Transformer reads ordered interactions, each with store, action and time
information, then passes a pooled representation to the ranker. Two customers with the same recent
counts can therefore present different histories.

The model does not generate the list. Other stages blend business objectives and order carousels.
The reported 1.15% improvement is relative offline AUC after embedding optimization, not a
1.15-point lift in order rate.

## Open questions

- How should semantic relevance be balanced against quality, novelty, diversity, integrity, and creator fairness?
- When does one unified retriever outperform a redundant family of specialist systems operationally?
- How can generative recommenders guarantee valid, fresh, and policy-compliant item IDs? **Updated 2026-11-27:** [[vLLM-GR Team - Announcing vLLM-GR]] filters invalid prefixes during generation with a catalog constraint. Freshness and policy compliance remain open, and its support for catalog updates is asserted without a mechanism.
- Which cold-start inferences are useful personalization versus unjustified stereotyping?

## Related pages

- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[Netflix]]
- [[Typed Probabilistic Decision Models]]
- [[Context Engineering]]
- [[LLM Inference]]
- [[ML Systems at Scale]]
- [[Retrieval-Augmented Generation]]
- [[Model Routing]]
- [[Model Factory]]
- [[ByteByteGo]]
- [[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]]
- [[ByteByteGo - Three LLM Search Architectures for Delivery Platforms]]
- [[DoorDash]]
- [[ByteByteGo - How Instacart Uses LLMs for Query Understanding]]
- [[Knowledge Distillation]]
- [[Parameter-Efficient Fine-Tuning]]
- [[vLLM-GR Team - Announcing vLLM-GR]]
- [[Inference Serving Engines]]
- [[KV Cache]]
- [[ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First]]
