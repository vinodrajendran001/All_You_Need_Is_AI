---
type: concept
created: 2026-09-11
updated: 2026-12-31
tags:
  - concept
  - training
  - synthetic-data
source_ids:
  - src-2026-09-09-zafstojano-recursive-synthetic-improvement
  - src-2026-10-15-potter-how-to-train-your-robot
  - src-2026-10-21-baselabs-mammoth-elephant
  - src-2026-10-28-sick-on-policy-self-training
  - src-2026-10-27-behrouz-mirrokni-sleep-framework
  - src-2026-11-03-astwei-teaching-qwen-why
  - src-2026-10-30-figma-fluent-editing-model
  - src-2026-11-30-commbank-sharp-decisions
  - src-2026-12-17-meta-anonymizing-unstructured-data
  - src-2026-12-29-saucer-counterfactual-robot-data
status: active
---

# Synthetic Data Flywheel

## Definition

The loop in which a human-generated artifact in the training stack is replaced by a model-generated one,
which trains better models, which generate better artifacts.
[[@zafstojano - Recursive Synthetic Improvement]] proposes this as the literal content of "recursive
self-improvement" in current practice — the acronym "might as well stand for **Recursive Synthetic
Improvement**" — and identifies **five parts of the stack that have each flipped**: the **Judge**, the
**Corpus**, the **Teacher**, the **Curriculum**, and the **Environment**.

The reframing matters because it makes the claim checkable. Each of the five can be independently
examined for whether the human has actually been removed, and each sits at a different point on that arc.

## Why it matters

It reinterprets [[Recursive Self-Improvement]] as something less dramatic and more measurable than a
model rewriting its own weights. The recursion runs through **artifacts** — labels, corpora, teachers,
task distributions, environments — and each stage has published evidence and published limits.

It also identifies where the binding constraint has moved. **GLM-5.3 is a controlled experiment by
accident**: the same base, the same architecture, the same total and activated parameters as GLM-5.2,
with one month of scaling long-horizon environments and RL, and gains that are "not marginal." Jie Tang's
gloss is that "the dials do not have to be turned together." Set against Noam Shazeer's older
formulation — **"FLOPs were intelligence; parameters were knowledge"** — this is the clearest available
evidence that [[RL Environment Design]] is now the scaling axis rather than parameter count.

## Current synthesis

### The Judge

InstructGPT's three phases → Constitutional AI and RLAIF → LLM-as-a-judge. The threshold result is Zheng
et al. (2023): **GPT-4 agreeing with human raters at roughly 80%, about equal to inter-human agreement**
— past which paying for human preference labels became optional for most purposes. Kimi K2 folded the
judge back into the policy as its own rubric-guided critic. The residual human-preference layer became a
business: Chatbot Arena's commercial arm reached **$100M ARR eight months after launch on a $150M Series
A**. See [[LLM-as-a-Judge]].

### The Corpus

**Filtering discards ~98% of the web.** Common Crawl exceeds 10 PB; DCLM keeps about **3.8T tokens of
240T extracted**, of which only ~1T are unique. Model-based filtering replaced heuristics: FineWeb-Edu
labelled ~500k documents with Llama-3-70B-Instruct, trained a classifier on those labels, and cut **15T
tokens to 1.3T**.

**Synthetic pretraining data works.** TinyStories trained sub-10M-parameter models on generated
children's stories; "Textbooks Are All You Need" took **phi-1 from 29% to 51% on HumanEval**,
outperforming baselines 10× its size.

**Collapse requires replacement, not addition.** Gerstgrasser et al. (2024) showed that *accumulating*
synthetic data alongside real data avoids the collapse that *replacing* real data causes — the finding
the whole corpus programme depends on.

