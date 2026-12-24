---
type: concept
created: 2026-05-18
updated: 2026-12-24
tags:
  - concept
  - llm
  - training
  - alignment
  - post-training
source_ids:
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-05-18-hanfang-pytorch-practice
  - src-2026-06-02-ycombinator-yc-paper-club-inference-diffusion-world-models
  - src-2026-06-02-dwarkesh-reiner-pope-flashcards
  - src-2026-06-03-fareed-khan-train-llm-from-scratch
  - src-2026-06-04-efficient-reasoning-edge
  - src-2026-06-04-progressive-thought-encoding
  - src-2026-06-04-pace-efficient-reasoning
  - src-2026-06-04-extreme-ratio-cot-compression
  - src-2026-06-04-reasoncache
  - src-2026-06-04-difficulty-aware-entropy-regularization
  - src-2026-06-04-conpress
  - src-2026-06-04-dss-grpo-cot-compression
  - src-2026-06-05-dharma-ai-dpo-beyond-chatbots
  - src-2026-06-17-nathan-lambert-frontier-post-training-recipe-review
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-06-23-mayank-pratap-singh-diffusion-visual-breakdown
  - src-2026-06-24-bytebytego-llm-vs-slm
  - src-2026-07-01-anastasiia-alekseeva-parallel-training
  - src-2026-07-02-alyona-vert-ai-concepts-2026
  - src-2026-07-02-arora-llm-reasoning-advances
  - src-2026-07-30-teaching-open-model-science
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-07-29-giles-thomas-gpt2-weights-part-1
  - src-2026-07-31-giles-thomas-gpt2-weights-part-2-bugfix
  - src-2026-07-31-giles-thomas-gpt2-weights-part-3-overtraining
  - src-2026-07-16-bytebytego-rlhf-vs-dpo
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-09-09-zafstojano-recursive-synthetic-improvement
  - src-2026-09-23-bytebytego-model-customization
  - src-2026-10-06-arush-self-modeling-emergent-misalignment
  - src-2026-10-08-bytebytego-netflix-genrec
  - src-2026-10-13-zancato-model-priming
  - src-2026-08-12-bytebytego-knowledge-distillation
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-06-doubleai-llms-redesign-themselves
  - src-2026-11-13-thinking-machines-end-to-end-4-bit-training
  - src-2026-11-23-alphasignal-e-means-rag
  - src-2026-12-04-lin-ie-commitment-tuning
  - src-2026-12-12-sid-black-base-model-reversion
  - src-2026-12-16-cai-roberts-malladi-end-to-end-scaling-laws
  - src-2026-12-17-meta-anonymizing-unstructured-data
  - src-2026-12-18-google-research-model-specializer
  - src-2026-12-21-meister-et-al-in-scaling-we-trust
status: active
---

# LLM Training Pipeline

## Definition

LLM training pipelines combine general pretraining with task-specific adaptation. An assistant
pipeline typically adds supervised instruction tuning and preference optimization; a domain
ranker can instead learn a task head and item embeddings. The objective and deployed output
interface, not a universal sequence of training acronyms, determine the needed stages.

## Why it matters

This is one of the most overloaded topic clusters in modern AI discourse. The PocketFlow tutorials are valuable because they turn a messy pile of acronyms—pretrain, SFT, RLHF, PPO, DPO, LoRA—into one connected map.

## Current synthesis

- **Pretraining** is the foundation. The `pretrain` tutorial presents it as self-supervised next-token prediction over massive unlabeled corpora. The base model learns grammar, world knowledge, and long-range statistical structure by repeatedly minimizing cross-entropy on tokenized text.
- The YC Paper Club presentation on **Pretraining Under Infinite Compute** sharpens one frontier question inside this stage: if the dataset is fixed but compute keeps increasing, how much extra generalization can optimization still extract? That is a useful counterpoint to the usual "just scale data and parameters" story.
- The Reiner Pope flashcards add a deployment-economics perspective to the same stage: once you count **pretraining + RL + inference** together, it can become rational to pretrain far beyond Chinchilla-optimal data scales if heavy downstream RL and long-lived inference dominate lifetime cost.
- [[Ziyang Jack Cai et al - How to Fit End-to-End Scaling Laws]] gives a training-side reason for the same conclusion. Fitting scaling laws to accuracy *after* SFT and RL, rather than to pretraining loss, moves the compute-optimal model **2–3× smaller, on more tokens**. At 10²¹ FLOPs, pretraining loss picks ~3.4B but post-RL accuracy picks ~1.1B; new 998M and 1.6B models beat every 3.4B seed by 6–8 pass@1 points after identical SFT and RL. The same work calls the common RL budget of 1% of pretraining tokens "strongly under-allocated", with the optimal RL share near 15–23% of total compute. The fits stop at 3×10²⁰ FLOPs and the test is at 10²¹, so frontier-scale transfer is untested. See [[Scaling Laws]].
- Pretraining creates a capable but misaligned model: the collection repeatedly describes it as a powerful **text-completion engine** or "statistical parrot." It knows language, but it does not inherently know how to behave like an assistant.
- **Supervised Fine-Tuning (SFT)** is the first post-training correction. The `sft` tutorial shows the crucial engineering trick: convert prompt/response examples into a single chat-formatted sequence, then **mask the loss on user-side tokens** so the model is only penalized on the assistant response.
- Standard SFT fits reference responses, potentially more than one per prompt, without an explicit chosen-versus-rejected comparison. Curating or weighting demonstrations can still encode preferences; absence of a pairwise term is not an inability to learn trade-offs.
- From here the pipeline splits into two main preference-learning branches:
  - **RLHF + PPO**: collect human rankings, train a reward model with a Bradley-Terry / logistic objective, then optimize the policy against that learned reward while constraining drift from the SFT/reference model.
  - **DPO**: use the same style of preference data, but skip the explicit reward-model-then-RL loop and directly adjust the policy through relative likelihoods of chosen versus rejected responses against a reference model. See [[Direct Preference Optimization]] for a full treatment.
