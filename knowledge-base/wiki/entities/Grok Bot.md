---
type: entity
created: 2026-08-25
updated: 2026-12-11
entity_kind: product
tags:
  - entity
  - product
  - ai-agents
  - multi-agent
  - automation
source_ids:
  - src-2026-08-22-grok-bot-systems-engineering-working-note
  - src-2026-12-03-greg-isenberg-dangerously-good-agents
status: active
---

# Grok Bot

## What it is

A multi-agent product in which durable "Bots" own recurring jobs, save methods as reusable Skills, run on schedules and event triggers, work from dedicated cloud computers, and coordinate through a Manager Bot that routes to specialists. It was in beta at the time of the vault's source.

## Why it matters here

Grok Bot is the product shape behind [[Grok Bot Systems Engineering Working Note]], which is the vault's anchor for [[Agent Workflow Maturity]]. Its interest is that it packages as *product features* the things other sources describe as engineering practice: a manager that routes rather than executes, specialists with scoped tool access, skills as versioned procedures, routines with triggers and approval policies, and a QA bot that attaches evidence.

That makes it a useful test of whether the operational discipline in this vault is portable or product-specific. Several patterns in the working note — the Chief of Staff delegating to utility bots with one human-facing thread, a backend bot posting an API contract so a frontend bot can start before implementation completes, a QA bot that tests both sides and attaches proof — are drawn from public workshop demonstrations of this product, then generalised into templates.

## Notes

- **Attribution caution.** The vault's source is an unattributed independent synthesis of the public Grok Bot workshop and public Cursor documentation. It explicitly disclaims official SpaceXAI, xAI, SpaceX, or Cursor status, and notes that product behaviour may change while Grok Bot remains in beta.
- Claims about internal engineering practice are limited to what workshop speakers publicly described; the templates, pseudocode, and decision rules are the note author's adaptation.
- The vault holds no first-party Grok Bot documentation, so nothing here should be treated as a product specification.
- **A user's account.** [[Greg Isenberg - How to Get Dangerously Good with AI Agents]] calls Grok Bot
  his "personal fav" among cloud agents and maps a file-based setup onto it: `AGENTS.md` rules go in the
  bot's description, "each bot keeps its own memory while skills are shared across all of your bots"
  (so shared facts must be given to each bot or kept in a shared file), schedules are called routines,
  and a parallel setup becomes a group chat "with one bot that routes the work and one whose only job
  is to check it". He also says it "can also watch you do a task in the browser once and draft the
  skill from what it saw". This is a secondhand user description, not first-party documentation, and
  the per-bot memory and browser-learning features are not confirmed by any other vault source.

## Related pages

- [[Grok Bot Systems Engineering Working Note]]
- [[Agent Workflow Maturity]]
- [[AI Agents in Production]]
- [[Agent Skill]]
- [[Agent Security and Governance]]
- [[Agentic Loop]]
- [[AI Knowledge Base Overview]]
- [[Greg Isenberg - How to Get Dangerously Good with AI Agents]]
- [[Lauren Tan]]
