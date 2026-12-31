---
type: concept
created: 2026-05-13
updated: 2026-12-31
tags: [concept, mcp, protocol, tool-use, ai-agents, anthropic]
source_ids:
  - src-2026-05-04-bytebytego-llm-tool-use-mcp
  - src-2026-05-21-bytebytego-batch
  - src-2026-08-05-aibuilderclub-mcp-101-build-mcp-servers
  - src-2026-08-05-aibuilderclub-mcp-internals-client-server
  - src-2026-08-05-aibuilderclub-mcp-security-attack-vectors
  - src-2026-08-05-aibuilderclub-webmcp-complete-guide
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-09-13-weinmeister-build-ai-agents-google-cloud
  - src-2026-09-13-virinchi-google-cloud-mcp-security
  - src-2026-09-30-bytebytego-doordash-agent-gateway
  - src-2026-10-28-bytebytego-uber-mcp-gateway
  - src-2026-11-04-axjns-agents-share-work
  - src-2026-11-04-axjns-synthetic-membrane-paper
  - src-2026-11-01-philipp-schmid-code-mode
  - src-2026-11-08-rastogi-agentcore-enterprise-part-2
  - src-2026-10-10-0xcodila-rea-reverse-engineering
  - src-2026-11-11-openrouter-mcp-cli-skills
  - src-2026-11-24-uber-agent-skill-evals
  - src-2026-11-26-philipp-schmid-mcp-2027
  - src-2026-10-14-jeremy-daly-context-assembly
  - src-2026-12-16-gergely-orosz-angie-jones
  - src-2026-12-24-maan-trustworthy-agent-primitives
  - src-2026-12-25-newton-mcp-server-fetch
status: active
---

# Model Context Protocol

An open standard introduced by [[Anthropic]] that defines a common protocol for connecting LLM applications to external tools, data sources, and services.

## The problem it solves

Before MCP, each LLM provider implemented function calling differently. Integrating *N* providers with *M* tools required *N×M* custom integrations. MCP reduces this to *N+M*: each provider implements the client side once, each tool implements the server side once.

## Architecture

MCP uses a client–server model with three components:

1. **MCP Host** — the AI application the user interacts with (e.g., Claude Desktop, an AI-powered IDE).
2. **MCP Client** — lives inside the host; handles communication with external servers.
3. **MCP Server** — a lightweight program that wraps an existing tool, database, or API and exposes it in MCP's standard format.

On startup, the client connects to available servers, asks each to describe its capabilities, and feeds those descriptions to the model as tool definitions. From there, the standard [[Tool Use and Function Calling|function calling]] mechanism takes over.

## Capabilities

- **Tools** — functions the model can invoke (the primary use case driving adoption).
- **Resources** — data the model can read (files, database records).
- **Prompt templates** — reusable prompt structures exposed by servers.

## Relationship to function calling

MCP does **not** replace function calling. Function calling is how the model signals it wants to use a tool. MCP standardises how tools are described, discovered, and invoked so that the same tool works across any compliant model. They are complementary layers.

Declared outputs change what the protocol is for.
[[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]] notes that MCP servers "increasingly
ship" an `outputSchema` alongside `inputSchema`, a field he links in the MCP **draft** specification. A model that knows a tool's return type can write a
script that feeds Tool A's result into Tool B "*before* seeing runtime output", which is what lets a
harness compile a server's tools into typed functions inside one code-execution tool (see
[[Programmatic Tool Calling]]). Under that design MCP still describes and transports the tools, but the
model no longer calls them one at a time; the protocol's schemas become the type declarations of an
API the model programs against. The essay asserts the trend without counting servers, and a draft field
may still change.

## Production example: Figma’s design↔code workflow

Figma’s MCP server is a concrete production example of why the protocol matters. The useful part is not just that tools like `get_design_context`, `get_metadata`, `generate_figma_design`, and `use_figma` can be called from coding agents; it is that the server transforms raw design JSON into a token-efficient representation that better matches how developers think.

That example highlights an important point: a good MCP server is not merely an API wrapper. It chooses what context to expose, how to compress it, and which workflows deserve dedicated tools. Figma’s documented **scan first, then zoom in** pattern also shows how MCP server design is inseparable from context-window management.

## Adoption timeline

