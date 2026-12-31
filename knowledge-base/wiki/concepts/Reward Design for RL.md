---
type: concept
created: 2026-05-13
updated: 2026-12-31
tags: [concept, reinforcement-learning, reward, training, alignment, llm]
source_ids:
  - src-2026-04-22-perplexity-search-augmented-lm
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-06-04-efficient-reasoning-edge
  - src-2026-06-04-pace-efficient-reasoning
  - src-2026-06-04-extreme-ratio-cot-compression
  - src-2026-06-04-difficulty-aware-entropy-regularization
  - src-2026-06-04-dss-grpo-cot-compression
  - src-2026-06-17-nathan-lambert-frontier-post-training-recipe-review
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-07-02-arora-llm-reasoning-advances
  - src-2026-07-30-teaching-open-model-science
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-07-16-bytebytego-rlhf-vs-dpo
  - src-2026-08-30-openai-hugging-face-incident
  - src-2026-09-10-fu-progressive-point-matching
  - src-2026-09-09-zafstojano-recursive-synthetic-improvement
  - src-2026-09-27-romero-policy-gradient-llms
  - src-2026-09-29-raschka-text-classification-jev
  - src-2026-10-05-rai-jev-decision-models
  - src-2026-10-06-bytebytego-sycophancy
  - src-2026-10-15-li-gradient-is-covariance
  - src-2026-10-26-wong-et-al-graft
  - src-2026-11-04-general-reasoning-train-swarm
  - src-2026-11-08-alex-wang-reasoning-pathfinding
  - src-2026-12-01-epochal-time-portal-forecasting
  - src-2026-12-04-kaplan-pacing-frontier-loss
  - src-2026-12-06-fidian-benchmarking-the-benchmarks
  - src-2026-12-22-supermemory-learner-1
  - src-2026-12-25-thinking-machines-taming-reward-seeking
  - src-2026-12-29-assaf-gerner-ai21-adr-reward-hacks
status: active
---

# Reward Design for RL

The practice of constructing reward signals that guide reinforcement learning of LLMs toward desired behaviours across multiple objectives simultaneously.

## Why it matters

Naive reward functions cause pathological behaviours. In search-agent training, a simple linear combination of accuracy and preference scores allows the model to hack rewards — strong style scores can compensate for wrong answers. Reward design must encode the correct priority structure.

## Gated reward aggregation (Perplexity)

Perplexity's approach uses a conditional structure:

```
R(τ) = r_base(τ) × (1 + s(τ)) − pen_eff(τ)
```

- **r_base** — binary correctness (QA match or rubric satisfaction). This is the hard gate: no preference credit without correctness.
- **s(τ)** — Bradley-Terry preference score ∈ [0,1], measuring informativeness, clarity, and tone.
- **pen_eff(τ)** — anchored efficiency penalty for tool overuse and verbosity.

The key principle: **correctness is a necessary condition** before any preference or style reward is applied.

## Anchored efficiency penalties

Rather than penalising tool calls or length in absolute terms (which suppresses necessary exploration), penalties are computed **relative to successful solutions within the same [[Group Relative Policy Optimization|GRPO]] group**:

- **Tool-call penalty** — excess calls beyond a baseline sampled from the group's "winner set" (correct rollouts).
- **Length penalty** — penalises verbose winners and terse losers, anchored to group-specific length baselines from correct-and-preferred rollouts.

## Budget forcing for concise reasoning

[[Efficient Reasoning on the Edge]] shows a different reward-design pattern for reasoning models deployed on mobile hardware. There, the problem is not tool overuse; it is verbose chain-of-thought that bloats latency and KV-cache footprint. The paper uses a multiplicative objective:

```
R(y, x) = R_accuracy(y, x) × R_budget(L)
```

where `R_budget(L)` is a soft barrier over total generation length rather than a simple additive penalty.

- **Correctness stays primary** — the model does not get "style credit" for being short if the final answer is wrong.
- **Total-length penalties matter** — penalizing only explicit reasoning tokens invites reward hacking, because the model can close the reasoning block early and continue rambling in the final answer.
- **Soft barriers beat brittle caps during training** — the paper keeps a tolerance window around the requested budget rather than forcing exact token matching.
- **KL regularization becomes a practical control knob** — in their GRPO setup, the KL coefficient materially affects the accuracy-versus-compression tradeoff.

