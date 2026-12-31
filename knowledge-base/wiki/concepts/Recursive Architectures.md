---
type: concept
created: 2026-05-18
updated: 2026-12-31
tags:
  - concept
  - architecture
  - reasoning
  - recursion
source_ids:
  - src-2026-05-18-alphasignal-return-of-recursion
  - src-2026-06-18-alyona-vert-recursive-self-improvement
  - src-2026-06-29-siddhant-rai-nested-learning
  - src-2026-07-27-neural-avb-looped-transformers
  - src-2026-09-02-raschka-astra-looped-transformers
  - src-2026-09-09-raschka-astra-looped-hidden-reasoning
  - src-2026-09-12-zhang-recurrent-looped-transformer
  - src-2026-11-09-erik-hoel-qualiaphobic-networks
  - src-2026-11-26-shiwei-liu-compression-to-looped-transformers
  - src-2026-12-24-alpha-signal-looped-transformers-local-ai
  - src-2026-12-23-fermion-research-neutrino-2
status: active
---

# Recursive Architectures

## Definition

Recursive architectures increase effective reasoning depth by repeatedly applying the same computational block or tightly coupled blocks over internal state, instead of relying only on a fixed stack of layers. In modern AI discussions, this usually means latent-space iterative computation rather than explicit token-by-token reasoning.

## Lineage

These models revive an older idea from recurrent neural networks and LSTMs: reuse parameters across time while updating a hidden state. Earlier recurrent systems struggled to train because unrolled loops made optimization unstable, but the core intuition remained powerful: if a model can revisit the same internal state multiple times, it can trade extra computation steps for stronger reasoning without needing a much larger network.

## Modern examples

### Hierarchical Reasoning Model (HRM)

HRM uses two coupled recursive modules: a slow high-level module for abstract planning and a fast low-level module for local computation. The L-module iterates on subproblems, then hands a stabilized result to the H-module, which updates the overall plan before sending back a refined objective. The reported result is a 27M-parameter system that reaches state-of-the-art ARC-AGI performance with only 1,000 training examples and up to 100× speedup over token-generating reasoning models on deterministic tasks.

### Tiny Recursive Model (TRM)

TRM strips HRM down to a single two-layer network with shared weights and full recursive looping. The key claim is that recursive depth matters more than hierarchical complexity. In the article's cited benchmarks, TRM outperforms HRM and larger frontier models with 87.4% on Sudoku-Extreme, 45% on ARC-AGI-1, and 85% on difficult maze navigation, despite using only about 5–7M parameters.

### RecursiveMAS

RecursiveMAS extends recursion beyond a single model into multi-agent coordination. Instead of exchanging text tokens at every step, agents pass latent representations to each other and only decode text at the end. The article reports up to 2.4× end-to-end speedup, 75.6% token reduction by the third recursion round, and 8.3% average accuracy improvement across code-generation and medical-reasoning tasks.

## Why recursive depth can beat layer stacking

Weight sharing lets a small model reuse the same learned transformation many times, so extra computation comes from more recursive steps rather than more parameters. For reasoning-heavy tasks, that can be more sample-efficient and computationally efficient than simply adding layers, especially when the problem benefits from iterative refinement. In effect, recursion turns time or loop depth into an additional reasoning resource.

## Relation to the broader vault

Recursive architectures matter here because they offer a different answer to the reasoning problem than token-heavy prompting or tool-driven loops. They do not replace general-purpose LLMs, but they suggest a complementary design space for specialized reasoning engines and agent systems. Their training and optimization questions also connect naturally to [[Reinforcement Learning]], especially when systems must learn how much computation to spend and how to improve multi-step behavior.

## Test-time updates as a recursive idea

[[Siddhant Rai - Nested Learning]] adds an adjacent variant of "reuse computation over evolving state": instead of looping the same block to deepen reasoning, the **Hope** architecture lets a bounded module update its own parameters during inference. The Titans lineage it builds on also revives the RNN-style "update a hidden state over time" intuition that this page traces — but here the state being updated is the *weights themselves*, via a learned update rule (self-modifying layers), not just an activation. The two ideas differ in what recurs (a fixed transformation over latent state vs a self-modified parameter state), but both trade extra inference-time computation for stronger adaptation. See [[Nested Learning]].

## Not recursive self-improvement

[[Alyona Vert - AI 101 - What is Recursive Self-Improvement]] makes a useful terminology distinction. Recursive architectures reuse computation over internal state to get more reasoning depth from a model. [[Recursive Self-Improvement]] is a broader research-loop idea where AI systems improve the process that creates future AI systems. The two ideas can interact, but they are not the same mechanism.

## The first shipped numbers: 22 layers twice, and where it stops paying

[[Sebastian Raschka - OpenAI Astra and Looped Transformers]] gives this page its first published operating point
from a released model. **Nanbeige4.2-3B**, pretrained from scratch on 28T tokens, reuses a **22-layer stack
twice for an effective 44 layers** without duplicating weights — storage and RAM stay flat while compute roughly
doubles, because the text passes through nearly twice as many layer applications. As far as the source knows it
is the first notable open-weight model to adopt the approach.

