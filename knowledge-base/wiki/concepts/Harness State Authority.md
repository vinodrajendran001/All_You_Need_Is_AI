---
type: concept
created: 2026-09-04
updated: 2026-12-18
tags:
  - concept
  - ai-agents
  - harness
  - systems
source_ids:
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-10-19-vercel-durable-harness
  - src-2026-11-04-axjns-synthetic-membrane-paper
  - src-2026-11-04-axjns-celln-execution-lease
  - src-2026-11-04-axjns-post-kubernetes-genai
  - src-2026-11-13-william-hu-always-on-agents
  - src-2026-12-09-alexander-osmonov-harness-plugins
  - src-2026-12-15-georgios-konstantopoulos-nanocode
status: active
---

# Harness State Authority

## Definition

Harness state authority is the question of **where the truth about an agent session lives**, and whether every
durable operation — rewind, fork, resume, replication, inspection — derives from that one place. A harness has a
single authority when any feature's state is journaled in the same structure as the transcript. It has multiple
authorities when features keep state beside the transcript, in closures, registries, or maps, and each such
feature must then be taught about every durable operation separately.

## Why it matters

Most harness discussion in this vault is about what a harness *does*: which tools it exposes, how it manages
context, how it loops. Authority is the question underneath. It determines whether the harness can offer rewind
and fork at all, whether a remote client can watch a session, and whether an extension author can add a stateful
feature without introducing a bug in an operation they never touched.

The stakes are unusually well evidenced. [[Can Bölük - The Harness Playbook]] audited **78 official Pi extension
examples: 60 were stateless; among the 17 with state, only two were correct.** These are maintainer-written
reference examples. When 15 of 17 demonstrations of a contract are wrong, the defect is in the contract. The
conclusion drawn is structural rather than educational: **"documentation would not repair this distribution of
bugs. The engine needs one place where state can exist."**

The failures are also diagnostic, because they are all the same failure wearing different clothes:

- a git checkpoint held in a transient `Map`, cleared by a settle event before `/fork` can use it;
- a turn counter in a closure that reports turn 4 after rewinding from turn 3 to turn 1, and zero after resume;
- a dynamically added tool that survives rewind and then disappears after resume;
- a "last message" bookmark that means last *in file order*, so it can bookmark a message on an abandoned branch;
- a tic-tac-toe move that vanishes when the session crashes and resumes, because live writes and restore reads
  use different entry types.

Each is a feature that stored state where rewind, resume, and fork could not see it.

## Current synthesis

**Durability has three implementations, and picking none is the common failure.** Preserve the history that
produces state (event sourcing); preserve the changes to the properties you care about (incremental snapshotting,
which the Source Engine uses for networking); or preserve the machine itself (diff the WASM memory). The
diagnosis of existing harnesses is that they use none of them consistently — "there are events, but state is not
really sourced from those events," violating the first principle of event sourcing: **state must be derivable
from the events alone.**

**One authority collapses several hard problems into one operation.** If the whole session materialises as a
single tree with a property-change patch journal, then:

- **Rewind becomes a diff.** Diff the current materialisation against the target state; a subagent element that
  disappeared is terminated by destroying the element, one that appeared is spawned by creating it. The delta
  *is* the lifecycle work list.
- **Prompts become projections.** The system prompt queries the same tree instead of receiving a large state
  object assembled by hand.
- **Replication becomes subscription.** A remote client consumes the patch stream rather than tailing a file.
- **Rendering becomes projection.** Streaming arguments mutate one child element, streaming output mutates
  another, and every client renders the same element state.

The property that makes this worth the rewrite is compositional: **"Adding a stateful feature never adds a call
site to rewind, fork, resume, or replication."** Multi-authority designs have the opposite property — each new
stateful feature adds work to every durable operation, which is precisely why 15 of 17 examples were wrong.

