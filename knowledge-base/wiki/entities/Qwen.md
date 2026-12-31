---
type: entity
entity_kind: model-family
created: 2026-09-03
updated: 2026-12-31
tags: [entity, open-models, china, reasoning, architecture]
source_ids:
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-09-27-willison-llms-2026-so-far
  - src-2026-10-06-arush-self-modeling-emergent-misalignment
  - src-2026-10-13-zancato-model-priming
  - src-2026-10-10-jaloza-microsoft-decision-1
  - src-2026-10-19-cammarata-networks-already-clean
  - src-2026-10-21-baselabs-mammoth-elephant
  - src-2026-08-29-baseten-agentic-kernels-production
  - src-2026-07-03-sebastian-raschka-local-coding-agents
  - src-2026-10-28-sick-on-policy-self-training
  - src-2026-10-22-agrawal-qwenputer
  - src-2026-11-03-astwei-teaching-qwen-why
  - src-2026-11-02-takehi-weight-space-programming
  - src-2026-11-06-nous-arete-27b
  - src-2026-11-10-goodfire-neurons-interpretable-basis
  - src-2026-11-03-willison-qwen-interprets-weights
  - src-2026-11-06-doubleai-llms-redesign-themselves
  - src-2026-11-10-alphasignal-latent-sparse-attention
  - src-2026-11-22-zhang-li-recursive-self-editing
  - src-2026-11-27-modaic-jev-latency-fingerprint
  - src-2026-11-24-uncensored-ai-free-model-catalog
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-12-01-epochal-time-portal-forecasting
  - src-2026-12-04-huggingface-welcome-qwen4
  - src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
  - src-2026-12-06-eric-hartford-local-ai-daily-driver
  - src-2026-12-07-mikael-klabbet-local-llm-development
  - src-2026-12-07-alphasignal-local-llm-efficiency-playbooks
  - src-2026-12-12-anand-dn-qwen4-gb10
  - src-2026-12-14-alphasignal-qwen4-cloud-grade-local
  - src-2026-12-11-cloudflare-clef-2
  - src-2026-12-18-alphasignal-loyalai-6gb
  - src-2026-12-24-troughton-smith-end-of-an-era
  - src-2026-12-29-kekalainen-three-levels-ai-independence
status: active
---

# Qwen

Alibaba's open-weight model family, and one of the most widely derived-from lineages in the open ecosystem.
The vault covers **Qwen3.8-27B** and **Qwen4-35B-A3B** as well as third-party conversions and
scoring models derived from other Qwen checkpoints. Their results are not interchangeable
measurements of the family.

## Why it matters to this vault

Qwen is the **contrast case** to [[Z.ai]] in the vault's account of where capability now comes from. Where
GLM-5.3 reused its base model entirely, Qwen3.8-27B **did retrain** — on a Qwen3.5 foundation, with the config
still declaring `model_type: qwen3_5`. Its architecture is 64 layers arranged as 16 repeats of three Gated
DeltaNet blocks plus one Gated Attention block, with multi-token prediction. See
[[Linear Attention and Recurrent Memory]].

Its two most interesting choices are nonetheless post-training choices, per
[[adlrocha - Base Models Stopped Being the Bottleneck]]:

- **`preserve_thinking`, on by default.** The model keeps the thinking blocks of every historical message in
  context, and RL taught it to treat its own past reasoning as **working memory**. The three stated
  motivations are decision consistency, avoiding re-reasoning, and KV-cache reuse. This is new territory for
  the vault — reasoning traces retained as durable state rather than discarded per turn. See
  [[Context Engineering]], [[KV Cache]] and [[Agent Memory]].
- **`reasoning_effort` as an explicit knob** taking `xhigh`, `medium` or `low`, defaulting to `xhigh`, with
  the explicit thinking mode disableable — which GLM-5.3 does not permit. A concrete instance for
  [[Reasoning Effort Control]].

Qwen also supplies the vault's cleanest evidence for the **harness effect** at release time: under "Downstream
Compatibility: broader support for popular harnesses", **all of its coding benchmarks were run through the
Claude Code harness**. The reading offered is *"if you want a model to work inside a real agent loop, you
post-train it inside a real agent loop"* — which bears directly on [[Harness Optimization]] and
[[Coding Agent Harness]].

