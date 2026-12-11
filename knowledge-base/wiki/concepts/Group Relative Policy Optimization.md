---
type: concept
created: 2026-05-13
updated: 2026-12-11
tags: [concept, reinforcement-learning, optimization, grpo, llm, training]
source_ids:
  - src-2026-04-22-perplexity-search-augmented-lm
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-06-04-efficient-reasoning-edge
  - src-2026-06-04-dss-grpo-cot-compression
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-07-02-arora-llm-reasoning-advances
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-09-10-fu-progressive-point-matching
  - src-2026-09-27-romero-policy-gradient-llms
  - src-2026-10-15-li-gradient-is-covariance
  - src-2026-08-20-radixark-miles-v0-1
  - src-2026-11-11-nvidia-gr00t-2
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-12-01-shashank-shekhar-post-training-systems
  - src-2026-12-04-lin-ie-commitment-tuning
  - src-2026-12-07-huggingface-harness-adapters-for-all
status: active
---

# Group Relative Policy Optimization

## Definition

Group Relative Policy Optimization (GRPO) is a reinforcement-learning objective that updates a policy by comparing multiple sampled rollouts for the same prompt against one another rather than against a single absolute baseline.

## Why it matters here

In this vault, GRPO first appeared as the optimisation method behind Perplexity's RL stage for search agents. It now also appears in [[Efficient Reasoning on the Edge]] as the optimiser for budget-forced reasoning adapters on mobile hardware. That broader reuse matters because it shows GRPO is not tied to web-search agents specifically; it is a general way to optimise multi-objective LLM behaviour when the reward depends on relative rollout quality inside a sampled group.

## Key mechanics

- Sample a group of candidate trajectories for the same prompt.
- Score each trajectory with a composite reward.
- Convert those scores into relative advantages inside the group, so the policy learns from better-than-peer rollouts.
- Use importance-sampling corrections to reduce training-inference mismatch during optimisation.
- In the Qualcomm paper, apply the same relative-update idea to a different reward shape: binary answer correctness multiplied by a soft budget-compliance term over total response length.
- [[Shorter Thoughts, Same Answers - Difficulty-Scaled Segment-Wise RL for CoT Compression]] shows that GRPO can also be **segmented**: relative advantages need not be computed only for a whole completion. They can be separated across think and answer spans, then routed with token masks so compression pressure does not leak across the boundary.
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] shows how GRPO-style ideas are adapted for [[Agentic Reinforcement Learning]]. Agentic rollouts may contain many environment turns, tool observations, and non-agent tokens, so implementations commonly apply action masks and sometimes normalize advantages across tasks or environments rather than only within one prompt group.
- The same source also clarifies GRPO's limits: PPO and REINFORCE variants remain competitive, and critic-based PPO can be preferred for very long or compacted trajectories with highly variable numbers of trainable traces.
- [[Akhil Arora et al - Current Advances in LLM Reasoning]] gives the crispest statement of *why* GRPO mattered for reasoning: PPO needs **four models** (policy, reward model, critic baseline, and a KL reference); GRPO **drops the critic** and uses the **group mean and standard deviation** as the baseline, keeping the same clipping and a KL penalty to the base model at roughly **half the memory**. That memory saving is what made large-scale RL for reasoning practical.

## Agentic variants and neighboring ideas

- **Task-level advantage normalization** (AgentRL) computes normal GRPO-style trajectory advantages, broadcasts them to agent-generated tokens, then normalizes token-level advantages within a domain/task group so one environment does not dominate the update.
- **Environment Relative Policy Optimization (ERPO)** (AutoForge) keeps the per-question reward mean from GRPO but scales by reward variation across valid trajectories from the same environment.
- **StarPO** (RAGEN) is framed as trajectory-level optimization over state-thinking-action-reward traces and can be implemented with GRPO or PPO.

The broader pattern is that group-relative learning survives in agentic RL, but the "group" often needs to reflect task, environment, or trajectory structure rather than only multiple answers to one static prompt.

## Broader context