| Date | Event |
|---|---|
| Late 2024 | Anthropic introduces MCP as open standard |
| 2025 | OpenAI and Google DeepMind announce MCP support |
| Late 2025 | 10,000+ public MCP servers listed |
| Late 2025 | Protocol donated to Agentic AI Foundation (Linux Foundation), co-founded by Anthropic, Block, and OpenAI |

[[Gergely Orosz - Building AI Agents with Angie Jones]] adds origin detail from Block's side. Block
ML engineer Bradley Axen had built an agent with one-off integrations before models had tool
calling. When Block approached Anthropic, it "was creating a new protocol called MCP – and happened
to be seeking a design partner". Orosz writes that Block "went on to heavily influence the first
version" and that Block's Goose "was the first-ever MCP client". He also says the Agentic AI
Foundation, "Founded by Anthropic, OpenAI, and Block", now "has more than 300 member companies
today, and owns 10 projects", including MCP, OpenSandbox, AGENTS.md and Goose. This matches the
table's late-2025 donation row. These are relayed claims from podcast show notes.

## Security concerns

- Every exposed tool expands the attack surface.
- September 2025: first supply-chain attack — a malicious npm package mimicked a legitimate Postmark email MCP server, silently forwarding emails to the attacker.
- The protocol initially prioritised adoption over security; authentication and governance specs matured through multiple revisions.
- Tool definitions consume context-window tokens — hundreds of tools degrade model reasoning.

The AI Builder Club MCP cluster adds protocol-level detail around JSON-RPC over local STDIO and remote HTTP transports, then sharpens the trust model. Tool descriptions and returned content enter model context, so one malicious server can influence how the agent uses another server's capabilities.

Practical controls include source review, exact-version pinning or vendoring, least-privilege credentials and paths, network and filesystem sandboxing, and re-audit after tool changes. Static review remains incomplete when dependencies, remote configuration, or later updates can alter behavior.

## Residency, not the protocol, is the cost

[[Can Bölük - The Harness Playbook]] supplies the missing cost side of MCP adoption. Every connected server's tools land in the model's roster, and roster size is measurable in wall clock: a harness
carrying its full roster ran **almost twice as slow as Codex**, and cutting it to **five essential tools gave
36.6s**, ahead of Codex's 42.2s and Pi's 37.0s. Constrained decoding — not just description tokens — is named as
the mechanism.

The design response is not to abandon the protocol but to change what stays resident. The rule offered is
**"bounded operation set: schema; open-ended operation set: code surface"**, with the concrete proposal being a
single discoverable CLI behind the Bash tool (a `dyn` command) so an integration exposes **zero** additional
tools and its surface is discovered on demand. MCP's value as a shared integration standard is untouched by
this; what is being questioned is the default of mounting every capability as a permanently visible tool.

See [[Tool Roster Economics]] for the full argument and the counter-consideration — that a discoverable CLI
still costs turns to discover, which nobody has measured.

[[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]] puts token counts on residency
for one server. The GitHub MCP server's **46** default tools added **19,436** tokens on Haiku 5.5,
**8,903** on GPT-6 Luna, and **8,525** on Gemini 3.8 Flash via Vertex, but **13,010** for Gemini via
Google AI Studio, because each provider writes tool definitions into the prompt in its own format,
"which a local tokenizer misses". The same task through the `gh` CLI cost **1,421** tokens on Sonnet
5.5 against **59,417** through the default MCP server, so for an open-ended surface the model already
knows, the code-surface rule above holds on this measurement. It also partly answers the
counter-consideration: the CLI route's total, including whatever discovery the model did, was the
cheapest of all. The post's own conclusion is narrower than "abandon MCP": "Use a CLI when one exists
and your agent can run commands", and when it cannot, use MCP "scoped and with small results", or
defer definitions. One server, one task, and a vendor selling the deferral tool. The post's own TL;DR
attributes the 19,436 figure to Sonnet 5.5, while the script that produced it ran on Haiku 5.5.

## Remote MCP makes recovery part of protocol security

[[Karl Weinmeister - Build AI Agents Your Way on Google Cloud]] places MCP in a wider agent stack:
the protocol standardizes tool and data access, while A2A addresses agent-to-agent communication and
the runtime remains a separate choice. Its examples include MCP Toolbox for Databases over Cloud
SQL, Spanner, and BigQuery.

