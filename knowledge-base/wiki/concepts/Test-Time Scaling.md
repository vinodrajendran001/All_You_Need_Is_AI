---
type: concept
created: 2026-07-03
updated: 2026-12-31
tags:
  - concept
  - reasoning
  - test-time-scaling
  - inference
  - search
source_ids:
  - src-2026-07-02-arora-llm-reasoning-advances
  - src-2026-08-12-yoko-li-loop-convergence
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-07-20-raschka-reasoning-effort
  - src-2026-10-12-bytebytego-energy-based-reasoning
  - src-2026-10-19-alphasignal-next-concept-modeling
  - src-2026-10-19-naam-million-agents-superintelligence
  - src-2026-10-15-cohere-agent-teams
  - src-2026-11-04-general-reasoning-train-swarm
  - src-2026-11-09-tillman-two-kinds-test-time-scaling
  - src-2026-11-08-alex-wang-reasoning-pathfinding
  - src-2026-11-06-doubleai-llms-redesign-themselves
  - src-2026-11-18-bytebytego-thinking-more-dumb
  - src-2026-11-24-zanichelli-swarms-raise-the-roof
  - src-2026-01-18-avi-chawla-llmops-decoding
  - src-2026-12-16-epoch-inference-scaling-research-math
  - src-2026-12-16-xinming-tu-compressing-the-world
  - src-2026-12-17-hugging-face-smolswarm
  - src-2026-12-31-lukas-schwab-pass-at-k-frontier
status: active
---

# Test-Time Scaling

## Definition

Test-time scaling (inference-time reasoning) is spending **more compute at inference** — longer traces, more samples, explicit search, verification, or tool calls — to get better answers from a *fixed* model, without any weight update. It treats inference compute as a first-class scaling axis alongside parameters and data.

## Why it matters

It is one of the two levers for improving reasoning (the other being post-training). Under the [[LLM Reasoning|frozen-θ view]], a model already stores latent reasoning structure; test-time scaling is how you *surface* it. It is the deliberate opposite of [[Reasoning Compression]] — spend more to reason better, rather than spend less without losing accuracy — and it sits above the serving mechanics of [[LLM Inference]].

## Current synthesis

[[Akhil Arora et al - Current Advances in LLM Reasoning]] frames the whole area around one split.

### Verifier-free vs verifier-based

- **Verifier-free** methods explore the model's internal space and select by self-agreement: self-consistency / majority voting, Tree-of-Thoughts, [[Monte Carlo Tree Search|MCTS]], beam search, multi-sample decoding, Fleet of Agents. "Surface a latent path."
- **Verifier-based** methods anchor to an external signal: process reward models (PRM, judge the *process*), generative reward models (GenRM), code execution, retrieval, formal checkers, human/AI feedback. "Anchor to ground truth." The core move is that **verifiers separate generation from evaluation** — see [[LLM-as-a-Judge]] and [[Reward Design for RL]].

Beam search, listed above as a verifier-free method, has its basic failure modes set out in
[[Avi Chawla - Building Blocks of LLMs - Decoding Strategies]]: it keeps the top **B** sequences by
total probability out of **B²** extensions, it "can be worse than greedy search for repetition", and
"beyond a certain beam size, the output quality significantly decreases for storytelling tasks". It
also prefers shorter outputs, because each extra token multiplies in another probability, so a length
penalty is needed. Search by model likelihood "often yields better results in tasks where the
model's probability correlates with quality" (translation, summarization, code), which is the condition a verifier-free
method cannot check for itself. The tutorial cites no measurement for these claims in the captured
text.

### Search & sieve

- Without a pruning/verification function, purely sequential generation suffers **exponentially compounding errors** from autoregressive drift. That is the mathematical reason inference pipelines separate into verifier-free (VF) and verifier-based (VB) regimes, and why adding a "sieve" (a verifier or value function) is what makes deeper search pay off.

### From prompting to structured reasoning to control

