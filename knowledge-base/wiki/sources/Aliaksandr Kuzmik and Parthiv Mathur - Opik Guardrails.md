---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-17-comet-opik-guardrails
source_title: "Ensure Safe and Reliable LLM Responses with Opik Guardrails"
source_author: "Aliaksandr Kuzmik and Parthiv Mathur (Comet)"
source_url: "https://www.comet.com/site/blog/opik-guardrails/"
tags:
  - source/summary
  - guardrails
  - classification
  - evaluation
source_ids:
  - src-2026-12-17-comet-opik-guardrails
status: active
---

# Aliaksandr Kuzmik and Parthiv Mathur - Opik Guardrails

## Summary

Comet compares a policy that uses pattern checks and specialised classifiers with a prompted Claude
Haiku 5.5 baseline. The company measures time spent on the policy separately from classification quality
on three datasets.

## Key claims

- Clear personal-data patterns can be decided in under 1 ms. Other cases go to a small model that scores
  individual rules. Checking input and output is distinct from authorising an action.
- Across 120 calls per system, the full policy took 126 ms median and 147 ms p95 versus 909 and 1,105 ms
  for the low-effort, thinking-disabled baseline.
- On a mix of 678 malicious and harmless prompts, Opik reports injection recall of 0.94 versus 0.81
  and precision of 0.94 versus 0.97. On 400 news examples its topic macro F1 was 0.90 versus 0.86.
- Personal-data macro F1 reversed the ranking: 0.94 versus 0.97 across 1,238 texts. The quality study
  covered ten types; the timed policy used five.

## Why it matters

The right comparison depends on the cost of a missed case versus an unnecessary block and on the time
budget for every turn.

## Tensions / open questions

Vendor tests with one prompt configuration and public or synthetic examples. A topic classifier can flag
a benign mention. These results do not establish safety on a particular application or end-to-end
response latency.

## Affected pages

- [[Agent Security and Governance]]
- [[Product Evals]]
- [[Opik]]

## Raw capture

- [[knowledge-base/raw/sources/Ensure Safe and Reliable LLM Responses with Opik Guardrails]]

## Citations

- Source URL: <https://www.comet.com/site/blog/opik-guardrails/>
- Attribution: Aliaksandr Kuzmik and Parthiv Mathur (Comet).

## Related pages

- [[Agent Security and Governance]]
- [[Product Evals]]
- [[Opik]]
- [[Andres Cruz - Rebuilding Opik Trace Storage]]
