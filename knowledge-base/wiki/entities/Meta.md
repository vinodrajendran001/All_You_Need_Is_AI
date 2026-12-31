---
type: entity
created: 2026-09-04
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - ai-lab
  - ai-agents
  - knowledge-management
  - cost
  - inference
  - retrieval
source_ids:
  - src-2026-09-02-meta-organizational-second-brain
  - src-2026-09-27-fd-agent-muse-compute-demand
  - src-2026-10-19-rath-thin-orchestrator
  - src-2026-11-18-meta-ads-technique-propagation
  - src-2026-11-23-alphasignal-e-means-rag
  - src-2026-12-14-meta-ai-research-code-proof
  - src-2026-12-11-meta-psival
  - src-2026-12-17-meta-anonymizing-unstructured-data
  - src-2026-12-18-meta-muse-glimmer-1-5
  - src-2026-12-17-kanjun-qiu-who-does-your-ai-serve
  - src-2026-12-30-alphasignal-local-ai-breakout-2027
  - src-2026-12-31-facebookresearch-stem-fission
status: active
---

# Meta

## What it is

Technology company operating at very large scale, publisher of the Llama open-weight model family, and — in the
vault's directly ingested Meta sources — an operator of internal domain-expert, data-onboarding, and ads-ranking technique-propagation
agents. A relayed research item also credits Meta FAIR with the e-means clustering algorithm
shipped in Faiss.

December 2026 captures add three first-party research releases from Meta and Meta Superintelligence
Labs (MSL): LLM-written code proofs checked in Lean, the held-out PSIVal benchmark for personal
agents, and a framework for anonymizing user text before training. Each is described below with its
limits.

## Why it matters here

Meta enters this vault not through a model release but through **internal deployment reports**:
[[Meta - An Organizational Second Brain]] describes a compliance-domain expert agent built on 200+ structured
knowledge files, improved by compiling expert feedback into text under regression tests rather than by retraining.
It anchors [[Institutional Knowledge Agents]].

The reason it matters more than a typical engineering-blog post is the position it stakes out: **"Keep the
complexity in text files, not in model weights or opaque embeddings. Every improvement is a text edit a domain
expert can review in 30 seconds."** That is an argument about governance as much as capability, and it comes from
an organisation with the resources to fine-tune instead.

It also gives this vault a mirror. The described architecture — declared frontmatter dependencies, deterministic
routing indexes, an append-only improvement record, a deterministic linter — converges independently on the shape
described in [[Schema-Driven Knowledge Base]], [[Persistent Wiki]], [[Index and Log]], and
[[Ingest Query Lint Loop]]. The divergences are the useful part: Meta's loop adds blind regression replay and an
**independent adversarial reviewer** that sees only diffs and not the rationale.

## Notes

- The source positions itself as a production instance of ideas already circulating, explicitly citing
  **Karpathy's LLM Wiki** proposal (see [[Andrej Karpathy]]) and **Google's Open Knowledge Format** as prior art.
- Reported results after three two-week sprints — "useful almost all the time," days reduced to minutes, "zero
  regressions" — are **entirely qualitative, with no denominators, baselines, or task counts.** Read as a design
  report, not as evidence of effectiveness.
- The one quantitative figure, roughly **80% fewer tokens per turn** from progressive disclosure, is unattributed
  across several simultaneous changes.
- Meta appears elsewhere in this vault through Llama in the open-weight model discussions, and — since the
  October 2026 ingest — through a second first-party engineering report, the thin orchestrator described below.

## Serving its agent at consumer scale would be an inference bill, not a sandbox bill

Meta enters this vault a second time through an outside analysis of its **Muse** agent, and the
provenance shift is the first thing to record: [[FD - Agent Muse Compute Demand]] is a **bottom-up
scenario estimate built on assumptions**, not a measurement of Meta's infrastructure. Its **100M DAU**
premise is hypothetical and the post does not establish Meta's actual deployment scale. What the post
cites as *observed* is narrow, and is a **third-party write-up of the VM configuration, not a Meta
specification** - **2 vCPUs, ~8 GB of RAM, and ~100 GB of persistent logical storage** per user, with
**one** observed instance using about **~3 GB**.

