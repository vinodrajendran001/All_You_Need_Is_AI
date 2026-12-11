---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-langchain-building-persistent-agents
source_title: "Building Persistent Agents"
source_author: "S. Runkle, V. Moreira, H. Chase, N. Drezner"
source_url: "https://www.langchain.com/blog/building-persistent-agents"
tags:
  - source/summary
  - agent-architecture
  - agent-memory
  - agent-governance
  - production-agents
source_ids:
  - src-2026-12-08-langchain-building-persistent-agents
status: active
---

# Building Persistent Agents

## Summary

LangChain's white paper names a category it calls *persistent agents*. These agents:

- "Work toward a goal that outlasts any single run";
- "Are always-on, waking up when something happens and picking up where they left off";
- "Get better over time by learning from past runs";
- "Are multiplayer and multi-surface".

Because such agents are autonomous, you "can't simply specify exact behavior". The paper instead looks
at behavior through three lenses: **designed** (a context-managing harness plus reliable runtime),
**observed** (traces, evals and agent-assisted analysis), and **governed** (deterministically enforced
boundaries and permissions).

Each lens is mapped onto LangSmith products: Deep Agents, Agent Server, Managed Agents, Engine, Agent
Registry, LLM Gateway, Tool Gateway and Sandboxes. The paper closes with a free one-month LangSmith Plus
trial. It is a vendor white paper, and nearly every mechanism is described as a LangChain feature, with
no measured results.

## Key claims

### The category and its examples

- Examples include OpenClaw ("the first well-known agent in this category"), Meta's Muse, Instinct,
  Claude Duet, OpenAI Dots, xAI's Grok Bot and LangChain's own GTM Agent and LangSmith Engine. Vertical
  examples are Actively's "motions", Harmonic's self-scheduling Scouts and Hone's Engines.
- What separates a persistent agent from LangChain's earlier "ambient agents" is that "it can
  orchestrate itself, deciding which events to respond to and what to work on next".

### Always-on: three triggers, availability and proactivity

- The three trigger types are real-world events (GitHub, email, Slack), developer schedules, and agent
  schedules "configured by the agent". The paper notes that Anthropic calls such agents "always-on
  agents".
- **Highly available.** The agent answers users while background work runs. DeepSeek's "Super-agents"
  split an orchestrator that talks to users from background workers.
- **Proactive.** This comes from a heartbeat or a scheduler. OpenClaw "wakes on a heartbeat every 30
  minutes by default", reads a checklist, and "can also rewrite that checklist". Self-scheduling "is
  how a persistent agent orchestrates itself".

### Improving over time

- Memory learns from four signals: a **seed**, **feedback**, **outcomes** and **discovery**. GTM Agent
  compares a rep's edit with its own draft to learn that rep's style.
- "Storing memory is the easy part". The hard part is pruning stale or contradictory entries.
  **Dreaming** is "a scheduled background run that reads the agent's recent traces and updates its
  memory before the next run". GTM Agent's version is a weekly job.

### Designed behavior: harness, runtime, platform

- The analogy is a hospital: the doctor is the harness (Deep Agents), operations is the runtime (Agent
  Server), and the equipment is the environment.
- **Agent Server** has run priorities and "double texting" strategies for messages that arrive
  mid-run: reject, enqueue (the default), interrupt, rollback and steer. It also offers durable
  execution "the same pattern workflow engines like Temporal brought to long-running backend jobs".
  A paused approval "holds no active compute, only persisted state".
- **Managed Agents** add channels, user-owned or agent-owned connections, self-scheduling tools,
  managed memory and sandboxes. The paper attributes the separation of the agent loop from the sandbox
  to Anthropic ("splitting the 'brain' from the 'hands'"), and cites Ramp's Laminar and OpenAI as
  following it.

### Observed behavior

Traces, evals and LangSmith Engine, which turns production traces into issues, regression cases and
pull requests. The paper says Engine has "already helped engineers analyze more than 120 million
traces".

### Governed behavior: five questions

- Governance "puts deterministic boundaries around your agents outside their prompts by answering
  five questions": which agents exist, who they act for, what they may do, how to shut them down, and
  what they did. The paper cites Anthropic's sandbox-escape findings and
  [[OpenAI - The Hugging Face Incident and the Road Ahead]] as evidence that goal-directed agents work
  around soft rules.
- **Identity.** Each agent has its own identity per environment. On a user's request it is "limited to
  the overlap of what that person and the agent are allowed to do". Background work runs under its own
  service identity. GTM Agent's email tools work only in a DM, so "one rep's inbox never leaks to
  others".
- **Credentials and limits.**
  - Credentials stay in LangSmith and are attached only as requests leave, so the agent "never holds
    the underlying OAuth tokens or API keys".
  - LLM Gateway enforces spend caps ("an hourly cap catches a retry loop").
  - Tool Gateway blocks actions or requires approval.
  - Sandboxes enforce default-deny egress "on the host outside the microVM".
- **Stopping.** An always-on agent "wakes back up on its next trigger", so stopping one takes more
  than cancelling a run. The answers are spend and rate limits, key revocation, gateway block policies
  and an Agent Server kill switch for in-flight and queued runs.

## Why it matters

It is the vault's second detailed account of always-on agents after
[[William Hu - Building Always-On Agents]], this time from a framework vendor. It adds a sharper
definition for [[Agentic Loop]]: self-scheduling, not event-triggering, is what makes an agent
persistent. Its four memory signals and trace-driven dreaming add to [[Agent Memory]]. Its five
governance questions and gateway-based enforcement are a compact checklist for
[[Agent Security and Governance]]. Its harness/runtime/platform split is a vendor's version of the
framework-boundary question in [[Agent Frameworks]].

## Tensions / open questions

- **Vendor white paper.** Every capability maps to a LangSmith product, and no reliability, cost or
  safety numbers are given. The examples of other companies' agents are descriptions, not evaluations.
- **Two definitions of "always-on".** The paper reserves "persistent" for agents that self-schedule.
  Hu treats proactivity as just another timer event that enqueues work. Whether self-scheduling is a
  difference in kind or only in who writes the timer is unresolved.
- **Self-rewriting checklists and agent schedules.** An agent that sets its own schedules and rewrites
  its own heartbeat checklist is editing its own triggers. The vault's governance page treats
  constraints an agent can edit as no constraints. The paper puts hard limits in gateways, but it does
  not say whether schedules themselves are governed.
- **Dreaming is unmeasured here.** The vault's earlier evidence is mixed: a consolidation step "helped
  weak models and not strong ones". The paper's claim that better memory means faster goal progress is
  asserted, not tested.

## Affected pages

- [[Agentic Loop]]
- [[Agent Memory]]
- [[Agent Security and Governance]]
- [[Agent Frameworks]]

## Raw capture

- [[knowledge-base/raw/sources/Building Persistent Agents]]

## Citations

- Canonical URL: <https://www.langchain.com/blog/building-persistent-agents> (the capture's
  `utm_source=tldrai` parameter removed).
- LangChain white paper by S. Runkle, V. Moreira, H. Chase and N. Drezner (names as captured),
  published December 8, 2026; captured December 10, 2026. The closing LangSmith Plus trial offer is
  promotional and excluded from the claims above.

## Related pages

- [[Agentic Loop]]
- [[Agent Memory]]
- [[Agent Security and Governance]]
- [[Agent Frameworks]]
- [[Agent Observability]]
- [[Multi-Tenant Agent Architecture]]
- [[Continual Learning for Agents]]
- [[William Hu - Building Always-On Agents]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Instinct]]
- [[Alexander Osmonov - What Every Agent Harness Is Missing]]
