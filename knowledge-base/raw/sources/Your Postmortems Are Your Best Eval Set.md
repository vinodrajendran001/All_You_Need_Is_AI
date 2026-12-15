---
title: "Your Postmortems Are Your Best Eval Set"
source: "https://www.lukasmarquardt.com/writing/your-postmortems-are-your-best-eval-set/?utm_source=tldrnewsletter"
author:
  - "[[Lukas Marquardt]]"
published: 2026-12-14
created: 2026-12-15
description: "Why public benchmarks cannot choose a model for your codebase, and how to turn incidents into private evals."
tags:
  - "clippings"
---
Public benchmarks cannot tell you which model or coding agent will perform best on your codebase. The best evaluation set you can build is private, drawn directly from the production bugs, postmortems, and operational failures your own system has already produced.

In [Review the Problem, Not the Diff](https://www.lukasmarquardt.com/writing/review-the-problem-not-the-diff/), I argued that verification is becoming the core engineering skill and that an eval is simply encoded judgement. The obvious follow-up question is where those eval cases should come from. On 10 December 2026, Guillermo Rauch described how Vercel built hidden Next.js evals based on "subtle edge cases that led to product defects", noting that their job has shifted from "DX engineering" to "eval engineering".[^1]

Most engineering organisations already sit on the raw material for this. We write postmortems and 5-Whys, discuss them in a review meeting, and file them away in a wiki where nobody reads them again.

## Why public benchmarks cannot choose a model for your codebase

Public benchmarks measure general capability on shared, sanitised problems that have no access to your internal systems, conventions, or operational failure modes. While they help narrow down a shortlist of candidate models, they saturate quickly and cannot predict how a coding agent will handle the specific edge cases that break your production environment.

The industry's trust in public leaderboards has been eroding for a while. Andrej Karpathy put it plainly when he wrote, "My reaction is that there is an evaluation crisis. I don't really know what metrics to look at right now."[^2] He noted that MMLU is long past its usefulness, that SWE-Bench Verified is great but "itself too narrow", and that public arena leaderboards have been overfit by labs to the point where it is hard to tell how good models actually are.[^2]

Saturation happens even faster on narrower public suites. Vercel's Next.js team saw this directly with their earlier public `AGENTS.md` evals: models once passed 53 percent of the time without documentation, yet frontier models now hit 100 percent even without it.[^3] As their engineers wrote, "it was saturated, so we needed harder evals to keep improving Next.js".[^3] Once every frontier model scores near the ceiling, a benchmark stops telling you anything useful.

That does not mean public benchmarks are worthless. As Hamel Husain and Shreya Shankar explain, model benchmark scores "can help you choose a promising model as a starting point. To assess quality on your own tasks you need product evals".[^4] If you are building an agent that cancels customer orders, a high score on GPQA Diamond or Terminal-Bench tells you very little, because those benchmarks have no access to your systems.[^4]

## Why production incidents beat synthetic test cases

Production incidents make stronger evaluation tasks than synthetic benchmarks because they capture failures that already defeated your existing tests, code reviews, and engineering assumptions. Every postmortem records the exact state before the fix, the symptom as it first appeared, and what a working resolution actually required, all inside a codebase no model has seen.

During my time as a Forward Deployed Engineer at Palantir, we hit a failure that no public benchmark would ever think to test. We had a build for a large-scale dataset with a daily cutoff. In our test environment, hosted in a public cloud where every instance ran on UTC, the pipeline built cleanly without a single warning. Production, however, was air-gapped in the Middle East. The timezone mismatch broke our daily cutoff assumptions completely. We had to snapshot and rebuild from scratch, leaving the customer with stale and incorrect data while we recovered.

As I wrote in [Forward Deployed](https://www.lukasmarquardt.com/writing/forward-deployed/), the hardest problems always live at the boundary of operational reality. A coding agent that aces algorithm puzzles can still walk straight into a regional timezone assumption if it has never been tested against the constraints of your actual deployment environment.

Vercel's recent shift shows how stark the gap is once you test against real-world friction. Their Next.js team built a private suite of full-application tasks, drawing ideas from production incidents on customer sites and internal products like v0 and vercel.com, alongside agent friction reports and new feature coverage.[^3] They packaged the tasks with Harbor, "a framework for specifying sandboxed agent tasks for evaluation and optimization" from the makers of terminal-bench, and kept them private to avoid eval contamination.[^3][^5]

The scores collapsed immediately. Smaller models that scored near 100 percent on the earlier public suite dropped to between 0 and 4 percent on pass@1, while frontier models landed between 8 and 42 percent.[^3] Vercel built that suite primarily to improve Next.js rather than to rank models, yet the by-product is clear: real product defects separate capable agents from lucky ones in a way public leaderboards never will.[^3]

## How to turn postmortems and operator feedback into private evals

Turning a postmortem or operational failure into a private eval requires capturing three elements: the starting environment before the fix, the original problem statement without the diagnosis, and an automated check on observable outcomes. When paired with live operator corrections, this turns everyday operational friction into a continuously compounding test suite.

Husain and Shankar offer a simple rule that should govern every team's eval strategy: "Write evaluators for errors you discover, not errors you imagine."[^4] Because Harbor defines a task as "an instruction, environment, and test script", mapping a documented postmortem into an eval is straightforward:[^6]

- **The starting environment:** Check out the repository at the commit immediately before the fix, inside an isolated sandbox that mirrors your real production constraints.
- **The unvarnished instruction:** Write the prompt the way the symptom was first reported, stripping out the root cause and the 5-Whys diagnosis so the agent has to investigate.
- **Outcome-based grading:** Grade on observable, user-visible outcomes rather than specific code patterns, just as Vercel uses Playwright tests on running applications to catch the browser, caching, and navigation failures that clean builds hide.[^3]
- **Task validation:** Prove the task itself works before trusting its scores by validating it against a reference solution, a second valid solution, and a deliberately broken control.[^3]

If your engineering quality is high, however, you will not have a massive pile of postmortems and 5-Whys to draw from. That is a good problem to have, and it means postmortems should be your starting point, not your only source.

The higher-leverage move is closing the loop on live operational feedback. In complex applied AI systems, the work rarely stops at a single prompt. Consider a pipeline that ingests multimedia input, transcribes, translates, and summarises it, resolves entities against multiple existing records for people and locations, and compiles structured reports for operators. When an operator flags an incorrect output in production, a supervisor edits the result and leaves commentary explaining what was wrong.

That supervisor edit is gold. Instead of letting the correction disappear into a ticket queue, the system captures the original input, the flagged failure, the supervisor's corrected artefact, and the commentary, then feeds them straight into the private eval suite. Every human correction permanently raises the bar for the next model upgrade or prompt change.

![Loop diagram of how production failures become a private eval suite. A postmortem or an operator correction becomes an eval task, the tasks form a private suite, and the suite tests the next model. New failures of that model lead back to postmortems.](https://www.lukasmarquardt.com/diagrams/incident-to-eval.svg)

From incident to eval

## When a private eval set misleads you

A private eval set built from a small archive of postmortems is noisy, expensive to run, and vulnerable to subtle data leakage. Treating its pass rates as precise rankings rather than rough directional signals will lead you to overfit your harness or make bad model decisions on statistically thin evidence.

A handful of postmortems will not give you a leaderboard accurate to two decimal places. Small private suites produce wide confidence intervals, so a five-point gap between two models is often just noise. Use your private suite to catch major regressions and separate models that genuinely understand your system from those that fail outright, not to chase marginal percentage gains.

Cost and cadence matter as well. Running full-application agent evals in sandboxed environments is far more expensive than running unit tests or performance benchmarks, which is why Vercel runs theirs on a more controlled schedule.[^3]

There is also a subtle trap when turning past bugs into evals: git history leakage. Because the bug is already fixed, the patch sits right there in your repository history. If your eval harness does not strip future commits, tags, and reflogs from the sandbox, a resourceful coding agent will simply inspect git, read the solution, and score 100 percent without solving anything.

![Diagram of a repository history as a row of commits. The eval task starts at the commit just before the fix, and the agent can read the history up to that commit. The fix commit and the commits after it are stripped from the sandbox.](https://www.lukasmarquardt.com/diagrams/sandbox-before-fix.svg)

Sandbox stops before the fix

Finally, automation does not remove the need for taste. In [Against the Software Factory](https://www.lukasmarquardt.com/writing/against-the-software-factory/), I argued that automated checks should carry mechanical correctness rather than human gatekeepers. That still holds, yet defining what "good" looks like remains a human responsibility. As Vercel's team puts it, "Even with automated checks, we keep a human in the loop when building evals."[^3]

## The Incidents You Already Paid For

You already paid for every production incident in downtime, stale data, and late-night debugging. Filing the postmortem away in a wiki means you absorb the cost and never collect the return.

Turning those failures, alongside the daily corrections of your operators, into private evals changes the economics of mistakes. Every edge case that hurts you once becomes a permanent guardrail against future regressions and a sharper lens for choosing the right models.

When Rauch says the job is shifting from "DX engineering" to "eval engineering", he is pointing to where the leverage now lives.[^1] Models will keep getting faster and cheaper, and public leaderboards will keep saturating. The teams that win will be the ones that turn their own operational scar tissue into the test suite nobody else has.

[^1]: Guillermo Rauch (@rauchg), Vercel, 10 December 2026, [post on X](https://x.com/rauchg/status/2131082259918938388)

[^2]: Andrej Karpathy (@karpathy), 2 March 2025, [post on X](https://x.com/karpathy/status/1896266683301659068)

[^3]: Aurora Scharff and Jiwon Choi, How Next.js makes your apps safer, faster, and better with every release, Next.js blog, 10 December 2026, [article](https://nextjs.org/blog/how-nextjs-makes-your-apps-safer-faster-and-better-with-every-release)

[^4]: Hamel Husain and Shreya Shankar, AI Evals: Everything You Need to Know, 18 September 2026, updated 28 November 2026, [article](https://hamel.dev/blog/posts/evals-faq/)

[^5]: Harbor, Harbor: evaluate agents in sandboxed environments, [documentation](https://www.harborframework.com/)

[^6]: Harbor, Task overview, [documentation](https://docs.harborframework.com/tasks/overview)