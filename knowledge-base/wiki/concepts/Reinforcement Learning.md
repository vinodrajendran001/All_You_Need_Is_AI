---
type: concept
created: 2026-05-08
updated: 2026-12-31
tags:
  - concept
  - reinforcement-learning
  - sequential-decision-making
source_ids:
  - src-2026-05-08-murphy-reinforcement-learning-overview
  - src-2026-04-22-perplexity-search-augmented-lm
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-06-02-dwarkesh-eric-jang-alphago
  - src-2026-06-02-dwarkesh-eric-jang-flashcards
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-07-02-arora-llm-reasoning-advances
  - src-2026-09-10-fu-progressive-point-matching
  - src-2026-09-27-romero-policy-gradient-llms
  - src-2026-10-15-li-gradient-is-covariance
  - src-2026-11-04-general-reasoning-train-swarm
  - src-2026-11-08-alex-wang-reasoning-pathfinding
  - src-2026-12-04-lin-ie-commitment-tuning
  - src-2026-12-16-cai-roberts-malladi-end-to-end-scaling-laws
  - src-2026-12-31-lukas-schwab-pass-at-k-frontier
status: active
---

# Reinforcement Learning

## Definition

Reinforcement learning is the part of AI concerned with sequential decision making, where an agent improves behavior through interaction, feedback, and optimization over time.

## Why it matters

RL is one of the major domains already represented in the broader vault, and this paper gives the knowledge base its first structured anchor for that domain.

## Current synthesis

- A useful top-level map of RL should span value-based, policy-based, and model-based approaches rather than treating any one of them as the whole field.
- The field also extends into multi-agent RL, offline RL, hierarchical RL, and intrinsic reward.
- LLM training now intersects directly with RL, which makes RL relevant to this vault's LLM focus rather than a separate side topic.
- Perplexity's search-agent pipeline demonstrates a concrete production use of RL for LLMs: [[Group Relative Policy Optimization|GRPO]] with gated reward aggregation, anchored efficiency penalties, and rubric-based rewards. See [[Search-Augmented Language Models]] and [[Reward Design for RL]].
- [[The Pocket - PocketFlow Tutorial Docs]] adds a much more tutorialized RL ladder to this vault: multi-armed bandits, finite MDPs, Monte Carlo methods, temporal-difference learning, policy gradients/PPO, and n-step bootstrapping.
- That collection also sharpens one of this page's open questions: the bridge between classic RL and RL-for-LLMs is not incidental. Policy-gradient methods for alignment sit naturally on top of the same foundations as bandits, value functions, Bellman-style reasoning, and model-free control.
- The Eric Jang sources add AlphaGo/AlphaZero as the clearest concrete example of an alternative RL regime: **search plus self-play** can turn a sparse terminal reward into dense per-state supervision by making the policy imitate the MCTS-improved move distribution at every state. See [[Monte Carlo Tree Search]].
- Those same sources sharpen the contrast with RL for LLMs: token-level policy gradients face a much uglier credit-assignment problem, and MCTS does not transfer cleanly because language has unbounded branching and weak partial-trajectory value models.
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] adds the next RL-for-LLMs branch: [[Agentic Reinforcement Learning]]. Instead of optimizing one prompt-response completion, the policy is trained over multi-turn trajectories with tool calls, observations, environment state, outcome/process rewards, action masks, and asynchronous rollout infrastructure.
- This makes RL for agents look closer to classical sequential decision-making again: the MDP state is not only token context but a joint state of model-visible context plus external environment state.
- [[Akhil Arora et al - Current Advances in LLM Reasoning]] surveys **RLVR (RL with Verifiable Rewards)**, which replaces a learned reward model with checks such as tests or format validators, and [[Group Relative Policy Optimization|GRPO]], which removes PPO's separate critic. Its reported Logic-RL transfer from puzzles to math motivates the creation-versus-amplification debate; reasoning in base models leaves that debate open. The deck's "SFT reproduces, RL discovers" slogan is not proof that SFT cannot generalize, that RL always generalizes, or that verifiable rewards always outperform learned ones. See [[Reward Design for RL]] and [[LLM Reasoning]].
- This page should remain a hub page until narrower RL subtopic pages are added.

## The horizon, not the algorithm, is what breaks outcome-based RL

[[Preston Fu - Progressive Point Matching]] states the scaling limit of outcome-supervised RL precisely: sparse outcome rewards
"produce policy gradients that degrade **exponentially** in signal-to-noise with the task horizon." This
is a property of the reward structure rather than of any particular optimiser, and it is why long-horizon
agentic tasks are hard in a way that is not fixed by more compute.