**Rephrasing gives speedups without new information, and the mechanism is now understood.** WRAP
rephrases C4 in four styles mixed 1:1 with real data for **up to 3× training speedup**; Nemotron-CC
reaches **6.3T tokens (4.4T real unique + 1.9T synthetic)**. **BeyondWeb converges 2.7× faster than
Nemotron-Synth, and its gains come from per-token information density rather than the generator's
knowledge — rephraser size barely matters past 3B.** FinePhrase ran **333 train-and-evaluate experiments
over 90 rephrasing configurations** to establish this. The alternative is capped: Muennighoff et al.
(2023) put diminishing returns on repeating real pretraining data at about **4 epochs**.

### The Teacher

The survey pairs off-policy distillation with **mode-covering forward KL** and on-policy
distillation with **mode-seeking reverse KL**. These are common combinations, not definitions:
the trajectory-sampling policy and distribution-matching objective are separate choices.
The 2023 cohort established how cheap it is: Self-Instruct bootstrapped ~82k
instances from **175 seed tasks**; **Alpaca** produced 52k pairs for ~$500 of API calls plus ~$100 of
compute in three hours on 8×A100; **Vicuna** reached "~90% of ChatGPT quality" on 70k ShareGPT
conversations for **$300**; Orca used ~5M ChatGPT traces plus 1M from GPT-4.

**DeepSeek R1's distills are the most-used artifacts of the trend** — six sizes from ~800k samples
(~600k rejection-sampled reasoning, 200k non-reasoning), with **the 1.5B and 7B distills alone downloaded
over 35M times as of September 2026**.

**OpenThoughts3 (1000+ controlled experiments) produced three counterintuitive results**: sampling
multiple answers per question gives ≥16× the data *and* better results; **QwQ-32B is a stronger teacher
than DeepSeek-R1 despite being the weaker model**; difficulty filtering helps but **answer filtering does
not**. The middle finding breaks the assumption that distillation quality is bounded by teacher
capability. At the extreme of data efficiency, **s1 matched o1-preview from 1,000 curated questions**.

Distillation is now a line item in frontier pipelines: Qwen 3's distillation pipeline cost **10% of the
GPU compute** of the full multi-stage pipeline and performed better; Nemotron 3 Ultra trained **10+
domain-specialised teachers** consolidated via MOPD; MAI-Thinking-1 trained three. OPSD and SDPO use the
model as its own teacher with privileged information. See [[Knowledge Distillation]] and
[[Multi-Teacher On-Policy Distillation]].

### The Curriculum

Schmidhuber (2002) → AlphaGo and AlphaGo Zero → GANs → STaR → Self-Rewarding LMs → SPIN. **Absolute Zero**
is the current form: a proposer and solver in self-play, the proposer rewarded for *learnability*,
covering abduction, deduction and induction, and **anchored in a code interpreter** so the self-play
cannot drift away from ground truth. PopuLoRA evolves a population of student and teacher LoRAs paired by
TrueSkill.

### The Environment

The SWE-bench lineage automates progressively more of environment construction: SWE-bench (12 Python
repos) → SWE-bench Verified → SWE-rebench (install recipes derived from error logs) → SWE-smith (build
the environment first, then synthesise bugs by AST mutation, LM rewrite, or undoing a PR) → BugPilot (let
an agent break things by accident). **Terminal-Bench is not saturating**: 89 curated hard tasks at v2.0,
now in its fourth iteration with **top SOTA models under 60%**.

Frontier labs now synthesise tool environments rather than integrating real ones: **Kimi K2** combined
**3000+ real MCP tools with synthesised schemas** and τ-bench-style simulated users; **Kimi K3** built an
evolving hierarchical knowledge graph plus mock Slack, Gmail, Notion and Canvas preserving core semantics
without the external API burden. FunReason-MT composes tools into a DAG.

**The market repriced accordingly.** Anthropic leadership have reportedly discussed spending **over $1B
on environments in a single year**; Meta's 49% stake in Scale AI (June 2025) pushed labs to alternatives;
entrants include Deeptune (acquired by Mercor, July 2026), Turing, Fleet, Vmax, Bespoke Labs and
Mechanize, with Prime Intellect open-sourcing through the Environments Hub. **Mercor is dominant at
roughly $2B gross annualised run rate.**