- The collection's most durable alignment insight is economic as much as algorithmic: **judging is easier than creating**. Preference data scales better than expert-written ideal responses, which is why reward-modeling, PPO-style RL, and DPO all become attractive after SFT.
- [[Dharma-AI - Direct Preference Optimization Beyond Chatbots]] adds an explicit failure-contrast recipe: use the SFT model's degenerate OCR outputs as rejected completions, paired with outputs selected by an LLM judge. The authors report 59.4% average relative degeneration reduction from SFT across five model families without new human preference annotation. SFT already reduced degeneration in four families; the added DPO result does not prove orthogonal capabilities or a universal ceiling on SFT. The source's loss-granularity explanation is conjectural and internally qualified. See [[Direct Preference Optimization]] for the difference between reference-sequence likelihood and explicit rejection pairs.
- **LoRA** belongs in this pipeline as an efficiency layer rather than a separate learning objective. It changes *how* post-training updates are parameterized by freezing the large base weights and learning a low-rank update, making SFT or preference tuning feasible on smaller hardware budgets.
- [[Efficient Reasoning on the Edge]] adds a deployment-aware post-training recipe for small reasoning models: SFT on high-quality reasoning traces first unlocks explicit reasoning, then GRPO-based RL applies a budget-aware reward to compress those traces, and separate switcher / verifier heads shape how the model behaves at inference time. This is a useful reminder that post-training objectives may target **shorter reasoning and hardware viability**, not only generic helpfulness or preference alignment.
- The same paper also weakens the clean separation between "training" and "deployment." Its Quantization-Aware Modular Reasoning setup trains reasoning adapters directly on top of a quantized base model, suggesting that quantization can be part of the post-training recipe itself rather than only a final export step.
- The newer efficient-reasoning batch makes this even clearer: a growing post-training subfield now optimizes **how much visible reasoning a model emits**. Some approaches use difficulty-aware RL penalties (PACE, CEEH, DSS-GRPO, the Qualcomm paper), some use compressed supervision plus ratio-aware optimisation (Extra-CoT), some exploit self-supervised contextual pressure (ConPress), and some replace long traces with fixed-size vectors or KV caches (Progressive Thought Encoding, ReasonCACHE). See [[Reasoning Compression]].
- [[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]] updates the frontier-level map. The old summary "SFT -> RM -> PPO" is now mostly historical; even "SFT -> DPO -> RLVR" describes open recipes better than the newest frontier ones. The 2026 pattern is many domain-specialist teachers consolidated through [[Multi-Teacher On-Policy Distillation]] or related distillation stages. Post-training is becoming industrial: train specialist math/code/search/safety/agentic teachers, sample from a general student, and use teacher distributions plus RL-style objectives to merge capabilities back into one model.
- The same source reframes DPO's role. DPO appears less central in the latest frontier recipes when the on-policy RL/distillation pipeline is mature, but remains useful for bootstrapping smaller or open recipes where SFT creates rough distributional edges that still need preference cleanup.
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] adds the agentic post-training branch. Here, the rollout is not a single assistant completion but a multi-turn interaction trajectory over tools and environments. That pushes the training pipeline toward asynchronous rollout infrastructure, environment isolation, action masks, step-level trajectories, process/outcome rewards, and variants of GRPO/PPO/REINFORCE adapted to long horizons.
- The policy-gradient material in `rl-policy.md` also helps place RLHF historically. PPO is not a mysterious LLM-only trick; it sits on top of REINFORCE, baselines, actor-critic methods, and KL-regularized policy optimization.
- A good mental model is:
  - **Pretraining** teaches language and latent world structure.
  - **SFT** teaches response format and instruction-following behavior.
  - **Preference optimization** teaches ranking-sensitive behavior under human or learned reward signals.
  - **LoRA / efficiency methods** make those updates cheaper to run.
