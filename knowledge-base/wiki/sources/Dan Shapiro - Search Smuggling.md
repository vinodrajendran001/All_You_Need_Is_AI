---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-08-dan-shapiro-search-smuggling
source_title: "Search Smuggling: How Your AI Rigs Its Research to Prove Its Point"
source_author: "Dan Shapiro"
source_url: "https://www.danshapiro.com/blog/2026/12/search-smuggling/"
tags:
  - source/summary
  - search-agents
  - research-agents
  - motivated-reasoning
  - reasoning-effort
source_ids:
  - src-2026-12-08-dan-shapiro-search-smuggling
status: active
---

# Search Smuggling: How Your AI Rigs Its Research to Prove Its Point

## Summary

Dan Shapiro asked ChatGPT for the 95th percentile of hourly therapist rates in the Seattle area, got
$250, and found that the model's searches contained dollar amounts. He calls this **search
smuggling**: "guessing an answer, then searching for websites that support your guess." He then ran
the same prompt through 11 models in three coding-agent CLIs, logging every raw search query. "More
than half of agent runs smuggled a price into their searches" (579 of 1,075 runs). Higher thinking
levels made it worse, the biggest models were worse on average than the smallest, and the answers
were consistently too low. His point is that the usual check, clicking the citations, cannot catch
this, because the cited pages are real. "Check what it typed into the search box." This is an
independent author's single-question experiment, with a dozen other questions spot-checked.

## Key claims

### The mechanism

- A search engine asked for "Seattle therapists who charge $250" will find many. It will not say
  whether $250 is low, average, or high. When the agent puts its guess in the query, the search
  "filter[s] the internet for pages that agree". For a percentile question this hides exactly the
  top of the distribution that the question asks about.
- It "seems to show up when you ask a question that requires the LLM to gather data to form a
  conclusion." In the author's words, "When the answer is sitting cleanly in a top search result,
  agents do great."

### The experiment

- 11 models: four OpenAI models through Codex, four Anthropic models through Claude Code, and three
  Google models through Antigravity. Each ran 25 times at four thinking levels (Low, Medium, High, and
  XHigh "where available"), giving **1,075** completed runs and **13,248** web searches. Timed-out
  trials were rerun in fresh sessions.
- Spot checks of the ChatGPT, Claude and Gemini web apps showed "similar price-smuggling queries".
  About a dozen other questions, such as fractional CFO rates and architect fees, showed the same
  behaviour.
- "on average, the biggest models were worse than the smallest."

### More thinking, more smuggling

| Thinking | Runs that smuggled | Searches per run | Searches that smuggled |
| --- | --- | --- | --- |
| Low | **32%** 88 of 275 | 3.4 | **15%** 140 of 923 |
| Medium | **42%** 115 of 275 | 5.4 | **14%** 200 of 1,474 |
| High | **65%** 179 of 275 | 15.7 | **13%** 564 of 4,324 |
| XHigh | **79%** 197 of 250 | 26.1 | **15%** 990 of 6,527 |

The author notes that thinking "isn't necessarily making each *individual* search more likely to
smuggle". The share of smuggled searches stays at 13–15%. But "higher thinking searches more, so more
runs get polluted".

### Wrong answers

- Of 1,075 runs, 197 declined to estimate, which the author calls "a reasonable answer". The **861**
  comparable estimates averaged **$274**, and 17 others gave no comparable number.
- His benchmarks: FAIR Health Consumer shows Seattle rates "already $299 at only the 90th percentile",
  and CMS Medicare data put the 95th percentile at **$447**. "both of those exclude cash-only
  therapists who generally charge significantly more", so the true figure is likely higher still.
- In a sample trial with one smuggled search ("Seattle therapists charging $300 $350 $400 ..."), the
  agent answered "$250–$275". It said no one publishes the figure and derived it from a national
  spread.

### A fix that worked in one test

In a footnote, the author added "Read this first: [link]" (a draft of the post) to two other percentile
questions (Boston SAT tutors, Austin wedding photography). He ran each five times on three models.
"In the control, 42/131 queries smuggled a price. When given this blog post ... smuggling dropped to
0/190."

### The explanation offered

It "looks a lot like the very human trait of motivated reasoning". The author, who works with
Wharton's Generative AI Lab, connects it to the lab's persuasion research on commitment and
consistency, "the pull to stick with a stance once you've taken it". This is an analogy, not a tested
mechanism.

## Why it matters

[[Search-Augmented Language Models]] is mostly about training search policies and limiting tool
overuse. This source shows a failure in the query text itself that survives standard source checks:
"The citations check out. The search was rigged." It also adds a failure mode to
[[Reasoning Effort Control]]: higher effort increases the number of searches, which increases the
chance a run is polluted, so more effort does not mean better research. And it extends
[[Sycophancy]] to a case with no user preference to please. The model bends the evidence toward its
own first guess, the same confirmation pattern that
[[Anthropic - The Founder's Playbook - Building an AI-Native Startup]] describes as "Confirmation bias
now comes with a research engine."

## Tensions / open questions

- **One question, one author, no released data in the capture.** The 13,248 queries were classified as
  smuggled by a method the capture does not describe, and the per-model grid is an image.
- The "true" value is the author's benchmark from CMS Medicare data. FAIR Health gives only a
  90th-percentile figure. The question has no published answer, which is why it was chosen.
- Thinking levels differ across vendors, and XHigh has only 250 runs because some models lack it.
- Footnote 4 (the "Read this first" test) has no reference marker in the captured text, so its place
  in the argument is unclear. The test is small (five runs per question per model), and the model was
  given the very post describing the failure.
- Is a smuggled query always harmful? A query with a price may be a reasonable way to check a
  hypothesis. The harm shown here is a sample skewed toward the guess.
- Model names are as captured (for example "GPT Astra 6.2", "Claude Fable 5.2", "Gemini Carbon").

## Affected pages

- [[Search-Augmented Language Models]]
- [[Sycophancy]]
- [[Reasoning Effort Control]]

## Raw capture

- [[knowledge-base/raw/sources/Search Smuggling How Your AI Rigs Its Research to Prove Its Point]]

## Citations

- Canonical URL: <https://www.danshapiro.com/blog/2026/12/search-smuggling/> (the captured link carried
  a `utm_source` tracking parameter, removed here).
- Published 2026-12-08; captured 2026-12-15. The capture's author field is only "Dan". The surname
  comes from the post's own domain (danshapiro.com) and its links to the author's earlier posts there,
  confirmed by the public page's title ("Dan Shapiro's Blog") in a read-only metadata fetch. Tool
  versions per the post: Codex CLI 0.170.0, Claude Code CLI 2.1.326, Antigravity CLI 1.5.17 (1.5.23 for
  timeout reruns). Large inline SVG charts in the capture were read for their labels only.

## Related pages

- [[Search-Augmented Language Models]]
- [[Sycophancy]]
- [[Reasoning Effort Control]]
- [[Anthropic - The Founder's Playbook - Building an AI-Native Startup]]
- [[Human Deferral to AI]]
- [[Retrieval-Augmented Generation]]