Separately, **Qwen-Image** is the model on which [[Baseten - Agentic Kernels in Production]] reports its
largest result, a **42.3% end-to-end latency reduction**, making Qwen a recurring subject on the serving side
as well.

## Caveats

The release is read here through a practitioner blog post mixing model-card reading with personal testing,
not through an independent evaluation. The source is explicit that the **distillation question is unsettled**:
whether Qwen3.8's gains come from its architecture or from training on stronger models' outputs is not
resolved by anything in the release. The three stated reasons for `preserve_thinking` are mechanistic
arguments rather than ablations.

## A local-use anecdote does not revise the effort API

[[Simon Willison - 2026 in LLMs (so far)]] describes a **17 GB Qwen3.8-27B** local setup taking
**21 minutes** on his illustrative SVG task. He calls its default effort "high"; adlrocha's
configuration account above specifies **`xhigh`**. Preserve that wording discrepancy and the
workload scope rather than replace the documented setting or derive a general speed ranking.

## An older Qwen checkpoint tests the limits of behavioral repair

[[Arush et al - Self-Modeling Interventions Modulate Emergent Misalignment]] uses
**Qwen2.5-32B**, not the Qwen3.8 model above. Self-modeling is not uniformly preventive: the
Qwen bad-medical-advice condition does not improve. Identity/domain confounds and uneven
metrics prevent a universal repair claim, and its "agentic" evaluations are single-turn
scenarios without tools. This is separate evidence about fine-tuning robustness, not the
alignment status of the whole Qwen lineage.

## A donor for changed memory architectures and output interfaces

[[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]] uses Qwen-derived
8B/32B hybrids to explore replacing selected attention layers with state-space layers.
The 32B reasoner's time-to-target-accuracy comparison uses a source model trained with the
same reasoning recipe. Reported near-source quality and cache savings are specific to that
conversion and serving setup, not an evaluation of Qwen3.8's native hybrid design.

[[Lisa Brown Jaloza - Microsoft-Decision-1]] gives another reuse path: adapt **Qwen3.5-9B**
for single-pass fixed-option scoring. That disclosed backbone does not disclose the full
training/scoring recipe or guarantee task calibration. Microsoft's planned Microsoft AI and
OpenAI backbones are future alternatives, not the base of the captured release.

Together these sources distinguish inheriting weights from preserving architecture or output
behavior. A derivative's benchmark does not transfer to every Qwen checkpoint or deployment.

## An open-weight substrate for neuron-level interpretability

[[Nick Cammarata - Neural Networks Are Already Clean]] uses Qwen checkpoints as its main
language-model laboratory. Open weights allow every neuron to be read and ablated without a
replacement model.

- **Qwen3-32B**: preliminary audits estimate about **90%** of neuron poles have one main job,
  about **7%** two related jobs, and **2-4%** are not yet understood. The shares depend on
  thresholds. A neuron-only attribution graph reproduces the diagnostic structure of Anthropic's
  Claude 3.5 Haiku preeclampsia example (**P(visual) 0.90**). A Santa graph shows negative-pole
  neurons mattering more than neurons labeled Christmas or Santa.
- **Qwen3.6**: agents sorted all **10,240** experts from narrow to broad. In
  **Qwen3.6-35B-A3B**, zeroing a Poe neuron drops "dreary" after "Once upon a midnight" from
  **87% to 50%**. In another saved Qwen3.6 experiment, zeroing neuron outputs whenever their gate
  exceeded the ordinary-text 99.9th percentile took the model from reciting Psalm 23 exactly to
  insisting it did not exist. Random interventions matched by count or magnitude preserved the
  verse.

This is another use of the lineage, distinct from the release-configuration and derivative
material above. It is a first-party Goodfire analysis with agent-assisted labeling and no
independent replication. The same 35B-A3B checkpoint is a local coding-agent engine in
[[Sebastian Raschka - Using Local Coding Agents]]; neither source's results transfer to the
other's use. The interpretability results say nothing about Qwen's capability, safety, or
calibration. See [[Mechanistic Interpretability]].

