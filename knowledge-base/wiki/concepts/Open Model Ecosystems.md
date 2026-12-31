---
type: concept
created: 2026-08-24
updated: 2026-12-31
tags: [concept, open-models, ecosystems, inference]
source_ids:
  - src-2026-08-18-hugging-face-state-open-models-summer-2026
  - src-2026-08-19-bytebytego-inkling
  - src-2026-08-20-mark-russinovich-fools-gold
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-08-02-arise-llm-as-judge
  - src-2026-11-04-raja-model-gpu-fit
  - src-2026-11-06-nous-arete-27b
  - src-2026-11-12-will-depue-checkpoint-forensics
  - src-2026-11-24-uncensored-ai-free-model-catalog
  - src-2026-11-30-ai2-olmicro
  - src-2026-12-02-rnikhil-inkling-2-mini
  - src-2026-12-06-eric-hartford-local-ai-daily-driver
  - src-2026-12-09-will-vincent-1m-token-ceiling
  - src-2026-12-08-weightspacelabs-theta
  - src-2026-12-17-ghosh-solaiman-evaluation-ecosystem
  - src-2026-12-22-mistral-discovery
  - src-2026-12-26-inclusionai-ling-3-3-flash
  - src-2026-12-30-tencent-hy-hy4-1-flash
  - src-2026-12-29-kekalainen-three-levels-ai-independence
  - src-2026-12-31-facebookresearch-stem-fission
  - src-2026-12-25-google-gnm
status: active
---

# Open Model Ecosystems

## Definition

An open model ecosystem is the network of model weights, licenses, derivative checkpoints, datasets, inference runtimes, hardware targets, evaluation artifacts, and users that determines whether an openly distributed model becomes practically reusable.

## Current synthesis

[[Hugging Face - State of Open Models Summer 2026]] separates attention from adoption. Likes indicate visible interest; downloads can reflect downstream dependencies, local applications, automated agents, or repeated infrastructure use. Derivative models are therefore a stronger clue to ecosystem depth than one release's headline benchmark.

Three recurring forces shape adoption:

- **adaptability** — permissive licensing and accessible post-training create derivative families;
- **deployability** — small checkpoints, quantization, and local runtimes expand usable hardware;
- **machine consumption** — agents increasingly discover and download artifacts without a human browsing a model page.