- The progression: plain prompting → CoT ("let's think step by step," emulated deduction) → **structured reasoning** that models the process as a *tree* with branching/pruning (BFS/DFS, Monte-Carlo, genetic algorithms). Structured scaffolds are powerful but require careful prompting, segmented steps, a good value function, and brittle parsers.
- **Reasoning as a scaling axis** exposes many knobs: how many thoughts to discover, how many heuristic values to sample, backtracking, and exploration-vs-exploitation. But **"just thinking more is not enough"** — more tokens can cause *overthinking*, so scaling needs **control**. The frontier "is no longer a better prompt; it's a controller that decides whether to answer, think longer, branch, retrieve, verify, or call tools." This is where [[Reasoning Compression|budget forcing]] and adaptive halting meet test-time scaling: the goal is *right-sized* compute, not maximal compute.

### Tool-mediated reasoning

- Increasingly, reasoning *is* interaction with external systems — code executors, APIs, databases, compilers, theorem provers, simulators. This connects test-time scaling to [[Tool Use and Function Calling]], [[Retrieval-Augmented Generation]] (retrieval as a test-time tool, sometimes invoked even when unnecessary), and [[Agentic Reinforcement Learning]] (agentic reasoning with verifier-based control, e.g. reflective MCTS).

### Relationship to training

- Test-time scaling and training are complementary: RL "enters the picture only when you want to use the verifier's feedback to permanently train the base model" so it reasons better *before* test-time scaling is applied. The same verifier can score candidates at inference (VB sampling) or supply the reward signal during RL — and test-time RL (TTRL) blurs the line further.

### Stop when marginal value disappears

[[Yoko Li - Knowing When to Stop - The Art of Making a Loop Converge]] adds the systems-level stopping problem. Returns can plateau or turn negative while token cost continues rising with the transcript. A controller therefore needs more than a fixed sample budget: it should observe progress, detect unreachable targets, meter evaluator cost, and stop when expected improvement no longer justifies another iteration.

### Overthinking takes two forms with different costs

[[ByteByteGo - Why Thinking More Can Make an LLM Dumb]], a secondary explainer with no measurements of its own, separates two failure modes
behind the claim that just thinking more is not enough. In the first, the model keeps going after it
is right. In an unnamed "study of reasoning models", one model asked "2 + 3" reached five in its first
solution and continued until its response contained **thirteen** solutions. The article's explanation
is the reward: an outcome-only correctness checker gives a short and a long correct response the same
score, so "The score offers little guidance about which response made better use of the user’s time."
In the second, an extra step changes a right answer. In an illustrative timetable question the model
finds 9:00, then answers 9:10 because a delay detail "sounds too deliberate to ignore". The first form
costs latency; the second costs correctness. The article's measurement advice applies to this page:
correlating length with errors across questions is confounded by difficulty, so the better test gives
"the same model the same questions with different amounts of reasoning". The "2 + 3" study is absent
from the article's two-item reference list, the timetable case is constructed, and the reward
explanation is argued rather than tested.

## A third rung between thinking and not thinking

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] ships every Granite 4.2 model with a
thinking / non-thinking switch **plus a low-effort mode that spends a short reasoning budget on easy
questions**.

The three-way split is a small but meaningful change to how test-time compute gets allocated. A
binary switch forces a routing decision with only bad options for the middle of the difficulty
distribution: questions that benefit from some deliberation but do not justify a full reasoning trace
either get overspent or get nothing. A short-budget mode makes the allocation continuous enough to
match the actual shape of incoming traffic.

It also relocates the decision. With a binary switch, a router upstream of the model picks the mode
(see [[Model Routing]]); with a budget parameter, the amount of test-time compute becomes a dial the
caller sets per request. Granite does not report how the low-effort budget is enforced or what it
costs in accuracy, so whether this beats routing between two modes is untested.

## Effort and parameters are substitutes

[[Sebastian Raschka - Controlling Reasoning Effort in LLMs]] makes the connection this page needs to
the economics of serving: training scaling and inference scaling are **two knobs whose curves
overlap**, so **a smaller model at high effort can match a larger model at low effort**.

The practical consequence is that comparing models at their default settings compares two arbitrary
points on two curves. The meaningful comparison is **cost at matched quality**, with effort level
treated as a deployment variable rather than a model property.

