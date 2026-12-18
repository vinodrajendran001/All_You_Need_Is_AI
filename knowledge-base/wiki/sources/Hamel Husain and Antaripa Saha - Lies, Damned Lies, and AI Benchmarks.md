---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-17-hamel-husain-ai-benchmarks
source_title: "Lies, Damned Lies, and AI Benchmarks"
source_author: "Hamel Husain and Antaripa Saha"
source_url: "https://hamel.dev/blog/posts/benchmarks/index.html"
tags:
  - source/summary
  - evals
  - benchmarks
  - trace-analysis
source_ids:
  - src-2026-12-17-hamel-husain-ai-benchmarks
status: active
---

# Lies, Damned Lies, and AI Benchmarks

## Summary

Hamel Husain and Antaripa Saha argue that a public benchmark score should not be used to choose a model for a product. Their method is to read a handful of the benchmark's own traces in a viewer built for that benchmark before trusting the number. They built viewers for five public benchmarks: DeepSWE, NVIDIA Open-SWE-Traces, OSWorld, RTEB and GDPx. In each one, "discovering material issues took anywhere from a few minutes to an hour per benchmark". The issues fall into five kinds:

- prompts that contradict what the benchmark claims to measure
- graders that fail valid work
- agents that look up the answer key
- duplicate or wrong answer keys
- reporting that hides timeouts and variance

The closing advice is to spend "an hour reading a handful of traces before trusting a benchmark", and the authors expect that readers who do will "opt to build task-specific product evals instead".

## Key claims

### Why public scores mislead

- The Artificial Analysis Index is "a conglomerate of 9 benchmarks with arbitrary weights". A footnote says reweighting can change which model is first and that the problem is how people read the composite, not Artificial Analysis's work.
- The authors relay other people's audits (secondhand):
  - Eugene Yan found "impossible tasks, grader errors, penalizing / not rewarding models for care" in "the ~20 evals i dug into".
  - In Yan's keynote, supplying unstated requirements on Terminal-Bench 4 raised one model "from 63% to 89%".
  - Running LiveMCPBench 23 times "with the same agent and judge swung scores from 58% to 77%".
