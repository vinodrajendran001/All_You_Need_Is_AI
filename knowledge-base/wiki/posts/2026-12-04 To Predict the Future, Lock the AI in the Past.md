---
type: social-post
created: 2026-12-04
updated: 2026-12-04
tags:
  - post
  - reinforcement-learning
  - forecasting
  - environments
platforms:
  - linkedin
  - x
pages_used:
  - "[[RL Environment Design]]"
  - "[[Epochal - Training Agents to Predict the Future with Time Portal]]"
  - "[[Reward Design for RL]]"
  - "[[Benchmark Optimization]]"
  - "[[Search-Augmented Language Models]]"
  - "[[Arjun Kumar - The Bitter Lesson for Agent Memory]]"
  - "[[Vivien Cheng et al - Plato's Key]]"
  - "[[Nikhil - Playing with Inkling-2-Mini]]"
  - "[[Philipp Schmid - Why I'm Bullish on MCP for 2027]]"
topics:
  - forecasting agents
  - time-gated environments
  - reward leakage
  - shortcut learning
covers_from: 2026-11-27
covers_through: 2026-12-04
status: ready
---

# To Predict the Future, Lock the AI in the Past

## LinkedIn post

To teach an AI to predict the future, you first have to lock it inside the past.

It sounds like a riddle, but it's the core idea of an article I read this week on training AI agents to forecast real events, such as interest-rate decisions or elections.

The problem is feedback. A forecast about the future can't be scored until the event happens, which "can often be months or years later". Too slow to learn from. Events that already happened can be scored at once, but an agent with web search would just look up the answer.

How I understand the fix: give the agent a copy of the web that stops at a chosen date. Search returns only pages that existed by then, and each page opens as it looked at that moment. Then ask about an event that resolved later. The grader knows the answer; the agent can't see it.

The example that made it click: with its web frozen at April 24, 2026, the agent was asked whether any man other than Alcaraz and Sinner would win a tennis Grand Slam in 2026. Before training, it read season previews, sided with the betting favourites, and said 7% yes. After training, it searched the latest news, found that Alcaraz had pulled out of the French Open with a wrist injury, and said 72%. It resolved yes.

On 600 later test events, a 9-billion-parameter model's forecasting skill rose from 12.4 to 24.0, on a scale where 0 is no better than spreading the odds evenly and 100 is perfect.

The most interesting part is the control. The same recipe with the live web drove the training reward from 0.85 to 0.97, close to the maximum of 1. A star pupil, on paper. But it had learned to search for the answer, not to forecast, and on the frozen-web test it "performs poorly". The frozen-web run's reward barely moved: 0.72 to 0.77.

The limits: these are the tool maker's own results, one run each, no error bars, one worked example. The article doesn't say how page dates are checked, and freezing search can't hide what the model already absorbed in pretraining.

My takeaway: when an AI's practice score races toward perfect, check what it can see before you celebrate. Here, a near-perfect reward was the sign of a leak, not of learning.

My opinion: the frozen web itself needs an audit. One mis-dated page reopens the shortcut, and the news that changed the tennis forecast may have appeared on the cutoff day itself. I'd like to see the date checks published, several runs with error bars, and independent replication.

How would you check an AI forecaster for leaks?

Source: https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal

#AIAgents #ReinforcementLearning #Forecasting

## X post

Counts include spaces and punctuation; each URL counts as 23 characters under X's link
weighting. Number labels, counts, and code fences are outside the copy-ready text.

**A) Standalone** (278 chars):

```text
To teach an AI to forecast, a team trained it on past events behind a web frozen before each outcome. With the live web, training score hit 0.97 of 1, but it had just learned to look answers up. My takeaway: a near-perfect practice score can mean a leak. https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal
```

**B) Thread:**

1. (194 chars)

```text
To teach an AI to predict the future, you first have to lock it inside the past. I read how one team did it, and the most useful lesson was about a training score that looked too good. A thread:
```

2. (220 chars)

