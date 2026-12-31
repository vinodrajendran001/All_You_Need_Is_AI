---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-30-zeyliger-lazycue-browser-tests
source_title: "Let Your Browser Tests Heal Themselves"
source_author: "Philip Zeyliger"
source_url: "https://blog.exe.dev/lazycue"
tags:
  - source/summary
  - testing
  - coding-agents
  - ci
  - browser-automation
source_ids:
  - src-2026-12-30-zeyliger-lazycue-browser-tests
status: active
---

# Philip Zeyliger - Let Your Browser Tests Heal Themselves

## Summary

This is a short product post on the exe.dev blog by Philip Zeyliger, and partly tongue-in-cheek. It opens: "The deterministic test lobby has taken us for fools". It introduces LazyCue, a browser-testing tool kept in the Shelley Git repository. A LazyCue test is plain English. An embedded agent turns it into cached browser steps. CI replays the cache. If replay fails, the agent tries to repair the cache. If the repair succeeds, LazyCue commits it and CI pushes the modified tree. The post gives one example run with timings and a token cost. Otherwise it reports only the author's experience that "It works" and that cache churn has been minimal. It has no failure, heal-rate or false-pass data.

## Key claims

### The problem it answers

- Browser tests in Selenium, Playwright or Cypress are often encoded "in a way that's tied up with the implementation details", so they break when the page changes.
- His description of current practice: "We react to a test failure by cutting and pasting it into an agent, and then blindly (let's be honest) committing that."
- He found himself doing this with "Shelley's Playwright tests", and "LazyCue was born as a result".

### How it works

- "In LazyCue, the test is a paragraph or so describing what you want to test."
- On the first run, LazyCue's embedded agent writes the test. That means a stored "cache" of browser instructions.
- In CI, the cache runs without the agent. If it fails, "LazyCue calls out to an (embedded) agentic loop to "heal" the cache. If it can do that, it commits the changes, and CI forges ahead, **and pushes the modified tree**."
- He cites a precedent for CI changing the tree it tests. His team's ("Our") Lightweight Merge Queue "has been modifying the tree under test for formatting for almost two years now".
- The cache lives in `git`, "the one your CI system already carries around". He says this "works fine, as long as you're willing to put aside the dogma that CI must not change the repo under test."

### One example run

The example test is "navigate to /sharing-with-agents and verify there is a youtube embed" against the exe.dev blog, with an `ANTHROPIC_API_KEY` set.

| Run | Reported result |
| --- | --- |
| First (agent writes the cache) | `PASS [generated → v1]`, 3.046s total, 3.035s of it agent. Steps: navigate 490ms, `wait_visible iframe[src*='youtube']` 1ms. "7,175 in / 120 out tokens ~$0.029" |
| Second (cache replayed) | `PASS [cached v1]` in 861ms. Steps: navigate 547ms, the same wait 1ms. No token line is printed |

- "The second run is much faster because LazyCue reuses the cached cues." This is one run of each mode on one page, not a benchmark.
- The cached steps include the check itself. The wait for a YouTube iframe is what makes the test pass.

### Experience, tooling and name

- "It works. The cache churn has been minimal." That is his whole answer to whether it works, with no counts.
- He adds, "More seriously", that with more agentic development he does not have as much of a "feel" for "which tests are really important and fail for the right reasons". He says LazyCue tests are no different from other tests in this respect.
- LazyCue can record videos of its runs. The post shows a Shelley test that checks ANSI colour codes in tool output.
- It is written in Go on the chromedp library, so it does not need Node to run browser tests. It can be embedded in Go's test framework or called directly.
- The name comes from the theatre cue given to an actor who forgets a line. "All the other theater names (Playwright, Puppeteer, Stagehand, …) were taken".

## Why it matters

The vault's testing guidance recommends "agent at authoring time, model out of CI". LazyCue keeps a model in CI as a fallback and lets it commit its own repairs. That answers an open question on [[Agentic Testing]]: what maintains a suite as the application drifts? It answers by accepting the risks the guidance was written to avoid. The design keeps the cheap, deterministic path for most runs and pays for a model only on failure. The cost of that bargain is that a heal is an unreviewed change to the test, made by the system the test is meant to check. For the wider lifecycle on [[AI-Native Software Development Lifecycle]], it is a concrete counterexample to "agents produce candidates, deterministic systems decide".

## Tensions / open questions

- **A heal can change what is checked.** Editorial observation: the cache stores the assertion steps as well as the navigation, such as the YouTube iframe wait. The post does not say what stops a heal from rewriting a check so that a regressed feature passes. [[Agentic Testing]] warns that self-healing locators can go green over broken features.
- **No human approval for test changes.** A healed cache is committed and pushed by CI. That runs against rules elsewhere in the vault that test changes need human approval with a rationale.
- **Formatting is not behaviour.** The merge-queue precedent rewrites formatting, which cannot change what a test checks. A heal can.
- **Evidence is anecdotal.** "The cache churn has been minimal" is unquantified. The post gives no heal success rate, no count of false passes, and no cost for heal runs.
- **The author's own caveat.** He says he has lost some "feel" for which tests fail for the right reasons. That loss is the condition under which an unreviewed heal is least likely to be caught.

## Affected pages

- [[Agentic Testing]]
- [[AI-Native Software Development Lifecycle]]

## Raw capture

- [[knowledge-base/raw/sources/Let Your Browser Tests Heal Themselves]]

## Citations

- Source URL: <https://blog.exe.dev/lazycue>
- Attribution: Philip Zeyliger (capture author field), on the exe.dev blog. LazyCue's code is in the Shelley repository under the boldsoftware GitHub organization. The capture does not state how exe.dev and boldsoftware are related.
- Dates: published and captured 2026-12-30 per the capture. The source ID uses the publication date. A `utm_source=tldrnewsletter` parameter was removed from the URL.
- The example commands and API-key setup were treated as text and not run. The linked video was not viewed.

## Related pages

- [[Agentic Testing]]
- [[AI-Native Software Development Lifecycle]]
- [[Coding Agent Harness]]
- [[Yehuda Cohen - On Trying to Outrun AI]]
- [[Steve Krouse - A Protocol for Malleable Software]]
- [[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]]
- [[Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal]]