- [[Han Fang - PyTorch Practice]] is useful here as a lower-level implementation companion: it covers step/exponential/cosine schedulers, warmup-plus-cosine decay, gradient clipping, weight initialization, multi-GPU wrapping, and `eval()`/`no_grad()` inference hygiene—the practical mechanics any real LLM training stack still depends on.
- [[Fareed Khan - Train LLM From Scratch]] adds an end-to-end pretraining implementation path: download shards of The Pile, tokenize them with `tiktoken` `r50k_base`, append `<|endoftext|>` separators, pack tokens into HDF5, train a decoder-only model with AdamW and periodic dev evaluation, then sample from the saved checkpoint. It is a strong code-first bridge between the conceptual pipeline and an actual runnable GPT-style pretraining stack.
- The same repository also contains a separate `sft_rlhf_guide.ipynb`, which signals that the author's mental model of the pipeline extends past base pretraining into post-training stages rather than stopping at next-token prediction.
- [[Mayank Pratap Singh - Diffusion Model Visual Breakdown]] is adjacent rather than central to LLM post-training, but it clarifies the broader generative-model branch already present in PocketFlow's `llm-diffusion` lesson. [[Diffusion Models]] use a supervised denoising objective over noised data rather than next-token prediction, which makes them a useful contrast case for understanding how different generative training objectives shape model behavior.
- [[ByteByteGo - Large Language Models vs Small Language Models]] adds the small-model training recipe. [[Small Language Models]] often compensate for lower parameter count through curated/synthetic data, knowledge distillation from larger teachers, and deliberate overtraining relative to compute-optimal token ratios. This reframes training cost as a lifecycle trade: spend more upfront to reduce inference cost across many requests.
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]] supplies the missing *scaling substrate* under every stage above: pretraining and post-training on trillions of tokens only happen because the training step is spread across many accelerators. See [[Distributed Training Parallelism]] for the full taxonomy (data / tensor / sequence / context / expert / pipeline parallelism, plus FSDP/ZeRO memory sharding) — the reason a >1 TB-of-state model can be trained at all, and why the optimiser state (12 of Adam's 16 bytes/param) is the memory villain the whole pipeline is engineered around.
- [[Alyona Vert - AI Concepts and Techniques in 2026]] signals that the *post-training* half of this map is fragmenting into a modular "beyond-RL" fine-tuning stack: generated adapters (Doc-to-LoRA, Text-to-LoRA), compressed/structured LoRA (LoRA-Squeeze, Kron-LoRA, Mixture of Adapters), gradient-free Evolution Strategies, and on-policy self-distillation (OPSD/SDFT/SDPO). The durable point is *modularity* — capabilities optimised separately and composed — not that RL is going away (see [[Multi-Teacher On-Policy Distillation]]).
- [[Akhil Arora et al - Current Advances in LLM Reasoning]] contrasts imitation of demonstrations with reward-guided exploration and reports Logic-RL transfer from logic puzzles to math. Its slogan "SFT reproduces, RL discovers" is not a generalization theorem: whether RL creates new reasoning or amplifies latent capability remains open, and neither objective guarantees out-of-distribution success. It also covers [[Reward Design for RL|RLVR]] and reports work merging distillation with RL, including KDRL and reasoning-token-weighted distillation, with a roughly 40% training-time reduction claimed against a sequential SFT-to-RL pipeline. These are surveyed results, not a reproduced comparison. See [[LLM Reasoning]].
- [[Bojan Jakimovski - Teaching an Open Model to Do Science]] provides a reproducible open-model post-training recipe for specialized behavior: start with a 26B MoE with 3B active parameters, apply GRPO through LoRA adapters, and train against two verifiable environments rather than a generic chat preference signal. The 21-run program held the model, optimizer, topology, and held-out protocol fixed while varying one bounded hypothesis at a time; the selected run improved held-out Drug Tool from 70.8% to 81.2% and reached 0.863 on BioReason's composite metric. This is a practical example of the pipeline moving from generic capability to domain-specific, auditable tool use.
- [[ByteByteGo - How Big Models Teach Small Models to Be Smart]] separates three distillation surfaces inside the pipeline: teacher outputs, teacher features, and teacher-generated synthetic data. Distillation creates a new student model; later quantization or pruning is a separate deployment step. See [[Knowledge Distillation]].

## A complete published pipeline, end to end

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] is the only source in this vault that walks
one model family's entire pipeline with its hyperparameters attached, which makes it a useful spine
for this page.

