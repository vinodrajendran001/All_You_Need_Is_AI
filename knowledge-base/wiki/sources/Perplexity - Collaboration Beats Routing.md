---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-perplexity-collaboration-beats-routing
source_title: "Collaboration beats routing"
source_author: "Perplexity (Kunal Goyal, Claire Beamer, Jeremy Yang, Denis Yarats)"
source_url: "https://www.perplexity.ai/hub/blog/collaboration-beats-routing"
tags:
  - source/summary
  - model-routing
  - agent-delegation
  - multi-agent
  - inference-cost
  - evaluation
source_ids:
  - src-2026-12-14-perplexity-collaboration-beats-routing
status: active
---

# Perplexity: Collaboration Beats Routing

## Summary

[[Perplexity]] argues that whole-task model routing gains less than it seems, and that a simple
alternative works better on agentic tasks: a strong lead model that delegates subtasks to a cheap
partner within the same task. The post has two parts. First, it shows that the usual yardstick for
routers, a single-run "look-ahead oracle", is biased upward by luck. A "cross-fit" oracle that picks a
model on earlier runs and grades it on a fresh one roughly halves the apparent headroom. Second, it
pits a Gemini 4 Neon lead plus a DeepSeek-V4.1-Flash partner against two hosted routers restricted to
the same two models: [[OpenRouter]]'s Auto Router and [[TypeSafe AI]]'s Jev Router. Averaged across
WANDR v1.1, TerminalBench 4.1 and TerminalBench Science 0.1, "this collaboration beats Auto Router by
11.7 points at 47% of its cost and Jev Router by 12.2 points at 48% of its cost, while matching Gemini
4 Neon alone (0.1 points ahead) at 52% of its cost."

The post also reports harness lessons: the stronger model should lead, the hand-off format should
match the receiver's price, and the lead's prompt cache should be kept warm while the partner works.
This is first-party vendor research. WANDR is Perplexity's own benchmark, and the pairs and routers
ran only once per task.

## Key claims

### The look-ahead oracle rewards luck

The usual bound scores every model once per task and keeps the best. With "two models each [with] a
50% chance of solving a task" and independent results, "the look-ahead oracle ... scores 75%", even
though any advance choice succeeds half the time. By Jensen's inequality, a *k*-run look-ahead oracle
sits above the true repeatable oracle. A cross-fit oracle, which chooses from earlier runs and grades
on a held-out run, sits below it. The two bracket the truth and converge as runs increase.

The test bed is eight models × 398 tasks × eight runs over four equally weighted benchmarks: WANDR
(internal v1.1 subset), TerminalBench 4.1, TerminalBench Science 0.1 and APEX-Agents 1.1.

- **Fresh runs collapse the score.** Single-run look-ahead scores **78.2%**. Graded on fresh runs, the
  same choices drop to **57.9%**, "below the 60.5% that Gemini 4 Neon achieves on its own."
- **Extra runs help less and less.** A second run adds 5.5 points to cross-fit; the seventh adds 0.4.
- **Headroom roughly halves.** The gain over the best single model is 17.7 points under single-run
  look-ahead, 8.6 under seven-run cross-fit and 12.9 under eight-run look-ahead. It is largest on
  TerminalBench Science (+10.1) and smallest on WANDR (+3.4), where "GPT-6.1 Sol already leads on most
  tasks".

### Against a no-choice frontier, hosted routers lose

Perplexity builds a "no-choice frontier" from single models, pass@k and random mixes that never look
at the task. At about $3.70 per task, GPT-6.1 Sol pass@2 scores 62.0%, against 69.1% for seven-run
cross-fit. That 7.1-point edge is "less than half the 16.2 points suggested by single-run look-ahead".
With one prior run, cross-fit falls below the frontier; with two, it clears it by 2.8 points. Even
with seven, it "clearly beats the frontier on just one benchmark, APEX-Agents 1.1, by 9.8 points".