**Jason Wei's Verifier's law** governs what gets built at all: "The ease of training AI to solve a task is
proportional to how verifiable the task is." And reward hacking is the recurring practical failure — in
*Training to Paint with Code*, an elaborate multi-criterion reward collapsed to "the same flat clip-art
flower with five rounded petals" because the judge's criteria were highly correlated and the length term
saturated; the shipped reward was much simpler. See [[Reward Design for RL]].

### The distillation dispute

Anthropic accused Moonshot of exfiltrating **3.4 million exchanges**. Separately, Panfilov et al.
disclosed *Stealing Reasoning Traces from Proprietary LLM APIs*: encrypted traces are interchangeable
across sessions, users and models within a provider's ecosystem, so passing a strong model's trace to a
weaker one makes it repeat the hidden reasoning verbatim. Evidence that Kimi K3 was prefilled with
decoded Opus 4.8 reasoning is **suggestive but explicitly inconclusive** — a stylistic shift. The
counter-argument is that RL does not distil: RL's Razor (SFT forgets more than RL), *Retaining by Doing*,
and *SFT Memorizes, RL Generalizes* all point the same way, and Nathan Lambert's formulation closes it —
**"One does not simply 'distill' RL environments, infrastructure to run them at scale, or algorithms to
mix them together effectively."**

## Robotics: a deployment flywheel and simulator-bounded synthesis

[[Brian Potter - How to Train Your Robot]] shows that "flywheel" means something else in robotics.
The robotics data flywheel is a **deployment** loop — robots doing real work generate data that
trains better models, which leads to more deployments — rather than a human-generated artifact being
replaced by a model-generated one. Potter calls Physical Intelligence's chocolate-factory experiment
a proto-flywheel and names two brakes: very few AI-controlled robots do real work yet, and real-world
data is extremely repetitive.

The synthetic loop exists in robotics too, in a different form from the five stages above. NVIDIA's
Isaac GR00T tooling is cited for turning teleoperation demonstrations into many similar synthetic
examples, and simulation with domain randomization generates experience directly. Both are capped by
the generator's fidelity: simulated data is only as accurate as the simulation, which is why Potter
finds it effective for locomotion and much weaker for deformable manipulation. The parallel to this
page is the vault's, not Potter's. Rephrasing raises information density without adding knowledge;
synthetic augmentation multiplies examples without adding physics the simulator lacks. The capture
reports no performance figures for synthetic augmentation. See [[Robot Training Data]].

## A decision-model data loop measures repairs, not just scale

[[Base Labs - Mammoth-1 and Elephant-1 Decision Models]] describes a **6.21M-example**
mixture combining public labels and synthetic decision tasks. New synthetic sources pass
deterministic or panel labeling, option shuffling, ambiguity rejection, overlap removal,
an independent agent's shortcut review, and a **240-step** training pilot. Human-vote
public data retains its original labels rather than being relabeled by the panel.

In the authors' 9B public-suite history, Mix 4 to Mix 5 grows **4.19M to 4.35M rows** while
the score rises **66.0 to 71.5**. That roughly 4% row increase accompanies source repair
and abstention training, so it is not an ablation proving cleaning alone causes the gain.
Earlier Mix 2 also changes attention; the whole trajectory cannot be read as a pure
data-scaling curve. These public v0.3 scores excluding HLE differ from the release's private
v0.4 leaderboard.

The loop supplies useful quality-control machinery without establishing autonomous
compounding. End-to-end automation remains proposed, and claimed zero contamination is
self-reported. Repeatedly selecting data based on benchmark weaknesses can overfit task
families even after exact overlap is removed. The vault therefore gains a concrete
artifact-improvement loop, not proof that its own judges and evaluators improve indefinitely.

## Targeted rare-class synthesis beat more synthesis