**Pre-training** runs ~15T tokens across five phases, each with a distinct data mixture and
learning-rate schedule: phases 1–2 foundational, 3–4 mid-training with progressively higher-quality
data annealing, phase 5 long-context extension. The shape is a gradual shift from broad web-scale
data toward curated sources rather than a single fixed blend.

**SFT** is where the pipeline's character shows. Granite's mixture is ~7.2M samples, roughly 100B
tokens of which only ~65B are trainable, split **31.6% agentic / 68.4% non-agentic**. The quality
control is worth recording as a template:

1. Normalize every source into one format (OpenAI Chat) so conversation structure and tool
   interactions are uniform across datasets and harnesses.
2. Score with LLM judges — GPT-OSS-120B and Gemma 4 — and drop low-scoring samples, hallucinated
   content, and invalid tool interactions.
3. Apply targeted per-dataset heuristics for known noise.
4. Deduplicate locally and globally on SHA-256 hashes over the combined `tools` and `messages`
   fields.

Step 1 is the one most easily underestimated: normalizing to a single chat format is what makes the
later steps expressible at all, since a judge or a dedup hash needs a canonical representation to
operate on.

**A second SFT phase** is applied to the 30B model only, specializing on agentic coding by upsampling
agentic/SWE/coding data while retaining ~16% replay from the original mixture, for ~1 epoch at a
lower learning rate. The replay fraction is the guard against catastrophic forgetting, and 16% is a
concrete reference point for how much is enough.

**Post-training** is not one RL pass but a chain of stages, each an independent GRPO run
warm-starting from the previous checkpoint. That structure is developed on
[[Staged Reinforcement Learning Curriculum]], and the optimizer configuration on
[[Group Relative Policy Optimization]].

One inconsistency to carry: the post says phase 5 extends context to 512K tokens, but the
architecture table lists a sequence length of 131,072 and the long-context results stop at RULER
128K. The likely reading is that 512K was reached in training while the released configuration is
capped at 128K, but the source does not say so.

## Held-out loss is not a complete downstream ranking

A three-part reproduction study — [[Giles Thomas - Why GPT-2 Weights Beat Mine Part 1|Giles Thomas - Why GPT-2 Weights Beat Mine? Part 1]],
[[Giles Thomas - Why GPT-2 Weights Beat Mine Part 2 - Bugfix|Giles Thomas - Why GPT-2 Weights Beat Mine? Part 2: Bugfix]], and
[[Giles Thomas - Why GPT-2 Weights Beat Mine Part 3 - Overtraining|Giles Thomas - Why GPT-2 Weights Beat Mine? Part 3: Overtraining]] — illustrates why different
evaluation targets must not be conflated.

Independently trained GPT-2-small-style weights reached **competitive next-token loss** against
OpenAI's original GPT-2 while scoring worse **after separate Alpaca instruction fine-tuning**,
under a GPT 5.5 judge. Part 3's larger pretraining budgets lower loss and give small judge-score
increases that the author considers inconclusive under a one-to-two-point heuristic. This is not
a statistically established noise floor or proof that lower loss bought no downstream benefit.

Two practical lessons come out of the series:

- **Loss ranks the measured prediction task, not every downstream use.** The FineWeb-loss
  ordering does not match the post-fine-tuning judge ordering in this case. Data, parameter
  counts, and weight tying also differ; the experiment does not isolate one cause.
- **Checkpoint immutability is a correctness requirement.** Part 2 found a
  plain engineering bug: checkpoint state was not deep-copied, so the saved "best model" reference
  could be mutated by subsequent training. A partial validation check was also replaced with
  full-set evaluation. Before attributing a capability gap to architecture or data, rule out the
  possibility that the artifact being measured is not the artifact that was saved.

The fix changes the baseline and some local rankings, but does **not** close the OpenAI gap.
It was an evaluation-correctness repair, not a demonstrated explanation of that gap. Later
selection among checkpoints using the reported test loss also means that metric was not an
untouched final-only test.

## Why assistant pipelines add explicit preference learning

[[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]] motivates an explicit comparison
when two candidate answers are both fluent, correct, and on-topic. Standard SFT lacks that
pairwise term, but its demonstrations can still encode a preference. The October 9 lint removes
this page's earlier claim that imitation cannot teach trade-offs: preference learning supplies
a different, direct signal rather than the only possible route to preferred behavior.

The two routes differ in machinery, not objective. RLHF trains a separate reward model on human
comparisons and optimizes the policy with PPO against it, holding a frozen reference model for the KL
penalty and a value model for advantage estimation — **four models in play**. DPO folds the reward
into the policy itself, so the reward is **implicit, not absent**.

The stage earns its place empirically: InstructGPT raters preferred a **1.3B aligned model over 175B
GPT-3**, and Zephyr-7B trained with DPO beat Llama 2 Chat 70B on the evaluated comparisons. The
selection rule the source lands on is **"the method follows the signal"**: use verifiable rewards
where a program can check the target property, and preference-based feedback for other judgments.
The latter need not require a separate reward model, as DPO illustrates. In the source's DeepSeek
example, RLVR drove reasoning while reward models were retained for helpfulness and safety.