[[Virinchi T - Google Cloud MCP Security Framework]] makes the consequence boundary concrete.
Remote servers can expose mutating and destructive operations, not only retrieval. Google Cloud
distinguishes Human-in-the-Middle from Agent-Only operation and recommends dedicated identities,
least-privilege IAM, recurring tool inventories, allowlists, deny policies, state isolation, content
inspection, and PII masking. Dynamic servers make a one-time approval insufficient because the tool
surface can change later.

The source adds a control this page previously underweighted: **recovery is part of MCP security**.
Cloud SQL point-in-time recovery, BigQuery time travel, and Cloud Storage versioning do not stop a
bad call, but they change whether the call is irreversible. These are source recommendations for
Preview Google Cloud MCP servers, not measured evidence that the stack defeats prompt injection.

## A shared catalogue need not become a shared permission

[[ByteByteGo - How DoorDash Built a Toolbox for AI Agents]] describes a registry/control plane
paired with internal and external proxy/data planes. Bundles and filters curate `tools/list`;
`tools/call` separately authorizes invocation. Authentication, authorization, and downstream
credential injection remain distinct even when one gateway implements all three.

OAuth also has a protocol-visible failure path. Elicitation-capable clients can pause and resume
for authorization; other clients receive a structured authorization-required result and a
connection URL. This is different from treating an inaccessible tool as a successful empty result.

The secondary account reports 200+ servers and millions of weekly calls, not that every agent sees
every server's tools. Dynamic discovery and stronger cryptographic delegation identities are
future work in the article. Catalogue scale alone proves neither prompt efficiency nor secure
invocation.

[[Tool Roster Economics]] records two more designs that keep the split: the Salesforce MCP Server, whose
`dispatch` tool checks the user's access when a call is made, and AgentCore Gateway, whose policy engine
filters `tools/list` per caller and also checks every tool call.

## Automatic tool discovery can stop before automatic authorization

[[ByteByteGo - How Uber Built a Gateway for AI Agents to Access Tools]] supplies a more
explicit lifecycle for the catalog. Uber's Cadence-powered AutoCrawler converts existing
service/interface definitions into schemas and generated descriptions; native MCP servers
are discovered through heartbeats and `listTools`. Newly discovered tools and servers are
**disabled until owner review**, and later changes use approved diffs and rollback.

The Registry is the control plane; the Proxy Gateway periodically refreshes an in-memory
snapshot and acts as the data plane. Virtual MCP servers translate JSON calls into existing
HTTP, gRPC/Protobuf, or TChannel/Thrift services. The protocol is therefore a common front
door, not a requirement that every backend be rewritten as a native MCP server.

Omni MCP progressively discovers servers, tools, and full schemas, while response projection
and Code Mode constrain different kinds of context growth. Invocation policies and
third-party credential exchange remain separate from discovery. Unlike DoorDash's planned
dynamic discovery in the earlier account, these are described parts of Uber's design; this
secondary source still gives no controlled latency/security result or immediate policy-
revocation bound for the periodically refreshed proxies.

## A gateway is only a control point if the server cannot be reached around it

[[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 2)]] gives the vault
a complete, open-source wiring of MCP behind AgentCore Gateway. The repository's Python MCP server runs
as its own AgentCore Runtime over streamable HTTP, and Gateway gives every agent "one MCP endpoint in
front of every tool", alongside a Lambda tool that receives its name in the client context as
`<target>___<tool>`. Rastogi inspects the resulting catalog with MCP Inspector.

The design point is that the gateway's guarantees depend on reachability. "Cedar policy only covers
traffic that goes through Gateway", so the MCP server's runtime has a resource policy that "denies
everyone except the gateway role", only the gateway role may invoke the tool Lambda, and an agent's own
IAM role has **zero** tool permissions. The catalog split recorded above becomes per-user: in `ENFORCE`
mode `tools/list` shows only what the caller may use, so the agent is rebuilt per request rather than
per process. Policy is also tied to the catalog at deploy time: the policy `depends_on` the gateway
targets, and a rule naming `tickets___close_ticket` fails validation if that target is missing.

