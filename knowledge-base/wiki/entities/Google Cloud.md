---
type: entity
entity_kind: organization
created: 2026-09-13
updated: 2026-12-24
tags:
  - entity
  - organization
  - cloud
  - ai-agents
source_ids:
  - src-2026-09-13-adedeji-multi-agent-code-review
  - src-2026-09-13-weinmeister-build-ai-agents-google-cloud
  - src-2026-09-13-nevsky-gemini-multi-agent-system
  - src-2026-09-13-rahmat-adk-gemini-enterprise
  - src-2026-09-13-prabhulal-production-rag-adk
  - src-2026-09-13-virinchi-google-cloud-mcp-security
  - src-2026-09-13-ranganathan-gke-inference-gateway
  - src-2026-09-13-tessier-gcp-model-armor
  - src-2026-09-13-rahman-quantizing-llms-gke
  - src-2026-09-12-cheruku-patel-multitenant-agentic-ai
  - src-2026-10-04-ben-tovim-ai21-kueue-gpu-fleet
  - src-2026-10-16-west-eval-engineering-lessons
  - src-2026-08-17-google-cloud-agent-plugins
  - src-2026-12-11-williams-wang-agent-topology
  - src-2026-12-12-shirey-et-al-multi-agent-coding-guardrails
status: active
---

# Google Cloud

## What it is

Google Cloud is Google's cloud-computing platform. In this vault it matters as a vertically integrated
agent and model-serving stack: models, agent frameworks, managed runtimes, enterprise distribution,
retrieval, Kubernetes inference, tool protocols, identity, content inspection, observability, and
recovery are all represented in one vendor ecosystem.

## Why it matters here

The September 13 source cluster is useful less as a product catalogue than as a map of **separable
control planes**:

- [[Karl Weinmeister - Build AI Agents Your Way on Google Cloud]] maps framework, model, tools,
  grounding, interoperability, and runtime as independent choices.
- [[Ayo Adedeji - Agents That Prove, Not Guess]] demonstrates ADK orchestration over deterministic
  parsing, linting, and sandboxed testing rather than treating the framework as the evidence source.
- [[Alex Nevsky - Building a Multi-Agent AI System with Gemini 3 and Google Cloud]] adds typed
  handoffs, a sole action writer, bounded QA repair, and model-tier routing.
- [[Roushanak Rahmat - From ADK to Gemini Enterprise]] separates code in ADK, execution in Vertex AI
  Agent Engine, and employee discovery through Gemini Enterprise.
- [[Arjun Prabhulal - Production-Grade RAG with ADK and Vertex AI RAG Engine]] supplies deployment,
  identity, tracing, and managed-corpus scaffolding while leaving retrieval quality unevaluated.
- [[Virinchi T - Google Cloud MCP Security Framework]] joins MCP to IAM, tool inventory, tenant
  isolation, content inspection, PII controls, and recoverability.
- [[David Tessier - GCP Model Armor]] describes centrally enforced prompt/response inspection and
  organization-level floor settings.
- [[Rahul Ranganathan - Inference Gateway on GKE]] moves KV locality, queue pressure, adapter
  placement, and request priority into routing.
- [[Mofi Rahman - Quantizing LLMs on GKE]] gives a worked weight-capacity example and the crucial
  distinction between weight fit and runtime fit.

## Current synthesis

**The stack's integration is both its value and its lock-in surface.** Agent Engine can manage runtime
and state, Gemini Enterprise can publish agents, MCP servers can expose cloud services, Model Armor can
inspect both sides of model calls, and GKE can run model-aware routing. Each integration removes plumbing;
each also creates a policy, identity, telemetry, or resource model that must be migrated if the layer moves.

**A Google Cloud publication is not independent evidence about Google Cloud products.** The nine sources
above are tutorials and product-oriented architecture guides. Their mechanisms and configuration details
are useful; claims such as "production-grade", "secure", "significant improvement", or "weeks not months"
remain promotional unless tied to a disclosed workload and measurement.

**Managed does not mean governed.** The strongest sources repeatedly separate the managed component from
the deployer's responsibilities: Agent Engine does not define business authorization, Model Armor does not
replace IAM or sandboxing, RAG deployment does not establish retrieval quality, and backups must be
configured before they can make destructive tool use recoverable.

## Multi-tenant agent topology

