---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-daniel-kang-formally-verified-zdr
source_title: "Formally Verified ZDR AI Inference"
source_author: "Daniel Kang"
source_url: "https://ddkang.substack.com/p/formally-verified-zdr-ai-inference"
tags:
  - source/summary
  - security
  - privacy
  - formal-verification
  - confidential-computing
source_ids:
  - src-2026-12-08-daniel-kang-formally-verified-zdr
status: active
---

# Formally Verified ZDR AI Inference

## Summary

Daniel Kang argues that "zero data retention" (ZDR) agreements "state a policy, but users still have
no evidence that the software handling their requests enforces ZDR". Trusted execution environments
(TEEs) narrow the gap but do not close it. Hardware attestation identifies *which* software is
running, yet "the software inside that environment can still disclose or retain data".

His group presents **Confine**, two designs that attach machine-checked proofs to attested software.
**Verity** is a purpose-built service that verifies Qwen3-0.6B inference *and* private response
delivery. **Bastion** proves confinement for an *unmodified* engine, llama2.c's `runq`, without
proving its output is correct. Both run in AWS Nitro Enclaves. They are research prototypes on small
models, with explicitly stated assumptions and exclusions. The post is a first-party account
of the authors' own work.

## Key claims

### Why contracts and attestation are not enough

- Incidents are cited from November 2026. Dragos "reported evidence of privacy failures across
  several inference providers, including requests specified as ZDR". OpenRouter then "removed 125
  inference endpoints from ZDR eligibility". Notion disclosed that Fireworks AI "retained data
  despite a contractual commitment to ZDR". MiniMax said its security system "saved links from
  prompts and later opened them". At Phala "an attacker could read inference requests despite the
  TEE hardware functioning as designed".
- Apple's Private Cloud Compute and [[Tinfoil]] are named as TEE services. The flaw named is general:
  hardware "could faithfully attest to the identity of an application without establishing that it
  respects ZDR".
- The authors' earlier audit, "Attested Code, Unattested Behavior", covered "six TEE-based systems" and found
  "nine recurring failure classes". Verification could pass "despite a model mismatch, unchecked
  generation settings, or missing evidence that the CPU and GPU participated in the same inference".

### Verity: verify the inference and its delivery

- **No cross-request contamination.** Verus (a Rust verifier) proofs track which KV-cache entries the current request
  initialized. Combined with proofs of the decoder, tokenizer, and greedy generation, two successful
  runs with the same request, model, tokenizer, and public resource limits "produce identical response
  bytes regardless of the previous contents of their designated inference buffers".
- **Leakage through work and access patterns.** For "prompts of at most 64 UTF-8 bytes and a fixed
  generation budget", each of "262 decoder rounds scans the embedding table and output vocabulary".
  Dummy rounds keep the work constant. Machine-code analyses show that selected routines follow the same
  branches and addresses for different private values.
- **Delivery.** The client checks Nitro attestation, then opens a Noise channel. A symbolic theorem
  and CryptoVerif proofs cover the protocol.
- **Residual data.** The lifecycle controller allows at most one worker per invocation, and that
  worker handles at most one request. The analysis still found "8,168 bytes of decoder stack memory
  that remain uncleared". The authors add that "this does not establish that an outside attacker can
  read those bytes".
- **Model and testing.** Qwen3-0.6B ("approximately 596 million parameters, all 28 decoder layers",
  ≤2,048 tokens). More than 36 million logits passed tolerance checks, and more than 23,000 tokenizer
  cases matched exactly. Three fresh launches of a non-debug enclave returned "2 + 2 equals 4.", with
  the test client on the enclave's own host.
- **Application theorems.** In an instruction-count model, "the operator has zero advantage". That
  model excludes memory addresses, kernel execution, and elapsed time. With timing included, the
  theorem is "conditional", and it "needs deployment evidence before it yields a numerical security
  bound".

### Bastion: confine an existing engine

- Bastion targets unmodified llama2.c `runq` running 8-bit Llama-2-7B. A Lean theorem over "the exact executable,
  including the C library code" restricts it to "fifteen permitted kinds of system calls" with a
  "512-step budget". The engine "cannot create, modify, or delete files", cannot open network
  connections or start processes, and writes at most 13,848 bytes to a private pipe. Two clean builds
  "produced an identical 107,096-byte executable". The proof works on the executable rather than the source
  because compilers can remove erasure code.
- The gateway (`zdr-gate`) runs as PID 1 with HPKE and serves one session per enclave. It uses "a 500-second
  processing slot and a padded 13,857-byte reply body". Weights arrive encrypted, so the operator
  does not see them.
- Whole-enclave theorems: **zdr** limits outgoing bytes to public frames or fixed-size encrypted
  frames. **faithful** binds each reply to the actual engine run. The confinement theorem is
  established "without proving that its output matches a transformer specification".

### Scope

Both designs "rely on sound proof checkers and models that accurately describe the deployed CPU and
operating system, as well as platform isolation and secure cryptography". "Whole-service
side-channel protection remains outside these guarantees."

## Why it matters

[[Confidential Computing]] separates identity and admission, runtime exposure, and application authority and
correctness. Kang's contribution sits in the gap between the first and third. Attestation proves
identity, and Confine proves what that identity does with data. It also extends the vault's point that a
[[Tinfoil]]-style line-count reduction "is therefore a scoped reduction ... not formal verification".
Confine is the formal-verification step, at a much smaller scale. Bastion shows a privacy proof does not require
a rewritten engine, while Verity shows that a correctness proof does.

## Tensions / open questions

- The scale gap is large. Verity handles 64-byte prompts on a 0.6B model, and Bastion an 8-bit
  Llama-2-7B on llama2.c compiled for x86-64. Neither design describes a GPU path. Whether proofs of
  this kind extend to batched, cache-sharing, multi-tenant production engines
  is open.
- One request per enclave rules out the prefix caching that agentic serving relies on (see
  [[Eric Zhang - Inference Routing]], where 95%-99% of agentic tokens are cached input).
- The timing guarantee is conditional, and 8,168 uncleared bytes remain. The proofs move trust to
  the checkers, the CPU/OS models, and Nitro, but they do not remove it.

## Affected pages

- [[Confidential Computing]]
- [[Tinfoil]]
- [[OpenRouter]]

## Raw capture

- [[knowledge-base/raw/sources/Formally Verified ZDR AI Inference]]

## Citations

- Canonical URL: <https://ddkang.substack.com/p/formally-verified-zdr-ai-inference>
- By Daniel Kang on his Substack, published December 8, 2026; captured December 9, 2026 (the
  captured link carried a `utm_source` tracking parameter, removed here). Bastion is described as
  developed with Intrinsic Technologies. Incident details are relayed from the linked disclosures.

## Related pages

- [[Joe Lothan et al - Less Is More - From 1M Lines of Firmware to 300 of Assembly]]
- [[Agent Security and Governance]]
- [[KV Cache]]
- [[Apple]]
- [[Eric Zhang - Inference Routing]]