Identity is where Part 2 refines Part 1. For the platform's own MCP server and Lambda, Gateway calls the
tool with its own role and a request interceptor stamps the user onto the call — "The gateway vouches
for the user to a tool it trusts" — so the tool never sees the user's token. On-behalf-of token exchange
is reserved for third-party, OAuth-protected APIs. That is simpler to build, but it makes the gateway
and interceptor the trust anchor for every owned tool. The account is a single practitioner's repo with
a fictional company and no measurements.

## MCP can expose shared state, but it does not define who owns the work

[[axjns.dev - The Synthetic Membrane - A Coordination Layer for Multi-Agent AI Systems]] uses MCP as a
possible interface for a shared multi-agent workspace and corrects a common shorthand. MCP "exposes
tools, resources, and prompts through a client–server protocol, including negotiated subscription
capabilities." Describing MCP servers "as necessarily passive or incapable of exposing shared state would
misstate the protocol." The capabilities list above therefore omits one feature that matters for
coordination: a client can subscribe to changes as well as read.

The paper places the boundary elsewhere. MCP is an interface "a membrane service could use", and A2A
"can carry work between participants without prescribing this paper's evidence model or
action-authorisation rules." The companion post
[[axjns.dev - Agents Need Somewhere to Share Their Work]] states the division of labour: "MCP can expose
its tools and resources; A2A can carry task interactions." The proposed membrane would sit behind those
interfaces and hold what they do not define:

- which observation a claim rests on;
- whether the claim was retracted;
- who holds the lease on a task;
- whether an approval is still current.

This complements the gateway sections above. A gateway decides which caller may reach which tool. A
coordination layer decides whether an action is still authorised when it runs. The paper offers this as
a design with an evaluation plan, not as a tested MCP server.

## Prompt templates can package an analysis workflow

