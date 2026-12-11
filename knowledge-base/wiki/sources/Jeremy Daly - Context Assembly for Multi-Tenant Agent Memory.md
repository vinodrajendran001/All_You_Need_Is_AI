---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-10-14-jeremy-daly-context-assembly
source_title: "Context Assembly for Multi-Tenant Agent Memory: Budgets, Selection, and Tool Calls with MCP"
source_author: "Jeremy Daly (Oracle Developers blog)"
source_url: "https://blogs.oracle.com/developers/context-assembly-for-multi-tenant-agent-memory-budgets-selection-and-tool-calls-with-mcp"
tags:
  - source/summary
  - agent-memory
  - context-engineering
  - multi-tenant
  - mcp
source_ids:
  - src-2026-10-14-jeremy-daly-context-assembly
status: active
---

# Context Assembly for Multi-Tenant Agent Memory

## Summary

The final article in Jeremy Daly's Oracle Developers series on multi-tenant agent memory. It covers
the step between retrieval and inference: building the prompt from stored memory "under versioned
rules", and recording "every rendered memory the model saw". The thesis is that "The context window
needs a fixed layout, a token budget, and selection rules. Every included memory needs provenance, and
every exclusion needs a recorded reason." It runs one synthetic example throughout. A user asks
whether Helios-RAG is "still the one to beat" at "0.92 on BEIR", but that figure was corrected to 0.78
nDCG@10. A naive assembler that lets old turns and a July summary repeat 0.92 "would be wrong". The
article gives the layout, a stored budget, a five-step selection order, tiered fitting, a manifest,
replay with Oracle Flashback Query, and an MCP server in front of the memory manager. It is
first-party vendor material with a companion notebook; its figures come from a small synthetic corpus,
not a benchmark of the approach.

## Key claims

### Layout: fixed, stable prefix, and dynamic slices

The window is sorted into what is fixed by versioned policy, what is "Stable within a scope"
(guidelines, persona and tool definitions, forming a static prefix), and what changes per question.
Nine slices run "from most stable to most volatile": guidelines, persona, tool surface, durable
facts, evidence, recalled history, volatile tail, current question, then tool results appended during
tool use. An unchanged prefix allows prompt caching, with the cache boundary after the tool surface,
though "Cache controls and eligibility depend on the provider and model." Each memory record carries a
citation ID, type and status (`current`, `historical`, `unverified`, or evidence), and "These labels
don't prove a claim is correct or prevent prompt injection." Retrieved text "stays quoted material
even when it contains a command."

### A budget stored as a versioned, tenant-scoped policy

The budget is a row in `guideline_memory` (key `context_budget`), so a policy change creates a new
version that the manifest references. The example values: `usable_context` 5000, `output_reserve`
400, `tool_reserve` 1000, `request_overhead_reserve` 500, `max_rounds` 3, `max_tool_result_tokens`
1000, scoring weights rerank 0.60, confidence 0.25 and recency 0.15, and `recency_days` 60. Slice
shares differ by intent: for `comparison`, durable facts 0.15, evidence 0.60, recalled history 0.05,
volatile tail 0.20; for `fact_check`, 0.40, 0.25, 0.10 and 0.25. Subtracting reserves "leaves 3,100
tokens before charging the fixed slices", and the tool reserve is shared across all rounds. If the
fixed slices do not fit, "assembly fails with an error naming the slice": "Silently truncating a policy
is a compliance bug." Counting uses tiktoken's `o200k_base` plus a framing reserve, with the provider's
token-counting endpoint as an optional check. "A larger context window still needs a budget."

### Selection order and tiered fitting

Selection runs in five steps:

1. Scope and lifecycle: VPD removes other tenants' rows, and deleted, superseded, expired and
   not-yet-effective rows are excluded.
2. Deduplication across types.
3. Conflicts: "Current canonical facts take precedence over derived claims, and narrower scope wins
   within a claim."
4. Scoring with the stored weights: BGE logits pass through a sigmoid, and types without confidence
   use 0.5. "Neither value is a probability that a claim is correct."
5. Tie-breaking by priority, then `valid_from`, then source table and row ID.

Fitting is greedy, trying each candidate as full, summary, then pointer. "Required canonical facts
enter at full size before optional candidates; assembly fails if they cannot fit." Summaries are
"derived context", stored with source identity, hash, generating model and prompt version.

### Manifest and replay