[[ByteByteGo - The New American AI Model Designed to Be Customized]] represents the large customizable end of this spectrum, while the Hub data suggests small models remain the practical layer by volume. [[Mark Russinovich - Fool's Gold]] adds the security cost of releasing weights: some controls cannot be enforced after distribution, motivating research into post-release attack economics.

## Openness of method, not just of weights

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] releases three dense reasoning models —
3B, 8B, 30B — under Apache 2.0, which places [[IBM]] in the same permissive tier as the other
families tracked here. What distinguishes it is *what else* was released.

Most open-weight launches documented in this vault ship weights, a benchmark table, and a prose
description of method. Granite ships the **recipe with its hyperparameters**: the full post-training
ladder, prompts and generations per step, KL coefficients, learning rates, rollout turns, sequence
lengths, the SFT data-quality procedure, the quantization calibration settings, and the cluster it
all ran on.

This is a distinct axis of openness worth naming, because the two do not correlate. A model can be
Apache 2.0 with an opaque method, or heavily documented under a restrictive licence. For a vault
concerned with how systems are built, method disclosure is the more valuable of the two — Granite's
benchmark numbers are self-reported, unaudited, and offered without cross-family comparison, so the
capability claims are weak evidence while the methodology is directly reusable.

The release also illustrates a **capability ladder within one family**: identical method and
infrastructure across all three sizes, with the smallest model simply stopping earlier in the
training chain. See [[Staged Reinforcement Learning Curriculum]] and [[Small Language Models]].

[[Ai2 - Introducing Olmicro]] pushes method openness further than Granite does. [[Ai2]] releases
"all five models, intermediate checkpoints, training data and code, and evaluation results". The
**1,707** checkpoints are saved every **1,000** steps across all three training stages (every
**5,000** during long-context extension for the models below 2.7B). Ai2 frames this as an answer to
researchers who asked for "small, open models they can study on modest hardware".
- **Cost.** Pretraining the 275M takes "about a day on a single eight-GPU NVIDIA B300 node".
- **Recipe.** The same recipe across sizes made the 2.7B's score predictable from the smaller
  models.

Where Granite shows a capability ladder within one family, Olmicro adds something it lacks:
checkpoints that let outsiders replay how capabilities emerged. Olmicro is the first of Ai2's four
"Beyond the Model" releases. Its capability numbers are self-reported; the base-model scores
use Ai2's own OlmoBaseEval suite.

## Openness of the post-training story

[[adlrocha - Base Models Stopped Being the Bottleneck]] adds two families to this page and a third axis of
disclosure. [[Z.ai]]'s GLM-5.3 and [[Qwen]]'s Qwen3.8-27B both ship openly, both are positioned to run on a
**sub-$10K home machine** (REAP expert pruning is noted as the route), and both disclose something about
method — but what they disclose differs in kind.

GLM-5.3 describes its **environment factory**: research agents building long-horizon RL environments, a judge
agent that must solve each task before it counts, a solver agent that closes shortcuts. Qwen3.8 discloses
**inference-time defaults** — `preserve_thinking` on, `reasoning_effort` at `xhigh`, thinking disableable —
and that its coding benchmarks ran through the Claude Code harness.

This extends the distinction this page already draws between openness of weights and openness of method. A
third thing can be open or closed: **what the model was trained to do**. GLM-5.3's disclosure that
vulnerability-discovery data was mixed in, and that *"cyber capability developed faster than we expected"*,
is the most consequential fact in either release, and nothing in current release practice requires it to be
stated. See [[RL Environment Design]] and [[Self-Replicating Agents]].

The accompanying vulnerability ledger — **2,436 findings across 269 open-source projects**, **53 disclosed**
and **2,383 embargoed** — also shows an open-weights lab taking on a coordinated-disclosure role, a governance
position the ecosystem has no established norms for.

## Openness as evaluation durability

[[Sri Polkampally et al - LLM-as-Judge When It Works and When It Misleads]] adds a reason to prefer
open weights that has nothing to do with adoption or cost: a validated grader has to keep running.
When an LLM judge has been validated against a human-graded clinical reference, removal of its model
from a closed-source API can make projects impossible to replicate and leave "high-quality
benchmarks stranded without a clear grader." The authors recommend an open-source autograder where
possible.

Their second recommendation is the more durable artifact: build the human gold-standard set first,
because it can validate whichever grader comes next. On that logic, open weights protect a
particular grader, and the gold set protects the ability to re-validate any grader. The source does
not compare open and closed graders on quality. It also does not say what must be retained for an
open grader to stay reproducible; on the vault's reading, that includes the exact checkpoint, prompt,
and inference settings, not just a model name.

## Deployability has a ceiling, and memory prices move it

[[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]] examines the deployability
force above from the user's machine. MoE offload and SSD streaming make large open-weight models
runnable on ordinary hardware, but the author draws the boundary plainly: 1 to 2 tokens a second on
a 744B model "is a demo, not a workflow", while a 35B-A3B model at 20 to 30 tokens a second on a
12GB gaming GPU is "a real tool". The best open models are also not local models. Citing Pinggy, the
author reports the top open-weight model at **46** against Claude Opus 5.5's **58** on the
Artificial Analysis index, needing eight H200s to run.

Two further points bear on practical openness. RAM-offload economics depend on memory prices: a 64GB
DDR5 kit went from about **$222** in October 2025 to around **$1,099** to **$1,272** by September
2026. And model designers are starting to target cheaper tiers, as with Qwen3.8-Flash-Next's 51B
n-gram table meant to sit on SSD. Open weights therefore become local use only through runtimes,
quantization, and hardware markets that the license does not control. The figures are relayed from
third-party roundups and are a snapshot from November 2026.

[[Eric Hartford - Local AI Is Going to Be the Daily Driver]] puts the ceiling in time rather than
hardware. Relaying [[Epoch AI]], the 2025 open-versus-closed lag was **3.5 months** (90% CI
**1.1–5.3**), "roughly four months since January 2026", while reaching a single consumer GPU took
longer (6.3 to 12.4 months by benchmark), which is why he warns "Open weights and local inference
aren't the same thing". On cost he shows that break-even depends on use: with **$1,500** of hardware
over three years, a million locally generated tokens costs **$416.75** at 100K tokens a month but
**$1.47** at 30M ("If you barely touch AI, a cheap API wins"), ignoring "idle power, cooling, and
prompt processing". He lists what could undo the thesis: a stretching lag, open releases drying up,
hardware price spikes, or cloud APIs so cheap that most people "stop caring". These are secondhand
figures and labelled calculations, not new measurements.

Context length has its own version of this gap. [[Will Vincent - Why Is 1M Tokens the New Ceiling]]
notes that open-weight developers "can publish a context limit and leave serving costs to whoever
hosts the model". Meta "trained Llama 4 Scout at 256K tokens, lists 10M as its supported context
length, and reports a 10M-token code modeling test", while Vercel's AI Gateway lists Scout at
**131,072** tokens: "The context you can use depends on the host." Vincent argues this is also where
open models can specialize. A firm could fine-tune an open model for long-document recall and run it
on its own hardware "with a long request at a time", accepting weaker general skills; he notes that
Harvey "is already post-training open-weight models for legal agent work". The specialization case
is argued, not demonstrated, and on Context Arena's eight-needle MRCR v2 a closed model, Gemini 3.7
Flash, still "led the 512K and 1M context bins".

## Openness to values adjustment

[[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]]
treats open weights as material that a third party can re-align. [[Nous Research]] fine-tuned
[[Qwen]]'s Qwen3.8-27B on an open teacher's answers to prompts in seven political-values
categories. It then released the weights, its 803-prompt evaluation, and the training data. On that
evaluation, the share of answers adopting the Chinese state's account fell from **22%** to under
**1%** (**0.9%** in its table), with two capability checks roughly unchanged. Nous presents this as
the purpose of open weights: a hedge against frontier labs that "all share a remarkably similar
worldview", effective "so long as there are companies like Nous that can operate on the weights".
That framing is Nous's own.

The release adds two points about how the ecosystem works. First, licences shape which teacher a
derivative can learn from. Nous wanted an open teacher "to avoid any of the hassle associated with
terms of use restrictions on 'illicit distillation'", and chose Inkling. Second, a model's stance
can travel with its capabilities. Nous theorizes, without showing the evidence, that bias in
NVIDIA's Nemotron 3 Ultra came from working with Chinese open models during training. It reports
"similar contamination" in its own work, because "the vast majority of high quality open models are
Chinese". If that is right, distillation and model-generated training data can pass a stance
downstream along with skills. See [[Knowledge Distillation]].

Nous's conclusion, that "the values in any open model are only ever one fine-tune away", cuts both
ways. On the vault's reading, it is the values counterpart of the point above from
[[Mark Russinovich - Fool's Gold]] that some controls cannot be enforced after weights are
distributed. A releasing lab cannot fix its model's stance, and a re-aligning lab cannot prevent the
next fine-tune either; [[Defensive Deception for Open Models]] explores the safety version of that
problem. All of Arete's values measurements come from one Nous-built evaluation with one LLM judge,
and no independent rerun exists.

## Openness discloses provenance the release did not state

Releasing weights also releases evidence about how they were made.
[[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]] recovers initialization
seeds and GPU-class layouts from open checkpoints. Its examples include unused vocabulary rows that
keep their starting values. It uses them to compare successive releases from DeepSeek, Moonshot AI,
MiniMax and Ant Group. It reads six models released since April 2026 as Blackwell initializations,
and earlier ones as Hopper. It is limited to open weights, PyTorch-on-GPU initialization, and the
initialization step. Closed models, CPU-initialized Qwen3 models, and PaddlePaddle's ERNIE-5.5 yield
no hardware reading. The report stresses that it does not show location, ownership or legality, and
no response from the named labs is reported. For this page, the point is structural. Openness of
weights creates an audit surface that model cards do not control. Labs that want to avoid it can
initialize on CPU, as some Qwen3 models already were. See [[Checkpoint Forensics]].

## The derivative layer includes safety removal

[[Uncensored AI Free - Every Free Uncensored AI Model on the Internet]] shows a part of the
derivative layer this page has so far described only through re-alignment. The unattributed catalog
packages **103** safety-removed derivatives as a consumer product. It has its own naming conventions
(removal labels such as abliterated, heretic or derestricted appear in **62** of the names, by a
derived count), a relayed leaderboard (UGI), memory needs from about **5 GB** to about **144 GB**,
and an audience of traders. Its bases span Gemma, Qwen, Llama, Mistral, GLM, gpt-oss, Command A,
Seed OSS, Phi and Apriel, and some cards stack on earlier community fine-tunes. **15** cards name no
base, so lineage is not always traceable even inside the catalog.

This is the safety-removal counterpart of Nous's "one fine-tune away" point above, and it supports
the Hugging Face reading that derivatives, more than headline benchmarks, show how deep an ecosystem
runs. It is also a reminder that derivative counts measure activity, not quality or safety. The
catalog's main score folds knowledge and willingness to answer into one number, it reports no hazard
evaluation, and whether each derivative's licence permits redistribution is left to the user. The
site is anonymous and promotional. See [[Defensive Deception for Open Models]].

## A hosted fine-tune that ends up local

[[Nikhil - Playing with Inkling-2-Mini]] is a small, concrete case of an open MoE moving from a
hosted training service to a laptop.
- **The starting point.** A third party shared only a Tinker checkpoint of an Inkling-2-Mini LoRA,
  not weights. Tinker is the fine-tuning API of [[Thinking Machines]].
- **The retrain.** The author retrained it from the published data and recipe for "about $0.80" and
  saved a downloadable adapter.
- **Local deployment.** He merged and quantized it and published a GGUF that runs in "~31GB of RAM"
  at "about 27 tok/sec" on a 48GB M5 Pro. The base is "26B parameters, but only ~3.5-5B are active
  per token".
- **The takeaway.** The author's own opinion is that he had underrated "how far the local small
  model ecosystem has come in the last 2 years".

On the vault's reading, the case shows that openness of the base weights is what makes a hosted
fine-tune portable: the merge-and-convert path needs them. It is anecdotal, single-user evidence,
and the capture does not name Inkling-2-Mini's maker. The training side is on
[[Parameter-Efficient Fine-Tuning]].

## The Hub measured as a population of weights

[[Weight Space Labs - Introducing Theta]] counts the [[Hugging Face]] Hub from a weight-space view:
more than **3.2 million** models in a November 11, 2026 snapshot. New models per year are "leveling
off" (**1.10M** in 2025, about **1.13M** projected for 2026), but uploaded weights, in tokens of 256
weights, went from **0.4T** (2023) to **3.3T** (2024), **7.5T** (2025) and about **20T** projected
for 2026. The median model with safetensors weights grew from **125M** parameters (2022) to **1.5B**
(2026). **29%** of models declare a parent: **11.5%** fine-tunes, **10.4%** adapters, **6.3%**
quantized copies and **0.5%** merges. The derivative layer this page describes is therefore large
and partly machine-readable. Theta's label-free embeddings put a model's nearest neighbour in the
same family **90.9%** of the time, though raw weights already reach **86.0%** "because fine-tunes of
the same base model sit next to each other in any space". These are first-party counts from one
snapshot, and the 2026 figures are projections.

## Access to a release versus access to its evidence

[[Avijit Ghosh and Irene Solaiman - Mapping the AI Evaluation Ecosystem]]

Open weights widen who can rerun evaluations after release, including local institutions without direct
developer relationships. That is a distinct benefit from keeping a grader reproducible, and it still
leaves a timing gap for communities seeking changes before deployment.

[[Mistral - Mistral Discovery and Open Science]]

Scientific reuse requires more than local weights: researchers also need the methods and data that
generated a result. Mistral's proposed collaborative mathematics dataset is a test of that commitment,
distinct from whether Nano can run on a laptop.

## Check what the release actually lets a user run

[[inclusionAI - Open-sourcing Ling-3.3-flash]] links model weights and an agent harness. [[Tencent Hy Team - Hy4.1 Flash]] adds quantized variants and serving recipes
under the Tencent Hy License, whose terms are not in the capture. The presence of a download does
not settle redistribution rights.

The scope can also vary within a project. [[facebookresearch - Stem Fission]] ships MIT-licensed code and weights for music
separation, but its listening study is not in the README. [[google - GNM]] supplies a head model, a fitting
stack and a body preview under Apache 2.0. The preview is not the entire planned release.

[[Otto Kekäläinen - Three Levels of AI Independence]] describes a further dependency: even with weights and source, getting a model running on his
chosen hardware required local patches. The license, the artifacts, the evidence for quality and the
cost of running the stack are separate entries in a release inventory.

## Open questions

- Which metrics distinguish genuine deployment from automated download noise?
- What combination of weights, code, data, and license constitutes practical openness?
- How should open releases disclose defensive mechanisms that intentionally change attacked behavior?
- When a reproducible open grader is weaker than a closed one that may be withdrawn, how should an
  evaluation program choose between durability and quality?
- Should deployability be reported against a reference consumer machine? The usable size of a local
  model depends on RAM prices and offload tooling as much as on the release.
- If a model's stance can be changed by a small fine-tune, what should a release disclose so that
  downstream users can measure the stance they inherit, including through teachers and
  model-generated data?
- Should model cards state initialization and training hardware, now that open weights can disclose
  it anyway? A single forensic report reads it from weights, with stated limits; no lab response
  is reported.
- Should hubs record a safety-removed derivative's removal method and base in metadata, rather than
  leaving both to naming conventions? In the one catalog recorded here, **15** of **103** cards name
  no base.

## Related pages

- [[Sri Polkampally et al - LLM-as-Judge When It Works and When It Misleads]]
- [[LLM-as-a-Judge]]
- [[Benchmark Optimization]]

- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[IBM]]
- [[Small Language Models]]
- [[Model Quantization and Efficiency]]
- [[LLM Inference]]
- [[Mixture of Experts]]
- [[Defensive Deception for Open Models]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Z.ai]]
- [[Qwen]]
- [[RL Environment Design]]
- [[Self-Replicating Agents]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Inference Serving Engines]]
- [[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]]
- [[Nous Research]]
- [[Knowledge Distillation]]
- [[Checkpoint Forensics]]
- [[Will DePue - Chinese Frontier Models Carry Blackwell GPU Fingerprints]]
- [[DeepSeek]]
- [[NVIDIA]]
- [[Uncensored AI Free - Every Free Uncensored AI Model on the Internet]]
- [[Ai2 - Introducing Olmicro]]
- [[Ai2]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Thinking Machines]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
- [[Will Vincent - Why Is 1M Tokens the New Ceiling]]
- [[Weight Space Labs - Introducing Theta]]
- [[Epoch AI]]
- [[Hugging Face]]
- [[Context Engineering]]
- [[Weight-Space Programming]]
- [[inclusionAI - Open-sourcing Ling-3.3-flash]]
- [[Tencent Hy Team - Hy4.1 Flash]]
- [[Otto Kekäläinen - Three Levels of AI Independence]]
- [[facebookresearch - Stem Fission]]
- [[google - GNM]]
