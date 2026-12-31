---
type: concept
created: 2026-07-03
updated: 2026-12-31
tags:
  - concept
  - coding-agents
  - local-llm
  - tooling
  - ai-agents
source_ids:
  - src-2026-07-03-sebastian-raschka-local-coding-agents
  - src-2026-07-06-alphasignal-self-improving-harnesses
  - src-2026-08-05-aibuilderclub-harness-six-components
  - src-2026-08-05-aibuilderclub-pi-agent-extensions-guide
  - src-2026-08-05-aibuilderclub-harness-engineering-agent-production-guide
  - src-2026-08-05-aibuilderclub-yc-qm-agent-harness-source-read
  - src-2026-08-07-paul-iusztin-bare-bones-coding-agent-loop
  - src-2026-08-07-zach-lloyd-computer-use-verification
  - src-2026-08-07-avi-chawla-claude-code-cost
  - src-2026-08-12-alyona-vert-agent-frameworks-sdks
  - src-2026-08-21-anthropic-ai-native-sdlc
  - src-2026-08-26-alex-zhang-speculative-programmatic-tool-calling
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-07-16-lilian-weng-harness-engineering
  - src-2026-08-28-philipp-schmid-recursive-self-improvement
  - src-2026-08-30-addy-osmani-audit-agent-files
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-09-03-github-ai-coding-cost-efficient
  - src-2026-09-01-iusztin-scoped-subagents
  - src-2026-09-09-mistral-legacy-code-modernization
  - src-2026-09-28-watson-nvidia-openshell-runtime-controls
  - src-2026-09-30-replit-free-models-harness-design
  - src-2026-10-02-e2b-embed
  - src-2026-10-05-faik-ai-native-software-factory
  - src-2026-10-09-dickson-agent-stack-optimization
  - src-2026-10-12-rastogi-agent-engineer
  - src-2026-10-15-osmani-claude-code-review
  - src-2026-10-21-mcateer-claude-mods
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-04-raja-model-gpu-fit
  - src-2026-11-01-philipp-schmid-code-mode
  - src-2026-11-19-ashish-subedi-antigravity-quota
  - src-2026-11-23-bas-nijholt-orchestrating-orchestrators
  - src-2026-10-31-l1vsun-five-levels-ai-engineering
  - src-2026-11-25-frank-rousseau-agentic-coding-open-source
  - src-2026-11-25-goofyfish-make-your-own-game
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-11-24-uber-agent-skill-evals
  - src-2026-12-03-yc-software-qm-readme
  - src-2026-12-08-zeng-freehand-bitter-lesson
  - src-2026-12-08-lance-martin-unhobbling-agent-harnesses
  - src-2026-12-07-mikael-klabbet-local-llm-development
  - src-2026-12-15-georgios-konstantopoulos-nanocode
  - src-2026-12-16-lydia-hallie-claude-code-best-practices
  - src-2026-12-13-randal-olson-superpowers-plugin
  - src-2026-12-14-jon-williams-loop-engineering-principles
  - src-2026-12-14-sakana-ai-sakana-code-fugu-max-v2
  - src-2026-12-17-jon-udell-screenshots-token-budget
  - src-2026-12-10-yehuda-cohen-outrun-ai
  - src-2026-12-12-anand-dn-qwen4-gb10
  - src-2026-12-18-kavukcuoglu-gemini-helium
  - src-2026-12-23-hsiao-favorite-software
  - src-2026-12-17-cognition-neon-vs-opus
  - src-2026-12-20-addy-osmani-testing-coding-agents
  - src-2026-12-24-dmtrkovalenko-fframes
  - src-2026-12-24-maan-trustworthy-agent-primitives
  - src-2026-12-30-breunig-master-opaque-tool
  - src-2026-12-24-ahmed-sandboxes-permission-model
status: active
---

# Coding Agent Harness

## Definition

A coding agent harness is the operating environment wrapped around a language model that turns raw text generation into real software work: it lets the model read files, make edits, run commands, and verify changes, while enforcing an approval/permission model around those actions. The harness (e.g., Claude Code, Codex CLI, Qwen-Code, Cline) is a separate layer from the **engine** — the LLM that supplies reasoning and code generation.

## Why it matters

The harness/engine split reframes several practical questions. A capable model is necessary but not sufficient; the harness decides what the model can touch, how much context it re-feeds each turn, and how safe it is to run on your machine. Because open-weight models in the 30–35B range are now "good enough" for much coding work, the harness — not just the model — becomes the main design choice, and running one locally shifts the burden onto **serving, permissions, and evaluation** rather than API access.

## Current synthesis

[[Sebastian Raschka - Using Local Coding Agents]] is the vault's anchor source for building a fully local stack.

### The two layers

- **Engine (LLM):** reasoning and code generation. Locally this is an open-weight model — [[Mixture of Experts|MoE]] models such as Qwen3.6 35B-A3B, North Mini Code, or Nemotron 3 Nano — served by an inference runtime (Ollama, LM Studio, vLLM, SGLang, MLX). Ollama's OpenAI-compatible endpoint (`:11434/v1`) lets any OpenAI-style harness connect. This is the same [[Small Language Models|small/on-device model]] and [[On-Device Reasoning]] territory, viewed from the coding-agent side.
- **Harness:** the operating environment (read/edit/run/verify) plus an approval model. It is far more capable — and riskier — than the LLM alone because it touches files and the shell. This is the concrete, product-facing instance of the [[Agentic Loop]] and often hosts reusable [[Agent Skill|skills]], [[Tool Use and Function Calling|tool calls]], and [[Model Context Protocol|MCP]] integrations.

### Choosing and assessing a local setup

