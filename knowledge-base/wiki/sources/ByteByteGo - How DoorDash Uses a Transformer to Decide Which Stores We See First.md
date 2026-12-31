---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-31-bytebytego-doordash-store-ranking-transformer
source_title: "How DoorDash Uses a Transformer to Decide Which Stores We See First"
source_author: "ByteByteGo"
source_url: "https://blog.bytebytego.com/p/how-doordash-uses-a-transformer-to"
tags:
  - source/summary
  - recommendation-systems
  - ranking
  - transformers
  - ml-systems
source_ids:
  - src-2026-12-31-bytebytego-doordash-store-ranking-transformer
status: active
---

# ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First

## Summary

This is a ByteByteGo explainer that relays one DoorDash engineering post, "Shipping DoorDash's First
Production Transformer for Homepage Store Ranking". That post is the article's only reference, and it
is not in this vault. The article carries the publisher's disclaimer that it "is based on publicly shared
details from various sources". It opens with a sponsored block for Google Antigravity, which is not part
of the article and is excluded here.

The story is about adding a sequence model to an existing production ranker, not replacing it.

- **Before.** DoorDash's homepage store ranker was a multi-task network. It saw customer history mostly
  as pre-computed aggregates such as counts and recency buckets.
- **Data first.** DoorDash rebuilt its attribution data so that click and conversion histories became
  timestamped event sequences.
- **Then the model.** It added a Transformer that reads those sequences, pools the result, and passes it
  into the existing ranking layers. Those are the Multi-gate Mixture of Experts (MMoE) and Deep and
  Cross Network (DCN).

A large part of the article is about fitting the new model into the existing serving budget: compressing
store-ID embeddings, modernizing block components and bucketing numerical features. The reported
outcomes are offline AUC gains relative to the previous ranker, plus a global A/B test of about three
weeks whose results are given only as directions.

The opening coffee-versus-tacos morning and the pizza-and-sushi customers are teaching examples, not
DoorDash data.

## Key claims

### Where the ranker sits

DoorDash builds homepage recommendations in five stages:

1. **Store Retriever** selects eligible candidate stores for each carousel.
2. **Store Ranker** scores each candidate for this customer.
3. **Horizontal Blender** combines those predictions with business objectives to order stores within a
   carousel.
4. **Vertical Ranker** compares carousels within related groups.
5. **Vertical Blender** brings the groups together, balancing likely intent with variety, discovery and
   long-term value.

The work described is on stage 2, whose predictions "provide the primary personalization signals".

- **Two predictions.** The ranker estimates both how likely a customer is to click a store and how
  likely they are to place an order.
- **One multi-task network.** Earlier versions "often needed separate models for different objectives".
  The team moved to a multi-task deep neural network (DNN).
  - DCN learns how features interact.
  - In MMoE, each task has a gate that weights a set of shared experts.
- **The limitation.** According to the article, "Much of the customer's historical behavior had already
  been summarized before reaching the model". Aggregates "could lose information about the order and
  timing of individual events".

### Data first, then the model

- **Attribution rebuilt.** Before adding the Transformer, DoorDash rebuilt its attribution system. It now
  connects interactions to outcomes across the entire app rather than just the homepage, which also
  provided "richer training labels".
- **Sequences.** Click and conversion histories were reorganized into sequences that record when each
  interaction happened.
  - Click histories were capped at 500 interactions, because retrieving hundreds of events slows the
    homepage while the customer waits.
  - Conversion histories were small enough to leave uncapped.
- **Embeddings.** Each interaction is represented by combining embeddings for the store, the action and
  its temporal context.
- **Attention example.** The article shows weights of 40%, 50% and 10% for three events when updating
  one sushi order. This is an illustration, and the article says such weights "don't represent the
  probability of the customer ordering sushi".
- **An added component.** The Transformer is "an additional component" inside the existing network.
  - Its outputs are pooled using averages and maximums, ignoring empty positions.
  - The pooled output is combined with candidate-store features, customer information and request
    context.
  - The existing MMoE and DCN layers then predict clicks and conversions.

### Fitting it into production

- **Serving budget.** The model "had to run on its existing serving infrastructure", within "strict limits
  on processing time and computational cost".
- **Embedding table.** With "millions of distinct store IDs", the store-ID embedding table was a
  surprisingly expensive part of the design.
  - Frequency-based hashing plus shared embedding tables "reduced the model from approximately 160
    million parameters to 10 million parameters".
  - The article calls this "a reduction of around 94%" and adds that "the smaller model also performed
    better in offline evaluations".
- **Block changes.** Three changes "collectively improved offline ranking quality", with no figures for
  each: SwiGLU, RMSNorm, and moving normalization ahead of each block's main operations (pre-norm).
