---
type: concept
created: 2026-06-17
updated: 2026-12-18
tags:
  - concept
  - post-training
  - distillation
  - reinforcement-learning
  - frontier-models
source_ids:
  - src-2026-06-17-nathan-lambert-frontier-post-training-recipe-review
  - src-2026-07-02-alyona-vert-ai-concepts-2026
  - src-2026-07-02-arora-llm-reasoning-advances
  - src-2026-09-09-zafstojano-recursive-synthetic-improvement
  - src-2026-10-15-li-gradient-is-covariance
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-12-01-shashank-shekhar-post-training-systems
  - src-2026-12-15-baselabs-nibbling
status: active
---

# Multi-Teacher On-Policy Distillation

## Definition

Multi-Teacher On-Policy Distillation (MOPD) is a frontier post-training pattern where a general student model samples its own trajectories, each trajectory is routed to a relevant domain-specialist teacher, and the student is trained to match the teacher's token distribution (often via reverse KL) while remaining inside an RL-style on-policy training loop.

## Why it matters

MOPD is one of the clearest 2026 signs that frontier post-training has moved beyond a single SFT -> preference -> RL recipe. It decomposes capability building into domain-specialist teachers, then consolidates those capabilities into one deployable general model. This is both a technical pattern and an organizational scaling pattern.

## Current synthesis

[[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]] frames MOPD as the new recipe shape emerging across MiMo Flash V2, DeepSeek V4, and Nemotron 3 Ultra:

1. Train multiple domain-specialist teachers. Each teacher may have its own SFT, RLVR, agentic RL, safety RL, or code/math recipe.
2. Train one general student by sampling from the student's own policy, not just replaying fixed teacher traces.
3. Route each rollout to the relevant teacher.
4. Apply a token-level distillation loss, often reverse KL to the teacher output distribution, and optionally combine it with other RL losses such as verifiable rewards.

## Why it emerged

- **Mixed-domain RL is conflict-prone.** Math, code, agentic tool use, safety, and general chat can trade off when optimized inside one monolithic RL run.
- **Specialists are organizationally scalable.** Separate teams can improve domain teachers in parallel, then a consolidation stage merges them.
- **On-policy distillation matured.** The RLVR renaissance made labs better at running on-policy loops and combining distillation with RL-style objectives.
- **Frontier post-training became industrial.** The source repeatedly emphasizes that recipe complexity now maps onto organizational capacity: modern post-training is partly "wrangling an org chart."

## Relationship to other post-training stages

- Compared with **SFT**, MOPD is not just imitation of fixed demonstrations. The student samples its own trajectories, so the supervision is on-policy.
- Compared with **DPO**, MOPD does not rely on chosen/rejected pairs. It transfers full teacher distributions token by token.
- Compared with **RLVR**, MOPD can be combined with verifiable rewards, but its supervision comes from specialist teachers rather than only scalar correctness signals.
- Compared with **trace distillation SFT**, MOPD avoids some off-policy mismatch by training on the current student's rollouts.
- Compared with **on-policy self-distillation** (OPSD / SDFT / SDPO), highlighted as a 2026 direction by [[Alyona Vert - AI Concepts and Techniques in 2026]], MOPD uses *external* domain teachers while self-distillation makes the *same* model its own teacher — learning from its own improved answer (one that had access to a solution, demo, or richer feedback) versus an uninformed one. Both share the on-policy insight that supervision should come from the student's own trajectories; they differ on where the stronger signal originates.

## Failure modes and open problems

- **Teacher/student mismatch:** Nemotron 3 Ultra reports that teachers trained with substantially different pipelines cannot be naively combined; the student's rollouts may be out-of-distribution for the teacher.
- **Cross-teacher alignment:** if teachers learn incompatible reasoning styles, the student receives inconsistent distributional targets.
- **Consolidation schedule:** one open question is whether to use final converged teachers or gradually distill from intermediate checkpoints as teachers improve.
- **Magnitude of benefit:** the source treats the relative gain of MOPD versus trace-distillation SFT as still unclear.
- **Transparency:** even when a frontier lab publishes a recipe, the recipe may be too complex to reproduce without the org chart, teacher checkpoints, data mixtures, and implementation details.

## Merging distillation with RL

[[Akhil Arora et al - Current Advances in LLM Reasoning]] shows the 2026 frontier collapsing the SFT-distillation and RL stages into one. Where classic distillation transfers a teacher's traces by pure SFT (DeepSeek-R1 distills ~85–90% of capability into 1.5–70B students; s1 shows 1,000 curated traces can beat o1-preview), newer methods run **KD + RL simultaneously** — the teacher provides the *what* (correct reasoning patterns) while RL discovers the *how* (new strategies beyond the teacher). **RL-aware KD** further weights tokens by reasoning importance so critical steps get more distillation signal than filler, cutting training time ~40% versus a sequential SFT→RL pipeline. This is MOPD's on-policy-consolidation idea pushed one step further: consolidation and exploration in a single loop.

## Domain-specialised teacher fleets are now standard, and the cost argument is settled

[[@zafstojano - Recursive Synthetic Improvement]] places multi-teacher distillation in a wider pattern and supplies the numbers that
justify it.