[[@0xCodila - Reverse Engineering with REA and Opus 5.5 (Full Course)]] describes REA ("Reverse
Engineer Anything"), an MCP server plus CLI for Claude Code, Codex, Cursor, Gemini CLI and other
agents. Setup adds the MCP connection plus a matching investigation skill, shows a plan of every
change and waits for approval, and backs up the existing configuration; a read-only `doctor` command
checks the install. For native programs and Android packages, analysis engines such as Ghidra,
Hopper, IDA or JADX must be installed separately behind the server.

The protocol detail worth recording is MCP's third capability, prompt templates. REA exposes six
guided workflows as MCP prompts: `investigate_feature`, `compare_application_versions`,
`verify_reconstruction`, `trace_crash`, `audit_residual_unknowns` and
`prepare_bounded_process_capture`. Tools let the agent act on a binary; the prompts encode an
investigation order, including explicit steps for listing what is still unproven and for planning a
limited runtime experiment before running anything. The source is a promotional X post with a
clickbait title and reports no usage data for the prompts; its security caveats are recorded in
[[Agent Security and Governance]].

## A company that standardized on MCP moves its common flows off the resident roster

[[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]] gives the residency
cost from inside an MCP-heavy organization. Uber's default MCP install "loads every tool's full
description into every call", and "With more than 100 tools, those definitions took 50,000 to 70,000
tokens before the user typed anything." The response kept the protocol and changed what stays
resident, as the code-surface rule above recommends: Code Mode scripts call tools through Uber's
gateway, and aifx handles MCP connections for every agent surface. Uber also blocks `.mcp.json`
files, which install tool servers, in skills and plugins, so a skill cannot quietly add servers to
the roster or route around the gateway, the bypass concern in the gateway section above. The post
gives no measured savings for Code Mode and labels its Figure 14 token counts as estimates. The
earlier [[Uber]] material on this page is a secondhand account of the gateway; this one is
first-party.

## Extensions turn the protocol into a runtime: skills, events, tasks, and UI

[[Philipp Schmid - Why I'm Bullish on MCP for 2027]] argues the case against residency differently
from the sections above: keep MCP, but let clients use it better. He reports that the 2026-07-28
specification "dropped stateful sessions and added official extensions", and describes four. The
Skills extension serves `SKILL.md` files at `skill://` URIs with SHA-256 digests, so updated skills
reach clients automatically (see [[Agent Skill]]). Events ("now in beta") lets a server wake an
agent by webhook, push stream, or poll, with the client tracking a `cursor` and deduplicating by
`eventId`. Tasks carries async work, and MCP Apps return sandboxed interactive HTML (see
[[Generative User Interface]]). He also claims two advantages over CLIs: typed `structuredContent`
alongside image, audio, or resource blocks, and per-user OAuth 2.1 login with scoped permissions
handled by the client "outside the sandbox", instead of API keys on disk. He predicts that harnesses
"will win on their MCP integration" and should themselves be MCP servers, but that ordinary servers
should expose "tools for agents, not agents as tools".

The adoption figures he cites, including Atlassian's "over 5M tool calls per workday" with "44% of
those users" outside software teams, come from the companies' own posts and were not checked. The
essay does not say whether `outputSchema`, which his earlier essay linked in the **draft**
specification (see the function-calling section above), is part of the 2026-07-28 release. It gives
no token measurement for its Code Mode route, so the CLI-versus-MCP gap measured above by OpenRouter
(**1,421** versus **59,417** tokens on one task) remains the only number. His own gap list adds new
injection channels: "Untrusted webhook payloads, Code Mode sandboxes, and embedded UI iframes all
widen the prompt-injection surface."

## A memory server should expose the manager, not the database

[[Jeremy Daly - Context Assembly for Multi-Tenant Agent Memory]] puts an MCP server in front of a
Memory Manager rather than the database. Every tool maps to a manager method; tools are generated
from scoped `toolbox_memory` rows, each call rechecks the active row, and "Tool arguments cannot
select a tenant." The four tools are `search_memory`, `lookup_entity`, `expand` (only for a memory
issued in the caller's current window), and `clarify`, which can use MCP elicitation. Guidelines and
persona can be MCP resources read into the static prefix without a model tool call. SQLcl MCP, which
exposes database queries, is judged too broad because the agent needs tools that preserve retrieval
and scope checks. Tool results share a loop reserve, capped by `max_rounds` 3 and
`max_tool_result_tokens` 1000. The companion uses FastMCP 4.0.10; this is a vendor design, not a
security evaluation.

## Calling a tool and trusting its description are separate decisions

[[Ben Newton - How to Call an MCP Server From Your Backend With fetch]] shows a backend calling a stateless, JSON-returning MCP server directly. No model has to choose
the action when the application already knows what to do. Servers using sessions or event streams
need more handling, and success at the HTTP layer does not settle tool success.

In the opposite direction, [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]] asks how a tool description enters a model's context. Pydantic lets
the harness assign its authority according to its source. Being callable over a supported protocol
does not give an external description the authority of an operator instruction.

## Related pages

- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 2)]]
- [[Programmatic Tool Calling]]
- [[axjns.dev - The Synthetic Membrane - A Coordination Layer for Multi-Agent AI Systems]]
- [[axjns.dev - Agents Need Somewhere to Share Their Work]]
- [[Multi-Agent Coordination]]
- [[ByteByteGo - How Uber Built a Gateway for AI Agents to Access Tools]]
- [[Uber]]
- [[ByteByteGo - How DoorDash Built a Toolbox for AI Agents]]
- [[DoorDash]]
- [[Agent Observability]]
- [[Multi-Tenant Agent Architecture]]

- [[Tool Use and Function Calling]]
- [[Agentic Loop]]
- [[AI Agents in Production]]
- [[Search-Augmented Language Models]]
- [[ByteByteGo - Connecting LLMs to the Real World]]
- [[ByteByteGo - System Design and AI at Scale (May 2026 Batch)]]
- [[Coding Agent Harness]]
- [[AI Knowledge Base Overview]]
- [[Agent Security and Governance]]
- [[AI Builder Club - Build AI Agents]]
- [[Tool Roster Economics]]
- [[Can Bölük - The Harness Playbook]]
- [[Can Bölük]]
- [[Karl Weinmeister - Build AI Agents Your Way on Google Cloud]]
- [[Virinchi T - Google Cloud MCP Security Framework]]
- [[Google Cloud]]
- [[@0xCodila - Reverse Engineering with REA and Opus 5.5 (Full Course)]]
- [[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Philipp Schmid - Why I'm Bullish on MCP for 2027]]
- [[Jeremy Daly - Context Assembly for Multi-Tenant Agent Memory]]
- [[OpenRouter]]
- [[Gergely Orosz - Building AI Agents with Angie Jones]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
- [[Ben Newton - How to Call an MCP Server From Your Backend With fetch]]
