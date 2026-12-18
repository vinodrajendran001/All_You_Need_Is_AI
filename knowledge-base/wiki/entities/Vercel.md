---
type: entity
entity_kind: organization
created: 2026-10-27
updated: 2026-12-18
tags: [entity, organization, ai-agents, agent-harness, durable-execution, infrastructure]
source_ids:
  - src-2026-10-19-vercel-durable-harness
  - src-2026-12-14-lukas-marquardt-postmortems-eval-set
status: active
---

# Vercel

## What it is

Vercel is a cloud platform; in the vault's first captured source, agent turns run on its shared serverless
function hosts. That source concerns Vercel's agent-hosting stack: the open-source `durable-harness`
adapters, the Workflow SDK they build on, Vercel Sandbox, and the Agent Runs trace view.

## Why it matters here

[[Pranay Prakash and Eric Dodds - Making Every Harness Durable]] is the vault's first account of
making **existing, unmodified** coding-agent harnesses (Pi, OpenCode, Codex, and Claude Code) crash-safe
from the outside. It contributes three reusable ideas:

- an intent-before, outcome-after log around every model and tool call, which
  [[Harness State Authority]] can treat as an externally applied journal;
- a per-tool replay declaration (`'safe'` versus `'never'`) for interrupted calls, which addresses the
  retry-versus-idempotency tension in [[LLM Application Resilience]];
- a split between the developer's function, which holds credentials and runs custom tools, and a
  per-session virtual workspace or sandbox, which is relevant to [[Multi-Tenant Agent Architecture]].

The Workflow SDK's *World* interface puts storage, a queue, and a stream behind one abstraction, so the
same agent can run on Vercel, local files, Postgres, MongoDB, Redis, or Turso. [[Inngest]] is another
durable-execution platform for agent loops in the vault.

## Private Next.js evals (secondhand)

[[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]] relays a Next.js blog post (Aurora Scharff and Jiwon Choi, 10 December 2026) on how Vercel evaluates coding agents against its framework.

- **The public suite saturated.** On Vercel's public `AGENTS.md` evals, models "once passed 53 percent of the time without documentation, yet frontier models now hit 100 percent even without it".
- **A private suite replaced it.** The new suite has full-application tasks drawn from production incidents on customer sites and on v0 and vercel.com, plus agent friction reports and new feature coverage. Tasks are packaged with Harbor, graded with Playwright tests on running apps, kept private to avoid contamination, and run "on a more controlled schedule" because they are expensive.
- **Scores fell sharply.** "Smaller models that scored near 100 percent on the earlier public suite dropped to between 0 and 4 percent on pass@1, while frontier models landed between 8 and 42 percent." The two suites are different tasks, so the drop shows the private tasks are harder, not by how much any one model was overrated.

In Marquardt's words, Vercel built the suite "primarily to improve Next.js rather than to rank models"; its team says "Even with automated checks, we keep a human in the loop when building evals." Guillermo Rauch describes the shift as one from "DX engineering" to "eval engineering". All figures are secondhand; neither the Next.js post nor Rauch's post was captured. See [[Product Evals]].

## Boundaries

The capture is a vendor announcement with no measured recovery time, logging overhead, or
failure-injection result. Claude Code and Codex are described as expecting a real shell and filesystem
and as not safe for multi-tenant use, so they always run in a sandbox; that is a deployment constraint,
not evidence of tenant isolation. The `durable-harness` repository was not inspected.

## Related pages

- [[Pranay Prakash and Eric Dodds - Making Every Harness Durable]]
- [[Harness State Authority]]
- [[LLM Application Resilience]]
- [[Multi-Tenant Agent Architecture]]
- [[Coding Agent Harness]]
- [[AI Agents in Production]]
- [[Inngest]]
- [[E2B]]
- [[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]]
- [[Product Evals]]
- [[Benchmark Optimization]]
- [[Agentic Testing]]
