---
type: source-summary
created: 2026-12-04
updated: 2026-12-11
source_id: src-2026-11-25-cheng-platos-key
source_title: "Plato’s Key"
source_author: "Vivien Cheng, Jerry Liu, Morris Yau, Chris Ré (Hazy Research, Stanford; recovered from the canonical page, see Citations)"
source_url: "https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key"
tags:
  - source/summary
  - interpretability
  - representation-learning
  - latent-communication
source_ids:
  - src-2026-11-25-cheng-platos-key
status: active
---

# Plato's Key

## Summary

A Hazy Research (Stanford) blog post that tests the **Platonic Representation Hypothesis** (PRH),
the claim that "neural networks converge toward a shared representation of reality", with a
functional test instead of a similarity score. The question is: **"Can one LLM use another’s
representations in place of its own, without gradient descent?"**

The setup is a single hidden-state swap. A *recipient* model prompted with "The capital of Germany
is" answers "Berlin". The authors take a *donor* model's hidden state at the token "France", apply
"a **rotation and one global scale**, fit in closed form", and swap it in for the recipient's state
at "Germany". The recipient's answer flips to "Paris". If the answer flips, the representation has
transferred.

Across **20 model pairs** drawn from **12 base LLMs from eight families (1.5B–27B parameters)**, the
rotation reaches a **median 41%** transfer accuracy on held-out facts, against **55%** for the
within-model reference (self-swap). Chains of rotations through a third model nearly match direct
rotations, a rotation restricted to **256 principal components** keeps a **median 74%** of the
full rotation's accuracy, and rotated donor keys recover **18%** of a recipient's "dark memories"
(facts it stores but fails to recall). The authors read this as "functional evidence for the PRH:
the representations are not just similar but partly interchangeable". All results are first-party,
on factual recall only, in base models only.

## Key claims

### The method: swap the key, not the value

The authors adopt the view that factual recall "resembles a key–value lookup": early-to-middle
layers build a **key** at the last subject token ("France"), and later layers use it to retrieve
the **value** ("Paris") from the weights. They swap only the key and leave the recipient's later
layers to do the retrieval.

The map is an **orthogonal Procrustes** rotation computed "via a thin SVD" on mean-centred key
matrices, plus a global scale chosen "to roughly match the recipient’s overall spread". "Rotation"
here "includes reflections and semi-orthogonal maps between different hidden dimensions" (model
widths range from 1,536 to 5,120). It is fit "on fewer than 5,000 training facts that both LLMs
recall". The equations themselves did not survive the capture.

Evaluation uses **8,800 facts** across **16 relations** (such as capitals and authors). For each
pair, only facts both models recall on their own are used. Facts are split **by subject** into
train, validation, and test sets. The map is fit on training facts, the swap layers (one in the
donor, one in the recipient) are chosen to maximise **validation** transfer accuracy, and **test**
results are reported. Transfer accuracy is "the percentage of swaps that make the recipient
generate the donor’s answer".

### A rotation transfers factual keys about three-quarters as well as the model's own key

- **Median 41%** transfer accuracy (range **34–46%**). Self-swap, which replaces the recipient's
  "Germany" key with its own "France" key, reaches a **median 55%**. It does not always flip
  either, because "information about 'Germany' remains in other tokens and layers".
- The rotation retains a **median 73%** of self-swap accuracy (range **60–93%**). Retention is
  "similar for cross-family and within-family pairs (**75%** vs. **69%**)". Cross-family pairs are
  nominally the higher of the two.
- Random and shuffled rotations are among **11 controls**. The best control per pair reaches
  **0.6%–2.2%**.

### More flexible maps rarely do better

At the same swap layers, ridge regression without rescaling, a whitened rotation, and a trained MLP
"significantly outperform our rotation in only **7%** of comparisons" (Holm-corrected *p* < 0.05).
The figure gives per-map counts out of 20 pairs. Ridge regression and the trained MLP are each
better in **1**, not significantly different in **8**, and worse in **11**. The whitened rotation is
better in **2**, not different in **13**, and worse in **5**.

