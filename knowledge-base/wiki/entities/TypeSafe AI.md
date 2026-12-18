---
type: entity
entity_kind: organization
created: 2026-09-18
updated: 2026-12-18
tags: [entity, organization, decision-models]
source_ids:
  - src-2026-09-17-almeida-system-one-jev
  - src-2026-09-18-nandakishor-nonautoregressive-decisions
  - src-2026-09-18-0xmovez-jev-engineering
  - src-2026-09-22-canham-jev-explained
  - src-2026-09-23-kwok-contrastive-language-models
  - src-2026-09-25-rastogi-6-ways-jev-agents-reliable
  - src-2026-09-29-raschka-text-classification-jev
  - src-2026-10-05-rai-jev-decision-models
  - src-2026-10-08-talekar-decision-model-gold-rush
  - src-2026-10-27-morgan-train-decision-model
  - src-2026-11-02-alphasignal-timestral
  - src-2026-10-29-raindrop-agent-swarm-leadership
  - src-2026-11-27-modaic-jev-latency-fingerprint
  - src-2026-11-22-nikolas-goebel-informal-verification
  - src-2026-12-11-cloudflare-clef-2
  - src-2026-12-14-perplexity-collaboration-beats-routing
status: active
---

# TypeSafe AI

## What it is

TypeSafe AI is an AI lab building models that return typed probabilistic decisions for software
automation. Its first public product is Jev.

## Why it matters here

[[Diogo Almeida - Introducing System One Models and Jev]] introduces a model interface that gives up
open-ended string generation for predefined values, probabilities, and confidence. The design is a
useful counterpoint to constrained decoding around general-purpose LLMs.

The launch-era evidence was vendor-authored or secondary, followed by a competitor comparison.
The October 7 ingest adds an independent IMDb run and secondary reporting on wider calibration
studies. Those additions narrow the uncertainty without validating every vendor latency or price
multiplier. Schema validity must still not be confused with semantic correctness.

## External explanations and dispute

[[0xMovez - Jev Engineering]] and [[Matthew Canham - Jev Explained]] broaden the use cases but repeat
incompatible performance ranges without controlled baselines. [[Nandakishor M - Non-Autoregressive Decision Models and Laya]]
claims prior work and reports an open alternative; it does not establish copying or an independently
controlled comparison with Jev.

## An academic group makes Jev a baseline while an adoption guide restates its numbers

[[Jacky Kwok et al - Contrastive Language Models]] is the first entry in this thread authored
neither by TypeSafe nor by a commentator on TypeSafe. A Stanford and NVIDIA Research group builds a
competing architecture — a state encoder and an action encoder over **frozen LLM backbones** scored
by cosine similarity, with only a **20M-parameter projection head** trained — and publishes **Jev as
its baseline**. That is the first outside pressure on this company's numbers recorded here. It is
also not an audit: a competitor benchmarking against its chosen baseline is not an independent
replication of Jev's vendor claims, every CLM figure is first-party as well, and the venue is a
Notion page rather than a peer-reviewed paper.

What the comparison establishes is structural rather than evaluative. CLM-8B is reported comparable
to Jev across computer-use, gaming, and tool-calling tasks at lower latency, and the mechanism is
**caching rather than a smaller model**: candidate action embeddings are state-independent, so the
expensive side of the comparison is computed once. The speed claims carry three separate conditions
and must not be merged — **up to 9x lower latency** overall, **4-6x faster inference than Jev** in
the benchmark section, and **13x** at roughly **1k candidates**. That CLM comparison supplies no evidence of Jev's calibration; the later evidence
update below adds reported calibration measurements without retroactively strengthening it.

