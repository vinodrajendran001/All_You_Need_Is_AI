---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-11-romeo-dean-deployment-lag
source_title: "On Dwarkesh's deployment lag proposal"
source_author: "Romeo Dean (AI Futures Project)"
source_url: "https://blog.aifutures.org/p/on-dwarkeshs-deployment-lag-proposal"
tags:
  - source/summary
  - ai-policy
  - pacing
  - recursive-self-improvement
  - forecasting
source_ids:
  - src-2026-12-11-romeo-dean-deployment-lag
status: active
---

# On Dwarkesh's Deployment Lag Proposal

## Summary

Romeo Dean, writing on the AI Futures Project blog, responds to Dwarkesh Patel's proposal for an
*internal deployment lag* on frontier models. Under the proposal, a new model "can't be used in the
development process of future AI models" for N days. Dwarkesh's addition is that the clock starts at
**public release**, not at the end of training. Dario Amodei had proposed a similar "waiting period":
in law, "perhaps 60 to 90 days initially", with a 14-day pilot at Anthropic for now. Dwarkesh says N
should be "at least 90" in law. Dean's verdict is that it is "a good proposal and an improvement over
internal-deployment lags that start at the end of training." His two warnings are that 90 days is
probably "too little, too late", and that nine implementation details "will matter a lot". All
probability and delay figures come from the authors' own takeoff modeling, which approximates the
views of Eli Lifland and Daniel Kokotajlo. They are forecasts, not measurements.

## Key claims

### Too late and too little