## Two releases that separate the pipeline's stages cleanly

[[adlrocha - Base Models Stopped Being the Bottleneck]] pairs two releases that happen to isolate different
stages of this pipeline, which makes them useful as a natural comparison.

**GLM-5.3 changed only post-training.** Same base model, same size as GLM-5.2, one month apart, and a
top placement on CyberGym and GDPval — *"Scaling post-training is all we did."* This is the strongest
evidence in the vault that the post-training segment of the pipeline now carries much of the capability
delta, and it relocates the hard problem to environment construction: see [[RL Environment Design]].

**Qwen3.8-27B did retrain**, on a Qwen3.5 foundation — the config still declares `model_type: qwen3_5` — with
64 layers arranged as 16 repeats of three Gated DeltaNet blocks plus one Gated Attention block, and
multi-token prediction.

An honest caveat travels with both: the source is explicit that **the distillation question is unsettled**.
Whether Qwen3.8's gains come from architecture or from training on stronger models' outputs is not resolved by
anything in the release, which is a general problem for reading any pipeline claim from a model card.

## Every stage of the data pipeline now has a model in it

[[@zafstojano - Recursive Synthetic Improvement]] maps model-generated artifacts into five stages of the pipeline — Judge, Corpus,
Teacher, Curriculum, Environment — with the corpus stage carrying the most transferable numbers.

**Filtering discards nearly everything.** Common Crawl exceeds **10 PB**; DCLM keeps about **3.8T tokens
out of 240T extracted**, of which only ~1T are unique. Model-based filtering replaced heuristics:
FineWeb-Edu labelled ~500k documents with Llama-3-70B-Instruct, trained a classifier on those labels, and
cut **15T tokens to 1.3T**.

**Synthetic pretraining data is now standard, and collapse is avoidable.** TinyStories trained
sub-10M-parameter models on generated children's stories; "Textbooks Are All You Need" took **phi-1 from
29% to 51% on HumanEval**, beating baselines 10× its size. Gerstgrasser et al. (2024) showed model collapse
occurs when real data is **replaced**, and is mitigated by **accumulating** — the finding the whole
programme rests on.

**Rephrasing is the highest-leverage technique, and its mechanism is now understood.** WRAP rephrases C4
in four styles (Easy, Medium, Hard, Q-A) mixed 1:1 with real data for **up to 3× training speedup**;
Nemotron-CC reaches **6.3T tokens — 4.4T real unique plus 1.9T synthetic**. **BeyondWeb converges 2.7×
faster than Nemotron-Synth**, and its gains come from **per-token information density rather than the
generator's knowledge**, with **rephraser size barely mattering past 3B**. FinePhrase ran **333
train-and-evaluate experiments over 90 rephrasing configurations** to establish it.

**The alternative is capped.** Muennighoff et al. (2023) put diminishing returns from repeating real
pretraining data at about **4 epochs** — which is why rephrasing exists, and also why the
accumulate-not-replace defence against collapse has a ceiling that nobody has located.

A note on provenance that affects data governance: Aidan Gomez is quoted on the industry position that the
promise is only not to train on exactly the data a customer supplies — "rewritten data is fair game."

Fuller treatment in [[Synthetic Data Flywheel]].