## Base Labs changes attention and readout for bounded decisions

[[Base Labs - Mammoth-1 and Elephant-1 Decision Models]] uses **Qwen3.5-9B** and
**Qwen3.5-27B** as Elephant and Mammoth backbones. Full-attention layers become
block-bidirectional within a shared state prefix and a separate question suffix; Gated
DeltaNet layers remain causal. The prefix cannot attend to the suffix, preserving reuse
across questions. A softmax over option-letter logits replaces answer-text generation.

The report discloses one epoch over **6.21M** examples and cross-entropy plus Brier loss.
Unlike an inference about a hidden vendor recipe, these are stated training choices.
They still do not establish calibrated probabilities on a new task. Both derivatives
train on text while retaining a frozen vision encoder; image/video training and evaluation
are future plans. Their scores characterize those derivatives and protocols, not the
Qwen family as a whole.

## Compiled execution and self-training change different parts of different checkpoints

[[Divyansh Agrawal - Qwenputer - A Deterministic RISC-V CPU Inside Qwen3.5]] leaves
**Qwen3.5-4B's weights unchanged** and adds eleven compiled CPU layers before its 32 layers.
Explicitly addressed Gated DeltaNet state provides bounded RAM; a custom driver manages
firmware and trace-token routing. Creator-reported CPU tests do not make language-model
task selection infallible, and the **18.8 GB** checkpoint is roughly twice the base size.
This is a derivative construction, not a native Qwen feature or learned arithmetic result.

[[Leon Sick et al - On-Policy Self-Training]] instead trains **Qwen3-4B-Base**, reporting a
benchmark average of **66.7 to 72.7 (+6.0)** without instruction tuning. Generated curricula
and privileged EMA-teacher supervision update parameters; the evaluated checkpoint is the
EMA teacher. This extension is separate from the paper's main Gemma experiments and from
Qwenputer's compiled network. Neither result transfers to every Qwen checkpoint.

## An open substrate for replicating alignment training

[[astwei et al - Teaching Qwen Why]] replicates part of Anthropic's "Teaching Claude Why" on Qwen
2.5 32B and 72B base models, which were pretrained before the agentic-misalignment scenarios were
released in June 2025. Difficult-advice SFT cut harmful-action rates from **61%** to **6%** (32B)
and **69%** to **6%** (72B). The evaluation swaps blackmail for exfiltration because "Qwen models
rarely blackmail". The base model's identity is unsettled: asked which company created it, it says
OpenAI in **81.5%** of samples and Google in **10.5%**. The instruction-tuned model was about **9%**
less misaligned when addressed as ChatGPT than as Qwen, and stories whose protagonist was named Qwen
worked less well than stories about a generic AI.

A practical pitfall: the Qwen 2.5 base checkpoint's chat-template special tokens have untrained,
identical embedding rows, which made fine-tuned models end replies with junk tokens. The authors
fixed it by adding the embedding layer and output head to the LoRA targets. Qwen3-14B-Instruct,
Qwen3.6-27B, and Qwen3.5-397B also appear in secondary experiments.

## A loop-prone small checkpoint repaired by a weight edit

[[Rikiya Takehi et al - Sparks of Weight-Space Programming]] uses **Qwen3.5-0.8B** with thinking on
as its language-model test case. Under loop-prone sampling, **85 of its first 96** practice answers
ran to the 32,768-token limit. GPT-6 Astra, given a budget of 50 forward passes, traced the looping
to one direction written by the MLPs of layers 15 and 19 and subtracted it from 64 output columns:
**131,072** weights, **0.016%** of the model. MATH-500 rose from **7.9** to **48.1**, GSM8K from
**13.8** to **67.1**, and IFEval from **21.0** to **62.3**.

This is elicitation rather than new capability: by Astra's own report, **576** of **579** rescued
answers had originally been truncated, and accuracy on originally finished answers was unchanged.
The evidence is a preliminary research blog built around one optimizer model.

