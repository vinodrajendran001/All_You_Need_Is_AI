---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-10-anthropic-ai-rd-risk-update
source_title: "AI R&D Risk Update: December 2026"
source_author: "Anthropic"
source_url: ""
tags:
  - source/summary
  - ai-safety
  - recursive-self-improvement
  - responsible-scaling
  - capability-measurement
source_ids:
  - src-2026-12-10-anthropic-ai-rd-risk-update
status: active
---

# AI R&D Risk Update: December 2026

## Summary

[[Anthropic]]'s 49-page off-cycle update to its August 2026 Risk Report, dated December 10, 2026,
says an internal model, "Model 7", crosses the RSP v3.4 threshold "Automated R&D in key domains".
It crosses through the second of two routes, "dramatic acceleration" of AI progress, not through
the first, full substitution for Research Scientists and Research Engineers at competitive cost
("within a factor of 5"). Anthropic says its models cannot fully automate AI R&D, but "as
complements to humans, they are capable of accelerating progress significantly". It changes its
description of catastrophic risk from this threat model from "low" to "uncertain", and says
calling it "high" or even "medium" "would be an overstatement". It also lists mitigations, most
prominently a pretraining delay of at least six weeks. The evidence is first-party. Model 7 is not
externally deployed, and much of the underlying data is internal and cannot be checked from
outside.

## Key claims

### The threshold and how it was crossed

The RSP triggers when Anthropic will "observe or expect double the rate of progress" in aggregate
capabilities, plausibly attributable to AI automation. The comparison is with both the expected
rate and the fastest extended rate seen without AI help. A footnote gives the scale: if the
baseline yields a 9× "effective scaleup" per year, doubling the rate "would entail something like
an 81× effective scaleup". The determination was first made "in light of our future expectations",
before Model 7 was deployed. The report says the model now crosses "without reliance on future
expectations". Model 7 is the first individual model treated as "highly capable" under the RSP.
Anthropic crossed the threshold "sooner—and with less generally capable AIs—than we had
expected".

### AECI: a 2.17× slope increase, sensitive to method

The main quantitative evidence is AECI, Anthropic's internal version of the Epoch Capabilities
Index. It is an item-response-theory fit with a logistic link over 500 versions of 206 benchmarks.
The central estimate is a slope increase of **2.17× (95% CI 1.74× to 2.67×)**, with a trend break
around October 2025. The report spells out several choices that move this number:

- **Computer-use scores.** Excluding 15 computer-use scores from early models was decided "after
  seeing its effect". Including them gives **1.78×**.
- **August method.** The method from August (released models, public dates) gives **1.9×**, and
  about **1.5× to 1.6×** if the computer-use scores are also added back.
- **Link function.** A log-log link gives **4.0×** and a complementary log-log link gives
  **1.1×**. The logistic link "fits our dataset the best". METR found a range of 1.1× to 2.9× in
  October.
- **Robustness test.** On October data, 252 method combinations, each run on 100 random benchmark
  subsets, put 95% of results between **1.0× and 3.2×** (median 2.1×). That test has not been
  repeated on current data.
- **Data audit.** An audit logged "well over 1,000" potential issues and made more than 600
  corrections. During the audit the estimate moved from 2.02× down to a low of 1.57× before
  reaching 2.17×. Remaining issues could move it "±0.2× or so".
- **Output cap.** Epoch's runs for recent models had a 128,000-token output cap.
- **Saturation.** Near Model 7, the benchmarks are about one-fourth as discriminating as they are
  around AECI 150.

The report calls AECI scores "not directly comparable" to earlier system cards and risk reports.
It also treats AECI as a lagging indicator: the trend break does not date the threshold crossing.

### Attribution: from mostly non-AI to "likely substantially AI-driven"

Slack polls gave an average self-reported speedup of 12× for Model 4. Anthropic expects these to
be overestimates and sets them aside. In researcher interviews, reported gains rise from little or
none before mid-2025 to speedups of "around 2× or more" by September 2026. No systematic
interviews have been done since September. The report says fully autonomous production
contributions now occur but "are still not a large contributor". It describes this as an update on
METR's October "signs of life". Its overall reading is that the 2025 acceleration was mostly not
AI-driven, while the late-2026 acceleration "seems likely to be substantially AI-driven". Speedups
of 2× or more are "very plausible (though with significant uncertainty)". Anthropic also says it
has no good way yet to estimate how fast progress could go if it were not deliberately paced.

### Mitigations

The listed mitigations are:

- **Pretraining delay.** The next major pretraining run is delayed by at least six weeks, from
  November 2026 to January 2027. Smaller R&D and post-training continue.
- **Staff moves.** Dozens of technical staff have moved to safety work, and "over 100 more" are
  moving.
- **Risk assessments.** Assessments are written before RL and before internal deployment, and the
  Responsible Scaling Officer must approve them. Deployments are staged.
- **External access.** A [[METR]] team has employee-comparable access.
- **Waiting period.** An experimental 14-day wait before a new frontier model is used for
  capabilities research. It "was not in effect for the models in this report".
- **Security.** Restricted clusters now run all Model 7 internal deployments. Anthropic says it
  has found and fixed "over 18,000 security issues".
- **Monitoring.** Internal-deployment monitoring has been strengthened, "though important gaps in
  our monitoring remain".

Anthropic says substantial further acceleration "might become technically feasible in the next
3–12 months".

### Roadmap scorecard and industry conditions

Four of five Frontier Safety Roadmap goals are reported as done. An automated red-teaming system
matched or beat the best human bounty submissions on all 24 question-classifier pairs and won 23,
in 24 to 48 hours. Current monitoring is estimated to surface egregious sabotage with "around
medium probability". Anthropic "would most likely miss" sabotage by a model that tried only once
or acted very strategically. Industry-wide safety recommendations are not met; the security
recommendation is roughly RAND SL4. Anthropic's best guess is that at least one competitor will
soon have a model comparable to or stronger than Model 7.

## Why it matters

This is the first time in the vault that a frontier lab has declared, under its own scaling
policy, that AI-driven R&D acceleration has crossed a threshold. It gives
[[Recursive Self-Improvement]] a first-party data point alongside the external assessment relayed
in [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]. The disclosed
sensitivity of AECI also feeds [[Benchmark Optimization]]: a link-function choice alone spans
1.1× to 4.0×. Its operational responses (delay, staffing, waiting periods, staged internal
deployment) are concrete examples for [[Agent Security and Governance]].

## Tensions / open questions

- **Not comparable with the vault's METR figures.** The vault records METR's 1.9× (95% CI
  1.5–2.8×) and 1.4× with non-Anthropic models. The report says its scores are not comparable with
  earlier outputs, and its 2.17× comes from a revised method. It should not be read as a
  confirmation of, or a disagreement with, METR's numbers.
- **Date discrepancy.** The report refers to "METR's assessment of AI R&D acceleration at
  Anthropic in October 2026". The vault describes that assessment as November 2026.
- **Some choices were made after seeing the result.** The computer-use exclusion was made "after
  seeing its effect", and the audit moved the estimate between 1.57× and 2.17×.
- **The lower end of the interval falls below 2×.** The 2.17× estimate has a CI starting at
  1.74×, and the attribution rests on interviews that stopped in September.
- **Weak counterfactual.** The pacing argument needs a counterfactual that the report says it
  cannot yet assess.
- **Missing companion documents.** The report relies on the Alignment Risk Update and "We Must
  Pace the Frontier, Part 2", and neither is in the vault.

## Affected pages

- [[Recursive Self-Improvement]]
- [[Anthropic]]
- [[METR]]
- [[Epoch AI]]
- [[Benchmark Optimization]]
- [[Agent Security and Governance]]

## Raw capture

- [[knowledge-base/raw/sources/2026-12-10 Anthropic - AI R&D Risk Update December 2026]] (companion note for the PDF)
- Canonical PDF: `knowledge-base/raw/sources/AI_RD_RiskUpdate_Dec2026.pdf`

## Citations

- Local PDF: `knowledge-base/raw/sources/AI_RD_RiskUpdate_Dec2026.pdf` (49 pages), read in full
  from extracted text during ingest. Published by Anthropic, dated December 10, 2026.
- The companion raw note `2026-12-10 Anthropic - AI R&D Risk Update December 2026` was created during
  this ingest to give the PDF a citable raw capture; it records the PDF's hash, size, page count, and
  first Git appearance (2026-12-14). The PDF itself is unchanged.
- **No canonical URL.** The document shows only "anthropic.com" and gives no page address, so
  `source_url` is empty.

## Related pages

- [[Recursive Self-Improvement]]
- [[Automated AI Research]]
- [[Anthropic]]
- [[METR]]
- [[Epoch AI]]
- [[Benchmark Optimization]]
- [[Chain-of-Thought Monitoring]]
- [[Agent Security and Governance]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