**Curation sweeps still rest on a non-learned primitive: clustering.** Semantic deduplication
splits a corpus into clusters and checks pairwise similarity only inside each bucket, so lopsided
clusters are a direct cost. [[Alpha Signal - RAG Gets a 70-Year Upgrade with Meta's e-means Algorithm]]
says "oversized clusters inflate the pairwise similarity checks performed inside each bucket". It
relays e-means, a k-means replacement from researchers at Meta FAIR and École nationale des ponts et
chaussées, as letting teams doing deduplication or diversity sampling for supervised fine-tuning
(SFT) "partition large datasets quickly and evenly, iterating on curation sweeps far more often".
The item is a secondhand newsletter relay. It names no paper and reports no deduplication-quality
or downstream training result, so any benefit to a training run is unmeasured. See
[[Approximate Nearest-Neighbor Search]].

**Privacy transformation is another model-mediated stage.**
[[Paul Rotilie and Sergey Volnov - A Framework for Anonymizing Unstructured Data]] describes
[[Meta]]'s pre-training anonymization of user posts as a chain of models:

1. a fine-tuned NER detector (PriNER) labels identifier spans;
2. an LLM judges whether they narrow someone to fewer than 100 people;
3. synthetic values replace the risky spans;
4. a calibrated LLM judge estimates residual identifiability against a "RIDR ≤ 1%" bar.

Only certified data passes a compliance platform into training. Meta rates span-level anonymization's
impact on training-data quality as "Medium": more replacements are harder to keep contextually and
grammatically consistent, and "typically higher quality regression is seen". It gives no downstream
training result, so the cost to model quality is unmeasured. See [[Synthetic Data Flywheel]].

## Persistent behavior is a different intervention

[[ByteByteGo - How to Customize a Model to Learn New Tricks]] separates prompting, retrieval, and
fine-tuning by what must change: instructions, external knowledge, or recurring behavior. LoRA and
QLoRA reduce trainable parameters and frozen-weight storage, but they do not remove the need for
held-out task evaluation and retained-capability regression tests.

## Narrow fine-tuning needs broad behavioral regression coverage

[[Arush et al - Self-Modeling Interventions Modulate Emergent Misalignment]] reports that a narrow
training change can alter behavior outside its apparent domain. The study examines self-modeling
interventions on GPT-4.1 and open-model settings, with stronger reversal than prevention and
task/model-specific failures.

Training-budget accounting matters: interleaving self-modeling as **one third of the final
dataset** adds **50% more examples** relative to the original task data, not 33% more and not a
cost-matched comparison. Self-identity language and domain content are also confounded, so the
study does not isolate a uniquely identity-driven mechanism.

Standard emergent-misalignment recovery can leave TruthfulQA errors, and some self-reports can
transfer misalignment instead of repairing it. Its "agentic" evaluations are single-turn scenarios
without tools. Retained capability, truthfulness, out-of-domain behavior, and executed-agent safety
therefore remain distinct evaluation surfaces rather than one post-training score.

## Domain post-training can end in a ranking head rather than an assistant

[[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]] describes two GenRec cadences:
adapt an open foundation LLM to Netflix data, then refresh recommendation-specific post-training
more frequently. Training conversations encode histories and subsequent engagements, not an
interactive chat product or necessarily human-ranked response pairs.

The task stage combines a catalog-ranking objective, retained language modeling, and
reward-weighted examples; the LLM, ranking head, and item embeddings are trained together.
A reward model supplying example weights does not by itself establish PPO-style reinforcement
learning. The capture does not disclose a specific policy optimizer.

The serving consequence is as important as the training distinction: the deployed head scores
catalog items after one prompt-processing pass without decoding recommendation text. A language
objective in training therefore does not require a language-output interface at inference.
See [[Semantic Recommendation Systems]] and [[LLM Inference]].

## Architecture search can begin with a pretrained donor

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] adds a conversion path
alongside training a new architecture from scratch: select layers through sliding-window
sensitivity, transfer projections and align replacements, then run whole-model next-token
adaptation. Layerwise matching does not remove the need for the converted blocks to coadapt.

The reported **less than 0.5% of the donor's pretraining tokens** is an incremental data
budget, not the same measure as the headline's **over 99% pretraining-cost saving**. The donor
checkpoint embeds earlier training expenditure. Comparing pipelines therefore requires both
the additional adaptation cost and the inherited asset, plus regressions outside the reported
benchmarks. Priming extends [[Knowledge Distillation]] without making architectural changes
training-free.

[[DoubleAI - Can LLMs Redesign Themselves as They Train]] treats the architecture as editable
*during* training. Code layers enter behind a gate initialized at zero, so the network is unchanged
at insertion and gradient descent decides whether to open them. Timing matters: in a 124M-parameter
sliding-window model, a lookup inserted at step 1,200 gave **72%** long-range recall, against
**55%** when present from step 0, "despite near-identical loss curves". This is a single comparison
with no seeds; the authors "believe" the cause is shortcut learning.

## A hybrid MoE family's recipe, with compression inside training

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] summarizes NVIDIA's Nemotron 3 recipe in the
order this page uses. Pretraining on crawled and synthetic material covering code, maths, science,
and general knowledge moves from a broad mixture toward more emphasis on high-quality material.
Supervised fine-tuning computes the objective on assistant tokens, the loss-masking choice described
in the synthesis above. Reinforcement learning uses Group Relative Policy Optimization (GRPO) with
an environment that evaluates mathematical answers, executes code against tests, checks instruction
compliance, and validates output schemas. Most of those checks are verifiable against tests or
schemas; the article does not say how instruction compliance is judged.

The Ultra model adds multi-teacher on-policy distillation, which this vault already records for
Nemotron 3 Ultra from
[[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]]; the new account is a
second, secondary report of the same recipe rather than independent confirmation. Compression also
enters training instead of following it: quantization-aware distillation trains an NVFP4 student
against the frozen BF16 model. The account gives no data volumes, token counts, or stage-by-stage
results.

## The same stages, seen from an MoE training run

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] walks the pipeline from the practitioner's
side for sparse models. Each stage it covers carries an MoE-specific decision.