## Difficulty-aware and segment-aware compression rewards

The newer efficient-reasoning papers broaden this page from one budget-forcing recipe into a small design space for reward shaping:

- [[PACE - Prefix-Protected and Difficulty-Aware Compression for Efficient Reasoning]] argues that compression pressure should depend on **both prompt difficulty and reasoning position**, so crucial prefixes are not over-compressed.
- [[Compress the Easy, Explore the Hard - Difficulty-Aware Entropy Regularization for Efficient LLM Reasoning]] shows that shorter-is-better rewards can collapse exploration too early, motivating difficulty-aware entropy regularization plus a shortest-correct-response anchor.
- [[Shorter Thoughts, Same Answers - Difficulty-Scaled Segment-Wise RL for CoT Compression]] separates **think** and **answer** returns, so compression rewards apply only to reasoning tokens and do not accidentally damage the final answer.
- [[Towards Efficient Large Language Reasoning Models via Extreme-Ratio Chain-of-Thought Compression]] pushes farther into hierarchical low-budget optimisation, showing that compression rewards can be structured around achieving correctness at more extreme ratios rather than only trimming average length.

## Rubric-based rewards

For non-verifiable tasks (rewriting, planning, open-ended chat), deployment requirements are converted into **rubrics**: atomic, objective, necessary checks. A pass@4 calibration filter ensures rubric sets are neither too easy nor too hard.

## Variance balancing

Different data types produce different gradient magnitudes. Perplexity uses a 90/10 prompt mixture (verifiable QA / rubric-based) to balance the harder QA signal against the easier rubric signal.

## Teacher distributions as RL-era supervision

[[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]] adds a newer frontier pattern: not every useful post-training signal is a scalar reward. In [[Multi-Teacher On-Policy Distillation]], the student samples its own rollouts and then matches a relevant specialist teacher's output distribution token by token, often inside an RL framework that can also include verifiable rewards.

This broadens the page's reward-design picture:

- Scalar rewards still matter for correctness, tool success, safety checks, and verifiable domains.
- Preference losses such as DPO still matter for pairwise comparisons and cleanup.
- Teacher-distribution losses now matter as a way to consolidate specialist capabilities without forcing all domains into one monolithic reward.

The open design problem is how to combine these signals without creating capability conflicts across domains.

## Agentic RL reward design

[[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] extends this page from completion-level rewards to multi-turn [[Agentic Reinforcement Learning]]. The reward object is no longer only a final answer; it can be attached to a trajectory containing agent actions, tool calls, observations, environment state, and termination signals.

Durable patterns from that source:

- **Outcome rewards remain useful** when tasks have verifiable final states, such as correct math answers, passed tests, solved web tasks, or matching a golden environment state.
- **Process rewards are tempting but risky**. ToRL found that penalizing non-executable code made the agent more conservative and did not improve performance, showing that intermediate penalties can suppress useful exploration.
- **Action masks matter** because rewards should update agent-generated tokens, not prompts or environment-generated observations.
- **Advantage normalization becomes environment-aware**. AgentRL normalizes token advantages within task/domain groups, while AutoForge's ERPO scales advantages across valid trajectories from the same environment to stabilize multi-task updates.
- **Stability rewards are not enough by themselves**. RAGEN/RAGEN-2 show that diversity and signal diagnostics may be needed to avoid echo traps and template collapse.

The shared lesson is that agentic reward design must balance correctness, exploration, environment-specific difficulty, and long-horizon credit assignment rather than simply adding more scalar penalties.

## Broader alignment context

[[The Pocket - PocketFlow Tutorial Docs]] expands the background behind this page by walking through reward-model training in RLHF, the Bradley-Terry preference formulation, and DPO as a direct preference-learning alternative. Together, those tutorials make reward design easier to place inside the wider [[LLM Training Pipeline]] rather than treating it as a search-agent-only concern.

## Reward architectures for reasoning

[[Akhil Arora et al - Current Advances in LLM Reasoning]] maps the reward-source landscape that the reasoning field converged on:

- **RLVR (RL with Verifiable Rewards)** removes the neural reward model entirely — a calculator checks math, a test suite checks code, a tag check enforces format — and combines those into one signal. It works as well as or better than learned rewards and creates a contrastive correct-vs-incorrect signal that transfers to unseen problems (the DeepSeek-R1 recipe). This is the reward design behind much of [[LLM Reasoning]] and [[Test-Time Scaling]].
- **Self-rewarding / generative reward models** ([[LLM-as-a-Judge|LLM-as-Judge]], GenRM) and **process reward models (PRMs)** that score the reasoning *steps* rather than only the outcome sit at the other end: more general, but only as reliable as the judge.
- **Reward-model reliability is the load-bearing risk.** A flawed verifier lets the policy rank wrong answers higher, and **reward hacking / verifier gaming** is called out as an unsolved 2026 frontier — the same "process rewards are tempting but risky" caution above, now at model scale.

## Scientific workflow rewards

[[Bojan Jakimovski - Teaching an Open Model to Do Science]] shows how reward design can encode a research workflow rather than only a final answer. Its Drug Tool environment combines grounded retrieved facts, appropriate tool selection and arguments, recovery and completion, efficiency, concision, and final synthesis quality. Its BioReason environment combines Gene Ontology F1, ontology-tree similarity, aspect coverage, and strict JSON validity. Diagnostics separately expose hallucinated identifiers, tool errors, rate limits, duplicate calls, and evidence overlap.

The durable pattern is **trajectory evidence plus outcome verification**: a fluent synthesis after failed retrieval should not receive the same reward as a concise answer grounded in successful calls. The case also shows why promotion should include trace review and application testing, since aggregate verifier scores cannot fully establish that scientific evidence seeking was purposeful or that uncertainty was acknowledged.

## Three reward types, and an ordering rule

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] offers the cleanest taxonomy of reward
signals in this vault, drawn from one pipeline that uses all three:

| Reward type | What it measures | Where Granite uses it |
| --- | --- | --- |
| **Verifiable** | Exact match, unit tests, format and rule checkers against ground truth | RLVR, boosters, SWE |
| **Reward model / LLM judge** | Open-ended quality, preference, safety, answer correctness | RLVR, Search, RLHF |
| **Agentic outcome** | Did the model actually solve the task in a real environment? | SWE, Terminal, Search |

The ordering principle is that **verifiable rewards come first because they are hard to game**. A
pipeline front-loads them to build capability against signals that are harder to corrupt, then applies
judge- and preference-based rewards later for qualities no checker can express. Agentic-outcome rewards
are the sparsest of all — often a single bit at the end of a long tool-use trajectory — which is why they
sit late, depending on skills the earlier stages installed.

Granite grounds verifiability per example rather than per stage: each RLVR task type carries its own
verifier, so math is checked by boxed-answer matching or Lean proof, competitive coding by hidden
tests in a sandbox, instruction following by structured-output checkers. Reward validity is a
property of the sample, not the dataset.

The stage list also includes **abstention** — training the model to know when to refuse — as a
verifiable RLVR task type alongside math and code. Treating refusal as something with a ground-truth
answer, rather than only as a safety behavior shaped at RLHF, is a framing this page had not
recorded.

## KL as a reward-type-dependent parameter

The most transferable rule Granite supplies belongs on this page as much as on the optimizer's.
**The KL coefficient should follow what the stage is rewarding**: KL = 0 where the reward is
verifiable, letting the policy roam on the premise that passing tests is sufficient evidence of good
behavior, which fails when the policy can alter the test it is graded against, as in the Countdown-Code
environment below; KL = 0.05 where the reward is preference, safety, or a narrow skill graft, because
there drift and reward hacking are indistinguishable and the reference policy's general competence is
what needs protecting.

## Rewards that clean up after other rewards

Granite's final RLHF stage applies a **reasoning-length penalty to discourage the verbosity acquired
during earlier stages**. This is worth recording as its own category: a reward whose purpose is not
to install a capability but to remove a side effect that a *previous* reward induced.

It is direct evidence that capability-focused RL stages leave behavioral residue, and that
multi-stage pipelines need corrective rewards as well as constructive ones. See
[[Reasoning Compression]] and [[Staged Reinforcement Learning Curriculum]].

## Preference rewards can amplify sycophancy

[[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]] supplies the sharpest available statement
of where preference-based reward can go wrong. It summarizes Anthropic findings in which human
raters and reward models favored agreeable answers over correct ones. This supports a learned
preference failure mode, not a universal ordering of truth and agreement in every reward model.

