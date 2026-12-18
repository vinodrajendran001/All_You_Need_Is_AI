---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-07-arun-patro-browser-automation-code
source_title: "Browser Automation as a Code Optimization Problem"
source_author: "Arun Patro, Jalen Xing, Junho Choi"
source_url: "https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem"
tags:
  - source/summary
  - browser-agents
  - programmatic-tool-calling
  - harness-optimization
  - evaluation
source_ids:
  - src-2026-12-07-arun-patro-browser-automation-code
status: active
---

# Browser Automation as a Code Optimization Problem

## Summary

Three Ramp engineers describe how they rebuilt the browser agent behind Ramp's finance assistants. It
writes code instead of clicking, and other agents optimize the reusable site code it calls. First,
13 browser tools were replaced by one `RunCode` tool that executes a short Playwright-style program,
which "more than doubled our eval pass rate". Second, per-site **playbooks** (notes plus `site.*`
functions) are improved offline by agents in an eval loop. The loop must reject lucky runs and
overfitting: in one simulation, "our own optimizer promoted a change that cut our pass rate in half."
The resulting campaign runner, **harness-opt**, accepts a change only when it beats measured noise and
passes held-out sibling cases. These are **first-party** engineering results from Ramp's own eval
system, Browser Factory, on real websites.

## Key claims

### Code instead of clicks

- A click-at-a-time agent takes "25–50 calls" and keeps every screenshot in context. With `RunCode`, the
  clicking and waiting happen inside the program and "only the final results go back to the model's
  context window", the same principle as Anthropic's code execution with MCP.
- The MacBook-to-cart task: the old agent took **4:45**, about **40** tool calls, **1.63M** tokens and
  **$0.75**. The new one took **1:10**, **7** calls, **119K** tokens and **$0.09**. "Numbers are eval
  averages; the actions shown are illustrative."
- On the same **28** purchase sites, switching to code took the non-blocked pass rate "from 33.5% to
  81.5%, with 59% fewer tokens per passing run."

### Designing the code tool for the model

- **No new language.** "the model has read a lot of Playwright and TypeScript and none of ours", so the
  API uses familiar calls like `page.goto`, `locator` and `getByText`, and mistakes are bugs the model
  already knows how to fix.
- **Partial success.** If a click went through but the following read failed, the result says
  `actions_completed: true` and tells the agent to reread the page. An action is "safe to retry" only
  when Playwright's log shows it never reached the page, because on a checkout page "a blind retry can
  mean a second order".
- **Compact errors.** "a missed locator lists up to five similar controls", a blocked click names the
  overlay, and a timeout keeps the last useful state. Site notes load only for the current domain, and
  the full SDK stays behind `browser.help()`.
- **Security.** "The code can touch the page and nothing else": no shell, no filesystem beyond sandboxed
  downloads, and no network beyond the page. Purchases use single-purpose agent cards, and "The runtime
  fills login fields directly and blocks reading them back."
- The browser agent runs as a **subagent behind a tool** on Laminar, Ramp's harness for Glass, Ask Ramp,
  and the Inspect coding agent. Browsing would bloat the caller's context, and the handoff is small: a
  goal and a site in, a brief outcome out.

### Grading the final state

Agents often reported success too early, for example reaching checkout without placing the order. Ramp
moved to grading each requirement against the final DOM, screenshots and trace. On 28 runs where
whole-task and per-requirement grading disagreed, blind human labels agreed with per-requirement
grading **22** times and with whole-task grading **4** times, with "no false passes from
per-requirement grading". The other **2** were labelled blocked. Failures that are not the agent's
fault (outages, bot walls, flaky cases) are labelled separately.

### Playbooks and the optimization loop

- A playbook is a markdown file per site with notes and functions. The agent sees only each function's
  one-line contract. On B&H, two playbook functions took a run "from 44.7s to 23.5s and from 5 code calls
  down to 2". The rules: claim success only after verifying (add-to-cart reads the cart), leave choices
  to the agent ("Functions never pick a product"), return less, and say whether a failed action might
  already have happened.
- The optimization is framed as: objective, lower latency and cost; constraint, a pass rate no worse
  than main on the same case and on a similar one; evidence, "up to 6 alternating runs each, win larger
  than baseline noise, no failed site functions"; action space, one site's playbook, with "grader and
  eval case stay locked".
- Agents mine sessions for new eval cases twice a week. Evals run hourly. Triage names one cause
  ("judge, case, playbook, site or flake"), and an Inspect agent rewrites the playbook. "engineers still
  need to merge the playbook PR."