## A values-targeted derivative with a published recipe

[[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]]
fine-tunes **Qwen3.8-27B** into Arete-27B. [[Nous Research]] chose it "because it was the most
performant local model, and because it exhibited a lot of the behavior we were targeting". Nous
reports observing "refusals, deflections, and CCP-framed answers on politically sensitive topics".
On Nous's 803-prompt evaluation, judged by Grok 4.7, the base model averages **2.32** of 5 on
required facts, and **22%** of its answers adopt the Chinese state's account. Those figures are at
temperature 0 with thinking off; at temperature 0.6 the fact score is **2.24**. After supervised
fine-tuning on an open teacher's answers, Arete scores **2.98** and **0.9%** under the same
settings.

The recipe leaves the architecture alone. All language-model weights train, the vision encoder is
frozen because the data is text-only, and the multi-token-prediction head is disabled. On Nous's
hardware and harness, base Qwen scores **65.77%** on Nous's internal Hermes Bench and **67%** on
Terminal-Bench-2.1. Arete scores **65.60%** and **70%**. Nous attributes any gap from official
benchmark figures to different inference settings and harnesses.

These numbers describe one derivative, all measured by Nous, not the lineage. Nous's reading that
the targeted behavior is a "shallow" layer "applied late" rests on behavioral results alone, with no
analysis of the weights. Like [[astwei et al - Teaching Qwen Why]], the release uses Qwen as an open
substrate for alignment-style post-training. The two target different behaviors and share no
evaluation.

## Three outside readings of Qwen internals

[[Curt Tigges et al - Neurons as an Interpretable Basis]] uses **Qwen3.6-35B-A3B** as its main
subject: 5.26 million MLP neurons in 40 layers, studied as neuron-poles, with a public atlas of
2,734 neurons. Its counterexample case is a Colorado neuron in **Qwen3-32B** that also fires on the
Tornado web framework. The authors suspect Qwen3-32B was initialized by copying Qwen3-14B layers,
because many neurons align semantically 24 layers apart. This is a first-party suspicion, not a
confirmed training detail.

[[Simon Willison - Qwen 3.8 27B on My Laptop Can Interpret Model Weights, Too]] ran Qwen 3.8 27B
locally on a laptop. With no tools, it named three of the four games behind small game-policy
weight files, taking 46 minutes to over an hour per answer. This is one run per game, informal.
[[DoubleAI - Can LLMs Redesign Themselves as They Train]] had **Qwen3-8B** write its own Python
stop/restart/accept policy over probes that a frontier agent had built on its hidden state.
Accuracy rose from **59%** to **66%**, at **2.8×** the thinking tokens of a single attempt
(first-party, no error bars).

## A sparse-attention retrofit reports its largest gains on Qwen

