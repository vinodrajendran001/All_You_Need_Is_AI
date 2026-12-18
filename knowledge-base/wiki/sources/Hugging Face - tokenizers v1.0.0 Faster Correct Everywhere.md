---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-huggingface-tokenizers-v1
source_title: "tokenizers v1.0.0: Faster. Correct. Everywhere."
source_author: "Simon Brandeis, Arthur Zucker, Luc Georges, Lysandre (Hugging Face)"
source_url: "https://huggingface.co/blog/tokenizers-v1-release"
tags:
  - source/summary
  - tokenization
  - simd
  - performance
  - browser-inference
source_ids:
  - src-2026-12-16-huggingface-tokenizers-v1
status: active
---

# tokenizers v1.0.0: Faster. Correct. Everywhere.

## Summary

[[Hugging Face]] releases version 1.0.0 of its `tokenizers` library, first released in December 2019. The headline is "**up to 50× faster than 0.23**, with the same token ids in 99.99% of encodes". The post has three parts:

- **Faster:** seven optimisations, none of them a new tokenisation algorithm. They replace the regex engine, the hash tables and the allocation pattern around byte-pair encoding (BPE).
- **Correct:** a parity survey across 3,611 Hub tokenizers.
- **Everywhere:** new WebAssembly bindings under 2 MB, smaller wheels, and less memory.

The text credits the speedup to ideas borrowed from other projects: Parabix and a MICRO'25 paper for SIMD parsing, Swiss Tables and gigatoken for caching, and PtrHash for perfect hashing. It concedes that "other libraries are still ahead on some benchmarks". The 50× figure appears only as "up to", and the per-library throughput numbers sit in figures that the capture does not reproduce.

## Key claims

### Correctness survey

- IDs change deliberately in two places: "newer Unicode tables, and matching 0.22 where 0.23 had regressed".
- Pool: every distinct tokenizer among the 50,000 most downloaded Hub models, **3,611** tokenizers with **1.4 billion** monthly downloads. Three tests:
  - the **143** most used (90% of tokenizer downloads) on **4,047,185** FineWeb documents in **1,914** languages, **578,747,455** encodes
  - about **1,500** tokenizers with chat templates on **120,677** conversations, **9,150,779** encodes
  - all 3,611 on a 64,000-document sample plus Unicode edge cases
- "v1 gives exactly the same ids as 0.23 in 99.99% of encodes." An encode differs "when a single id differs anywhere in the document".
- Differences are "concentrated in rare scripts only on BERT-style tokenizers", including Newa, Cree, Telugu, Tamil, Thai and Hebrew.
- The appendix dates the run to **10 December 2026**. It compared 0.23.3 against **1.0.0-rc.6.dev.0**, a release candidate rather than the final 1.0.0.

### Footprint and platforms

- Python wheels for **16** platforms; Node.js bindings; and new `tokenizers-wasm` bindings "under 2 MB unpacked".
- The native library in the Python wheel is **2.1×** smaller on Linux and macOS (**1.7×** on Windows, **5×** on musl).
- "Llama 3's tokenizer keeps 9.8 MiB, down from 27.1 MiB in 0.23."

### Seven optimisations