Everything else is a chain of ratios. 100M DAU x **two active hours per day** / 24 = **~8M average
simultaneous VMs**, x **2.5** peak-to-average = **~20M peak**, plus **~20% headroom** = **~25M
provisioned live VMs**. With an assumed **0.5 physical cores per live VM** - deliberately worse than
the **~0.23** implied by DeepSeek's DSec paper - that is **12.5M physical cores** (**~50K CPUs** at
256 cores each, **~$800M**), and the **~3 GB** residency figure extrapolates to **75 PB** of DRAM
(**~75-100 PB**, **~$2B**), both excluding networking, storage, orchestration, redundancy, facilities,
cooling, depreciation, and operations. The conclusion that matters is a ratio, not a total: the entire
sandbox/VM layer is estimated at **~0.1 GW** against **~1-2 GW** of total average power, because
inference dominates at **50 reasoning-equivalent events per DAU per day** x **5 Wh** = **25 GWh/day**,
or **~1.0 GW**. The frequently quoted **3-4 GW** is a sensitivity conclusion under higher reasoning
demand, not a forecast.

The two Meta entries in this vault sit in productive tension. [[Meta - An Organizational Second Brain]]
is first-party and qualitative: a design report arguing that an agent's complexity belongs in text a
domain expert can review in 30 seconds, with no denominators behind its results. The Muse estimate is
third-party and quantitative but entirely modelled: it has no access to Meta's fleet and prices a
deployment scale it cannot confirm. Neither checks the other, and they describe different Meta agents.
What they share is a direction of travel - both locate the expensive part of an agent in how much it
deliberates and how much text it must read to do so, rather than in the model weights or the
environment around them.

## A second first-party report: complexity in files, control flow in code

[[Plawan Rath et al - The Thin Orchestrator]] is Meta Engineering's account of rebuilding a
data-onboarding agent after a single agent holding all the domain knowledge — schemas, code-generation
rules, routing logic, validation requirements, patterns for **more than 10 data sources** — worked in
demos and hallucinated in production. The replacement is a **roughly 1,300-line** router coordinating
**20+ workflows** across **14 specialist agents**, which performs no domain work itself, and
**25+ domain knowledge files** of typically a few thousand tokens each, loaded at runtime by the
specialists rather than embedded in the router.

Read beside [[Meta - An Organizational Second Brain]], the two first-party Meta reports converge on one
house position from different problems. The second brain keeps complexity in **200+ text files a
domain expert can review in 30 seconds**, declining to fine-tune. The thin orchestrator keeps domain
knowledge in files loaded at runtime and keeps sequencing, input gathering, reliability checks, and
error handling in ordinary deterministic code — **"Deterministic decisions stay deterministic."** In
both, the thing an engineer edits to change behaviour is a reviewable file, and in both the model is
deliberately given less to hold. The onboarding system's own numbers: a single-agent alternative at
**70-80%** success **with manual prompt engineering per task** and **10-20%** without; process
duration across successive versions moving from **three to four days** manual to **about a day** on an
earlier config-driven system to **under an hour**; and **"about two-thirds"** of changes landing
without significant human edits.

**The evidentiary weakness is also shared, and it is the same weakness.** Both are company
self-reports from a team describing its own system. Neither runs a controlled comparison, both omit
denominators — the second brain's "zero regressions" and the orchestrator's "two-thirds" are equally
undefined — and the orchestrator reports **no ablation** separating deterministic routing, context
isolation, workflow templates, and runtime knowledge loading, so its central attribution (reliability
came from the router reasoning less) is an argument rather than a measurement. Its recommendations and
its expectation that scaling means adding templates and knowledge files are **proposals**, and its
continuous-improvement loop is **future work gated by human review**. The third-party result the
article cites in support — orchestrated multiagent systems at **65.3%** accuracy versus **16.6%** for
single agents on **80-task batches** — concerns a different workload and does not test Meta's system.

What this adds to the entity's profile is a pattern worth tracking rather than a validated claim:
across two unrelated internal agent deployments, Meta's published answer to unreliability has been to
**remove material from the model and put it in versioned, human-legible artifacts**, then make the
surrounding control flow deterministic.

## A third first-party report: agents over templates and a record of prior runs

[[Rahul Suresh et al - How Meta Uses AI Agents to Scale ML Innovations Across Ads Ranking Models]] describes agents that carry proven techniques across Meta's ads ranking models. It fits the
pattern above. The agents work on top of Standard Model Templates, which over two years shipped
**5,000+** technique-model combinations and cut per-model engineering time by **92%**. They share "a
common knowledge base, an accumulated record of prior training runs, model architectures, and
technique outcomes". Humans approve what ships, and manual expert adaptation "is still the process for
our highest-revenue models". The research-automation reading is on [[Automated AI Research]] and the
fleet-scheduling reading on [[ML Systems at Scale]].