[[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
reports Latent Sparse Attention (LSA), attributed to Prefrontal AI and ETH Zurich, tested on
Qwen-3.8-27B with distilled indexer weights released for it. At 10 million tokens on an H200, Qwen's
prefill was **72.4x** faster than full attention. End-to-end time to first token on eight H200s
improved **9.2x**, and RULER rose to **63.9** from **59.9** for full attention. The article
describes Qwen-3.8-27B as a model "which uses full attention", which conflicts with the 3:1 Gated
DeltaNet layout above. It may mean the attention layers are dense rather than sparse, but it does
not say which layers LSA replaced. The source is an unbylined newsletter relaying the researchers'
claims. See [[Sparse Attention]].

## Qwen3.8-27B as its own weight editor

[[Linghua Zhang and Yunhe Li - Recursive Self-Editing - LLMs Program Their Own Weight Edits]] uses
**Qwen3.8-27B** both as the model being improved and as the first editor. The paper describes it as
"a dense model with full-attention and Gated DeltaNet layers", consistent with the layout above.
Over five generations of gradient-free, rank-capped self-edits on math, held-out avg@4 rose from
**76.30** to **77.75** and pass@4 from **82.60** to **84.80**. This is the second result here in
which a Qwen model writes its own improvement, after DoubleAI's Qwen3-8B stop/restart/accept policy
above, and the first that changes its weights. Compared with Takehi's 0.8B loop repair it uses a
much larger model and reports much smaller gains. It is a single-run preprint with no baselines.

## Qwen as the probable base of a commercial decision model

[[Modaic - Latency Doesn't Lie - Jev Is (Probably) Qwen3.5-35B-A3B]] argues from black-box behavior
that [[TypeSafe AI]]'s Jev, whose backbone is undisclosed, is probably a fine-tune of
**Qwen3.5-35B-A3B**. Asked which model it wants to say it is, Jev picks Qwen **74%** of the time.
Qwen's tokenizer counts track Jev's latency better than Jev's reported counts (Spearman's ρ
**0.805** against **0.719**), and Jev's prefill throughput tracks Modaic's own Qwen3.5-35B-A3B
derivative. The tokenizer test cannot separate Qwen from Gemma (**0.804**), and throughput cannot
separate Qwen3.5-35B-A3B from Qwen3.6-35B-A3B. Modaic is a competitor, and it notes that the 74%
choice "could reflect Qwen's prominence in training data rather than lineage". The Qwen 2.5 base
model above names OpenAI as its creator in **81.5%** of samples, so self-identification is weak
lineage evidence in either direction.

If the inference holds, Jev joins a run of Qwen-based decision models in the vault:
Microsoft-Decision-1 and the two Base Labs scorers above, whose backbones are disclosed, and
Modaic's own Mo Lite and Mo 2.0, built on Qwen3.5-35B-A3B and Qwen3.8-27B. Modaic's throughput
comparison used one of the Base Labs scorers, elephant-1, as its dense Qwen3.5-9B control.

The inference for Jev now has a disclosed parallel. [[Cloudflare - Introducing Clef 2 on Workers AI]] states that Cloudflare's Clef 2 decision model is "built on a new mixture-of-experts Qwen4 backbone" and ships its weights under Apache 2.0. The post does not name the Qwen4 variant or describe how the decision head is trained. Its latency gains over the first Clef grow with input length (up to **2.7×**), consistent with a sparse base, though the post gives no mechanism.

## A common base for safety-removed derivatives

[[Uncensored AI Free - Every Free Uncensored AI Model on the Internet]], an unattributed catalog of
**103** open models with refusals removed, lists Qwen2.5, Qwen3 VL, Qwen3.5 and Qwen3.6 checkpoints
among its bases, from 4B to 235B. They include Qwen3.5 9B and the Qwen3.5 35B A3B and Qwen3.6 35B
A3B MoE checkpoints that Modaic weighs as Jev's backbone. In a derived count, **17** of the **88**
cards that name a base name a Qwen checkpoint directly. The vault already records Qwen as an open
substrate for re-alignment by Nous and astwei; the catalog shows the same openness used to strip
refusals and pitched to traders without hazard evaluation. Its scores are relayed from the UGI
Leaderboard and fold knowledge and willingness to answer into one number, so they say nothing
reliable about the derivatives' capability relative to their bases. See
[[Defensive Deception for Open Models]], whose reported decoy recipe failed its gate on Qwen3.5-9B.

## Per-harness adapters on a frozen Qwen3.8-27B

[[Hugging Face - Introducing Harness Adapters]] carries the release-time reading above ("post-train
it inside a real agent loop") over to adapters trained after release. Hugging Face froze Qwen3.8-27B
and trained one RL LoRA adapter for each coding harness (pi, OpenCode and Hermes Agent), running
training through the unchanged harness. Under pi on Terminal-Bench 2.1, the base model scores
**39%** at an average of **2.9K** tokens per task, and the adapted model scores **55%** pass@1 at
**1.5K**. The three adapters' updates are nearly orthogonal. Concatenated at half weight, they form
one "super-adapter" that beats the base on all six harness-benchmark pairs with thinking off, though
the specialists lead on four of the six. The results are first-party and single-attempt. They are
comparable only within a harness, because pi compacts context and the other two harnesses do not.
See [[Harness Optimization]] and [[Parameter-Efficient Fine-Tuning]].

## A small Qwen3.5 trained to forecast, compared with a larger untrained one

[[Epochal - Training Agents to Predict the Future with Time Portal]] trains **Qwen3.5-9B** with RL
on about **10,000** time-gated forecasting environments built from past prediction-market events. It
reports forecasting skill on **600** later test events rising from **12.4** to **24.0**, above
**Qwen3.5-27B**'s **20.7** with the same tools. The comparison is between a trained 9B model and an
untrained 27B baseline, not between two models trained the same way. The figures are first-party
from Epochal, which sells the tool, and come from one run without intervals. As elsewhere on this
page, the result describes one derived checkpoint and its training environment, not the Qwen family.
It adds forecasting RL to the uses of Qwen3.5-9B recorded above, alongside Microsoft-Decision-1's
and Base Labs' decision-model backbones.

## Qwen4-35B-A3B: a sparse-attention hybrid with a giant n-gram table

[[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] is the partner launch post
for **Qwen4-35B-A3B** (Apache-2.0), written by ten Hugging Face authors who "collaborated with the
Qwen Team to ship day-0 support". It is a natively multimodal mixture of experts with **~35B main
parameters**, **~3.8B active per token** (eight of **256** routed experts plus a shared expert) and
a **~20.5B**-parameter Per-Layer N-gram Embedding (PLE) table, **~56B** in total, with a
**1M-token** native context. It follows "the architectural preview in Qwen3.8-Flash-Next". The text
decoder keeps Qwen3.8's 3:1 ratio, three Gated DeltaNet layers per attention layer, in a four-layer
pattern repeated ten times. The attention layer is now **Qwen Sparse Attention**: an indexer groups
tokens in fours and picks up to **512** groups per query, "up to 2,048 selected tokens and at most
three more at the end" (see [[Sparse Attention]] and [[Linear Attention and Recurrent Memory]]).
Each token reads only **16** rows of the n-gram table, and oMLX supports "PLE offloading to SSD".

The effort vocabulary changed. Qwen4's `reasoning_effort` takes `xhigh`, `high`, `low` or `off` and
defaults to high, against the `xhigh`, `medium` and `low` (default `xhigh`) recorded above for
Qwen3.8-27B, so settings do not carry over between generations (see [[Reasoning Effort Control]]).
Every performance figure in the post is first-party, and the benchmark comparison with
Qwen3.8-Flash-Next appears only as an image.

The sources below disagree on two small facts, and both versions stay on record. The Hugging Face
post is dated December 4, 2026, and Hartford and Mikael both give December 4 as the release date,
while Khare writes that Qwen released the model "on 3 December", possibly a time-zone difference.
The post gives **~3.8B** active parameters per token; Khare writes "only 3 billion per token", and
Mikael that "3 billion parameters are activated for every prompt". "A3B" is a name, not the measured
active count, and activation is per token rather than per prompt. Two later sources add more versions, recorded below and also kept as written: Anand D N gives "roughly 3 billion" active per token, and Alpha Signal gives "3 billion" active and "around 57 billion" in total.

The first independent behavioural study,
[[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]] (one rented RTX PRO 6000, vLLM,
**$22**), reports that on his vLLM build and card temperature-0 output stopped repeating past about
2K tokens, which he traces mainly to the sparse indexer's top-k kernel, though a cold-versus-cached
split remained unexplained (see [[Inference Determinism]]). It also reports that the model found
**97% to 100%** of **1,024** hidden facts but counted them as **799**, **401** and **518**; that it
copied an earlier turn's "check the progress once" reasoning in **281** replies and then checked
again **98%** of the time, until one user line ("the render will notify you; do not poll") moved
waiting from **46 of 240** replies to **238 of 240**; and that effort settings barely changed its
behaviour because it "copies whether to think from its own history". That last finding fits the
`preserve_thinking` design described above for Qwen3.8, though the capture does not say whether
Qwen4 ships the same default. Its routing captures and quantization tests are recorded on
[[Mixture of Experts]] and [[Model Quantization and Efficiency]]. The evidence is one card, one vLLM
build and a few runs per setting, by the author's account.

[[Eric Hartford - Local AI Is Going to Be the Daily Driver]] uses Qwen4-35B-A3B as the case for
local AI. It arrived **375** days after Claude Opus 4.5 and reports **86.9%** on GPQA Diamond
against Opus 4.5's **87.0%** (Qwen3.5-35B-A3B: **84.2%**), as a **36 GB** Q4_K_M GGUF that a **64
GB** unified-memory laptop "can plausibly run". The Qwen4 score comes from a benchmark graphic
transcribed by a third-party site, and he cautions that these are "developer-reported numbers from
different harnesses"; quantized accuracy is not reported. See [[On-Device Reasoning]].

A same-task comparison inside GitHub Copilot, [[Mikael - Local LLM Development Is Here]], found
Qwen4-35B-A3B as fast at generating as the hosted GPT Terra 6.1 but needing more corrections (**10**
against **4**; **89** against **58** minutes of implementation), because it filled in unstated
requirements less well, including security steps: Copilot Review found **2** security issues in its
code and **0** in GPT's, with the caveat that the reviewer itself runs on GPT. The author's
conclusion is "yes, but!": it could replace the frontier model if he wrote fuller requirements. One
task, one run, and no hardware, quantization or runtime details.

[[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]] runs Qwen4-35B-A3B (official FP8, vLLM) as a daily agent on one NVIDIA GB10. It gets half the 128 GB of memory while Qwen3.8-27B stays resident. The post gives the active count as "roughly 3 billion" per token, the name-level figure, against the launch post's ~3.8B. On twenty everyday tasks × three attempts, Qwen4 finished **2.5×** sooner at low effort and **3.8×** sooner at each model's default, clearing a pre-set 14-of-20 speed bar (17 and 18 jobs). It passed slightly fewer attempts: **55/60** at high against the 27B's **57/60** at xhigh. A 128K-token coding job passed 12/12, including four concurrent copies. The pinned `vllm/vllm-openai:qwen4` image was needed because "vLLM 0.35.0 can't load this checkpoint", and `medium` effort returns HTTP 400, consistent with the four-value vocabulary above. The reasoning-dropout finding is on [[Reasoning Effort Control]].

A third count for the same model comes from [[Alpha Signal - How Qwen4-35B Brings Cloud-Grade Intelligence to Your Device]]. It says "around 57 billion parameters" in total, including "a 20B" PLE and "an optional 2B" MTP module, and "3 billion" active per token, against the launch post's ~56B and ~3.8B. It relays an Artificial Analysis Intelligence Index score of **25**, "one point behind Mistral Large 4", and a community test with **1.3%** confident wrong answers against **8.7%** for Qwen3.8-27B. It also gives weight sizes: BF16 **114 GB**, FP8 **60.2 GB**, quantized **21-37 GB**. It says lowering effort "in multi-turn agent loops can backfire", citing an Alibaba warning about failures and retries, and that the model defaults to high with `preserve_thinking` enabled. That answers, secondhand, the question left open above about whether Qwen4 ships the same `preserve_thinking` default. The newsletter's figures are relayed without linked sources, so the three parameter counts stay on record side by side.

## Qwen3.8 bases for agent-grade compression

[[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]] relays three
Qwen-based efficiency releases aimed at local coding agents. Nari Labs' NariQ quantizes Qwen3.8-27B
to **3.0** and **2.5** bits per weight; PrismML's Ternary Bonsai 2.5 27B compresses the same base to
**1.76** bits (**53.8 GB** to **5.93 GB**); and Edge0-145B rebuilds Qwen3.8-Flash-Next with **512**
smaller experts per layer and a **51.2 GB** n-gram table on NVMe. NariQ reports DeepSWE and
Terminal-Bench 2.1 results level with BF16 ("within noise"). Bonsai 2.5 reaches **27.0%** on DeepSWE
against FP16's **30.1%** but trails on Terminal-Bench 2.1 by **10.7** points. Edge0 reports beating
Qwen3.8-Flash-Next on both agent benchmarks while trailing slightly on GPQA-Diamond. All figures are
vendor-run evaluations relayed by a newsletter. Like the other derivatives on this page, their
results are not measurements of Qwen itself; the techniques are on
[[Model Quantization and Efficiency]] and [[Mixture of Experts]].

## The runtime behind a ternary derivative

[[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]

Loyal 6GB retains Qwen3.8-27B's hybrid attention but changes the weight representation and tool-call
interface. Its reported Tau3 improvement belongs to this derivative and its evaluation setup; it is not
a result for the parent at a lower bit width.

## Local use ranges from reusable tooling to an overnight benchmark

[[Steve Troughton-Smith - End of an Era]] reports reusing workflows prepared with other models to run Qwen 4 locally on an RTX 5080. He
gives no checkpoint size or controlled comparison.

[[Otto Kekäläinen - Three Levels of AI Independence]] does name the model, Qwen4-35B-A3B, and reports about 10 tokens per second on a RISC-V board.
His GPQA Diamond run with Q4_0 and high reasoning effort took a day. "Above 80%" is a lower bound;
it cannot be ranked against a precise score from a different harness.

## Related pages

- [[Divyansh Agrawal - Qwenputer - A Deterministic RISC-V CPU Inside Qwen3.5]]
- [[Leon Sick et al - On-Policy Self-Training]]
- [[Knowledge Distillation]]

- [[Base Labs - Mammoth-1 and Elephant-1 Decision Models]]
- [[Typed Probabilistic Decision Models]]

- [[Nick Cammarata - Neural Networks Are Already Clean]]
- [[Mechanistic Interpretability]]
- [[Goodfire]]

- [[Luca Zancato - Priming Hybrid Models from Pretrained Transformers]]
- [[Lisa Brown Jaloza - Microsoft-Decision-1]]
- [[Microsoft-Decision-1]]

- [[Simon Willison - 2026 in LLMs (so far)]]
- [[Arush et al - Self-Modeling Interventions Modulate Emergent Misalignment]]
- [[Emergent Misalignment]]
- [[LLM Training Pipeline]]

- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Z.ai]]
- [[Reasoning Effort Control]]
- [[Linear Attention and Recurrent Memory]]
- [[Open Model Ecosystems]]
- [[Harness Optimization]]
- [[Context Engineering]]
- [[KV Cache]]
- [[Baseten - Agentic Kernels in Production]]
- [[Small Language Models]]
- [[astwei et al - Teaching Qwen Why]]
- [[Rikiya Takehi et al - Sparks of Weight-Space Programming]]
- [[Nous Research - Introducing Arete-27B - Qwen3.8-27B Post-Trained to Reinforce Western Values]]
- [[Nous Research]]
- [[Curt Tigges et al - Neurons as an Interpretable Basis]]
- [[Simon Willison - Qwen 3.8 27B on My Laptop Can Interpret Model Weights, Too]]
- [[DoubleAI - Can LLMs Redesign Themselves as They Train]]
- [[Alpha Signal - How Latent Sparse Attention Tackles the Search Bottleneck in Long-Context AI]]
- [[Sparse Attention]]
- [[Linghua Zhang and Yunhe Li - Recursive Self-Editing - LLMs Program Their Own Weight Edits]]
- [[Modaic - Latency Doesn't Lie - Jev Is (Probably) Qwen3.5-35B-A3B]]
- [[Uncensored AI Free - Every Free Uncensored AI Model on the Internet]]
- [[TypeSafe AI]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Epochal - Training Agents to Predict the Future with Time Portal]]
- [[Ai2]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
- [[Mikael - Local LLM Development Is Here]]
- [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]]
- [[Hugging Face]]
- [[Inference Determinism]]
- [[Mixture of Experts]]
- [[Model Quantization and Efficiency]]
- [[On-Device Reasoning]]
- [[Alpha Signal]]
- [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]]
- [[Alpha Signal - How Qwen4-35B Brings Cloud-Grade Intelligence to Your Device]]
- [[Cloudflare - Introducing Clef 2 on Workers AI]]
- [[Cloudflare]]
- [[Steve Troughton-Smith - End of an Era]]
- [[Otto Kekäläinen - Three Levels of AI Independence]]