The PocketFlow tutorials on policy gradients and RLHF make the surrounding optimization ladder explicit: REINFORCE leads to baselines and actor-critic methods, which in turn lead to PPO-style constrained policy optimization. That broader framing helps place GRPO as one member of a larger family of LLM post-training objectives rather than as an isolated search-agent trick. See [[LLM Training Pipeline]] and [[The Pocket - PocketFlow Tutorial Docs]].

## A production configuration, in full

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] is the first source in this vault to give a
complete GRPO configuration for a shipped model family rather than a description of the method. Three
details are worth carrying.

**The baseline is leave-one-out.** Each response is scored against the mean reward of the *other*
samples drawn for the same prompt, not against the group mean including itself. This keeps the
critic-free property that made GRPO attractive while removing the sample's own contribution to its
own baseline.

**The batch shape is large and shallow.** Granite's RLVR stage pairs **256 prompts with 16 responses
each — a 4,096-example batch consumed in a single optimizer step**. Later stages trade prompt count
for depth as rollouts get longer: the terminal-agent stage drops to 8 prompts × 32 generations
because each rollout spans up to 64 environment turns. Group size stays in the 16–32 range
throughout, which is a useful reference point for how wide a "group" needs to be in practice.

**Asynchrony is embraced, then bounded.** Generation workers sample continuously into a shared buffer
while the trainer pulls batches and streams updated parameters back without pausing them. A refresh
can land mid-rollout, leaving a single trajectory stitched together from two adjacent policy
versions. IBM permits this deliberately — the alternative is rebuilding the KV cache after every
refresh — and controls it with one guardrail: workers may not drift more than **a single update**
behind the trainer. Residual mismatch is absorbed by **truncated importance sampling**, clamping the
train-versus-generation log-probability ratio to a fixed ceiling so a handful of stale tokens cannot
dominate an update. Ratio clip is 0.2 / 0.28.

This is the same staleness problem [[rLLM]] and [[RadixArk - Miles v0.1 Production-Level Post-Training]]
address, converging on the same tool. What Granite adds is the explicit statement that the trade is
made *to keep the KV cache warm* — the cost of preventing staleness is paid in cache rebuilds, which
is a systems reason for an algorithmic compromise.

## The KL coefficient should track the reward type

Granite's stage table shows KL varying from 0 to 0.05 across a single pipeline, and not arbitrarily:
**KL = 0 where the reward is verifiable** (RLVR, and the long-horizon SWE stage), **KL = 0.05 where
it is preference, safety, or a narrow skill graft** (RLHF, the code booster). The logic is that a
verifiable reward cannot be satisfied by drifting alone — if the tests pass, the behavior is taken to be
good, which holds only while the policy cannot alter the tests (see [[Reward Design for RL]]) — while a
preference or safety reward makes drift and reward hacking indistinguishable.

This turns KL from a knob tuned by feel into something derivable from the objective. See
[[Staged Reinforcement Learning Curriculum]] for the full ladder.

## GRPO has a horizon beyond which it does not train slowly — it does not start

[[Preston Fu - Progressive Point Matching]] gives GRPO's limit a mechanism and a threshold. The mechanism: sparse outcome rewards
"produce policy gradients that degrade **exponentially** in signal-to-noise with the task horizon." Since
GRPO's advantage estimate is computed from the spread of outcomes within a group of rollouts, a group in
which nothing succeeds carries no signal at all.

The threshold is observed rather than theorised, and it is stark. On a near-impossible math dataset,
**GRPO could not fill even a single training batch after 24 hours.** That is qualitatively different from
converging slowly — there is no gradient to follow at any compute budget. Progressive Point Matching
trained on the same dataset and beat the next-best method (POPE).

On synthetic tasks composed of independent subtasks, PPM's speedup over GRPO **improves exponentially with
the number of subtasks** — the mirror image of the signal-to-noise decay. The caveat is that independent
subtasks are the best case for a set-valued progress measure, and the exponential claim is not shown to
survive the dependent case.