The evidentiary weakness is also the same. "Over 60%" of propagation is an estimate. The **4x** compute
reduction is a median "across select technique-model combinations", with no account of the selection.
The **$45M+** saving is a year-end estimate. The comparison is with "the same work before agents", with
no control, and stage metrics are named without values. Meta's Ranking Engineer Agent (REA) shares an
acronym with the unrelated "Reverse Engineer Anything" (REA) tool in the vault's @0xCodila
reverse-engineering course summary; the two should not be merged or cross-attributed.

## A research relay: FAIR's e-means clustering, shipped in Faiss

[[Alpha Signal - RAG Gets a 70-Year Upgrade with Meta's e-means Algorithm]] shows a different face
of Meta from the three deployment reports above: research and open-source infrastructure. The
newsletter credits researchers at Meta FAIR and École nationale des ponts et chaussées with
**e-means**, a replacement for Lloyd's k-means used to build cluster-based vector indexes and to
partition data for deduplication. It says Meta shipped the code in **Faiss 1.16.0**, with PyTorch
GPU and NumPy CPU versions under the MIT license. The reported results, including a Lloyd baseline
beaten in roughly one-tenth the passes across **24** benchmarks, are on
[[Approximate Nearest-Neighbor Search]] with their caveats.

The evidence differs from the reports above in two ways. It is not first-party: no Meta write-up,
paper title, or author names appear in the capture, so the credit and the figures are the
newsletter's relay. And it concerns a released tool whose benchmark claims anyone running
self-hosted Faiss can check, whereas the deployment reports describe internal systems whose figures
are estimates or lack baselines.

## A research release: LLM-written code proofs checked in Lean

[[Meta AI Research - Code Proof For Everybody]] is a Meta Superintelligence Labs release (contributors
include Peter O'Hearn and Mark Harman) of Leanified Hoare Logic, the ProofCert verifier for sequential
C, and an agent skill, code-proof. It reports three internal uses. **Cert** verified CVE patches,
classic algorithms, and the fastLZ repo against CompCert's C semantics. **Flight** converted a **~62k
LOC** C++ slice of an internal service ("Project Z") into **~252k LOC** of Lean, found "numerous bugs
— some high severity", and proved "every range is copied to a new owner before it is deleted".
**Breeze** found "hundreds of bugs in the first iteration" in an agent-built project ("Project J").
The post also promotes Meta's Muse Code harness and Muse Wonder model. Results are first-party, the
projects are pseudonymous, and no internal data is released. See [[Agentic Testing]] and
[[AI Code Review]].

## PSIVal: a held-out benchmark for personal agents

[[Meta Superintelligence Labs - PSIVal - Measuring Personal Superintelligence Over Long Horizons]] is
MSL's "North Star for evaluating personal superintelligence and Muse". The benchmark has 37
long-horizon scenarios, such as coordinating 14 soccer households or care for a 78-year-old parent,
built and audited largely by agents.

Results on five Muse models (first-party, list API prices), best and cheapest shown:

| Model | Pass rate | Cost per rollout |
| --- | --- | --- |
| Muse Wonder Full (max) | 27.6% | $23 |
| Muse Ember 1.1 (max) | 10.9% | $0.25 |

Meta's own reading of the results: "even our strongest model barely passes one run in four".

The governance choice is notable for this page. PSIVal is "strictly held out, even inside Meta": its
scenarios, graders, rollout logs and the scenario-creation process are "off-limits to training teams
and their agents".

Two points of caution:

- The post's disclaimer says results "don't establish real world safety or reliability", and the
  benchmark "doesn't describe current Muse features".
- No external models are reported, although Meta says the suite puts Muse "on the same footing as
  every external model".

This sits beside, and is not connected to, the third-party Muse compute estimate already on this
page. See [[Multi-Turn Evaluation]].

## A first-party framework for anonymizing user text before training

[[Paul Rotilie and Sergey Volnov - A Framework for Anonymizing Unstructured Data]] describes how
Meta transforms free-form user content, such as "some of the posts people make in Facebook Groups",
for model training. There are six steps: strip metadata, detect identifiers, assess identifiability,
replace, measure residual risk, and ring-fence the result. The in-house detector PriNER, a
fine-tuned GLiNER model with an mmBERT backbone, covers "31 granular personal identifier types"
across 63 languages. Meta says it "performs as well or better" than leading tools, but gives no
figures. An identifier is replaced if it could "narrow someone down to fewer than 100 people", and
an LLM estimates that group size. Data counts as anonymous at RIDR ≤ 1%, a modeled-intruder
measure. With Meta's chosen parameters, passing needs 92.52% to 98.36% recall, depending on how
common identifiers are. Meta presents the framework as one of three tiers, between direct
identifier removal and full synthetic generation. The intruder parameters are Meta's assumptions,
and nothing is externally audited. See [[LLM-as-a-Judge]] and [[Synthetic Data Flywheel]].

## Muse Glimmer 1.5 and the local memory budget

[[Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents]]

The Glimmer release adds a first-party model distribution to Meta's internal deployment reports.
Shipping a local engine and drafters alongside the weights makes the serving setup inspectable, while
the jump in Chartography with Python shows why the model alone cannot stand in for the complete agent.

## Different products, different access to evidence

[[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]] names Muse Wonder as a teacher for Glimmer 1.5. The newsletter attributes much of the gain to
distillation without isolating it. [[Kanjun Qiu - Who Does Your AI Serve]] instead discusses the personal assistant Muse, its private
model and limited access to a confidential mode. That is a founder's critique of the service, not an
audit of the open weights.

[[facebookresearch - Stem Fission]] documents an MIT-licensed music separation release with three checkpoints and reference
inference code. Attribution rests on the `facebookresearch` and `facebook` namespaces. The README
gives no listening protocol for its quality claim.

## Open questions

- All three first-party Meta reports lean on text, code, or templates over model capability alone, and
  none ablates the claim. Is this a tested engineering position or a house style the published write-ups reflect?
- The second brain's text files are compiled from **expert feedback under human review**; the
  orchestrator's knowledge files are loaded at runtime with no stated review, versioning, or regression
  process. Does the governance travel with the pattern, or only with the knowledge-management use case?
- Nothing connects Meta's internal agent architectures to the consumer-scale Muse deployment the
  third-party estimate prices. Whether the thin-orchestrator shape is used anywhere near that scale is
  unknown.
- The e-means relay names no paper, authors, or downstream recall result. Does a primary FAIR
  write-up support its speed and accuracy claims, and do indexes rebuilt with it recover recall?

## Related pages

- [[Plawan Rath et al - The Thin Orchestrator]]
- [[Agent Frameworks]]
- [[Agent Delegation]]
- [[Model Routing]]
- [[Context Engineering]]
- [[Meta - An Organizational Second Brain]]
- [[Institutional Knowledge Agents]]
- [[Schema-Driven Knowledge Base]]
- [[Persistent Wiki]]
- [[Retrieval-Augmented Generation]]
- [[Agent Memory]]
- [[Continual Learning for Agents]]
- [[LLM-as-a-Judge]]
- [[Andrej Karpathy]]
- [[AI Knowledge Base Overview]]
- [[FD - Agent Muse Compute Demand]]
- [[Multi-Tenant Agent Architecture]]
- [[Tool Roster Economics]]
- [[AI Agents in Production]]
- [[Inference Efficiency Frontier]]
- [[DeepSeek]]
- [[Rahul Suresh et al - How Meta Uses AI Agents to Scale ML Innovations Across Ads Ranking Models]]
- [[Automated AI Research]]
- [[ML Systems at Scale]]
- [[Alpha Signal - RAG Gets a 70-Year Upgrade with Meta's e-means Algorithm]]
- [[Approximate Nearest-Neighbor Search]]
- [[Alpha Signal]]
- [[Meta AI Research - Code Proof For Everybody]]
- [[Meta Superintelligence Labs - PSIVal - Measuring Personal Superintelligence Over Long Horizons]]
- [[Paul Rotilie and Sergey Volnov - A Framework for Anonymizing Unstructured Data]]
- [[Agentic Testing]]
- [[AI Code Review]]
- [[Multi-Turn Evaluation]]
- [[Synthetic Data Flywheel]]
- [[Kanjun Qiu - Who Does Your AI Serve]]
- [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
- [[facebookresearch - Stem Fission]]