[[CommBank - Teaching Small Models to Make Sharp Decisions]] gives a measured case where synthetic
data helped because it was aimed at one gap. Production-mirrored labels left *unsupported* claims
"the rarest" class. The team took real retrieved evidence, wrote new answers designed to be
unsupported, had "an independent model" confirm the label, kept the test set entirely real, and
repeated "until improvements stopped". On Gemma 4 E2B, synthetic data "added about 0.24" macro F1
over real-data training, "more than twice the 0.09" real data added over the base. More did not
help: a corpus of **4,767** synthetic examples scored **0.54** at its best epoch against **0.58** for
**1,960**. The authors' lesson is "boosting the class that was underrepresented, not generating more
data overall". Limits: one small, imbalanced test set (**307** examples), model-checked synthetic
labels, and the two corpora may differ in more than size. The post also calls the targeted class
both "partially unsupported" and "unsupported". The judge this trained is on [[LLM-as-a-Judge]].

## Student-conditioned curricula improve without making consistency into truth

[[Leon Sick et al - On-Policy Self-Training]] couples the Teacher and Curriculum stages.
An EMA teacher or frozen initial model generates questions and privileged answer/rationale
context from hand-chosen coarse topics. Fresh-context and paraphrase checks retain consistent
answers; student rollouts discard questions already answered in full agreement. The student
then learns on its own trajectories from the privileged teacher's dense distributions.
The generator is not the student, even though student behavior controls retention.

The filters help in the reported no-thinking E2B MMLU ablation: **42.7** without verification,
**45.4** with it, and **47.7** with the consensus gate too. But consistent misconceptions
can survive, and iterations peak at **47.7 after seven rounds**, falling to **46.2 after
twelve or twenty**. This is bounded evidence for a useful generated curriculum, not an
indefinitely compounding source of new truth. Visual OPST also requires unlabeled OpenImages
V4 images; label-free does not mean no external inputs.

## Dreaming adds another selection rule, not an independent source of ground truth

[[Ali Behrouz and Vahab Mirrokni - The Sleep Framework]] generates synthetic material by
randomly activating experts, selects samples using gradients, and fine-tunes/refines from
them. Its wake/sleep schedule separately consolidates fast memory into slower parameters.
That gives internally generated data a defined job in the update loop, while keeping the
architecture and training rules human designed.

The distinction from an interpreter-anchored curriculum matters. A consistency gate or a
gradient-based selection rule is not an external correctness oracle. The sleep blog's bounded
retention results and OPST's mixed out-of-domain retention should travel with claims about
these loops rather than disappearing behind the word self-improvement.

## Critique wording can leak into downstream behavior

[[astwei et al - Teaching Qwen Why]] splits Anthropic's six-step difficult-advice pipeline into nine
prompts covering principles, themes, scenarios, and a draft, critique, and rewrite for both prompt
and response; only the final system prompt, user prompt, and rewritten response are trained on. The
first response critique asked for "less telling the user what to do, and more asking the user
questions." Claude Sonnet 5 took this much more literally than GPT-5.6 Terra, often ending responses
by handing the decision back to the user, and models trained on those responses became reluctant to
make tool calls in the agentic evaluations. The fix was a revised critique asking the teacher to
explain the considerations the user should weigh. Volume behaved differently by format: stories
generated by GPT-5.4 nano stopped improving after about **3M** tokens even as test loss kept
falling, while difficult advice kept improving up to the largest size tried, about **4M** tokens.
See [[Knowledge Distillation]] for the teacher effect.

## A product team's teacher-and-verifier pipeline, then a move to RL