A separate finding with implications for GRPO training runs generally: **training at 4K context was
comparable to or better than at 8K**, because the 8K policy collapses its output length and guesses early
while the 4K policy is forced to optimise partial progress. A longer training budget can teach a policy to
waste it.

See [[Long-Horizon Credit Assignment]].

## A cold-start failure with no prompts, and an amplified alternative

[[Chu-Cheng Lin and Eugene Ie - Commitment Tuning]] reports the same "does not start" regime at
the level of whole benchmarks. Trained cold on question-answer pairs only (no prompts, no
rationales), plain RLVR with GRPO "never gets off the ground on any of our three models", recording
zero accuracy on FinQA, HotPotQA and MuSiQue. Unprompted Qwen 3 0.6B starts with success probability
**≤ 10⁻⁸** per question, so a group almost never contains a success. The authors' GARL multiplies
each example's gradient by success probability^−q and escapes above a model-specific q threshold.
With q chosen on validation data, GARL beat GRPO that **did** use task prompts and a reshaped reward
on majority vote @16 (**+1.5 to +29.7** points across models) and pass@16 (**+3.6 to +43.6**) "for
every model and benchmark we tried", "although GRPO trains directly on the reward we evaluate with".
This differs from Progressive Point Matching above: PPM densifies the reward, GARL reweights examples
under the same sparse reward. First-party; outside Qwen 3 0.6B the results are single runs, and GARL
also differs from GRPO in more than the amplifier. The commitment axis itself is on
[[Reinforcement Learning]].

## The group mean is the cheapest legal baseline, and "legal" has a precise condition

This page has described the group-relative advantage as a memory-saving substitute for PPO's critic,
which is true but leaves open why replacing a learned baseline with an arithmetic mean is permitted at
all. [[Tyler Romero - Policy Gradient for LLMs, Explained Visually]] supplies the missing step. The score
has zero mean on-policy, `E_p[s_yt] = 0`, so for any baseline `b` that does not depend on the sampled
token, `E_p[(R - b) s_yt] = E_p[R s_yt]`. Subtracting a baseline changes the variance of the estimator
and not its expectation. Baseline choice is therefore a variance decision rather than a correctness
decision, and `A_i = R_i - (1/G) sum_j R_j` is simply the cheapest estimate of expected reward obtainable
from a group that has already been sampled. This is a pedagogical derivation, not new empirical work.

The independence condition is worth stating carefully. Romero states it as a baseline that does not
depend on the sampled *token*, then presents the plain group mean as a legal baseline without noting
that it contains the sample's own reward. Reading the condition strictly at the completion level is this
vault's inference, not Romero's, and on that reading Granite's leave-one-out baseline satisfies it
literally while a plain group mean satisfies it only approximately, since the sample's own weight
shrinks but never vanishes as the group grows. Romero does not raise the point, so the tension between
his stated condition and his endorsed estimator is left standing rather than settled here.

The same arithmetic explains the silent-group failure this page attributes to horizon effects, and adds
its mirror image. With four rollouts at a group mean reward of 0.5, advantages are +0.5 and -0.5; a group
in which every completion fails and a group in which every completion succeeds both centre to zero and
contribute no gradient at all. The all-fail case is already recorded here as the mechanism behind GRPO's
inability to fill a batch on near-impossible data. The all-succeed case is the same zero reached from the
other side, and it is pure compute loss on problems the policy has already solved — a cost this page had
not recorded. Romero names REINFORCE, PPO, GRPO, and DAPO as the ladder of refinements this derivation
leads into, characterising the later ones only as additions of clipping, masking, or reweighting on top
of this loss, and the numbers above illustrate the arithmetic rather than reporting measurements.

One caveat carries into every deployment described on this page: the zero-mean identity holds under
on-policy sampling. Inference engines such as vLLM or SGLang may run at different numerical precision or
with stale weights, so the rollouts a GRPO trainer centres and scores are frequently not drawn from the
policy being updated. That is the same mismatch the truncated importance sampling and single-update
staleness bound above are built to absorb, but read as a derivation it says something the systems framing
does not: what degrades under staleness is the unbiasedness of the group-relative advantage itself, and
clipping bounds the damage rather than restoring the identity. See [[Inference Serving Engines]].