The trade-off curve is the more valuable part, because it says where the technique stops paying. Per Nanbeige's
technical report, **two passes gave the best trade-off and retained about 75% of the token efficiency** of a
standard architecture, while *"more passes gave barely any gains but made the training much slower and much more
expensive."* So recursion buys parameter efficiency at a measured cost in token efficiency, and the benefit
saturates almost immediately. That 75% figure is also evidence against the loose framing that looping "doubles
the model" — capacity gained by weight reuse is demonstrably not equivalent to capacity gained from new
parameters.

The source is equally firm about scale of the idea: reusing layers is *"just a tiny architectural tweak,"* not a
breakthrough, and the more sophisticated version already exists as the NeurIPS **Mixture-of-Recursions** work,
which adds a learned per-token router so easy tokens exit after one pass while harder tokens receive more.
Whether token-level adaptive depth beats a fixed two passes in practice, and at what routing overhead, is not
addressed.

Alongside [[Linear Attention and Recurrent Memory]]'s record of Qwen3.8's 3:1 hybrid ratio, this vault now holds
two shipped architectural operating points and **no ablation curve for either** — both are one lab's chosen point
on a curve nobody has published.

## Looping costs full unrolled compute, saves no KV cache, and only recently showed a compute win

[[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]] is the expanded follow-up to the short note already recorded here, and it makes the
trade-off worse than "compute for parameters."

**Nanbeige4.2-3B** applies the same **22-layer stack twice — 44 block applications** — roughly halving
transformer-block parameters. But compute is comparable to 44 *distinct* blocks, because backpropagation
runs through all 44. And critically, **there is no KV-cache saving: each pass needs its own entries.**
Nanbeige tried sharing the cache across loops and halving it, and the model performed worse. The parameter
saving is also smaller than the layer count implies, since embedding and output layers are about 25% of
the 3B total. Training from scratch beat upcycling, and two passes remained their preferred trade-off.

**The idea is eight years old.** Universal Transformers (2018) repeat a single block with adaptive halting
via a learned halting probability and a threshold.

**Deeper loops exist, but implementations lag designs.** **Ouro-Thinking 2.6B** applies a 48-block stack
four times — 192 applications — with a learned exit gate, yet the released Hugging Face implementation
"computes all four passes and then selects", so the advertised early exit buys no compute as shipped.

**Mixture-of-Recursions reverses its own conclusion at small scale.** MoR routes per token and compares
expert-choice against token-choice routing; it wins at larger scale and smaller compute budgets, but **the
135M model shows the opposite conclusion** — which Raschka generalises into a methodological warning about
"the importance of running some experiments at scale." The crossover mechanism is unexplained.

**Three research results bound what looping actually buys.** Geiping et al.'s latent-reasoning model (3.5B
on 800B tokens; 4 shared blocks sandwiched by 2 prelude and 2 coda blocks; loop count randomised in
training; adaptive KL-divergence stopping) shows the benefit is task-dependent: **HellaSwag levels off
after about 8 loops while GSM8K and HumanEval keep improving.** "Beyond Parameters: Virtual Logic Depth"
(June 2025) finds looping **leaves memorization capacity nearly unchanged but improves multi-step math** —
the cleanest available statement of the mechanism. And **SMELT** (September 2026), with compute-matched
MoE looped transformers up to 54B non-embedding parameters, reports **6.8–18% less training compute for
the same validation loss** — the first result making looping look like a win rather than a wash, and
recent enough to be unreplicated. A negative result sits alongside: the full-bandwidth transformer (August
2026) shortens MATH500 traces in a 1B base model via latent feedback, "but the effect disappears after
instruction tuning."