The regime change is observable. On a near-impossible math dataset, **GRPO could not fill even a single
training batch after 24 hours** — no successful rollouts, no gradient, no learning at any budget. Below
some horizon, outcome RL is merely inefficient; above it, it is inapplicable.

Every partial-credit remedy is an attempt to manufacture signal earlier, and the question that separates
them is bias: does the policy that maximises the shaped reward still maximise the outcome? Learned value
functions, process rewards and self-distillation do not clear that bar. Progressive Point Matching does,
by defining progress over a monotone set-valued state space and then applying **shortcutting** so that any
successful trajectory earns full credit regardless of strategy. See
[[Long-Horizon Credit Assignment]].

## The policy-gradient estimator is the only tractable handle on an un-enumerable objective

[[Tyler Romero - Policy Gradient for LLMs, Explained Visually]] supplies the identity that most of this
page's applied evidence quietly assumes. A completion is `p_theta(y|x) = prod_t p_theta(y_t | x, y_<t)`
and the training objective is the expected reward over prompts and sampled completions. Optimising that
by enumeration is hopeless, a point the source makes with an illustrative count: at a vocabulary of about
150,000 tokens, a 100-token completion has more than 10^500 possibilities. The log-derivative trick
converts the gradient of an expectation into an expectation of a gradient,
`grad J = E[R(y) grad log p_theta(y)]`, and REINFORCE is nothing more than its Monte Carlo estimate,
`(1/N) sum_i R(y_i) grad log p_theta(y_i)` over sampled completions. This is a pedagogical derivation
rather than new empirical work, and its numbers are illustrations rather than measurements.

Two consequences sharpen claims already on this page. First, the sequence score decomposes into a sum of
per-token terms, and the softmax logit gradient is `1 - p_v` for the sampled token and `-p_u` for every
other token — so reinforcing a completion raises the tokens that were actually sampled and lowers each
alternative in proportion to its current probability. A single terminal scalar multiplies that whole sum
uniformly, which is the estimator-level statement of why the Eric Jang sources describe token-level
policy gradients as facing an uglier credit-assignment problem than AlphaGo's per-state MCTS targets: the
identity itself offers no way to prefer one token in a rewarded completion over another. Second, the
exponential signal-to-noise decay recorded above from [[Preston Fu - Progressive Point Matching]] is a
property of this estimator's variance rather than of any optimiser's design, which is consistent with
that source's framing of the limit as belonging to the reward structure.

The identity's guarantees are also conditional in a way production stacks violate. Everything above holds
under on-policy sampling from `p_theta`. Romero warns that inference engines such as vLLM or SGLang may
run at different numerical precision or with stale weights, so the completions a trainer scores were
often drawn from a slightly different distribution and the practical estimator is only approximately the
thing that was derived. The vault records mitigations — truncated importance sampling and bounded worker
staleness, both on [[Group Relative Policy Optimization]] — but the derivation is what explains why those
mitigations are load-bearing rather than cosmetic. See [[Inference Serving Engines]].

## The expected gradient is a covariance, and the Fisher caps it

[[Yingru Li - The Gradient Is a Covariance]] takes Romero's identity one step further, per
parameter. Because the score has zero mean on the model's own samples, the expected update for
parameter `i` is `G_i = Cov(A, score_i)`, and the diagonal Fisher `F_i = Var(score_i)` is the
score's variance. Cauchy–Schwarz then gives `|G_i| <= std(A) · sqrt(F_i)` for any reward.

Li reads this as a necessary condition. "The Fisher says where learning can happen; the reward
decides where it does." A coordinate whose score barely varies on the model's own samples cannot
receive much expected gradient. A coordinate with a large Fisher still receives none if the
reward is indifferent to what it controls.

The post uses this to explain post-training **sparsity**, a separate claim from smallness. Cited
work reports RL changing only **5–30%** of parameters across seven algorithms and ten models, and
a Fisher ranking taken before training that overlaps the top gradient coordinates far above
chance (**47.40%** versus **1%**). Those measurements are secondhand, and the bound concerns the
expected gradient. How an adaptive optimizer turns that gradient into parameter changes is not
addressed in Part 1.

