---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-11-cloudflare-clef-2
source_title: "Introducing Clef 2: our most accurate decision model, now on Workers AI"
source_author: "Cloudflare"
source_url: "https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/"
tags:
  - source/summary
  - decision-models
  - cloudflare
  - benchmarks
  - qwen
source_ids:
  - src-2026-12-11-cloudflare-clef-2
status: active
---

# Introducing Clef 2: our most accurate decision model, now on Workers AI

## Summary

A [[Cloudflare]] developer changelog entry, with no named author, announces **Clef 2** (`@cf/cloudflare/clef-2`) on Workers AI. It is the second generation of the open-weight decision models launched in October as Clef and Clef-flash. It is "built on a new mixture-of-experts Qwen4 backbone". The weights are on Hugging Face under Apache 2.0. Cloudflare makes four claims:

- **Accuracy:** "large gains over Clef on classification, reasoning, and tool calling".
- **Speed:** "about 100 ms on a typical request" and "up to 2.7x faster than Clef on long inputs".
- **Images:** up to **32** images per request, against **4** for Clef.
- **Price and API:** the same System One API and price as Clef, "$0.24 per million input tokens, with no charge for output tokens".

The post backs this with three benchmark tables and a latency table. Several of its prose summaries overstate what its own tables show, and those mismatches are recorded below. All Clef 2 scores are Cloudflare's own runs. Competitor scores are "publicly reported results", except Jev on the workflow evals.

## Key claims

### Decision benchmarks against peers

Clef 2 / Clef / Clef-flash / Jev 1.14 / Perplexity Decider v1.3 / Liquid d1.3-ultra / Baseten Bison 1:

| Benchmark | Clef 2 | Clef | Clef-flash | Jev 1.14 | Perplexity | Liquid | Bison |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BFCL | 99.4 | 98.5 | 98.8 | 96.4 | 97.8 | 97.6 | 98.1 |
| ToolRet | 65.3 | 69.1 | 66.2 | 65.1 | 67.6 | 69.3 | 72.9 |
| API-Bank | 94.9 | 91.9 | 93.1 | 86.6 | 87.4 | 87.8 | 89.2 |
| Home appliances | 87.5 | 80.7 | 97.7 | 45.5 | 92.1 | 84.1 | 100.0 |
| When2Call | 96.7 | 72.5 | 65.3 | 81.7 | 91.2 | 92.9 | 94.0 |
| BANKING77 | 96.0 | 94.1 | 90.8 | 79.9 | 92.3 | 92.1 | 92.4 |
| CLINC150+OOS | 99.0 | 97.4 | 66.9 | 90.3 | 94.8 | 94.4 | 97.5 |
| BRIGHT | 47.2 | 47.5 | 38.3 | 47.1 | 48.9 | 47.6 | 48.4 |
| Amazon ESCI | 72.9 | 57.4 | 57.4 | 57.2 | 62.8 | 61.2 | 63.0 |
| PhishNChips | 99.8 | 79.4 | 75.1 | 83.8 | 82.4 | 79.8 | 98.1 |
| MMLU-Pro | 91.0 | 66.0 | 65.2 | 82.1 | 72.2 | 79.3 | 74.9 |
| MuSR | 94.9 | 83.8 | 86.2 | 72.6 | 79.4 | 75.8 | 89.1 |

- The post says Clef 2 "scores higher than Jev 1.14 on every benchmark in the shortlist" and beats the other three "on most of them". Its "largest leads are on classification (Amazon ESCI and PhishNChips) and reasoning (MMLU-Pro and MuSR)".

### Decision Score against frontier-lab decision models

The Decision Score "rewards correct answers and penalizes confident mistakes, from 0 to 100". Clef 2 / Clef / OpenAI GPT-6 Luna (Decisions) / Microsoft-Decision-1.1 / Google Gemini Decision 1:

- When2Call: **99.5** / 77.2 / 79.5 / 95.1 / 80.5
- EvalSafe-O*NET: **95.2** / 85.7 / 85.2 / 88.8 / 87.1
- HLE: **60.1** / 42.6 / 42.6 / 46.1 / 48.7

### TypeSafe workflow evals

TypeSafe's open-source workflow evals "check whether a model's answers lead a real business workflow to the same actions as reference answers from frontier large language models". Clef 2 / Clef / Jev 1.14:

- invoice processing: **72.2** / 64.7 / 71.1
- customer service: 74.5 / 76.3 / **78.3**
- security incidents: **71.7** / 62.9 / 60.8
- agent trace observability: **75.2** / 68.5 / 71.6