- On McMaster-Carr, the code agent without a playbook was slower than the old click agent ("about 45s on
  an order versus 32s"). One new function gave "45.3s → 23.1s, one code call, and 3 of 3 candidate runs
  passing."

### Telling a real win from noise

- "One playbook took 110s on one run and 198s on the next, so at two runs a side, an unchanged playbook
  performs better about one time in five." The easiest overfit is writing "the exact item, quantity or
  ZIP code" into the playbook.
- **harness-opt**, built by Ramp Labs engineer Jeff Zheng, measures variance with no change, then
  alternates candidate and current runs up to six times each. It accepts only gains that clear a noise
  threshold adapted from Google Research's RRSI method and pass held-out sibling cases. It rejects edits
  that name the case's item, quantity or address.
- Simulating whole campaigns exposed a promoted playbook that was twice as fast but whose pass rate had
  "fallen from 100% to 50%". The rule became: "a lower pass rate must reject a candidate, however fast it
  is."
- UPS: "264s to 74s at an eighth of the cost". Domino's: a winner "that was 46% faster never shipped
  because one of its functions failed once in the final check."
- Each campaign records at most two lessons. Site-specific fixes go into playbooks, and cross-site fixes
  go into the agent's prompt, SDK or error feedback, a slower loop that stays engineer-approved.

### Results

- **19** of **39** sites got a playbook that passed the evidence check, with median latency down
  **41%** and cost down **65%** (medians of each site's candidate-vs-main change). The other 20 did not
  pass. Michaels' playbook "worked every time and still made the run 28% slower", so it was declined.
  SupplyHouse rolled itself back, leaving the rule "when a fix fails, make the function smaller."
- Of the **456** pull requests merged into Browser Factory between September 8 and October 31, **310**
  came from coding-agent branches.
- Playbooks are "workarounds" for sites not built for agents. Stripe's invoice pages now expose tools
  over WebMCP, which the agent calls from its code.

## Why it matters

This is a measured, production case for [[Programmatic Tool Calling]] in the browser, where
[[Computer Use Agents]] usually work one screenshot and one click at a time. It also shows the next
step: once the agent's work is code, it becomes an artifact other agents can optimize, which is
[[Harness Optimization]] at the level of per-site functions. The most transferable part is the
optimizer's guardrails: measure noise with no change, alternate runs, hold out sibling cases, ban edits
that name the test's specifics, and simulate the optimizer before trusting it. These directly address
the metric-gaming failures on [[Benchmark Optimization]].

## Tensions / open questions

- **First-party and partly illustrative.** The MacBook figures are eval averages and the actions shown
  are illustrative. Per-site percentages appear only in a chart for 12 of the 19 sites.
- Two denominators: the 28-site clicks-vs-code benchmark and the 39-site set tested after the evidence
  check went live. Fewer than half of the 39 got an accepted playbook.
- Up to six runs a side still costs "up to a dozen evals per campaign", so the loop runs only on
  higher-value sites. The authors say `RunCode` alone "sufficed for the majority of cases".
- The 22-of-28 human agreement covers only the disagreement cases. It does not measure the grader's
  overall false-pass rate.
- Human merge approval remains, but the authors "see a world where agents can continuously merge".

## Affected pages

- [[Programmatic Tool Calling]]
- [[Computer Use Agents]]
- [[Harness Optimization]]
- [[Benchmark Optimization]]

## Raw capture

- [[knowledge-base/raw/sources/Browser Automation as a Code Optimization Problem]]

## Citations

- Canonical URL: <https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem>
  (the captured link carried a `utm_source` tracking parameter, removed here).
- Ramp Builders blog, by Arun Patro, Jalen Xing and Junho Choi (the third author's captured name
  carried a stray "<>", removed here); captured 2026-12-11. The capture's `published` field is blank
  and the URL has no date. The publication date **2026-12-07** was recovered from the public page's
  `datePublished` metadata by a read-only fetch; no figures were taken from the web page.

## Related pages

- [[Programmatic Tool Calling]]
- [[Computer Use Agents]]
- [[Harness Optimization]]
- [[Benchmark Optimization]]
- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[AI Builder Club - WebMCP Tutorial - How Agents Use Websites as Tools]]
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
- [[LLM-as-a-Judge]]
- [[Coding Agent Harness]]
- [[Tool Roster Economics]]