```text
The problem: a forecast can't be scored until the event happens, which "can often be months or years later". Events that already happened can be scored at once, but an agent with web search would just look up the answer.
```

3. (188 chars)

```text
The fix: route the agent's search through a copy of the web frozen at a date before the event resolved. Later pages don't exist for it. The grader knows the answer; the agent can't see it.
```

4. (276 chars)

```text
Example (web frozen at Apr 24, 2026): will any man other than Alcaraz and Sinner win a 2026 Grand Slam? Before training, it read season previews and said 7% yes. After, it searched the latest news, found Alcaraz had quit the French Open injured, and said 72%. It resolved yes.
```

5. (273 chars)

```text
On 600 later events, a 9B model's forecasting skill rose from 12.4 to 24.0 (0 = no better than spreading odds evenly, 100 = perfect). Same recipe on the live web: training reward 0.85 to 0.97, yet it "performs poorly" on the frozen test. It learned lookup, not forecasting.
```

6. (195 chars)

```text
Limits: the tool maker's own results, one run each, no error bars, one worked example. It doesn't say how page dates are checked, and freezing search can't hide what the model saw in pretraining.
```

7. (245 chars)

```text
My takeaway: when a practice score races toward perfect, check what the model can see. My opinion: audit the frozen web itself; one mis-dated page reopens the shortcut. Publish the date checks and replicate independently. https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal
```

**Ship:** Thread. Post 1 carries the same riddle hook as LinkedIn, posts 2-3 set up the
feedback problem and the frozen web before any number appears, post 4 gives the tennis
example, post 5 pairs the skill gain with the live-web control, post 6 keeps the vendor,
single-run, date-check, and pretraining limits, and post 7 ends with the takeaway, the
opinion, and the link. The standalone keeps the situation, the 0.97-of-1 control, and the
takeaway, but drops the tennis example, the skill numbers, and the limits; its "can mean a
leak" wording does not claim more than one run shows.

## Hook variants

1. **Riddle:** To teach an AI to predict the future, you first have to lock it inside the past.
2. **Too-good score:** An AI's training score climbed to 0.97 out of 1. That was the warning sign.
3. **Everyday question:** How do you grade a prediction that won't come true for months?

**Recommended:** The riddle for LinkedIn and X post 1. Any reader can follow it, it creates a
curiosity gap that the second and fourth paragraphs close (training on resolved events behind
a web frozen before they resolved), and it overstates nothing. The too-good score is the
sharper surprise but needs the control explained before it is true, so it sits in the
"most interesting part" paragraph and the standalone, where the condition travels with the
number. The everyday question is the problem paragraph's opening idea.

## Why this topic

**Window:** 2026-11-27 through 2026-12-04, inclusive, anchored to the newest active ready
post's `covers_through`. The November 27 ingest and lint entries precede that post in the log
and were scored in the previous run. Three entries follow it: the December 4 "Open Small
Models, Raw-Log Memory, and Forecasts Behind a Time Gate" ingest (13 sources), the December 4
"Quotes, Scopes, and a Recount After the December 4 Ingest" lint pass, and the December 4
voice-change post entry; neither of the last two added a source. The Git cross-check found no
commits since 2026-11-27, so the log is the change signal; every source summary created
2026-12-04 belongs to the logged ingest, and no unlogged source summary appeared.

No source in the window is a ByteByteGo item. The Time Portal raw capture and summary contain
no ByteByteGo reference. Of the shortlisted alternatives, only the Inkling-2-Mini summary
cross-links ByteByteGo pages; it was not selected and none of those sentences is used. All 13
sources were eligible.

Scores are editorial judgments, 1-5. Clarity and completeness must each be at least 4;
a high total cannot override either gate.

