---
type: concept
created: 2026-12-18
updated: 2026-12-24
tags:
  - concept
  - llm-evaluation
  - product-evals
source_ids:
  - src-2026-12-17-hamel-husain-ai-benchmarks
  - src-2026-12-14-lukas-marquardt-postmortems-eval-set
  - src-2026-09-28-martin-automating-eval-design-hillclimbing
  - src-2026-11-24-uber-agent-skill-evals
  - src-2026-10-06-iusztin-rag-evals
  - src-2026-11-19-shankar-husain-evals-three-gulfs
  - src-2026-12-17-comet-opik-guardrails
  - src-2026-12-17-cognition-neon-vs-opus
  - src-2026-12-21-borischerny-software-singularity
status: active
---

# Product Evals

## Definition

Product evals are private, task-specific evaluation suites built from a system's own traffic, failures and human judgements. They are used to decide whether a model, prompt or harness change is better *for this product*. They contrast with public benchmarks, which measure general capability on shared tasks that cannot see a team's systems, conventions or failure modes.

## Why it matters

Several sources now draw the same line. Public scores are useful "for getting a rough sense of model capabilities and narrowing down which ones to try", but the rest needs one's own evals. That is the conclusion of [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]], and [[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]] says the same. The case against public scores is collected in [[Benchmark Optimization]]: flawed graders, leaked answers, saturation and harness effects. This page collects how teams build the replacement.

## Current synthesis

**Start from real cases, and synthesize last.**
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]] gives a fixed order: production transcripts, then bug reports and support tickets, then five to ten hand-written cases, then synthesized cases.
- [[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]] adds postmortems and supervisor corrections as sources. "That supervisor edit is gold."
- [[Paul Iusztin - Stop Guessing - Evaluate Your RAG App]] describes Grigorev's FAQ assistant, whose first eval set used earlier human review as proxy labels before any trace existed: a pull request accepted unchanged was a pass, an edited one a fail. The advice is to look for "any place a human already judged your output".
- The shared rule, quoted by Marquardt from Husain and Shankar: "Write evaluators for errors you discover, not errors you imagine."

**Build tasks that reproduce the failure without the diagnosis.** Marquardt's recipe has four parts:
1. the environment at the commit before the fix
2. the symptom as first reported, without the root cause
3. grading on observable outcomes
4. validation of each task against a reference solution, a second valid solution and a deliberately broken control

**Mix outcome and trajectory grading, and keep pass rates below the ceiling.**
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]] suggests about 5% golden cases, 80% real prompts graded on trajectory and 15% judged by the author. It notes that "evals that pass 70%-90% of runs can be more useful than those that pass 100%".
- Martin's `build-eval` warns when the baseline is about 95% or higher.
- [[Vercel]]'s private Next.js suite, reported secondhand by Marquardt, shows the effect of a fresh private suite: "Smaller models that scored near 100 percent on the earlier public suite dropped to between 0 and 4 percent on pass@1, while frontier models landed between 8 and 42 percent." The suites contain different tasks, so the drop shows the private tasks are harder, not how much any one model was overrated.

**Read before counting.** [[Shreya Shankar and Hamel Husain - Evals for AI Engineers]] starts with Analyze: read traces and list failure modes before measuring. Husain and Saha apply the same habit to public benchmarks.

**Private suites have their own failure modes.**
- Small suites are noisy: "a five-point gap between two models is often just noise" (Marquardt).
- Evals built from fixed bugs can leak the fix through git history unless future commits, tags and reflogs are stripped.
- Full-application evals are expensive to run, which is why Vercel runs its suite "on a more controlled schedule".
- Graders still need checking (see [[Agentic Testing]]).

## What disappears in an aggregate success rate

[[Aliaksandr Kuzmik and Parthiv Mathur - Opik Guardrails]]

Latency and quality covered different policies: five personal-data types in the timed test, ten in the
quality test. Replaying the actual policy on product traffic matters more than combining the best
headline numbers.

[[Cognition - Neon vs Opus in Live Devin Sessions]]

Devin’s merged-PR metric changes meaning with its denominator. Measuring merges per session revealed a
gain that merges per opened PR did not; pairing the two localizes the difference to reaching review
rather than reviewer acceptance.

[[borischerny.com - We Are Entering the Software Singularity]]

The memory regression gives the postmortem-to-eval recipe a concrete target: the same change reportedly
escaped one reviewer model and was caught by its successor. A single successful replay motivates
retaining the case, but cannot estimate a new model's overall miss rate.

## Open questions

- How large must a private suite be before a model comparison is more than noise? No source here gives a fixed sizing rule. Martin's `build-eval` prints the baseline score with a confidence interval, and his hillclimb loop checks that eval noise is below the smallest improvement worth acting on, but no source reports suite sizes or intervals from a real product suite.
- How should corrections to non-code outputs (translations, summaries, entity resolution) become automated checks without a model grader that has its own blind spots?
- When a product suite and a public benchmark disagree on a model ranking, which disagreements come from the benchmark's flaws and which from the product's narrowness?
- Can a private suite stay uncontaminated once its cases are used to tune prompts and harnesses, and how often must it be refreshed from new failures?

## Related pages

- [[Benchmark Optimization]]
- [[Multi-Turn Evaluation]]
- [[Agentic Testing]]
- [[LLM-as-a-Judge]]
- [[Agent Observability]]
- [[Hamel Husain]]
- [[Vercel]]
- [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]
- [[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]]
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Paul Iusztin - Stop Guessing - Evaluate Your RAG App]]
- [[Shreya Shankar and Hamel Husain - Evals for AI Engineers]]