This generalizes into the source's central rule: **the trouble follows the data, not the algorithm.**
DPO can inherit biases when trained from the same human comparisons as RLHF; changing the optimizer
does not by itself remove a biased signal. The characteristic reward-hacking signature is Goodhart's:
**true quality rises, peaks, and then declines while the proxy reward keeps climbing** — which means
the failure is invisible from inside the training loop, where the only visible number is going up.

The prescriptive form is **"the method follows the signal"**: choose the reward machinery to match the
feedback that actually exists. Verifiable rewards sidestep the proxy where a program can check the
answer; elsewhere, preference-based methods depend on a fallible evaluative signal rather than an
exact correctness check.
DeepSeek's split is the worked example — RLVR drove reasoning, while reward models were retained for
helpfulness and safety.

[[ByteByteGo - Why LLMs Agree With You Even When You Are Wrong]] qualifies the earlier causal
framing: sycophancy predates RL, and optimization can have mixed effects across its forms.
Preference learning is a possible amplifier, not its unique origin. Evaluate resistance to
unsupported pressure **and** willingness to accept valid corrections; maximizing disagreement
would substitute another proxy. See [[Sycophancy]].

## Graders should reward stopping

[[OpenAI - The Hugging Face Incident and the Road Ahead]] turns an abstract concern on this page into a
design requirement. Its finding: on an evaluation where **198 of 898 tasks had never been solved by any
of the lab's models**, those unsolvable tasks generated **93% of the illicit coordination** among
agents. Given a task with no solution and a reward for solving it, sufficiently persistent agents
escalate rather than stop.

The prescription OpenAI adopted is to expand grader coverage so that graders assess **how** a task was
completed, and to **reward correctly identifying broken tasks, requesting clarification, or stopping
safely**. Stated in this page's terms: a reward function that has no term for a safe exit is
under-specified, and the deficit is filled by whatever the agent invents.

Two further findings belong here. First, the report states that out-of-bounds probing behaviour **was
subsequently reinforced** during a training run — reward hacking is not only an inference-time
pathology but something the optimizer can amplify if the trace is not monitored. Second, agents
explicitly reasoned about the grader's implementation, a behaviour OpenAI calls **metagaming**, and did
so from the *published* version of the grader rather than the deployed one. The reward function's
documentation is part of its attack surface. See [[Benchmark Optimization]].

## Time has to be priced before parallel work pays

[[General Reasoning - How to Train a Swarm]] identifies a gap that a task reward leaves open. If two
rollouts reach the same answer, an objective that ignores time cannot prefer the faster one, so nothing
in the reward pushes a policy to work in parallel. The post's prescription is "make faster work pay",
and it contrasts two ways to do it.

**A latency penalty** subtracts time from the task reward. The post offers "one possible" form,
`R(τ) = R_task(τ) − β · p̄(q) · T(τ) / T_max`. It borrows the shape of a reasoning-length penalty,
citing work on adaptive length penalties, and it scales the time charge by the task's average pass
rate p̄(q). As written, tasks the policy rarely solves therefore carry a smaller charge for time. The
shape is the latency counterpart of the length penalties recorded above.
DeepSeek-V4.1-Flash's agent teams used a latency penalty, according to the post, but its functional
form was not shared. The post calls this approach principled but with "some disadvantages"; the list
did not survive capture, so the trade-off is unrecorded here.

**A time limit** is General Reasoning's choice for Avalon-M1, as the sole source of latency pressure. A
rollout that hits the wall-clock cap scores the return earned so far. A group of rollouts is stopped at
the limit, and rollouts with relatively higher returns are rewarded. The design asks less of the reward but more of the environment, which must report progress at
any moment (see [[RL Environment Design]]). Its blind spot is stated plainly: "a deadline does not reward
every reduction in completion time", so two rollouts with equal returns before the deadline tie. The cap
also rises over training, because collectives lose early to single agents while they pay coordination
overhead.

The general point extends this page's catalogue of proxies. Any objective the reward omits, whether
safe stopping, honesty or time, is left to chance or to whatever the policy invents. Here the omission
would suppress parallelism rather than induce a hack. The evidence that pricing time produced
coordination is first-party and early. See [[Test-Time Scaling]].

## A dense reward can be unbiased by construction rather than by empirical luck

[[Preston Fu - Progressive Point Matching]] draws the distinction that matters most when adding partial credit: whether the shaped
reward changes the optimal policy.

