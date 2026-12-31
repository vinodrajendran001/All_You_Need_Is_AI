---
type: entity
entity_kind: publication
created: 2026-05-13
updated: 2026-12-31
tags: [entity, newsletter, system-design, engineering]
source_ids:
  - src-2026-05-04-bytebytego-llm-tool-use-mcp
  - src-2026-05-21-bytebytego-batch
  - src-2026-05-28-bytebytego-airtable-search
  - src-2026-06-10-bytebytego-token-spend-routing
  - src-2026-06-24-bytebytego-llm-vs-slm
  - src-2026-08-12-bytebytego-knowledge-distillation
  - src-2026-08-12-bytebytego-semantic-feed-retrieval
  - src-2026-08-18-bytebytego-waymo-vs-tesla
  - src-2026-08-19-bytebytego-inkling
  - src-2026-08-20-bytebytego-graphrag
  - src-2026-08-24-bytebytego-ollama-vllm-sglang
  - src-2026-08-25-bytebytego-stealing-reasoning-traces
  - src-2026-08-26-bytebytego-how-to-make-llms-3x-faster
  - src-2026-07-16-bytebytego-rlhf-vs-dpo
  - src-2026-09-01-bytebytego-shrink-language-model
  - src-2026-08-31-bytebytego-chatbot-request-lifecycle
  - src-2026-09-02-bytebytego-rag-embedding-model
  - src-2026-09-07-bytebytego-llm-error-handling
  - src-2026-09-09-bytebytego-model-routing
  - src-2026-09-14-bytebytego-llm-judge-health
  - src-2026-09-15-bytebytego-llm-memory-goldfish
  - src-2026-09-16-bytebytego-needle-haystack-retrieval
  - src-2026-09-22-bytebytego-openai-gpt-live
  - src-2026-09-23-bytebytego-model-customization
  - src-2026-09-21-bytebytego-big-model-cheap-hardware
  - src-2026-09-30-bytebytego-doordash-agent-gateway
  - src-2026-10-05-bytebytego-lost-middle
  - src-2026-10-06-bytebytego-sycophancy
  - src-2026-10-08-bytebytego-netflix-genrec
  - src-2026-10-12-bytebytego-energy-based-reasoning
  - src-2026-10-17-bytebytego-chunking-strategies
  - src-2026-10-19-bytebytego-uber-genie
  - src-2026-10-21-bytebytego-prompt-vs-semantic-caching
  - src-2026-10-26-bytebytego-salesforce-agent-stack
  - src-2026-10-27-bytebytego-apple-on-device
  - src-2026-10-28-bytebytego-uber-mcp-gateway
  - src-2026-11-03-bytebytego-nemotron
  - src-2026-11-04-bytebytego-netflix-performance-agents
  - src-2026-11-10-bytebytego-linkedin-ai-code-review
  - src-2026-11-11-bytebytego-github-copilot-rust-port
  - src-2026-11-15-bytebytego-ep233-kubernetes
  - src-2026-11-18-bytebytego-thinking-more-dumb
  - src-2026-11-24-bytebytego-doordash-dispatch
  - src-2026-12-31-bytebytego-doordash-store-ranking-transformer
status: active
---

# ByteByteGo

A popular engineering newsletter and publication focused on system design, software architecture, infrastructure, and increasingly AI-in-production topics. It is known for clear visual explanations of complex engineering concepts using diagrams and step-by-step breakdowns.

## Why it matters to this vault

ByteByteGo now anchors two distinct branches in this knowledge base.

The first branch comes from [[ByteByteGo - Connecting LLMs to the Real World]], which serves as a primary source for understanding [[Tool Use and Function Calling]], [[Model Context Protocol]], and the [[Agentic Loop]].

The second branch comes from [[ByteByteGo - System Design and AI at Scale (May 2026 Batch)]], a composite batch of eight articles covering Netflix multimodal search, Snap’s Bento inference platform, Grab’s production AI agents, Figma’s MCP-backed design workflows, Amazon’s COSMO recommendation system, Instacart’s hybrid search stack, DoorDash’s modular onboarding architecture, and Alex Xu’s monolith-vs-microservices-vs-serverless comparison. Together they reinforce ByteByteGo as a continuing high-signal source for production system-design patterns rather than a one-off explainer source.

