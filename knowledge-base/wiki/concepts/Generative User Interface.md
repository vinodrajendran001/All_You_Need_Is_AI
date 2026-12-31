---
type: concept
created: 2026-10-16
updated: 2026-12-31
tags: [concept, software-architecture, extensibility, state]
source_ids:
  - src-2026-08-20-jeremy-morrell-extensible-software
  - src-2026-10-09-rabi-guha-intelligent-ui
  - src-2026-10-30-figma-fluent-editing-model
  - src-2026-11-23-bas-nijholt-orchestrating-orchestrators
  - src-2026-11-13-william-hu-always-on-agents
  - src-2026-11-26-philipp-schmid-mcp-2027
  - src-2026-12-14-stratechery-ai-computers
  - src-2026-12-22-chen-kay-chatgpt-intelligent-ui
  - src-2026-12-17-georgios-konstantopoulos-liquid-software
  - src-2026-12-21-alphasignal-engineering-digital-twins
  - src-2026-12-23-gechev-cognitive-adaptive-uis
status: active
---

# Generative User Interface

## Definition

A generative user interface is an interactive presentation whose structure or behavior is
produced by a model and interpreted by an application runtime. It may use a constrained
component language rather than unrestricted HTML. Generation, validation, execution, rendering,
and state ownership are separate architectural decisions.

## Why it matters

Streaming a useful interface requires more than syntactically valid final code. Partial
revisions must remain interpretable, user actions need stable state, and generated logic must
not inherit all the host application's privileges. These are runtime contracts, not properties
that a prompt can guarantee.

## Current synthesis

### A trusted host can interpret generated artifacts

[[Jeremy Morrell - Extensible Software in the Age of LLMs]] proposes a trusted application
shell that owns identity, storage, routing, and privileged capabilities while generated
extensions run behind narrow interfaces. It emphasizes durable, inspectable artifacts.

[[@rabi_guha - How ChatGPT Intelligent UI Works]] supplies a narrower observational example:
Markdown/JSX-like DIL is compiled into JavaScript plus data tables; an isolated worker
reconciles a UI tree and sends operations to a host-owned component renderer. Event handlers
cross as identifiers, and local interaction can update state without another model call.
This is third-party web reverse engineering, not OpenAI's specification or a security audit.

The shared design principle is to constrain what the generated artifact may express and
invoke while retaining host authority. It does not imply the two systems use the same
implementation or offer the same guarantees.

### Streaming continuity is not durable application state

The Intelligent UI account describes keyed state surviving recompilation and a last-working
program retained when a revision fails. Those mechanisms can preserve a slider's value during
streaming without establishing cross-session persistence, deterministic replay, schema
migration, or recoverable storage.

Morrell's durable-extension proposal therefore asks a further question: what artifact and
state survive the conversation, who can inspect them, and how are later versions upgraded?
The vault distinguishes both from [[Harness State Authority]], where authoritative state
must survive execution boundaries independently of generated descriptions.

### A catalog is only one execution path

The account observes roughly 70 native registered components and 39 in captured responses.
These are a dated registry and sample, not a stable public API. AppBlock separately runs
generated HTML/CSS/JavaScript in an iframe, and some native properties accept raw CSS.
Catalog validation cannot be generalized into a prohibition on arbitrary styling or into
an assurance covering every runtime path.

Likewise, compilation checks, a worker, an iframe, restricted globals, and a watchdog serve
different purposes. Their presence does not demonstrate containment or accessibility.
Fallback behavior also needs an explicit diagnostic policy rather than silently presenting
stale output as the requested new interface.

### Editing an existing design is a different contract from generating one

The two accounts above generate a new interface and let a host interpret it.
[[Josh Clemm - How We're Training a Figma-Fluent Editing Model]] starts from an interface that
already exists. [[Figma]]'s agent edits work on the canvas: spacing, a color, a layout rework
after feedback. The model reads and writes designs in **Figma's native file format**, so its
output is applied straight back to the canvas instead of being compiled into a separate runtime.
The worked example's success criterion is that the inserted component is "present, legible, and
contained" and that "unrelated content is preserved".

That shifts what has to be validated. Here the native format plays the part a constrained
component language plays above. Figma pairs deterministic validators of structure with visual
model judges, and scores dimensions such as alignment, contrast, request fulfillment and use of
the correct component separately. Expert designers calibrate and review the results. Generation from
scratch is not routed to this model: image generation, vectors and new explorations go to
third-party models, and the first-party model handles precise edits. The account is first-party,
and it reports no accessibility, versioning or state-persistence guarantees of the kind raised
above.

### Generated interfaces that return a decision to the agent

The accounts above generate or edit an interface for a user to keep. Two newer sources use a generated
interface as a one-off question from an agent.

- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]] lets an agent that
  proposes a UI change send an interactive HTML canvas into the chat thread, where he can "click
  through the variants, toggle states and send my choice back to the agent directly from the page".
  The three embedded examples were built by his development agent with placeholder data, and their
  submit buttons only show a preview.