Rescaling changes the picture. Rescaled ridge is better than the rotation in **4** pairs, not
different in **13**, and worse in **3**; the post calls it "competitive". A least-squares scale is
never better (no difference in **7**, worse in **13**). The authors infer that "keeping the
recipient’s usual scale matters, and least-squares fits underestimate it." Even with **no paired
facts**, Wasserstein Procrustes reaches "a median **87%** of our rotation’s accuracy". It is worse
than the rotation in **16** of 20 pairs and never significantly better.

### Geometric similarity picked the wrong layers

The PRH paper's primary metric, mutual nearest-neighbour similarity (**mKNN**), was used as an
alternative way to choose swap layers. It yields a **median 4.5%** transfer accuracy, "about a tenth
of what selecting by transfer accuracy achieves". mKNN "usually peaks within the first **5%** of
the recipient’s depth, while transfer accuracy peaks at **22–38%** of the depth." The post's
conclusion is that "representations can be geometrically similar without being functionally
interchangeable."

### Rotations chain and survive compression

- **Chaining.** Composing A→B and B→C maps without running B retains a **median 99%** of the direct
  A→C rotation's accuracy. "Of the **47** chains, **40** retain at least **95%** ... and none falls
  below **92%**." Per-chain figure labels run from **92.3%** to **103.4%**. **33** of the 47 chains
  route through Llama-3.1-8B as the middle model. This count is taken from the per-chain figure
  labels; the text does not state it.
- **Compression.** Projecting each model onto its top principal components, fitting the map, and
  setting the recipient's remaining components to their training mean gives a median relative
  accuracy of **4%** at 16 components, **74%** at 256, and **87%** at 512. Figure labels add
  **90%** at 1,024, consistent with "diminishing gains beyond 256 components".

The authors suggest that "rather than a map for every pair, each LLM might need just one rotation
into a shared, lower-dimensional space." Their Figure 6, which aligns all 12 models in one
coordinate system, is captioned with a question mark and is described as idealized. It is a
hypothesis, not a result.

### Rotated keys unlock "dark memories"

Building on prior work showing that models store facts they fail to recall, the authors collect
**2,600 misses**. These are test facts the donor recalls on a direct prompt but the recipient does
not. A miss counts as a **dark memory** if the recipient passes at least one of three checks:
correct with three in-context examples, correct under a paraphrase, or ranking the right answer
first among up to 50 same-relation answers. **56%** of misses (**1,463**) qualify. Swapping in
rotated donor keys recovers **267** of them (**18%**) "without updating any weights". No control
recovers more than **1.1%**. The authors call this a "proof of concept" and conclude that "some
failures of factual recall can be rescued by changing the key rather than the weights."

### Directions the authors propose

The authors name two directions. The first is to understand the shared geometry and test whether
the result extends to "multi-hop reasoning, post-trained LLMs, larger models, and other
modalities". The second is efficiency: "porting knowledge across models without retraining,
reusing each other’s hidden states for cheaper inference, and communicating directly through
latent representations (*Neuralese*)." The authors also tie the result to their lab's earlier "MLPs
as Hebbian memories" view, which the vault has not captured.

## Why it matters

This is the vault's first evidence that a **rotation and one global scale**, fit in closed form, can
move a single causally used hidden state between independently trained models. The prior cases of
cross-model state transfer, in [[Ben Dickson - Cross-Model KV Cache Handoffs]], map the whole KV
cache, either with a ridge-regression fit (also without backpropagation) or with a trained fuser.
This source shows a much smaller object, one hidden state at the subject token, moving with only a
rotation and a scale. That bears on
[[Latent-Space Reasoning]], where latent communication between models is treated as an
optimization without guarantees.