[[Nithin Reddy Cheruku and Dhawal Patel - Multi-Tenant Agentic AI with Gemini Enterprise]] extends the
stack from single-deployment controls to pooled, sovereign-silo, and hybrid tenant topologies. Its
durable contribution is a component-by-component isolation map; its limitations are equally
important, because it is vendor architecture rather than measured proof of leakage resistance or
operating economics, and its discussion of tenant-specific CMEK in pooled memory is internally tense.

## GKE as a shared GPU admission plane

[[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]] describes one shared GKE cluster
of roughly **10,000 GPUs**, not all AI21 infrastructure. Kueue combines quota/admission policy,
separate preemption fairness, and topology-aware placement so large parallel jobs can obtain
usable slots rather than merely observe idle devices.

The author reports **72 to 12 hours** of hero-job starvation and **15% to 8%** fragmentation.
These are first-party before/after operating figures, without a measurement window or controlled
attribution. Queue guarantees cannot eliminate cloud spot preemption, and a near-100% reserved
utilization target is specific to this fleet rather than a universal GKE objective.

## Packaging skills and MCP servers as plugins

[[Google Cloud - Agent Plugins Are the Future of Agent Skills]] is Google Cloud's account of putting
real skills through Agent Plugins, an open, vendor-neutral standard that packages agent skills and
the MCP servers they depend on into one portable folder. Its value here is a practitioner's reading
of a specification rather than product evidence. A broken MCP server need not disable valid skills,
and bundled assets are read from the plugin root while caches and local state go in a separate
writable directory that survives updates. The gaps are stated plainly: Agent Plugins 1.0.0 is
published as a Working Draft, there is no standard validator, conformance permits partial client
implementations, and authentication stays client-managed. [[Agent Plugin Architecture]] and
[[Agent Skill]] carry the format; the next section turns from packaging to how Google evaluated one
of its own plugins.

## Evaluating its own agent plugin

[[Casey West - Four Evaluation Engineering Lessons from Building Agent Plugins]] is a first-party
account of how Google evaluated the newly released Google Cloud Developer plugin for AI coding agents.
Its value here is method rather than product evidence: grade the tool-call trajectory, keep turn
structure in extracted traces, run live and plan-only conditions side by side, and score the whole
harness, model, and tools stack against expert golden sets as continuous integration. Its main figure
is diagnostic: on the initial 11-prompt suite, an LLM judge failed three prompts that the raw
tool-call logs showed had passed. As with the GKE figures above, the evidence is first-party: Google
evaluating a Google plugin on Google's blog, with no pass rates, so it supports the methods recorded in
[[Multi-Turn Evaluation]] and [[LLM-as-a-Judge]], not the plugin's quality.

## Agent placement and independent review

[[Drake Williams and Maya Wang - Choose the Right Topology for AI Agents]]

AX offers a partial answer to portability across environments: Task and Workspace describe the work and
its starting files, while Agent Substrate manages execution. Portability of those declarations does not
yet establish portable spend limits or verification policy.

[[Joe Shirey et al - Designing Better Loops for Multi-Agent Coding]]

The plugin study found false failures by comparing a judge with tool logs; this coding study found
apparent successes that disappeared under independent checks. Removing label clues from synthetic
contract IDs alone moved the reported block rate from 100% to 80%, a warning that benchmark construction
can dominate a platform result.

## Open questions

- Which state, trace, tool, and policy formats remain portable across Agent Engine, Cloud Run, and GKE?
- How should the Preview and Pre-GA status of MCP and inference components constrain production use?
- What independent benchmarks quantify Model Armor detection quality or Inference Gateway scheduling gains?
- Where should end-user authorization be enforced when Gemini Enterprise, Agent Engine, and a mutating tool
  each see a different identity?

## Related pages

- [[Casey West - Four Evaluation Engineering Lessons from Building Agent Plugins]]
- [[Multi-Turn Evaluation]]
- [[LLM-as-a-Judge]]
- [[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]]
- [[Distributed Training Parallelism]]
- [[Model Factory]]
- [[ML Systems at Scale]]
- [[AI Agents in Production]]
- [[Agent Frameworks]]
- [[Agent Security and Governance]]
- [[Model Context Protocol]]
- [[Retrieval-Augmented Generation]]
- [[Inference Serving Engines]]
- [[Model Quantization and Efficiency]]
- [[Google Cloud - Agent Plugins Are the Future of Agent Skills]]
- [[Agent Plugin Architecture]]
- [[Agent Skill]]