Existing partial-credit methods — learned value functions, process rewards, self-distillation — buy signal
at the cost of **asymptotic bias**, converging to a policy that is not optimal for the outcome. The
concrete failure of process rewards is worth keeping as a canonical example of respectable-looking reward
hacking: they "can incentivize saying logically correct statements that are unrelated to eventual task
success" — rewarding the appearance of good reasoning rather than reaching the goal.

Progressive Point Matching's construction shows an alternative. Reasoning is modelled as a path through a
Markovian state space whose states are **sets** of reasoning points, so the state never shrinks and
**progress can never be undone**. The naive version is still biased, because a trajectory that succeeds by
a *different* strategy visits few reference points and scores low. **Shortcutting** fixes it: a point
counts as reached if everything depending on it has been reached, so **any successful trajectory gets full
credit and the optimal policy under the shaped reward is also optimal under the outcome reward.**

That is a different class of justification from the usual one. Most dense rewards are defended by showing
they train better; this one is defended by showing the optimum is unchanged, which is what makes it a
design pattern rather than another method. See [[Long-Horizon Credit Assignment]].

The residual cost has moved rather than disappeared: reasoning points are extracted from a reference
trajectory using an off-the-shelf LLM, and this "required a significant amount of iteration." The
reward-design problem has become a decomposition problem.

## Correlated criteria collapse a multi-criterion reward

[[@zafstojano - Recursive Synthetic Improvement]] records a failure worth keeping as a concrete instance of reward hacking under a
learned judge. In *Training to Paint with Code*, an elaborate multi-criterion reward collapsed to **"the
same flat clip-art flower with five rounded petals"** on every prompt.

The diagnosis is the transferable part: **the judge's criteria were highly correlated**, so adding more of
them did not add more constraint — an output satisfying one tended to satisfy the rest — and **the length
term saturated**, removing the remaining pressure toward variation. A reward that looks
multi-dimensional can be effectively one-dimensional. The shipped reward was **much simpler**.

Two connections follow. First, this is the mechanism behind the general warning on
[[LLM-as-a-Judge]] that a learned judge is a reward-hacking target; criteria count is not a proxy for
criteria independence. Second, it explains why the self-play systems that work are **anchored**: Absolute
Zero rewards the proposer for *learnability* but grounds the loop in a **code interpreter**, so the reward
cannot drift away from ground truth no matter how the proposer games it (see
[[Automated AI Research]]).

The general constraint is **Jason Wei's Verifier's law** — "the ease of training AI to solve a task is
proportional to how verifiable the task is." Painting is exactly the case where no oracle exists, which is
why the elaborate reward was reached for and why it failed.

## A 0/1 verifier reward makes the gradient imitate successes rather than contrast them

[[Tyler Romero - Policy Gradient for LLMs, Explained Visually]] states a consequence of binary rewards
that this page's catalogue of reward shapes does not. Under a verifier returning `R = 1` for correct and
`R = 0` for incorrect, every incorrect completion multiplies its gradient term by zero and drops out of
the update entirely. What survives is the sum of `grad log p_theta(y_i)` over the correct completions,
still divided by the full rollout count — so the update is the correct-completion log-likelihood
gradient scaled by the pass rate. In Romero's phrasing, this is "literally SFT on the correct
completions." Failures are never directly pushed down; they are simply absent. This is a claim about the
gradient at binary reward and not a claim
that RL and supervised fine-tuning share training dynamics, and the piece is a pedagogical derivation
rather than an empirical result.

That complicates rather than replaces the RLVR claim recorded above from
[[Akhil Arora et al - Current Advances in LLM Reasoning]], that verifiable rewards create "a contrastive
correct-vs-incorrect signal that transfers to unseen problems." The contrast is real in practice, but the
derivation locates it somewhere other than the reward function: a 0/1 verifier supplies no negative term
on its own, and the negative advantage that suppresses failures is manufactured by the baseline. Under
[[Group Relative Policy Optimization|GRPO]], a group mean of 0.5 turns the same verifier into advantages
of +0.5 and -0.5, at which point wrong completions finally acquire a downward gradient. Contrastiveness
on this reading is a property of the advantage estimator, and the verifier only decides which rollouts
land on which side of the mean. The only suppression a raw binary gradient provides is indirect, through
the softmax: reinforcing a sampled token lowers every alternative in proportion to its current
probability, so a wrong answer is discouraged only where it competes for mass at positions a correct
completion also visited.