**Controller and actor must be separate.** When views read live session state directly, adding a subagent
inspector means plumbing controller state through UI internals. If the controller owns session state and actors
only render its snapshot and patch stream, then the terminal UI, a remote client, and a subagent inspector become
peers, and inspecting a child is just pointing an actor at the child's state.

**Configuration is state too, and benefits from the same treatment.** The proposed model is the Source Engine
convar: a typed variable with a name, default, help string, and flags declared **once at the definition site**,
where persistence, ownership, scope, replication, and replay-honesty are properties of the variable rather than
of a settings god object. A session-scoped convar is then just another journaled node in the authoritative tree,
and its flags declare how it participates in resume, rewind, spawn, replication, and archival. Inheritance stops
needing its own setting: a spawned child seeds every variable from the parent's live values by default.

**Loop-owning behaviours need a named primitive, or extensions invent private ones.** Installing two popular
workflow extensions for the same harness produces a mutual-exclusion warning — despite there being **no workflow
API**. Both extensions ship a private mutex, and both came from the same author, so the coordination only works
within one author's suite. The generalisable observation: **the missing abstraction becomes visible as soon as
independently written behaviours meet.** The proposed fix, a stack of Directors that own the decision to yield,
matters here mainly because the stack lives as a subtree of the session state — so rewind removes Directors,
resume restores them, and an inspector can see which behaviour currently owns the loop.

## A journal can be added from outside a harness, but it recovers only what the harness writes down

[[Pranay Prakash and Eric Dodds - Making Every Harness Durable]] approaches the same problem from the
opposite direction. Instead of rebuilding a harness around one journal, Vercel's `durable-harness` wraps
existing harnesses — Pi, OpenCode, Codex, and Claude Code — "from the outside, without changing the
harness." Before each model or tool call it writes an *intent* to a durable per-session log, and after
the call it writes the *outcome*. A queue message backstops each turn, so if the function running it
dies, a new function reads the log and continues. Harnesses that keep their own session files have every
record mirrored into the same log: Claude Code's transcript, Codex's rollout, and OpenCode's event store.

Two parts of the design follow this page's principles. **Recovery of calls derives from the log alone:**
completed calls are read back rather than re-run, and a call with an intent but no outcome is known to
have been interrupted. **Application state can join the authority:** a *document* is typed JSON stored in
the session log, and each `io.docs` edit "commits to the log alongside the tool's result", so a state
change cannot diverge from the call that caused it. The `virtual()` workspace's file tree is itself a
document. A `sandbox()` workspace is different: its `/workspace` sits on a Drive that "outlives every
sandbox and every function", and the article does not say that its changes commit to the log. That is the
property argued for above, adding a stateful feature without adding a resume call site, offered as a
library primitive rather than as an engine rewrite.

The limit is the one the 78-example audit predicts. Mirroring covers the records a harness writes to its
session files. State kept beside those files, such as the transient maps and closures listed above, is
not something the article says it captures. Outside-in durability can make the transcript and declared
documents resumable; it does not by itself give a multi-authority harness a single authority. The source
reports no recovery-time or failure-injection measurements.

## Several agents need one authority too, and execution can sit outside it

The material above concerns one session. The synthetic-membrane proposal in
[[axjns.dev - The Synthetic Membrane - A Coordination Layer for Multi-Agent AI Systems]] applies the same
principle to a team. Its proposed starting point is "a durable event history with materialised views for
incidents, claims, and tasks". Corrections append a superseding or retracting record and do not edit
history.

Its "recoverable state" requirement is the multi-agent form of resume. A replacement agent obtains "an
authorised snapshot and subsequent changes without replaying an entire conversation into its context
window". That is event sourcing with access control applied to the read.

The paper also offers a proposed, untested answer to this page's contention question. It separates data
that can merge from authority that cannot:

- CRDTs suit sets of observations or annotations. They "do not resolve contradictory diagnoses or enforce
  arbitrary cross-record invariants".
- Exclusive task ownership, approval and budget reservation need stronger coordination; a first
  implementation can use transactional updates within an incident partition, with version checks and
  lease fencing.
