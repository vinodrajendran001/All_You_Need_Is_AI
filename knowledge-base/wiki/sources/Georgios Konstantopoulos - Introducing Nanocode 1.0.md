---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-15-georgios-konstantopoulos-nanocode
source_title: "Introducing Nanocode 1.0: Frontier harness for durable agents"
source_author: "Georgios Konstantopoulos"
source_url: "https://www.paradigm.xyz/writing/nanocode"
tags:
  - source/summary
  - harness-engineering
  - durability
  - code-mode
  - agent-payments
source_ids:
  - src-2026-12-15-georgios-konstantopoulos-nanocode
status: active
---

# Introducing Nanocode 1.0

## Summary

Georgios Konstantopoulos announces Nanocode 1.0 on Paradigm's site. It is an open-source "durable
agent harness for running frontier coding agents in the cloud". It is written in Rust, compiles to
TypeScript/WASM, and is said to run in production in Pyramid ("Tempo's internal agent platform") and
Centaur (Paradigm's open-source agentic infrastructure). The post is built around six ideas:

1. harness-model co-design;
2. "cloud agents are a database problem";
3. Code Mode;
4. lazy sandboxes;
5. the Hands protocol;
6. native machine payments.

The headline claims are that Nanocode is "competitive with each lab's own frontier harness" on
Terminal Bench 4.1, and that it outperforms existing harnesses "by orders of magnitude on durability,
resource usage, and cost". Every benchmark is the vendor's own. The capability chart is an image, and
the text gives no scores.

## Key claims

### Co-design and the capability claim

- Labs tune models to their deployed harnesses (system prompts, tool schemas, thinking styles, error
  formats), so "Wrapping every model in one generic prompt leaves real capability on the table".
- Nanocode ships native backends for Codex, Claude, Antigravity ("Google's agent harness") and Pi.
  They share one durable runtime and tool layer, and you can "switch harnesses mid-thread".
- On Terminal Bench 4.1 (`thinking: max`), reproducible with `nanoeval`, "Nanocode matches or edges
  out each lab's official harness at comparable or lower cost per pass".

### GateLog: one append-only log per session

- A session is "a single append-only log backed by SQLite, Postgres, or Cloudflare Durable Objects".
  Each turn writes one compressed row, large tool outputs go to side blobs, and periodic snapshots
  keep storage, per-turn writes and resume latency "flat even at 6,400 turns". The comparison chart
  is against Codex, Claude Code and Pi-Durable 1.7.
- Writers and readers are decoupled. Any stateless worker can pick up a turn, commit one row and
  exit, while live UIs tail the log asynchronously.
- On Durable Objects the DO is treated as "a sharded database per agent", woken only to append.
  Against Pi-Durable 1.8 the chart caption gives "rows written per turn (1.01 vs 148)" and "DO SQLite
  database size (2.6 MB vs 37.3 MB at 6,400 turns)". A further chart compares Tardigrade 0.61 and
  durable-fx 0.0.18 over 100 to 1,000 turns, with no numbers in the text.
- There are two stated tradeoffs:
  - **No in-place tree forking.** The single linear log is what allows one row per turn "instead of
    ~148 normalized rows per turn". Forking starts a new session from a snapshot.
  - **No mid-stream or read-only commits.** After a crash, partial streams are dropped and read-only
    tool calls are replayed. "External side effects (like posting a comment or sending a payment) are
    still fenced so they never run twice."

### Code Mode, lazy sandboxes and Hands

- **Code Mode.** Every tool is an async JavaScript function in an embedded runtime. On a 20-service-log
  task, direct calls put "~321k raw tokens" into context, while one JS cell "emits ~172 tokens". The
  same cell can spawn subagents with typed `output_contract` schemas and await them with `wait_agent`.
- **Lazy sandboxes.** Most turns run in-process against a database-backed virtual filesystem, using a
  WASM-compiled POSIX shell (`rg`, `jq`, `awk`, `sed`, `git`), the JS runtime and Python. A remote Hand
  is woken only for `cargo test`, Docker, a browser or a GPU.
- **Hands.** The brain (model loop, GateLog, API keys) stays in the cloud. Execution nodes "dial
  outbound" over WebSocket "with zero open ports". "API keys stay on the brain, and Hands never talk
  to model providers directly." One cell can target several devices by passing `hand: "<name>"`.

### Payments and roadmap

- Nanocode speaks HTTP `402` through the Machine Payments Protocol on Tempo. A proxy signs
  pay-as-you-go session vouchers for streaming inference or makes one-time charges for paid tools,
  "checking spend caps" and "logging each `payment-receipt` in GateLog". Agents hold "zero wallet
  keys".
- The roadmap includes:
  - `durable-cloudflare`, `durable-vercel` and `nanocloud` ("live today");
  - `nanoevolve`, an "autonomous evolutionary optimization" over harnesses, prompts and tools;
  - `nanorust` and `nanoversion`;
  - a Kubernetes replacement "built for 1M+ instant pods".

## Why it matters

The post is the vault's clearest case of a harness built so that durability is the design centre
rather than an add-on. GateLog is a single journal that every resume, live view and payment receipt
derives from. That is the single-authority principle on [[Harness State Authority]], adopted with an
explicit price: no in-place forking. It contrasts with the outside-in journaling of
[[Pranay Prakash and Eric Dodds - Making Every Harness Durable]].

The Code Mode token figure adds one more vendor-reported data point to [[Programmatic Tool Calling]],
which extends to swarms. The payment proxy is the first harness-level integration of MPP the vault
records. [[Agent Payment Protocols]] has so far relied on one secondary explainer. On
[[Coding Agent Harness]], the "ride each lab's native harness" position cuts against the
minimal-harness results recorded there.

## Tensions / open questions

- **Vendor benchmarks only.** The capability, durability, Code Mode and cost figures are all
  first-party, mostly given as chart captions. The text gives no Terminal Bench 4.1 scores, task
  counts or variance. "Orders of magnitude" is not quantified beyond the 1.01-vs-148 row count and the
  2.6 MB-vs-37.3 MB size.
- **The baselines differ by chart.** The main durability chart uses Pi-Durable 1.7, and the Durable
  Objects chart uses Pi-Durable 1.8. The ~148-rows tradeoff describes "normalized" per-message
  designs in general.
- **Co-design versus minimalism.** Riding each lab's native harness sits awkwardly with
  [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] and
  [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]. Both report little
  or negative value from native harnesses on frontier models.
- **The security model is asserted, not tested.** Keys stay on the brain, but a Hand runs any command
  a cell sends it. The post gives no permission model for Hands or for paid `402` tools beyond spend
  caps.
- **Side-effect fencing** is stated, not demonstrated. There are no failure-injection results.
- **Interested party.** The vault's MPP explainer says MPP was co-authored by Stripe and Tempo, and
  Nanocode runs in Tempo's internal platform. The payment integration is therefore promoted by a
  party close to the protocol, with no usage figures.

## Affected pages

- [[Harness State Authority]]
- [[Programmatic Tool Calling]]
- [[Agent Payment Protocols]]
- [[Coding Agent Harness]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Nanocode 1.0 Frontier harness for durable agents]]

## Citations

- Canonical URL: <https://www.paradigm.xyz/writing/nanocode> (utm parameter removed).
- Post by Georgios Konstantopoulos on Paradigm's writing site, published December 15, 2026; captured
  December 16, 2026. The capture includes a `curl | sh` install command, which was not run.

## Related pages

- [[Harness State Authority]]
- [[Programmatic Tool Calling]]
- [[Agent Payment Protocols]]
- [[Coding Agent Harness]]
- [[Harness Optimization]]
- [[Cloudflare]]
- [[Vercel]]
- [[Pranay Prakash and Eric Dodds - Making Every Harness Durable]]
- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[ByteByteGo - AI Agents Can Think, Now They Can Pay]]
- [[Alexander Osmonov - What Every Agent Harness Is Missing]]