1. **SIMD pre-tokenisation (`bitcannon`).** Hand-built splitters replace the regex engine for the GPT-2, Llama 3 (`cl100k`), gpt-oss (`o200k`), Tekken and Kimi K2 patterns. The text is classified into bitstreams 64 bytes at a time and the split rules run as boolean algebra. Offline Unicode tables total **35.5 KiB** and are generated to be "byte-for-byte identical to v0.23". The Oniguruma runtime dependency is gone, and the pre-tokenisation code is **13×** smaller.
2. **Perfect hashing (PtrHash).** A lookup reads "one 16-byte entry". GPT-2's index takes **16 KB** for 50,257 tokens (about 2.6 bits per token). Llama 3's 128,000 base tokens need **41.7 KiB**, and its four tables (**393,846** keys) need **128.2 KiB**.
3. **Added tokens.** An Aho-Corasick automaton is replaced by buckets keyed on first byte plus a 16-byte SIMD nibble scan. Llama 3's 256 added tokens use **18.7 KiB**.
4. **Caching before BPE.** At load, tokens whose text encodes to themselves are marked "foldable" and skip the merge loop entirely. That covers **49,912** of GPT-2's 50,257 tokens and all of Llama 3's and gpt-oss's. Character folding and a 65,536-entry per-thread word cache follow. "On English text, 9 pre-tokens in 10 fold, and only 3% reach the merge loop"; for Chinese and Russian, "16% to 54%" need it.
5. **Faster merges.** The 512 hottest symbols are renumbered into a **512×512** direct grid (**627.7 KiB**), and Llama 3's full `BpeTables` take **5.29 MiB**. Words up to 24 bytes use a rescanning loop and longer words a priority queue. The loop is "4% to 19% faster up to 12 bytes"; the queue is "1.6× faster at 28 bytes and 3× faster at 51".
6. **Zero allocations.** A 64-shard scratch pool means steady-state `encode_into` does "0 heap allocations and 0 bytes allocated".
7. **Threading.** Batches split into tasks of about 8 KiB. On a 28 MB Llama 3 microbenchmark with 32 threads, a batch ran **11×** faster than one thread. A long string with special tokens ran **7×** faster, and one without them "1×", because it is cut only at special tokens.

### What is missing

- "`1.0.0` does not expose a training API yet."
- Windowing and token byte offsets were not ported.
- "🤗 transformers still uses 0.23, because it relies on some of those missing features."
- C bindings are planned.

## Why it matters

Tokenisation runs on the CPU around every inference call. [[SIMD]] lists the tokenizer among the CPU-side work that "is usually the code least likely to have been vectorized" and asks how much of it is vectorizable. This release is a detailed answer for one widely used library. The gains came from data layout, caching and avoiding work first: fold tables and the word cache keep 97% of English pre-tokens out of the merge loop. That matches the ordering in [[Software Performance Engineering]], with SIMD applied where the data is regular.

The parity survey is the other contribution. A tokenizer change silently changes model inputs, so measuring 99.99% ID agreement across about 588 million encodes before release treats correctness as a measured property, not an assumption. That bears on [[Inference Determinism]]. The sub-2 MB WebAssembly build also removes one obstacle to the browser deployments recorded on [[On-Device Reasoning]].

## Tensions / open questions

- **"Up to 50×" has no stated baseline case.** The headline speedup is not tied to a tokenizer, language or input size in the text. Per-library numbers are in Figures 1 and 3 only. Figure 3 measured **1.0.0-rc.6**, not the final release.
- **Parity was checked on a release candidate.** The survey compared 0.23.3 with 1.0.0-rc.6.dev.0, and the post does not say whether anything changed between that build and 1.0.0.
- **Rare-script regressions remain.** The 99.99% figure is aggregate. The listed differences fall on rare scripts in BERT-style tokenizers, where an encode-level average hides per-language impact. They are tracked in three issues.
- **Not yet the default.** Until transformers moves off 0.23, most Python users keep the old path. The release also ships without training, windowing or offsets.
- **Competitors are faster on some benchmarks**, by the authors' own account, and the microbenchmarks for merges and threading are explicitly "not tokbench".

## Affected pages

- [[SIMD]]
- [[Hugging Face]]
- [[Software Performance Engineering]]
- [[On-Device Reasoning]]

## Raw capture

- [[knowledge-base/raw/sources/tokenizers v1.0.0 Faster. Correct. Everywhere.]]

## Citations

- Canonical URL: <https://huggingface.co/blog/tokenizers-v1-release>
- By Simon Brandeis, Arthur Zucker, Luc Georges and Lysandre on the Hugging Face blog, published December 16, 2026; captured December 18, 2026 (the captured link carried a `utm_source=tldrai` parameter, removed here). The clipped description is the generic Hugging Face blog tagline.
- Throughput method per the appendix: tokbench `measure encode`, single thread, AMD EPYC 7R13 on HF Jobs, with tokenizers 0.23.1 as the reference.

## Related pages

- [[SIMD]]
- [[Hugging Face]]
- [[Software Performance Engineering]]
- [[Mitchell Hashimoto - Everyone Should Know SIMD]]
- [[Inference Determinism]]
- [[On-Device Reasoning]]
- [[LLM Inference]]
- [[Hugging Face - Introducing Diffusers.js]]