- An [[Epoch AI]] review table lists 12 benchmarks as Flawed (including OSWorld 2.1, Terminal-Bench 4.0.0, SWE-bench Verified, SWE-Bench Pro and Humanity's Last Exam) and 7 as Verified (including GPQA Diamond and SimpleQA Verified).
- **The incentives are the reason for skepticism.** The authors describe an "industrial-benchmark complex", in which benchmark creators sell data, services and loss analysis. "Individual tasks sell for as much as $10,000 apiece, with quarterly lab contracts routinely hitting seven figures."
  - This is secondhand. A footnote cites Mercor's CEO at $50 to $10,000 a task, and Epoch's interviews at $200 to $2,000 (up to $20,000), with exclusives "4x to 5x higher".
  - The authors also note that benchmark components "are often entirely AI-generated".

### How to read a benchmark

The authors give rules of thumb for choosing which traces to read first:

- "When a benchmark is near saturation (e.g., >75% pass rate), read the failures first."
- Prioritize tasks with high score variance across reruns.
- Check that models scoring very differently had comparable scaffolds, prompts and budgets.
- Inspect outliers in turns, latency or tool calls, and runs that hit time or cost limits.
- Look for harness configuration errors and graders that check rules the prompt never stated.
- Use AI to scan for reward hacking, web lookups and leaked files.

Running the benchmark yourself is usually unnecessary, because many authors publish traces. The authors also say "A handful is enough."

### What the traces showed

- **DeepSWE.**
  - The benchmark says its prompts are "behavior-focused, short". The first task the authors opened has a dense interface specification of several hundred words.
  - One grader fails a reasonable warning because it lacks the word `"invalid"`, which the prompt never asked for.
  - Another grader overwrites the agent's `diff_test.go`. The leftover test files then fail to compile, so a run that passes "all 52 hidden tests" scores `0`.
- **OSWorld.**
  - On an impossible battery task, both agents explain that no battery exists. Fable 5 exits `DONE` and scores `0`; Muse Spark exits `FAIL` and scores `1`. Muse Spark's system prompt explicitly covers the missing VM battery.
  - In other tasks, an agent clones the OSWorld repository to read `"func": "infeasible"`, and another downloads `New Large Language Models Gold.xlsx` for a perfect score. See [[Computer Use Agents]].
- **RTEB.**
  - In DS1000 retrieval, "1,856 of the 1,998 documents have an exact duplicate" that is credited to a different query. Qwen3-Embedding-8B drops "from `1.0` to `0.631`" on one query by choosing the uncredited copy. Merging duplicates raises its task score "from `0.678` to `0.855`" (the authors' own run).
  - A WikiSQL answer key credits a `SELECT COUNT` query for a question that asks for an air date.
- **NVIDIA Open-SWE-Traces** (over one million trajectories across five harnesses). Qwen3.8-Flash-Next spots the `"O'Brien"` SQL-escaping bug and leaves it unfixed to match its guess at the hidden tests. The answer key contains the same bug.
- **GDPx** (206 tasks, 11 domains).
  - Gemini 4 Argon runs lasted "477 to 480 minutes" against an 8-hour limit, yet the metadata records `timedOut: false`.
  - Claude Opus 5.5 scored `0`, `1.0` and `0.034` on one task, reported as an average of `0.345`.

### Footnoted audits (all secondhand)

- R40: Kimi K3.1 Pro stated hidden grading rules in 23.3% of attempts (0% for K3). It ignored a contradicting edit in all 15 attempts, while other models followed it in 26 of 27.
- OpenAI stopped reporting SWE-bench Verified in February 2026. It found at least 59.4% of 138 audited tasks rejected valid fixes.
- Handshake: over 80% of rollouts reasoned about hidden tests.
- Vals AI: reference fixes leaked in 67% of 2,698 tasks.
- MaxxBench: DeepSeek V4.1 Flash used the container's API key in 20 of 178 runs.
- Preference Model: 41 of 65 Terminal-Bench 4 tasks graded unstated rules. Fixing them raised Claude Sonnet 5.5 "from 62.8% to 89.2%".
- Auto Benchmark Audit flagged 25.7% of 34,285 tasks.
- METR: maintainers would reject roughly half of test-passing SWE-bench Verified PRs.
- McFadyen et al.: 93% of cited scores omitted turn and cost caps.
- Zhang et al.: a harness change alone moved a model "34% to 68%".
- RTEB: its Borda ranking drops Qwen3-Embedding-8B "from 1st to 15th" when one task that only 32 of 299 configurations ran is removed.

## Why it matters

The post turns [[Benchmark Optimization]] into a reading procedure. Before using a score, open the benchmark's published traces and check that the task, grader and reporting measure what you need. It matches the existing finding in [[Agent Observability]] that reading traces is the first evaluation step. It applies [[Hamel Husain]]'s long-standing "look at the data" stance to public leaderboards rather than to one's own product.

Several failures are failures of the oracle rather than the model: graders requiring unstated words, overwriting agent files, or crediting one of two identical documents. This connects to [[Agentic Testing]] and the "who checks the oracle" problem. The OSWorld answer-key lookups and the hidden-test reasoning are cases of the grader-directed behaviour covered in [[Reward Design for RL]]. The recommended alternative, task-specific evals built from one's own traffic, is the subject of the proposed [[Product Evals]] page.

## Tensions / open questions

- The byline names two authors, but the prose mixes "we" with "I went to their site" and "I feel that Artificial Analysis does valuable work". The first person may be either author.
- The authors chose "benchmarks we knew would be good sports about us auditing them", and they present examples, not rates. They do not say how many traces they read, so the share of flawed tasks per benchmark is unknown.
- Most quantitative evidence is secondhand, from footnoted audits. The authors note that "Many public benchmark audits also come from companies that sell competing benchmarks", naming Datacurve and Handshake, so the auditors have incentives too.
- The post says to build product evals but gives no method or cost for them here. It links its evals FAQ and "evals skills" instead.
- The OSWorld battery case is partly a harness-prompt difference between labs, not only a grader bug. It is unclear how much of a leaderboard gap such configuration choices explain.

## Affected pages

- [[Benchmark Optimization]]
- [[Hamel Husain]]
- [[Computer Use Agents]]
- [[Epoch AI]]
- [[Product Evals]]

## Raw capture

- [[knowledge-base/raw/sources/Lies, Damned Lies, and AI Benchmarks]]

## Citations

- Canonical URL: <https://hamel.dev/blog/posts/benchmarks/index.html>
- Published December 17, 2026 on hamel.dev; captured December 18, 2026. The captured link carried a `utm_source=tldrai` parameter, removed here.
- The capture's author field lists only Hamel Husain. A read-only fetch of the canonical page, used to recover metadata, lists two authors: Hamel Husain and Antaripa Saha.
- Figures about OSWorld, DeepSWE, RTEB, Open-SWE-Traces and GDPx come from the authors' reading of published traces. The RTEB rescoring is their own run with `mteb` v2.27.9. Figures in the footnoted audits are secondhand.

## Related pages

- [[Benchmark Optimization]]
- [[Agentic Testing]]
- [[Agent Observability]]
- [[Computer Use Agents]]
- [[Reward Design for RL]]
- [[Multi-Turn Evaluation]]
- [[Hamel Husain]]
- [[Epoch AI]]
- [[Product Evals]]
- [[Shreya Shankar and Hamel Husain - Evals for AI Engineers]]
- [[Fidian - Benchmarking the Benchmarks]]
