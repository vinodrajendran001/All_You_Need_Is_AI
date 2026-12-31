---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-24-sophie-kim-rsi-graph
source_title: "This Is The RSI Graph"
source_author: "Sophie Kim"
source_url: "https://counterfactual.blog/p/this-is-the-rsi-graph"
tags:
  - source/summary
  - recursive-self-improvement
  - ai-policy
  - pacing
  - forecasting
  - opinion
source_ids:
  - src-2026-12-24-sophie-kim-rsi-graph
status: active
---

# Sophie Kim - This Is The RSI Graph

## Summary

This is an explainer blog post that turns into an opinion piece. It comes from the Substack blog
counterfactual.blog. Sophie Kim walks readers through one chart from what she calls the "Anthropic
Roadshow video", then argues about what it means for recursive self-improvement (RSI) and compute
caps. Its own description reads "Algorithmic progress is on a superexponential. Or: Why compute caps
may not be enough". She opens: "Season’s greetings! Today I bring you two gifts: a masterclass in
reading log graphs, and a healthy dose of AI doom."

The chart plots Anthropic's pre-training "compute multiplier" over time on a log axis that has no
labelled base. She defines a compute multiplier as "an improvement to AI training that enables you
to achieve the same model performance using less computing power". The plotted line steepens in
three segments. Assuming base 2 "for purposes of this explanation", she reads "the doubling time for
Anthropic’s pre-training compute efficiency fell from about a year and a half to under three
months", and concludes that "algorithmic progress is on a superexponential". She takes the RSI
framing from Anthropic's script for the video, which says "Claude will be able to discover compute
multipliers entirely by itself".

Her policy conclusion is opinion. She is "very excited about SB 27" but argues that "compute caps
alone will likely not be enough to prevent fast takeoff". Nearly every input is secondhand. The
script reaches her through Simon Willison's weblog, the log base is unknown, the dot labels on her
annotated chart are Claude's guesses, and the METR conclusion she leans on comes from a largely
redacted public report. The post makes no new measurements of its own.

## Key claims

### What the graph shows

- The script's example: "A 4x compute multiplier means you can use 25 units of compute to train the
  exact same model."
- "Each bar on the x-axis represents a 3-month increment".
- It shows the "pre-training compute multiplier, which is only the first training stage; the graph
  does not show compute multipliers for fine-tuning or reinforcement learning".
- Her inference about the chart title: the "(code)" in it "most likely means that the graph is
  tracking how much less pre-training compute is needed to reach the same level of performance on
  code, compared with July 2024".
- "pre-training used to be the most compute-intensive stage, but this is no longer true".
  - The supporting image is credited to "SemiAnalysis Tokenomics Model, via Social Capital". Its alt
    text describes "pre-training falling from 67% to 10% and post-training with RL rising from 4% to
    53%".
  - An OfficeChai quote she adds says that in early 2024 "pre-training ate up 67% of combined lab
    compute, post-training/RL took a sliver at 5%, and inference held 29%". It continues that by
    late 2026 "pre-training has collapsed to single digits — 7% — while post-training and
    reinforcement learning have ballooned to 55%".

### Reading it under an assumed base

- "let’s assume for purposes of this explanation that the graph above is log base 2". A footnote
  adds: "I don’t know if this graph is log base 2; it could be much lower, like 1.25x, or it could
  be much higher, like 10x. The graph is unlabeled."
- On her relabelled base-2 version, the line "crosses through 2 around June 2025". That would mean a
  model as capable as Claude 3.5 Sonnet could have been trained with half the original pre-training
  compute.
- "if we assume the ~24x labeled on the arrow falls around September 2026", then around that date
  Anthropic "could have trained a model as capable as Claude 3.5 Sonnet using 1/24th of the
  pre-training compute they used to train Claude 3.5 Sonnet in July 2024."
- Time to climb one gridline, which is one doubling under base 2:
  - "about 18 months per gridline" from July 2024 to about April 2025;
  - "about 5 to 6 months per gridline" from about April 2025 to about March 2026;
  - "about 2.5 months per gridline" from about March 2026 to the arrow.
- She argues the shape holds "Regardless of what the actual base of the log graph is": Anthropic "is
  finding pre-training compute multipliers faster than they used to, or finding bigger and better
  ones than they did previously, or some combination of both".
- A fellow Inkhaven writer's LessWrong deep dive puts "his best guess" at "log base 10". She says
  she has not read it and finds that reading "a bit of a stretch to me (40,000x feels quite high". A
  footnote marked "Edit 12/23" reports that a friend at a frontier lab says 40,000x "seems totally
  reasonable to him – it would only mean a 200x smaller model, due to the 6ND formula."
- The dot labels on her annotated chart are "Claude’s guesses", "courtesy of Claude Fable 5.2
  itself". The images cannot be read in the capture.

### From the graph to RSI

- The script: "Compute multipliers create a competitive advantage for us that’s hard to replicate."
  "They stack." "We believe that this can accelerate even further as we approach recursive
  self-improvement. Claude will be able to discover compute multipliers entirely by itself".
- Her definition: if Claude finds these multipliers "entirely by itself", "that would be recursive
  self-improvement."
- Her hedge: "To be clear, we’re not fully there yet. But superexponential algorithmic progress is
  what you’d expect RSI to look like, which is why I’m calling this the RSI graph."
- The difference is humans: "Today, Claude helps Anthropic’s researchers find compute multipliers;
  RSI is what happens when Claude doesn’t need those researchers in the loop anymore." Her forecast
  is that "without humans as the bottleneck, progress would probably be even faster".
- She cites a tweet by Jacob Coxon about the graph, "naming it as a big factor in his decision to
  leave Anthropic earlier this year". The tweet is not captured.