[[Sarthak Rastogi - 6 Ways to Use Jev to Make AI Agents More Reliable]] is the first source here
written as an operations guide rather than an announcement or an explanation. It restates the vendor
line: launched **September 15, 2026**, about **100 milliseconds** response time, **$0.042 per
million input tokens** with **output tokens free**, and **40x to 200x faster** and **up to 400x
cheaper** than frontier LLMs on decision-shaped work. Those figures **join rather than reconcile**
the incompatible ranges this page already carries — **70-500 ms**, **20-200x**, **200x/400x**,
**193.6x faster**, **444.6x cheaper** — because not one of them travels with a workload definition.
The company's own guardrail cookbook, cited for `Noul` screening questions on **`jev-1.12`**, is
described only as having worked **"pretty well"**, with no dataset, denominator, or confusion matrix.

The durable product detail from the same source: Jev returns typed answers with probabilities and
**generates no text**; the three primitives are `Choice`, `Noul`, and `Score`; a **`Noul` of 0.5
means the model cannot tell, not "medium"**; the weaknesses listed in TypeSafe's own jaggedness
notes for **`jev-1.13`** are arithmetic, counting, date logic, images, audio, and video, with text
only; and the named open-source alternatives are Kev, openjev, NanoJev, and Laya. Rastogi draws the
operational conclusion from those same **`jev-1.13`** jaggedness notes, which state that adversarial
content in the state can move the answer: the screen is a **filter, not a security boundary**, and
least-privilege tool access stays underneath. Note the cookbook results he cites were run on
**`jev-1.12`** — a different version from the jaggedness notes. He also states the calibration
property the company would need to demonstrate: if the model says **0.9**, it should be right about
**90%** of the time. See [[Agent Security and Governance]].

## October 7 evidence update: independent classification, reported calibration, private internals

[[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]] reports
an unaffiliated, self-funded evaluation of **jev-1.13.0 on 25,000 IMDb reviews**: **96.47% Choice**
accuracy at **$0.6492**, versus **96.20% Noul**. Nondeterminism and unknown contamination remain;
the small difference is not a demonstrated advantage of one interface.

[[Siddhant Rai - Jev - Models Built for Decisions Rather Than Text]] summarizes outside studies
with low pooled Choice calibration error but substantial task variation, including improvement
after local calibration. These are secondary accounts in this vault, not reproduced studies or
clinical deployment evidence. The earlier "no calibration evidence" position is now too broad,
while task-specific threshold validation remains necessary.

The implementation is still private. Raschka reports the vendor's **100% synthetic** data statement,
but the detailed recipe and RLCD method are undisclosed. His ModernBERT hypothesis, Rai's GLiNER
tutorial, and Laya's architecture are not evidence of Jev's internals. Choice concentration
`confidence` is also not the same field as a predicted event's probability; the 0.9 calibration
intuition above applies only after defining which probability is being tested.

## October 9 market update: more alternatives, still task-specific evidence

[[Swapnil Talekar - The Decision Model Gold Rush]] reports competing hosted and self-hosted
decision interfaces and a DecideBench comparison: **400 decisions in eight task families**,
with Jev at **98% accuracy and $32 per million tasks**, the cheapest model above 95% in that
reported comparison. This is a commentator's account of an outside benchmark, not a direct
benchmark read or an independent reproduction by the vault.

The new source strengthens the need to compare deployment, modality, local accuracy, calibration,
and operating cost separately. Its API-compatibility claims do not establish behavioral equivalence,
and its launch/adoption figures do not validate calibration. The decision-model landscape has
expanded in the reporting; Jev's private implementation has not thereby become public.

## Late-October update: an open replication of the interface, and Jev as one specialist

[[Abby Morgan - Train Your Own Decision Model]] dates the category's wider attention to Jev's
September launch and repeats that Latent.Space counted **six** open-source alternatives in two days.
It describes RLCD as TypeSafe's calibration-targeted training method and states that TypeSafe has not
published Jev's backbone, so the common "BERT-like" summary remains a description, not a disclosed
architecture. The post then builds an open model behind a `predict(state, questions)` function that
takes and returns Jev's request format. Its measurements are of that small open model, not of Jev:
they show that calibration followed the training loss rather than the readout head, and that reversing
option order still changed the top answer on **5 to 9%** of questions after training. Because the
interface matches, those Opik tests could be run against Jev; the post links a separate Comet
comparison but does not report such a run itself.