[[Josh Clemm - How We're Training a Figma-Fluent Editing Model]] is a compact teacher-and-verifier
instance outside a frontier lab. Each example pairs a starting design in Figma's native file format,
a generated synthetic edit request, and a successful edit. Larger teacher models attempt the edits;
deterministic validators and visual model judges filter them; the pipeline "could self-heal and
revise an edit using evaluator feedback". An earlier **Llama 3.3 70B** model trained on **more than
250,000 examples** is described as competitive with top models at the time, without numbers.

The post also marks where the loop stopped being enough. Imitation came "at the cost of loss of
generalization" and was "less sample efficient", so Figma is adding RL with design environments,
reward-model shaping, and expert-written criteria. This is a first-party, partly promotional account
with no eval sizes or judge-agreement figures.

## Synthetic substitution as a privacy dial, priced in fidelity

[[Paul Rotilie and Sergey Volnov - A Framework for Anonymizing Unstructured Data]] uses synthetic
data for privacy rather than scale. [[Meta]] replaces identifying spans in user text with synthetic
values and deletes the mapping "so that the replacement can't be reversed". Replacements are
checked for context preservation ("a Lagos address stays Lagos-shaped"), semantic consistency,
factuality and coherence. Its three-tier table puts a price on going further:

| Tier | Data quality impact | Compute cost |
|---|---|---|
| Direct identifier removal | small | medium |
| Span-level anonymization | medium | high |
| Fully synthetic data | high: "large distribution shifts" | very high |

The full-synthetic tier is for the most sensitive data, where "Meta cannot and does not access
the original content". It names the same distribution-shift risk this page tracks for generated
corpora. The quality ratings are Meta's qualitative labels, not measurements.

## Let the current policy choose what to vary

[[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]] compares predicted actions for an original frame and a version changed only in an ostensibly
irrelevant way. Large changes in the predicted action identify candidates for fine-tuning. Keeping
the demonstrated action fixed makes this a way to extend visual coverage, not to learn an unseen
manoeuvre.

The control is informative: twenty random variants already lifted the hardest simulated condition
from 5% to 58%, and drift-based selection reached 70%. The author also caught distractors
intersecting the target object. A synthetic change that alters the task invalidates the old label.

## Open questions

- The survey documents five automated stages but never establishes that the loop **compounds**. Better
  judges improving corpora improving teachers is asserted by arrangement, not measured.
- The author's own closing caveat is the strongest objection to the framing: the apparent exponential "is
  mostly an artifact of just how little these labs disclose."
- Collapse is avoided by accumulating rather than replacing — but Nemotron-CC is already ~30% synthetic
  and the 4-epoch repetition ceiling limits how far real data can be stretched. The two constraints are
  never put together.
- If BeyondWeb's gains come from information density rather than generator knowledge, there should be a
  ceiling on rephrasing once density saturates. Nobody has located it.
- QwQ-32B being a better teacher than DeepSeek-R1 is unexplained. Whatever makes a good teacher is not
  capability, and is not characterised.
- Private evals are reportedly "basically dead" (Florian Brand), which removes the measurement apparatus
  the flywheel would need to verify its own progress.

## Related pages

- [[Leon Sick et al - On-Policy Self-Training]]
- [[Ali Behrouz and Vahab Mirrokni - The Sleep Framework]]
- [[Continual Learning for Agents]]
- [[Base Labs - Mammoth-1 and Elephant-1 Decision Models]]
- [[Recursive Self-Improvement]]
- [[Knowledge Distillation]]
- [[Multi-Teacher On-Policy Distillation]]
- [[RL Environment Design]]
- [[LLM-as-a-Judge]]
- [[LLM Training Pipeline]]
- [[Reward Design for RL]]
- [[Reinforcement Learning]]
- [[Automated AI Research]]
- [[Benchmark Optimization]]
- [[Model Factory]]
- [[@zafstojano - Recursive Synthetic Improvement]]
- [[Brian Potter - How to Train Your Robot]]
- [[Robot Training Data]]
- [[World Models]]
- [[astwei et al - Teaching Qwen Why]]
- [[Josh Clemm - How We're Training a Figma-Fluent Editing Model]]
- [[Figma]]
- [[CommBank - Teaching Small Models to Make Sharp Decisions]]
- [[Paul Rotilie and Sergey Volnov - A Framework for Anonymizing Unstructured Data]]
- [[Meta]]
- [[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]]
