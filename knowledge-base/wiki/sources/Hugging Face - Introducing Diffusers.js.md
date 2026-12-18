---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-15-huggingface-diffusersjs
source_title: "Introducing Diffusers.js: local image, video and music generation in your browser"
source_author: "Joshua (Xenova), Hugging Face"
source_url: "https://huggingface.co/blog/diffusersjs"
tags:
  - source/summary
  - diffusion
  - browser-inference
  - webgpu
  - on-device
source_ids:
  - src-2026-12-15-huggingface-diffusersjs
status: active
---

# Introducing Diffusers.js: local image, video and music generation in your browser

## Summary

[[Hugging Face]] releases **Diffusers.js**, "a JavaScript library that runs state-of-the-art diffusion models locally, in your browser at native speeds". It runs on custom WebGPU kernels. "There's no server and no API key, meaning none of your prompts or generations leave your device."

It ports the Python Diffusers API (`from_pretrained`, LoRAs, schedulers, CPU offload, seeded generators) to JavaScript. Models load straight from the Hub "in the formats their authors published", including GGUF, MLX 2-bit and bitsandbytes NF4, with no conversion step. The first release covers eight curated model families for images, video and music. Each was checked by comparing a seeded browser run against Python Diffusers.

On an M4 Max, per-step denoising time ranges from parity to **1.18×** faster than PyTorch's MPS backend on the same GPU and weights. The author treats small gaps as noise, and the comparison mixes float32 (browser) with bfloat16 (PyTorch). The post is written by Joshua (Hub handle Xenova), and the library follows Transformers.js.

## Key claims

### Why now

- Transformers.js launched in February 2023. "In October 2026 alone, it was downloaded over 24.5 million times on npm."
- Diffusers had to wait because "diffusion models are large", every model needed format conversion, and browser GPU code "was nowhere near fast enough".
- What changed is `@huggingface/kernels`: optimized WebGPU kernels on the Hub, "tested and benchmarked across real devices", **257** of them at release. Each model is implemented directly in JavaScript, so it "reads the same checkpoint files Python does".

### Getting started

- Install with `npm install @huggingface/diffusers@preview`. The API "may change between releases", so the post recommends pinning the exact version.
- It needs WebGPU, with Chrome or Edge recommended. Enabling `chrome://flags/#enable-unsafe-webgpu` turns on subgroup matrices "that our fastest kernels use". Without it, "everything still works, just slower".

### Eight curated models

| Model | Task | Format | Download | Licence |
| --- | --- | --- | --- | --- |
| Qwen-Image 2.1 Turbo | Text-to-image, editing | GGUF | 9.3 GB | Qwen research |
| FLUX.3 Klein | Text-to-image | GGUF | 13.1 GB | FLUX Kommunity |
| Ideogram 4.6 | Text-to-image | NF4 | 9.7 GB | Non-commercial (gated) |
| DreamLite | Text-to-image | safetensors | 3.6 GB | CC BY-NC 4.0 |
| Bonsai Image | Text-to-image | MLX 2-bit | 3.9 GB | Apache 2.0 |
| Kandinsky ImageSR 2.0 | Upscaling | GGUF | 4.4 GB | MIT |
| Wan 2.1 1.3B | Text-to-video | safetensors + GGUF | 6.7 GB | Apache 2.0 |
| ACE-Step 1.5 XL Turbo | Text-to-music | safetensors | 10.8 GB | MIT |

- Few-step LoRAs "make big models practical in the browser". Wan's CausVid LoRA brings it to **4** steps but is "licensed for non-commercial use only". Ideogram's DMD2 LoRA brings it "from 12 steps down to 2". Bonsai Image's default repository is `prism-ml/bonsai-image-ternary-4B-mlx-2bit`.
- Ideogram is gated. The post warns developers to ask for the access token at runtime and "never hard-code it or ship it in your bundle".

### Performance on an M4 Max

One denoising step, Diffusers.js against PyTorch 2.14 on MPS, same GPU and same weights:

| Model | Diffusers.js | PyTorch | Speedup |
| --- | --- | --- | --- |
| Qwen-Image 2.1 Turbo | 5.77 s | 6.56 s | 1.14× |
| FLUX.3 Klein | 3.56 s | 4.20 s | 1.18× |
| DreamLite | 276 ms | 280 ms | 1.01× |
| Kandinsky ImageSR 2.0 | 3.77 s | 3.83 s | 1.02× |
| Wan 2.1 + CausVid | 6.63 s | 6.63 s | 1.00× |
| ACE-Step 1.5 XL Turbo | 593 ms | 599 ms | 1.01× |
| Bonsai Image | 2.76 s | n/a | n/a |
| Ideogram 4.6 | 9.09 s | n/a | n/a |

