---
type: social-post
created: 2026-12-18
updated: 2026-12-18
tags:
  - post
  - ai-agents
  - llm-inference
  - model-routing
platforms:
  - linkedin
  - x
pages_used:
  - "[[Model Routing]]"
  - "[[Perplexity - Collaboration Beats Routing]]"
  - "[[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]]"
  - "[[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]"
  - "[[KV Cache]]"
  - "[[Reasoning Effort Control]]"
  - "[[Agent Delegation]]"
  - "[[Serving Benchmarks and Goodput]]"
  - "[[Post Archive]]"
  - "[[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]"
  - "[[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]]"
  - "[[Ian Barber - All Models Are Hardware Co-Design]]"
  - "[[Fermion Research - Introducing Phonon Nano]]"
  - "[[Hugging Face - Introducing Diffusers.js]]"
  - "[[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]"
topics:
  - context hand-offs between model calls
  - model routing versus delegation
  - reasoning history retention
  - cache hit economics
covers_from: 2026-12-11
covers_through: 2026-12-18
status: ready
---

# The Hand-Off Is Part of the Product

## LinkedIn post

An AI model stopped thinking on most of its later turns.

It wasn't broken. The app talking to it was quietly deleting its notes.

That was one of three things I read this week. Together they changed where I'd look first when an AI agent gets slow, worse or expensive: the hand-offs, before the model.

An agent works in a loop. It calls a model, uses a tool, sends the conversation back, and repeats. What survives each round trip matters more than I expected.

In the first, an engineer ran an open model as his daily agent on one local machine. When his client app stripped the model's earlier reasoning from the history, 62 to 84% of later turns came back with no reasoning. With the reasoning kept, at high effort, it was 1 turn in 69. Answers stayed correct, but the worst low-effort run took 49 turns instead of 24 to 28.

The second pitted "routers", which pick a model each turn, against a strong model that stays in charge and hands subtasks to a cheap one with a written brief. Same two models, three agent benchmarks. Routers: about 41% at roughly $7 a task. The pair: 53.1% at $3.32, about what the strong model managed alone, at half its cost. A router switch just dumps the whole conversation on the next model.

The same team kept the lead model's cache alive while it waited for its helper. Cache-miss cost fell from $1.61 to $0.18 per task.

The third is plain arithmetic: lifting a cache hit rate from 95% to 96% removes 20% of the input still to be processed.

So the way I read it, the hand-off is part of the product. What you carry, drop or cache decides what the model knows, and what you pay for it to remember.

From the serving side, my KV-cache-aware routing benchmarks for a vLLM/Kubernetes engineering assistant (sending each request to where its context is already cached) showed 93.6% lower shared-prefix median time to first token (TTFT) and 4.1x peak SLO-compliant multi-turn chat goodput. That's routing between copies of one model, so it proves nothing about theirs. The lesson rhymes, though: where context lives is a performance decision.

Fair warnings. The first is one person's setup, three runs per setting. The second is the vendor's own test, one run per task, with most savings on its own benchmark, and the cache trick worked with only one of three providers. The essay measures nothing.

Still, before swapping models to fix cost or quality, I'd check what the client sends back, how often the cache misses, and how long the first word takes. And I'd like routers judged over repeated runs with cache misses and waiting time on the bill, and providers treating "keep my context alive" as a default, not a hack.

What's the most expensive thing your agent forgot?

Sources:
https://runtimenotes.com/blog/beyond-tokens-per-second-qwen4-35b-a3b-on-a-gb10/
https://www.perplexity.ai/hub/blog/collaboration-beats-routing
https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage

#LLMInference #AIAgents #MLOps

## X post

Counts include spaces and punctuation; each URL counts as 23 characters under X's link
weighting. Number labels, counts, and code fences are outside the copy-ready text.

**A) Standalone** (270 chars):

```text
Two hosted AI routers, limited to the same two models, scored about 41% at ~$7/task. A strong model handing subtasks to a cheap one with a written brief: 53.1% at $3.32. Vendor's own test, one run per task. Watch the hand-off, not just the model. https://www.perplexity.ai/hub/blog/collaboration-beats-routing
```

