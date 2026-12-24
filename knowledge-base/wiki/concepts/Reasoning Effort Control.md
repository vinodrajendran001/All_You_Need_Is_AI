---
type: concept
created: 2026-08-30
updated: 2026-12-24
tags:
  - concept
  - reasoning
  - post-training
  - inference
source_ids:
  - src-2026-07-20-raschka-reasoning-effort
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-09-30-replit-free-models-harness-design
  - src-2026-09-27-willison-llms-2026-so-far
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-20-cloudflare-inference-bill
  - src-2026-12-07-huggingface-harness-adapters-for-all
  - src-2026-12-08-lance-martin-unhobbling-agent-harnesses
  - src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
  - src-2026-12-04-huggingface-welcome-qwen4
  - src-2026-12-12-anand-dn-qwen4-gb10
  - src-2026-12-11-meta-psival
  - src-2026-12-16-splunk-token-meter
  - src-2026-12-08-dan-shapiro-search-smuggling
  - src-2026-12-15-baselabs-nibbling
  - src-2026-12-18-kavukcuoglu-gemini-helium
status: active
---

# Reasoning Effort Control

## Definition

Reasoning effort control is the set of mechanisms that let a model spend more or less computation on a
single request (and, in an agent, across a run's model calls; see below) — the low/medium/high selectors,
`/think` and `/no_think` flags, and token budgets exposed by current reasoning models. Many selectors
invoke **trained behaviors**; external budgets and architectural iteration counts can also constrain the
computation directly.

## Why it matters

Effort is the dial that connects quality to cost at serving time. It also turns out to be partly
interchangeable with model size, which changes how deployments should be compared: the right question
is cost at matched quality, not benchmark score at default settings.

## Current synthesis

### `<think>` tags are cosmetic

[[Sebastian Raschka - Controlling Reasoning Effort in LLMs]] corrects a common misreading. The tags
confer no reasoning ability; they only **delimit** a trace so it can be displayed, budgeted, or
stripped. Models learn to emit them through a *format reward* added to the RL objective:

```
R_total = R_accuracy + R_format
```

The accuracy term rewards successful answers; the format term rewards the requested structure.
Selecting a no-trace mode changes how the model responds, but an empty reasoning block does not
demonstrate that it performed no internal computation or that answer quality is unchanged.

### Two surveyed routes to learned effort levels

Raschka groups learned effort-level recipes into two routes, distinct from direct runtime budgets:

1. **Effort-conditioned RLVR** — condition the RL run on an effort level and apply an
   effort-dependent length penalty, so the policy learns different length regimes directly.
2. **Post-RLVR SFT** — run RLVR normally, then fine-tune on targets labelled with effort levels.

### Soft switch vs hard switch

Qwen3's **Thinking Mode Fusion** SFT stage trains on `/think` and `/no_think` variants, where the
`/no_think` targets carry an *empty* `<think></think>` block. The **soft switch** is the user-facing
flag, which the model may or may not honour. The **hard switch** (`enable_thinking=False`) prefills
the empty block to close the designated trace phase. This constrains the expected output format,
not the model's ability to compute internally; an empty trace is not an absence of reasoning.

### Per-model recipes

| Model | Mechanism |
| --- | --- |
| **DeepSeek V4** | Three mode specialists, each with its own context window and length penalty, distilled into one checkpoint |
| **Nemotron 3 Ultra** | Medium-effort behaviour bootstrapped from GPT-OSS-120B traces, plus random-budget truncation with `</think>` masked from the loss on ~2.5% of RLVR prompts; produces a learned mode *and* a separate external budget |
| **Kimi K2.5 report: Toggle** | Alternating budgeted and unconstrained RL phases; the budget comes from a percentile of correct-rollout lengths and activates after an accuracy threshold. The evaluation on **K2 Thinking** reports **25-30% fewer generated tokens with little change in benchmark performance**. No selector between Toggle's training phases; K2.5's thinking/instant switch is separate |
| **GLM-5** | Interleaved, preserved, and turn-level thinking installed via SFT |
| **Qwen3** | Mode fusion plus inference-time truncation; partial-reasoning behaviour **emerged** rather than being trained |
| **Inkling** | Continuous effort in 0.2-0.99 conditioned during RL, with `R(e) = R_task - lambda(e) * N_tokens` |

The spread of designs hides a narrow set of ideas: condition on a level, penalize length in proportion
to it, and optionally distil the resulting specialists back together.

### Training scaling and inference scaling are overlapping curves

Raschka's most portable claim: **a smaller model at high effort can match a larger model at low
effort**. Effort is a deployment-time substitute for parameters. This connects
[[Test-Time Scaling]] (spend more at inference) to [[Reasoning Compression]] (need less at
inference) as two views of one budget, and makes the serving decision an economic one rather than a
capability one.

### Shorter learned traces are not a causal token ablation

The Toggle result on K2 Thinking demonstrates a more token-efficient policy after training.
The **25-30% reduction with little change in benchmark performance** does not show that the
same fraction of the original policy's trace could simply be deleted. Weight updates can
reorganize computation. The October 16 lint replaces this page's earlier inference that those
tokens were necessarily nonessential; faithfulness and monitorability need their own evidence.

## Two shipped policies, and a disagreement about the floor

[[adlrocha - Base Models Stopped Being the Bottleneck]] documents two contemporaneous open-weight releases
that made opposite choices about whether reasoning can be switched off.

**Qwen3.8-27B** exposes `reasoning_effort` with three settings — `xhigh`, `medium`, `low` — defaulting to
`xhigh`, and permits its explicit **thinking mode to be disabled**. **GLM-5.3 does not expose that
mode-off option**.

The disagreement is about whether operators can skip the explicit trace phase, not whether a
model can perform zero internal computation. A required trace adds work that cannot be removed
through that mode switch; its cost still depends on the request and serving setup. See
[[Inference Efficiency Frontier]], where effort is one axis alongside latency and throughput.

[[Qwen]] adds a second, less familiar control on the same surface: **`preserve_thinking`, on by default**,
which retains the thinking blocks of every historical message so that RL could teach the model to treat past
reasoning as **working memory**. The three stated motivations are decision consistency, avoiding re-reasoning,
and KV-cache reuse. Effort control and thinking retention are separate knobs that interact — a high effort
setting with retention on compounds context growth turn over turn. No ablation separating the three
motivations is offered.

The next generation changes the vocabulary: [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] lists Qwen4's
`reasoning_effort` as `xhigh`, `high`, `low` or `off`, defaulting to high, so effort settings do not
carry across Qwen generations.

A behavioural test suggests retained thinking can outweigh the effort setting. Running Qwen4-35B-A3B
behind Claude Code on five agent-trace bugs, [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
found it recovered **23%** of hidden fix tests at xhigh, **18%** with thinking off, **11%** at low and
**9%** at high: "The intervals all overlap, so effort bought nothing clear." In the median xhigh run
**37%** of requests had no thinking, against **10%** at low; with earlier thinking stripped from
replayed sessions, only **5 in 108** replies thought at any effort. His reading: "Qwen4 copies whether
to think from its own history"; "The effort dial barely gets a vote." Thinking off was fastest
(**9** minutes median against **21 to 26**). A harness detail matters too: Claude Code sends
`effort: high` on every request and vLLM obeys it over the server setting. Three seeds per bug, and
the bugs are public, so contamination is possible.

## The client can switch reasoning off behind the effort setting

[[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]] tests a reported vLLM issue with Qwen4-35B-A3B and offers a client-side explanation that fits Khare's finding that "The effort dial barely gets a vote." It ran a research agent fifteen times (five setups × three). When the client omitted earlier turns' reasoning from history, **62 to 84%** of later turns returned no reasoning tokens, typically starting between turns three and seven. With reasoning retained at high effort, **1 of 69** turns did. The author's explanation "appears to be in Qwen4's chat template", which inserts empty thinking blocks when past assistant messages arrive without reasoning. This complements [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]: the model copies whether to think from its history, and a client that strips that history teaches it not to. All reports were still correct, but the worst omitted-reasoning run took **49** turns and **1.21M** input tokens against **24 to 28** with reasoning returned. Hermes Agent needs `reasoning_echo: true`, and some providers reject `reasoning_content`. This is one operator, three runs per setup, and an inferred mechanism.

## Effort can be a policy inside the turn

[[Replit - Free the Models - Harness Design at the Frontier]] adds a serving-time controller above
these trained behaviors. The core selects worker tier and effort and can adjust its own effort
mid-turn. Preserving the prompt cache across that change is model-specific; an effort selector is
not a portable promise about cache behavior.

Replit's medium-effort production observations and Max-mode Astra benchmarks are different
experiments. The benchmarks show a quality/cost tradeoff among configurations rather than an
ablation proving that dynamic effort alone caused the gain.

[[Simon Willison - 2026 in LLMs (so far)]] supplies the failure-side anecdote: Opus 5.5 used
128,000 reasoning tokens on a pelican SVG without reaching an answer. More effort can consume the
budget rather than improve the delivered artifact. His Qwen3.8-27B example took 21 minutes locally;
he calls its default "high", while the earlier configuration account above names `xhigh`.
Keep the wording discrepancy and the anecdotal workload scope rather than changing the documented
API setting or treating either example as a broad model ranking.

## Internal iterations are a different effort knob from trace length

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] adds Gated KalmaNet's
serving-time iteration count. Reducing **30 to 10 iterations** reportedly gives **10% faster
decoding** with roughly **1% accuracy loss on AIME 2025**; the source does not specify whether
that loss is relative percent or percentage points.

This broadens the earlier trained-selector framing. A runtime can change internal work without
requesting a shorter natural-language trace. The reported **1.2-1.4x time-to-target-accuracy**
gain on the full benchmark is also distinct from raw tokens per second or the up-to-1.6x
hardest-problem result. Neither the iteration knob nor similar trace lengths guarantee equal
quality across tasks. Compare complete cost and accuracy at each operating point.

## Effort sets how far a coding agent looks, and its value differs by role

[[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]] measures effort
on a production agent and checks whether its output was real. In [[Cloudflare]]'s internal AI code
reviewer, effort changed how far the agent explored, not only how long it reasoned. On Sonnet 5.5 at
medium effort the code quality reviewer made **1.7** model calls per run instead of **6.2** (a baseline
the post does not name), and more than half its runs finished in a single call, opening no other file in
the repository. "We were concerned that this made reviews shallower". At high effort it made **3.4**
calls. In a 50/50 split since 5 October, high effort cost **61%** more per run after one day and posted
**58%** more critical and warning findings: "That's about two cents per review". Code quality is moving
to high effort, and the post's cost figures assume it.

The value of effort differed by role. For the coordinator, medium effort finished full-tier jobs **20%**
sooner on the same model, and Opus 5.5 at high effort cost more than at medium without a meaningful
increase in findings. That is a milder, production instance of the failure side drawn from
[[Simon Willison - 2026 in LLMs (so far)]]: more effort consumed budget without improving the result.
For the code quality reviewer, "Medium effort did lose real findings." In the randomized split, medium
led to roughly a quarter as many acted-on findings as high. The post also says performance lost real
findings at medium: its blinded [[LLM-as-a-Judge]] check found about **64%** fewer important performance
issues per review, about one fewer every 24 full-tier reviews. But that check compares the period before
the changes with now, across the model switch and every other change, so it does not isolate effort.
Security fell by about a quarter, not statistically significant.

On this page's open questions, the answer is local but concrete: in one workload, *medium* was enough
for the coordinator and lost real findings for a finding-generating reviewer. The post gives no exchange
rate between effort and model size. Unlike the in-turn controller in
[[Replit - Free the Models - Harness Design at the Frontier]], effort here is a fixed setting per role,
chosen for code quality by a randomized split.

The limits are the source's own. The figures are self-reported from one company's reviewer, and the
effort split had run one day. "An author changing the flagged lines shows they did something, not that
the finding was right", and "The judges are models too", with 35 to 66 findings per group. Performance
and security are still at medium effort; testing them at high is next.

## A token-saving adapter can be matched by lowering effort

[[Hugging Face - Harness Adapters for All]] supplies the baseline that adapter-efficiency claims
need. Qwen4-35B-A3B adapters trained at `xhigh` cut median output tokens by 35–59% in four
harnesses, and under a 32k budget the Oh My Pi adapter beat base `xhigh` (59% vs 41% on
Terminal-Bench 2.1, 48% vs 5% on SWE-bench Pro; base `low` and `high` were not evaluated there). In
Pi, the `xhigh` adapter "still beats base `xhigh` at 32k tokens", but "an unmodified base model set
to `high` or `low` matches it on Terminal-Bench 2.1 and beats it on SWE-bench Pro." Run at lower
effort, an `xhigh` adapter dropped "−10.6 points on Terminal-Bench 2.1 at `high`, −17.6 points on
SWE-bench Pro at `low`" below the base at the same setting. The authors downgraded these runs to
"experimental previews" and are training adapters directly at `low` and `high`.

The lesson for this page is that a trained reduction in trace length has to be compared with the
effort dial, not only with the same effort setting. Otherwise training can look like it saves tokens
when a configuration change would do the same.

## Effort before instructions, and budgets the model can see

[[Lance Martin - Unhobbling Agent Harnesses]] makes effort the recommended dial for depth: "If work
looks shallow, try higher effort before adding instructions", and avoid boosters ("IMPORTANT, MUST,
CRITICAL") and scripted reasoning. With Opus 5.5, asking Claude to write out its reasoning "may even
cause a request to be declined". On Anthropic's toy support-desk benchmark, "be extra careful" raised
cost about 11% through an extra lookup.

The post also measures a visible budget. With a 6,000-token countdown for 12 tickets, "Nothing
enforced the limit", yet Claude wrapped up and wrote hand-off notes nobody used. It resolved 37 of 90
late-shift tickets (41%), against 90 of 90 with a 40,000-token countdown. A displayed budget therefore
acts as an effort signal even when it is not enforced. The advice is to show real limits sized to the
work and keep hard limits as backstops. Thinking is always on with Opus 5.5, so budgets sized for
earlier models may be too small.

## A weekly compute budget that the model learns to pace

[[Meta Superintelligence Labs - PSIVal - Measuring Personal Superintelligence Over Long Horizons]] turns the visible-budget idea above into a hard, recurring limit. Under "subscription compute tiers ($5, $10, or $25/week)", an agent that exhausts its budget goes offline until the reset while the simulated world keeps moving. In a month of managing a London home's heating:

- **Muse Spark 1.3** "quickly runs out of compute, and never adapts".
- **Muse Wonder** "also overspends once, then adapts autonomously to widen its band and check less often".

Meta frames this as models that "spontaneously learn to manage their own compute".

Effort settings also appear in the main results. Muse Spark 1.3 scores 16.8% at max effort ($13 per rollout) against 9.7% at xhigh ($9.60). Its Pass^5 is the reverse: 2.7% at max against 5.4% at xhigh.

The pacing evidence is one illustrated scenario and two models, with no pass-rate effect reported, and is first-party.

## Effort share as a spend lever, measured on one laptop

[[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]] reports a practitioner-scale version of the effort trade. "**Cutting xhigh reasoning from 70% to 22% of spend** helped lift output per dollar 73% in three months."

The dashboard tracks a "Reasoning ratio" (reasoning share of output, where "Lower or stable" is better) and lets users set goals on it. An opt-in Work page suggests "cheaper models or lower reasoning effort that would likely have done the same job".

The evidence is weak on exactly the question this page cares about:

- **The metric counts tokens, not results.** Output per dollar is output tokens per dollar, not a quality measure.
- **The cut is only one cause.** "helped lift" leaves room for other causes over three months.
- **The suggestions are unvalidated.** Right-sizing suggestions rest on labels from a local Gemma 4 E4B model ("Labels are estimates"), with no re-run of tasks at lower effort.

Cloudflare's randomized split above found that medium effort "did lose real findings" for one reviewer role. Nothing here measures such losses. The numbers come from "one engineer's laptop, estimated at public list prices".

## More effort, more searches, more polluted research

[[Dan Shapiro - Search Smuggling]] gives a case where raising effort made a research agent worse. On one percentile question across 11 models, the share of runs that smuggled a guessed price into a search rose from **32%** (88 of 275) at Low to **42%** at Medium, **65%** at High and **79%** (197 of 250) at XHigh. Searches per run rose from **3.4** to **26.1**, while the share of individual searches that smuggled stayed between **13%** and **15%**. In the author's words, "higher thinking searches more, so more runs get polluted by smuggling." Effort changed how much the agent did, not how carefully it framed each query, matching the Cloudflare finding above that effort sets how far an agent explores. The author also reports that "on average, the biggest models were worse than the smallest." Thinking levels are vendor-specific, and XHigh was not available for every model.

## Trained effort levels: low effort after RL beats xhigh before it

[[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]] trained across reasoning efforts with per-environment linear length penalties. For software engineering, each attempt got a random effort between low and xhigh. For STEM, budgets started at the 75th percentile of Inkling's rewarded rollout lengths, and only correct answers over budget were penalised. Averaged over 18 candidate environments, going from medium to xhigh cost Inkling 2 Small 24K more tokens per attempt for +0.02 score. After training, on held-out tasks from the training distribution, Nibbling at low effort scored 69.3 with 8.0K tokens against Inkling at xhigh's 61.3 with 43.4K. On four STEM environments, training only at low and high effort for 250 updates also improved the untrained minimal, medium and xhigh levels (+0.21, +0.13, +0.17). The authors tried one penalty per effort level and found it "led to excessively early stopping on hard tasks", so they accepted per-environment penalties despite calling them theoretically sub-optimal. The in-distribution result does not fully transfer: on 15 unseen benchmarks the authors report that "efficiency generalized quite well" but "the accuracy gains were largely erased". All results are first-party, from a company that sells the platforms used, and the held-out sets are small.

## Helium comparisons at different operating points

[[Koray Kavukcuoglu - Introducing Gemini Helium]]

Helium's default-versus-Hydrogen's-best comparison holds the reported intelligence score fixed and
counts output tokens. The medium-effort cost saving and xhigh speedup answer different questions and
cannot be combined into a single operating point.

## Open questions

- How does token-efficient training redistribute computation, and which trace interventions
  actually preserve quality or monitoring signals at fixed weights?
- Qwen3's partial-reasoning behaviour under truncation emerged rather than being trained. Why it works,
  and whether it degrades in ways benchmarks miss, is unexplained.
- Effort levels are calibrated against benchmark distributions. Does "medium effort" mean anything
  stable on out-of-distribution work?
  [[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]] gives one
  production data point, in the role question below: medium effort was enough for the coordinator but not
  for the code quality reviewer.
- Closed-model behaviour here is inferred. Raschka is explicit that GPT-5.6's internals are unknown and
  that his proposed diagram is "a possible implementation, not a confirmed description."
- If effort substitutes for parameters, what is the exchange rate, and does it hold across task types?
- What predicts a role's sensitivity to effort? At Cloudflare, high effort added cost without a
  meaningful increase in findings for the coordinator, while medium effort left code quality with
  roughly a quarter as many acted-on findings as high. Is the difference how much a role must explore,
  in calls and files opened, rather than how much it must reason? The two roles also ran different
  models, Opus 5.5 and Sonnet 5.5, so role and model are not separated.

## Related pages

- [[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]]
- [[Cloudflare]]
- [[LLM-as-a-Judge]]
- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Simon Willison - 2026 in LLMs (so far)]]
- [[Model Routing]]
- [[Coding Agent Harness]]
- [[Reasoning Compression]]
- [[Test-Time Scaling]]
- [[LLM Reasoning]]
- [[Staged Reinforcement Learning Curriculum]]
- [[Reward Design for RL]]
- [[Knowledge Distillation]]
- [[LLM Training Pipeline]]
- [[Sebastian Raschka - Controlling Reasoning Effort in LLMs]]
- [[Qwen]]
- [[Z.ai]]
- [[Inference Efficiency Frontier]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Hugging Face - Harness Adapters for All]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]]
- [[Meta Superintelligence Labs - PSIVal - Measuring Personal Superintelligence Over Long Horizons]]
- [[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]]
- [[Dan Shapiro - Search Smuggling]]
- [[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]]
