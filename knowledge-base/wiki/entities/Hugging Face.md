---
type: entity
created: 2026-08-25
updated: 2026-12-24
entity_kind: organization
tags:
  - entity
  - organization
  - open-models
  - platform
  - evaluation
source_ids:
  - src-2026-08-21-hume-ai-asr-benchmark-optimization
  - src-2026-08-18-hugging-face-state-open-models-summer-2026
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-08-14-changyi-yang-mla-mtp-arithmetic-intensity
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-11-pytorch-executorch-webgpu
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-12-04-huggingface-welcome-qwen4
  - src-2026-12-07-huggingface-harness-adapters-for-all
  - src-2026-12-08-weightspacelabs-theta
  - src-2026-12-15-huggingface-diffusersjs
  - src-2026-12-16-huggingface-tokenizers-v1
  - src-2026-12-17-ghosh-solaiman-evaluation-ecosystem
  - src-2026-12-17-hugging-face-smolswarm
status: active
---

# Hugging Face

## What it is

The dominant open model and dataset hub, and increasingly a publisher of ecosystem research and leaderboards in its own right.

## Why it matters here

Hugging Face plays two distinct roles in this vault, and they pull in interesting directions.

**As infrastructure**, it is the substrate almost every open-model source assumes. Model cards, config files, and dataset pages are the citations used throughout — [[Changyi Yang - Why MLA and MTP Fight Each Other]] reads head counts straight out of `config.json` files on the hub to ground its arithmetic, and [[Open Model Ecosystems]] is largely a description of activity that happens there.

**As a measurement authority**, it operates the leaderboards that decide what "state of the art" means for open models — which makes [[Hume AI - Measuring Benchmark Optimization in Speech Recognition]] notable. Rather than defending its leaderboard, Hugging Face co-authored the work showing that leading ASR models reproduce benchmark reference errors and detect which benchmark they are being tested on, then shipped the findings back into the product as a "Benchmark fitting" tab on the Open ASR Leaderboard with open-sourced scripts and un-normalised outputs. It also maintains the held-out private-data evaluations that the paper recommends as the remedy.

That combination — hosting the models, hosting the benchmarks, and publishing evidence that the benchmarks are being gamed — is what makes it a useful node rather than just a URL prefix. See [[Benchmark Optimization]].

## Notes

- [[Hugging Face - State of Open Models Summer 2026]] is the vault's ecosystem-survey source; its rankings inherit whatever measurement error [[Benchmark Optimization]] describes.
- Relevant properties: the Open ASR Leaderboard, the Far-field ASR Leaderboard, and the hosting of Real World VoiceEQ.

## The checkpoint format as an inter-stage interface

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] shows a role for the Hugging Face format
beyond distribution. In Granite's staged RL pipeline, each stage **exports its policy to Hugging Face
format when it finishes**, and that export becomes the base model for the next stage — with
Megatron-Bridge converting between Megatron and HF representations at every boundary.

The HF format is functioning here as an internal interchange standard inside a training pipeline, not
just as the way a finished model reaches the public. That is a quieter form of infrastructural
influence than the Hub: a serialization format that has become neutral enough that a team will
round-trip through it repeatedly during training, accepting conversion cost in exchange for clean,
inspectable, resumable stage boundaries.

The Granite 4.2 build report was itself published as a Hugging Face blog post rather than an arXiv
paper or a corporate release, which is the pattern several open-weight releases in this vault
follow.

## A training handbook published on the company's own platform

[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] follows the same pattern at book
length. Hugging Face researchers published it as a Space, presented as the sequel to their Smol
Training Playbook, which covered a dense model, and it links to the Ultrascale Playbook for each
parallelism technique. The handbook also sends readers to the company's own tools. Trackio,
Hugging Face's open-source experiment tracker, has an API that mirrors `wandb` and logs to a local
database that can be synced to a Space. Hugging Face Jobs runs a Docker image and a command on
Hugging Face's machines, billed by the minute; among its largest options is `h200x8`, eight H200s
of 141 GB each, and a job stops after 30 minutes unless a different timeout is set. The training
commands themselves are built on NVIDIA's Megatron-LM at a pinned commit, so the platform supplies
publishing, tracking and rented hardware rather than the training framework. See
[[Mixture of Experts]].