The source's **learned effort modes** are shaped by effort-conditioned RLVR with length penalties
or a supervised stage on effort-labelled targets. They are distinct from external stopping
budgets and architectural iteration controls. Qwen3's soft `/think` flag selects a trained
behavior; its hard switch (`enable_thinking=False`) prefills an empty `<think></think>` block
to close the explicit trace phase, not eliminate internal computation. See
[[Reasoning Effort Control]].

## Extra search need not be extra text

[[ByteByteGo - How to Build Models Without Language]] adds inference-time optimization over
continuous candidate or latent states against a fixed learned energy function. Iterations,
restarts, decoding, and independent constraint checks consume a budget even when no reasoning
trace is generated. This extends the search/verification distinction beyond token sampling.

More search does not guarantee the global minimum, a valid discrete output, or termination
within budget. A checker can reject a candidate but only certifies the constraints it encodes;
the system still needs a failure/escalation path. The source's Kona Sudoku figures are a
vendor demonstration, not a measured general scaling curve, and its illustrative energy
walkthrough is not a disclosure of Kona's algorithm.

## Cheaper samples buy more candidates per budget

[[Alpha Signal - How Next-Concept Modeling Rethinks AI Text Generation]] adds a verifier-free
selection case in which the lever is sample cost rather than a better selector. **Minimum Bayes
risk (MBR) decoding** generates several candidates and keeps the one with the highest average
similarity to the others. It is a consensus rule in the same family as self-consistency.

Because Next-Concept Modeling samples quickly, it fits more candidates into the same time budget.
On summarization this is reported as "an approximately **7%** higher ROUGE-L" than the strongest
baseline. The capture does not say whether that is relative or absolute. The article notes that
the selection method itself works with other architectures; what faster generation changes is
"how many candidates an application can afford to examine."

The result therefore mixes model quality with a budget allocation. Reporting a fixed-time
comparison without also reporting a fixed-sample-count comparison would credit the generator
with gains owed to the number of samples. ROUGE-L measures overlap with reference summaries, not
factual support, so consensus selection under this metric is not verification. The figures are
secondhand research results at small model scale.

## The width axis has a measured shape, and speed and score scale differently

Everything above treats test-time compute as something spent *within* one model — longer traces, more samples,
deeper search, a verifier. [[Ramez Naam - Can a Million AI Agents Create Superintelligence]] collects what
happens on the other axis: spending the budget on **more agents working in parallel**. It is a synthesis of
other people's results rather than an experiment, and the author's own position is
**"We're all operating on far too little real world data."** Treat the curves below as a well-sourced argument
about where measurement currently stands.

The finding that matters for this page is that **adding agents moves two different curves, and they do not
move together**. Speed — how fast a solvable task finishes — scales reasonably. Score on harder problems
saturates early.

| Reported result | Agents | Effect | Cost basis |
| --- | --- | --- | --- |
| Terminal-Bench (Toby Ord) | 4 vs 1 | ~1.9x faster to the same result | ~2.1x token cost |
| BrowseComp (Toby Ord) | 4 vs 1 | ~2.6x faster to the same result | ~1.6x cost |
| Lean formal math | 10→30, then 30→100 | speed exponent **λ** fell ~0.75 → ~0.33 | agent runtime as proxy |
| SEC-Bench Pro | 1 → 4 → 16 | peak scores ~71.2 → 74.3 → 76.4 (+3.1 then +2.1 points) | best score at each budget |
| Opus 5.5 formal math, 49 weighted theorem statements, 24h per team | 10 → 100, then beyond | +27 score points, then +2 | 100-agent team could spend ~10x aggregate runtime |
| Persona/model diversity study | up to 8, then more | substantial gains to 8; average performance then barely moved | not stated |
| Molecular exploration | 1 → 128 | logarithmic diminishing returns | not stated |

Two things follow for the allocation question this page keeps returning to.