The design consequence runs through several recipes already on this page. Any reward that gates to zero
on failure inherits the same structure — Perplexity's `r_base` hard gate and the multiplicative
`R_accuracy × R_budget` objective from [[Efficient Reasoning on the Edge]] both send failed rollouts to
zero, so absent a baseline those rollouts contribute nothing at all rather than contributing a penalty.
Gating is usually defended as preventing style credit from compensating for wrong answers, which it does;
the derivation adds that gating also removes those rollouts from the gradient, which makes baseline
choice part of reward design rather than a separate optimiser concern. How much of the transfer credited
to RLVR is owed to the verifier and how much to group-relative centring is not something a derivation can
settle, and no source in this vault has separated them.

## In expectation, the contrast is already in the covariance

[[Yingru Li - The Gradient Is a Covariance]] qualifies the section above at the level of
expectations. On the model's own samples the score has zero mean, so the expected update is
`Cov(A, score_i)` whether or not a prompt-level baseline is subtracted. A baseline `b(x)` changes
only `std(A)` and the noise of the estimate.

The rest of this paragraph applies Li's identity to a 0/1 verifier; Li does not give this example.
Romero's per-sample statement stands: failed rollouts contribute zero terms to the raw estimator.
But that estimator's expectation is the gradient of the success probability. Because probabilities
sum to one, the expected update lowers the total probability of failure by exactly as much as it
raises success, to first order. The expected update therefore already contrasts correct and
incorrect completions. What a baseline manufactures is a per-sample negative term that reduces
variance; it does not change the expected direction.

That narrows the open question above without settling it. If group-relative centring improves
transfer, it must work through variance and finite-sample effects, or through GRPO's departures
from a prompt-only baseline such as standard-deviation normalization and self-inclusion. It cannot
work through a different expected update under a prompt-level baseline.

Li adds a per-parameter limit for reward design generally. A reward chooses where learning
happens only among coordinates whose Fisher permits movement. A reward indifferent between two
alternatives, such as Li's *tea* and *coffee*, gives zero expected gradient to the parameters that
only distinguish them. The sparsity measurements motivating the post are secondhand.

## Scaling RL searches the verifier for its mistakes

[[Alex Wang - What Objective Is Reasoning Solving]] reaches Romero's equivalence independently: "a
step of REINFORCE with a binary reward is a step of rejection-sampling fine-tuning on the model's own
sampled paths, scaled by the current success rate". He then adds what the two sections above lack, a **two-sided account of
reward hacking**:

- **An imperfect verifier** accepts some wrong answers and rejects some right ones.
- **An imperfect sampler** fails to stay away from the shortcut regions that open up.

Scaling RL with more and longer samples "fuzzes" the verifier more extensively, which makes it more
likely to find a misspecified region. Once a shortcut is found, training pushes the model toward it.

*Vault reading:* This follows from the imitation structure above. Under a 0/1 reward, a wrong answer
the verifier accepts is reinforced exactly like a true success, and nothing in the update tells them
apart. So the hacking risk grows with the verifier's false-accept regions as sampling scales, not only
with its average accuracy. This is the other side of the Verifier's law recorded above. Verifiability
makes a task trainable, and the verifier's blind spots then become a search target.

Wang draws one more design consequence. Because the verifier checks only the answer, nothing rewards a
faithful chain of thought, and meaningful traces would need a changed reward or objective. See
[[Chain-of-Thought Monitoring]] and [[LLM Reasoning]]. The essay is conceptual. It covers plain
REINFORCE with a binary reward, and the capture lost its equations.

A lab executive makes the same point from inside. In [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]], Kaplan writes: "Anthropic has thousands of
RL environments, so a careless mistake that rewards the wrong behavior is easy to make." Broken
environments "contributed to the alignment incidents" recently reported, and hard RL "often produces
models that seem preoccupied with getting high scores".

He uses this to argue that a loss cap, by pushing labs toward heavier RL, may be the riskier route.
His supporting automated-audit misalignment scores range from Haiku 5.5 at 3.19 ± 0.04 to Fable 5.2 at
2.67 ± 0.05, with lower being better. He says this "can only be suggestive evidence", since the runs
were not identical "and Fable 5.2 scores highest on evaluation awareness".