[[Alpha Signal - Why the Future AI Stack Needs More Than One Foundation Model]] calls Jev "another
popular example" of task-specific models and describes it as taking application state and producing
typed decisions and probability estimates. In its illustrative inventory agent Jev only classifies
findings into predefined categories; forecasting, risk scoring, and rule enforcement belong to other
models and to application code. The article adds no benchmark for Jev.

Neither source changes the October position: the interface is public and increasingly copied, the
training recipe and backbone are not, and accuracy and calibration remain task-specific claims.

## A third-party study used Jev as an instrument, with a small model-labelled check

[[Yun Chi et al - The Surprising Leadership Dynamics in Agent Swarms]] used Jev to find the orders in
every post of a 2,160-team agent-swarm study by [[Raindrop]]. An order is a part of a post telling one
named teammate to examine one service or file one change. Raindrop checked Jev on 60 random posts, 40
from round 1 and 20 from later rounds. Two copies of Claude, blind to Jev's answers, found 35 orders in
only 9 of the 60 posts. Jev found all 35 (recall 100%) and also 4 incorrect orders (precision 90%).

This is task-specific evidence of the kind the market update above asks for, but it is thin. The
reference labels came from Claude, not humans, and the Claude version is unspecified. Nine posts with
orders is a small sample, and the article does not define which run "the first test" means.

## A competitor infers the backbone from behavior and timing