**The width axis saturates, and the saturation point is a measurable quantity.** The open question below asks
how to size samples and search per problem difficulty; the Lean and Opus 5.5 rows say the same question has a
*team-size* form, and that the answer arrives early — the 10→100 expansion bought 27 points and the next
expansion bought 2. Naam's proposed reporting protocol makes this visible by construction: report **G** (gain
per multiplication of agents), **λ** (speed scaling), and **N** (where gains saturate) separately for 1→10,
10→100, and 100→1,000, rather than quoting a single total. Gains per multiplication, not per total, is the
whole point.

**Parallel breadth and sequential depth are not interchangeable.** The essay's mechanism — *"A million
independent searches can run at once. A sequential investigation can't."* — is the same constraint this page
records under *Search & sieve*, where purely sequential generation compounds errors and a verifier is what
makes depth pay. Width has the mirror-image failure: it buys independent attempts without buying the next step
of a dependent chain, and homogeneous agents share their blind spots, so breadth does not supply diversity
automatically. That is a direct caution for self-consistency and MBR-style consensus selection above, where
**n** cheaper samples are assumed to behave like **n** independent ones.

**The evidence is weaker than the table looks.** Every row is third-party. The SEC-Bench Pro figures compare
**best reported scores at different budgets**, not equal-compute runs. Several rows use **total agent runtime
as a cost proxy**, which need not track tokens or dollars. OpenAI's ~10,000-agent, 88-hour Navier-Stokes run
is excluded from the table precisely because it **had no single-agent control**; Noam Brown is quoted saying
he would attribute **"not even 10%"** of that result to multi-agent scaling, which is an expert judgment
rather than a measurement. And benchmark score is a task-specific proxy, not a measure of capability.

## A team is a test-time budget whose return depends on where the agents go

[[Cohere - Scaling Agent Teams - Reach the Frontier at 30% of the Cost]] opens with the claim that
"Teams of agents unlock a new axis of inference-time scaling", and tests it in a single controlled
testbed rather than the collected third-party curves of
[[Ramez Naam - Can a Million AI Agents Create Superintelligence]]: one design choice changed at a time,
each configuration normally run three times on all 200 ProgramBench tasks, and paired 95% intervals
against a solo baseline. The exchange rate it measures is steep. A blocking all-Sol team with the
minimal prompt scored **61.8%** against **52.1%** for a solo Sol agent, and with the PIV prompt **63.1%**
against **57.7%**, yet "All four Sol teams cost between 4 and 7 times as much as the corresponding solo
agent." The key takeaways instead say the gains "come at 3–7× higher cost"; the source does not
reconcile the two ranges.

What this page gains is that the return on width depends on allocation more than on count. With
asynchronous leads, delegating only exploration and planning gained **3.4** points per **$100** of added
cost against **1.7** for the next-best stage (**3.8** against **2.4** with blocking leads). Fixed teams
of Luna planners under a Sol lead rose from **59.6%** with two to **61.8%** with sixteen, and the stated
mechanism is information: each planner ran the reference program about seven times whatever the team
size, so more planners showed the lead more of the program's behavior. That refines Naam's caution that
breadth does not supply diversity automatically: here the planners shared one model, and the breadth
came from the lead's split of the task, "each probing a different part of the program's interface".

Naam's split between speed and score also reappears. With the PIV prompt, an asynchronous lead finished
in **19.5%** less time than a blocking one at about the same reward; with the minimal prompt, it finished
in **60%** less time but did more of the work itself, and the team fell to **55.9%**, below the
PIV-prompted solo agent.

This does not settle the depth-versus-width question below: costs are reported beside results, not
matched, so no run gives one agent the team's budget. Fixed-size teams ran once, the results are
vendor-reported on one benchmark, and pairing cheap workers with a strong lead makes width a
[[Model Routing]] decision as well.

## Collective scaling can be trained, and its payoff is latency

