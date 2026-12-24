---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-17-siddhant-khare-agent-pr-rework
source_title: "What happens after an agent pull request merges"
source_author: "Siddhant Khare"
source_url: "https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges"
tags:
  - source/summary
  - code-review
  - post-merge-rework
  - continuous-integration
  - agent-observability
source_ids:
  - src-2026-12-17-siddhant-khare-agent-pr-rework
status: active
---

# Siddhant Khare - What Happens After an Agent Pull Request Merges

## Summary

Khare followed added lines for 28 days after 84,589 pull requests merged into 200 active public
repositories between September 1 and October 26, 2026. A protocol fixed before full collection compared
66,767 agent-marked changes with 17,822 from authors without recorded agent use in that repository. The
analysis distinguishes later fixes from reverts, adjusts for project and change size, and tests which
signals at review time were associated with later work.

## Key claims

- The detector flagged a revert or qualifying later fix for 13.7% of agent-marked changes and 7.0% of
  the comparison group. Reverts alone were 0.2% in both groups. Unreferenced fixes needed substantial
  line overlap within 14 days; fixes naming the original could count over 28 days.
- The 6.7 percentage point raw gap fell to 3.5 within repositories and 1.1 within repository and size
  band across 140 repositories, with a 95% interval of −0.2 to +2.4. Changes over 500 lines were more
  common in the agent group, 29% versus 15%.
- In a blinded 200-PR audit, two Claude raters classified only 42–43% of flagged agent changes and
  47–50% of flagged comparison changes as introducing a defect. Agreement between raters was 93.5%,
  without human adjudication.
- Within repositories, recorded human review of agent changes was associated with a −0.9 point
  difference in flags, with an interval spanning zero. Passing CI was associated with −2.3 points, or
  −1.8 in the exploratory same-size analysis. A changed test file did not establish that a check had
  run.
- For flagged agent changes the median first fix arrived after 34 hours versus 53 for the comparison
  group, revising a median eight versus seven original lines. Of flagged agent changes, 79% were fixed by another
  agent-marked pull request and 64% by the original author.

## Why it matters

Reverts alone miss the dominant repair path. Retaining checks at merge and linking later fixes to the
original revision makes it possible to compare rework on similarly sized changes instead of using
approvals or raw merge volume as a quality measure.

## Tensions / open questions

This is observational, not an estimate of the causal effect of agents, review or CI. The public sample
was selective, 87% of agent changes carried a Claude Code marker and unmarked assistance could enter the
comparison group. The detector misses neutral titles and can mistake incidental edits for defects.
Review outside GitHub was invisible, CI was read later, and two related models replaced the planned
human audit.

## Affected pages

- [[AI Code Review]]
- [[AI-Native Software Development Lifecycle]]
- [[Agent Observability]]
- [[LLM-as-a-Judge]]

## Raw capture

- [[knowledge-base/raw/sources/What happens after an agent pull request merges]]

## Citations

- Source URL: <https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges>
- Attribution: Siddhant Khare.

## Related pages

- [[AI Code Review]]
- [[AI-Native Software Development Lifecycle]]
- [[Agent Observability]]
- [[LLM-as-a-Judge]]
- [[Joe Shirey et al - Designing Better Loops for Multi-Agent Coding]]
- [[borischerny.com - We Are Entering the Software Singularity]]
