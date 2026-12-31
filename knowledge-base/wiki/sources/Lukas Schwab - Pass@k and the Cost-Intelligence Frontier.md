---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-31-lukas-schwab-pass-at-k-frontier
source_title: "Can you take Pass@k to the Cost-Intelligence Frontier?"
source_author: "Lukas Schwab"
source_url: "https://lukasschwab.me/blog/gen/pass-at-k.html"
tags:
  - source/summary
  - evaluation
  - benchmarks
  - test-time-scaling
  - inference-cost
  - reinforcement-learning
source_ids:
  - src-2026-12-31-lukas-schwab-pass-at-k-frontier
status: active
---

# Lukas Schwab - Pass@k and the Cost-Intelligence Frontier

## Summary

This is a personal blog essay that re-analyses public benchmark data, written with "an engineering
audience" in mind. The capture has no byline; it is attributed to Lukas Schwab from the site's domain
(see Citations). He is the claimant for every interpretation. The numbers are Harbor's Terminal-Bench
4.1 run data, and he says his "point is to explain an interpretation of that data rather than to
convince you Terminal-Bench's methodology is sound".

The opening question: with $10 for a hard coding task, which model should you call? At an average
model cost under $10 per task, GPT-6.3 Astra (max) leads on single attempts. Terminal-Bench 4.1
publishes five attempts per task, so pass@k (the chance of at least one success in k attempts)
can be estimated up to
k=5. On that view, "The data suggests you should use Kimi K3.1 Pro… thrice." The essay explains why a
modest pass@1 can win at higher k, how diversity might be raised, and why best-of-k is hard in
practice: something has to pick the winning attempt.

## Key claims

### What pass@k rewards

- pass@k is estimated from n ≥ k graded attempts per task. Here n=5, over the 66 Terminal-Bench 4.1
  tasks, with data "from Dec. 17, 2026".
- A model that succeeds inconsistently on many tasks gains more from extra attempts than one that
  reliably solves fewer. "Astra completely flunks seventeen tasks, whereas Kimi solved all but ten at
  least once."
- Kimi K3.1 Pro scores 59.7% pass@1 at $3.29 per task; GPT-6.3 Astra scores 68.2% at $5.01. "Kimi's
  pass@3 rate is the highest any model achieves under $10" (80.76% at $9.88 in the chart labels). Its
  pass@5 "scores 84.8% on Terminal-Bench 4.1, better than any other model, at any price, up to five
  attempts".
- DeepSeek V4.1 Flash, "weaker than GPT-6.3 Sol in pass@1", dominates it on "both price and pass rate"
  at two attempts. The chart labels give 68.18% at $0.42 for DeepSeek V4.1 Flash 1214 against 68.03%
  at $2.12 for a model labelled "GPT-6.2 Sol (max)".

### A scaling fit

- Following Brown et al. ("Large Language Monkeys"), he fits pass@k ≈ exp(−a·k^−b). Lower a means a
  stronger pass@1; higher b means more gain per attempt. Kimi fits a 0.498, b 0.727; Astra fits a
  0.376, b 0.158. The chart projects through seven attempts from five observed.
- His footnotes note that Chen et al.'s Appendix A "warns against extrapolating pass@k from pass@1 (it
  introduces a pessimistic bias)". They also say the analysis "would be stronger if they published
  more than n=5 observations".

### Raising diversity

- **RL.** Tang et al. (Meta, 2025) post-trained with a pass@k-biased objective. On CodeContests it
  scored 22.6%, 45.1% and 56.3% at pass@1, pass@10 and pass@100, against 24.9%, 34.6% and 41.1% for the
  conventional objective. The essay also cites PKPO (Walder & Karkanis, Google DeepMind) and Tuyls et
  al. (Microsoft, 2025), who reward unusual attempts. For a task too hard in training (pass@1 ≈ 0),
  "there is simply no gradient available" under either objective. On the labs, he writes "I have no
  insider information about the foundation labs' RL recipes", but "we can be pretty confident they
  aren't running these niche pass@k approaches".
- **Temperature.** Following Chen et al. (2021), the best temperature rises with k. But "Temperature
  is a dead end in practice if you rely on hosted inference", because labs are removing the control.
- **Mixing models.** Astra solved four tasks that stumped Kimi, "leaving only six problems
  entirely-unsolved between the two of them"; adding Carbon at k=3 leaves five. k-Planner, an
  "in-sample optimized allocation policy", fits a 0.373, b 0.895 and reaches 90.96% at k=5 for $19.00
  per task (chart label).