- Method: the first step is skipped and the median of the rest is taken. Loading, shader compilation, prompt encoding and decoding are excluded. Both backend orders were run for three models.
- "Apart from Wan, PyTorch computes in bfloat16, and Diffusers.js in float32, as WebGPU doesn't currently support bfloat16."
- "Small differences can fall within run-to-run variation." On Wan, the browser took 6.61 and 6.65 s against PyTorch's 6.72 and 6.55 s, and "each backend was faster in one of the two comparisons".
- Bonsai and Ideogram have no PyTorch baseline. Python Diffusers cannot load the 2-bit MLX weights, and Ideogram's NF4 weights "run only in Ideogram's own code, on CUDA or ROCm".

### Python parity and limits

- Seeds: `new Generator().manual_seed(42)` "draws the same starting noise as PyTorch's CPU generator", and `new Generator("mps")` matches Apple's MPS backend.
- Other features: CPU offload, live previews through a tiny autoencoder, progress callbacks, `AbortSignal` cancellation, and `ModularPipeline`.
- Limits:
  - "Curated models only": other checkpoints "even of the same architectures, aren't accepted yet".
  - Multi-gigabyte first downloads.
  - "Browsers don't report how much GPU memory there is".
  - "One output per call".

## Why it matters

Diffusers.js joins [[PyTorch - ExecuTorch WebGPU - PyTorch Models on the GPU, in the Browser]] as a WebGPU model runtime in the browser, and it is the first in the vault for generative media. [[Paul Kinlan - In-Browser LLM Router Without Exposing API Keys]] keeps provider keys out of the page; Diffusers.js removes the provider altogether. The browser tab described on [[On-Device Reasoning]] now covers images, video and music, with a privacy property stated as a design fact: no server and no key.

The parity numbers matter more than the speedups. A WebGPU path within noise of native PyTorch MPS on the same Mac removes the main performance argument for a local Python install. The seed-matching and seeded-comparison gate also give [[Inference Determinism]] a concrete cross-runtime check.

For [[Diffusion Models]], few-step distillation LoRAs are what make browser generation practical. Their non-commercial licences are a deployment constraint the release surfaces but does not resolve.

## Tensions / open questions

- **The speed comparison mixes precisions.** Apart from Wan, which ran its float16 checkpoint, the browser computes in float32 and PyTorch in bfloat16. The browser's small lead is therefore not a like-for-like kernel comparison, and output equivalence across precisions is not reported beyond the pre-listing seeded check.
- **One machine.** All timings are on an M4 Max with experimental WebGPU flags on. There are no numbers for Windows or Linux GPUs, integrated graphics, or Chrome without the flag.
- **Licensing is mixed.** Three of eight defaults are non-commercial or research-only (Ideogram, DreamLite, Qwen research), and the step-reducing CausVid LoRA is non-commercial too. A commercial builder's usable set is smaller than the headline eight.
- **No end-to-end latency.** Per-step medians exclude loading and shader compilation, the costs a first-time visitor pays.
- **Memory is invisible to the page.** `checkAvailability` and offload are workarounds; the post gives no failure-rate data on consumer GPUs.

## Affected pages

- [[On-Device Reasoning]]
- [[Diffusion Models]]
- [[Hugging Face]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Diffusers.js local image, video and music generation in your browser]]

## Citations

- Canonical URL: <https://huggingface.co/blog/diffusersjs>
- By Joshua (Hub handle Xenova) on the Hugging Face blog, published December 15, 2026; captured December 17, 2026 (the captured link carried a `utm_source=tldrai` parameter, removed here). The clipped description is the generic Hugging Face blog tagline, not article-specific.

## Related pages

- [[Hugging Face]]
- [[On-Device Reasoning]]
- [[Diffusion Models]]
- [[PyTorch - ExecuTorch WebGPU - PyTorch Models on the GPU, in the Browser]]
- [[Paul Kinlan - In-Browser LLM Router Without Exposing API Keys]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Model Quantization and Efficiency]]
- [[Inference Determinism]]
- [[GPU Kernel Optimization]]
- [[Alpha Signal - Three New Efficiency Playbooks for AI Agents on Local LLMs]]
- [[PyTorch]]
- [[Apple]]