- **Speed and memory first:** agentic coding demands stable tokens/sec and bounded memory over *long* contexts (unlike chatbots). ~20–30 tok/sec is comfortable; a 30–35B model needs ~30 GB for a 50k-token context.
- **Capability with personal task packs:** small task sets that reflect your real work beat leaderboard numbers, whose weightings drift over time.
- **Model↔harness pairing matters less than assumed.** Models are nominally optimised for a sibling harness (Qwen ↔ Qwen-Code), but a model can perform *better* in another harness (Qwen3.6 under Codex), so muscle memory is a legitimate deciding factor.
- **Expert offload changes the memory split, not the total.** [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]] reports a 35B-A3B mixture-of-experts model at 20 to 30 tokens a second on a 12GB gaming GPU by keeping attention, shared layers, and the KV cache in VRAM and the experts in system RAM, which brings the speed band above within reach of smaller cards; the full weights and long-context cache still have to fit somewhere. The guide also warns that quants below Q4 are "Risky for tool calling" (one project saw a 2-bit model write `\name\` instead of `"name"` in JSON), recommends blind side-by-side comparison on your own prompts, a personal task pack in practice, and relays a review warning that the Odysseus workspace it recommends serves plain HTTP with shell access and an unsandboxed bash tool.

[[Mikael - Local LLM Development Is Here]] compares a local and a hosted model inside the same
harness (VS Code with GitHub Copilot) on one real task. Qwen4-35B-A3B on his laptop planned in
**4 min 30 s** against GPT Terra 6.1's **5 min 0 s**, but implementation took **89** minutes with
**10** corrections against **58** minutes with **4**. Qwen4 "was **not** slower in generating the
responses"; it was "worse in guessing what I really wanted", and its plan missed security parts, so
Copilot Review found **2** security issues in its code and **0** in GPT's (he notes the reviewer
"is using GPT under the hood"). The local run was "free" as in "please ignore my $6000 laptop"; GPT
cost **202** credits, "about $2". One task and one run, with no hardware, quantization or runtime
details, so it is an anecdote about specification quality rather than a measurement.

### Token economics is a harness property

- In Raschka's small task pack, **harness choice strongly affected token usage among models that solved almost all tasks**. Claude Code used the most (mostly *input* from re-feeding history and tool output); Codex the least. This is not a universal model-independent rule, and low usage caused by early task failure is not an efficiency win.
- His suggested doubling of speed from halving tokens is an extrapolation, not a matched wall-time result. Input processing, output generation, caching, and tool time need not scale together. Compare elapsed time and task success rather than converting a token ratio directly into speed — a practical extension of [[Model Routing]] and [[Context Engineering]] economics.

### Security posture for locally-run agents

- A harness can read data and manipulate files, so **audit before running**: install/lifecycle hooks, shell execution, file/secret boundaries, MCP/plugins, network calls/telemetry, and update mechanisms. Even with a local model, harnesses can send telemetry/metadata (session IDs, tool metadata) to remote endpoints unless disabled.
- **Reduce blast radius:** sandbox on separate hardware, a VM, or a dedicated user account; treat untrusted repos as hostile (prompt-injection surface via repo instructions and tool output); disable telemetry/auto-update in config. Proprietary harnesses (Claude Code) are harder to inspect than open-source ones (Codex, Qwen-Code).

### Self-improving harnesses

[[Alpha Signal - Why self-improving harnesses are the next frontier]] profiles **Self-Harness**,
which mines failure traces and regression-tests proposed rule/code changes, and **HarnessX**,
which uses AEGIS to search combinations of processor modules. The briefing reports 33–60%
Self-Harness gains on Terminal-Bench-2.0 and a Qwen-3.5 9B HarnessX result of 33% to 47% on GAIA.
These are secondary benchmark reports with proposed controls against reward hacking and forgetting.

Designing instrumentation and promotion gates is a different task from hand-writing each harness
change. Passing those gates is not proof of safe self-rewriting or causal evidence that the gates
alone produced the gains. The workflow described in this earlier briefing changes the procedure,
not the base model; that scope overlaps [[Agent Skill]] and
[[Recursive Self-Improvement|workflow-level self-improvement]], but does not cover every HarnessX
variant.

### October 9 update: the deployed unit can become a model-harness pair

[[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]] extends the older
harness-only description above. HarnessX can also turn execution trajectories into training
data for the backbone, then use the updated model's behavior to inform later harness edits.
The frozen-model characterization belongs to the earlier reported workflow, not every variant
of the system.

This expands what a deployment must version and compare: changing both weights and scaffolding
cannot be credited to a harness-only improvement. The dependency is access to train and version
the model, not the label "open weight" alone; an inference-only endpoint cannot supply it.
The source reports no isolated compute-cost comparison for this co-evolution loop.

### Six production responsibilities

[[AI Builder Club - The 6 Components of a Production Agent Harness]] decomposes the broad harness layer into context management, tools, orchestration, state and memory, evaluation and observability, and constraints and recovery. This makes the harness a failure-diagnosis map: repeated rediscovery points to memory, incomplete work to orchestration, silent wrongness to evaluation, and fragile retries to recovery.

The collection's source reads and extension guides reinforce a security tradeoff. Hooks, plugins, extensions, and MCP servers can improve the harness without changing the model, but each also becomes executable supply-chain input that needs versioning, permission limits, and regression checks.

### Steering boundaries, behavioral proof, and cost

[[Paul Iusztin - The Bare-Bones Coding Agent Loop]] adds implementation detail for an interactive harness: steering, follow-up, and abort inputs should be queued separately and injected only at safe model-request or would-stop boundaries. Typed events decouple tools from the terminal, approval requests pause and resume the loop, and append-only JSONL preserves inspectable session state.

[[Zach Lloyd - The computer use verification skill that every agent needs]] adds computer use as a harness capability shared by triage, implementation, and review skills. It turns acceptance criteria into behavioral evidence, while [[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]] shows the economic cost of every harness choice: tool schemas, instruction files, results, memory, and prior turns are repeatedly reprocessed.

[[Alyona Vert - 13 Frameworks and SDKs for Building AI Agents]] maps this design space to concrete runtimes. The durable selection rule is to choose by control flow, durability, language, data plane, modality, governance, and abstraction cost—not by feature count alone. See [[Agent Frameworks]].

### The harness is also an organizational surface

[[Anthropic - The AI-Native SDLC Playbook]] adds a layer this page has not covered: what the harness looks like when a *company* rather than an individual owns it. The same primitives take on governance roles.

- `CLAUDE.md` stops being a convenience file and becomes **versioned institutional knowledge** — commands, conventions, architecture, and an explicit "things Claude gets wrong" section — reviewed and owned like any other artifact.
- **Hooks are enforcement, not ergonomics.** The same mechanism that enforces conventions at build time gates production deploys behind a named release authorization, which moves policy from review-time documentation into act-time execution.
- **Plan mode becomes the default entry point**, with the resulting `plan.md` (files that change, order of work, risks, proof) committed as the artifact that triggers implementation.
- **Subagents and parallel sessions** get a named verifier role (`.claude/agents/verifier.md`), separating the agent that produced work from the agent that checks it.
- **Review instructions are themselves a committed file.** A `REVIEW.md` defining passes, what "important" means, a nit cap, and a do-not-report list makes agentic review auditable and tunable rather than a prompt someone typed.

The consequence for harness selection: token efficiency and permission model are no longer the only differentiators. **Whether a harness can express policy as executable, version-controlled configuration** becomes decisive at organizational scale. See [[AI-Native Software Development Lifecycle]].

[[Y Combinator Software - QM Multiplayer Agent Harness for Teams]] is an open-source harness built around that organizational layer. Its README names Pi as the agent loop and puts the product in what surrounds it: a generic core with identity, policy, and a scheduler; Postgres for sessions, memory, and a queue; a durable sandbox per person or room reached through "a small, fixed tool surface" whose `execute` tool runs commands there; and a deployment directory holding everything specific to one organization. Skills are owned by a scope, shared by grant, and promoted org-wide only through an admin gate. The vault's earlier [[AI Builder Club - YC QM Agent Harness - A Source-Code Read]] of version 0.1.0 described Claude Code, Codex, OpenCode, and Pi behind a shared harness interface; the README names only Pi as the loop and mentions the others only as models for its security approach, and it does not say whether they were dropped. It is a product description, with no measurements.

## The action space is an optimization surface

[[Alex L. Zhang - Speculative Programmatic Tool Calling]] adds a dimension this page has treated as fixed: what the harness *does with the tokens while they are still arriving*. Most harnesses wait for a complete generation before executing anything — a habit inherited from JSON tool calling, where the wait cost little. When the action space is code ([[Programmatic Tool Calling]]), a harness can parse tool calls out of the partial program and pre-launch them, so the calls have already run by the time the finished program reaches them.

The reported gains are modest, roughly 1–1.2×, and the author is candid that they depend entirely on tool latency and trajectory. The more durable point is architectural: **a harness that treats a generation as an opaque blob until it completes is leaving a compiler's worth of optimization on the table.** [[Speculative Tool Execution]] covers the mechanism, including the shadow-REPL design that keeps partial execution from mutating real state, and the governance gap it leaves open — purity is analysed, authority is not.

## Harnesses as training infrastructure

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] shows coding harnesses being used for
something this page has not covered: **generating and executing training data**, not just serving
users at inference time.

Granite's agentic SFT trajectories were deliberately produced across a wide spread of harnesses —
OpenHands, OpenCode, Terminus-2, SWE-agent, OpenResearcher, MiniSWE, OpenSeeker, EnvScaler, Gemini
CLI, Hermes, Codex, and Goose — rather than standardizing on one. Harness diversity is treated as a
form of data augmentation: a model trained on trajectories from a dozen scaffolds should be less
overfit to any single one's prompt conventions, tool schemas, and turn structure.

The agentic RL stages then run *inside* harnesses too. The SWE stage drives OpenHands over real
repositories in per-repo container images, rewarded on hidden tests; the terminal stage runs Harbor /
Terminus-2 over a live shell with rollouts spanning up to 64 environment turns.

This inverts the usual relationship. This page has treated the harness as the layer that adapts a
fixed model to a task; here the harness is the environment the model is *shaped by*. It also raises a
coupling question the source does not address: a model post-trained through OpenHands has been
optimized against that harness's specific action space and observation format, so harness-diverse
training data may be less about robustness than about avoiding a dependency that would otherwise be
baked in at RL time.

## The harness as an optimization ladder

[[Lilian Weng - Harness Engineering for Self-Improvement]] recasts the harness as a search space with
five rungs, ordered by how much of the system an optimizer may rewrite: **prompts, structured context,
workflow, harness code, optimizer code**. Each rung subsumes the ones below and enlarges the space,
so higher rungs promise more headroom while making evaluation and safety harder. Her operating-system
analogy is the compact version: the model is the CPU, the harness is the OS deciding what the CPU sees
and what it is allowed to do. [[Harness Optimization]] develops the ladder in full.

Three recurring design patterns fall out of it: **workflow automation** (turning a repeated manual
sequence into a durable procedure), **the file system as persistent memory** (writing state to disk
rather than holding it in context), and **sub-agents or backend jobs** (isolating work so it does not
contaminate the parent context).

## How much of itself should a harness let an agent rewrite?

[[Philipp Schmid - Recursive Self-Improvement]] ranks current harnesses by rewritable surface, and the
ranking doubles as a risk ladder:

| Posture | Systems | What the agent may change |
| --- | --- | --- |
| **Conservative** | Claude Code, Codex, Cursor | Skills, hooks, and plugins extend a fixed core |
| **Minimal core** | Pi | Four built-in tools (`read`, `write`, `edit`, `bash`) and a system prompt under 1,000 tokens; everything else is a TypeScript extension auto-discovered from `.pi/extensions/`, writable and reloadable mid-session |
| **Plugin kernel** | DeepSeek Harness (Cordis) | Models, tools, sessions, sandboxes, and the control loop itself are swappable; plugin side effects unwind on unload so the runtime can replace parts of itself without dying |

Schmid's shorthand for the DeepSeek position is `Agent = Model + Harness`. The trade is explicit: more
rewritable surface means capability the developers did not predict, and more ways to break
compatibility or quietly weaken a permission boundary. It also makes failures persistent — a bad edit
survives the session that made it. See [[Agent Plugin Architecture]].

A second, quieter benefit of code-extensible harnesses: code can run a sequence of operations
**without filling the context window with every intermediate result**, which is the same argument
[[Programmatic Tool Calling]] makes from the tool side.

## The instructions in the harness may not be doing much

[[Addy Osmani - Audit your Agent files]] is the strongest counter-evidence in this vault to the
assumption that a richer harness configuration is a better one. A study of **288 runs across 17
tasks** found that the presence of `AGENTS.md` / `CLAUDE.md` made **no clear difference to
correctness** — it changed *how* agents worked (more targeted tests) without moving the outcome.
Anthropic removed **more than 80%** of Claude Code's system prompt with **no measurable eval loss**.
A survey of 100 repositories found lint leakage in 62%, context bloat in 42%, and skill leakage in 35%.

Osmani's framing is that agent configuration **has a half-life**: rules written for a model that
needed them survive into a model that does not, consuming context and constraining behaviour without
anyone re-testing them. The operational consequence for harness design is that instruction files need
the same regression discipline as harness code — justify against an eval, and delete what cannot be
justified.

[[Lance Martin - Unhobbling Agent Harnesses]] gives Anthropic's own account of the same half-life,
with the 80% removal restated ("no measurable loss on coding evaluations"). It adds per-pattern costs
on a toy support-desk benchmark, where each pattern raised cost (the post reports no accuracy gain
for the ritual and the reviewer, and gives cost only for the other two):

- a "double-check" verification ritual: ~23%;
- a reviewer on every tool call: ~89%;
- mandatory delegation: ~55%;
- "be extra careful": about 11%.

It names three anti-pattern families: patching gaps the model no longer has, prescribing how to
solve, and hiding or distorting time and token signals. It ships audits (`/doctor prompt-audit`,
`/claude-api prompt-audit`, `/claude-api harness-audit`). On eight planted patterns these cut cost per
ticket from 2.23¢ to 1.72¢, which the authors call "illustrative" because they planted the patterns.
Unlike [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]], the post keeps
"narrow tools that enforce a boundary", required approvals and hard limits. Its target is
model-facing structure that is out of date, not structure in general. Cost deltas are on cheap
tickets with accuracy near ceiling.

Anthropic's product guidance now says the same.
[[Lydia Hallie - Rethinking Claude Code Best Practices]] says older-model habits "can even work
against you". Its removal list covers folder-structure descriptions, "Think hard" (use the effort
level instead), IMPORTANT/MUST in caps ("Claude applies those too widely"), step-by-step procedures
(a real procedure "fits better in a skill"), fixes for old mistakes, and anything a linter or hook
can check. `/doctor prompt-audit`, one of the audits Martin lists, checks CLAUDE.md and skills
"against the model you're running it on", and the post advises rerunning it on every model change.
Rules that are kept should state their reason. Hard rules move out of prose into deny rules, hooks
or CI, because "A never or always in your CLAUDE.md **is still up to the model**". This is
first-party vendor guidance with no new measurement; the enforcement hierarchy it implies is on
[[Agent Security and Governance]].

[[Randal S. Olson - The Superpowers Plugin Is Probably Making Your AI Coding Agent Worse]] adds an
outside measurement on real issues. On 42 issues run in Codex, a prescriptive process plugin lowered
pooled solve rates for the two stronger models ("Sol went from 65.5% to 54.8%, Terra from 56.0% to
53.6%") and raised the rate only for the weakest ("Luna from 27.4% to 34.5%"), while median runtime
and estimated cost rose for all three. His hypothesis is that the plugin tells agents "*how to do
something* rather than *what needs doing*", and his advice restates the half-life rule above: "When
you upgrade your model, don't assume the instructions and skills you relied on still help. Test them
again." The result is not ablated by step, the number of runs per issue is not stated, and the
author works at OpenAI and tested only OpenAI models in Codex. Details are on [[Agent Skill]] and
[[Agent Plugin Architecture]].

## The harness as a game engine, and what that exposes

[[Can Bölük - The Harness Playbook]] argues the closest existing analogue to a coding agent harness is not an
IDE or a chat application but a **game engine**: a long-lived simulation with an authoritative state, a tick
loop, entities that come and go, clients that watch, and a scripting layer that third parties extend. The
argument is not aesthetic. It says that durability, replication, spectating, configuration, and hot-reload are
solved problems in that lineage, and harnesses are currently re-deriving them one feature at a time.

The design method offered with it is a **design envelope**: rather than enumerate features, state four
architecture tests the system must satisfy, and let the requirements fall out. A multiplexed workspace (many
agents, one repository). A remote driver (drive a session from a machine that is not the one running it). A
spectator (watch a session, including a subagent, without perturbing it). And a Factorio test — could the harness
host a long-running simulation with entities, saves, and mods. Each is a plausible product feature; jointly they
force one authoritative session, a trusted control plane, bounded work, explicit compatibility, and views that
are projections rather than state.

The measured cost of getting the state model wrong is in [[Harness State Authority]]: of **78 official Pi
extension examples, 60 were stateless, and of the 17 with state only two were correct**. The measured cost of an unbounded
tool roster is in [[Tool Roster Economics]]: omp's own full roster made it **almost twice as slow as Codex** on
wall clock, and cutting it to **five essential tools gave 36.6s**, ahead of Codex's 42.2s and Pi's 37.0s.

[[GitHub - How We Make AI Coding More Cost Efficient]] supplies the empirical counterweight from a shipped
product, and its most transferable result is a warning about generalising harness findings at all: a file-tool
change that reduced cost in the code-review agent **increased** cost in the CLI agent. The same tools, the same
change, opposite signs. Harness design evidence is local to the workload, which is why this page's accumulated
prescriptions should be read as hypotheses to re-measure rather than as settings to copy.

## The harness owns the delegation budget, and the persona file owns the child's authority

[[Paul Iusztin - From 1 Bloated Context Window to 6 Scoped Subagents]] opens from the position this page already holds — in LangChain's Terminal-Bench
experiment, "changing only the harness (with the same model) moved a coding agent from ~30th place into
the top 5" — and adds the corollary: **"Every AI application that wraps an agent is a harness."**

What the source contributes is where the delegation budget lives. Spawning children is a harness
capability, and so is bounding them: 6 prompts per call, `Semaphore(4)` on concurrency,
`UsageLimits(request_limit=25)` per child, a 16,000-byte result budget divided across the fan-out, and
truncation at `max_lines=2000`. Because these sit in the tool rather than in an orchestration script, the
guarantee is structural — "parallelism the harness guarantees, not a courtesy the model may or may not
extend by emitting N tool calls."

**The Agents Catalog separates two knobs that are frequently conflated.** A persona is a Markdown file
with YAML front matter (name, description, tools allowlist, default permission mode, optional allow/deny
rules, subagent flag) and the system prompt in the body. The tools allowlist decides which tools appear in
the system prompt; the permission mode decides which of those run without human approval. The dependency
is one-way and worth stating exactly: "If a tool is not present in the system prompt, the permission mode
has no effect, as that tool will never be called."

Decode's personas make the pattern concrete: `build` carries all 15 tools at default mode; `plan` drops
`write`, `edit` and `bash`; `code-reviewer` drops `write` and `edit` but keeps `bash` narrowed to
`allow: ["bash(git *)"]`.

A caution from an adjacent direction: harness scaffolding has a shelf life. As
[[Computer Use Agents]] records, stale `AGENTS.md` and `SKILL.md` content written against a weaker model
generation may now over-constrain a stronger one.

## Migration harnesses begin with behavioral parity

[[Mistral - Modernizing Complex Legacy Code with AI Agents]] instruments the legacy Fortran program
to export checkpoints consumed by C++ tests before agents translate modules. The harness makes the
old executable an oracle and bounds planner, coder, tester, and reviewer roles around one numerical
equivalence contract.

## Coordination policy can move into the model while controls stay outside

[[Replit - Free the Models - Harness Design at the Frontier]] supplies a concrete alternative to a
fixed manager/worker recipe: expose domain specialists, worker tier and effort, reusable children,
and mid-turn effort changes, then let the core model choose how to use them. The harness still owns
the available choices and guardrails. Its benchmarks support a reported cost/quality tradeoff, not
the claim that less scaffolding is always better or that every primitive independently caused a gain.

[[Alex Watson - Add Runtime Controls to AI Agents with NVIDIA OpenShell]] locates the complementary
boundary outside the workload: a gateway manages lifecycle/policy, a supervisor inspects outbound
requests, and the sandbox restricts files and processes. Credentials are substituted outside the
agent. Network policy can change live; filesystem/process changes need a new sandbox. Dynamic
coordination therefore need not imply self-approved permission changes.

## Execution placement and repository readiness are separate choices

[[E2B - Embed Runtime README]] describes a cloud-compatible execution runtime on one machine,
including control/data planes, storage, and telemetry. This changes where the execution service
runs, not which model drives it or whether tenant authorization is correct. Linux virtualization is
required, the service has no built-in TLS, and a local node is not an automatic egress boundary.

[[Adam Faik - How to Build an AI-Native Software Factory]] adds the other half of a useful sandbox:
it must be ready to work. Warm repository snapshots, dependencies, relevant tools, and executable
checks can matter more than another role prompt. The reported Stripe 10-second start, DoorDash
under-five-second target, and Ramp 30-minute refresh cadence are different measures, not a latency
league table. Buying a runtime does not supply the repository contract or the promotion gate.

## Harness guidance can improve a checklist while still missing the artifact boundary

[[Sarthak Rastogi - Make Your Coding Assistant a 10x AI Engineer]] packages procedures,
delegation, and hooks into [[agent-engineer]]. Its creator-run comparison reports **53%**
of requirements met versus **34%** without the plugin, over six tasks and three runs per
arm. The blinded prewritten checklist is useful discipline, but the result has no component
ablation or independent replication and is not a full-task success rate.

Its negative example is as important: an evaluation hook corrected an unmeasured final claim
while leaving a false accuracy statement in a written report. The gate blocks at most once
per session and can be disabled. Guidance and response interception therefore need to remain
distinct from external runtime enforcement and evidence checks over all persistent outputs.
This adds bounded positive evidence without erasing the older instruction-file null results.

## An author/reviewer harness needs a termination rule, and `REVIEW.md` has to carry it

The playbook section above records that review instructions are a committed file. [[Addy Osmani - How the Claude Code Team Does Code Review]]
reports what that file ends up containing in practice and, more usefully, the thing the playbook
omitted: **what stops the loop.** Pairing an authoring agent with a reviewing agent creates a cycle
with no natural exit, and the source's motivating failure is a single CLI pull request that ran
**more than fifty rounds** of review and fixes.

The termination machinery is four rules, all expressible as harness configuration:

| Control | What it does |
| --- | --- |
| Round cap | Review stops after **three** rounds rather than continuing while findings exist |
| Diff-only later passes | Later rounds see only what changed, not the whole file again |
| Finding suppression | A finding already raised and resolved is not re-raised |
| Bug-class framing | Agents are asked to name a class of defect rather than individual lines |

The diagnosis behind them is the part that generalises: about **59%** of repeatedly flagged code
**predated the reviewer's first pass**. A reviewer given a file rather than a change will review the
file, so **the scope of what the reviewer is shown is a harness setting with a measurable cost**, not
a prompt detail. Anthropic reports the one-round pass rate moving **65% → 78%**, five-or-more rounds
**8.9% → 1.5%**, and mean reviews-to-pass **2.08 → 1.32** after this work — their own before/after
figures, with no stated population, time window, or control.

Two other harness-level details are worth recording. The repository split is deliberate: `CLAUDE.md`
holds project context and conventions, while **`REVIEW.md` holds repository-specific failure modes,
evidence requirements, paths to skip, and limits on stylistic findings** — review policy kept out of
the general context file. And the pre-pull-request stage requires the authoring agent to **run tests,
builds, linters, or visual checks and show the evidence**, with a **fresh-context subagent** reviewing
the diff before any human sees it, which is this page's context-primitive subagent used as an
independence mechanism rather than a compression one.

The limits are the usual ones for this material: the account is Anthropic reporting on Anthropic, with
no controlled comparison, and the authors note their own missing control — there are **no circuit
breakers** that tighten approval automatically when revert or incident rates worsen.

## The human-facing harness spends attention as well as tokens

[[Dan McAteer - Claude Mods and the Attention Interface]] describes event-driven
JavaScript/TypeScript mods that alter execution and rendering inside Claude Code.
His "Attention Interface" reframes the harness as deciding what the human should see and
act on, not only what tools the model can call.

An observing side agent reportedly warned him about pre-existing uncommitted edits.
His own supervisor, however, triggered on **99 of 111 turns** under its edit/command/
eight-tool-call rule, leading him to skim. This is trigger frequency from one person's use,
not a false-positive rate. The quoted **5-6k input-equivalent tokens per check on a 50k-token
session** is a README estimate dependent on cache state, not a measured universal cost.

The extension's usefulness and authority are independent. Mods are reportedly unsandboxed
and run with user permissions; a generated mod is not a restricted runtime merely because
its purpose is supervision. One "Solved" verdict accompanied **two gaps and three shortcuts**.
Alongside the reviewer-round caps above, this suggests evaluating interruption policy,
issues actually caught, and actionability rather than counting second opinions as assurance.
The proposal for a harness to suggest its own mods from transcripts remains future work.

## A harness built for many models finds that its changes are model-specific

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] tests the harness/engine split from
the vendor side. [[Factory AI]] holds the model fixed and swaps the harness: on Terminal-Bench 4,
Droid reports **3.5** points over Codex on GPT-6.1 Sol and **3.0 to 7.6** points over Cursor,
OpenCode, Devin, and Claude Code on Claude Opus 5.5, at **12%** lower cost than Codex and up to
**24%** lower cost on Opus 5.5. That is the comparison the model-plus-harness framing on this page
calls for, run with pinned harness versions and three trials per task. It is also Factory's own
benchmark of its own product, scored for cost and time only on tasks both harnesses passed in all
three trials; [[Benchmark Optimization]] carries the caveats.

The more durable finding is about transfer. Factory's argument for supporting many models is that
tuning against one makes it "hard to separate real progress from adaptations to that model's
quirks." Its own evidence shows how strong those quirks are. Numbering every line in file reads cut
Opus's cost by **22%** on one task and raised it by **8%** on GLM and **32%** on Kimi, models "that
had nothing to save." Making models prefer the Script tool needed prompt, tool-description, and
result-format changes, none of which worked on every model alone. The practical consequence is that
a model-independent harness is per-model configuration behind one interface: Droid tunes prompts,
tool descriptions, and tool-calling mode for each supported model, and shipped line numbering as an
option the model asks for when it needs it. This qualifies Raschka's observation above that
model-harness pairing "matters less than assumed": a model can still run well in a foreign harness,
but harness changes do not carry across models without measurement.

The post also restates this page's token-economics point from the harness side: "every turn
re-sends instructions, tools, and history," so the first request is cut hardest (**20,887** to
**13,055** tokens) and the request is kept append-only for the provider cache. Its loop rules — retry
dropped streams, stop after repeated identical calls — live in the harness so that "a new model gets
them on day 0." See [[Programmatic Tool Calling]], [[Harness Optimization]], and [[Agentic Loop]].

## Co-designed harnesses: native backends, and a harness tuned to its own model

Two vendor releases treat the model-specificity finding above as a design rule rather than a cost.
[[Georgios Konstantopoulos - Introducing Nanocode 1.0]] argues that because labs tune models to
their deployed harnesses, "Wrapping every model in one generic prompt leaves real capability on the
table". Nanocode therefore ships native backends for Codex, Claude, Antigravity and Pi that share
one durable runtime and tool layer, and lets a user "switch harnesses mid-thread". Execution is
split: the brain (model loop, session log, API keys) stays in the cloud, and "Hands" execution nodes
"dial outbound" "with zero open ports". The vendor claims that on Terminal Bench 4.1 "Nanocode
matches or edges out each lab's official harness at comparable or lower cost per pass", but the
capability chart is an image and the text gives no scores, task counts or variance. Its durability
design is on [[Harness State Authority]] and its Code Mode surface on [[Programmatic Tool Calling]].

[[Sakana AI - Sakana Code and Fugu Max v2]] takes the opposite route: one open-source harness
custom-tuned for one orchestration model. It also reports a rare crossed comparison that holds the
model fixed and varies the harness. On a five-benchmark average at xhigh effort, Sakana Code + Fugu
Max v2 scores **75.4** ($0.57 per task) against **72.5** for Codex + Fugu and **73.4** for Pi +
Fugu. At high effort, though, Codex + Fugu (**72.2**) edges Sakana Code (**72.1**). On GPT-6.2 Sol,
Sakana Code leads Codex by 0.9 points at xhigh (**65.7** against **64.8**) and 0.7 at high (**66.5**
against **65.8**). The harness runs used three trials per task on four benchmarks and one on
SWE-Atlas-QnA, and no variance is reported, so these margins may be within noise, and the cost
column still includes SWE-PolyBench runs that were dropped from the average after some agents
downloaded the reference fix (see [[Benchmark Optimization]]). The scaffold effect is visible inside
the same post: Terminal-Bench 4.0 moves from **72.2** with mini-swe-agent to **65.6** inside Sakana
Code, both at xhigh. See [[Sakana AI]].

Both co-design claims sit awkwardly with the minimal-harness result below, where
[[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] finds first-party
harnesses help lower-tier models and cost frontier ones. All three are benchmarks run by the party
that built the harness, so no independent comparison yet settles the disagreement.

## A Code Mode harness needs tools written for code, not for a shell

[[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]] reports that harnesses including Pi,
Factory Droid, and OpenAI Codex "now ship with or default to Code Mode": the model gets one code-execution
tool and calls the other tools as typed functions inside a script (see [[Programmatic Tool Calling]]).
He cites Factory's Droid 1.0 as the evidence, but merges two figures. In
[[Factory Research - Droid 1.0 - Building a Frontier Harness]], **3.5** points is Droid's whole-harness
margin over Codex on GPT-6.1 Sol, while **15%** is the cost saving reported for Script mode on Claude
Opus 5.5; neither number isolates Code Mode's effect on accuracy.

Schmid's practical warning is about the tools around the harness. Many tools, CLIs, and Agent Skills
"might not integrate cleanly out of the box because they were optimized for `bash` and human-readable
text rather than typed code execution." The implied migration task is that tool output must become
data a script can pass on, with declarations that say what each call returns. He prefers a JavaScript
or Python runtime to `bash` for the same reason: typed calls with native objects, `Promise.all`, and
`try`/`catch` replace "fragile bash string escaping", and a shell "only returns stdout text", so
images need a separate tool. That preference is argued, not measured. Factory's model-specific findings above suggest the move would
also need per-model tuning, since getting models to prefer the Script tool took prompt, description,
and result-format changes.

## Cache warmth can be harness state

[[Ashish Subedi - Why Antigravity Eats Weekly Quota Fast]] reads Google Antigravity's binary and finds
a dormant keep-alive module. It clones the last request, replaces the final prompt block with a single
period, sets `max_output_tokens = 1`, sends it in the background, and discards the reply so it "never
pollutes your conversation history". It pings at **4 min 30 s**, aborts at a **4 min 45 s** staleness
cutoff, and tracks a per-conversation ping budget. A server-side flag and a provider check that
restricts it to explicit-cache providers "(like Claude)" keep it off for Gemini. The author enabled it
on a patched binary and reports a hit across a pause of just over six minutes, with the transcript
unchanged ("zero trajectory growth"), on a single run with a different model from the baseline probes.

Two smaller findings matter for harness design. One-shot `agy -p` processes never hit the cache,
because one-shot mode re-initializes a step timestamp and breaks the prefix. And the `/btw` side
question forked a new conversation, costing a cold **17,697**-token call, "~26% more than just
accepting a cache miss". Even a five-word prompt started from **16,816** tokens of system prompt,
tools, MCP servers, and skills. Pinging is not free either: the author's break-even cap is **3** pings
at that context, and his larger savings figures are modeled, not measured (see [[KV Cache]] and
[[Context Engineering]]). Patching a vendor client may conflict with its terms.

## The native harness bought one model a little, and request size bought more

[[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]] reports a self-run test
of the belief that a model works best in the harness it was trained with. "Over more than 4,000 runs of
short terminal tasks", native harness tools made only one model clearly more efficient: Claude Opus 4.8
did **17%** less work and used **19%** fewer tokens with Claude Code's tools, while GPT-6 Astra and Sol
used **43 to 59%** more tokens with their own harness tools. What mattered was how much the agent sends
with each request: a minimal agent with one shell tool and a 12-line prompt used **58 to 76%** fewer
tokens than his standard agent. The test sits in a separate post the vault has not captured, and this
account gives no task mix or success rates.

The result fits the local-agent finding above that model-harness pairing "matters less than assumed".
It does not contradict Factory's finding that harness changes are model-specific: that a change does
not transfer between models is a different claim from a model needing its vendor's harness. Leaving the
vendor harnesses let Nijholt mix Anthropic, OpenAI, and Google models in one thread, which he runs in
MindRoom, a chat client he built. Before that he used T3 Code, "the open-source control plane for
coding agents", which he calls "a harness for harnesses" because it wraps Claude Code, Codex, and
OpenCode. Above twenty concurrent sessions it struggled: long threads were slow to open, and threads
running background tasks showed as idle.

[[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]] puts the opposite
emphasis compactly: "the model is the engine, the harness is the car", and "Put the same model inside
two of them and you get two different agents." It relays an April paper from Fudan and Peking
University in which one agent edits another coding agent's harness for ten rounds, lifting
Terminal-Bench 2 pass@1 from **69.7%** to **77.0%**, against **71.9%** for the human-designed Codex-CLI
harness, with **12%** fewer tokens on SWE-bench Verified; the gains "came from tools, middleware and
long-term memory, not from the system prompt". That agrees with the system-prompt removal recorded
above, but it is relayed without a link or paper details. The post's suggested first move is a Claude
Code Stop hook that runs the tests and exits with code 2 on failure, which blocks the stop and returns
the error to the model, so "'done' means the tests pass, not that the model feels finished". Nijholt,
by contrast, says the hooks he wrote two months earlier now "feel like they barely matter"; his example
is behavioural, an agent told not to merge that waits until asked. A test gate is a verifier rather than
a behavioural guard, and neither source measures how often either kind fires.

## A harness that decides almost nothing, measured against the vendors' own

[[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] runs the minimal-agent
idea above as a benchmark. Freehand keeps a ~200-word prompt with "No workflows, behavioral rules, or
runtime reminders", one bash tool whose timeouts the model sets, a history file the model prunes, and
a meter. The authors report that it beats Codex, Claude Code and Gemini CLI "in all 11 settings, by
5.1 points on average at 49% lower cost". For example, on Terminal-Bench 4 with Opus 5.5 it scores
**61.9** to Claude Code's **54.9**. The result is conditional. On lower-tier models "the first-party
harness still helps, leading Freehand by 5.1 to 6.7 points", while on frontier models Freehand leads
by 2.5 to 7.6. The authors call presets "a crutch" for weaker models and "a cage" for stronger ones.

This is stronger than Nijholt's token comparison because it reports scores, but it is the authors'
own benchmark. Its speed claim rests on a separate rerun ("17–62% longer"), while its own table has
Freehand at **58.9** minutes against Codex's **35.3** on Terminal-Bench Science. It also leaves open
the question this page asks about permissions: one unrestricted bash tool puts every control outside
the model's interface.

[[Yehuda Cohen - On Trying to Outrun AI]] is a practitioner trajectory in the same direction. He
built two harnesses of his own, then dropped them when new model releases "rendered its coordination
overhead wasteful and token-hungry" and "Vanilla Codex started feeling better". He now runs "Claude
Code supervising and orchestrating several Codex agents", on the view that "a light guiding touch is
far more effective than rigorous ceremony." He cites Freehand as outperforming other harnesses "both
in speed and outcomes when used with frontier models". That overstates the source: Freehand's own
table has it slower than Codex on Terminal-Bench Science (**58.9** against **35.3** minutes), and
first-party harnesses lead on lower-tier models. The account is one services-firm engineer's anecdote.

## Subscription limits and repository-shipped commands shape the harness too

[[Frank Rousseau - Agentic Coding on an Open-Source Project]] treats cost as a harness constraint. He
works within **$600 a month** for three Claude Ultra subscriptions, about **70B tokens** over ten
months, and estimates the same use at about **$30k** at API prices against roughly **$2k** spent (he
also writes "less than $2000"). His harness additions target the window and the bill: the
claude-carbon skill shows context size, API-cost equivalent, and emitted carbon, and RTK strips unused
characters from tool output. He lists building his own harness as a next step, because current ones
"tend to do too many things". The figures are his own estimates.

[[Goofy Fish - Make Your Own Game]] shows harness configuration distributed with a repository. A
visitor clones the games site's public repository, opens Claude Code in it, and types a `/game` command
with an idea; the agent "builds the game, tests it and draws the thumbnail", then walks the visitor
through a pull request. The style rules and the build and test steps travel with the repository rather
than with the contributor's setup, so every contributor's agent follows the same path. The page does
not show the command's contents, give acceptance numbers, or say whether it works outside Claude Code.

[[Jon Williams - Principles of Loop Engineering]] takes the repository point further: "The codebase
is the harness". His bots' markdown files, databases and MCPs live "in one monorepo with the
product", because "A bug fix fixes one bug. A change to the instructions applies to every change
after it." He spends half of each day on the harness. A `PostToolUse` hook lints after every write,
with "each error message ... written as a prompt". In January, CI at 100 PRs a day "came to more
than 13 hours of builds", and he brought it "from ten minutes to ninety seconds". Harness tools are
deleted "as readily as I build them", which is the eval-or-delete discipline above in practice,
though he reports no eval behind each deletion. All figures are self-reported from one company; the
loop side is on [[Loop Engineering]].

## The harness as the unit of post-training, and one install across harnesses

[[Hugging Face - Introducing Harness Adapters]] treats the harness as something a model is trained
for, not only run in. Hugging Face trains one LoRA adapter per harness on a frozen Qwen3.8-27B. RL
runs through the deployed harness, with a proxy recording its exact tokens, rather than through a
framework's re-implementation of the agent loop. The authors warn that "you cannot compare the
results across different harnesses", because pi compacts context and the other two do not, so every
gain is reported within one harness. Transfer is partial. Run under OpenCode, the pi adapter matches
OpenCode's specialist on Terminal-Bench 2.1; under Hermes it keeps about two-thirds of the
specialist's gain. This is the training-side counterpart of Factory's finding above that harness
changes are model-specific.

[[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]] shows the
distribution side. Uber's aifx CLI installs the same skills into Claude Code, Codex, OpenCode and
Uber's hosted agents. Skill Workshop recompiles a skill from its spec when a model or agent changes,
and compiling per model family is listed as a next step. Neither source measures how much of an
agent's result belongs to the harness rather than the model. See [[Harness Optimization]] and
[[Agent Skill]].

## What the client puts in the request: images by path, reasoning in history, and the completion cap

Two sources locate harness effects in how the client assembles each request, a layer that model
benchmarks do not see.

[[Jon Udell - If You're Watching Your Token Budget, Screenshots Are a Great Deal]] describes how
Bram, Udell's own front end for Claude Code, Codex, Antigravity and OpenCode, handles pasted
screenshots. Instead of "provider-specific image APIs or clipboard-image injection into the
terminal", it uses "a single local-file pipeline from paste to transcript". "Bram hands the agent a
local file path, not base64 bytes over the terminal", and each agent's own harness reads the file
through an `@path` attachment or a Read tool call and attaches the image to its multimodal request.
The front end stays harness-neutral because image handling is delegated to what each harness already
does, and the user sees the image in the transcript too. The limit is in accounting rather than
transport: Bram's image token breakdown "currently only counts images in Claude sessions". The
author built the tool, and no adoption or failure data is given. Image token costs are on
[[Context Engineering]] and [[Computer Use Agents]].

[[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]] shows that a client's history
policy can change the model's behaviour. When the agent client omitted the model's returned
reasoning from its history, Qwen4-35B-A3B returned no reasoning tokens on most later turns: **65 to
84%** of turns at low effort and **62 to 74%** at high effort, against **0 to 4%** at high effort
with reasoning retained. Every report in the test was still correct, so this is a change in
reasoning behaviour rather than in accuracy, but the worst omitted-reasoning run took **49** turns
and **1.21 million** input tokens against **24 to 28** turns with reasoning returned. The author's
explanation is Qwen4's chat template, so "an agent client that preserves only `content` and
`tool_calls` changes what the model sees on the next turn"; he infers this rather than tracing it in
code. Hermes Agent keeps reasoning in its history but sends it only if `reasoning_echo: true` is
set, and "some providers reject `reasoning_content`". The completion budget is another harness
parameter with hard failures: a redesign job failed until the cap rose "from 12K to 32K" ("The cap
has to hold the thinking and the whole file"). A planning agent placed in front of the model raised
one task's pass count and lowered two others. This is a single-operator study with at most three
runs per setting; see [[Reasoning Effort Control]].

## How the surrounding tools change the comparison

[[Koray Kavukcuoglu - Introducing Gemini Helium]]

For Helium at xhigh, the SWE-sweep gap between mini-SWE and Antigravity CLI with parallel workers is 9.8
percentage points, larger than the model upgrade within either harness. A controlled delegation test
would keep the harness fixed and vary only worker access.

[[Luke Hsiao - My Favorite Software in 2026]]

Hsiao separates keeping remote sessions alive from inspecting particular lines in a large change.
Session continuity and review granularity are independent properties of the surrounding tools.

[[Cognition - Neon vs Opus in Live Devin Sessions]]

The merge replay turned a model comparison into a tool-contract test. Explicit wording removed the
observed difference in asking for approval, but that behavioral result is weaker than a harness that
rejects an unauthorized merge.

[[Addy Osmani - Testing for Coding Agents]]

A completion hook can run a fast subset of high-value journeys while CI handles the longer suite.
Protecting tests only at the editor interface cannot establish that the acceptance contract stayed
unchanged, so changes to that contract need separate review at the repository boundary.

[[dmtrKovalenko - fframes]]

In fframes, feedback is an event with a scene, frame and optional annotated image. Receiving the event,
accessing the image and initiating another model turn are three distinct responsibilities of the
harness.

## Three responsibilities that survive a model upgrade

**Preserve who said what.** [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]] attaches a source and authority to messages, skills and tool
definitions before translating them to model-specific formats. **Observe what the model sees next.**
[[Drew Breunig - Can You Master a Tool You Can't Understand]] finds a change in file rereads after compaction that a summary-length chart would miss. **Check
what the runtime permits.** [[Dewan Ahmed - Sandboxes Are the New Permission Model]] treats a check that could not run as inconclusive rather than as an
enforced restriction.

The three reports have different evidence: a vendor design, personal session traces and individual
runtime checks. None shows that more autonomous planning can replace these responsibilities.

## Open questions

- How should local harness evaluation move beyond task-success rate to capture code quality and readability, which are hard to score automatically?
- As open-weight models keep improving, does the harness become the dominant differentiator — and will harness token efficiency matter more than model choice?
- What is the right default sandboxing and permission model for agents that run untrusted repositories?
- If hooks and skills encode policy, who reviews the guardrails, and what prevents an agent from editing the file that constrains it?
- A three-round review cap terminates the author/reviewer loop but encodes an untested judgement about
  the fourth round. What does a cap let through, and should the bound be rounds, wall-clock, or
  findings-per-round?
- `REVIEW.md` is described as load-bearing and is nowhere ablated. Does a repository-specific review
  policy file survive the same eval-or-delete test this page applies to `CLAUDE.md`?
- If harness changes are model-specific, how many per-model variants can a multi-model harness carry
  before testing every change on every family becomes the bottleneck?

## Related pages

- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Factory AI]]
- [[Benchmark Optimization]]
- [[Dan McAteer - Claude Mods and the Attention Interface]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[Sarthak Rastogi - Make Your Coding Assistant a 10x AI Engineer]]
- [[agent-engineer]]
- [[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Alex Watson - Add Runtime Controls to AI Agents with NVIDIA OpenShell]]
- [[E2B - Embed Runtime README]]
- [[Adam Faik - How to Build an AI-Native Software Factory]]
- [[Replit]]
- [[E2B]]
- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Agentic Reinforcement Learning]]
- [[Sebastian Raschka - Using Local Coding Agents]]
- [[Anthropic - The AI-Native SDLC Playbook]]
- [[AI-Native Software Development Lifecycle]]
- [[Anthropic]]
- [[Agentic Loop]]
- [[Agent Skill]]
- [[Tool Use and Function Calling]]
- [[Model Context Protocol]]
- [[Small Language Models]]
- [[On-Device Reasoning]]
- [[Mixture of Experts]]
- [[Model Routing]]
- [[Context Engineering]]
- [[AI Agents in Production]]
- [[Recursive Self-Improvement]]
- [[Alpha Signal - Why self-improving harnesses are the next frontier]]
- [[Sebastian Raschka]]
- [[AI Knowledge Base Overview]]
- [[Loop Engineering]]
- [[Graph Engineering]]
- [[Agent Security and Governance]]
- [[AI Builder Club - Build AI Agents]]
- [[Paul Iusztin - The Bare-Bones Coding Agent Loop]]
- [[Zach Lloyd - The computer use verification skill that every agent needs]]
- [[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]]
- [[Agent Frameworks]]
- [[Alyona Vert - 13 Frameworks and SDKs for Building AI Agents]]
- [[Programmatic Tool Calling]]
- [[Speculative Tool Execution]]
- [[Alex L. Zhang - Speculative Programmatic Tool Calling]]
- [[Harness Optimization]]
- [[Lilian Weng]]
- [[Philipp Schmid]]
- [[Addy Osmani]]
- [[Lilian Weng - Harness Engineering for Self-Improvement]]
- [[Philipp Schmid - Recursive Self-Improvement]]
- [[Addy Osmani - Audit your Agent files]]
- [[Harness State Authority]]
- [[Tool Roster Economics]]
- [[Can Bölük - The Harness Playbook]]
- [[GitHub - How We Make AI Coding More Cost Efficient]]
- [[Can Bölük]]
- [[GitHub]]
- [[Paul Iusztin - From 1 Bloated Context Window to 6 Scoped Subagents]]
- [[Paul Iusztin]]
- [[Agent Delegation]]
- [[Computer Use Agents]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Ashish Subedi - Why Antigravity Eats Weekly Quota Fast]]
- [[KV Cache]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
- [[Goofy Fish - Make Your Own Game]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Y Combinator Software - QM Multiplayer Agent Harness for Teams]]
- [[AI Builder Club - YC QM Agent Harness - A Source-Code Read]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
- [[Mikael - Local LLM Development Is Here]]
- [[Georgios Konstantopoulos - Introducing Nanocode 1.0]]
- [[Lydia Hallie - Rethinking Claude Code Best Practices]]
- [[Randal S. Olson - The Superpowers Plugin Is Probably Making Your AI Coding Agent Worse]]
- [[Jon Williams - Principles of Loop Engineering]]
- [[Sakana AI - Sakana Code and Fugu Max v2]]
- [[Sakana AI]]
- [[Jon Udell - If You're Watching Your Token Budget, Screenshots Are a Great Deal]]
- [[Yehuda Cohen - On Trying to Outrun AI]]
- [[Anand D N - Beyond Tokens per Second - Qwen4-35B-A3B on a GB10]]
- [[Reasoning Effort Control]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
- [[Drew Breunig - Can You Master a Tool You Can't Understand]]
- [[Dewan Ahmed - Sandboxes Are the New Permission Model]]