## Compiled artifacts from another framework

[[PyTorch - ExecuTorch WebGPU - PyTorch Models on the GPU, in the Browser]] shows the Hub carrying
artifacts that are not in Hugging Face's own format. ExecuTorch's browser-ready models are published
as `.pte` files in `executorch-community` repositories, each with a model card and the exact export
recipe. The infrastructure role described above therefore extends from checkpoints to compiled
runtime files for [[PyTorch]]'s ExecuTorch runtime. See [[On-Device Reasoning]].

## A post-training recipe run on its own stack

[[Hugging Face - Introducing Harness Adapters]] adds a third role beside infrastructure and
measurement: Hugging Face as a lab publishing a full agentic-RL recipe built from its own products.
In the post's words, "Datasets, training and agent rollouts all happen on the Hub in Jobs using
TRL's `AsyncGRPOTrainer`, OpenEnv and harbor." The task set combines Hub environments with
Tasksmith, a pipeline in Hugging Face's Repo2RLEnv, is screened with `openenv validate`, and is
released as `harness-hub/agentic-coding-envs`, with **871** tasks from **35** repositories. The
adapters, GGUFs, RL tasks and safeagents plugin are published as a Hub collection. The safeagents
tool checked **1.3M** tool calls during training and blocked **647**; that the model became "safer
and safer" is the authors' reading of a chart.

The measurement role recurs inside the same post. Its wrong-answer controls caught a Terminal-Bench
2.1 verifier (regex-log) that accepted known-wrong answers, the same habit of auditing benchmarks as
the ASR work above. The headline result, Qwen3.8-27B under the pi harness rising from **39%** to
**55%** pass@1 on Terminal-Bench 2.1, is first-party and single-attempt, and several counts in the
post do not reconcile. See [[Harness Optimization]], [[Parameter-Efficient Fine-Tuning]] and
[[RL Environment Design]].

A follow-up, [[Hugging Face - Harness Adapters for All]] (December 7, 2026), widens the recipe from
three harnesses on Qwen3.8-27B to six on Inkling 2 Mini: Pi, Hermes Agent, Codex CLI, Oh My Pi,
OpenCode and DeepSeek Harness. Adapters are published under the `harness-hub` organization, and
about 200 community runs are browsable under a `harness-adapter` Hub tag. The post adds the
UltraTerminal task inventory ("~5k tasks in Harbor format"), a GRPO troubleshooting list built from
harness bugs Hugging Face fixed in OpenEnv, and a tutorial for training an LFM3-1.7B adapter for Pi
"at around $10" on Hugging Face Jobs. Headline: the Pi adapter "solved 70.8% of the 89 tasks in at
least one of three attempts" on Terminal-Bench 2.1, against 56.2% for the base. The same post also
retracts part of its own efficiency story: at a 32k-token budget its `xhigh` Pi adapter for Qwen4
was matched (Terminal-Bench 2.1) or beaten (SWE-bench Pro) by simply lowering the base model's
effort, and the `xhigh` runs are now called "experimental previews". All figures are first-party.

## A day-0 model launch with an RL recipe attached

