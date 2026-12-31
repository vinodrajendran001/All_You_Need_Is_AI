---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-23-fermion-research-neutrino-2
source_title: "Neutrino-2: Frontier 26B Reasoning in 4.8 GB"
source_author: "Fermion Research"
source_url: "https://www.fermionresearch.com/research/neutrino-2/"
tags:
  - source/summary
  - quantization
  - on-device
  - looped-transformers
  - kv-cache
  - speculative-decoding
source_ids:
  - src-2026-12-23-fermion-research-neutrino-2
status: active
---

# Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB

## Summary

This is [[Fermion Research]]'s own launch post for **Neutrino-2**, a sub-2-bit compression of
Inkling-2-Mini. The post says the model "is built on Inkling-2-Mini by Thinking Machines Lab" (see
[[Thinking Machines]]). It is first-party: every accuracy, speed and memory figure is Fermion's, and
competitor scores are partly rerun on Fermion's harness and partly copied from vendors' cards.

Footnote 1 describes the base as "a 26.4B reasoning model with a looped architecture". The official
release occupies **19.53 GB** and its 16-bit weights **52.14 GB**. Neutrino-2's canonical weight file is
`4,795,427,584` bytes, "4.80 GB, 4.07× smaller than the official release and 10.87× smaller than
16-bit weights". The headline rounds these to "**4.8 GB**" and "**11×**". The post gives no
bits-per-weight figure. On my arithmetic (4,795,427,584 bytes × 8 ÷ 26.4B parameters), the file
averages about 1.45 bits per parameter, with scales and metadata included.

The post argues that looped models are "the hardest kind of model to compress". "Part of the network
runs again and again on every token, so any error in that core is fed back into itself and compounds
across long reasoning chains." It says community builds "fall back to 4-bit and 8-bit for large parts
of the network and stall between 7 GB and 9 GB, still losing accuracy". The launch also ships
packed-weight kernels for Apple, ARM and NVIDIA hardware, a 131 MB speculative draft head, a KV-cache
compressor called Fermion-KV and an Apache-2.0 agent CLI, Collider.

[[Alpha Signal - Fermion Squeezes a 26B Reasoner Into 4.80 GB]] reported this post four days later.
The differences between the two are recorded on that page.

## Key claims

### Accuracy retained

- Across nine benchmarks Neutrino-2 averages **86.97** against the official release's **88.01**, which
  the post reports as "**98.8%**" retained.
  - It ties on MATH-500 (98.40).
  - It beats the release on HumanEval+ (93.29 vs 92.68), MGSM in 11 languages (89.78 vs 89.38) and BFCL
    (78.06 vs 76.13).
  - It loses on GSM8K (96.36 vs 96.44), MBPP+ (76.19 vs 76.46), MMLU-Pro (82.20 vs 84.05), IFEval strict
    (89.65 vs 92.98) and GPQA-Diamond (78.79 vs 85.61, 92.03% retained).
- Settings: "11,689 prompts, `B=30,000` thinking budget, sandboxed code execution for HumanEval+ and
  MBPP+", with prompt-strict IFEval. No confidence intervals are given.
- Neutrino-2 "finished all 11,689 evaluation prompts without a single repetition loop". Other sub-2-bit
  releases, the post says, "ban tokens to stop repetition loops, or unpack back to 56 GB to 112 GB
  inside server runtimes", and "The official model card warns that it can get stuck in long reasoning
  loops."

### Comparisons

- On the same suite, Majorana-1 (5.6 GB) retains 98.3% and LookAtMyQuant v4 (4.7 GB) 93.6%. The
  Bonsai 2.5, Majorana-1S and Loyal retention figures "are as reported by each vendor on its own
  benchmark suite".
- "Intelligence density" is Table 1's "MMLU-Pro + GPQA-Diamond Points per GB". Its values equal the
  two scores' average divided by size (my arithmetic for Neutrino-2: 80.5 ÷ 4.8 ≈ 16.8). The post
  calls Neutrino-2's **16.8** "the highest intelligence density of any open model available today",
  ahead of LookAtMyQuant v4 (16.3), Majorana-1 (14.3) and the official release (4.3).
