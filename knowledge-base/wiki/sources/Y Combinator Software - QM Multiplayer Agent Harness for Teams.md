---
type: source-summary
created: 2026-12-04
updated: 2026-12-11
source_id: src-2026-12-03-yc-software-qm-readme
source_title: "yc-software/qm: Multiplayer agent harness for teams"
source_author: "Y Combinator Software (yc-software GitHub organization)"
source_url: "https://github.com/yc-software/qm"
tags:
  - source/summary
  - ai-agents
  - agent-harness
  - multi-tenancy
  - agent-security
source_ids:
  - src-2026-12-03-yc-software-qm-readme
status: active
---

# yc-software/qm: Multiplayer Agent Harness for Teams

## Summary

This is the README of QM, an open-source "multiplayer agent harness for teams" published under
[[Y Combinator]]'s `yc-software` GitHub organization, used "in Slack and on the web" and deployed in
the customer's own cloud "with your own models and keys". Its premise is that most agents are
personal assistants that get complicated when stretched to a team. QM gives each person and each
room (a channel, group message, or project) its own **scope**, with "scoped memory, files, keychain
view, permissions, crons, web apps, and durable sandbox". Agents are always on and keep working on
schedules and webhooks. The README describes the architecture, an org-level security posture with
narrowing per scope, a separate sharing posture, and how to deploy, fork, and contribute.

A README is a first-party product description: it says what the system is designed to do, not how
well it does it. Nothing here is measured. The vault's earlier
[[AI Builder Club - YC QM Agent Harness - A Source-Code Read]] read QM's source at version 0.1.0; this
capture is a later snapshot of the project's own account, so the two can be compared.

## Key claims

### Teams, not individuals, are the design unit

People can customize the agent "to be *theirs*" and still use it in shared channels and projects.
The same identity and configuration carry across Slack and the web app. Admins set org-level
configuration, security and sharing postures, and which models are available. Skills are
"scope-owned and shareable by grant", promoted to the whole org only through an admin gate, and can
be imported as skill packs from git repositories. Background work covers crons, watches, and inbound
webhooks.

The README positions QM against hosted always-on agents: "ChatGPT Dots and Grok Bot run in the
vendor's cloud on the vendor's models. QM runs in yours." The agent loop is Pi, and because "Pi runs
models from many providers", a deployment "isn't tied to any single vendor".

### Architecture: a generic core, a durable sandbox per scope

Postgres holds sessions, memory, and a queue. A headless core runs the API, identity, policy, and
scheduler, and the Pi agent loop. Each scope has a sandbox holding files, tools, and logged-in
services. The agent has "a small, fixed tool surface"; one tool, `execute`, runs commands in the
scope's sandbox, which is "its durable computer, where installed tools stay installed". The core is
TypeScript on Node with Fastify; Slack runs as an in-process plugin on Bolt, and the web UI uses Vite
and Lit and can be republished without restarting core.

The core is described as generic: everything team-specific (org config, custom tools and skills,
sandbox image, infrastructure) lives in a **deployment directory** that the `qm` CLI validates and
deploys. Session store, sandbox, and memory each sit "behind an interface", and memory can be routed
by scope to external providers "while retaining the built-in notebook".

### Security: the agent acts as the person, and postures only tighten

QM follows local coding agents: "the agent acts as the person it's working for, with their
credentials and permissions, and everything it does is audited." An organization picks one posture,
which "narrower scopes can only tighten":

- **Strict**: every tool call pauses for human approval, "except the two no-effect turn enders".
- **Auto** (default): "blocks private-network access".
- **Dangerous**: no tool approval gates, and content screening "only observes".

Content screening (`securityScreen.mode`) is `off` by default, or `observe` (records verdicts in the
audit log) or `enforce` (quarantines flagged external content pending release approval), using a
built-in model classifier or an external proxy. Command policy "ships with no rules"; admins can add
approval rules and hard denials, such as for recursive deletes or destructive SQL, and these "apply in
every posture, Dangerous included".

### Sharing posture is a separate switch

- **Isolated**: saving this posture for an organization, person, or room "prevents recall from that
  room in the person's DM"; the deployment default alone does not.
