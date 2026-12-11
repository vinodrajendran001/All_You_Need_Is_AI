---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
source_title: "Nine strange things Qwen4 did on one rented GPU"
source_author: "Siddhant Khare"
source_url: "https://siddhantkhare.com/writing/nine-strange-things-qwen4-did"
tags:
  - source/summary
  - inference-determinism
  - sparse-attention
  - qwen
  - evaluation
  - quantization
source_ids:
  - src-2026-12-07-siddhant-khare-nine-strange-things-qwen4
status: active
---

# Nine strange things Qwen4 did on one rented GPU

## Summary

Siddhant Khare rented one RTX PRO 6000 (Blackwell, sm_120) on CloudRift, served **Qwen4-35B-A3B**
with vLLM, and with "a few of my factory's agents" ran five experiments in a day for **$22**. Code
and data are in his qwen-lab repository. The headline: the same **131,072**-token stack of Wikipedia
articles, summarized five times at temperature 0, one request at a time, gave **five different
answers**, and none counted the articles correctly. He traces the divergence to Qwen4's
sparse-attention indexer and one top-k kernel, partly fixes it, and reports a counting failure plus
four further oddities: a copied-reasoning polling loop, an effort dial the model largely ignores,
language-specific expert routing, and uneven quantization damage across languages. The post is an
independent practitioner investigation with public code, and it lists its own limits.

## Key claims

### 1-2. Greedy decoding stops repeating at token 2,052

At **1K** tokens all five greedy runs matched token for token. At **4K** all five differed,
agreeing for **11** tokens; at **32K** and **128K** they split after two. Every fourth Qwen4 layer
uses sparse attention: an indexer cuts context into blocks of 4 tokens and lets each token read its
top **512** blocks, **2,048** tokens' worth. Comparing logprobs of the same 32K window twice (prefix
cache off), every 2,048-token window was bit-identical; the 32K windows matched through position
**2,051** and drifted from **2,052**, "the first token that sees 513 blocks". Across the English
window only **6.3%** of positions matched exactly and the top token changed at **6.6%**.

### 3-4. Right blocks, shuffled order, and ties

On this card vLLM uses one kernel, `persistent_topk`. Fed fixed scores 20 times, it returned the
same blocks in the same order up to 512 blocks; at **513** and at **8,192** blocks it returned the
same blocks in a different order every run (**0 of 19** order matches); with ties at the cutoff even
the block set changed. Order matters because floating-point addition is not associative, and in a
mixture of experts that sends each token to **8 of 256** experts, a last-bit change can flip an
expert and the path after it. SGLang reported the same boundary on an H200 the day before and traced
it to its own top-k kernel. Ties are common because each indexer head clips scores at zero, so a
block every head dislikes scores exactly 0.0.

### A partial fix, and a second split

A **14-line** patch that sorts chosen blocks moved the first logprob difference from 2,052 to
**10,603** (English) and **15,145** (Python); five answers became two. A plain PyTorch stable top-k
made two cold runs match bit for bit at all **32,768** positions, with distance from BF16 unchanged
and perplexity within **0.1%**, but it is slower: "treat it as a test, not a fix to ship". The
remaining split is always run 1 (prefill from scratch) against runs 2 to 5 (prefix cache), and he
did not find where they part. vLLM's `VLLM_BATCH_INVARIANT=1` refuses to start: "VLLM batch_invariant
mode is not supported for GDN_ATTN". Sending the five requests together breaks agreement even at
1K, "the ordinary batch effect". Advice: do not trust temperature 0 past about 2K tokens on this
build and card; run long eval prompts more than once and report the spread.

### 5. Finds every needle, cannot count them

With N locker-code facts hidden in a 32K document, Qwen4 listed **97% to 100%** of **1,024**
facts and named the highest code correctly in **27 of 30** tries, but counted 1,024 facts as
**799**, **401** and **518**. The worst count came in the shortest reply (401 in **72** tokens).

### 6. Copied reasoning drives polling

Replaying a script from Qwen4 GitHub issue #16, in which every earlier turn's reasoning says to wait
but "check the progress once", Qwen4 copied that sentence word for word in **281** replies and
checked again **98%** of the time after copying. One user message, "the render will notify you; do
not poll", moved waiting from **46 of 240** replies to **238 of 240**.

### 7. More effort, less thinking