[[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] is a partner launch post in
which ten Hugging Face authors "collaborated with the Qwen Team to ship day-0 support" for
Qwen4-35B-A3B across transformers, llama.cpp, Llama App, vLLM, SGLang, MLX, Inference Providers and
Inference Endpoints, with a TRL fine-tuning recipe alongside (see [[Qwen]]). That TRL section trains
a LoRA adapter with `AsyncGRPOTrainer` to triage security alerts. On **12** held-out CyberDefense
Bench tasks the base model passed **4/12**, the update-50 adapter **6/12** and the update-100
adapter **3/12**: "The earlier checkpoint performed best on this sample, even as the overall
training reward trended upward." Twelve tasks cannot rank checkpoints, and the post describes its
reward two inconsistent ways (binary, then with a bonus for fewer tool calls). The useful lesson is
the authors' own: training reward did not track held-out success. As in the harness-adapter posts,
every number is first-party.

## The Hub as training data for a model of models

[[Weight Space Labs - Introducing Theta]] uses the Hub itself as a pretraining corpus. From **934k**
models storing safetensors weights with a parameter count, the authors kept **50,000**, scored on
popularity, originality, influence and documentation and balanced across text, vision,
vision-language and other domains: about **170B** weight tokens, roughly **90 TB** in float16. The
resulting Theta-200M, 1B and 3B are released on Hugging Face under `weightspacelabs`, and the
acknowledgements thank Hugging Face "for hosting the models this work learns from". The post's Hub
statistics (lineage shares, weight growth) are recorded on [[Open Model Ecosystems]]; the method is
on [[Weight-Space Programming]].

## December 2026: the browser and the tokenizer as first-class targets

Two December releases push Hugging Face's libraries outside Python. [[Hugging Face - Introducing Diffusers.js]] ports the Diffusers API to JavaScript on the company's own `@huggingface/kernels` WebGPU kernels (257 at release). It follows Transformers.js, which "was downloaded over 24.5 million times on npm" in October 2026. [[Hugging Face - tokenizers v1.0.0 Faster Correct Everywhere]] ships `tokenizers` 1.0.0, "up to 50× faster than 0.23", with WebAssembly bindings under 2 MB and a parity survey of 3,611 Hub tokenizers (99.99% identical IDs). Both use the Hub as their test corpus: curated checkpoints checked against Python in one case, the most-downloaded tokenizers in the other. Both are explicitly early: Diffusers.js is a preview, and transformers still uses tokenizers 0.23. See [[Diffusion Models]], [[SIMD]] and [[Software Performance Engineering]].

## Opening evaluations and training cooperative teams

[[Avijit Ghosh and Irene Solaiman - Mapping the AI Evaluation Ecosystem]]

The evaluator directory extends Hugging Face’s measurement work from leaderboard results to the
institutions producing them. Its contrast between academic and commercial publication of tools and
benchmarks shows why a Hub search alone would give a misleading picture of who saw unreleased models.

[[Hugging Face - SmolSwarm and Collaborative Self-Distillation]]

SmolSwarm pairs an open checkpoint with filtered training traces and evaluation code. The evaluation
reports aggregate generated tokens including messages separately from a replay of the longest chain of
dependent work, allowing the cost of communication and the benefit of parallelism to be examined
independently.

## Related pages

- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[IBM]]
- [[Hugging Face - State of Open Models Summer 2026]]
- [[Hume AI - Measuring Benchmark Optimization in Speech Recognition]]
- [[Benchmark Optimization]]
- [[Open Model Ecosystems]]
- [[Real-Time Voice AI]]
- [[Hume AI]]
- [[AI Knowledge Base Overview]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[PyTorch - ExecuTorch WebGPU - PyTorch Models on the GPU, in the Browser]]
- [[Mixture of Experts]]
- [[PyTorch]]
- [[On-Device Reasoning]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Harness Optimization]]
- [[Parameter-Efficient Fine-Tuning]]
- [[RL Environment Design]]
- [[Agentic Reinforcement Learning]]
- [[Qwen]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Hugging Face - Harness Adapters for All]]
- [[Weight Space Labs - Introducing Theta]]
- [[Group Relative Policy Optimization]]
- [[Reasoning Effort Control]]
- [[Weight-Space Programming]]
- [[Hugging Face - Introducing Diffusers.js]]
- [[Hugging Face - tokenizers v1.0.0 Faster Correct Everywhere]]
- [[Diffusion Models]]
- [[SIMD]]
- [[Software Performance Engineering]]