The hosted routers land well below the frontier: Auto Router 38.8% at $3.32 and Jev Router 36.7% at
$3.57. Each scores "more than 15 percentage points below a single run of GPT-6.1 Sol at nearly twice
the cost" and more than 30 points below seven-run cross-fit, even though both can switch models per
turn. RouterArena is cited as agreeing: none of 11 routers matched GPT-5's accuracy.

### Lead-and-partner collaboration

The lead "runs the task and is responsible for the output". It hands off subtasks "with a written
brief" in a shared directory, and the partner runs its own tool loop and returns a report. On 158
tasks:

| Setup | Score | Cost per task |
| --- | --- | --- |
| Gemini 4 Neon leads DeepSeek-V4.1-Flash | 53.1% | $3.32 |
| Gemini 4 Neon alone | 53.0% | $6.32 |
| DeepSeek-V4.1-Flash alone | 19.3% | $0.77 |
| OpenRouter Auto Router (same two models) | 41.4% | $7.06 |
| TypeSafe Jev Router (same two models) | 40.9% | $6.94 |

The pair matches seven-run cross-fit at 57% of its cost. Eight-run look-ahead scores 2.3 points
higher and single-run look-ahead 4.0 points higher. The savings "come almost entirely from WANDR".
There, Neon "delegates every time, averaging about seven hand-offs per task", cuts cost from $13.77
to $4.38 and scores about 14 points above both routers. Neon delegates on "fewer than one in five
terminal tasks". The routers, by contrast, use both models on more than four in five research tasks.
A router switch differs from a hand-off: the next model "inherits the entire conversation without a
brief".

On one award-jury research task the pair cost $2.40 (434 turns), against $8.07 for Neon alone (52
turns, 2 compactions) and $7.30 for Auto Router (128 turns, 1 compaction). Over six hand-offs, Flash
took 418 turns and Neon 16. Across all 40 WANDR tasks, Neon averaged 23 turns when leading, down from
76 when working alone.

With Claude Opus 5.5 as lead, the pair again beats both routers by about 12 points, "at just over a
third of the cost". It trails cross-fit by 2 points at about half its cost. On WANDR, Opus delegates
on 90% of tasks and beats cross-fit by 6 points at 28% of its cost. Its 40.7% "even exceeds the
single-run look-ahead oracle's 36.6%". On terminal tasks it delegates on only 2%.

### Pushing delegation harder helps cost, sometimes hurts score

A stronger system-prompt paragraph ("delegate most of the work") was tested once per task on both
terminal benchmarks.

- **Neon on TerminalBench 4.1.** Delegation rose from 10 to all 55 tasks, with 30 passes either way.
  Cost fell from $1.57 to $1.08, and the partner took "about nine additional turns" for each lead turn
  saved.
- **Opus on TerminalBench 4.1.** Delegation rose from 1 to 21 tasks, with the same pass rate at 13%
  lower cost.
- **Neon on TerminalBench Science.** The pass rate fell **from 63.5% to 38.1%**, though cost fell from
  $4.00 to $2.26. Flash, which "passes about one in ten of these tasks on its own", averaged 300 turns
  to Neon's 18. Fourteen runs hit limits, and 23 tasks flipped from pass to fail against 7 the other
  way.
- **Opus on TerminalBench Science.** Opus delegated on 38 of 63 tasks but kept most of the work: Flash
  was 7% of spend, against 45% under Neon. It matched its pass rate at about 20% lower cost.

### Harness lessons

- **Let the stronger model lead.** Reversed roles score 33.5%. Flash with an Opus partner gains only
  3.6 points "while increasing cost by nearly half". When Flash leads, the strong partner takes fewer
  than 3% of turns on WANDR; when the strong model leads, Flash takes more than 90%. Every strong-led
  pair cut cost to 19–77% of the strong model alone, but scores ranged from Neon→Gemini 4 Hydrogen
  (+8.9) to GPT-6.1 Sol→Flash (−8.2).
- **Match the hand-off format to the receiver's price.** Uncached input cost "about 31 times as much"
  for Opus as for Flash. When Flash sends Opus a note instead of the full history, cost falls to 43%
  with the same WANDR score. When Opus leads, a note saves nothing consistent and loses 7.4 WANDR
  points.