- "At 4.8 GB it beats open models up to **142× its size**." Figure 5 takes one benchmark per rival
  from official cards, for example **+14.7** points on GPQA-Diamond over Mistral-Large-3 675B (682
  GB), which the figure's note calls "a non-reasoning instruct model", and **+2.7** on MATH-500 over
  Gemma 4 26B.
- Fermion ran Qwen4-35B-A3B ("**113.6 GB** in 16-bit", "56.8B parameters in all") on its own harness:
  "Neutrino-2 averages **87.0%** to Qwen4's **86.4%**." Figure 5b shows leads on IFEval (+9.7), MBPP+
  (+5.6), HumanEval+ (+2.4) and MATH-500 (+0.8), and deficits on GPQA-Diamond (−8.3), MMLU-Pro (−3.4),
  BFCL (−0.9), MGSM (−0.5) and GSM8K (−0.1). The prose lists only the leads.

### Speed

- Single-stream decode on a fanless **16 GB M5 MacBook Air**:
  - "up to **102.1 tok/s sustained**" with the draft head, on structured output at T=0.0;
  - **80.5** on math with thinking;
  - **44.4** without the head;
  - **17.3** on CPU cores alone;
  - single steps reach "150 tok/s".
- Rivals on the same laptop each ran on its native runtime: AtomicChat 26B **26.3**, Ministral-3 8B
  20.9, Unsloth 26B 20.7, LookAtMyQuant v4 19.0, Bonsai 2.5 27B **16.2**, Gemma 4 12B 14.0 and
  Loyal-Puli 30B 8.6. Liquid LFM2.5 24B Q4 ran out of memory. On these figures the post claims
  "over **6×**" Bonsai's speed and "nearly **4×**" that of "the fastest other 25B+ model".
- The draft head is **131 MB**, "just **2.7%** of the model's size", trained "on over **165 million**
  tokens" that Neutrino-2 generated itself. The pipeline "verifies up to 16 tokens in parallel", and
  "Neutrino-2 checks every drafted token before it is emitted, so accuracy is unchanged". The only
  drafting statistic is a τ the post does not define (8.28 on structured output, 4.97 on math).
- One H100 serves "**2,073 tokens per second**" at batch 288, using **78 GiB**.

### Memory

- Fermion-KV holds "the full **131,072-token** context in **6.3 GB** of total RAM (**6.5 GB** in
  balanced mode), leaving roughly 9.7 GB free. The cache itself takes just **0.85 GB**." It found "**6
  of 6** needles planted from 10% to 95% depth". At 65K context it prefills 1.85× and decodes 1.35×
  faster than FP16. Memory figures are in decimal GB.
- Figure 8 gives two comparison points. Neutrino-2 with standard FP16 KV needs **9.9 GB**. The official
  release with FP16 KV needs **24.0 GB** and fails against a "12.7 GB Metal working-set limit".
- Beyond Neutrino-2, Fermion reports 1.1× to 2.2× the throughput of stock CUDA-graphed BF16 "across
  **16 of 16** configurations" in a live H100 vLLM integration on Qwen3-8B. Over 40 held-out 16K
  documents on four models, it reports an average KL of 0.0021, beating SealKV on all four.

### Distribution and licence

- `pip install -U fermion-research` gives "local chat, a browser Studio, an OpenAI-compatible server,
  our compiled kernels and **Fermion-KV**". NVIDIA GPUs from Turing onward are supported ("6 GB GPUs
  run it with experts in system memory, 8 GB or more for full speed"), as are AMD and Intel GPUs via
  `--backend vulkan` and CPUs via `--backend cpu`.
- Collider is "open-source (**Apache-2.0**)", "runs 100% on your machine" and scores "**78.1% on
  BFCL**". It defaults to `medium` effort, `16,384` output tokens and a `4,096`-token thinking budget.