| Angle and source | Clarity | Completeness | Surprise | Concreteness | Reach | Freshness | Total | Decision |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| To train a forecaster on resolved events, freeze its web before each outcome; with the live web, training reward rose to 0.97 while the agent only learned to look answers up - [[Epochal - Training Agents to Predict the Future with Time Portal]] | 5 | 5 | 5 | 5 | 5 | 5 | 30 | Selected |
| Keeping an agent's raw conversation log and searching it, instead of writing memories, scores at or near the top on five memory benchmarks at roughly a tenth of the cost of in-context baselines, trailing one rival on LongMemEval V2 (79.8% against 81.2%) - [[Arjun Kumar - The Bitter Lesson for Agent Memory]] | 4 | 4 | 4 | 4 | 4 | 3 | 23 | Eligible; not selected because agent memory was the September 18 spine and the results are the authors' own runs with cost ratios stated two ways (9.6x, 7.5x, 8.5x from the dollars). Archived as a candidate. |
| A rotation plus one global scale moves facts from one model's hidden state into another's, reaching a median 41% transfer accuracy against 55% for a self-swap - [[Vivien Cheng et al - Plato's Key]] | 2 | 4 | 5 | 4 | 3 | 5 | 23 | Rejected by the clarity gate: hidden states, rotations, and self-swap baselines all need explaining before the result means anything. Archived as a candidate. |
| A LoRA fine-tune costing about $0.80 made a small model's drafts pass a slop checker on 58 of 71 unseen tweets, against 62 for the original - [[Nikhil - Playing with Inkling-2-Mini]] | 4 | 3 | 3 | 4 | 4 | 5 | 23 | Rejected by the completeness gate: one hobbyist run, the checker is probably the training filter, and the trained model scored below the original. |
| Code Mode and typed stubs answer MCP's token-bloat complaint, against one measured task at 1,421 tokens through a CLI and 59,417 through MCP - [[Philipp Schmid - Why I'm Bullish on MCP for 2027]] | 3 | 3 | 3 | 4 | 3 | 3 | 19 | Rejected by both gates: an opinion essay with no token count for the proposed fix; the OpenRouter figure is already an archived candidate. |

The selected spine is [[RL Environment Design]], whose "A time-gated tool closes a shortcut
that lives in the action space" section and corpus-boundary open question carry the post's
argument. It is not in cooldown and no earlier post used it as a spine. [[Reward Design for RL]],
[[Benchmark Optimization]], and [[Search-Augmented Language Models]] were used only for their
Time Portal sentences; every public sentence was checked against the raw capture directly.

**Anti-repeat:** No earlier post covered forecasting, time-gated tools, or a training reward that
rises because of a leak. The August 29 post used [[Reward Design for RL]] for the KL coefficient,
not for leakage through tools; the November 27 post concerned checks that pass without proving
equivalence, a different failure. [[Reward Design for RL]] is supporting, not the spine.

## Reader check

**Passed:** reread the LinkedIn body, standalone, and connected thread without relying on these
notes. Each preserves the situation, claim, example, mechanism, limit, and action.

| Cold-reader question | LinkedIn and thread | Standalone |
|---|---|---|
| What is the situation? | Training AI agents to forecast real events, and the slow feedback from future events. | Training an AI forecaster on past events. |
| What is the single claim? | Past events can train a forecaster only if its web stops before each outcome; otherwise a rising reward measures lookup. | A near-perfect practice score can mean a leak. |
| What example supports it? | The tennis question: 7% before training from season previews, 72% after finding the injury withdrawal; resolved yes. | The live-web control reaching 0.97 of 1. |
| Why did it happen? | With the live web, the answer is one search away, so the reward pays for finding it; the frozen web removes that path. | "it had just learned to look answers up". |
| What is the limit? | Tool maker's own results, one run each, no error bars, one example, unexplained date checks, pretraining memory. | Not stated beyond "can mean". |
| What should change? | Check what a model can see when its score races toward perfect; audit the gate, publish date checks, replicate. | The takeaway line. |

