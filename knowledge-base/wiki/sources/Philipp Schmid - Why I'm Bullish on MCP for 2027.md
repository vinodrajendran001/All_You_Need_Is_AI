---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-11-26-philipp-schmid-mcp-2027
source_title: "Why I'm Bullish on MCP for 2027"
source_author: "Philipp Schmid"
source_url: "https://www.philschmid.de/mcp-2027"
tags:
  - source/summary
  - mcp
  - tool-use
  - agent-harness
  - agent-skills
source_ids:
  - src-2026-11-26-philipp-schmid-mcp-2027
status: active
---

# Why I'm Bullish on MCP for 2027

## Summary

[[Philipp Schmid]] argues that the Model Context Protocol, after 18 months in which "context bloat"
sent many developers to command-line tools plus Skills files, is becoming "the integration layer for
agent harnesses in 2027". He writes that he "never believed in" the move to CLIs and progressive
disclosure.
The essay walks through six developments that he says answer the early complaints: Code Mode with
typed `outputSchema`, native multimodal results and client-side OAuth, Agent Skills served inside MCP,
always-on MCP Events, MCP Apps for interactive views, and harnesses that are themselves MCP servers.
It closes with three unsolved gaps (observability of intent, discovery, and prompt-injection surface)
and a design rule: "Good MCP servers expose tools for agents, not agents as tools."

It is an opinion and forecast piece. Its adoption figures are relayed from linked company posts, and it
reports no measurement of its own. It is the follow-up to his Code Mode essay,
[[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]], and extends that argument from the
harness to the protocol.

## Key claims

### Adoption figures, relayed

The opening cites third-party numbers without reproducing them: at Linear and Notion "agents now create
roughly half of all issues (~2.4M/week) and pages, with Notion reporting 60x MCP traffic growth";
Atlassian's MCP "handles over 5M tool calls per workday, and 44% of those users sit outside software
teams where CLIs were never an option"; Neon's agent usage over MCP "grows 14% week over week"; and
Apple "now ships local MCP servers for Pages, Numbers, and Keynote". The
[2026-07-28 specification](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
"dropped stateful sessions and added official extensions".

### Code Mode needs declared return types

With plain tool calling, each step costs a model turn, and joining two servers' data "uses the model's
context as memory for intermediate payloads". In Code Mode the harness exposes MCP tools as functions
in a sandbox, and the model writes one script. Schmid says this is "already becoming the default in
OpenCode 2.0, Claude Code, OpenAI Codex, Pi, and Factory Droid". It works best when a server declares
`outputSchema` alongside `inputSchema`, so the client can generate typed stubs and return
`structuredContent` directly. His example joins Linear priority-1 issues with Sentry error counts in
one script, so "Only the joined summary enters model context".

### Two advantages claimed over CLIs

- **Multimodal results:** a tool call can return typed `structuredContent` alongside separate image,
  audio, or embedded resource blocks.
- **Credentials:** CLIs and `curl` need API keys on disk or in environment variables "with broad
  permissions"; an MCP client runs per-user OAuth 2.1 login and scoped tool permissions "outside the
  sandbox", so the agent never holds raw credentials.

### Skills move inside MCP

The Skills extension (`io.modelcontextprotocol/skills`) serves each skill at a `skill://` URI with
parsed YAML frontmatter and a file manifest carrying SHA-256 digests. When a vendor updates a skill,
"the digest changes and clients pull the new version automatically", replacing manual file syncs. The
loading sequence is progressive: on connect the harness calls `skills/list` and injects only each
skill's `name` and `description`; when needed it calls `resources/read` (or `skills/get` for unlisted
skills) or caches files locally keyed by digest. Schmid reports Anthropic shipped Skills over MCP "in
public beta across Claude and Claude Code", with servers such as Shopify, HubSpot, and Atlassian
serving playbooks tailored to each logged-in user's account or organization.

### Always-on agents through MCP Events