**B) Thread:**

1. (241 chars)

```text
An AI model stopped thinking on most of its later turns. It wasn't broken. The app talking to it was quietly deleting its notes. Three things I read this week point the same way: what happens between model calls matters as much as the model.
```

2. (213 chars)

```text
An AI agent works in a loop. It calls a model, uses a tool, then calls the model again with the conversation so far. Servers can cache the part they've already processed, so the next call doesn't pay to reread it.
```

3. (264 chars)

```text
One engineer's local agent: when the client stripped earlier reasoning from the history, 62-84% of later turns had none. Kept, at high effort: 1 turn in 69. Answers stayed correct; the worst run took 49 turns vs 24-28. Suspected cause, unproven: the chat template.
```

4. (273 chars)

```text
Second: two hosted routers picking a model per turn, limited to the same two models, scored 41.4% and 40.9% at ~$7/task. A strong model in charge, handing subtasks to a cheap one with a written brief: 53.1% at $3.32. A router switch passes the whole conversation, no brief.
```

5. (271 chars)

```text
The same team kept the lead model's cache alive while it waited for its helper: cache-miss cost fell from $1.61 to $0.18 per task, total cost down 36%, same score. And a third piece does the arithmetic: cache hits from 95% to 96% remove 20% of the input still to process.
```

6. (278 chars)

```text
Fair warnings: the first is one person, 3 runs per setting. The second is the vendor's own test, one run per task, savings mostly on its own benchmark; the cache trick worked on 1 of 3 providers. The essay has no measurements. Still, the hand-off looks like part of the product.
```

7. (266 chars)

```text
My own KV-cache-aware routing benchmarks for a vLLM/Kubernetes engineering assistant showed 93.6% lower shared-prefix median time to first token. That's routing between copies of one model, so it proves nothing here. Same lesson, though: where context lives matters.
```

8. (239 chars)

```text
Before swapping models, I'd check what the client sends back and how often the cache misses. And I'd judge routers over repeated runs, counting cache misses and waits. https://runtimenotes.com/blog/beyond-tokens-per-second-qwen4-35b-a3b-on-a-gb10/ https://www.perplexity.ai/hub/blog/collaboration-beats-routing https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage
```

**Ship:** the thread. Post 1 carries the same hook as LinkedIn and stands alone; the standalone is
the fallback when a single post is wanted, and leads with the router numbers instead.

## Hook variants

1. **Curiosity gap (recommended):** An AI model stopped thinking on most of its later turns. It
   wasn't broken. The app talking to it was quietly deleting its notes.
2. **Number-led contrast:** Two AI "routers" lost to a simple written hand-off, using the exact
   same two models, at under half the cost.
3. **Myth correction:** We keep asking which AI model is best. Three things I read this week say
   much of the bill is decided somewhere else: in what gets passed along, or dropped, between calls.

**Recommended:** variant 1 for LinkedIn and X post 1. It fits in the two lines LinkedIn shows
before "see more" (127 characters across the first two paragraphs), needs no technical
vocabulary, and opens a question any reader wants answered: why would a working model stop
thinking? The body answers it in the first article's paragraph and then widens it into the
thesis. Variant 2 is sharper for a technical room, so it leads the X standalone with its
vendor-test and one-run qualifiers attached. Variant 3 is the thesis paragraph's idea.

## Why this topic

**Window:** 2026-12-11 through 2026-12-18, inclusive, anchored to the newest active ready post's
`covers_through`. The December 11 ingest and lint entries precede that post in the log and were
scored in the previous run. Entries after it: the December 18 "Anthropic's R&D Threshold, Product
Evals, Post-Training Scaling Laws, and Compression as Prediction" ingest (42 sources), the
December 18 lint pass, the empty-capture deletion, and the Post workflow change. The Git
cross-check found only automatic sync commits since 2026-12-11; every source summary created
2026-12-18 belongs to the logged ingest, and no unlogged source summary appeared.

**Source exclusion:** none of the 42 window sources is a ByteByteGo item, and none of the three
selected summaries or the scored alternatives cites ByteByteGo. The ingest added Affected pages
entries to one earlier ByteByteGo summary, which was not considered.