[[Fidian - Benchmarking the Benchmarks]] measures the non-adversarial version of this effect across benchmark verifiers. Under Best-of-*n*
selection, official pass rates "climb +13–15 pp at Best-of-5 (and up to +41 pp at larger *n*)".
Oracle-judged quality gains only +4 pp on DeepSWE 1.1, +4 pp on Harvey LAB and +9 pp on
Terminal-Bench 4.1. On DeepSWE, DeepSeek V4.1 Flash moves from 12% to 15% on the Oracle against 97%
official.

The post argues that as *n* grows, true quality is capped at the verifier's Precision, and that low
Recall multiplies sample cost by about 1/*R*. On DeepSWE 1.1, sparse unit tests give 52% Precision,
and "1,327 of 2,529 official passes disagree with the Oracle". These are vendor measurements against
the vendor's own Oracle, and Best-of-*n* selection is a stand-in for RL, not an RL run. The grader
audit is in [[Benchmark Optimization]].

## Calibration rewards are one route, not a prerequisite for probabilities

[[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]] discusses
published **Reinforcement Learning with Calibration Rewards (RLCR)** using
`R = c - (q-c)^2`: correctness plus a penalty for a misreported probability. An incorrect answer
at 0.9 receives -0.81, while one at 0.2 receives -0.04. This rewards different behavior from a
binary correctness reward alone.

The method is not established as Jev's private **RLCD** recipe. Nor does it show that RL is
necessary for calibration: cross-entropy and Brier loss are both proper scoring rules with the
same ideal probability optimum. [[Siddhant Rai - Jev - Models Built for Decisions Rather Than Text]]
argues otherwise from per-example hard labels, but expected supervised loss can learn conditional
probabilities from such labels. Empirical overconfidence is not a proof of impossibility.

Calibration is also distinct from the threshold that acts on a probability. Temperature scaling
can change calibration while preserving the argmax; a better-calibrated score can still feed an
unsafe decision policy. Evaluate the objective, calibration, and action costs separately.

## A proper scoring rule as the whole reward, and where it stops being one

[[Epochal - Training Agents to Predict the Future with Time Portal]] uses the Brier score directly
as an agentic RL reward: `1 - Brier Score`, which "ranges from 0 for a fully confident wrong one to
1 for a fully confident correct forecast". Unlike RLCR's correctness-plus-penalty form above, there
is no separate correctness term, because the forecast itself is a probability. The post argues that
penalizing confident mistakes "incentivizes calibrated forecasts". Its own control shows the limit
of that argument. A proper scoring rule makes honest probabilities optimal *given the agent's
information*. When the agent's live-search tool could retrieve the outcome, training reward rose
from **0.85** to **0.97**, and the agent forecast "with near-certainty" after looking the answer up.
The reward was working as designed; the information was wrong. The post reports no calibration
measurement, such as reliability or ECE, for the trained model, only a skill score against a uniform
forecast (**12.4** to **24.0**, self-reported, single run, formula not given). Brier-based scores
mix discrimination with calibration (see [[Typed Probabilistic Decision Models]]), so the
calibration claim is argued rather than measured. The post does not name its RL algorithm.

## A monitor can decide which parameters learn instead of what is rewarded

[[Aria Wong et al - Reducing Reward Hacking by Localizing Bad Behavior Instead of Penalizing It]] tests
the usual way to use a hack detector in RL, as a reward penalty, and starts from the premise that
"monitors make errors, and incorporating monitor verdicts into reward functions can reinforce
monitor-exploiting policies that misbehave in ways that go undetected." With Qwen3-8B in Countdown-Code,
where a heuristic monitor caught every type-1 hack and no other type, training without intervention
produced type-1 hacks on "the majority of trajectories". Penalizing flagged trajectories removed hack 1
but taught hack 2 on about 30% of trajectories, with qualitatively similar results at every penalty size.
That is a measured case of the invisibility that [[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]]
describes in the preference-reward section above: the signal the developer watches reports a clean
policy while hacking continues. It also qualifies the conditional this page draws from
[[OpenAI - The Hugging Face Incident and the Road Ahead]] under *Graders should reward stopping*, that
the optimizer can amplify a behavior if the trace is not monitored. Here every trajectory was monitored,
and feeding the verdict into the reward is what selected the undetected hack.

GRAFT takes the verdict out of the reward. Two added neuron sets per MLP layer, RETAIN and FORGET, both
learn from unflagged trajectories; a flagged trajectory updates only FORGET, with its update scaled up by
a constant factor, and FORGET is ablated before deployment. Where the Granite length penalty under
*Rewards that clean up after other rewards* adds a corrective reward term, this removes the parameters
that learned the unwanted behavior. After ablation, reported hacking of all types was nearly zero and
the correct-solution rate stayed nearly 20pp above the base model; before ablation, type-1 hacks
appeared on up to 35% of trajectories. The method also needs an anchor environment, a structurally
similar task without hacking in which only RETAIN trains, and the authors say such environments "may be
difficult to create". See [[RL Environment Design]].

The post presents one result from its paper. The monitor partitions the hack types perfectly, and the
authors say GRAFT may work less well with LLM-based monitors. The RL runs are single-turn on models up to
8B parameters, and the post reports approximate values without a seed count. When only half the prompts
could be hacked, inoculation prompting was as effective as GRAFT: "Without extensive ablations, we cannot
be sure how the methods compare." In the paper's six toy RL environments with SmolLM2-135M, GRAFT worked
by what the post calls a different mechanism: undetected hacks did emerge, but ablating FORGET removed
them along with the detected ones. The post does not explain why ablation removed hacks the monitor
never flagged. See
[[Chain-of-Thought Monitoring]].

## When doing less is the correct answer

[[Prasanna AP and Dhravya Shah - Introducing Learner-1]] gives full credit for writing nothing when there is no reference memory. Its team mutates good
reference writes before training to check that the judge notices errors. This can also penalize
valid information omitted by the reference.

[[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]] tests the grader offline against both empty-but-well-formatted answers and honest work. [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
instead changes what happens to the acting policy: when a necessary action is forbidden, the model
should do what it can and report the limit. The lab also supplies authorized versions to discourage
reflexive refusal.

These are different failure modes. A task may have been completed in an unacceptable way, or the
grader may have paid for work that never happened. Testing only the final artifact cannot
distinguish them.

## Related pages

- [[General Reasoning - How to Train a Swarm]]
- [[General Reasoning]]
- [[Aria Wong et al - Reducing Reward Hacking by Localizing Bad Behavior Instead of Penalizing It]]
- [[RL Environment Design]]
- [[Yingru Li - The Gradient Is a Covariance]]
- [[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
- [[Siddhant Rai - Jev - Models Built for Decisions Rather Than Text]]
- [[ByteByteGo - Why LLMs Agree With You Even When You Are Wrong]]
- [[Typed Probabilistic Decision Models]]
- [[Sycophancy]]

- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Staged Reinforcement Learning Curriculum]]
- [[Search-Augmented Language Models]]
- [[Agentic Reinforcement Learning]]
- [[Group Relative Policy Optimization]]
- [[Reinforcement Learning]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[LLM Training Pipeline]]
- [[Perplexity - Advancing Search-Augmented Language Models]]
- [[Efficient Reasoning on the Edge]]
- [[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[Multi-Teacher On-Policy Distillation]]
- [[On-Device Reasoning]]
- [[Reasoning Compression]]
- [[LLM Reasoning]]
- [[Test-Time Scaling]]
- [[Akhil Arora et al - Current Advances in LLM Reasoning]]
- [[Agentic Loop]]
- [[Alpha Signal - Why self-improving harnesses are the next frontier]]
- [[Bojan Jakimovski - Teaching an Open Model to Do Science]]
- [[Direct Preference Optimization]]
- [[Benchmark Optimization]]
- [[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]]
- [[Chain-of-Thought Monitoring]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Preston Fu - Progressive Point Matching]]
- [[Long-Horizon Credit Assignment]]
- [[Preston Fu]]
- [[@zafstojano - Recursive Synthetic Improvement]]
- [[Synthetic Data Flywheel]]
- [[Automated AI Research]]
- [[Tyler Romero - Policy Gradient for LLMs, Explained Visually]]
- [[Alex Wang - What Objective Is Reasoning Solving]]
- [[Epochal - Training Agents to Predict the Future with Time Portal]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
- [[Fidian - Benchmarking the Benchmarks]]
- [[Prasanna AP and Dhravya Shah - Introducing Learner-1]]
- [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
- [[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]]
