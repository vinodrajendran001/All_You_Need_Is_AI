---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-alexander-osmonov-harness-plugins
source_title: "What every Agent Harness is missing"
source_author: "Alexander Osmonov"
source_url: "https://glass.ramp.com/news/what-every-agent-harness-is-missing"
tags:
  - source/summary
  - harness-engineering
  - agent-architecture
  - enterprise-ai
source_ids:
  - src-2026-12-09-alexander-osmonov-harness-plugins
status: active
---

# What Every Agent Harness Is Missing

## Summary

Alexander Osmonov leads Laminar, "Ramp's custom harness and managed agents platform". He argues
that DeepSeek's paper *A Programming Paradigm for Spatiotemporal Composability* has one practical idea
the major harnesses ignore: "everything in the harness is a plugin." To understand the idea he ported
the Cordis library from TypeScript to Python as Pydis, which he has open-sourced. In his examples a
harness is assembled from plugins (`Sessions`, `Projection`, `SystemPrompt`, `Tools`, `ToolCalls`,
`LlmRuntime`, a router, `Loops`, `Swarms`), and "new functionality can be added independently of
other existing plugins."

The post is "an opinionated explanation" aimed at leaders. It makes three arguments: separate the
product from the harness, design the harness so that "changing your mind" is cheap, and let many
teams share one harness while each writes its own last 20% as plugins. It reports no measurements
and promotes Ramp's own platform and its Glass product.

## Key claims

### Product is not harness

- "A harness is the headless for-loop that owns the runtime underneath, ensuring that durability, tool
  execution, context, and the core primitives for building an agent run smoothly." Products such as
  Codex or Claude Code are built on top of one.
- The analogy is that "You wouldn't call Salesforce a database." Separating the layers tells you which
  one to fix when you investigate a trajectory. Owning the harness lets Ramp add missing primitives,
  such as "pausing a loop for an approval or steering a subagent mid-turn", natively instead of
  "hacking around this at the product layer".
- Scale, self-reported: "our platform runs millions of sessions a day across 100+ agents", including
  Stack, Inspect and Glass.

### Prepare for the unexpected

"Half of what we build in harnesses today will either be obsolete with better models or replaced by
better patterns." His examples are predictions:

- compaction logic made unnecessary by "10M-token context windows";
- Code Mode made redundant when models "natively emit DAGs of parallel tool calls";
- swarm topologies beaten by "one stronger model".

The remedy is to "swap out a plugin, measure performance, and keep building."

### Many teams, one harness

- Teams across support, finance, ops and sales should run on a shared harness so that "every team
  benefits automatically". Each writes "the last 20%", which is "the hardest and arguably the most
  important", as its own plugins. A useful plugin can then be adopted by other teams, and the code
  "stays proprietary instead of becoming another feature on a vendor's roadmap". He quotes Aaron Levie
  that agent platforms in each vertical need "a ton of domain depth and custom implementation".

### A worked plugin: encrypted sessions

- The scenario is an M&A deal team whose session payloads "can't live in the shared database at all".
  They need a KMS key their own team controls and a separate store "like a dedicated S3 bucket".
- "A plain tool can't do this, as it requires refactoring how the runtime persists state." In the
  plugin design, `persistence` "is just a service slot". An `EncryptedSessions` service provides it,
  requires `sessions`, encrypts events with AES-GCM under a KMS data key on save, and decrypts on load.
  Adding it is "a one-line change".

### Control your harness

- He extends Satya Nadella's and Nikesh Arora's argument that companies should "control their
  intelligence" from models to harnesses.
- The harness should be "legible, reverse-engineerable", and every abstraction "needs to earn its
  place", in the spirit of `llm.generate()`.
- His vision is that Glass will write, test and store "custom plugins on your company's behalf".

## Why it matters

The post uses "plugin" in a different sense from [[Agent Plugin Architecture]]. There, a plugin is a
distributable bundle of skills and MCP servers. Here it is any runtime component, including
persistence, the loop and swarms, and it matches the "plugin kernel" posture that page records for
DeepSeek Harness on Cordis. The encrypted-sessions example puts the authority over where state lives
into a swappable service. That is a design answer to questions in [[Harness State Authority]], and a
per-team isolation mechanism. Its product/harness split and shared-platform argument add a
build-your-own option to the build-versus-adopt discussion in [[Agent Frameworks]].

## Tensions / open questions

- **Vendor and opinion piece.** No latency, reliability or adoption numbers support the plugin approach.
  The scale figure is self-reported, and the post ends by promoting Glass.
- **Plugins that replace persistence are privileged code.** The vault's plugin page warns that
  packaging "does not isolate their effects" and that a plugin able to swap runtime parts can weaken a
  boundary. The post does not discuss who reviews a team's plugins, or how a misbehaving persistence
  plugin is contained. The example keeps data from the platform team, which "still holds the keys"
  to the shared store, but a team's plugin code still runs inside the shared harness. The vision of
  Glass writing plugins for companies would turn this into a problem of agent-written extensions.
- **Predictions are not results.** The "half will be obsolete" examples (10M-token windows, native
  parallel-call DAGs) are forecasts. The vault has measured evidence on compaction and Code Mode that
  these forecasts do not engage with.
- **One loop, many plugins vs less harness.** The post argues for more composable harness machinery,
  while [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] and
  [[Lance Martin - Unhobbling Agent Harnesses]] argue for less model-facing structure. These can
  coexist (plugins mostly sit below the model), but none of the three sources tests the combination.
- The DeepSeek paper itself is cited by arXiv link (2608.25512) but not captured in the vault.

## Affected pages

- [[Agent Plugin Architecture]]
- [[Harness State Authority]]
- [[Agent Frameworks]]

## Raw capture

- [[knowledge-base/raw/sources/What every Agent Harness is missing]]

## Citations

- Canonical URL: <https://glass.ramp.com/news/what-every-agent-harness-is-missing>.
- Post on Ramp's Glass news site by Alexander Osmonov (Engineering category), published December 9,
  2026; captured December 10, 2026. Pydis and Cordis are linked from the post as GitHub repositories.

## Related pages

- [[Agent Plugin Architecture]]
- [[Harness State Authority]]
- [[Agent Frameworks]]
- [[Coding Agent Harness]]
- [[Multi-Tenant Agent Architecture]]
- [[DeepSeek]]
- [[Salesforce]]
- [[Philipp Schmid - Recursive Self-Improvement]]
- [[LangChain - Building Persistent Agents]]
