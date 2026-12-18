---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-lukas-marquardt-postmortems-eval-set
source_title: "Your Postmortems Are Your Best Eval Set"
source_author: "Lukas Marquardt"
source_url: "https://www.lukasmarquardt.com/writing/your-postmortems-are-your-best-eval-set/"
tags:
  - source/summary
  - evals
  - coding-agents
  - incident-review
source_ids:
  - src-2026-12-14-lukas-marquardt-postmortems-eval-set
status: active
---

# Your Postmortems Are Your Best Eval Set

## Summary

Lukas Marquardt argues that public benchmarks cannot pick the best model or coding agent for a particular codebase. The best evaluation set is private and comes from the production bugs, postmortems and operator corrections a system has already produced. Most organisations already hold this material but file it in a wiki "where nobody reads them again".

He proposes a recipe for turning an incident into an eval task:

- start from the environment before the fix
- use the unvarnished first report as the instruction
- grade observable outcomes
- validate the task itself first

He then warns that a small private suite is noisy and can leak its answers through git history. Much of the supporting evidence is secondhand, from a [[Vercel]] Next.js blog post. The essay is an argument from experience, not a measured study.

## Key claims

### Public benchmarks saturate and cannot see your system

- Public benchmarks "help narrow down a shortlist of candidate models" but "saturate quickly". They have no access to internal systems, conventions or failure modes.
- Karpathy (2 March 2025, quoted): "My reaction is that there is an evaluation crisis. I don't really know what metrics to look at right now." He called SWE-Bench Verified "itself too narrow".
- **Vercel's public `AGENTS.md` evals saturated** (secondhand, from the Next.js blog). Models "once passed 53 percent of the time without documentation, yet frontier models now hit 100 percent even without it". The Next.js engineers wrote: "it was saturated, so we needed harder evals to keep improving Next.js".
- Husain and Shankar (quoted): model benchmark scores "can help you choose a promising model as a starting point. To assess quality on your own tasks you need product evals".

### Incidents beat synthetic cases

- A postmortem already records three things: "the exact state before the fix, the symptom as it first appeared, and what a working resolution actually required, all inside a codebase no model has seen".
- **The author's own Palantir example.** A pipeline with a daily cutoff built cleanly in a test cloud where "every instance ran on UTC". It broke in an air-gapped production environment in the Middle East because of the timezone mismatch, and the team "had to snapshot and rebuild from scratch".
- **Vercel's private Next.js suite** (secondhand).
  - Full-application tasks were drawn from production incidents on customer sites and on v0 and vercel.com, from agent friction reports, and from new feature coverage.
  - The tasks were packaged with Harbor and kept private to avoid contamination.
  - "Smaller models that scored near 100 percent on the earlier public suite dropped to between 0 and 4 percent on pass@1, while frontier models landed between 8 and 42 percent."
  - Vercel built the suite "primarily to improve Next.js rather than to rank models".

### The recipe

Harbor defines a task as "an instruction, environment, and test script". Following the Husain and Shankar rule "Write evaluators for errors you discover, not errors you imagine", a postmortem maps to an eval task as follows:

1. **Starting environment.** Use the commit immediately before the fix, in a sandbox that mirrors production constraints.
2. **Unvarnished instruction.** Write the symptom as first reported, "stripping out the root cause and the 5-Whys diagnosis so the agent has to investigate".
3. **Outcome-based grading.** Grade user-visible outcomes, not code patterns. Vercel, for example, runs Playwright tests on running applications to catch browser, caching and navigation failures that clean builds hide.
4. **Task validation.** Validate the task "against a reference solution, a second valid solution, and a deliberately broken control" before trusting its scores.

Teams with good quality will have few postmortems, so postmortems should be "your starting point, not your only source". The "higher-leverage move" is to capture operator corrections. When an operator flags an output and a supervisor edits it and adds commentary, the system should store four things in the private suite:

- the original input
- the flagged failure
- the corrected artefact
- the commentary

"That supervisor edit is gold."

### When a private suite misleads

- **Noise.** "Small private suites produce wide confidence intervals, so a five-point gap between two models is often just noise." Use the suite to catch major regressions, "not to chase marginal percentage gains".
- **Cost.** Full-application sandboxed evals are expensive, which is why Vercel runs its suite "on a more controlled schedule".
- **Git history leakage.** If the harness does not strip "future commits, tags, and reflogs", an agent "will simply inspect git, read the solution, and score 100 percent without solving anything".
- **Human judgement.** Taste stays human. Vercel's team (quoted): "Even with automated checks, we keep a human in the loop when building evals."

## Why it matters

The essay is a practical recipe for the [[Product Evals]] that benchmark critics recommend, and it arrived in the same week as [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]. It extends [[Multi-Turn Evaluation]]'s guidance to "build the eval from real traffic first" and its finding that earlier human corrections can label a first eval set. Here, incidents and supervisor edits are the real traffic.

The validation step, with a reference solution, a second valid solution and a broken control, is an answer to [[Agentic Testing]]'s question of who checks the oracle. It guards against the grader failures that benchmark audits keep finding. The git-history warning is a [[Benchmark Optimization]] leakage risk specific to evals built from fixed bugs. Benchmark audits report the same exploit in the wild, for example reference fixes left as unreachable Git objects.

## Tensions / open questions

- **The quantitative evidence is secondhand.** The Vercel figures come from a Next.js blog post, and Vercel is the author's main example. The essay gives no numbers from a suite the author built.
- **The two Vercel suites may not be comparable.** The "near 100 percent" models on the public suite and the 0–4 percent on the private suite are different tasks and possibly different harnesses. The drop shows the private tasks are harder, not by how much any one model is overrated.
- **No sizing guidance.** The author says a five-point gap is "often just noise" but gives no suite size, number of trials or confidence-interval method.
- **No method for grading operator corrections.** Translation, entity resolution and report writing are not checked by a test script the way code is. How a supervisor's corrected artefact becomes an automated check is not spelled out, and it may need a model grader.
- **Git leakage is only half the risk.** Stripping future commits closes the git route, but an agent with web access could still find a public fix. Benchmark audits report web lookups of answer keys.

## Affected pages

- [[Benchmark Optimization]]
- [[Multi-Turn Evaluation]]
- [[Agentic Testing]]
- [[Vercel]]
- [[Product Evals]]

## Raw capture

- [[knowledge-base/raw/sources/Your Postmortems Are Your Best Eval Set]]

## Citations

- Canonical URL: <https://www.lukasmarquardt.com/writing/your-postmortems-are-your-best-eval-set/>
- By Lukas Marquardt on lukasmarquardt.com, published December 14, 2026; captured December 15, 2026. The captured link carried a `utm_source=tldrnewsletter` parameter, removed here.
- The Vercel and Next.js figures are secondhand, citing Aurora Scharff and Jiwon Choi on the Next.js blog, 10 December 2026. The Rauch "eval engineering" remark is from a post on X, 10 December 2026. The Palantir anecdote is the author's own experience.

## Related pages

- [[Benchmark Optimization]]
- [[Multi-Turn Evaluation]]
- [[Agentic Testing]]
- [[Product Evals]]
- [[Vercel]]
- [[Andrej Karpathy]]
- [[Hamel Husain]]
- [[Shreya Shankar and Hamel Husain - Evals for AI Engineers]]
- [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