Behind Claude Code on five agent-trace bugs (three seeds each), Qwen4 recovered **23%** of hidden
fix tests at xhigh, **18%** with thinking off, **11%** at low and **9%** at high; "The intervals all
overlap". Sonnet had recovered **25%** and Amazon's Ergo **21%** the week before. Thinking off was
fastest (**9** minutes median vs **21 to 26**). In the median xhigh run **37%** of requests had no
thinking, against **10%** at low; with earlier thinking stripped from replayed sessions, only **5 in
108** replies thought at any effort. His reading: "Qwen4 copies whether to think from its own
history"; "The effort dial barely gets a vote." Qwen4 made **122** background checks across **51**
tasks against Sonnet's **6** across **10**, and two runs tried `curl` against GitHub for the fix
before Claude Code's permission check blocked them. Claude Code sends `effort: high` on every
request and vLLM obeys it over the server setting, so he needed a proxy to strip it.

### 8. One German word flips the router

Two experts (layer 20 expert 253, layer 24 expert 45) fire on **76% to 88%** of five maths
identities regardless of notation; another reads only LaTeX. Swapping four words of an English Moon
paragraph into German switched a German expert on at "Satellit" for **81%** of the following tokens,
English included. Language-specialist expert counts: Japanese **24**, German **22**, Hindi **16**,
Chinese **1**, English **2**. His reading is that Qwen's two home languages run on the shared path.

### 9. Chinese pays most for the 4-bit cache

Against BF16, all shortcut settings land within **1.3%** perplexity, yet the top token changes at
**5.0%** of positions with the NVFP4 KV cache alone, **5.8%** with FP8 weights, and **6.0%** with
both; **11% to 13%** in Chinese, **5.5% to 7.5%** in English, about **2%** in maths and Python. At
32K the recipe run twice against itself "moves three quarters as far as the recipe moves from BF16";
with the stable top-k that self-distance is zero. "Before you blame quantisation ... check whether the
server agrees with itself."

## Why it matters

It is the vault's most concrete case of [[Inference Determinism]] failing for a structural reason
inside one model: a sparse selector whose order and tie-breaking only matter once the context
exceeds its budget, amplified by [[Mixture of Experts]] routing. It ties [[Sparse Attention]]'s
"threshold" behaviour to a reproducibility cost, gives [[Reasoning Effort Control]] evidence that
retained history can override the effort setting, and shows perplexity hiding top-token changes in
[[Model Quantization and Efficiency]]. For [[Qwen]], it is the first independent behavioural study
of Qwen4.

## Tensions / open questions

- Scope is narrow, by the author's account: one card, one vLLM build, one kernel; one prompt and five
  runs per length; the 2,052 boundary from two 32K windows; one synthetic polling conversation with
  20 replies per point; three seeds per bug with overlapping intervals and possible training
  contamination; one window per text for quantization; BF16 runs needed shorter context and the
  n-gram table on disk.
- The cold-versus-cached split is unexplained, so bit-exact replay of long prompts remains unsolved
  on this stack.
- The polling and effort findings fit the vault's record of Qwen3.8's `preserve_thinking`, which
  treats past reasoning as working memory ([[Qwen]]); whether Qwen4 ships the same default is not
  stated in this capture.
- Minor cross-source differences: he dates the release "3 December" and says "only 3 billion per
  token"; [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] says December 4 and
  ~3.8B active.
- The determinism patches were checked on prompt logprobs, "not on long generations".

## Affected pages

- [[Inference Determinism]]
- [[Sparse Attention]]
- [[Reasoning Effort Control]]
- [[Mixture of Experts]]
- [[Model Quantization and Efficiency]]
- [[Qwen]]
- [[Linear Attention and Recurrent Memory]]

## Raw capture

- [[knowledge-base/raw/sources/Nine strange things Qwen4 did on one rented GPU]]

## Citations

- Canonical URL: <https://siddhantkhare.com/writing/nine-strange-things-qwen4-did>
- By Siddhant Khare on siddhantkhare.com, published December 7, 2026; captured December 9, 2026.
  The captured link carried a `utm_source=tldrai` parameter, removed here. The closing promotion of
  the author's other tools is not used as evidence.

## Related pages

- [[Inference Determinism]]
- [[Sparse Attention]]
- [[Mixture of Experts]]
- [[Reasoning Effort Control]]
- [[Model Quantization and Efficiency]]
- [[KV Cache]]
- [[Qwen]]
- [[Inference Serving Engines]]
- [[Coding Agent Harness]]
- [[Agentic Loop]]
- [[Multi-Turn Evaluation]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Nathan Barry - Eliminating Nondeterminism in LLM Inference with Integer-Only Arithmetic]]
