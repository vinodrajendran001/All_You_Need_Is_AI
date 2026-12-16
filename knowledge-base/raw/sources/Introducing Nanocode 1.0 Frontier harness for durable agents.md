---
title: "Introducing Nanocode 1.0: Frontier harness for durable agents"
source: "https://www.paradigm.xyz/writing/nanocode?utm_source=tldrnewsletter"
author:
  - "[[Georgios Konstantopoulos]]"
published: 2026-12-15
created: 2026-12-16
description: "Nanocode 1.0 is an open-source durable agent harness for running frontier coding agents in the cloud: harness-model co-design, GateLog durability, Code Mode, lazy sandboxes, remote Hands, and Machine Payments."
tags:
  - "clippings"
---
Today we are open-sourcing **Nanocode 1.0**, a durable agent harness for running frontier coding agents in the cloud. Across frontier models on Terminal Bench 4.1, Nanocode is competitive with each lab's own frontier harness while outperforming existing harnesses by orders of magnitude on durability, resource usage, and cost. It is built in [Rust](https://github.com/nanocodexyz/nanocode), compiles to [TypeScript/WASM](https://github.com/nanocodexyz/nanocode-ts), and runs in production across Pyramid (Tempo's internal agent platform) and [Centaur](https://github.com/paradigmxyz/centaur) (Paradigm's open-source agentic infrastructure).

Nanocode 1.0 is built around six ideas:

1. **Harness-model co-design:** Ride each lab's native harness-model co-design (Codex, Claude, Antigravity) or keep the loop minimal like Pi.
2. **Cloud agents are a database problem:** Store session state in one append-only log in SQLite, Postgres, or Durable Objects so any stateless worker can resume a session in milliseconds.
3. **Code Mode:** Compose tools, parallel fan-out, and subagent swarms inside a single embedded JavaScript cell so only the reduced answer enters context.
4. **Lazy sandboxes:** Compile the shell, git, JS, and Python sandbox stack to WebAssembly to run turns in-process against a virtual filesystem, and boot a container only when a turn actually needs one.
5. **The Hands protocol:** Keep the brain and secrets in the cloud, and let any laptop, build box, or GPU machine dial outbound as a Hand with zero open ports and no Tailscale or VPN required.
6. **Built for Machine Payments:** Native HTTP 402 support via [MPP](https://mpp.dev/) so agents pay for models, APIs, and compute on [Tempo](https://tempo.xyz/) under strict policy caps.

## Harness-model co-design

Frontier labs spend huge amounts of money tuning their models to their deployed harnesses: system prompts, tool schemas, thinking styles, and error formats. Wrapping every model in one generic prompt leaves real capability on the table.

Nanocode ships native backends for Codex, Claude, Antigravity (Google's agent harness), and Pi, all sharing one durable runtime and tool layer. You can run each model the way its lab trained it, or swap in a minimal loop like Pi, and switch harnesses mid-thread as models evolve.

Below are our [Terminal Bench 4.1](https://github.com/nanocodexyz/nanocode-eval-results) results (`thinking: max`), generated and reproducible with [`nanoeval`](https://github.com/nanocodexyz/nanoeval). Nanocode matches or edges out each lab's official harness at comparable or lower cost per pass, while staying fully durable end to end.

![Nanocode 1.0 – fig2-tb41-combined](https://images.ctfassets.net/vb2n37v5ldjn/79hg8kfQSQNablfJJ7i0Z/820e6f55fd581c317cd686eed801d859/nanocode-fig2-tb41-combined.svg?fm=avif&q=70&w=4000)

Nanocode 1.0 – fig2-tb41-combined

## Cloud agents are a database problem

Most agent harnesses store sessions as growing JSONL files or per-step SQLite rows on a single machine. As sessions get longer, storage and write volume grow quickly, and resuming a session requires replaying its full history.

Our durability backend **GateLog** models an agent session as a single append-only log backed by SQLite, Postgres, or Cloudflare Durable Objects. Each turn writes one compressed row, moves large tool outputs to side blobs, and writes periodic snapshots, keeping storage, per-turn writes, and resume latency flat even at 6,400 turns ([benchmarks](https://github.com/nanocodexyz/nanocode-durability-bench)).

![Disk size, durable log writes per turn, and cold and warm resume latency from 100 to 6,400 turns comparing Nanocode SQLite and Postgres against Codex, Claude Code, and Pi-Durable 1.7](https://images.ctfassets.net/vb2n37v5ldjn/3cm4wNyC4pBQGeNR2bKmZf/ce4872af895beddc15a52e7c0190961e/nanocode-fig1-durability.svg?fm=avif&q=70&w=4000)

Disk size, durable log writes per turn, and cold and warm resume latency from 100 to 6,400 turns comparing Nanocode SQLite and Postgres against Codex, Claude Code, and Pi-Durable 1.7

Keeping writers and readers off each other's path does the rest. Any stateless worker can pick up a turn, commit one row to GateLog, and exit. Live UIs, streaming views, and search tail the log asynchronously, so a thousand people watching an agent run never slow the agent down.

![GateLog turn lifecycle: stateless Worker A streams from the LLM while the DB stays idle, appends one row plus side blobs to GateLog DB, Live Readers tail asynchronously, and Worker B cold-resumes from the latest snapshot plus short tail](https://images.ctfassets.net/vb2n37v5ldjn/2qvty82NUjR32gQ4ypFRPs/a546f59df749ae0c93622a03f11502a5/nanocode-fig-db-dataflow.svg?fm=avif&q=70&w=4000)

GateLog turn lifecycle: stateless Worker A streams from the LLM while the DB stays idle, appends one row plus side blobs to GateLog DB, Live Readers tail asynchronously, and Worker B cold-resumes from the latest snapshot plus short tail

The same design carries straight over to [Cloudflare Durable Objects](https://github.com/nanocodexyz/durable-cloudflare). Instead of running the entire harness inside a Durable Object and paying wall-clock duration while waiting on an LLM, we treat the Durable Object as a sharded database per agent. Stateless Workers run the harness (billing CPU time rather than idle LLM wait), waking the Durable Object only long enough to append one row before it hibernates.

![Cloudflare Durable Objects comparison: Nanocode 1.0 versus Pi-Durable 1.8 across rows written per turn (1.01 vs 148), DO SQLite database size (2.6 MB vs 37.3 MB at 6,400 turns), and billable DO time per turn](https://images.ctfassets.net/vb2n37v5ldjn/tJUlt4kdEDYa3B5j2bIpq/8f339d2304400e76b2fa5e3561cfafd2/nanocode-fig1b-do-durability.svg?fm=avif&q=70&w=4000)

Cloudflare Durable Objects comparison: Nanocode 1.0 versus Pi-Durable 1.8 across rows written per turn (1.01 vs 148), DO SQLite database size (2.6 MB vs 37.3 MB at 6,400 turns), and billable DO time per turn

The gap widens further against [other durable agent harnesses](https://github.com/nanocodexyz/nanocode-durability-bench/tree/main/results/2026-12-10-durable-frameworks-w) (log scale):

![Durable agent harnesses comparison (100 to 1,000 turns): Nanocode 1.0 DO versus Pi 1.8 DO, Tardigrade 0.61, and durable-fx 0.0.18 across mean turn time, on-disk state, and cold resume latency](https://images.ctfassets.net/vb2n37v5ldjn/7sj3riyUO26IfVp00E1Zi3/f181bdd0453da56c0bf490638fcac7cf/nanocode-fig1d-durable-frameworks.svg?fm=avif&q=70&w=4000)

Durable agent harnesses comparison (100 to 1,000 turns): Nanocode 1.0 DO versus Pi 1.8 DO, Tardigrade 0.61, and durable-fx 0.0.18 across mean turn time, on-disk state, and cold resume latency

To achieve these numbers, we made two conscious tradeoffs:

1. **No in-place tree forking:** Each session is a single linear append-only log rather than a branching tree of per-message rows. That is what lets GateLog write one row per turn instead of ~148 normalized rows per turn (forking starts a new session from a snapshot instead of branching in place).
2. **No mid-stream or read-only commits:** If a worker crashes mid-stream or while running read-only tool calls, GateLog drops the partial stream and replays those reads on resume instead of flushing every token or read to disk. External side effects (like posting a comment or sending a payment) are still fenced so they never run twice.

## Code Mode: compose tools in code, not context

Suppose an agent needs to [scan 20 service logs](https://nanocode.xyz/experiments/code-mode-is-necessary) for the highest error count, or check CI across a dozen open PRs. Parallel tool calls save round trips, but still dump every raw tool response straight into context. Either the harness truncates data, or the model pays to carry hundreds of thousands of noisy tokens into every later turn.

Like [Cloudflare](https://blog.cloudflare.com/code-mode/), [OpenAI](https://github.com/openai/codex/blob/cc9222fb046b/codex-rs/features/src/lib.rs#L161), [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp), and [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/codemode.md), Nanocode supports **Code Mode** out of the box. Every tool is exposed as an async JavaScript function inside a minimal embedded JS runtime. The model writes one short script that fans out with `Promise.all`, filters and aggregates locally, and emits only the answer via `text()`.

![Code Mode versus direct tool calling on 20 service logs: direct calls dump ~321k raw tokens into context while one embedded JavaScript cell reduces locally and emits ~172 tokens](https://images.ctfassets.net/vb2n37v5ldjn/zUmyMw9iRVZPXcPjfzUPN/c3fe3c9bd80025ff01844e76b5feb243/nanocode-fig3-code-mode.svg?fm=avif&q=70&w=4000)

Code Mode versus direct tool calling on 20 service logs: direct calls dump ~321k raw tokens into context while one embedded JavaScript cell reduces locally and emits ~172 tokens

That same JS cell scales from one log query to an entire multi-agent swarm. A parent agent can spawn clean-room subagents with typed `output_contract` schemas, await them with `wait_agent`, and reduce their structured results in one cell while keeping every subagent's own state durable in GateLog.

![Two Code Mode production scripts: multi-repo PR and CI triage in parallel, and a parallel subagent swarm with typed output contracts awaited via wait\_agent](https://images.ctfassets.net/vb2n37v5ldjn/1oQtYjtGcqn9oL85aj8FQB/43165607417d68cd097c37881d419fc1/nanocode-fig3b-codemode-patterns.png?fm=avif&q=70&w=4000)

Two Code Mode production scripts: multi-repo PR and CI triage in parallel, and a parallel subagent swarm with typed output contracts awaited via wait\_agent

## Lazy sandboxes: zero containers by default

Most agent turns do not need a Linux container: searching repos, editing files, querying databases, calling APIs, or analyzing spreadsheets should not pay a multi-second container cold start or leave an idle VM burning money while the model thinks.

Nanocode runs these turns in-process against a database-backed virtual filesystem with read-only GitHub mounts and copy-on-write edits. The sandbox stack (a POSIX shell with `rg`, `jq`, `awk`, `sed`, and `git`, the Code Mode JS runtime, and Python) compiles to WebAssembly for Cloudflare Workers and Durable Objects, and runs natively on Rust hosts. Only when a turn needs a native toolchain (`cargo test`, Docker, a browser, or a GPU) does Nanocode wake a remote Hand, sync the modified files, run the command, and let the Hand go back to idle.

![Lazy Sandboxes execution model: fast path runs shell, git, JS Code Mode, and Python compiled to WebAssembly (or native in-process on Rust hosts, and Cloudflare Workers / Durable Objects) over a SQL-backed Virtual FS with zero containers booted; escalation path wakes a remote Hand and syncs edited files only for native toolchains, Docker, or GPU](https://images.ctfassets.net/vb2n37v5ldjn/7C3mdVaD7r9LhUEJFfFRCG/bf2f53aca5bb176598138cf11f403129/nanocode-fig-virtual-workspace-escalation.svg?fm=avif&q=70&w=4000)

Lazy Sandboxes execution model: fast path runs shell, git, JS Code Mode, and Python compiled to WebAssembly (or native in-process on Rust hosts, and Cloudflare Workers / Durable Objects) over a SQL-backed Virtual FS with zero containers booted; escalation path wakes a remote Hand and syncs edited files only for native toolchains, Docker, or GPU

## The Hands protocol: cloud brain, any device as a hand

Running the agent loop on a laptop means it dies when you close the lid; running it only in a cloud container cuts it off from your local repos, browser sessions, and hardware.

Nanocode splits the **brain** (model loop, GateLog, API keys) from the **Hands** (execution nodes). Any machine behind any NAT or firewall (a laptop, an ephemeral cloud container, or a build/GPU box) can join as a Hand by dialing outbound to the brain over WebSocket with zero open ports and no Tailscale or VPN required; if you already run a Tailscale mesh, the brain can optionally lazy-dial Hands over it too. API keys stay on the brain, and Hands never talk to model providers directly.

![The Hands protocol: Cloud Brain holds the model loop, GateLog, and API keys while laptops and remote build/GPU Hands behind NAT or firewalls dial outbound over WSS with zero open ports and no Tailscale or VPN required](https://images.ctfassets.net/vb2n37v5ldjn/aHJMqHWNmlCcpbUqf4jSE/21f8902e73c479de61b9bc845ea8bfc1/nanocode-fig4-hands-protocol.svg?fm=avif&q=70&w=4000)

The Hands protocol: Cloud Brain holds the model loop, GateLog, and API keys while laptops and remote build/GPU Hands behind NAT or firewalls dial outbound over WSS with zero open ports and no Tailscale or VPN required

Because Code Mode and Hands compose, a single JavaScript cell can target multiple devices at once by passing `hand: "<name>"` to any tool call. I have not SSH'd into a dev box in a long time because one cell can inspect my laptop, run `cargo test` on a build server, spawn a reviewer subagent on the brain, and return one structured summary.

![Cross-Device Code Mode: one JavaScript cell fans out to hand laptop over WSS, hand build-box over Tailscale mTLS, and a local brain subagent awaited via wait\_agent](https://images.ctfassets.net/vb2n37v5ldjn/63hlIdafD63sOjUQt4HjcH/481d76b4c32d6473ce164d4c9a52742d/nanocode-fig-codemode-hands-placement.svg?fm=avif&q=70&w=4000)

Cross-Device Code Mode: one JavaScript cell fans out to hand laptop over WSS, hand build-box over Tailscale mTLS, and a local brain subagent awaited via wait\_agent

## Built for Machine Payments

Agents that run autonomously in the cloud need to pay for what they use without an operator copying API keys or credit cards into every sandbox.

Nanocode speaks HTTP `402` natively via the [Machine Payments Protocol (MPP)](https://mpp.dev/) on [Tempo](https://tempo.xyz/). Every model call, spawned tool, subagent, or Code Mode cell runs behind Nanocode’s MPP proxy with zero wallet keys or payment code: streaming inference opens a pay-as-you-go `session` signing off-chain vouchers as tokens arrive, while an agent can literally `curl` a paid `402` tool for a one-time `charge` and it just works. The proxy handles the entire signing dance back and forth, checking spend caps, retrying with `Payment-Authorization`, logging each `payment-receipt` in GateLog, and returning plain `200` responses straight back to the caller.

![Built for Machine Payments: Nanocode MPP Proxy handles both streaming inference sessions (opening a session and signing vouchers as tokens stream) and one-time tool charges (like curl hitting a 402 endpoint with zero keys)](https://images.ctfassets.net/vb2n37v5ldjn/3c5uqxcXTjqhhAQ4poNEwm/f42a16fa44c2502d195a730458ef2014/nanocode-fig5-mpp-payments.png?fm=avif&q=70&w=4000)

Built for Machine Payments: Nanocode MPP Proxy handles both streaming inference sessions (opening a session and signing vouchers as tokens stream) and one-time tool charges (like curl hitting a 402 endpoint with zero keys)

## What's next

Everything in Nanocode 1.0 is open-source today, and we are building the next layer on top of it:

- **Cloud deployment:** [`durable-cloudflare`](https://github.com/nanocodexyz/durable-cloudflare), [`durable-vercel`](https://github.com/nanocodexyz/durable-vercel), and [`nanocloud`](https://github.com/nanocodexyz/nanocloud) are live today; we are hardening multi-tenant deployment and Hands orchestration across them.
- **Self-improving harnesses:** [`nanoevolve`](https://github.com/nanocodexyz/nanoevolve) runs autonomous evolutionary optimization over harnesses, prompts, and tools, using Nanocode's durable runtime to evaluate thousands of variants in parallel.
- **Rebuilding the stack for agent swarms:** Traditional developer tools become the bottleneck once hundreds of agents work in parallel. Scaling agent swarms means turning compilers, version control, and compute orchestration into database problems. We are working on:
	- [`nanorust`](https://github.com/nanocodexyz/nanorust): hosted Rust compiler with no LLVM and a shared content-addressed build cache.
	- [`nanoversion`](https://github.com/nanocodexyz/nanoversion): server-native version control over object storage, like Anthropic's Scion and OpenAI's Pando.
	- **A Kubernetes replacement for agent fleets:** deterministic scheduling over a signed S3 log and WireGuard mesh, built for 1M+ instant pods.

Give Nanocode a try!

```
# CLI (SQLite durable sessions; set NANOCODE_NC=0 to skip the nc alias)
curl -fsSL https://nanocode.xyz/install.sh | sh

# Rust
cargo add --git https://github.com/nanocodexyz/nanocode nanocode

# TypeScript / WASM
npm install https://github.com/nanocodexyz/nanocode-ts/releases/download/build-d414c7d/nanocode-ts-d414c7d.tgz
```

Read the [docs](https://nanocode.xyz/docs/introduction/getting-started), check the [evals](https://github.com/nanocodexyz/nanocode-eval-results) and [durability benchmarks](https://github.com/nanocodexyz/nanocode-durability-bench), or dive into the code on GitHub ([Rust](https://github.com/nanocodexyz/nanocode), [TypeScript](https://github.com/nanocodexyz/nanocode-ts)). If you run into anything or build something cool with it, [open an issue on GitHub](https://github.com/nanocodexyz/nanocode/issues) or [ping us on X](https://x.com/gakonst)!