Li also gives a construction for the off-policy problem above. If the sampler's **full next-token
distribution** is known at every prefix, subtracting that sampler's average sensitivity
("score centering") restores the zero mean, and every identity holds with the sampler in place
of the model. Stale models and inference engines that return full log-probabilities supply this;
human demonstrations do not. Two limits remain:

- The centered update is the gradient of a **covariance loss**, not of on-policy expected reward.
- The on-policy proof assumes positive probabilities, so samplers truncated by top-k or top-p
  are covered only by being treated as the off-policy sampler.

## Estimator choices decide which behaviours can emerge

[[General Reasoning - How to Train a Swarm]] makes a practical point from the estimator side: the
same task reward can produce or suppress a behaviour depending on how the advantage is estimated. The
inference-time scaling of reasoning models, where responses lengthen as accuracy rises, "is not
guaranteed" under a naive setup. The post says a standard PPO recipe with **γ<1 and/or λ<1** would
likely not have shown it. In the cited Open-Reasoner-Zero ablation, PPO with **GAE λ = 1** keeps
lengthening its responses, while with **λ = 0.95** response length collapses within about **50 steps**.
The post's reading is that "a biased advantage can collapse reasoning": the wrong hyperparameters can
"excessively penalise reasoning length". On this page's terms, discounting and bootstrapped value
estimates trade variance for bias, and here the bias works against long responses. The trade is not
neutral when the desired behaviour is to keep working longer.

The same post gives the simplest multi-agent form this page has recorded. In RLCR, one **shared policy**
runs every agent in a collective, and one **flat collective advantage** is applied to all of their
tokens. The authors call this a "coarse learning signal": long horizons, shared rewards across agents,
and training across many environments each make credit assignment harder. They also name a structural
gap that per-episode returns cannot fill. A rollout that contributes to a public good for later episodes,
such as a paper or a code library, receives no credit for the benefit. Both points come from a
first-party post whose full paper is still pending. See [[Long-Horizon Credit Assignment]] and
[[Agentic Reinforcement Learning]].

## With a binary reward, RL is amortized search over the model's own samples

[[Alex Wang - What Objective Is Reasoning Solving]] reads Romero's estimator in its simplest setting.
When the reward is 1 for an accepted answer and 0 otherwise, failed samples contribute nothing to
`(1/N) sum_i R(y_i) grad log p_theta(y_i)`. What remains is the fine-tuning gradient on the successful
samples, multiplied by the fraction that succeeded. Wang's statement is that **a REINFORCE step is a
rejection-sampling fine-tuning step on the model's own successful paths, scaled by the current success
rate**. STaR-style rejection sampling and RLVR differ less than their names suggest.

His reading is that RL **amortizes** search. It spends heavy compute finding good paths, then trains
the model to produce them directly so that later queries need fewer samples. A footnote links this to
AlphaZero's tree search, expert iteration, and the simulators that physicists and weather forecasters
distill into networks. This gives a vocabulary for the Eric Jang contrast above. In AlphaGo the
search produces improved targets at every state. In binary-reward RL for LLMs, the only "search" is
sampling, and the only improvement signal is which whole samples succeeded. *That comparison is the
vault's reading, not Wang's.*

Two limits keep this narrow:

- **It does not contradict Li.** Because the score has zero mean, the expected success-only gradient
  equals the covariance form above, so the contrast with failures is present in expectation. The two
  views differ in how they describe a single noisy estimate, not in the expected update.
- **It covers only the simplest recipe.** Wang derives it for plain REINFORCE with a binary reward. He
  does not treat baselines, group normalization, KL terms, or PPO-style clipping, and the capture lost
  his equations. See [[Reward Design for RL]] and [[LLM Reasoning]].