- **Spending to a budget.** $-Planner varies k to maximize pass@k for an expected cost. At "a $31.27
  appetite" it calls Muse Ember 1.1 five times, Kimi five times and Opus once (92.73% in the chart),
  "for less than the price of Fable's measly pass@2" (72.73% at $99.96).

### The catch

- **Selection.** Pass@k counts a success anywhere in the set. To turn that into the success rate
  of a single submitted answer, a selector would have to identify a winner whenever one exists.
  Schwab cites OWE-Bench for an automated selector that captured 55% of the possible gain on
  long-horizon engineering work. Applying that fraction of the gain to a different benchmark gives
  an estimated 73.53% for Kimi at k=5 (chart label), not an observed deployment result.
- **Infrastructure.** The compute to scale includes "the conventional compute that hosts agents".
  "Harness engineering is a dismal science", but best-of-k harness work is "comparatively concrete".
- **Benchmarks.** Copilot Fusion tops Terminal-Bench 4.1 in its new router category, and "outer
  policies can game benchmarks by using public scores to make decisions". Even so, "The real
  cost-intelligence frontier is all about picking optimal ensembles of models rather than models in
  isolation."

## Why it matters

Most agent capability figures in the vault are single-attempt scores. This essay shows a pass@1
ranking inverting at k ≥ 2 once cost is the other axis. It names a parameter, b, that separates
models that keep improving with attempts from those that plateau. It also states the condition for
any of this to pay: something must tell which attempt passed. [[Agentic Testing]] and
[[Model Routing]] each treat that selector problem from a different side.

## Tensions / open questions

- The author's caveats come first. Footnote 4 reports two leaderboard errors he raised (trial
  durations for 18 regraded submissions; an incorrectly low DeepSeek cost per task) and says the post
  uses corrected data. It cites two papers that "independently find evidence Kimi K3.1 Pro benchmaxxed
  Terminal-Bench 4.0/4.1" and a third analysis calling the pattern "contamination". "You can discount
  this post's claims about specific models' effectiveness."
- k-Planner and $-Planner are chosen and scored on the same 66 tasks, with n=5. Nothing is held out.
- The 55% figure is a share of the improvement over one attempt, not a 55% reduction in the score.
  Transferring it from OWE-Bench to Terminal-Bench is an assumption.
- The prose names "GPT-6.3 Sol"; the charts label the model "GPT-6.2 Sol (max)". The mismatch is
  unresolved.
- The charts use mean model spend per task, not a cap on any one task. They omit the CPU, VM and
  review costs the essay itself raises.
- RL and temperature claims are relayed from papers; the statement about lab practice is inference.

## Affected pages

- [[Test-Time Scaling]]
- [[Model Routing]]
- [[Agentic Testing]]
- [[Benchmark Optimization]]
- [[Reinforcement Learning]]
- [[Inference Efficiency Frontier]]

## Raw capture

- [[knowledge-base/raw/sources/Can you take Pass@k to the Cost-Intelligence Frontier]]

## Citations

- Source URL: <https://lukasschwab.me/blog/gen/pass-at-k.html> (the capture's `utm_source` parameter
  removed).
- Author: the capture's author field is empty and the text never names its writer. The site is the
  personal domain lukasschwab.me, and the essay's first-person references link to the same site: its
  earlier post on LLM pricing (`blog/gen/dont-pay-claude-api-rates.html`) and the author's linters
  (`lukasschwab.me/glint/`). It is attributed to Lukas Schwab on that basis.
- Date: no publication date was captured and the URL carries none. The source ID uses the capture
  `created` date, December 31, 2026. The essay dates its data to December 17, 2026.
- Figures marked as chart labels come from the capture's SVG data labels. The interactive widgets'
  captured states are not cited.

## Related pages

- [[Test-Time Scaling]]
- [[Model Routing]]
- [[Agentic Testing]]
- [[Benchmark Optimization]]
- [[Reinforcement Learning]]
- [[Inference Efficiency Frontier]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Perplexity - Collaboration Beats Routing]]
- [[Fidian - Benchmarking the Benchmarks]]
- [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]
- [[Alex Wang - What Objective Is Reasoning Solving]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Philip Zeyliger - Let Your Browser Tests Heal Themselves]]