[[General Reasoning - How to Train a Swarm]] makes the training-side argument the sections above lack.
Its premise is that the reasoning paradigm's length-with-accuracy curve came from incentives: "a naive
reinforcement learning setup is not guaranteed to get this scaling pattern". It applies the same logic
to width. "Collective inference-time scaling" has to be rewarded, and what makes it worth rewarding is
time. A diagram contrasts three ways to spend about the same compute: extended reasoning at **100**
minutes elapsed, independent attempts then selection at **28**, and a communicating organisation at
**46**. These are diagram values with no stated measurement behind them. The post's reading is that
when independent attempts suffice, communication "may just add unnecessary overhead"; coordination
pays when work is "imperfectly parallelisable".

The Avalon-M1 results are first-party, and their chart values survive only as SVG geometry:

- A collective with **5-8** hires starts below the average rollout on a proxy for useful work (output
  and reasoning tokens of turns that act on the environment). By step **200** it does "nearly twice the
  average amount".
- Communication compute, total inference compute and normalised performance rise together during
  training. The authors say this is "consistent with" coordination but does not establish usefulness.
- A single agent given as many output tokens as the collective "will recover much of the performance
  gain, but take longer to do it". At a matched-token budget the single-agent baseline takes **4x** as
  long. On EdgeBench an 8-hire organisation overtakes it at about **2.4 hours** of derived latency.

This supports Naam's split between speed and score from a different direction. When tokens are matched,
the claimed gain is mostly speed, not a higher ceiling. It also adds a within-episode time profile that
the curves above do not report. Collectives start behind single agents because of coordination
overhead and only pull ahead later in an episode. See [[Multi-Agent Coordination]] and
[[Reward Design for RL]].

## Matched budgets: width buys time, and a restarted agent buys score

[[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]] supplies an equal-compute comparison the
sections above lacked. Teams and a single agent got the same weighted-token budget, 8M in most
comparisons and 32M in some, on four tasks lasting hours to days. The study adopts Toby Ord's model: a
team of N agents finishes N^λ times sooner than a single agent and spends N^(1−λ) times as many tokens
for the same result. With λ < 1 a team buys speed at a token premium; λ > 1 would mean collaboration
adds something serial work does not. Ord estimated λ between **0.48** and **0.68** from OpenAI's results
on three benchmarks. For teams of 8 on git-to-zig, the study's values mean finishing about 3.5 times
sooner for 2.3 times the tokens at the low end (Terra at 8M), and about 7 times sooner for 13% more
tokens at the high end (Sol at 32M). Its λ pooled over all four tasks is **0.235** [−0.39, 0.86], and it
recommends the git-to-zig range [0.6, 0.9] instead "for statistical reasons", while noting that this
estimate comes from one task.

The restart is the depth-side control this page had been missing. On git-to-zig, a single agent
working across eight fresh sequential sessions beat self-organized teams of 8 at both budgets:
**97.0%** and **41.9%** for Sol and Terra at 32M against **93.2%** and **32.0%**. The author credits
part of the gap to token accounting, since cached input counts against the budget, but at 32M Sol's
restarted agent made about as many calls as the single agent and still scored 13 points higher, so
token counting is not the whole story: "a long session never wholly resets, even with compaction".
Measured against the restarted agent, λ for teams of 8 fell to 0.94 for Sol and 0.75 for Terra at
32M, and to 0.89 and 0.60 at 8M. On this one task, more fresh sessions were a better use of a fixed
budget for score than one longer session or a wider team; width was the better use for time. See
[[Multi-Agent Coordination]] and [[Context Engineering]].

The study keeps the speed side of Naam's split. Teams of 8 typically spent the same budget about 6 times
sooner and scored about 7% lower, although they also had more CPUs, "so part of that may be hardware".
At 750 output tokens per second, a single agent would need about 5.5 years to produce the roughly 130
billion output tokens of OpenAI's Navier–Stokes run, which produced its proof about 88 hours after
launch. The author concludes that "whether a team is worth its extra tokens is determined by the value
of time relative to compute", and calls adding agents "effectively a new scaling axis, even if the
effect is fully reducible to inference scaling".

This agrees with General Reasoning's reading above that the matched-token payoff of a collective is
latency. It differs on score: Zanichelli reads Avalon-M1's own matched-token results as parity, higher
than a solo agent on 35% of benchmarks and lower on 43%, and finds no score premium for prompted teams
once the single agent can restart. The restart was run post-hoc on one task, and most settings ran three
times.