A third, newer standalone source, [[ByteByteGo - How Airtable Built the Search Layer]], extends ByteByteGo's coverage into vector infrastructure and semantic search operations, focusing on why Airtable combined one-partition-per-base isolation, hierarchical partition caps, HNSW indexing, and hot/cold memory tiering for AI retrieval.

A fourth standalone source, [[ByteByteGo - Token Spend Out of Control - The Case for Smarter Routing]], extends ByteByteGo's coverage into **agent economics and routing infrastructure**. Its key contribution is to treat model routing as production control logic rather than a pricing trick: gateways, decision layers, mode-based routing, tier selection, and budget-aware spend governance become first-class system design topics for agent loops.

A fifth standalone source, [[ByteByteGo - Large Language Models vs Small Language Models]], extends that economics branch into the model-design layer. It explains how deployment target, inference economics, and training budget push teams toward [[Small Language Models]], large models, or hybrid systems that use small models as routers, guardrails, and drafters around larger cores.

Two August 12 sources expand both branches. [[ByteByteGo - How Big Models Teach Small Models to Be Smart]] explains output-, feature-, and synthetic-data [[Knowledge Distillation]], while [[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]] compares three large-scale [[Semantic Recommendation Systems]].

Four August 24 sources extend the publication's architecture coverage into [[Autonomous Driving Systems]], Inkling's sparse customization design, local/global GraphRAG, and workload-oriented inference-engine selection. Their value is comparative orientation; product boundaries and company claims still require primary, current evidence.

## Security and research explainers