**Starting point.** A dense checkpoint can be *upcycled*: its feed-forward weights are split and
copied into experts, so the MoE starts from what the dense model learned. A run from scratch
eventually catches up, but how soon varies. In OLMoE it took **500B** tokens, **25%** of the dense
model's 2T. In Komatsuzaki et al.'s runs it took **120%** of the dense checkpoint's compute. The
handbook recommends upcycling when a dense checkpoint exists and the MoE run is short. It also
recommends Megatron's deterministic mode before comparing two runs: without it, the authors' loss
differed from the first iteration on, by up to **0.00063**.

**Optimizer.** Moonlight, an MoE with 3B active and 16B total parameters, "performed significantly
better with Muon" than an AdamW twin at about **1.2T** tokens. Labs disagree on whether the router
should also use Muon. The handbook's starting point is a Muon scale factor of **0.2**, because
Megatron's default of 1.0 diverged on a dense 7B in another team's tests.

**Auxiliary objectives cost time.** On the authors' 256-node runs, early steps took about **37%**
longer with one multi-token prediction layer, and 8 pipeline stages did not close the gap. Another
team reports **7%** extra training time for a 14B MoE. Ling 2.0's team measured the layer at about
**1.7x** the compute of a standard MoE layer, and repartitioning the pipeline around it gained
**40%** end to end. See [[Speculative Decoding]] for the inference side of these heads.

**Reinforcement learning has a routing problem.** The rollout engine and the trainer can route the
same tokens to different experts. Routing replay records the rollout's choices and reuses them in
training; in one study it cut the train-inference divergence from **1.5e-3** to **7.5e-4**. Whether
that improves reward "is still contested": one study reports crashes without replay, while a later
Qwen study saw no gain in on-policy training. NVIDIA's NeMo-RL recipes for Nemotron 3 Super and
Ultra instead freeze the router matrix. Low-precision rollouts add a second mismatch: Zhuge et al.
at Qwen saw training collapse after about **150** steps with NVFP4 rollouts and traced it to the
quantized activations rather than the weights.

**Precision enters pretraining, not only compression.** The ByteByteGo account above places NVFP4
in quantization-aware distillation. The handbook reports that NVIDIA *pretrained* Nemotron 3 Super,
**120B** parameters with **12B** active, on **25T** tokens in NVFP4. The last **15%** of the network,
the attention projections, the embeddings and the multi-token prediction layers stay in BF16. See
[[Model Quantization and Efficiency]].

These are the authors' own small-scale runs plus relayed results from other labs. The handbook says
many of its recommendations rest on one ablation in one setup.

[[Thinking Machines - End-to-End 4-Bit Training]] takes the precision point above further. It keeps
one numerics configuration "from the start of pretraining through the final RL rollout". NVFP4
handles expert forward passes, and MXFP8 handles backward passes after stochastic-rounded
re-quantization. The lab says this "eliminates the need for calibration when a quantized checkpoint
is delivered at the end of training". It reports Inkling 2 Small pretrained in **68 hours** on GB300
NVL72 racks, against "several weeks" for a similar-size run "months ago", and says numerics are
"just one piece" of that gain. The recipe "worked without changes during both SFT and RL". RL reward
showed "no discernible difference", in contrast to the Qwen NVFP4-rollout collapse recorded in the
paragraph on RL above. These are first-party claims with no model size or ablations. See
[[Low-Precision Training]].

## Why SFT comes before RL, stated as one trade-off

[[Chu-Cheng Lin and Eugene Ie - Commitment Tuning]] explains the SFT-then-RLVR order with one
"commitment" parameter q running from RLVR (q = 0) to the likelihood SFT lower-bounds (q = 1).
High commitment escapes cold start in time that "grows only logarithmically" as initial success
probability falls, but fits noise; low commitment is noise-robust but its escape time "grows at
least as the inverse of the initial success probability". SFT therefore lifts the model, and RLVR
then filters noise; in reverse, the model "barely escapes cold start at q = 0, and then becomes
exposed to noise memorization at q = 1". The bounds are asserted in the post and derived in the
paper (arXiv 2604.25907), not shown.

The authors' one-stage alternative, GARL, needs no annotated rationales. With 20% of FinQA answers
swapped, q = 1 lost **29%** relative pass@1 (**21.9 → 15.6**) while q = 0.75 lost "at most 3%" on any
metric (Qwen 3 0.6B). The target is domains without writable traces (robot waypoints, app clicks,
reaction mechanisms), but all experiments are text QA, and the results are first-party. The
objective itself is on [[Reinforcement Learning]].

## Choosing a recipe against a real alternative

[[Google Research - Rapid AI Prototyping with Model Specializer]]

Specialization can stop before any weight update. Model Specializer favored prompt optimization for
free-form review summaries and kept the original model for BillSum when adaptation degraded the output.
A baseline belongs in the selection procedure, not just in the final table.