- [[William Hu - Building Always-On Agents]] shows an approval request to the user, for example
  "through an interactive card built with MCP Apps". The run that asked has already ended, and the
  user's answer arrives as a new inbox event that resumes the saved session.

Here the generated interface is part of the agent's control flow, so the state contract runs the other
way: the user's choice must reach the agent, and the session it resumes must still be valid when the
answer arrives. Neither source says how a stale or repeated answer is handled.

### MCP Apps as a cross-client format for server-supplied views

[[Philipp Schmid - Why I'm Bullish on MCP for 2027]] describes MCP Apps
(`io.modelcontextprotocol/ui`) as a protocol extension: a tool server returns "sandboxed interactive
HTML views" with the media type `text/html;profile=mcp-app`, and compatible clients render them in
place. The use cases are inspection rather than generation, such as a p95 latency chart, a live
dashboard, or a design deck, so the user is not forced "across 4 browser tabs". He names Slack's MCP
client, Claude's interactive connectors, and Google Antigravity as clients that render them inline
in chat, in side panels, and as custom file viewers. It is the format behind the approval card in
Hu's account above. Here the interface comes from the tool's server rather than being generated by
the model, and the host's sandbox is the trust boundary. Schmid lists "embedded UI iframes" among
the channels that widen prompt-injection risk, and the essay does not cover state persistence or
accessibility.

## An industry argument that generated UI replaces apps, and leaves the phone

[[Stratechery - AI Computers]] makes the strategic case for this page's subject. The essay argues
that "AI output is completely disposable, and intended for one person", so "the market for new apps
(and, my bet is, for old apps) is going away." It revisits its own 2024 forecast as
"Half-right, half-wrong". The right half: "the future is generative UI". The wrong half: wearables
would become "general purpose computers in their own right". Instead, "the computer that matters is
the AI agent"; devices only give it input and "a way to display output". The author's own setup
shows what that means. One display service renders the agent's conversation summary, to-do items
and status on a workbench screen, any TV and an iOS app where items "can have images and custom
responses". That puts the generated surface outside any single app or device. This is one power
user's custom rig and a strategy argument, not an adoption measurement. The essay does not address
the state-durability and host-trust problems recorded above.

## What the generated interface must preserve

[[Andrew Chen and Ethan Kay - How We Built Intelligent UI in ChatGPT]]

Chen and Kay supply first-party evidence for a distinction the web observations could only partly
resolve: the server can close a partial component for display, but the client must preserve its identity
when the next program arrives. A control that renders promptly yet resets after a user moves it fails
the second contract.

[[Georgios Konstantopoulos - The Dawn of Liquid Software]]

A design system can limit what varies without forcing every user to become a designer. This qualifies
the prediction that generated surfaces will replace apps: reusable components make customization
possible but do not establish demand for it.

[[Alpha Signal - LLM-Assisted Digital Twins for Engineers]]

The distillation twin places observed and inferred quantities in synchronized views and colors estimates
by uncertainty. The interface must preserve where each value came from, or a convincing rendering can
make an estimate look like a sensor reading.

## A user can slow down for more than one reason

[[Minko Gechev - Cognitive-Adaptive UIs]] describes a prototype that changes an interface using signals such as cursor movement,
scrolling, selection and navigation loops. A pause might mean careful comparison, confusion or an
interruption. The displayed confidence values are illustrations; no user study establishes that the
classifier can tell those cases apart.

A useful test would compare an inferred change with a user-selected mode and record how often people
immediately undo it. That would measure the cost of a wrong inference, not just the speed of a
redraw.

## Open questions

- Which state must survive a revision, a failed worker, and a new session?
- How are capability grants and data access constrained on each execution path?
- How are accessibility, replay, versioning, and user-visible compilation failures assessed?
- When a model edits an existing artifact rather than generating one, which unchanged elements
  must a validator prove were preserved, and can visual judges detect structural regressions?

## Related pages

- [[@rabi_guha - How ChatGPT Intelligent UI Works]]
- [[Jeremy Morrell - Extensible Software in the Age of LLMs]]
- [[LLM-Native Extensible Software]]
- [[Josh Clemm - How We're Training a Figma-Fluent Editing Model]]
- [[Figma]]
- [[Harness State Authority]]
- [[Agent Security and Governance]]
- [[OpenAI]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[William Hu - Building Always-On Agents]]
- [[Model Context Protocol]]
- [[Philipp Schmid - Why I'm Bullish on MCP for 2027]]
- [[Stratechery - AI Computers]]
- [[Apple]]
- [[Minko Gechev - Cognitive-Adaptive UIs]]