Alongside the system-design material, ByteByteGo also walks through security research. [[ByteByteGo - How to Steal an AI Model's Private Thoughts]] explains an August 2026 paper from MATS Research, the ELLIS Institute Tübingen, and the Max Planck Institute for Intelligent Systems on extracting hidden reasoning from encrypted provider blocks, and seeds [[Reasoning Trace Privacy]].

The usual caveat applies with more force here than on architecture posts: the publication carries its own disclaimer that its content is assembled from publicly shared details and invites correction. Specific figures — leak counts, accuracy deltas, extraction costs — should be attributed to the underlying paper (arXiv:2608.09867) rather than to this explainer.

## Inference-efficiency explainers

[[ByteByteGo - How to Make LLMs 3X Faster]] covers speculative decoding. It is a useful illustration
of what this publisher is and is not good for. The mechanism walk-through — bandwidth wall, parallel
verification, the accept/reject rule — duplicates material the vault already held from primary
implementation write-ups. What it added was **collected reporting**: DeepSeek's production acceptance
rates for DeepSeek-V3, QuantSpec's self-drafting numbers, batch-size scaling from an unnamed
evaluation, and how vLLM's draft-length control actually behaves.

That is the characteristic contribution pattern for this source in the vault. ByteByteGo aggregates
figures scattered across papers, model reports, and serving-engine documentation into one place,
which is genuinely valuable, but the figures are second-hand and often uncited — the batch-scaling
result arrives with no study named, no hardware, and no draft configuration. Its headline "3X" is
also unsupported by anything in its own body, where the reported range is 1.21×–2×.

## The alignment stage uses different feedback signals

[[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]] is the outlet's clearest contribution to
this vault's post-training material. It contrasts reference-answer imitation with explicit
pairwise preferences. That motivates [[Direct Preference Optimization]] without proving that SFT
cannot learn preferences represented in its demonstrations.

The piece warns that both RLHF and DPO can inherit biased comparisons. The later
[[ByteByteGo - Why LLMs Agree With You Even When You Are Wrong]] qualifies the earlier framing:
sycophancy also appears before RL and optimization effects vary. The source-backed conclusion is
that preference signals can amplify agreement bias, not that every method necessarily has the
same pathology or that RLHF is its sole origin. See [[Reward Design for RL]].

## The September 2026 explainer run

Three consecutive posts extended ByteByteGo's coverage across compression, serving and retrieval, and are
worth reading as one arc: each takes a component practitioners treat as a black box and shows what choosing it
badly costs.

[[ByteByteGo - How to Shrink a Language Model Without Making it Too Dumb]] works quantization, pruning and
distillation at arithmetic granularity — the exponent/mantissa split that explains BF16's dominance, and the
**per-block scale factor** that explains why quantized checkpoints are not portable across runtimes. Its
durable contribution is a damage profile: compression preferentially destroys **multi-step logic** while
fluency survives, which is the direction hardest to detect from sample outputs.

[[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]] traces the ~12 stages
between Enter and the first token, and is the most number-dense of the three: an input safety classifier
costing **24% compute and +0.38pp false refusals** before a cascade brought it to ~1% and 0.05pp;
**continuous batching worth up to 23×**; **paged KV blocks cutting waste from 60–80% to under 4%**; and the
finding that **temperature 0 is not deterministic** because numerics depend on batch composition, with ~80
distinct completions from 1,000 identical prompts.

[[ByteByteGo - Why Your RAG System Is Only as Good as Its Translator Model]] argues the embedding model, not
the generator, bounds RAG quality — **"A better language model cannot repair bad retrieval"** — and gives
seven failure modes plus the migration cost that makes the choice a one-way door. It anchors
[[Embedding Model Selection]].

The standing caveat applies to all three. These are explainers written "based on publicly shared details",
with no benchmarks and, in the chatbot post, several striking figures presented **without attribution to a
specific paper or vendor**. They are strongest as mechanism and weakest as citation.

## Two September 2026 systems explainers: LLM error handling and model routing

ByteByteGo contributed two pieces in this batch, both in its characteristic mode — taking a pattern that
is already folklore among practitioners and giving it a named structure.

[[ByteByteGo - How to Deal With Errors and Failures in LLM-Powered Applications]] treats LLM calls as an
unreliable dependency and applies the distributed-systems playbook: classify failures by whether a retry
can help, use exponential backoff with jitter, circuit-break on sustained failure, and degrade to a
smaller model or cached answer rather than to an error page. Its most transferable point is that
**LLM failures are frequently silent** — a confidently wrong answer returns HTTP 200 — so the usual
transport-level error signals do not cover the failure surface.

[[ByteByteGo - How Smart Model Routing Can Cut LLM Costs by 10X]] makes the case that most production
traffic does not need the frontier model, and lays out the routing taxonomy (rule-based, classifier,
cascade, learned) with the cost arithmetic behind the 10x claim. The caveat it supplies is the one worth
keeping: a learned router **inherits its judge's bias**, so "if the evaluation method rewards fluent
answers rather than correct ones, the router can learn the wrong lesson."

Both are explainer-grade rather than primary sources — the numbers are illustrative of the pattern rather
than measured from a named deployment, and the vault records them that way.

## Memory, retrieval, and evaluation as one application loop

Three September explainers form a coherent application layer. [[ByteByteGo - Do LLMs Have the Memory of a Goldfish]]
separates temporary context from externally stored memory; [[ByteByteGo - How LLMs Can Find a Needle in a Haystack]]
separates ANN recall from evidential relevance; and [[ByteByteGo - LLMs as a Judge - How to Know if Your LLM Is Healthy]]
places deterministic checks, calibrated judges, humans, and production monitoring around the result.
All three are conceptual tutorials whose numerical examples should not be mistaken for benchmarks.

## September 2026 systems explainers

[[ByteByteGo - How OpenAI Built GPT-Live]] covers full-duplex voice serving;
[[ByteByteGo - How to Customize a Model to Learn New Tricks]] separates prompt, retrieval, and
fine-tuning interventions; and [[ByteByteGo - How to Run a Big Model on Cheap Hardware]] organizes
local inference around memory, compute, and tiering. All three are explanatory secondary sources,
so illustrative numbers remain distinct from measured benchmarks.

## Gateway operations and two distinct reliability failures

[[ByteByteGo - How DoorDash Built a Toolbox for AI Agents]] extends the publisher's DoorDash
coverage from evaluation to shared tool infrastructure: registry versus proxy planes, curated
discovery versus call-time authorization, and explicit OAuth recovery. Adoption figures are
secondary reporting, and stronger cryptographic delegation and dynamic discovery remain planned.

[[ByteByteGo - The LLM Blindspot - Lost in the Middle]] and
[[ByteByteGo - Why LLMs Agree With You Even When You Are Wrong]] then distinguish failure to use
available evidence from agreeing with an unsupported user belief. These are pedagogical syntheses,
not fresh experiments. Position-controlled tests, valid-correction tests, and provenance matter
more than promoting a simplified attention or RLHF origin story into a universal mechanism.

## GenRec connects language-model training to a non-generative product interface

[[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]] extends the earlier
[[Netflix]] footage-search case into homepage ranking. GenRec verbalizes viewing context,
adapts an LLM to the domain and ranking task, then scores catalog items without generating
recommendation text. The useful shift is an output-head choice, not merely a shorter prompt.

The account links to Netflix's report and gives a four-week A/B-test scope, but remains secondary
reporting. Its small percentage improvements, one-third context/cost result, and claimed
significance retain their workload limits. The apparently unrelated Uber URL slug was checked
against the live Netflix article's title and canonical metadata rather than silently replaced.

## Energy-based reasoning separates interview claims from a teaching model

[[ByteByteGo - How to Build Models Without Language]] interviews [[Logical Intelligence]]
founder Eve Bodnia and uses Kona's Sudoku demonstration to motivate [[Energy-Based Model]].
The generic technical walkthrough explicitly does not disclose Kona's implementation.

The useful contribution is the separation of learned energy, inference-time search, and
independent constraint checking. The vendor's puzzle result is not general reasoning evidence;
GPU-time versus API-charge and mean-versus-maximum runtime figures do not license general
multipliers. Broad claims that language models cannot revise or verify are also narrower
than the tool/search systems already represented in this vault. The unrelated CI sponsorship
is not part of the source's evidence here.

## A weekly refresher issue supplies vocabulary, not measurements

[[ByteByteGo - EP229 Chunking Strategies for RAG-Based Agents]] is a different format from the
long explainers above: a weekly "system design refresher" that bundles short items after a
sponsored section. It defines eight chunking strategies, restates the Agent Skills loading
sequence, sketches neural translation under the label "not an exact map" of Google Translate's
current system, and compares PostgreSQL with MySQL. No item carries a measurement. Its value to
[[Retrieval-Augmented Generation]], [[Embedding Model Selection]], and [[Agent Skill]] is a shared
vocabulary for the decision space; judgments such as "high quality but expensive" remain
assertions.

[[ByteByteGo - EP233 Kubernetes Explained for Busy Engineers]] is a second issue in the same format. It traces how Kubernetes turns a `deployment.yaml`
into running pods (API server, etcd, controller manager, scheduler, kubelet, Service, Ingress or
Gateway), then covers single versus multi-agent design, the testing pyramid, deep-research sub-agents
and five guardrail layers. Again no item carries a measurement. The advice "Start with a single agent.
Move to multi-agent only when context or reliability become the bottleneck" is stated without
evidence, and the claim that multi-agent systems are "more reliable" is unsupported. The issue has a
source error: its Context Verification layer repeats the Input Screening text word for word. Its
Kubernetes walkthrough mentions no GPUs, which is the gap the vault's inference-routing sources fill;
see [[Kubernetes]].

## A named deployment is a different evidence class from an explainer

[[ByteByteGo - How Uber Built a Genie to Answer Questions Correctly]] is, like the DoorDash and Netflix
accounts above, a piece where the publisher walks a **named internal production system** rather than a
pattern. That changes what the standing caveat means. On the explainer posts the complaint is that
figures arrive unattributed; here they are attributed precisely — to **Uber**, who reported them — and
the publisher is relaying rather than measuring. Both the relay and the original are interested parties,
so every operating number on that page is **self-reported and unaudited**: approximately 45K
engineering-support questions a month across internal channels, 154 Slack channels and more than 70K
questions answered in the first year after a September 2023 launch, and a **48.9% overall
helpfulness/full-resolution rate with no stated baseline or comparison**.

The article's own restraint is the part worth keeping: it says plainly that "helpful" is not "fully
resolved", that a "Not Relevant" verdict often means the request was outside the assistant's role,
and that **"A source link doesn't guarantee that every statement is correct."** That is a sharper
qualification than most vendor engineering blogs supply.

One figure should not be used at all. The reported **~13,000 hours of engineering time saved** is
attached to a derivation that is **cut off mid-sentence in the vault's capture**, so neither the
method nor the assumptions behind it are recoverable. It is recorded here as unverifiable rather
than as evidence.

**Naming note.** The Genie in this article is **Uber Genie**, a Slack retrieval assistant over
internal documentation. It is unrelated to **Databricks Genie**, the text-to-SQL interface covered in
[[Text-to-SQL Agents]]. They share only a product name.

The durable contributions go to [[Retrieval-Augmented Generation]] — retrieved passages presented as
separate sub-contexts each carrying its source URL — and to [[Institutional Knowledge Agents]], where
the [[LLM-as-a-Judge]] loop scores the **source documents**, not only the answers.

## Prompt caching and semantic caching are two mechanisms with one name

[[ByteByteGo - LLM Prompt Caching Versus Semantic Caching]] is the publisher back in its usual mode —
no deployment, no measurements — but doing the thing it does best: separating two ideas that
practitioners routinely collapse. Prompt caching reuses intermediate computation for an exactly
matching input prefix and still calls the model; semantic caching reuses a prior **answer** for a
sufficiently similar request and can skip the model entirely. The full treatment, including the
scoping, freshness, and invalidation consequences, lives in [[Semantic Caching]].

Its evidence profile matches the pattern already recorded above. The only hard numbers are **quoted
provider pricing ratios** — Anthropic prompt-cache reads at one tenth of ordinary input pricing, a
5-minute cache write at 1.25x and a 1-hour write at 2x — plus an invented $1 prefix worked through to
$1.35 against $2. No hit rates, latency deltas, or token savings are reported, and the piece carries
the publisher's standard disclaimer that it is assembled from publicly shared details.

## Executive interviews and a simulated demo sit between explainer and relay

[[ByteByteGo - A Deep Dive into Salesforce's Agent Tech Stack]] is built, like the Logical Intelligence
piece above, from the publisher's own interviews, here at Dreamforce 2026 with two [[Salesforce]]
executives, so it sits between the explainers and the Uber relay above. The design is attributed to named
people, but the walk-through follows a simulated healthcare company and patient, "but according to MK
everything behind it runs in production". Its Salesforce numbers are vendor-reported: an observation that
instruction-following broke down beyond eight instructions, with no stated method; one demo's token
counts across sessions of unequal length; and Agentic Work Units, a unit Salesforce defines for itself.
The opening Datadog block is sponsorship, not part of the article. The durable contribution is the split
of one prompt into four systems, recorded in [[Context Engineering]], [[Agent Security and Governance]],
and [[Tool Roster Economics]].

## Memory budgets and gateway lifecycles are mechanisms, not measured product guarantees

[[ByteByteGo - How Apple Fits an LLM on Your iPhone]] links weight quantization, cross-layer
KV sharing, adapters, and local/cloud routing. Its **3.7-bit average / 1.39 GB weights** and
later **2-bit decoder / 4-bit embedding** recipes belong to different generations, while
**37.5%** concerns KV memory rather than total footprint. No battery, thermal, or latency
measurements support a whole-device efficiency guarantee. Closing AFM 3 and PCC-platform
claims lack claim-specific references in the capture and remain unverified.

[[ByteByteGo - How Uber Built a Gateway for AI Agents to Access Tools]] is another named
engineering relay: AutoCrawler discovery, disabled-by-default catalog entries, owner-approved
changes, and a translating proxy separate discovery from execution authority. It also
distinguishes progressive schema loading, result projection, and code processing as context
controls. The account measures none of their savings or security effects.

Both deepen the publication's value as a guide to mechanisms while preserving its evidence
boundary. Neither a plausible memory calculation nor a named production architecture is an
independently verified performance or security result.

## Vendor model documents and conference talks are two more relay types

[[ByteByteGo - How Nvidia's New Nemotron Model Works]] relays NVIDIA's own Nemotron 3 family white
paper, Nemotron 3 Super technical report, and developer-blog post. Every configuration figure, from
128 routed experts with 6 active per token to the approx. 66 GB to 22 GB NVFP4 checkpoint, is
therefore the vendor's description of its own model, and the article adds no benchmark. It names a
configuration "Nemotron Lightning", which the vault cannot yet match to the Nemotron 3 Nano
checkpoint recorded elsewhere, and contains at least one wording slip ("ordinary generation can't
proceed sequentially").

[[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]] relays a P99 Conference
talk, its only listed reference, and includes code snippets of unstated origin. Like the Uber Genie
account above, its figures (8.8%, 46%, 47%, and 66% of individual services' resources) are
attributed to the named company and unverified. Its most reusable content is a design rather than a
number: a canary verdict without AI and human approval around an LLM, and a Git-backed Markdown
Pattern Catalog that the account says was borrowed from the "LLM-wiki" concept popularized by Andrej
Karpathy, the pattern this vault itself follows.

## Two coding-agent accounts: a single-blog relay and an interview piece

[[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]] is a pure
relay. Its only listed reference is one GitHub Engineering Blog post, and it carries the publisher's
standard disclaimer that it is assembled from publicly shared details. Every figure, from **430K** lines
of production TypeScript to the **$120K** token bill, is therefore GitHub's description of its own
product. The relay also introduces slips the vault should not inherit: the introduction's "Almost 800K
lines of code" is not reconciled with the body, and "Hit would flag a conflict" is evidently a typo
for Git.

[[ByteByteGo - How LinkedIn Uses AI to Review 40,000 Pull Requests a Week]] follows the Salesforce
pattern above. It combines the publisher's own interviews with two named LinkedIn engineering leaders
with LinkedIn's engineering post and three outside references. The design is attributed to named
people, but the operating numbers (**40,000** pull requests reviewed in a typical week, **63.9%**
acceptance, and category rates of **100%** and **80%**) are LinkedIn's, the category rates come from
a chart without sample sizes, and no cost, latency, or model names are given. It describes a
pre-release judge comparison but reports no result, so the open question below about controlled
comparisons still stands.

Both open with sponsored blocks (NYSE/Redpanda and Unblocked; Datadog and WarpBuild) that are not
part of the articles. Their durable contributions are mechanisms recorded in [[AI Code Review]],
[[Legacy Code Modernization with AI Agents]], [[Agentic Testing]], and [[LLM-as-a-Judge]].

## A reasoning explainer whose central anecdote is uncited

[[ByteByteGo - Why Thinking More Can Make an LLM Dumb]] is a teaching piece. It lists two references (OpenAI's "Learning to reason with LLMs"
and the DeepSeek-R1 paper), carries the standard disclaimer that it draws on "publicly shared details
from various sources", and reports no measurements. Its durable contributions are mechanisms: written
steps as a scratchpad (a 20% rise then 20% cut reaches $96 by way of $120), sequential versus parallel
extra compute, a relay of DeepSeek's R1-Zero and GRPO account, and a two-way split of overthinking
recorded in [[Test-Time Scaling]]. Its headline anecdote, a model that answered "2 + 3" with thirteen
solutions, comes from an unnamed study that is not in the reference list, and the title's "dumb" is
never measured. The capture has slips the vault should not inherit: a garbled sentence on parallel
attempts and the R1-Zero reconsideration stated twice in a row. It opens with an Unblocked sponsor
block that is not part of the article. Its advice to compare the same model on the same questions at
different reasoning budgets is sound, but the article does not apply it, which fits the open question
below about the absence of controlled comparisons.

## A dispatch relay with a staged rollout and no reported comparison

[[ByteByteGo - DoorDash Dispatch - Building a Lightning-Fast Delivery System]] is another
named-deployment relay, of one DoorDash engineering post the vault has not captured, and it carries
the publisher's disclaimer that it "is based on publicly shared details". Its mechanism is clear and
checkable: a coordinator tier separated from stateless compute workers, localized payloads,
geographic decomposition with global reconciliation, and a two-level split for ML serving. Its
numbers are DoorDash's: **10×** dispatch processing scale, more than **99.96%** of runs under 20
seconds and more than **99.99%** availability during Super Bowl spikes, plus unquantified gains in
acceptance, efficiency, earnings and "millions of dollars" of savings. None has a quantified
baseline. The article describes shadow testing and production switchback experiments, which are
controlled comparisons by design, but reports no result from either. The issue opens with a
sponsored CI-tooling block, which the vault's summary excludes.

## DoorDash: a store ranker with a sequence input

[[ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First]] attributes its account to a DoorDash engineering post. The existing multi-task ranker gained a
pooled history representation after the team rebuilt its event data. The reported 1.15% improvement
after embedding optimization is relative offline AUC; the article gives the direction of the online
order-rate change but not its magnitude.

## Open questions

- **Does relaying a named deployment improve this source's evidence quality, or only relocate the
  attribution problem?** The Uber figures are precisely attributed and entirely unverified; the
  explainer figures are often unattributed but concern mechanisms that can be checked independently.
- **How much of a truncated capture is recoverable?** The Uber piece's cost-savings derivation is
  lost to truncation in this vault's copy, and nothing on this page establishes whether the live
  article completes it.
- No post from this publisher has yet reported a controlled comparison, an ablation, or a baseline of
  its own. The vault treats its figures as orientation, and no later source has yet tested one. The
  Salesforce piece is no exception: its token comparison is one vendor demo with unequal step counts.
  The DoorDash dispatch relay describes switchback experiments, a controlled design, but reports none
  of their results.

## Related pages

- [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]]
- [[ByteByteGo - How LinkedIn Uses AI to Review 40,000 Pull Requests a Week]]
- [[AI Code Review]]
- [[GitHub]]
- [[ByteByteGo - How Apple Fits an LLM on Your iPhone]]
- [[ByteByteGo - How Uber Built a Gateway for AI Agents to Access Tools]]
- [[Apple]]
- [[Confidential Computing]]
- [[ByteByteGo - A Deep Dive into Salesforce's Agent Tech Stack]]
- [[Salesforce]]
- [[ByteByteGo - How Uber Built a Genie to Answer Questions Correctly]]
- [[ByteByteGo - LLM Prompt Caching Versus Semantic Caching]]
- [[Semantic Caching]]
- [[Text-to-SQL Agents]]
- [[Institutional Knowledge Agents]]
- [[LLM-as-a-Judge]]
- [[Uber]]

- [[ByteByteGo - EP229 Chunking Strategies for RAG-Based Agents]]
- [[Agent Skill]]
- [[Retrieval-Augmented Generation]]
- [[ByteByteGo - How to Build Models Without Language]]
- [[Logical Intelligence]]
- [[Energy-Based Model]]

- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[Netflix]]
- [[ByteByteGo - How DoorDash Built a Toolbox for AI Agents]]
- [[ByteByteGo - The LLM Blindspot - Lost in the Middle]]
- [[ByteByteGo - Why LLMs Agree With You Even When You Are Wrong]]
- [[Sycophancy]]

- [[ByteByteGo - How to Make LLMs 3X Faster]]
- [[ByteByteGo - Connecting LLMs to the Real World]]
- [[ByteByteGo - System Design and AI at Scale (May 2026 Batch)]]
- [[ByteByteGo - How Airtable Built the Search Layer]]
- [[ByteByteGo - Token Spend Out of Control - The Case for Smarter Routing]]
- [[ByteByteGo - Large Language Models vs Small Language Models]]
- [[ByteByteGo - How Big Models Teach Small Models to Be Smart]]
- [[ByteByteGo - How to Fight Clickbait - Meta, LinkedIn and YouTube Case Studies]]
- [[Knowledge Distillation]]
- [[Semantic Recommendation Systems]]
- [[Small Language Models]]
- [[ML Systems at Scale]]
- [[AI Agents in Production]]
- [[Model Routing]]
- [[Tool Use and Function Calling]]
- [[Model Context Protocol]]
- [[Agentic Loop]]
- [[AI Knowledge Base Overview]]
- [[ByteByteGo - Waymo vs Tesla - Two Ways to Build Self-Driving Cars]]
- [[ByteByteGo - The New American AI Model Designed to Be Customized]]
- [[ByteByteGo - GraphRAG - How AI Answers Questions Hidden Across Many Documents]]
- [[ByteByteGo - Ollama vs vLLM vs SGLang]]
- [[ByteByteGo - How to Steal an AI Model's Private Thoughts]]
- [[Reasoning Trace Privacy]]
- [[Direct Preference Optimization]]
- [[Reward Design for RL]]
- [[LLM Training Pipeline]]
- [[ByteByteGo - How LLMs Learn to Be Helpful (RLHF vs DPO)]]
- [[Embedding Model Selection]]
- [[Inference Efficiency Frontier]]
- [[ByteByteGo - How to Shrink a Language Model Without Making it Too Dumb]]
- [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
- [[ByteByteGo - Why Your RAG System Is Only as Good as Its Translator Model]]
- [[Model Quantization and Efficiency]]
- [[KV Cache]]
- [[ByteByteGo - How to Deal With Errors and Failures in LLM-Powered Applications]]
- [[ByteByteGo - How Smart Model Routing Can Cut LLM Costs by 10X]]
- [[LLM Application Resilience]]
- [[ByteByteGo - How Nvidia's New Nemotron Model Works]]
- [[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]]
- [[NVIDIA]]
- [[ByteByteGo - EP233 Kubernetes Explained for Busy Engineers]]
- [[Kubernetes]]
- [[ByteByteGo - Why Thinking More Can Make an LLM Dumb]]
- [[Test-Time Scaling]]
- [[ByteByteGo - DoorDash Dispatch - Building a Lightning-Fast Delivery System]]
- [[DoorDash]]
- [[ByteByteGo - How DoorDash Uses a Transformer to Decide Which Stores We See First]]