- The weights are "open under the **Fermion Community License 1.1**": free for research, education and
  personal use, and for companies "under US$1M annual revenue and under US$1M funding" ("Free
  (register once)"). Larger companies need a commercial licence. Faster "proprietary datacenter and
  edge kernels" are licensed separately, and enterprise deployments promise "**cutting inference costs
  by up to 90%**".

## Why it matters

The post sets four memory quantities side by side: a 4.80 GB file, a 6.3 GB working set at 131K
context, a 12.7 GB Metal limit on a 16 GB machine, and 78 GiB on an H100 at batch 288. These are the
distinctions [[Model Quantization and Efficiency]] and [[KV Cache]] keep drawing. Its speed argument
is about bandwidth: one-token-at-a-time decoding streams the weights, so speed depends on kernels that
never unpack them and on [[Speculative Decoding]]. It also gives [[Recursive Architectures]] a
compression-specific cost, since error in the repeated core is "fed back into itself". If the figures
hold, a model from the [[Thinking Machines]] Inkling line becomes, in Fermion's words, "your main
model, not your fallback" on a base laptop, the question [[On-Device Reasoning]] tracks.

## Tensions / open questions

- **Everything is first-party.** Four of the seven sub-2-bit retention figures are vendors' numbers on
  their own suites, so the retention ranking mixes harnesses. The "142×" margins use one benchmark per
  rival, and the largest is over a non-reasoning model.
- **The Qwen4 IFEval lead depends on the harness.** Figure 4 plots Qwen4-35B at **87.1%** on IFEval
  strict; Fermion's run in Figure 5b gives **80.0**. The post validates its harness on GPQA-Diamond
  (87.1% against "86.9% on Qwen's official card") but not on IFEval. The MBPP+ margin is +5.3 in Figure
  5 and +5.6 in Figure 5b.
- **The speed ratios set Neutrino-2's best workload against plain decode.** 102.1 tok/s is structured
  output at T=0.0; the rival figures carry no workload label. PrismML's default MTP build of Bonsai ran
  slower than the build plotted (10.3–11.5 tok/s in chat). The quality check behind the speed table is
  five prompts at 1,024 maximum tokens.
- **"Roughly 9.7 GB free" counts the laptop's 16 GB, not the 12.7 GB limit drawn in the same figure.**
  Neutrino-2 with FP16 KV (9.9 GB) also fits, so on this laptop Fermion-KV saves memory rather than
  making 131K possible. Its source has not shipped: the post promises a standalone technical release
  "in a couple of days", "with the standalone open-source release following shortly".
- **Defaults differ from the evaluation.** Collider thinks with a 4,096-token budget; the benchmarks
  used 30,000. The H100 figure is batch throughput with no per-request latency, and the "up to 90%"
  saving against "frontier APIs or standard open-weight serving" comes with no method or workload.
- **AtomicChat figures measure different things.** [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
  relays AtomicChat's claim of 122 tok/s for "its Inkling 2 Mini model" on an M5 Max with Atomic
  Engine, against 40 tok/s on stock llama.cpp. Fermion ran "AtomicChat 26B" in `llama.cpp` 1.2.0
  build `13368` on a 16 GB M5 Air (26.3 tok/s) and does not name that build's base model.

## Affected pages

- [[Model Quantization and Efficiency]]
- [[On-Device Reasoning]]
- [[Recursive Architectures]]
- [[KV Cache]]
- [[Speculative Decoding]]
- [[Thinking Machines]]
- [[Fermion Research]]

## Raw capture

- [[knowledge-base/raw/sources/Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]

## Citations

- Canonical URL: <https://www.fermionresearch.com/research/neutrino-2/>
- By Fermion Research (the capture's author field), published December 23, 2026 and captured December
  30, 2026. The source ID uses the publication date. The captured link carried a `utm_source=tldrai`
  parameter, removed here.
- The capture gives the weights as `huggingface.co/FermionResearch/Neutrino-2` and the base as
  `huggingface.co/thinkingmachines/Inkling-2-Mini`. Neither link was followed.

## Related pages

- [[Alpha Signal - Fermion Squeezes a 26B Reasoner Into 4.80 GB]]
- [[Fermion Research - Introducing Phonon Nano]]
- [[Fermion Research]]
- [[Thinking Machines]]
- [[Nikhil - Playing with Inkling-2-Mini]]
- [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
- [[Alpha Signal - How Looped Transformers Are Reshaping Local AI]]
- [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
- [[Alpha Signal - AtomicChat Atomic Engine Local Inference]]
- [[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]
- [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Model Quantization and Efficiency]]
- [[On-Device Reasoning]]
- [[Recursive Architectures]]
- [[KV Cache]]
- [[Speculative Decoding]]
- [[Mixture of Experts]]
