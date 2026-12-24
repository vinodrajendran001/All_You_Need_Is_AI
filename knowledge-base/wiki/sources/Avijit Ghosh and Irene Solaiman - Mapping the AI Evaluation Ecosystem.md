---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-17-ghosh-solaiman-evaluation-ecosystem
source_title: "Mapping the AI Evaluation Ecosystem: Expertise, Access and Openness"
source_author: "Avijit Ghosh and Irene Solaiman"
source_url: "https://huggingface.co/blog/mapping-evaluation-ecosystem"
tags:
  - source/summary
  - embedded-evaluation
  - independent-evaluation
  - open-models
  - disclosure
source_ids:
  - src-2026-12-17-ghosh-solaiman-evaluation-ecosystem
status: active
---

# Avijit Ghosh and Irene Solaiman - Mapping the AI Evaluation Ecosystem

## Summary

Ghosh and Solaiman map 72 organizations that conduct, commission or support third-party AI evaluations
using public system cards, reports and partnership announcements. Their Hugging Face directory compares
who gets access before release, whose expertise is represented and which methods outsiders can inspect.
They argue that disclosure of an evaluation’s institutional terms deserves as much attention as
publication of its technical results.

## Key claims

- Of the 72 organizations, 28 had documented pre-release testing and six had embedded access to
  developer systems or personnel. Three had both, leaving 31 distinct organizations with either kind of
  access. All six embedded relationships involved OpenAI, Anthropic or both.
- US- or UK-headquartered organizations accounted for 25 of the 31 with either form of access. Fifteen
  of 19 organizations specializing in safeguards, red-teaming, control or monitoring had it, compared
  with one of 16 focused on consumer or child safety, societal harms, fairness, language or regional
  context.
- Commercial firms accounted for 20 of those 31, yet only two of the 28 commercial firms in the full
  sample published both tools and benchmarks. All five academic groups published both, though none had
  documented early or embedded access.
- Open weights allow independent post-release tests across borders and on modified models without a
  developer agreement. Such access cannot recreate an opportunity to influence a release decision before
  deployment.
- The authors propose 13 institutional conditions and eight technical disclosures. They argue that ten
  institutional conditions can generally be reported in full even when sensitive test items must stay
  private, including information on selection, funding and publication rights.

## Why it matters

A reader needs to know whose questions could be asked before deployment and who can check the answers
afterward. A public benchmark and an embedded evaluator address different parts of that problem.

## Tensions / open questions

This is a directory built from public disclosures, not a census. An undocumented relationship may exist,
headquarters do not identify all team expertise, and one primary specialty per organization cannot
measure every risk tested. The resource search covers GitHub and the Hugging Face Hub.

## Affected pages

- [[Embedded Evaluation]]
- [[Open Model Ecosystems]]
- [[Hugging Face]]

## Raw capture

- [[knowledge-base/raw/sources/Mapping the AI Evaluation Ecosystem Expertise, Access and Openness]]

## Citations

- Source URL: <https://huggingface.co/blog/mapping-evaluation-ecosystem>
- Attribution: Avijit Ghosh and Irene Solaiman.

## Related pages

- [[Embedded Evaluation]]
- [[Open Model Ecosystems]]
- [[Hugging Face]]
- [[OpenAI - An Update on Safety Cases]]
