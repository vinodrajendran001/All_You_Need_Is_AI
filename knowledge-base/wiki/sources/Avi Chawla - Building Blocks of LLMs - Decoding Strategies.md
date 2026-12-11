---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-01-18-avi-chawla-llmops-decoding
source_title: "Building Blocks of LLMs: Decoding, Generation Parameters, and the LLM Application Lifecycle"
source_author: "Avi Chawla"
source_url: "https://www.dailydoseofds.com/llmops-crash-course-part-4/"
tags:
  - source/summary
  - inference
  - decoding
  - llmops
source_ids:
  - src-2026-01-18-avi-chawla-llmops-decoding
status: active
---

# Building Blocks of LLMs: Decoding Strategies

## Summary

Part 4 of Avi Chawla's LLMOps crash course on Daily Dose of Data Science explains **decoding**: how
a language model's per-token probabilities become text. The model does not produce text directly; at
each step it computes **logits**, scores for every vocabulary token, which softmax turns into
probabilities, and a decoding strategy picks one token to append before the next step. The chapter
covers greedy decoding, beam search, top-K sampling, nucleus (top-P) sampling and min-p sampling,
with when each tends to work. The title also promises generation parameters and the LLM application
lifecycle, but the capture stops partway through min-p behind a member paywall, so those parts are
**not captured**. It is an educational explainer, not a study: it reports no experiments, and its
claims about quality are general statements with no cited measurements in the captured text.

## Key claims

### Decoding is a separate rule on top of the model's distribution

For a token sequence, the joint probability factors by the chain rule into a product of each token's
probability given the tokens before it, and the model computes that conditional distribution over
the whole vocabulary at every step. The chapter's framing: "Decoding strategies define how a single
token is selected from the probability distribution at each step." Generation is autoregressive:
each chosen token is fed back as input, "continuing until a stopping condition (like an
'end-of-sequence' token or maximum length) is met."

### Greedy decoding

Greedy decoding "always picks the highest probability token at each step". It is "simple and fast
(no extra search)" and gives the single most likely sequence, "or at least a local optimum of that".
Its outputs "often suffer from repetition or blandness", especially in open-ended generation, because
always choosing the highest-probability continuation can "circle back to a previous phrase". It suits
constrained tasks; in translation, greedy "often does well for language pairs with monotonic
alignment" and is used in real-time systems for speed, but is usually not what you want for
dialogue or storytelling where diverse output is wanted.

### Beam search

Beam search keeps several hypotheses: with beam width **B** it expands the top B tokens for each kept
sequence, giving **B²** combinations, and keeps only the top B by total probability. It approximates
the globally most likely sequence and "often yields better results in tasks where the model's
probability correlates with quality". Its downsides in open generation:

- It "can be worse than greedy search for repetition", and "beyond a certain beam size, the output
  quality significantly decreases for storytelling tasks".
- **Length bias**: each extra token multiplies in another probability below one, so shorter
  sequences score higher; "a length penalty is introduced to encourage longer outputs when
  appropriate."

It is favoured where "precision and logical consistency trump creativity": summarization,
translation and code. For conversation or creative generation, "sampling is preferred".

### Top-K sampling

The model samples "from at most the top K most probable options", a simple truncation of the
low-probability tail. A large K (around 100) is close to full sampling; a very small K (2 or 3) gives
limited variation. Truncation tends to improve coherence "because low-probability tokens often are low
for a reason". The drawback is that "a fixed K might be too high in some contexts and too low in
others": with a peaked distribution K barely matters, while with a flat one a fixed K can "prematurely
cut off some plausible options". It remains popular because it is cheap and easy to implement.

### Nucleus (top-P) sampling

Top-P keeps "the smallest set of possible tokens whose cumulative probability is greater than or
equal to P", so the candidate count adapts: perhaps 2 tokens when the model is confident, 20 when it
is not. If the model is 90% sure, top-P = 0.9 "will basically become greedy". The chapter says top-P
quality "is often very good for conversational and creative tasks" and that it "was shown to produce
fluent text" compared with unfiltered sampling, without citing the study in the capture. P still has
to be chosen: "too high P, like **0.99**, brings back long-tail weirdness; too low P, like **0.7**,
might cut off some normal continuations".

### Min-p sampling (capture ends here)

Min-p sets a cut-off relative to the most likely token: keep only tokens at least a fraction (the
min-p value) as likely as the top one. "If your top token has **60%** probability and min-P is set to
**0.1**, only tokens with at least **6%** probability make the cut. But if the top token is just
**20%** confident, then the adapted **2%** threshold lets many more candidates through." The capture
ends at this point.

## Why it matters

The vault discusses the *decode phase* of [[LLM Inference]] in depth (memory bandwidth, KV cache,
batching) but has no plain account of the *decoding rule* that chooses each token, although several
pages depend on it: [[Inference Determinism]] notes that temperature 0 (greedy decoding) "only
removes sampling randomness", [[Reinforcement Learning]] and [[Neural Network Fundamentals]] note
that top-k or top-p truncation breaks positive-probability assumptions in on-policy gradients, and
[[Test-Time Scaling]] lists beam search as a verifier-free search method. This chapter supplies the
basic definitions those pages assume, including the min-p cut-off that no other vault page defines.

## Tensions / open questions

- **The capture is truncated.** A member-only paywall ends it inside the min-p section. Generation
  parameters (temperature and the promised later treatment of top-K and top-P), and the LLM
  application lifecycle named in the title, are not in the capture and are not summarized here.
- **"Four" strategies, five listed.** The text announces "the four major decoding strategies" and
  then describes five: greedy, beam search, top-K, nucleus and min-p.
- **Unsourced quality claims.** That beam quality "significantly decreases" past some beam size for
  storytelling, and that top-P "was shown to produce fluent text", are stated as findings without a
  reference in the captured text.
- **Beam search and repetition.** Calling beam search "worse than greedy search for repetition" is a
  general claim; the chapter does not say under which models, lengths or penalties.
- **Temperature is absent from the captured text**, although it is the parameter most vault pages
  refer to.

## Affected pages

- [[LLM Inference]]
- [[Test-Time Scaling]]

## Raw capture

- [[knowledge-base/raw/sources/Building Blocks of LLMs Decoding, Generation Parameters, and the LLM Application Lifecycle]]

## Citations

- Canonical URL: <https://www.dailydoseofds.com/llmops-crash-course-part-4/>
- By Avi Chawla, Daily Dose of Data Science, LLMOps crash course Part 4, published **2026-01-18**
  ("Published on Jan 18, 2026" in the capture); captured 2026-12-08.
- The capture opens with a member-only notice offering regional pricing, which is excluded here. Its
  repeated "Beam width = 3" lines are image captions that the clipper attached to unrelated
  paragraphs; they carry no content. Equations were images and appear only as LaTeX fragments.
- The opening recap of Part 3 (attention, multi-head attention, causal masking, mixture-of-experts,
  pretraining versus instruction tuning) summarizes an earlier chapter not in the vault and is not
  treated as a claim of this source.

## Related pages

- [[LLM Inference]]
- [[Test-Time Scaling]]
- [[Inference Determinism]]
- [[Speculative Decoding]]
- [[Transformer Architecture]]
- [[Reinforcement Learning]]
- [[Neural Network Fundamentals]]
- [[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]]
