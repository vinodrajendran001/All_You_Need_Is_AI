---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-13-randal-olson-superpowers-plugin
source_title: "The Superpowers plugin is probably making your AI coding agent worse"
source_author: "Dr. Randal S. Olson"
source_url: "https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent"
tags:
  - source/summary
  - harness-engineering
  - agent-skills
  - evaluation
source_ids:
  - src-2026-12-13-randal-olson-superpowers-plugin
status: active
---

# The Superpowers Plugin Is Probably Making Your AI Coding Agent Worse

## Summary

Randal S. Olson, who describes himself as an Applied AI Engineer at OpenAI, tests Superpowers
(`obra/superpowers`), "a popular plugin for AI coding agents like Codex and Claude Code". It gives an
agent skills and "requires it to follow a specific development process": a specification and an
implementation plan before coding, plus testing and review. He calls it "my favorite plugin for
ages".

He ran 42 real issues in Codex with three models (Sol, Terra and Luna), with and without the plugin.
With Superpowers the two stronger models solved fewer issues, all three got slower and cost more,
and only the weakest model improved. He concludes that instructions should be retested whenever the
model changes. The title is hedged ("probably"), and the post says the result is not ablated by
step.

## Key claims

### Setup

- 30 issues come from the hard split of Longtail-SWE, which covers less common languages. They were
  chosen as issues "that strong agents sometimes solved and sometimes missed", because many coding
  benchmarks already have "frontier scores near 100%". 12 Python, TypeScript and Go issues come from
  SWE-bench-Live.
- All 42 ran in Codex with Sol, Terra and Luna, with and without Superpowers. "Every patch had to pass
  all the required checks to count as a solve."
- Results, methods and rerun instructions are in a public repository (`rhiever/superpowers-benchmark`).

### Results (pooled)

| Model | Without Superpowers | With Superpowers |
| --- | --- | --- |
| Sol | 65.5% | 54.8% |
| Terra | 56.0% | 53.6% |
| Luna | 27.4% | 34.5% |

- "Median runtime rose with Superpowers for all 3 models."
- Median estimated token cost also rose for all three, including subagents. "With Sol, median
  estimated token cost per issue rose from $0.75 to $2.19." He calls this "maybe the most troublesome
  finding".
- His reading is that Superpowers "might be better suited for smaller, less performant AI coding
  models". It is "best left on the shelf if your budget allows for coding with a Sol-level model or
  better".

### Interpretation

- "My best guess is that some of the Superpowers workflow is telling stronger models how to do things
  they can already decide for themselves. I haven't tested each step on its own".
- He cites Anthropic's report of "removing over 80% of the Claude Code system prompt" with no
  measurable eval loss, which makes him want to test his own `AGENTS.md` and skill rules.
- His hypothesis is that the plugin hurts because it says "*how to do something* rather than *what
  needs doing*". Instructions about what "good" is should be "more durable" as models improve.
- "When you upgrade your model, don't assume the instructions and skills you relied on still help.
  Test them again."

## Why it matters

This is the vault's first outside, reproducible test of a widely used process plugin on real issues
with pass/fail checks. It points the opposite way to the positive bundle result from
[[Sarthak Rastogi - Make Your Coding Assistant a 10x AI Engineer]]. Together they show that a
plugin's effect depends on the model it wraps. [[Agent Skill]] and [[Agent Plugin Architecture]]
have so far recorded mostly null or creator-run evidence. This adds a negative result on stronger
models, a positive one on the weakest, and a cost penalty on all three.

It also gives [[Coding Agent Harness]] a third independent line of evidence, after
[[Addy Osmani - Audit your Agent files]] and [[Lance Martin - Unhobbling Agent Harnesses]], that
prescriptive scaffolding written for weaker models can become a cost on stronger ones. The
"crutch for weak models, cage for strong ones" pattern in
[[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] is the same shape.

## Tensions / open questions

- **No per-step ablation.** The author says he cannot attribute the loss to any part of the workflow.
  Skills and a required process (for example, a specification and an implementation plan before
  coding) are bundled together.
- **Run counts are not stated.** Rates are "pooled", but the post does not say how many runs per
  issue there were. *Reviewer inference:* every reported rate is a whole number out of 84
  (for example, 55/84 = 65.5%), which suggests two runs per issue. On that reading Sol's drop is
  about nine solves, and the post reports no confidence intervals.
- **One harness only.** All runs are in Codex. Superpowers is also used in Claude Code, and the result
  may not transfer to it.
- **Possible conflict of interest.** The author works at OpenAI and tested only OpenAI models in an
  OpenAI product, against a third-party plugin popular across vendors. Nothing suggests the result is
  wrong, and the benchmark is public, but the setup is not neutral.
- **Selection of issues.** Choosing issues that strong agents "sometimes" solve maximises sensitivity,
  but it may also over-represent tasks where extra process adds noise.
- Costs are "estimated" from tokens, not billed amounts.
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]] lists Superpowers among plugins he
  tried. It is practitioner use with no measured outcome.

## Affected pages

- [[Agent Skill]]
- [[Coding Agent Harness]]
- [[Agent Plugin Architecture]]

## Raw capture

- [[knowledge-base/raw/sources/The Superpowers plugin is probably making your AI coding agent worse]]

## Citations

- Canonical URL: <https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent> (utm
  parameter removed).
- Blog post by Dr. Randal S. Olson. The capture gives the publication date as December 13, 2026, while
  the URL path carries 2026/12/12. The source ID uses the capture's date. Captured December 15, 2026.
- Benchmark repository: <https://github.com/rhiever/superpowers-benchmark>.

## Related pages

- [[Agent Skill]]
- [[Coding Agent Harness]]
- [[Agent Plugin Architecture]]
- [[Harness Optimization]]
- [[OpenAI]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
- [[Addy Osmani - Audit your Agent files]]
- [[Sarthak Rastogi - Make Your Coding Assistant a 10x AI Engineer]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