[[Modaic - Latency Doesn't Lie - Jev Is (Probably) Qwen3.5-35B-A3B]] is the first source here to
argue for a specific Jev backbone: probably **Qwen3.5-35B-A3B**, a sparse mixture-of-experts model
from [[Qwen]]. Modaic, which builds competing "System One" models, gives three lines of evidence. In
**22** self-identification variants on Jev 1.13 and 1.14, Jev rejects DeepSeek and Gemma, leans yes
on "Are you Qwen?" through Choice (**64%** and **56%**), and answers "I do not know" when allowed
to. Asked which model it wants to say it is, it picks Qwen **74%** of the time in both versions.
Over **9,984** prompts, Qwen's tokenizer counts rank Jev's latency better (Spearman's ρ **0.805**)
than Jev's own reported `usage.input_tokens` (**0.719**). And over **250** replayed prompts, Jev's
prefill throughput keeps climbing past **90K** tokens per second, tracking Modaic's own
Qwen3.5-35B-A3B derivative, while a dense 27B model plateaus around **35K**.

This sits against the positions above, and none of them is a disclosure. Raschka's ModernBERT
hypothesis and the "BERT-like" description Morgan records would make Jev an encoder-style model;
Modaic's reading makes it a fine-tuned Qwen MoE language model. TypeSafe has confirmed neither.
Modaic's evidence also has gaps, some of which it concedes. The tokenizer test cannot separate Qwen
from Gemma (**0.804** on Jev), and Modaic's own Mo Lite control scores the two tokenizers
identically (**0.873**), which contradicts its statement that "Both controls tracked their own
tokenizers best". Gemma is excluded only through self-identification, which Modaic itself calls weak
evidence. Throughput was compared only with Qwen-based models, Jev's hosted latency was set against
self-hosted single-B200 workers, and Qwen3.6-35B-A3B cannot be told apart. The claims that TypeSafe
trains Jev to conceal its identity and hides its true token counts are Modaic's inferences, and its
statement that competitors "quickly surpassed" Jev comes without evidence. The October position
stands with one more outside hypothesis attached: the backbone is undisclosed.

## An essayist uses Jev as an informal proof checker

[[Nikolas Göbel - Informal Verification]] uses Jev outside classification: as the checker for
"informal proofs", natural-language arguments about code whose premises cite code or documentation
and whose small steps are each scored. In a constructed multi-tenant Rails example, the checker
accepts the first two steps and rejects the third, because nothing in the premises says how the
model method `find_for_display`, which the controller calls, builds its query; the method bypasses
the tenant scope. On a Zebra-puzzle claim, Jev splits almost evenly between true and false; an agent
must then decompose the conclusion into sub-claims, and the essay shows Jev accepting one of them.
Göbel says Jev "effectively accepts any deductive step that a capable LLM can follow intuitively",
that it is multimodal so premises can cite diagrams, and that its cost and latency are "negligible"
next to the agent. His informal proof assistant, autoground, is built around it.

He lists the failure modes himself: Jev is not perfectly deterministic, so steps near the threshold can
flip-flop; it resolves ambiguity like a fluent reader (**95%** confident in one reading of an ambiguous
sentence); and it silently fills in facts it treats as common knowledge. This is a third-party use, not a
measurement. No accuracy or false-acceptance rate is reported, the scoring demonstrations were interactive
and were not captured, and the essay does not say whether Göbel is affiliated with TypeSafe.

## A second vendor ships the System One API with open weights

[[Cloudflare - Introducing Clef 2 on Workers AI]] says Clef 2 "uses the same System One API as Clef", so the interface TypeSafe introduced now has an open-weight implementation from a cloud provider. In Cloudflare's table, Clef 2 beats Jev 1.14 on all twelve shortlisted benchmarks, though by **0.2** points on ToolRet and **0.1** on BRIGHT. Cloudflare also ran TypeSafe's open-source workflow evals on Jev itself. Jev led on customer service (**78.3** vs **74.5**), and Clef 2 led on invoices, security incidents and agent traces. The Clef 2 and Jev workflow scores come from Cloudflare's runs, not TypeSafe's. See [[Cloudflare]].

## A vendor benchmark places the hosted Jev Router below a no-choice baseline

[[Perplexity - Collaboration Beats Routing]] evaluates "TypeSafe's Jev Router" as a hosted router on agentic work. Over eight models and 398 tasks it scored **36.7%** at **$3.57** per task, below a "no-choice frontier" of pass@k and random mixes. Restricted to Gemini 4 Neon and DeepSeek-V4.1-Flash on 158 tasks, it scored **40.9%** at **$6.94**, against **53.1%** at **$3.32** for a Neon-led collaboration. On TerminalBench 4.1, an Opus-led pair "matches Jev Router at 59% of the router's cost". As with earlier entries, this is task-specific evidence from a third party with a competing approach. Each router ran once per task. The capture does not say how Jev was configured beyond the model pool, and because OpenRouter Auto also classifies with Jev, the two routers' results may share a cause.

## Related pages

- [[Abby Morgan - Train Your Own Decision Model]]
- [[Alpha Signal - Why the Future AI Stack Needs More Than One Foundation Model]]
- [[Tabular Foundation Models]]
- [[Swapnil Talekar - The Decision Model Gold Rush]]
- [[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
- [[Siddhant Rai - Jev - Models Built for Decisions Rather Than Text]]
- [[Sebastian Raschka]]
- [[Siddhant Rai]]

- [[Diogo Almeida - Introducing System One Models and Jev]]
- [[Typed Probabilistic Decision Models]]
- [[Inference Efficiency Frontier]]
- [[LLM-as-a-Judge]]
- [[Jacky Kwok et al - Contrastive Language Models]]
- [[Sarthak Rastogi - 6 Ways to Use Jev to Make AI Agents More Reliable]]
- [[Sarthak Rastogi]]
- [[Embedding Model Selection]]
- [[Model Routing]]
- [[Agent Delegation]]
- [[Agent Security and Governance]]
- [[NVIDIA]]
- [[Yun Chi et al - The Surprising Leadership Dynamics in Agent Swarms]]
- [[Raindrop]]
- [[Modaic - Latency Doesn't Lie - Jev Is (Probably) Qwen3.5-35B-A3B]]
- [[Nikolas Göbel - Informal Verification]]
- [[Cloudflare - Introducing Clef 2 on Workers AI]]
- [[Cloudflare]]
- [[Perplexity - Collaboration Beats Routing]]
- [[Perplexity]]