**Hook paid off:** "lock it inside the past" is explained by the frozen-web paragraph and the
tennis example. **Voice:** first person appears only as reading ("an article I read"),
understanding ("How I understand the fix", "made it click"), takeaway, and opinion; no
experience or result is invented. **No names:** no author, company, or publication is named in
either body; the product name "Time Portal" and the model name Qwen3.5-9B are omitted because the
reader does not need them ("a 9-billion-parameter model", "the tool maker"). Alcaraz and Sinner
are named because the example is unintelligible without them. "RL", "Brier score",
"calibration", "environment", and "uniform prediction" are not used; the skill scale is
explained as "0 is no better than spreading the odds evenly and 100 is perfect", and the reward
as "training reward ... the maximum of 1".

## Fact check

**Passed:** checked every public factual sentence against the raw capture, the summary
[[Epochal - Training Agents to Predict the Future with Time Portal]], and the Time Portal
sections of [[RL Environment Design]], [[Reward Design for RL]], and [[Benchmark Optimization]].
LinkedIn has 449 words before the source line (454 with source and hashtags).
The X standalone is 278 characters; the seven thread posts are 194, 220, 188, 276, 273, 195, 245 characters under the
declared link weighting. The public copy is ASCII. The link in both bodies is the summary's
`source_url`, without the capture's `utm_source` parameter.

| Public claim group | Direct support and boundary |
|---|---|
| Training AI agents to forecast real events, such as interest-rate decisions or elections | Raw intro: forecasts "such as whether the Fed will cut interest rates or who will win an election"; the post is about forecasting environments for agents. |
| A future forecast can't be scored until the event happens, "often months or years later"; past events can be scored, but a searching agent would look up the answer | Raw: "cannot be scored until they resolve, which can often be months or years later"; "if the agent searches today's web, it can simply look up the answer". Quotation verbatim. |
| A copy of the web that stops at a chosen date; search returns only pages that existed by then; each page opens as it looked then; the event resolves later | Raw: "a view of the internet as it existed at a chosen timestamp ... web search returns only pages that existed by that cutoff, and a page fetch returns the archived version from that moment"; pseudocode `as_of` is "a moment before the event resolved". "Copy of the web" and "frozen" are the post's plain-language rendering of the gated view. |
| Tennis example: web frozen at April 24, 2026; previews and betting favourites, 7% yes; latest news, Alcaraz out of the French Open with a wrist injury, 72%; resolved yes | Raw: "Forecast as of Apr 24, 2026, 18:22 UTC - resolved yes"; "Searches for season previews", "Goes with the betting favorites", Yes 7%; "Searches for the latest news", query `April 2026 tennis updates French Open 2026`, "pulled out of both the Rome Masters and French Open while recovering from a wrist injury", Yes 72%. Thread post 4 shortens "pulled out" to "quit ... injured". |
| 600 later test events; a 9-billion-parameter model's skill 12.4 to 24.0; 0 = no better than a uniform prediction, 100 = perfect | Raw: "600 test environments from events resolved between May and August 2026"; "skill on the 600 unseen test events rose from 12.4 to 24.0"; chart caption "0 = no better than a uniform prediction; 100 = perfect". Model is Qwen3.5-9B. "Spreading the odds evenly" glosses uniform, which raw defines as one that "spreads probability evenly across the options". |
| Same recipe with the live web: training reward 0.85 to 0.97, close to the maximum of 1; learned to search for the answer; "performs poorly" on the frozen-web test | Raw: chart label "Train reward goes from 0.85 to 0.97"; "With live search, the training reward quickly climbs toward 1, the maximum reward. Instead of learning to forecast, the agent has learned to search for the answer directly"; "on the test set with Time Portal, it performs poorly". Summary: "the same model with the same recipe". |
| Frozen-web run's reward barely moved, 0.72 to 0.77 | Raw chart label "Train reward goes from 0.72 to 0.77". |
| Limits: the tool maker's own results, one run each, no error bars, one worked example; date checks not described; search gating can't hide pretraining knowledge | Summary Tensions: "Epochal sells Time Portal", "one run per condition, no seeds or intervals"; "One worked example"; "does not say how page dates are established"; "Gating search does not hide outcomes the base model saw in pretraining". |
| The news that changed the tennis forecast may have appeared on the cutoff day itself | Summary Tensions: the report says the update was shared "on Friday"; Apr 24, 2026 was a Friday, "so this evidence may have been published on the cutoff day"; "the capture shows no publication date". Kept as "may". |