- **Too late.** An optimistic start date for a law is April 2027, SB 27's start date. "By then
  there's a 20% chance on Eli's views (37% on Daniel's) that SAR has already been achieved." Dean says
  companies should "immediately adopt a 90-day lag voluntarily, which would cut that to 7% (22%)."
- **Too little.** A 90-day lag starting in April 2027 "will only delay the median SAR by ~3 months and
  TED-AI by ~6 months on Eli's views, with a ~37% chance that SAR is still achieved by September 2027".
  Recommendation: the lag "should be higher (9-12+ months), and/or be paired with a compute ceiling
  for AI R&D activities."
- Footnote 2 hedges the inputs: the numbers "come from rough distributions that imperfectly attempt
  to replicate their views", and Eli's and Daniel's real views "are slightly lower".

### Nine implementation points

1. **External deployment as a loophole** ("attack 5"). Third parties use the public model for R&D
   experiments or training data and pass results back. "At least the data generation version of this
   is already a normal activity." Proposed fixes: robust AI R&D refusals, auditing the largest
   external users (especially ZDR users), data and algorithm provenance audits, and a broader legal
   rule covering any entity.
2. **R&D hidden inside training runs** ("attack 8"), for example hard internal ML problems fed in as
   training tasks. Fixes: cap or ban open-ended AI research tasks in training, lag and log the training
   recipe, an information boundary around runs (which he thinks is "hard to enforce as a standalone
   measure"), and employee interviews by auditors. An R&D compute cap also shrinks this attack.
3. **What counts as "public deployment."** Prohibitive prices or broad refusals could start the clock
   "with ~no downside", so the threshold must be "tallied ongoingly" (daily or weekly), not a one-time
   trigger. Candidate metrics are revenue, serving compute or tokens served. Tokens are "somewhat more
   gameable" because of low-cost output modes. Absolute thresholds favor leaders and relative ones
   favor small denominators. A relative share of revenue or serving compute "is tentatively my
   favorite option".
4. **What is banned during the wait.** A red bucket (forbid "RSI activities") or a green bucket (allow
   only "narrow safety activities"), narrow or broad. Gaming of the buckets is "attack 7". He is
   "pretty uncertain". A narrow green bucket matters more for a lag than for a compute cap, because
   excluded work "can't be done with the newest models at all."
5. **Companies in scope.** SB 27, "as introduced on December 7", covers developers that spent "more
   than $1B" on frontier R&D and trained a model above "1e25 FLOP". Dean prefers a spending threshold
   on frontier AI compute only, counted at "the higher of the contract price and market price" so that
   circular deals don't work.
6. **Models in scope.** A 1e25 threshold "may only be a one-time delay of 3 to 6 months, after which
   takeoff is barely slowed (~1.2x)". A 1e22 threshold gives up "~4 OOMs of training compute instead of
   ~1". Best guess: every foundation model from frontier companies, with no per-model threshold.
7. **What is a new model.** Changes that leave the weights alone (prompts, classifiers, scaffolding,
   tools) are allowed. Best guess: "any change to the weights count as a new model", with low
   confidence. LoRAs, optimized prompts and steering vectors count as new models. Continual-learning
   weight updates each need their own clock, but memory stores the model reads back are "not covered,
   which is a gap".
8. **Rushed releases.** Because only public days count, companies have an incentive to ship before
   safeguards are ready. He suggests "an additional 14-day minimum clock" before public deployment.
9. **Grandfathering.** SB 27 as introduced works as a rollback. The lag "should probably be a
   rollback, or at least not grandfather in models trained after the policy is announced."

### The appendix's case for lags (partly compiled by Claude)

Lags target internal deployment, "the most dangerous type", while still allowing public release.
They slow the RSI loop more as takeoff speeds up: "a 90-day waiting period makes the time from SAR to
TED-AI a median of 1.6x longer". Unlike compute caps, they don't depend on how compute-bound
algorithmic progress is, give "a less sharp jump" when lifted, and may hurt markets less. Combined
results for policies starting April 2027: "a 12-month lag delays the median SAR / TED-AI by 8 / 18
months, a 10% compute cap by 8 / 14 months, and both together by 16 / 34 months." Limits: a lag
"can't stop progress". Even a 24-month lag delays median SAR "~15 months (to late 2028)" and TED-AI
"~30 months (to late 2030)", leaving "a 52% chance of SAR before 2029 on Eli's parameters (72% on
Daniel's)". Lags can also delay alignment fixes unless safety patches are exempt.

## Why it matters

This is the vault's first detailed policy design for slowing [[Recursive Self-Improvement]] by
limiting *which models* do AI R&D, rather than which number to cap. It complements
[[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]] and gives concrete targets
for the pacing argument in [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]].
It names gaming routes (provenance laundering through third parties, research hidden as training
tasks, inflated token counts) that matter for [[Automated AI Research]]. It reports [[Anthropic]]'s
14-day pilot. Its footnote that memory-based learning escapes the rule is a policy-side reason to
care where [[Continual Learning for Agents]] puts its updates.

## Tensions / open questions

- The post's "TL;DR, our overall recommendations include:" line is followed by nothing in the capture,
  probably an image that was not captured. The "Overall recommendations" section later supplies the
  list.
- The voice switches between "we" (AI Futures) and "my best guess". Several "best guess" items are
  explicitly low-confidence and await "a subsequent post".
- Every SAR and TED-AI number is model output under approximated views. The terms SAR (roughly "full
  automation of AI R&D") and TED-AI are defined in other AI Futures posts, not here.
- The 14-day pilot is relayed from Dario's essay. How Anthropic defines the clock's start (end of
  training versus public release) is exactly what Dwarkesh proposes to change, and this post does not
  quote Anthropic directly.
- The relative-revenue threshold depends on attributing subscription usage to a model. Footnote 3
  offers API-rate pricing of tokens as one approach.

## Affected pages

- [[Recursive Self-Improvement]]
- [[Anthropic]]
- [[Automated AI Research]]
- [[Continual Learning for Agents]]

## Raw capture

- [[knowledge-base/raw/sources/On Dwarkesh’s deployment lag proposal]]

## Citations

- Canonical URL: <https://blog.aifutures.org/p/on-dwarkeshs-deployment-lag-proposal>
- By Romeo Dean on the AI Futures Project blog, published December 11, 2026; captured December 14,
  2026. The captured link carried a `utm_source` parameter, removed here.
- Responds to Dwarkesh Patel's "Anthropic & OpenAI should release their secret internal models" and
  cites Dario Amodei's "We Must Pace the Frontier, Part 2", California SB 27, and pacing-ai.com's
  attack catalogue. None of these is in the vault.

## Related pages

- [[Recursive Self-Improvement]]
- [[Automated AI Research]]
- [[Anthropic]]
- [[OpenAI]]
- [[Continual Learning for Agents]]
- [[Agent Security and Governance]]
- [[Benchmark Optimization]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