This is the first run under the multi-article, author-lens, and reach rules adopted on
2026-12-18. Scores are editorial judgments, 1-5. Clarity, completeness, and lens fit are hard
gates and must each be at least 4.

| Angle: thesis and articles (role) | Clarity | Completeness | Lens fit | Surprise | Concreteness | Reach | Freshness | Total | Decision |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **The hand-off is part of the product**: what is carried, dropped, or cached between model calls decides much of an agent's cost and behaviour. [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]] (mechanism, practical case: a client that drops past reasoning switches reasoning off); [[Perplexity - Collaboration Beats Routing]] (evidence and contrasting result: per-turn routers lose to a briefed hand-off; a kept-alive cache cuts miss cost); [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]] (interpretation: cache-hit arithmetic and who controls it) | 4 | 5 | 5 | 5 | 5 | 4 | 4 | 32 | Selected |
| **Your own traffic is the only benchmark that counts**: [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]] (evidence: public benchmark traces hide material issues), [[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]] (practical case: incidents as evals), Anand (contrast: agent work, not tokens per second) | 5 | 4 | 4 | 4 | 4 | 5 | 3 | 29 | Eligible; not selected. Marquardt is an argument from experience with secondhand evidence, and benchmark normalization was the 2026-09-11 post's ground. Archived. |
| **Cheap optimizers, expensive specifics**: agents commoditize general speedups, while hardware-fitted and traffic-fitted choices keep their value. Gao (thesis), [[Ian Barber - All Models Are Hardware Co-Design]] (mechanism: architectures fitted to training hardware) | 4 | 3 | 5 | 4 | 3 | 3 | 5 | 27 | Rejected by the completeness gate: both are opinion essays, Gao's anchor result is secondhand and unquantified in the capture, and Barber's DeepSeek reading conflicts with the vault's forensic record. Archived. |
| **Small enough to live on the device**: [[Fermion Research - Introducing Phonon Nano]] (an 8.4 MB speech model), [[Hugging Face - Introducing Diffusers.js]] (diffusion in the browser), Anand (a daily agent on one local machine) | 4 | 3 | 4 | 4 | 4 | 4 | 4 | 27 | Rejected by the completeness gate: two of three are first-party launch claims, and the angle drifts toward "product X released". |
| **How to spend a bigger inference budget**: [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] (swarms versus attempts), Perplexity (delegation versus routing) | 3 | 4 | 3 | 4 | 5 | 3 | 4 | 26 | Rejected by the clarity and lens-fit gates: research mathematics needs heavy setup and says little about serving under latency limits. |

**Spine:** [[Model Routing]], whose Perplexity section carries the router comparison. It has never
been a post spine and is not in cooldown. [[KV Cache]] and [[Reasoning Effort Control]] carry the
cache and reasoning-history evidence.

**Anti-repeat:** the 2026-10-16 post (cross-model cache handoffs) asked whether one model's
processed state can be handed to another; the 2026-10-30 post covered prompt-cache boundaries.
This post is new ground: whether the client, router, and provider preserve context at all, and
what losing it costs, measured in reasoning, dollars, and turns. No earlier post compared routers
with delegation or covered reasoning-history dropout.

## Reader check

**Passed:** reread the LinkedIn body, standalone, and thread without these notes.

| Cold-reader question | Answer from the public copy |
|---|---|
| What is the situation? | AI agents loop between a model and tools, sending the conversation back each time. |
| What is the single thesis? | The hand-off between calls (what is carried, dropped, or cached) is part of the product. |
| What did each article contribute, and why together? | First: dropping past reasoning switched reasoning off. Second: briefed hand-offs beat per-turn routers; keeping the cache alive cut miss cost. Third: small cache-hit changes remove large shares of work. All three locate cost and behaviour in what moves between calls. |
| Why does it hold? | The model only knows what it is sent, and anything not cached must be reprocessed and paid for. |
| Where can it fail? | One person and three runs; the vendor's own single-run test and own benchmark; cache trick on one of three providers; the essay measures nothing. |
| What does it mean for someone running models under constraints? | The writer's cache-aware routing result shows that where context lives is a performance decision; it is a different kind of routing and proves nothing about the articles. |
| What is the takeaway? | Before swapping models, check what the client sends back, the cache miss rate, and time to the first word. |
| What does the writer think could be better? | Judge routers over repeated runs with cache misses and waiting time counted; providers should keep context alive by default. |