## The covariance form states the baseline rule exactly

[[Yingru Li - The Gradient Is a Covariance]] restates the identity behind the previous section per
parameter and per prompt: `G_i = E_x[Cov(r, score_i | x)]`. A baseline `b(x)` that depends only on
the prompt drops out, since `Cov(A - b, score_i) = Cov(A, score_i)`. It changes only `std(A)` and
the noise of the estimate. That sharpens this page's reading of baseline choice as a variance
decision. Li presents his own per-token **Optimal Token Baseline** (ICML 2026) as the
noise-minimizing choice; that is a self-citation the vault has not evaluated.

Li states the condition for a prompt-only baseline and does not discuss GRPO's group statistics.
Extending it to a leave-one-out mean follows by the same argument, because the other samples are
independent of the scored one given the prompt. That extension is the vault's, not Li's. It
agrees with the completion-level reading above: Granite's leave-one-out baseline qualifies, while
a plain group mean, which contains the sample's own reward, stays outside the stated condition.

Two consequences follow:

- **Silent groups have an expectation-level counterpart.** If the reward is constant over the
  model's samples at a prompt, the per-prompt covariance, and so the expected gradient for every
  parameter, is zero. A sampled all-fail or all-succeed group is the finite-sample version, and
  it can also be silent by chance when the true reward is not constant.
- **Dividing by the group standard deviation is not a baseline.** Read as a prompt-level factor,
  it reweights prompts in the expected update rather than only reducing variance. Because it is
  estimated from the same samples, it also inherits the plain group mean's self-inclusion. This
  reading is the vault's inference; Li does not address normalization.

## Real-robot GRPO, from task-level success alone

[[NVIDIA - GR00T 2 - Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation]]
reports GRPO on physical robots. Driven "only by task-level success signals", real-robot RL lifts
three contact-rich tasks from **40–76%** success after supervised post-training to **88–96%** with
what NVIDIA calls "GRPO-induced self-imitation". On fixed-pipe fittings, that variant reaches
**88%**, plain GRPO **86%**, residual RL **76%**, and the supervised policy **66%**. In a
five-insertion agent task, swapping in the RL-trained policy raises full-task success from **12** to
**19** of **20** runs on Ethernet cables and from **2** to **20** of **20** on chargers.

A task-success reward is the sparse, binary case analysed above: a group whose rollouts all fail or
all succeed is silent. On the vault's reading, starting from policies that already succeed 40–76% of
the time keeps most groups mixed; NVIDIA does not discuss this. The page does not say how groups are
formed on hardware, how many rollouts each update uses, how many real trials RL consumed, or what
self-imitation adds beyond a two-point margin on the one task whose per-method numbers are given in
prose. All results are first-party. See [[Robot Training Data]].

## Filtering out silent groups before training starts

[[Hugging Face - Introducing Harness Adapters]] applies the silent-group rule above as a data
filter. "GRPO (group relative policy optimization) scores each attempt against the other attempts at
the same task, so a task where every attempt passes, or every attempt fails, gives no learning
signal." Before training, the base Qwen3.8-27B attempted each task 4 times (8 times for a stratified
sample of six tasks per repository). Of **442** scored tasks it solved **151** every time and
**120** never, and the **171** it solved only sometimes form the qualified set. This is the cheap,
empirical counterpart to the horizon analysis above: instead of changing the objective so that hard
tasks carry signal, as Progressive Point Matching does, it removes tasks whose groups would be
silent at the current policy. On the vault's reading, the cost is that the model never trains on
tasks it cannot yet solve at all, and a task qualified at the start can become all-pass as training
proceeds. The authors ran four short runs on unvalidated, validated, unqualified and qualified sets
to test the filters, but report the results only in charts.