- **Keep the lead's cache warm.** For Opus, a cache write costs 25 times a cache read. Periodically
  replaying the lead's last request costs $0.12 per task and cut cache-miss cost from $1.61 to $0.18
  (the intro's 89%), lowering total cost by 36% with no score change. This "depends on provider
  support": the GPT-6.1 Sol provider rejected replays, and Gemini 4 Neon did not keep its cache.

### Conclusion

Perplexity calls for making collaboration a trained skill, through reinforcement learning in
multi-agent environments with "explicit token, turn, and dollar budgets". It also calls for harness
and provider support: "shared workspaces, cheap full-context access for low-cost partners, explicit
turn budgets, and provider-supported KV-cache persistence across delegation waits."

## Why it matters

The vault's [[Model Routing]] page treats the router as the main lever for cost-quality trade-offs.
This source challenges both its measurement and its unit. The common oracle overstates headroom by
about 2×, and hosted routers on agent tasks fall below a no-choice baseline. The alternative it
measures, in-task delegation by a strong lead, is what [[Agent Delegation]] describes. It adds
dollar-level evidence that delegation pays where the work is decomposable (research), not where it is
not (terminal tasks). It agrees with [[Cohere - Scaling Agent Teams - Reach the Frontier at 30% of the Cost]]
that the lead's quality sets the ceiling. It also adds a concrete [[KV Cache]] tactic: keep-alive
replays across delegation waits, with a measured saving.

## Tensions / open questions

- **Uneven run counts.** Single models and oracles use eight runs; the pairs, routers and
  prompt-variant tests use one. The headline 0.1-point lead over Neon alone is well within noise.
- **Home benchmark.** The largest savings come from WANDR, Perplexity's own research benchmark, in an
  internal 40-task subset. On terminal benchmarks collaboration roughly matches the lead alone.
- **Router configuration.** The hosted routers were restricted to two models they may not be tuned
  for. Per [[Eric Zhang - Inference Routing]], OpenRouter's Auto Router itself uses a Jev classifier,
  so the two "independent" routers may share a mechanism.
- **Prompt sensitivity.** A single paragraph of lead prompt swung TerminalBench Science from 63.5% to
  38.1%. The best amount of delegation depends on the lead and the workload, and the post gives no
  rule for setting it.
- **Mandatory delegation.** [[Lance Martin - Unhobbling Agent Harnesses]] found that *requiring*
  delegation raised cost by about 55%. Here a push toward delegation lowered cost in all four settings
  but cost 25 points of score once. Forced hand-offs seem to fail in different ways depending on
  whether the delegate is pricier or weaker than the lead.
- **Cache portability.** The keep-warm saving worked on one provider and failed on two, so it is not
  yet a general technique.
- **Capture gaps.** The capture's author field is empty; the authors come from its citation block.
  Several charts survive only as captions and legend text.

## Affected pages

- [[Model Routing]]
- [[Agent Delegation]]
- [[KV Cache]]
- [[Perplexity]]
- [[OpenRouter]]
- [[TypeSafe AI]]

## Raw capture

- [[knowledge-base/raw/sources/Collaboration beats routing]]

## Citations

- Canonical URL: <https://www.perplexity.ai/hub/blog/collaboration-beats-routing> (the captured link
  carried a `utm_source` tracking parameter, removed here).
- Published December 14, 2026 on the Perplexity blog (capture frontmatter); captured December 16,
  2026. The capture's author field is empty; its BibTeX block lists Perplexity, Kunal Goyal, Claire
  Beamer, Jeremy Yang and Denis Yarats. The capture is about 149 KB, mostly chart markup.

## Related pages

- [[Model Routing]]
- [[Agent Delegation]]
- [[Multi-Agent Coordination]]
- [[KV Cache]]
- [[Perplexity]]
- [[OpenRouter]]
- [[TypeSafe AI]]
- [[Eric Zhang - Inference Routing]]
- [[Cohere - Scaling Agent Teams - Reach the Frontier at 30% of the Cost]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