- The system should "fail closed for actions when it cannot confirm current authority", while read-only
  investigation may continue on explicitly stale state where policy permits.

It adds a warning that a single journal does not by itself cover effects. "Recording a halt in shared
memory is insufficient if workers continue using cached authority". The suspension has to be enforced
where execution happens.

Two companion posts give the remote-sandbox question a third design, after host journaling and Vercel's
outside-in log.

- [[axjns.dev - The Agent Environment Should Be a Lease]] puts a typed contract between Sympozium, the
  coordination system, and [[Celln]], the executor.
  - Sympozium submits an authorised request with a capability set, limits and an output destination.
  - Celln returns the outcome, provenance and an enforcement verdict.
  - "Sympozium owns the workflow; the executor validates the authority it is given and enforces it
    locally."
- [[axjns.dev - Post-Kubernetes Infrastructure for GenAI Workloads]] states the placement rule as a
  question: "which decisions must be durable before execution, and which can be reconciled afterwards?"
  Its example is Modal's vendor-reported launch path. Workers accept placements using local state and
  publish state asynchronously, with no synchronous durable write before a sandbox starts. The post adds
  that "launching disposable compute and approving a consequential external action do not require
  identical semantics".

Read against this page, the split keeps one authority for decisions and ownership. It lets launch-path
state be eventually consistent, and it treats the executor's verdict as a record returned to that
authority.

None of it is measured. There are no partition, revocation or failure-injection results. The lease post
names revocation of authority a running cell already holds as an open problem. The paper also warns
against putting every observation in one expanding Kubernetes custom resource.

## An always-on agent names the inbox as its source of truth but keeps state in several stores

[[William Hu - Building Always-On Agents]] states the authority rule for agents that sleep between
runs: "The inbox should be the source of truth". A woken worker pulls the latest events from the inbox
first, so if it dies mid-run a new one can pick up the same events, and only one worker is active per
inbox. A deferred tool call ends the run and saves the session mid-call; the answer returns as an
inbox event that resumes it.

The guide then gives timers, memory, and the outbox their own durable stores, and saved sessions are a
further piece of state. That is the multi-store arrangement this page weighs against a single journal.
The guide does not say how the stores stay consistent when a run crashes between writes. On this
page's reading, two gaps follow from the order it describes: a message sent but not yet recorded in
the past-messages memory could be sent again, and a follow-up marked done before its event is enqueued
could be lost. One worker per inbox removes contention within one user's inbox; it does not make the
writes atomic.

## Persistence as a replaceable service slot

[[Alexander Osmonov - What Every Agent Harness Is Missing]] treats where session state lives as a
pluggable service. In his Pydis harness, `persistence` "is just a service slot". An `EncryptedSessions`
plugin provides it, requires `sessions`, encrypts serialized session events with a team-controlled
KMS data key on save, and restores them through `ctx.sessions.restore` on load. The motivating case is
an M&A team whose payloads "can't live in the shared database at all". He argues that a tool cannot
do this "as it requires refactoring how the runtime persists state".

This makes the state authority configurable per team on a shared harness. It leaves the authority
questions on this page open. If a team's plugin owns the store, the post does not say who can replay
or audit those sessions, or how the shared runtime recovers them after a crash. The account is a
vendor opinion piece with code but no measurements.

## One append-only log as the only authority, and the forking it gives up