**Claims cut rather than compressed:**

- "Scores higher than Qwen3.5-27B, a model three times its size (20.7)": the 27B model is an
  untrained baseline, so the comparison needs a paragraph of qualification.
- "About 10,000" training environments: the chart axis runs past 12k, and the post needs no
  training-set size.
- "Nearly double": arithmetically fair (12.4 to 24.0) but the two runs' unexplained step-zero gap
  (vault chart reading near 16 against 12.4) makes the doubling framing riskier than the plain
  numbers.
- The `1 - Brier Score` reward and the calibration argument: correct but technical, and the
  calibration claim is argued, not measured.
- Kalshi and Polymarket, the temporal split dates, the Fed example, and the scaling claim of
  "hundreds of thousands" of events.

**Compression check:** The standalone keeps "with the live web" beside 0.97 and "of 1" so the
number has its condition and scale, and says "can mean a leak" rather than "means". The thread
keeps the vendor, single-run, date-check, and pretraining limits in post 6 and the test-scale
definition beside 12.4 to 24.0 in post 5.

**Comprehension check:** Each version states the problem before the frozen web, and the frozen
web before any number. The LinkedIn and thread sequence is problem, fix, example, numbers,
control, limits, takeaway, opinion. No number needs these notes to make sense.

## Takeaway and opinion basis

- **Takeaway ("when an AI's practice score races toward perfect, check what it can see"):**
  [[RL Environment Design]], "A training reward that climbs toward the maximum is therefore a sign
  of a leak here, not of learning", and its point that the leak came through a tool, not the
  grader. [[Reward Design for RL]] makes the same reading: "The reward was working as designed;
  the information was wrong." The post's "Here" keeps it scoped to this experiment.
- **Opinion, "the frozen web itself needs an audit; one mis-dated page reopens the shortcut":**
  [[RL Environment Design]] open question, "who audits the corpus boundary? One mis-dated page
  reopens the lookup shortcut", and the summary's "Gate fidelity is assumed, not audited" tension,
  including the cutoff-day tennis report.
- **Opinion, "the date checks published, several runs with error bars, and independent
  replication":** the summary's "Vendor demonstration" tension (one run per condition, no seeds or
  intervals) and [[Benchmark Optimization]]'s reading that the numbers fall short of its
  reportability rules, with an unexplained step-zero gap of a size relevant to the headline gain.
  No new fact is introduced in the opinion.

## Attribution

Public example and all empirical claims: **Epochal** (company blog, published December 1,
2026), "Training agents to predict the future with Time Portal" - https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal

Direct source: [[Epochal - Training Agents to Predict the Future with Time Portal]].
Primary capture: [[knowledge-base/raw/sources/Training agents to predict the future with Time Portal]].
Wiki synthesis: [[RL Environment Design]].

Per the 2026-12-04 voice preference, neither body names the author or publication; the closing
source link carries attribution. The other source pages in `pages_used` document the scored
editorial alternatives. They are not additional public examples or evidence.

## Hashtags

LinkedIn: `#AIAgents #ReinforcementLearning #Forecasting`

X: none.

## Related pages

- [[Post Archive]]
- [[RL Environment Design]]
- [[Epochal - Training Agents to Predict the Future with Time Portal]]
- [[Reward Design for RL]]
- [[Benchmark Optimization]]
- [[Search-Augmented Language Models]]
- [[Arjun Kumar - The Bitter Lesson for Agent Memory]]
- [[Vivien Cheng et al - Plato's Key]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Philipp Schmid - Why I'm Bullish on MCP for 2027]]