**Nemotron 3 Ultra trained 10+ domain-specialised teachers**, consolidated via **MOPD**; MAI-Thinking-1
trained three domain specialists on the same logic. The economic argument is settled by **Qwen 3**, whose
distillation pipeline cost **only 10% of the GPU compute** of the full multi-stage pipeline and performed
better — so a teacher fleet is not a compromise for teams that cannot afford full training, it is the
cheaper path to a better result.

**The teacher-selection assumption is wrong, though.** OpenThoughts3, across 1000+ controlled experiments,
found **QwQ-32B to be a stronger teacher than DeepSeek-R1 despite being the weaker model**. If capability
does not predict teaching quality, assembling a teacher fleet by picking the best available model per
domain is not obviously the right selection rule, and no alternative rule is known.

Two further findings from the same work bear on curation: sampling **multiple answers per question** gives
≥16× the data and better results, and **difficulty filtering helps while answer filtering does not**.

Related self-teaching variants: **OPSD** and **SDPO** use the model as its own teacher with privileged
information — the teacher fleet collapsed to one model with extra context. See
[[Synthetic Data Flywheel]].

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] gives a second, secondary description of the
Nemotron 3 Ultra recipe (550 billion total, 55 billion active parameters): the model "generates its own
attempts and receives guidance from multiple domain-specialized teacher models", and on-policy means
learning from attempts the current student generates. It presents the technique as a new addition in
Ultra but gives no teacher count, domains, or ablation, so it corroborates the recipe's shape, not the
10+ teacher figure above.

[[Shashank Shekhar - The State of Post-Training Systems]] calls multi-teacher on-policy distillation
"the frontier recipe" of 2026, "which is how DeepSeek V4, Nemotron 3, and GLM-5 were built after
monolithic RL got too costly". That adds GLM-5 to this page's list without detail.
- **Same pipeline, different scorer.** The student still generates rollouts, but "a frozen teacher
  scores every token with its own logprobs in a single forward pass" and the trainer minimizes
  reverse KL.
- **Infrastructure.** The buffer, weight sync and staleness handling transfer unchanged from RL (see
  [[Agentic Reinforcement Learning]]).
- **Cost.** It relays [[Thinking Machines]]' report of "7 to 10 times fewer gradient steps". It also
  says Qwen3's small models took "roughly a tenth of the GPU-hours of full RL", which corroborates
  the 10% figure above.
- **Why distillation.** The roundtable offered a hypothesis that merging expert weights "might be
  less robust for RL than for SFT", as part of why distillation is preferred.

All of this is secondhand.

## On-policy sampling is also what makes the update analyzable

[[Yingru Li - The Gradient Is a Covariance]] cites Zhang, Mukherjee & Peng (2026) for the claim
that **on-policy distillation** behaves like RL in changing only a small fraction of parameters,
as does SFT on near-policy data. Li's derivation explains the role sampling plays. On the model's
own samples the score has zero mean, so the expected update reduces to a covariance capped by the
Fisher. Off the model's distribution, the same structure returns only if the sampler's **full
next-token distribution** is known and the score is centered under it. Human demonstrations lack
that distribution, which is why Li says SFT cannot be centered.

This supplies a mechanism-level reason for this page's claim that student-sampled rollouts avoid
off-policy mismatch, but it should not be stretched. Li states the theorem for policy-gradient
updates with a learning signal `A`. Whether a given reverse-KL distillation implementation fits
that form depends on how its per-token signal is constructed, which the post does not work
through. The sparsity result for on-policy distillation is a secondhand empirical claim. Whether a teacher-generated trace whose
full next-token distribution was logged could be treated as a centerable "known sampler" is not
addressed.

## An open MOPD run: efficiency transferred, accuracy mostly did not

[[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]] publishes a complete MOPD
recipe on Inkling 2 Small. Three RL teachers were merged with β = 0.2, the teacher's log-probability
of the sampled token only (not top-k), 384 rollouts per update and score centering off. The post's
explanation of why this helps: "With GRPO every token in a rollout gets the same advantage", whereas
in MOPD each token the teacher found more likely than the student gets a positive advantage, even in
a failed attempt. A single student came close to its teachers: at high effort 74.0 against the
teachers' 74.7 (Inkling: 62.0), with 40% fewer output tokens than Inkling. In the knowledge-work
teacher's training, "about 50 updates" of on-policy distillation accounted for most of the held-out
gain. The caution is generalisation. On 15 unseen benchmarks the token savings held but accuracy
gains were "largely erased", so the run does not show that MOPD merges teachers' *capabilities*
beyond their training distribution. The post does not separate whether that loss comes from narrow
tasks, length penalties or MOPD itself. All results are first-party.

## Related pages

- [[Yingru Li - The Gradient Is a Covariance]]
- [[Reinforcement Learning]]

- [[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]]
- [[LLM Training Pipeline]]
- [[Reward Design for RL]]
- [[Direct Preference Optimization]]
- [[Group Relative Policy Optimization]]
- [[Automated AI Research]]
- [[Alyona Vert - AI Concepts and Techniques in 2026]]
- [[LLM Reasoning]]
- [[Akhil Arora et al - Current Advances in LLM Reasoning]]
- [[AI Knowledge Base Overview]]
- [[@zafstojano - Recursive Synthetic Improvement]]
- [[Synthetic Data Flywheel]]
- [[Knowledge Distillation]]
- [[@zafstojano]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
- [[Thinking Machines]]
- [[Agentic Reinforcement Learning]]
- [[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]]
- [[Baseten]]