The mKNN result is an interpretability-method finding. The PRH paper's primary similarity metric picked swap
layers that transfer about a tenth as well as layers picked by a functional test. That is the same
discipline [[Interpretability Evaluation]] applies elsewhere: a reading must be checked by a test
that can lose. The swap itself is an intervention-based test of the kind
[[Mechanistic Interpretability]] treats as stronger than a correlation.

## Tensions / open questions

- **Scope is narrow.** The evidence covers single-hop factual recall, base models only, and
  1.5B–27B parameters. The authors list multi-hop reasoning, post-trained models, larger models,
  and other modalities as untested.
- **"Shared space" is extrapolated.** Chaining and compression are consistent with a common
  lower-dimensional geometry, but the 12-model joint alignment (Fig. 6) is posed as a question.
  Most chains also pass through one hub model (Llama-3.1-8B), so the median 99% is not a uniform
  sample of all triples.
- **The headline depends on a layer search.** Swap layers are chosen by validation transfer
  accuracy, which is held out from test. The mKNN comparison therefore pits a metric chosen for
  geometry against one chosen for the very outcome being measured; it shows mKNN is a poor layer
  selector, not that geometric similarity is uninformative everywhere.
- **Partial interchangeability.** The rotation keeps a median 73% of self-swap, and self-swap
  itself reaches only a median 55%. In a majority of rotated swaps (median 41% success) the
  recipient does not produce the donor's answer.
- **Dark-memory definition is operational.** It rests on three behavioural checks, and 18% recovery
  is a proof of concept with no weight updates. Whether the rotated key supplies a better key or
  simply biases toward the donor's answer is not separated beyond the controls (max **1.1%**).
- **Neuralese and cheaper inference are proposals**, not measured systems. Nothing here addresses
  provenance or inspectability of latent messages, a concern recorded on [[Latent-Space Reasoning]].
- **Adjacent security reading (vault inference, not the authors').** [[Embedding Inversion]]
  records cheap linear maps between embedding spaces. Wasserstein Procrustes reaching 87% here
  *without paired facts* suggests internal states may be alignable with little supervision. The
  source does not discuss this.
- **First-party, single-lab results.** Significance testing is reported for map comparisons, but
  there are no error bars on the dark-memory numbers, and no code release is mentioned in the
  capture.

## Affected pages

- [[Latent-Space Reasoning]]
- [[Mechanistic Interpretability]]
- [[Interpretability Evaluation]]
- [[Model Routing]]

## Raw capture

- [[knowledge-base/raw/sources/Plato’s Key]]

## Citations

- Canonical URL: <https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key> (captured with a
  `?utm_source=tldrai` tracking parameter, removed here). Captured 2026-11-28.
- The capture's frontmatter has no author or published date. A read-only fetch of the canonical
  page on 2026-12-04 recovered the byline **Vivien Cheng, Jerry Liu, Morris Yau, Chris Ré** and the
  date "Nov 25, 2026". The capture body alone names only "Vivien" as the contact
  (vicheng@stanford.edu). The `source_id` date (2026-11-25) comes from the URL and matches the
  recovered date. No figures were imported from the web fetch.
- Capture gaps: the "Our main findings:" list is empty in the capture, and the Procrustes and scale
  equations are missing ("Let be the mean keys ..."). The Figure 5 animation's accessibility label
  describes a "Nice"/"Italy"/"France" example, while its visible text and caption use
  "Interstellar"/"Denis Villeneuve"/"Christopher Nolan". This summary follows the caption.
- The model list (Llama-3.1-8B, Llama-3.2-3B, Mistral-7B, Falcon3-7B, Granite-3.1-2B, DeepSeek-7B,
  GLM-4-9B, Qwen2.5-1.5B/7B/14B, Gemma-2-9B/27B) and the per-pair and per-chain values come from
  figure labels in the capture.

## Related pages

- [[Latent-Space Reasoning]]
- [[Mechanistic Interpretability]]
- [[Interpretability Evaluation]]
- [[Ben Dickson - Cross-Model KV Cache Handoffs]]
- [[KV Cache]]
- [[Embedding Inversion]]
- [[Qwen]]