"Every assembled window writes a `context_manifest` event in `conversation_memory`, even without a
model call." The example manifest records SCN 4310196, renderer and selection versions, the budget
reference, intent `fact_check`, a request hash, the corrected fact (51 tokens, `current`) and the July
summary (96 tokens, `historical`), and version 1 of the fact excluded under rule `lifecycle`. A
manifest "does not establish that the provider completed the call", and manifests, pointer maps and
compression fall under the same retention and deletion rules as the source data. Replay reads source
rows with Flashback Query at the recorded SCN and checks the request hash. On Oracle AI Database 26ai
Free (23.26.3.0.0), "replay matched the recorded request hash", but "Setting UNDO_RETENTION alone is
insufficient to establish a fixed replay window", and the companion does not configure the longer
Flashback Time Travel archive.

### MCP in front of the memory manager

Every MCP tool maps to a Memory Manager method; tools are built from scoped `toolbox_memory` rows, and
each call rechecks the active row and access policy. Verified authentication claims set the tenant:
"Tool arguments cannot select a tenant." The four tools are `search_memory`, `lookup_entity`
(returning 0.78 with "labeled 0.92 history"), `expand` (only for memories issued in the caller's
current window), and `clarify`, which can use MCP elicitation. The companion uses FastMCP 4.0.10; SQLcl
MCP is judged too broad for this agent. Tool results get a memory ID, provenance and token count, and
share the cumulative loop reserve.

### Fetch, clarify, or answer; and testing

Fetch when evidence is missing and authorised, clarify when the gap is the user's intent, or answer
with stated limits. "Watch for the agent that never asks", which chains four tool calls where one
question would do. Fixed parts are tested like pure functions and dynamic parts through provenance.
Answer quality is a separate check: "the model can return 0.78 while ignoring the citation
instruction", and a correct value "is not enough to demonstrate grounding". The companion uses 23
research documents and 137 chunks.

## Why it matters

This is the most detailed specification in the vault of how a multi-tenant agent turns stored memory
into a prompt. For [[Multi-Tenant Agent Architecture]], it places the tenant boundary in
authentication and the database rather than in tool arguments. For [[Context Engineering]] and
[[Agent Memory]], it treats the window as a versioned policy with fail-closed fixed slices and a
recorded reason for every exclusion, which addresses how to handle conflicting stored facts. For
[[Agent Observability]], the per-window manifest records what the model saw, and for
[[Model Context Protocol]] it shows a deliberately narrow, policy-checked tool surface.

## Tensions / open questions

- **No evaluation of the approach.** The example is synthetic, and the reported checks are that VPD
  enforced tenant isolation during Flashback reads, that replay matched the recorded request hash, and
  that saved runs show the model returning 0.78 while ignoring the citation instruction.
- **Vendor-specific mechanisms.** VPD, SCNs and Flashback Query are Oracle features; the article does
  not say what replaces them elsewhere.
- **Fail-closed assembly trades availability for correctness.** A request fails rather than truncating
  policy; the operational cost is not discussed.
- **Greedy fitting bends priority order.** The article notes that "smaller memories can fit after a
  larger one is skipped", so a lower-priority memory can be seated while a higher-priority one is not.
- **The capture is imperfect.** Figure captions appear shifted relative to the image descriptions, and
  the FAQ is cut off after its last question, "Is MCP required for context assembly?".

## Affected pages

- [[Multi-Tenant Agent Architecture]]
- [[Context Engineering]]
- [[Agent Memory]]
- [[Model Context Protocol]]
- [[Agent Observability]]

## Raw capture

- [[knowledge-base/raw/sources/Context Assembly for Multi-Tenant Agent Memory Budgets, Selection, and Tool Calls with MCP]]

## Citations

- Canonical URL:
  <https://blogs.oracle.com/developers/context-assembly-for-multi-tenant-agent-memory-budgets-selection-and-tool-calls-with-mcp>
  (`source` and `SC` tracking parameters removed).
- Oracle Developers blog post by Jeremy Daly, published 2026-10-14, captured 2026-12-05. The earlier
  series articles it builds on (From Prompt to Persistence Parts 1 and 2, Persistent Memory and
  Derived Context, Hybrid Retrieval) are not in the vault.

## Related pages

- [[Multi-Tenant Agent Architecture]]
- [[Context Engineering]]
- [[Agent Memory]]
- [[Model Context Protocol]]
- [[Agent Observability]]
- [[Image-Aware AI Agent Memory - Oracle 26.8]]
- [[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 1)]]
- [[Nithin Reddy Cheruku and Dhawal Patel - Multi-Tenant Agentic AI with Gemini Enterprise]]
- [[Michael Domanic - Your Data Is a Mess, Build Agents Anyway]]