The post claims "the best score in three of the four workflows" and an improvement over Clef "by about 7 to 9 points in each of them".

### Latency

Median response times for the same requests, Clef 2 against Clef:
- MMLU: **93** vs 99 ms (1.1×)
- PhishNChips: **109** vs 201 ms (1.8×)
- BANKING77: **147** vs 326 ms (2.2×)
- CLINC150+OOS: **238** vs 593 ms (2.5×)
- API-Bank: **473** vs 1,215 ms (2.6×)
- ToolRet: **677** vs 1,802 ms (2.7×)
- BRIGHT: **1,009** vs 2,429 ms (2.4×)

Response times "depend on input length, the number of questions, and load, so measure them on your own workload."

### Interface

- Up to **32** images per request, or up to **12** "to get a separate answer for each image". No audio or video; Cloudflare points to Clef-omni for those.
- Migration means changing the model ID and selector. "Question types (`noul`, `choice`, and `score`), the 64-question limit, and the response format are unchanged."

## Why it matters

Clef 2 adds evidence for two threads on [[Typed Probabilistic Decision Models]]:

- **The base model is the cost and latency lever.** [[Modaic - Latency Doesn't Lie - Jev Is (Probably) Qwen3.5-35B-A3B]] inferred that Jev runs on a sparse Qwen MoE. Clef 2 is now openly built on a MoE Qwen4 backbone, and its speedups grow with input length (1.1× on short MMLU prompts, 2.4–2.7× on retrieval and tool catalogs). That pattern fits a sparse-attention or MoE base doing less work per input token. The post does not name the variant or explain the gain.
- **Calibration-weighted scoring.** The Decision Score penalises confident mistakes, the property the category is sold on. Clef 2 leads Microsoft-Decision-1.1 by 4.4 points on When2Call and 14.0 on HLE.

Clef also extends the "System One" interface that [[TypeSafe AI]] introduced: a second vendor now ships open weights on the same API. [[Swapnil Talekar - The Decision Model Gold Rush]] had already described the first Clef as a drop-in Jev API replacement.

## Tensions / open questions

- **The workflow summary omits a regression.** The claimed "about 7 to 9 points" holds roughly for the three workflows Clef 2 leads (+7.5, +8.8, +6.7), but Clef 2 *fell* on the fourth, customer service (**74.5** against Clef's **76.3**), which the prose does not mention.
- **"Large gains on tool calling" is mixed.** BFCL and API-Bank rose, but ToolRet fell from **69.1** to **65.3**, and BRIGHT fell from **47.5** to **47.2**. Home appliances stays below Clef-flash (**97.7**) and Bison (**100.0**).
- **"Every benchmark" over Jev is narrow in places:** ToolRet 65.3 vs 65.1, and BRIGHT 47.2 vs 47.1.
- **The latency prose does not match the table.** The text cites "the eight benchmarks with the longest inputs" at "1.9x to 2.7x faster". The table lists seven rows, none at 1.9×, and includes short-input MMLU and PhishNChips. The latency table says "MMLU" while the accuracy table says "MMLU-Pro".
- **Mixed provenance.** Clef 2 numbers are Cloudflare's runs on public test sets. Rivals' numbers are reported figures, so harness differences are uncontrolled. The workflow evals grade against frontier-LLM reference answers, not ground truth.
- **The backbone is unspecified.** "MoE Qwen4" does not say which Qwen4 variant, its size, or how the decision head is trained.

## Affected pages

- [[Typed Probabilistic Decision Models]]
- [[Cloudflare]]
- [[Qwen]]
- [[TypeSafe AI]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Clef 2 our most accurate decision model, now on Workers AI]]

## Citations

- Canonical URL: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/>
- Cloudflare developer changelog, no named author, published December 11, 2026; captured December 15, 2026 (the captured link carried a `utm_source=tldrai` parameter, removed here).

## Related pages

- [[Cloudflare]]
- [[Typed Probabilistic Decision Models]]
- [[Qwen]]
- [[TypeSafe AI]]
- [[Microsoft-Decision-1]]
- [[Baseten]]
- [[Liquid AI]]
- [[Modaic - Latency Doesn't Lie - Jev Is (Probably) Qwen3.5-35B-A3B]]
- [[Swapnil Talekar - The Decision Model Gold Rush]]
- [[Hamel Husain - How To Use Decision Models for Evals]]
- [[Mixture of Experts]]
- [[Benchmark Optimization]]