[[@neural_avb - What Are Looped Transformers|@neural_avb's looped-Transformer explainer]] supplies the
baseline these newer results must beat. At matched compute, prior work generally found that making a
conventional Transformer N times larger beats looping a smaller model N times; matched-parameter comparisons
hide the loop's extra FLOPs. Recurrent depth is also sequential, so every additional pass adds latency. The
same source identifies Loopie as a counterexample based on layer-local recurrence and MoE, consistent with
SMELT's newer result. The right claim is therefore not that looping always loses, but that weight sharing
needs a compute-matched result rather than a parameter-count win.

On the monitorability claim attached to looping in press coverage, see
[[Chain-of-Thought Monitoring]] — the architecture is not established as the cause.

## Residual design decides whether loops do useful work

[[Shiwei Liu - From Model Compression to Looped Transformers]] argues that "parameter reuse does not
automatically imply useful computation reuse". In Liu's experiments, uncontrolled residual
accumulation in looped models amplified variance growth and representation drift, and in MoE models
"shared routers could repeatedly choose similar experts". The depth-side mechanism, the Curse of
Depth, is on [[Transformer Architecture]].

**LOOM** replaces the loop residual with a normalized EMA (fixed β = 0.5, global plus per-loop
memory). At **700M** parameters and **10B** tokens, active experts were cut as loops were added to
hold per-token compute roughly constant.
- Five loops cut perplexity from **18.36 to 16.54** and raised zero-shot accuracy from **38.84% to
  39.53%**, using "about 7% more" compute than the baseline under the FLOP proxy.
- Four loops matched that **39.53%** at an exactly matched FLOP proxy.
- The gains "belong to the complete recipe", which also includes residual scaling, embedding
  re-injection and loop-specific routers.

It is another compute-matched win alongside SMELT, but it trades experts for loops rather than
model size for loops, so it does not answer the dense "N× larger versus N loops" baseline above.

**Latent overthinking**: extra loops can overwrite a solution already found, because the newest
state is the one carried forward. On Sudoku-Extreme:
- TRM peaks at **62.2%** exact accuracy at **468** executed layers, then falls to **58.1%** at
  **1,872**.
- InfiLoop, with learned decay and content weights, reaches **90.9%** at that depth.

This conflicts with the **87.4%** TRM figure recorded above from
[[Alpha Signal - The Return of Recursion]], probably a different setting, metric or variant. Neither
source reconciles them.

**FlashLoop** reports a training-free "roughly **6× KV-cache memory reduction**" across loops. That
qualifies the "no KV-cache saving" heading above, but by a different mechanism from Nanbeige's
failed cache sharing: token-sparse updates, loop-aware sparse attention and KV-residual
quantization, with accuracy described only as "largely preserving". All results are from the
author's group, with no outside replication. See [[Model Quantization and Efficiency]].

## Recurrence across the prefill-decode boundary

[[Yifan Zhang - Recurrent Looped Transformer]] proposes a different recurrence axis from repeated
layer stacks. A causal encoder builds global memory, while a recurrent decoder carries final hidden
state and layerwise sliding-window KV state across every prompt and response token. With 48 decoder
layers, temporal path length reaches `48t` after `t` tokens, although each token still executes a
fixed 96 logical blocks.

This is a design specification, not a demonstrated gain. Sequential state updates, full BPTT, and
state invalidation after parameter changes may dominate the claimed hardware and RL co-design.

## Recurrence as structure a theory of consciousness could use

[[Erik Hoel - Qualiaphobic Artificial Neural Networks]] gives recurrence a role this page has not
considered. Hoel lists a brain's "recurrency" among the internal data a theory of consciousness
might draw on, along with its dynamics, learning, and higher-order representations. In his proposed
ordering of systems by potential for consciousness, a single-hidden-layer feedforward network sits
close to a lookup table, while a recurrent network "would first need to be transformed into a
feedforward network via unfolding it". That unfolding is the same unrolling the Lineage section
above names as the old source of training instability.

In the vault's reading, this puts the page's main trend in tension with Hoel's program, which asks
for less internal structure. Looped transformers, recurrent decoders that carry state across
tokens, and modules that update their own parameters at inference all add internal dynamics. A
fixed-iteration loop can be unrolled into a deeper stack with tied weights, so it may sit no farther
from the anchor than a feedforward stack of the same depth. State carried across every token, as in
the recurrent looped transformer above, is closer to the recurrency Hoel lists. The paper does not
discuss looped models, autoregressive token feedback, or chain-of-thought, so it cannot say whether
these designs count, and no source in the vault measures what avoiding them would cost in
capability. See [[AI Consciousness and Moral Patienthood]] and [[Neural Network Fundamentals]].

## Fixed depth, adjustable depth and a retrofit

[[Alpha Signal - How Looped Transformers Are Reshaping Local AI]]

The loop count need not be baked into a checkpoint. Dory exposes one, two or four passes at inference,
while Inkling 2 Mini fixes three passes over only its middle twelve layers. Effective depth therefore
needs both a loop span and a pass count.

## A shared block also reuses its quantization error

[[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]] argues that approximation error in Inkling-2-Mini's repeated core can feed back into the next
pass. Fermion reports no repetition loops over 11,689 evaluation prompts after compression. That is
a useful behavioural check, but an output getting stuck is different from a layer being reused by
design. The report does not isolate the effect of recurrence at matched precision and depth.

## Related pages

- [[Latent-Space Reasoning]]
- [[Reinforcement Learning]]
- [[Nested Learning]]
- [[Alpha Signal - The Return of Recursion]]
- [[Recursive Self-Improvement]]
- [[Alyona Vert - AI 101 - What is Recursive Self-Improvement]]
- [[Siddhant Rai - Nested Learning]]
- [[LLM Reasoning]]
- [[Agentic Loop]]
- [[Sebastian Raschka - OpenAI Astra and Looped Transformers]]
- [[Linear Attention and Recurrent Memory]]
- [[Chain-of-Thought Monitoring]]
- [[Sebastian Raschka]]
- [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
- [[Erik Hoel - Qualiaphobic Artificial Neural Networks]]
- [[AI Consciousness and Moral Patienthood]]
- [[Neural Network Fundamentals]]
- [[Shiwei Liu - From Model Compression to Looped Transformers]]
- [[Transformer Architecture]]
- [[Model Quantization and Efficiency]]
- [[Mixture of Experts]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