### Compute caps (her opinion)

- "I am very excited about SB 27 (California’s pacing bill, which includes both compute caps and
  internal deployment lags)". Her link for the bill goes to her own review, which the vault has not
  captured.
- Yet "compute caps alone will likely not be enough to prevent fast takeoff". If multipliers keep
  stacking as the graph shows, a frontier lab under a fixed cap "will still be getting more
  effective compute as time goes on", and, "given the curve is superexponential", "at an
  accelerating rate".
- She concedes that "compute caps can slow the discovery of compute multipliers, since finding them
  requires experiments and experiments take up R&D compute."

### The pre-training caveat

- Ideally "we’d have the numbers on RL compute multipliers etc (though these are somewhat harder to
  calculate)".
- She leans instead on METR, which "has seen more data on algorithmic efficiency than we have".
  "Most of what they saw is redacted, but their conclusion isn’t". She quotes METR as saying it "did
  not see evidence for significant bottlenecks which would prevent further capabilities progress due
  to limits on algorithmic progress, training compute, experiment compute, or data in the next 12
  months", and as warning of "a significant risk that further capabilities progress could lead to
  even faster acceleration."
- "Unfortunately, I don’t think the pre-training caveat matters very much."

## Why it matters

The quantitative core of [[Recursive Self-Improvement]] is METR's measured speed-up on an overall
capability index, which the vault reads as acceleration rather than recursion. This post adds a
different series: Anthropic's own pre-training efficiency on code, read as superexponential. The
author agrees that full recursion has not arrived. The post also enters the pacing debate.
[[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]] argues against loss-based
limits, and [[Romeo Dean - On Dwarkesh's Deployment Lag Proposal]] argues for deployment lags. Kim
argues that compute caps alone fail because algorithmic gains keep compounding under a fixed cap,
while backing a bill that combines caps with internal deployment lags. For [[Anthropic]], it records
a company script that calls compute multipliers "a competitive advantage for us that’s hard to
replicate" and predicts that Claude will find them by itself.

## Tensions / open questions

- **Against [[Kaarel - A Task AGI RSI Plan]].** Both authors treat human involvement as the brake on
  recursive improvement, and both want regulation: SB 27 here, strict global regulation there. Both
  say compute-based limits erode as algorithms improve. Kim says caps alone will likely fail. Kaarel
  says a ban imposed later must restrict smaller computations sooner. They differ on the loop. The
  scenario Kim fears, and that Anthropic's script pitches as an advantage, is Claude finding
  multipliers without researchers. Kaarel's plan is built to avoid that handoff and keeps a human
  core at a deliberate speed cost.
- **Do not merge the short intervals.** Kim's sub-three-month figure is the doubling time of
  pre-training compute efficiency under an assumed base 2. Kaarel's under-two-month guess is the
  doubling time of a toy capability parameter, and his three-month ceiling is a lab's lead time over
  competitors.
- The chart shows faster algorithmic progress, not who produced it. The RSI reading rests on the
  script's forward-looking claim and on Kim's own statement that "we’re not fully there yet". That
  is consistent with the RSI page's finding of acceleration rather than recursion so far.
- The series is pre-training only. Kaplan argues that loss misses RL gains. Kim's answer is METR's
  no-bottleneck conclusion, which concerns overall progress, not this pre-training series. The RSI
  page's open question, whether METR's ~2x is a new slope or a catch-up, is not settled by an
  unlabelled chart.
- The compute-share figures disagree: 10% against 7% for pre-training at the end, and 4% against 5%
  and 53% against 55% for RL. They overlap with Peter Wildeford's RL-share figures on the RSI page,
  which also include 4%, 53% and 55%. A common SemiAnalysis origin is possible but unverified; the
  figures are recorded, not reconciled.
- Her METR quotes come from the same 2026-11-05 METR report URL that the Zvi Mowshowitz and Benjamin
  Todd captures link. They are not independent confirmation, and they do not settle the
  October-versus-November dating recorded on [[METR]].
- The footnote marked "Edit 12/23" predates the capture's published date of 2026-12-24.

## Affected pages

- [[Recursive Self-Improvement]]
- [[Anthropic]]
- [[METR]]

## Raw capture

- [[knowledge-base/raw/sources/This Is The RSI Graph]]

## Citations

- Source URL: <https://counterfactual.blog/p/this-is-the-rsi-graph> (the tracking parameter
  `utm_source=tldrai` was removed).
- Attribution: Sophie Kim, the byline in the capture; blog counterfactual.blog.
- Dates: published 2026-12-24; captured 2026-12-25. ID date = published date.
- Secondhand material, none captured in the vault:
  - the "Anthropic Roadshow video" on YouTube;
  - its script, quoted "courtesy of Simon Willison’s weblog". That post's URL slug is
    "anthropic-ipo-roadshow", but the capture's prose does not mention an IPO;
  - Jacob Coxon's tweets;
  - the SemiAnalysis chart via Social Capital, and OfficeChai;
  - METR's 2026-11-05 assessment of AI R&D acceleration at Anthropic;
  - the LessWrong deep dive on the log base;
  - Kim's own review of SB 27.

## Related pages

- [[Kaarel - A Task AGI RSI Plan]]
- [[Recursive Self-Improvement]]
- [[Anthropic]]
- [[METR]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
- [[Romeo Dean - On Dwarkesh's Deployment Lag Proposal]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
- [[Anthropic - AI R&D Risk Update December 2026]]
- [[Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding]]
- [[SemiAnalysis]]
- [[Scaling Laws]]
- [[Automated AI Research]]
- [[Jacob Pfau and David Africa - Business as Usual]]