[[Ziyang Jack Cai et al - How to Fit End-to-End Scaling Laws]] measures how RL compute splits between
that search and the learning step. Rollout **search** takes roughly **90%** of RL compute on the
weakest models, which fail almost every prompt, and falls **below half** at the largest scale tested,
because stronger bases solve prompts out of the box. Gradient **learning** compute stays a fixed
fraction of pretraining compute. The practical consequence is that RL budgets set in tokens (the
authors' main sweep used 1% of pretraining tokens) cost very different FLOPs across model sizes; the
authors recommend that future sweeps allocate RL budgets directly in FLOPs. Their joint fits put the
optimal RL share near 15–23% of total compute, though that optimum sits close to the edge of their
sweep. See [[Scaling Laws]].

## One dial between RLVR and likelihood: commitment tuning

[[Chu-Cheng Lin and Eugene Ie - Commitment Tuning]] (Google Research blog) puts RLVR and supervised
likelihood on one axis. Its *J*<sub>Q</sub> losses use the Tsallis q-logarithm: **q = 0** is RLVR,
**q = 1** is the log-likelihood of the correct answer with the reasoning trace as a hidden variable
(the objective SFT lower-bounds). Every q "shares the same gradient direction"; q only scales each
example by its success probability to the power **−q**, which a global learning rate cannot imitate.
At a success probability of **10⁻⁹**, q = 0.75 amplifies the gradient "~5.6 million-fold" and q = 1
"one billion-fold".

*Vault reading:* Wang's identity above says a REINFORCE step is fine-tuning on successful samples
scaled by the success rate. Multiplying by success probability^−1 cancels that scale, consistent with
the post's statement that q = 1 "amounts to SFT on the model's own sampled traces". The post's
single-stage GARL picks an intermediate q. Cold GRPO scored **zero** on FinQA, HotPotQA and MuSiQue;
GARL escaped at **q = 0.75** (Qwen 3 0.6B), **0.85** (Qwen 3 8B) and **0.5–0.75** (Gemma 4 E4B).
Results are first-party, text QA only, mostly single runs. The cold-start comparison with GRPO is on
[[Group Relative Policy Optimization]], and the SFT-then-RL ordering argument on
[[LLM Training Pipeline]].

## Rewarding a set of attempts can trade away first-try accuracy

[[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]] relays a CodeContests comparison in which a pass@k-oriented objective scored 22.6% at one
attempt and 56.3% at 100, against 24.9% and 41.1% for the conventional objective. The ordering
reverses as the sample budget grows.

The training choice therefore depends on whether multiple solutions can actually be checked at
deployment. This is a cited experiment, not a description of the training recipes behind the essay's
separate Terminal-Bench results.

## Open questions

- Which RL branches deserve their own pages first as more sources are ingested?
- How should the vault distinguish classic RL background from modern RL-for-LLMs workflows?
- Which agentic RL subtopics deserve their own pages first: rollout infrastructure, synthetic environments, or stability failures such as echo traps?
- How large is the gap between the derived on-policy estimator and the off-policy one production stacks
  actually run? The vault records mitigations for serving-engine precision drift and stale weights but no
  measurement of the residual bias they leave behind.
- Which applied RL results on this page depend on the on-policy identity holding tightly, and which would
  survive a substantially off-policy estimator? The distinction has never been drawn here.
- Do production RL stacks retain the sampler's full next-token distribution, which score centering
  requires, or only the sampled tokens' log-probabilities? The answer decides whether Li's exact
  off-policy correction is available in practice.
- How closely does a Fisher ranking computed before training predict which parameters an adaptive
  optimizer actually changes? The cited overlap concerns gradient magnitude, not final updates.

## Related pages

- [[Alex Wang - What Objective Is Reasoning Solving]]
- [[General Reasoning - How to Train a Swarm]]
- [[General Reasoning]]
- [[Yingru Li - The Gradient Is a Covariance]]

- [[Kevin Murphy - Reinforcement Learning - An Overview]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[Perplexity - Advancing Search-Augmented Language Models]]
- [[Dwarkesh Patel - Eric Jang - Building AlphaGo from scratch]]
- [[Dwarkesh Patel - Eric Jang Flashcards]]
- [[Perplexity]]
- [[Eric Jang]]
- [[Monte Carlo Tree Search]]
- [[Agentic Reinforcement Learning]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[Search-Augmented Language Models]]
- [[Reward Design for RL]]
- [[LLM Reasoning]]
- [[Test-Time Scaling]]
- [[Akhil Arora et al - Current Advances in LLM Reasoning]]
- [[LLM Training Pipeline]]
- [[AI Knowledge Base Overview]]
- [[2026-05-08 Mathematical Foundations for Reinforcement Learning]]
- [[Preston Fu - Progressive Point Matching]]
- [[Long-Horizon Credit Assignment]]
- [[Group Relative Policy Optimization]]
- [[Preston Fu]]
- [[Tyler Romero - Policy Gradient for LLMs, Explained Visually]]
- [[Inference Serving Engines]]
- [[Chu-Cheng Lin and Eugene Ie - Commitment Tuning]]
- [[Ziyang Jack Cai et al - How to Fit End-to-End Scaling Laws]]
- [[Scaling Laws]]
- [[Lukas Schwab - Pass@k and the Cost-Intelligence Frontier]]