MCP integrations were pull-only. The Events extension (`io.modelcontextprotocol/events`, "now in
beta") lets a server list events and lets the client hold a subscription in one of three modes:
**webhook** (`events/subscribe`, signed HTTP POSTs to a host callback), **push** (`events/stream`) or
**poll** (`events/poll`, for local tools without a public URL). The client tracks a `cursor` and
deduplicates by `eventId`; the harness wakes the agent and either injects the event into "the same
trajectory" or spawns "a new isolated trajectory per alert". Durable harnesses such as ChatGPT expose a
callback endpoint registered "under a renewable TTL". Shop MCP and Vercel are named as early event
servers, and MCP Tasks (`io.modelcontextprotocol/tasks`) handles async work.

### MCP Apps and harnesses as MCP servers

MCP Apps (`io.modelcontextprotocol/ui`) return sandboxed interactive HTML (`text/html;profile=mcp-app`)
inside clients; Slack's MCP client, Claude's interactive connectors, and Google Antigravity are named.
Schmid predicts that "the best agent harnesses in 2027 will win on their MCP integration", and that a
harness should itself be an MCP server: subagents as MCP Tasks, a shared "swarm board" of tools to post
findings and claim work, and Events to wake the coordinator. But regular servers should keep "clean,
typed tools and structured data"; wrapping a product behind one `ask_agent` endpoint "starves it of the
context your agent already holds".

### What still needs work

Servers see tool calls but not the user's conversation (passing `telemetry.intent` or a feedback tool
such as Cloudflare's `submit_feedback` helps); submitting to "5 different registries doesn't scale",
so he points to a `/.well-known` discovery proposal; and "Untrusted webhook payloads, Code Mode
sandboxes, and embedded UI iframes all widen the prompt-injection surface."

## Why it matters

The vault's MCP material so far has mostly treated the protocol as a cost to contain: residency of tool
definitions in [[Tool Roster Economics]], gateways and credentials in [[Model Context Protocol]]. This
essay argues the opposite direction, that MCP is growing from a tool transport into a runtime with
skills distribution, event triggers, async tasks, and UI. It gives [[Agent Skill]] a concrete
answer to keeping skills current (content digests served by the vendor), gives the always-on design in
[[William Hu - Building Always-On Agents]] a protocol-level trigger source, and extends
[[Generative User Interface]] with MCP Apps as a cross-client format. It also widens the claimed
adoption of [[Programmatic Tool Calling]].

## Tensions / open questions

- **Against the vault's one measured comparison.** [[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]]
  measured one GitHub task at **1,421** input tokens through the `gh` CLI against **59,417** through
  the default MCP server on Sonnet 5.5. Schmid answers the bloat complaint with Code Mode and typed
  stubs, but reports no token count for that route, so whether it closes the gap is unmeasured here.
- **The adoption list grew between essays.** On November 1 he wrote that Pi, Factory Droid, and OpenAI
  Codex "now ship with or default to Code Mode"; here OpenCode 2.0 and Claude Code are added and the
  claim is softened to "becoming the default". Apart from the earlier essay's note that Factory
  switched Droid 1.0 to Code Mode, neither essay documents the defaults.
- **Status of the pieces.** Events is "now in beta", Skills over MCP is a "public beta", and the
  essay does not say whether `outputSchema`, which his earlier essay linked in the **draft**
  specification, is in the 2026-07-28 release.
- **The adoption numbers are ambiguous and unverified.** The sentence does not say which company the
  "~2.4M/week" figure belongs to, and "60x" has no time window. None were checked against the linked
  posts.
- **Credentials claim versus residual risk.** Client-side OAuth keeps raw keys out of the sandbox, but
  the essay's own gap list adds three new injection channels (webhook payloads, sandboxes, UI iframes)
  without proposing controls for them.
- **Who it serves.** Schmid works at Google DeepMind (per [[Philipp Schmid]]); Google Antigravity is
  among the named MCP Apps clients. The "44% outside software teams" figure is the strongest argument
  in the essay against CLIs, and it is Atlassian's own number.

## Affected pages

- [[Model Context Protocol]]
- [[Agent Skill]]
- [[Programmatic Tool Calling]]
- [[Generative User Interface]]
- [[Philipp Schmid]]

## Raw capture

- [[knowledge-base/raw/sources/Why I'm Bullish on MCP for 2027]]

## Citations

- Canonical URL: <https://www.philschmid.de/mcp-2027> (the captured link carried a
  `utm_source=tldrnewsletter` parameter, removed here).
- By Philipp Schmid on philschmid.de, published November 26, 2026; captured November 28, 2026.

## Related pages

- [[Philipp Schmid]]
- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[Model Context Protocol]]
- [[Agent Skill]]
- [[Programmatic Tool Calling]]
- [[Tool Roster Economics]]
- [[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]]
- [[Generative User Interface]]
- [[William Hu - Building Always-On Agents]]
- [[Multi-Agent Coordination]]
- [[Agent Security and Governance]]
- [[Agent Plugin Architecture]]
- [[Coding Agent Harness]]