## Thousands of dollars per problem: no plateau, except for resampling

[[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] runs the width-against-depth comparison at research scale. It spent "about $4.5 million at API prices" on 68 open Erdős problems. GPT-6 Astra and GPT-6.2 Astra each got 32 times the $300 default, at equal cost per problem, as 32 independent attempts, one long trajectory (median "21 days" and "about 80 million tokens of output"), or a 32-agent swarm. "The last tenfold increase in budget solved at least as many problems as the one before it" for long trajectories and swarms. Independent attempts tracked long trajectories "up to about $1,500 per problem for GPT-6.2 Astra and $2,500 for GPT-6 Astra" and then plateaued. Epoch reads this as evidence that "only the hardest problems benefit from conditioning on previous work". A model 75 days newer beat 32× scaling: one $300 GPT-6.2 Astra attempt solved 12%, against "at most 9%" for GPT-6 Astra at $9,600. Epoch's logistic fit treats a better model as worth "about 40 times" the budget. The cost of solving the same problem also varied 2–10× between independent attempts.

This sits uneasily with the matched-budget section above, and the vault keeps both readings. There, a single agent restarted into fresh sessions beat one long session and teams on git-to-zig, and teams scored below a single agent in most comparisons. Here one long trajectory kept improving with no restart arm reported, and GPT-6.2 Astra's swarm was at least as effective as the trajectory (25% against 21%; see [[Multi-Agent Coordination]]). The capture does not say how a 21-day trajectory managed its context, the tasks differ (unsolved proofs with a Lean verifier against bounded benchmarks), and each Epoch method ran once per problem. The "$1–$30 million per benchmark problem" needed to solve half the set is an explicitly "naive" extrapolation from budgets topping out near $9,600.

## Does the payoff stop where training stopped?

Every curve above shows returns from more compute. None asks whether the gains continue past the
most compute the model used per task in training.
[[James Tillman - Two Kinds of Test-Time Scaling]] makes that the dividing line. Every learned
test-time method has a per-task maximum in training: chain-of-thought length, the number of loops in
a looped Transformer, or the number of agents. He defines **N** as the per-task compute below which
**99%** of training compute was spent. A method shows **compute extrapolation** if spending **10x N** or
**1000x N** still helps. It is described by a **ceiling**, where gains stop, and a **slope** past N.

His cleanest evidence is the Markovian Thinker paper. Its "Delethink" method writes **8k**-token chunks
and keeps only the last **4k** before continuing. Training allows up to **5** chunks, and inference
allows **30** or more. It keeps improving on AIME25 past the training maximum. Standard long
chain-of-thought RL, with **24k** uninterrupted tokens, levels off. The figure description puts the
two at about **0.35** and **0.30** at **128K** tokens. Tillman calls the frontier-lab evidence weak or
ambiguous. METR reports that compaction does not increase GPT-5.1-Codex-Max's time horizon, which
cuts against his dating of the shift to the end of 2025 (see [[METR]] and [[Context Engineering]]).

[[Alex Wang - What Objective Is Reasoning Solving]] explains why the line exists. With a correct
verifier, best-of-n sampling is "a guaranteed axis of compute-scaling", because it adds paths rather
than lengthening one. Length is different: "Thinking longer helps because training taught the model
to use the extra tokens, not because generating more tokens is intrinsically better." Wang cites
appending "Wait", which raised accuracy and then flattened.

*Read together (vault synthesis):* Wang's account implies that plain length scaling flattens;
placing that ceiling near the training range is the vault's inference. Tillman claims that
compaction-style training changes what the model learns to use, so the ceiling moves. Both treat the
outcome as learned, not intrinsic, which matches General Reasoning's point above about incentives.

This also changes how to read the width results on this page. Tillman guesses that training used at
most **10-100** agents. If so, OpenAI's **1,000**- and **10,000**-agent runs would imply an extrapolation
horizon of at least **10-1,000**. He calls this weak evidence, and Noam Brown's low attribution to swarm
size weakens it further.

Tillman draws two consequences. First, evaluations of dangerous capabilities could only rule out a
capability *below a stated spending budget*. Second, races in compute spending could move from training
to inference. See [[Embedded Evaluation]] and [[AI for Mathematical Discovery]].

## A probe on the model's own states can act as the verifier

[[DoubleAI - Can LLMs Redesign Themselves as They Train]] gates resampling with a linear probe read
from the model's hidden state when a solution ends. DeepSeek-V4.1-Flash resamples up to three times
when the probe predicts a wrong answer. The probe rejects "four in five" wrong answers and "one
right answer in fifteen", for **64%→71%**, and restarting the longest solutions gains "less than two
points". The resampling compute is not reported. For Qwen3-8B, a self-written policy gained **7.0**
points pooled over 63 problems, at **2.8×** the thinking tokens of a single attempt versus **1.8×**
for a length-only rule (first-party, no error bars).

## Trained collaborators versus more samples

[[Hugging Face - SmolSwarm and Collaborative Self-Distillation]]

Training in groups of four changed the return to adding agents at inference. On hard AoPS problems the
trained model's advantage over equal-sized base swarms widened from 7.8 points at four agents to 11.2 at
sixteen. Easy problems approached saturation for both.

## A retry helps only if a failure can turn into a success

[[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]] reanalyses five attempts on each of 66 Terminal-Bench 4.1 tasks. Kimi K3.1 Pro trailed GPT-6.3
Astra on pass@1, yet failed every attempt on ten tasks versus seventeen for Astra. Kimi had more
tasks on which another draw could help. Its estimated pass@3 was 80.76% at a mean model cost
of $9.88 per task.

That number asks whether the set contains a solution. An application normally returns one answer.
Report how often the selector picks a passing candidate when one is present, then include its cost
and delay. The essay's estimate based on a selector from another benchmark is not a measured
deployment result.

## Open questions

- **Sufficiency detection:** when has a model gathered/thought enough to answer, without a verifier? (CALM, DeepConf, DEER, early-exit methods.)
- **Reward-model reliability:** verifier-based scaling is only as good as the verifier; a flawed reward model can rank wrong answers higher.
- **Budget allocation:** how to size samples/search per problem difficulty, especially for smaller models (s1, Fleet of Agents), and how to make it self-tuning.
- **Depth versus width at a fixed budget is only partly measured.** Before the 2026-11-06 ingest, no
  source on this page compared spending a token budget on a longer trace, more samples from one model, or
  more parallel agents on the same task. The collected agent curves report speed and score against agent
  count, never against an equal-compute single-agent alternative.
  [[Cohere - Scaling Agent Teams - Reach the Frontier at 30% of the Cost]] does not fill the gap: it
  reports each team's cost beside its score but never gives one agent the same budget.
  [[General Reasoning - How to Train a Swarm]] (2026-11-06 ingest) reports the first matched-token
  comparison recorded here: a single agent with extended thinking, given the organisation's tokens, takes
  **4x** as long. It is first-party, and its benchmark set, budget and variance were not captured, so the
  gap is narrowed rather than closed. [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
  (2026-11-27 ingest) compares several options at one budget on the same task: one long session,
  independent best-of-k agents, communicating teams and, on git-to-zig only, a single agent restarted into
  eight fresh sessions. The restarted agent scored highest there, and teams finished soonest. The restart
  was added post-hoc, most settings ran three times, and these are agent sessions rather than single
  reasoning traces, so the question stays open for other tasks.
  [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] (2026-12-18 ingest) adds a matched-dollar comparison of best-of-32, one long trajectory
  and a 32-agent swarm on open Erdős problems: resampling plateaued while the other two did not, but
  there was no restarted-agent arm and each method ran once per problem.
- **What determines N?** The saturation points above range from 8 agents in the diversity study to beyond 100
  in formal math, and nothing in the evidence explains the spread — the formal-math results in particular do
  not distinguish a sequential bottleneck from a missing insight. Within one testbed,
  [[Cohere - Scaling Agent Teams - Reach the Frontier at 30% of the Cost]] gives a mechanism: planner
  teams kept gaining up to sixteen workers because each planner ran the reference program about seven
  times whatever the team size, while implementation and verification teams peaked at four as each extra
  implementer got a thinner slice of the plan; each fixed-size team was run once.
  In [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]], Terra's teams of 16 scored 33.3% on
  git-to-zig at 32M, about the same as teams of 8, and teams of 32 scored 23.2%, below the single agent.
- **Does parallel scaling on benchmarks transfer to anything else?** Every curve is a benchmark result, and
  the source does not establish that the shapes hold on open-ended work.
- **Does trained coordination survive scale-up?** Avalon-M1 trained collectives of at most **9** agents,
  while deployed swarms run to hundreds or thousands. Its authors call this "the village problem" and do
  not know what generalises.
- **Where is the ceiling for agentic work?** Tillman's clean evidence of extrapolation is on competition
  math, and the frontier-model evidence is weak or contrary. Schwab fits a retry curve from five
  attempts per task on Terminal-Bench. That measures short-run gains, not the ceiling or the slope
  beyond Tillman's training threshold N. Labs do not publish how training compute is spread across
  tasks, so outsiders cannot locate N for those frontier models.
- **When does thinking hurt a model that already knows the answer?** [[Xinming Tu - Compressing the World]] reports that Claude Fable 5.2 predicts the next residue of a protein from its PDB file best without thinking. On the 57 of 123 new-protein cases where Fable chose to think, its error rose from **3.9° to 23.0°**, while a model that did not know the answer was helped by thinking. Tu reads this as compressed knowledge and explicit reasoning interfering today, and expects future models to combine them. The result is from one task and a linked post the vault has not read, but it is a concrete case where extra test-time compute made accuracy much worse.

## Related pages

- [[James Tillman - Two Kinds of Test-Time Scaling]]
- [[Alex Wang - What Objective Is Reasoning Solving]]
- [[METR]]
- [[Context Engineering]]
- [[Embedded Evaluation]]
- [[AI for Mathematical Discovery]]

- [[General Reasoning - How to Train a Swarm]]
- [[General Reasoning]]
- [[Cohere - Scaling Agent Teams - Reach the Frontier at 30% of the Cost]]
- [[Cohere]]
- [[Model Routing]]
- [[Ramez Naam - Can a Million AI Agents Create Superintelligence]]
- [[Ramez Naam]]
- [[Agent Delegation]]
- [[Automated AI Research]]
- [[Recursive Self-Improvement]]
- [[Benchmark Optimization]]

- [[Alpha Signal - How Next-Concept Modeling Rethinks AI Text Generation]]
- [[ByteByteGo - How to Build Models Without Language]]
- [[Energy-Based Model]]
- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Akhil Arora et al - Current Advances in LLM Reasoning]]
- [[LLM Reasoning]]
- [[Reasoning Compression]]
- [[Monte Carlo Tree Search]]
- [[LLM-as-a-Judge]]
- [[Reward Design for RL]]
- [[LLM Inference]]
- [[Retrieval-Augmented Generation]]
- [[Tool Use and Function Calling]]
- [[Agentic Reinforcement Learning]]
- [[Latent-Space Reasoning]]
- [[Reinforcement Learning]]
- [[LLM Training Pipeline]]
- [[Speculative Decoding]]
- [[AI Knowledge Base Overview]]
- [[Loop Engineering]]
- [[Yoko Li - Knowing When to Stop - The Art of Making a Loop Converge]]
- [[Reasoning Effort Control]]
- [[Sebastian Raschka - Controlling Reasoning Effort in LLMs]]
- [[DoubleAI - Can LLMs Redesign Themselves as They Train]]
- [[ByteByteGo - Why Thinking More Can Make an LLM Dumb]]
- [[ByteByteGo]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Multi-Agent Coordination]]
- [[Avi Chawla - Building Blocks of LLMs - Decoding Strategies]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Epoch AI]]
- [[Xinming Tu - Compressing the World]]
- [[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]]