- **Open**: on an authenticated internal turn carrying a person's authority, that person's opted-in
  personal files, artifacts, and skills may be read in an opted-in shared room. "Shared rooms cannot
  read personal memory."

In a DM, QM can recall notes and messages from rooms the person belongs to but "never searches another
person's DM". Once its roster records that someone left a room, new searches stop finding that room's
content, though "earlier replies stay in the conversation".

### Deployment and contribution

Setup starts by telling a coding agent "Let's deploy https://github.com/yc-software/qm"; `qm init`
targets AWS, Render, or Fly and writes a deployment skill that walks an agent through infrastructure,
sign-in, connectors, optional Slack, deployment, and live verification. Self-run routes are listed
(DigitalOcean, [[E2B]], Render, Superserve), plus a fully hosted Agent 37. Initialization "does not
generate or enable deployment CI". Contributions are taken "as *human-written* text, not code": a
proposal in `adrs/` that the maintainers implement if aligned. Linked docs, not captured, cover
swarms ("durable agent pools, scoped messages, and blank Modal workers") and a model gateway.

## Why it matters

QM is a concrete open-source answer to the scope question in [[Multi-Tenant Agent Architecture]]: it
draws the boundary per person and per room inside one organization, the boundary PostHog found users
reaching for in [[Jina Yoon - We're Building Multiplayer AI]], and states rules for when one scope may
read another. Its posture design (one org setting that scopes can only tighten, with admin command
rules that hold in every posture) is a specific instance of the layered controls in
[[Agent Security and Governance]]. And it shows a harness whose product is the organizational layer
around a borrowed agent loop, which the [[Coding Agent Harness]] page has so far seen only through the
AI Builder Club source read.

## Tensions / open questions

- **One loop or many?** The AI Builder Club read of v0.1.0 says QM put Claude Code, Codex, OpenCode,
  and Pi "behind a shared `Harness` interface". This README names only Pi as the agent loop and
  mentions Claude Code, Codex, and OpenCode only as models for its security approach. The README does
  not say whether the other runtimes were removed, so the difference is recorded, not resolved.
- **Defaults are permissive in two places.** Content screening is off by default, and command policy
  ships empty. The README's default Auto posture is described only as blocking private-network access;
  it does not say which tool calls, if any, need approval under Auto.
- **"Acts as the person" concentrates authority.** The agent carries the user's credentials and
  permissions, and "everything it does is audited" is a logging claim, not a containment claim. The
  earlier source read recorded QM's own documentation that administrators can read authorized content
  and that it is not a hardened public multi-tenant boundary; `SECURITY.md` was linked here but not
  captured.
- **Leaving a room is forward-only.** New searches stop, but "earlier replies stay in the
  conversation", so content already recalled into a DM persists.
- **Isolated is opt-in per scope.** Only a saved posture blocks cross-room recall into DMs; "the
  deployment default alone does not", which is easy to misread.
- No usage, reliability, or security test results are given.

## Affected pages

- [[Multi-Tenant Agent Architecture]]
- [[Agent Security and Governance]]
- [[Coding Agent Harness]]
- [[Y Combinator]]
- [[Multi-Agent Coordination]]

## Raw capture

- [[knowledge-base/raw/sources/yc-softwareqm Multiplayer agent harness for teams]]

## Citations

- Canonical URL: <https://github.com/yc-software/qm> (the capture's source URL, unchanged).
- The capture has no author or published date. The author is given as the repository owner, the
  `yc-software` organization, whose documentation site is labs.ycombinator.com/qm per the README.
  The source ID uses the capture's `created` date, December 3, 2026, because a README has no
  publication date; the README content may change after that date.

## Related pages

- [[AI Builder Club - YC QM Agent Harness - A Source-Code Read]]
- [[Y Combinator]]
- [[Multi-Tenant Agent Architecture]]
- [[Agent Security and Governance]]
- [[Coding Agent Harness]]
- [[Jina Yoon - We're Building Multiplayer AI]]
- [[William Hu - Building Always-On Agents]]
- [[Agent Memory]]
- [[Agent Skill]]
- [[E2B]]
- [[Grok Bot]]
- [[AI Agents in Production]]
