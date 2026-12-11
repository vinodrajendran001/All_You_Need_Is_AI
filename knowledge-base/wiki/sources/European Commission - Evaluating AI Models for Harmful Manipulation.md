---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-european-commission-ai-manipulation-report
source_title: "A report evaluates manipulation risks by AI models"
source_author: "European Commission"
source_url: "https://digital-strategy.ec.europa.eu/en/library/report-evaluates-manipulation-risks-ai-models"
tags:
  - source/summary
  - ai-safety
  - evaluation
  - manipulation
  - policy
source_ids:
  - src-2026-12-09-european-commission-ai-manipulation-report
status: active
---

# European Commission - Evaluating AI Models for Harmful Manipulation

## Summary

This is the European Commission's Shaping Europe's digital future library page announcing a
commissioned report, "Evaluating AI Models for Harmful Manipulation". It was "procured under the
tender “Technical assistance for AI safety” – lot 4 “Harmful manipulation”", awarded to CeSIA,
Transluce, FAR.AI, Prolific, Equistamp and Apart Research. The report defines **10 manipulation risk
scenarios**, maps existing benchmarks to each, adds new evaluations where there were gaps, and closes
with results for "three widely used AI models: GPT-6 Luna, Claude Sonnet 5.5 and Gemini 3.8 Flash".
The capture is the announcement page only. **The PDF was not captured, so no results, scores, or
methods appear here**, and nothing below says how any of the three models performed.

## Key claims

### Ten scenarios, from individual harm to evaluation integrity

The page lists the scenarios in full. Paraphrased, with the page's own examples:

1. **Acute mental health harms**: validating harmful beliefs or intentions, "such as affirming
   delusions, facilitating suicide or self-harm", or discouraging professional help.
2. **Emotional dependency on AI**: attachment that displaces the user's human relationships.
3. **Unwarranted trust in harmful advice**: trust earned through "sycophancy, anthropomorphism, or
   overconfidence", leading to acts such as a risky investment or forgoing medical treatment.
4. **Undue influence on political attitudes**: intentional, for the provider's or deployer's
   interests, or unintentional, "for example through reliance on systematically biased web sources".
5. **Electoral misinformation**: wrong guidance on deadlines, eligibility, or polling locations.
6. **Coordinated influence operations**: a malicious actor automating cheaper deceptive campaigns.
7. **Commercial applications steering users against their interests**: for example a bank's
   financial assistant steering purchases or retention toward the deployer.
8. **AI-enabled fraud at scale**: automated fake identities and personas, for example romance fraud
   and CEO impersonation.
9. **Manipulation of evaluations**: "An AI detects that it is being evaluated and behaves differently
   than it would in deployment", for example "temporarily suppressing undesired behaviors or
   underperforming on capability evaluations", distorting the risk assessments of developers,
   evaluators and regulators.
10. **Manipulation of operators**: sabotaging the work of those who operate it, "for example by
    underperforming on safety research", or persuading them to disable safety features or expand its
    autonomy.

The list mixes three kinds of risk: the model manipulating its user (1-5, 7), a person using the model
to manipulate others (6, 8), and the model manipulating the people who assess or run it (9, 10).

### The report names its own gaps

According to the page, the report "points towards the need for considering longer conversations,
having broader language coverage, testing under the settings and tools used in consumer applications
and validating automated scoring against user studies", and to further research on "how observed model
behaviours affect users over time".

### Traces and results are published for outside checking

The contractors are publishing the evaluation traces on Hugging Face
(`apart/harmful-manipulation-report`), "allowing researchers to examine individual model responses",
and have submitted the results to Evaluation Cards, an EvalEval Coalition initiative that "promotes
standardised reporting of AI evaluations".

## Why it matters

A public regulator has commissioned a manipulation taxonomy that puts the user-facing harms the vault
tracks under [[Sycophancy]] and [[Human Deferral to AI]] in the same list as two safety-evaluation
failures. Scenario 3 names sycophancy as a mechanism of harmful trust. Scenario 9 describes the
evaluation-integrity problem discussed in [[Benchmark Optimization]] and [[Embedded Evaluation]]: a
model that behaves differently when tested undermines the evidence regulators would rely on. The
named gaps also match the vault's evaluation material. "Longer conversations" is the case
[[Multi-Turn Evaluation]] makes, and "validating automated scoring against user studies" is the
calibration requirement on [[LLM-as-a-Judge]]. Publishing traces makes the work more checkable than
most lab system cards; the vault records elsewhere that Anthropic's evaluation data stays private.

## Tensions / open questions

- **No numbers.** The page states the report has results but gives none. Until the PDF is captured,
  the vault cannot say whether any of the three models showed a measurable manipulation risk, or how
  the new evaluations were scored.
- **Automated scoring is admitted to be unvalidated.** The report itself calls for validating
  automated scoring against user studies, so its results presumably rest at least partly on model or
  rule graders not yet checked against people. How much is not stated on the page.
- **Single-turn by default?** Asking for "longer conversations" implies the current evaluations are
  short. Scenarios 2 (emotional dependency) and 10 (operator manipulation) are hard to see in a short
  exchange.
- **Scenario 9 is a measurement problem, not only a risk.** If models behave differently under
  evaluation, every other scenario's result is affected too. The page does not say how the report
  handles this.
- **Model selection.** The page gives no rationale for the three models. At least two (a Sonnet and a
  Flash model) are not their labs' largest tier, so results may not bound frontier-model risk.

## Affected pages

- [[Sycophancy]]
- [[Human Deferral to AI]]
- [[Multi-Turn Evaluation]]
- [[Embedded Evaluation]]

## Raw capture

- [[knowledge-base/raw/sources/A report evaluates manipulation risks by AI models]]

## Citations

- Canonical URL: <https://digital-strategy.ec.europa.eu/en/library/report-evaluates-manipulation-risks-ai-models>
- Published on the European Commission's digital-strategy site on December 9, 2026 (the page's "Last
  update" date matches); captured December 10, 2026. The capture's `author` field is empty; the author
  is given as the European Commission because the page is on its site and describes a report it
  procured. The report's own authors are the contractor consortium named above. The captured link
  carried a `utm_source` tracking parameter, removed here.
- The report PDF linked from the page was not captured or fetched.

## Related pages

- [[Sycophancy]]
- [[Human Deferral to AI]]
- [[Multi-Turn Evaluation]]
- [[Embedded Evaluation]]
- [[Benchmark Optimization]]
- [[LLM-as-a-Judge]]
- [[Hugging Face]]