[[Georgios Konstantopoulos - Introducing Nanocode 1.0]] builds its harness on GateLog. A session is
"a single append-only log backed by SQLite, Postgres, or Cloudflare Durable Objects", and resumes,
live UIs and payment receipts are all derived from it. Stateless workers pick up a turn, commit one
row and exit, while readers tail the log. Against Pi-Durable 1.8 on Durable Objects, the vendor
chart caption gives "rows written per turn (1.01 vs 148)" and "DO SQLite database size (2.6 MB vs
37.3 MB at 6,400 turns)"; the main durability chart compares against Pi-Durable 1.7 instead. The
design is explicit about its cost. The linear log is what allows one row per turn "instead of ~148
normalized rows per turn", so there is no in-place tree forking; a fork starts a new session from a
snapshot. That gives up the rewind-and-fork property this page's tree-shaped authority offers. After
a crash, partial streams are dropped and read-only tool calls replayed, while "External side effects
(like posting a comment or sending a payment) are still fenced so they never run twice." This is the
single-authority principle built in from the inside, in contrast to the outside-in journaling of
[[Pranay Prakash and Eric Dodds - Making Every Harness Durable]], which wraps an existing harness.
All figures are vendor-run, and the side-effect fencing is stated without failure-injection results.

## Open questions

- **Does a single authoritative tree survive contention?** The design targets many agents in one workspace, but
  no concurrency or conflict-resolution results are reported. Multi-authority designs at least fail locally.
- **What is the cost of materialising state at an arbitrary journal point?** Rewind-as-diff assumes
  materialisation is cheap enough to do on demand for long sessions.
- **How much of the benefit needs the DOM specifically?** The source concedes an ECS or another serialisable
  representation would work, choosing XML for inspectability. If the authority property is what matters,
  the representation may be incidental — but no comparison is offered.
  [[Pranay Prakash and Eric Dodds - Making Every Harness Durable]] claims the resume-time property for
  typed JSON documents without a DOM, but describes no rewind or fork and offers no comparison either.
- **Is the 78-example result reproducible in other harness ecosystems?** It is a strong claim about one
  extension API. Whether harnesses with different contracts show the same defect rate is unknown, and the
  audit's own arithmetic does not close (60 + 17 = 77).
- **Where does state authority sit when the sandbox is remote?** [[Agent Security and Governance]] wants
  execution isolated; authority wants one journal. The proposed answer is that the host keeps journaling and the
  sandbox only executes, but the durability of that split under partition is untested.
  [[Pranay Prakash and Eric Dodds - Making Every Harness Durable]] ships a version of this split: the log
  lives in a storage backend, developer-supplied tools run in the developer's function, and only the
  shell and files move, either to a `virtual()` workspace whose file tree is a document in the log or to
  a sandbox whose `/workspace` sits on a Drive the article does not place in the log. It is a product
  design with no reported partition or failure-injection results.
- **Does outside-in journaling recover state a harness keeps outside its session files?** Extension state is the
  failure class this page documents, and the outside-in source does not discuss it.
- **Can partitioned transactions with lease fencing give a team one authority without one bottleneck?** The
  membrane paper concedes that a central service can become a bottleneck or failure domain, and that
  partitions force a tradeoff between availability and exclusive authority. No implementation has been
  measured.

## Related pages

- [[axjns.dev - The Synthetic Membrane - A Coordination Layer for Multi-Agent AI Systems]]
- [[axjns.dev - The Agent Environment Should Be a Lease]]
- [[axjns.dev - Post-Kubernetes Infrastructure for GenAI Workloads]]
- [[Celln]]
- [[Multi-Agent Coordination]]
- [[Can Bölük - The Harness Playbook]]
- [[Pranay Prakash and Eric Dodds - Making Every Harness Durable]]
- [[Vercel]]
- [[LLM Application Resilience]]
- [[Multi-Tenant Agent Architecture]]
- [[Coding Agent Harness]]
- [[Harness Optimization]]
- [[Tool Roster Economics]]
- [[Agent Plugin Architecture]]
- [[LLM-Native Extensible Software]]
- [[Agentic Loop]]
- [[Agent Delegation]]
- [[Agent Security and Governance]]
- [[Context Engineering]]
- [[Agent Memory]]
- [[AI Agents in Production]]
- [[Can Bölük]]
- [[William Hu - Building Always-On Agents]]
- [[Alexander Osmonov - What Every Agent Harness Is Missing]]
- [[Georgios Konstantopoulos - Introducing Nanocode 1.0]]