The training loop shows a second interaction with the group mechanics. Using TRL's
`AsyncGRPOTrainer`, which does not wait for every rollout before an optimization step, the authors set
a per-step token budget and found that "the number of groups that fit in a step's token budget more
than doubles as trajectories get shorter". Training correctness stayed roughly flat, which the authors
explain by the model meeting new tasks during training; the gains appear on held-out benchmarks. The
reward is verifier correctness plus a **0.1** tool-efficiency bonus, so two attempts in a group with
the same correctness can still differ in reward by how efficiently they used tools. The evidence is
first-party; the full recipe is on [[Agentic Reinforcement Learning]].

[[Shashank Shekhar - The State of Post-Training Systems]] adds a production cost to silent groups,
and an instance of the drift noted above, where a task qualified at the start becomes all-pass. It
cites a GLM-5 run that "hit 74 percent trainer wait because the curriculum had drifted too easy: 55
percent of groups solved at 100 percent, which means zero advantage and no gradient". Its rule is
that "curriculum difficulty and advantage filtering are throughput knobs, not just data-quality
knobs", and it advises keeping tasks "near a 50 percent solve rate".

The same failure occurs at the bottom of the difficulty range. RLVR on a 1B model for writing GPU
kernels "reportedly failed outright", because scoring zero across 8 or 16 rollouts "gives standard
RL nothing to exploit". The post also says that deleting the critic "halved the trainable memory
relative to PPO".

These figures come from Bay Labs' review and the roundtable, without run-level citations. They agree
with Hugging Face's pre-training filter above, which treats the same problem as a data-quality issue
rather than a throughput one.

## A watch-list for GRPO inside real harnesses

[[Hugging Face - Harness Adapters for All]] turns the silent-group rule into monitoring thresholds
from its own runs (first-party). Filtering tasks the model always or never solved cut zero-advantage
groups from 53.4% (unfiltered coding) and 45.5% (unfiltered hard) to 23.2%, and the run started from
a higher reward (0.60 vs 0.34–0.40). When zero-advantage groups pass "40 to 50%", check whether they
are mostly all-pass or all-fail, "because the two need opposite fixes". In one audit, OpenFGA had 80%
all-correct groups and unfiltered coding 49% all-zero groups, "driven largely by context-cap cutoffs
and broken test environments".

Groups per step are the second signal. At gradient accumulation 8, Hermes and OpenCode averaged 3.2
and 3.1 groups per step, and doubling to 16 lifted the average "2.5 to 3.5x". Length bonuses interact
with all-pass groups: the authors gave 8/8 all-pass groups a flat 1.0 reward "rather than letting easy
tasks drive premature stopping". Several all-zero groups came from harness or environment bugs, not
task difficulty, so a silent group is not always a difficulty signal; the bugs are listed on
[[RL Environment Design]].

## Related pages

- [[Yingru Li - The Gradient Is a Covariance]]

- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Staged Reinforcement Learning Curriculum]]
- [[LLM Training Pipeline]]
- [[Perplexity - Advancing Search-Augmented Language Models]]
- [[Agentic Reinforcement Learning]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[Perplexity]]
- [[Search-Augmented Language Models]]
- [[Efficient Reasoning on the Edge]]
- [[Reward Design for RL]]
- [[On-Device Reasoning]]
- [[Reasoning Compression]]
- [[Reinforcement Learning]]
- [[LLM Reasoning]]
- [[Akhil Arora et al - Current Advances in LLM Reasoning]]
- [[AI Knowledge Base Overview]]
- [[Preston Fu - Progressive Point Matching]]
- [[Long-Horizon Credit Assignment]]
- [[Preston Fu]]
- [[Tyler Romero - Policy Gradient for LLMs, Explained Visually]]
- [[Inference Serving Engines]]
- [[NVIDIA - GR00T 2 - Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation]]
- [[Robot Training Data]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Hugging Face]]
- [[RL Environment Design]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
- [[Chu-Cheng Lin and Eugene Ie - Commitment Tuning]]
- [[Hugging Face - Harness Adapters for All]]