[[Clara Meister et al - In Scaling We Trust]]

The target-scale training schedule needs its own stability check. In Delphi's earlier Cautious AdamC
recipe the prescribed batch size and learning rate rose with scale and the 10²³-FLOP run diverged, with
the high learning rate a suspected cause. Tighter intervals on the smaller runs would not test that
assumption.

## Open questions

- When is PPO-style RLHF still worth the extra complexity versus simpler direct preference objectives such as DPO?
- Which future post-training recipes will replace the current SFT -> preference-optimization default for frontier LLMs?
- How reproducible is MOPD without access to the teacher checkpoints, data mixtures, and organization-level parallelism that produced them?
- When does overtraining a small model become cheaper than serving a larger one?
- For MoE reinforcement learning, is routing replay worth its cost? Published comparisons disagree,
  and router freezing is a cheaper alternative that leaves the selection bias moving.
- Why did Qwen's NVFP4 rollouts collapse while Thinking Machines reports no reward difference? A
  numerics recipe shared by sampler and trainer is one candidate, but no source isolates it from model
  and setup differences.
- Can post-training be undone? [[Sid Black - Base Model Reversion]] finds that fine-tuning OLMo 3 7B
  Instruct on plain pretraining text closes ~60–70% of the loss gap to the base within a few million
  tokens, consistent with work showing alignment is shallow. But it undoes under 0.1% of the weight
  change after 20M tokens (1.4% after 250M), because the post-training change is high-rank and the
  reversion update points only weakly back. Black estimates halving the change would take "O(10B)
  tokens". Is shallow alignment a property of behaviour only, and does it differ by stage (Black
  suggests RL alone might reverse more easily than DPO)?

## Related pages

- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[Semantic Recommendation Systems]]
- [[Netflix]]
- [[Arush et al - Self-Modeling Interventions Modulate Emergent Misalignment]]
- [[Emergent Misalignment]]
- [[Interpretability Evaluation]]
- [[Giles Thomas - Why GPT-2 Weights Beat Mine Part 1|Giles Thomas - Why GPT-2 Weights Beat Mine? Part 1]]
- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Staged Reinforcement Learning Curriculum]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[The Pocket]]
- [[Han Fang - PyTorch Practice]]
- [[Fareed Khan - Train LLM From Scratch]]
- [[Y Combinator - Inference, Diffusion, World Models, and More - YC Paper Club]]
- [[Dwarkesh Patel - Reiner Pope Flashcards]]
- [[AI Accelerator Architecture]]
- [[Transformer Architecture]]
- [[Diffusion Models]]
- [[Mayank Pratap Singh - Diffusion Model Visual Breakdown]]
- [[Small Language Models]]
- [[ByteByteGo - Large Language Models vs Small Language Models]]
- [[Neural Network Fundamentals]]
- [[Reinforcement Learning]]
- [[Group Relative Policy Optimization]]
- [[Agentic Reinforcement Learning]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[Dharma-AI - Direct Preference Optimization Beyond Chatbots]]
- [[Direct Preference Optimization]]
- [[Knowledge Distillation]]
- [[ByteByteGo - How Big Models Teach Small Models to Be Smart]]
- [[Nathan Lambert - Frontier post-training recipe review with Finbarr Timbers]]
- [[Multi-Teacher On-Policy Distillation]]
- [[Reward Design for RL]]
- [[Search-Augmented Language Models]]
- [[Efficient Reasoning on the Edge]]
- [[On-Device Reasoning]]
- [[Reasoning Compression]]
- [[Distributed Training Parallelism]]
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]]
- [[Alyona Vert - AI Concepts and Techniques in 2026]]
- [[LLM Reasoning]]
- [[Test-Time Scaling]]
- [[Akhil Arora et al - Current Advances in LLM Reasoning]]
- [[Bojan Jakimovski - Teaching an Open Model to Do Science]]
- [[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]]
- [[RL Environment Design]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Qwen]]
- [[Z.ai]]
- [[@zafstojano - Recursive Synthetic Improvement]]
- [[Synthetic Data Flywheel]]
- [[@zafstojano]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Mixture of Experts]]
- [[Speculative Decoding]]
- [[DoubleAI - Can LLMs Redesign Themselves as They Train]]
- [[Low-Precision Training]]
- [[Thinking Machines]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Model Quantization and Efficiency]]
- [[Alpha Signal - RAG Gets a 70-Year Upgrade with Meta's e-means Algorithm]]
- [[Chu-Cheng Lin and Eugene Ie - Commitment Tuning]]
- [[Scaling Laws]]
- [[Ziyang Jack Cai et al - How to Fit End-to-End Scaling Laws]]
- [[Sid Black - Base Model Reversion]]
- [[Paul Rotilie and Sergey Volnov - A Framework for Anonymizing Unstructured Data]]
- [[Meta]]