**Also verified:** no section labels appear in either body; the hook fits the first two lines;
the LinkedIn post is 2,967 characters (485 words) including links and hashtags, under the
3,000-character limit; no author or publication is named (Perplexity, the routers' vendors,
Qwen4, Gemini, DeepSeek, GB10, and Hermes Agent are all left out); no article is a passenger,
since removing any one loses the mechanism, the measured contrast, or the arithmetic; "router",
"cache", and "goodput" are explained in place; "vLLM/Kubernetes", "KV-cache-aware",
"shared-prefix", "TTFT", and "SLO-compliant" appear only inside the verbatim Author-lens result,
each followed by a plain-language gloss. The thread's lens post drops the parenthetical acronym and
the goodput figure to fit 280 characters; it keeps the verbatim condition and scope.

## Fact check

**Passed** against the raw captures, the three summaries, [[Model Routing]], [[KV Cache]],
[[Reasoning Effort Control]], and the Author lens in [[Post Archive]]. Links are the summaries'
`source_url`s without tracking parameters. The public copy is ASCII.

| Public claim group | Support and boundary |
|---|---|
| Hook: stopped thinking on most of its later turns; not broken; the app was deleting its notes | Raw: "when the client omitted earlier reasoning from the conversation history, Qwen4 began returning zero reasoning tokens on most subsequent turns"; "Every run produced a correct report". "Later" keeps the hook true, because dropout started "between turns three and seven". |
| 62 to 84% of later turns with no reasoning; 1 turn in 69 when kept at high effort; answers correct; worst low-effort run 49 turns vs 24 to 28 | Raw: "62 to 84% of turns came back with no reasoning"; "only one of 69 turns returned no reasoning tokens"; "the longest omitted-reasoning run at low effort taking 49 turns ... against 24 to 28 turns for low effort with reasoning returned". The 62-84% spans low and high effort with reasoning omitted. |
| Suspected chat-template cause, unproven (thread) | Raw: "appears to be in Qwen4's chat template"; summary tension: "inferred, not traced in code". |
| Routers pick a model each turn; same two models; three agent benchmarks; about 41% at roughly $7; pair 53.1% at $3.32; about what the strong model managed alone at half its cost | Summary table: routers 41.4% ($7.06) and 40.9% ($6.94); pair 53.1% at $3.32; strong model alone 53.0% at $6.32 ($3.32 is 53% of $6.32); averaged across WANDR, TerminalBench 4.1, and TerminalBench Science; both routers "can switch models per turn". |
| A router switch passes the whole conversation with no brief | Raw: "A switch differs from a hand-off: the next model inherits the entire conversation without a brief". |
| Cache kept alive while waiting; cache-miss cost $1.61 to $0.18 per task; total cost down 36%, same score (thread) | Raw: "replays the lead's last request while the partner works"; "cut the cost of requests that missed the cache from $1.61 to $0.18"; "total cost per task fell by 36% with no measurable change in score". Measured with Claude Opus 5.5 leading on 40 WANDR tasks. |
| Cache hits 95% to 96% remove 20% of the input still to be processed | Raw (Gao): "Raising KV cache hit rate from 95% to 96% sounds minor, but it removes 20% of the input tokens you still have to prefill." |
| Caveats: one person, three runs per setting; vendor's own test, one run per task, most savings on its own benchmark; cache trick on one of three providers; essay measures nothing | Anand summary: "single-operator study with three runs per setting at most". Raw (Perplexity): "the pairs and hosted routers have one run each"; summary: savings "come almost entirely from WANDR", Perplexity's own benchmark; replays rejected by the GPT-6.1 Sol provider and Gemini 4 Neon "did not keep its cache" (so it worked for one of three lead providers). Gao summary: "Apart from the linked benchmark, it reports no measurements." |
| Author-lens result | Verbatim from [[Post Archive]] `## Author lens`: "KV-cache-aware routing benchmarks for a vLLM/Kubernetes engineering assistant: 93.6% lower shared-prefix median time to first token (TTFT) and 4.1x peak SLO-compliant multi-turn chat goodput." Used once. The glosses ("sending each request to where its context is already cached"; "goodput" left inside the verbatim phrase) define the terms and add no employer detail. The post says it is routing between copies of one model and proves nothing about the articles. |

