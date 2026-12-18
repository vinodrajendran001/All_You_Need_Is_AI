---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-17-meta-anonymizing-unstructured-data
source_title: "A Framework for Anonymizing Unstructured Data"
source_author: "Paul Rotilie and Sergey Volnov"
source_url: "https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/"
tags:
  - source/summary
  - privacy
  - training-data
  - synthetic-data
  - llm-as-judge
source_ids:
  - src-2026-12-17-meta-anonymizing-unstructured-data
status: active
---

# A Framework for Anonymizing Unstructured Data

## Summary

On the [[Meta]] Engineering blog, Paul Rotilie and Sergey Volnov describe how Meta anonymizes
free-form user text, such as "some of the posts people make in Facebook Groups", before using it
to train models. The goal is for models to "learn useful patterns from these data, not personal
details about our users." The framework has six steps. Steps two to four use models: a fine-tuned
named-entity recognizer finds identifiers, an LLM decides which ones actually identify someone,
and synthetic replacements are inserted. The fifth step is a quantitative release test called
Residual Identifiability Risk (RIDR), built around a modeled "motivated intruder" and estimated
with a calibrated LLM judge. The post is first-party. It gives no benchmark numbers for its
detector and no external audit, and the strength of RIDR depends on intruder parameters the
authors choose.

## Key claims

### Six steps

1. **Remove structured metadata.** Strip anything that links content back to an account, such as
   an Instagram or Facebook name or ID.
2. **Detect identifiers.**
3. **Assess identifiability risk.**
4. **Remove or replace** risky identifiers.
5. **Measure residual identifiability** (RIDR).
6. **Ring-fence** the transformed data.

The description focuses on text. The authors say the exact process varies by data type and
"we expect it to evolve alongside AI".

### Detection: PriNER plus a toolbox

The main detector is PriNER, an in-house fine-tuned GLiNER model with an mmBERT backbone ("an
encoder-only language model trained on over 1,800 languages"). It labels exact spans and can "use
surrounding context" rather than fixed patterns. Meta says it "is also less compute-intensive than
LLM inference". It detects "31 granular personal identifier types" across 63 languages. Its
training data mixes human-annotated text with synthetic examples so that rare identifiers such as
passport numbers are covered. Benchmarked on Facebook and Instagram content, Meta says PriNER
"performs as well or better" than leading tools "across most languages and use cases". No figures
or competitor names are given. Other detectors include a fine-tuned OpenAI Privacy Filter, regex
libraries and LLM detectors.

### Risk assessment: the fewer-than-100 rule

An identifier "must be removed or replaced" if the identifiers in a piece of content could
"narrow someone down to fewer than 100 people". The threshold is "chosen to align with
k-anonymity techniques in structured data". Exact group sizes are infeasible to compute, so
"we use LLMs to reason about the group size". Some information is treated as public and exempt,
including public figures in a public context. In the worked example, eight of 14 detected spans
are judged identifiable.

### Replacement with synthetic data

High-risk spans are usually replaced with synthetic data, though they may also be deleted or
redacted. Replacements never use anyone's known PII. The mapping back to the original span "is
deleted so that the replacement can't be reversed". Replacement quality is judged on four axes:

- **Context preservation.** "A Lagos address stays Lagos-shaped".
- **Semantic consistency.** Names, nicknames and pronouns for the same person change together.
- **Factuality.**
- **Coherence.**

### RIDR: a modeled intruder

RIDR is "the number of identifiable documents an intruder would discover before running out of
patience, as a proportion of" the dataset. The modeled intruder:

- has the whole dataset and samples records at random;
- uses a frontier LLM;
- has a patience budget P (a share of the dataset they will waste before giving up) and a
  per-record failure limit k;
- has "perfect identifier detection", which the authors call "very unrealistic but conservative".

The search is modeled as a Bernoulli race. The authors say treating attempts as independent "is
an approximation". The inputs are the real and synthetic identifier rates (n_real, n_synth), the
intruder's accuracy at telling them apart (A_real, A_synth), P and k. The rates are estimated by
"an LLM judge, calibrated to a human-annotated 'golden dataset'".

Data counts as anonymous at **RIDR ≤ 1%**. With P=20%, k=1, A_real = A_synth = 75%, and about three
identifiers per record (Poisson), the recall needed to pass is:

| Identifiable share | Implied recall needed |
|---|---|
| 10% | **92.52%** |
| 20% | **96.36%** |
| 30% | **97.60%** |
| 50% | **98.36%** |

For example, 90% recall at 10% prevalence gives an RIDR of 1.3133%, which fails the bar. The
authors argue the measure is conservative for four reasons:

- the 75% accuracy at spotting synthetic data "likely overstates the intruder's ability";
- detection is assumed to be perfect;
- every hit counts as a full identification, even though many leave a group of up to 100
  candidates;
- RIDR ignores whether harm is actually possible.

### Ring-fencing and trade-offs

Training data passes through a compliance platform that admits only content that has cleared its
mitigations. Table lineage is enforced, policy "explicitly prohibit[s] re-identification", and
access is controlled. A comparison table sets out three tiers:

| Tier | Quality impact | Compute cost |
|---|---|---|
| Direct identifier removal | small | medium |
| This anonymization framework | medium | high |
| Synthetic data generation, where "Meta cannot and does not access the original content" | high, "large distribution shifts" | very high |

Images, audio and video are planned next.

## Why it matters

The vault covers model-mediated data curation (see [[LLM Training Pipeline]]) but had no account
of privacy transformation of user content before training. Here a privacy guarantee rests on an
[[LLM-as-a-Judge]] calibrated to human labels and on LLM group-size reasoning. That makes the
judge's reliability part of the privacy claim. The tiers table also prices the trade-off that
[[Synthetic Data Flywheel]] treats mainly as a quality question: more synthetic substitution
means more privacy, lower fidelity and higher compute.

## Tensions / open questions

- **Detector claim without numbers.** PriNER's "as well or better" claim is self-reported, with
  no figures or named baselines.
- **The bar depends on chosen parameters.** P, k, A_real and A_synth are Meta's assumptions about
  the intruder. A more patient or more accurate intruder changes which datasets pass.
- **The intruder model excludes some attacks.** The modeled intruder is not a skilled
  investigator, has no predefined targets and does not use writing-style inference. Meta says data
  that survives this model "is very likely robust" to other attacks, and calls that a hypothesis
  it intends to test. The limits matter if the attacker is a capable agent rather than a person.
- **Judge error is not reported.** The judge and the group-size LLM are not given published
  error rates, so the uncertainty they add to RIDR is unknown.
- **No external audit.** Consent and policy are asserted, not audited.
- **Two dates.** The URL path is dated 2026/12/16, but the capture's `published` field is
  2026-12-17.

## Affected pages

- [[Meta]]
- [[LLM-as-a-Judge]]
- [[Synthetic Data Flywheel]]
- [[LLM Training Pipeline]]

## Raw capture

- [[knowledge-base/raw/sources/A Framework for Anonymizing Unstructured Data]]

## Citations

- Canonical URL: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>
- By Paul Rotilie and Sergey Volnov on Engineering at Meta. The capture's `published` field is
  2026-12-17, which sets the source ID; the URL path carries 2026/12/16. The captured link's
  `utm_source` tracking parameter was removed.

## Related pages

- [[Meta]]
- [[LLM-as-a-Judge]]
- [[Synthetic Data Flywheel]]
- [[LLM Training Pipeline]]
- [[Reasoning Trace Privacy]]
- [[Embedding Inversion]]
- [[Agent Security and Governance]]