- **Percentile bucketing.** This targets numerical features whose values "could behave differently in
  production compared with training".
  - Selected features are split into about 100 ranges based on their distribution, each with its own
    learned embedding. In the article's example, 0.018 and 0.020 both fall into bucket 26, while 0.023
    falls into bucket 29.
  - Percentiles are computed on non-default values, because most customers have zero for many
    engagement features.
  - Bucketing is applied only to the most important features, because each additional embedding adds
    computational cost.

### Results

- **Offline.** Before the store-embedding optimization, the Transformer model improved AUC "by 0.88%
  relative to the previous ranker". After it, the relative improvement reached 1.15%. These are relative
  improvements, not AUC points.
- **Online.** DoorDash ran a global A/B test "lasting approximately three weeks".
  - The overall order rate increased, "with particularly great improvements among less frequent
    customers".
  - Customers became more likely to order from merchants they had never tried, with improvements in
    newer categories.
  - Customers with limited interaction histories "experienced some of the best improvements".
  - However, "DoorDash didn't disclose the exact percentage increase in orders or the annualized order
    value impact."

### Next steps, stated as exploration

- **A pointwise ranker.** The production ranker scores each candidate independently, which the article
  calls pointwise ranking. A store that never reaches the retriever's shortlist cannot be recommended.
- **Generative recommendation.** DoorDash is "exploring" training a model to predict a customer's next
  action from their previous ones, while keeping its existing customer-store features.
- **Semantic IDs.** DoorDash "has experimented with semantic IDs", which group stores by similarity. The
  aim is to help newly added stores that have very little interaction history.

## Why it matters

[[Semantic Recommendation Systems]] argues that representation is part of the model. This article is a
ranking-side example of that point. The gains described come from changing what the ranker sees, while
the downstream multi-task architecture stays in place:

- sequences instead of counts;
- learned buckets instead of raw values;
- attribution across the whole app instead of only the homepage.

In the vault's reading, it also shows how much of adding a Transformer to a high-traffic ranker is
systems work, under "strict limits on processing time and computational cost". A "surprisingly
expensive part of the architecture" was the store embedding table, and compressing it went with better
offline quality.

For the [[ByteByteGo]] relay pattern, the article reports a quantified comparison against a baseline:
offline AUC relative to the previous ranker. The figures are DoorDash's, though, and the online result
is still given by direction only.

## Tensions / open questions

- **Secondhand evidence.** These are DoorDash's figures relayed by ByteByteGo. There is no absolute AUC,
  no confidence intervals and no online effect size. Despite the emphasis on serving limits, there are
  no latency or serving-cost numbers.
- **Which change caused which gain.** The 1.15% figure follows the store-embedding optimization. The
  article does not say whether the SwiGLU, RMSNorm, pre-norm and bucketing changes are included in
  either AUC figure, or how much each contributed. Saying the changes "collectively improved" quality
  is not an ablation.
- **What was compressed.** The 160 million to 10 million reduction is described as reducing "the model".
  The article does not say whether it counts only embedding parameters or the whole ranker.
- **Two different limits.** The pointwise-ranking paragraph mixes two separate limits. Scoring
  candidates independently is a ranking issue; a store missing from the retriever's shortlist is a
  retrieval issue. Generative recommendation that produces candidates would change the pipeline more
  than a ranking fix would.
- **Semantic IDs are untested here.** No result is reported for them, and nothing is said about invalid
  or stale IDs, an open issue on [[Semantic Recommendation Systems]].
- **Two kinds of cold start.** Customers with limited interaction histories saw "some of the best
  improvements" from the Transformer. New stores with little history are the separate cold-start
  problem that semantic IDs target.

## Affected pages

- [[Semantic Recommendation Systems]]
- [[ML Systems at Scale]]
- [[DoorDash]]
- [[ByteByteGo]]

## Raw capture

- [[knowledge-base/raw/sources/How DoorDash Uses a Transformer to Decide Which Stores We See First]]

## Citations

- Source URL: <https://blog.bytebytego.com/p/how-doordash-uses-a-transformer-to> (the email tracking and
  subscriber parameters have been removed).
- Attribution: ByteByteGo, from the capture's author field. The article has no individual byline.
- Date: published 2026-12-31 according to the capture.
- Underlying source (not in the vault): DoorDash Engineering, "Shipping DoorDash's First Production
  Transformer for Homepage Store Ranking",
  <https://careersatdoordash.com/blog/homepage-store-ranking-transformer/>. Every figure is DoorDash's,
  as relayed by ByteByteGo.
- Excluded: the sponsored "Build with Gemini in Google Antigravity" block.

## Related pages

- [[Semantic Recommendation Systems]]
- [[ML Systems at Scale]]
- [[DoorDash]]
- [[ByteByteGo]]
- [[Transformer Architecture]]
- [[Mixture of Experts]]
- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[vLLM-GR Team - Announcing vLLM-GR]]
- [[ByteByteGo - Three LLM Search Architectures for Delivery Platforms]]
- [[ByteByteGo - DoorDash Dispatch - Building a Lightning-Fast Delivery System]]
- [[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]]