**Cut rather than compressed:** the cross-fit oracle analysis (78.2% falling to 57.9% on fresh
runs) is strong but needs a second idea; the prefill-dominates-latency figures (43.7 s to the
first token at 128K) are reflected only in "how long the first word takes"; the delegation-push
result (TerminalBench Science 63.5% to 38.1%) and the hand-off-format result were left out for
length; Gao's "whoever decides ... has as much influence" line was cut from LinkedIn to stay under
3,000 characters.

**Compression check:** the X standalone keeps "limited to the same two models", "Vendor's own
test", and "one run per task" beside its numbers. Thread post 3 keeps "at high effort" and
"unproven"; post 6 keeps every LinkedIn caveat; post 7 keeps the vLLM/Kubernetes engineering
assistant condition and says it proves nothing here.

**Comprehension check:** both versions explain the agent loop and the cache before any number,
and every number sits next to what it measures.

## Takeaway and opinion basis

- **Thesis, "the hand-off is part of the product":** the writer's interpretation, marked "the way
  I read it". It rests on Perplexity's switch-versus-hand-off distinction ([[Model Routing]],
  [[Agent Delegation]]), Anand's client-side dropout ([[Reasoning Effort Control]]: "a client that
  strips that history teaches it not to"), and Gao's claim that routing and eviction decisions
  shape inference economics ([[KV Cache]]).
- **Lens passage:** the Author lens result plus [[KV Cache]]'s recorded view of "cache location as
  routing state". The post states the difference in kind (replicas of one model versus different
  models).
- **Takeaway, "check what the client sends back, how often the cache misses, and how long the
  first word takes":** Anand's dropout finding and his "The prefill is the wait, whatever the decode
  speed"; Perplexity's cache-miss cost; Gao's hit-rate arithmetic.
- **Opinion, "routers judged over repeated runs with cache misses and waiting time on the
  bill":** Perplexity tension "Uneven run counts" (pairs and routers ran once, while its own
  oracle analysis shows single runs reward luck); [[Model Routing]] open question on cross-fit
  evaluation; Gao's objective-function warning on [[Serving Benchmarks and Goodput]] (a faster
  per-user decode can make "everyone else waits longer in the queue").
- **Opinion, "providers treating keep my context alive as a default, not a hack":** Perplexity's
  conclusion calls for "provider-supported KV-cache persistence across delegation waits"; tension
  "Cache portability" (one provider of three); Anand: Hermes Agent needs `reasoning_echo: true`,
  and "some providers reject `reasoning_content`". No new fact is introduced.

## Attribution

- Mechanism and practical case: **Anand D N**, "Beyond tokens per second: Qwen4-35B-A3B on a
  GB10" - https://runtimenotes.com/blog/beyond-tokens-per-second-qwen4-35b-a3b-on-a-gb10/
- Evidence and contrasting result (primary article): **Perplexity** (Kunal Goyal, Claire Beamer,
  Jeremy Yang, Denis Yarats), "Collaboration beats routing" -
  https://www.perplexity.ai/hub/blog/collaboration-beats-routing
- Interpretation: **Wenyao Gao**, "The Shrinking Half-Life of an Inference Advantage" -
  https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage

Neither body names an author or publication; the closing links carry attribution. The other
source pages in `pages_used` document the scored editorial alternatives, not public evidence.

## Hashtags

LinkedIn: `#LLMInference #AIAgents #MLOps`

X: none.

## Related pages

- [[Post Archive]]
- [[Model Routing]]
- [[KV Cache]]
- [[Reasoning Effort Control]]
- [[Agent Delegation]]
- [[Serving Benchmarks and Goodput]]
- [[Perplexity - Collaboration Beats Routing]]
- [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]]
- [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]]
