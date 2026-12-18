---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-splunk-token-meter
source_title: "splunk/token-meter: Open-source, local-first AI coding agent usage and cost dashboard for Claude Code, Codex, Cursor, OpenCode, Grok, Kiro, and Pi."
source_author: "Splunk"
source_url: "https://github.com/splunk/token-meter/blob/main/README.md"
tags:
  - source/summary
  - agent-observability
  - token-economics
  - coding-agents
source_ids:
  - src-2026-12-16-splunk-token-meter
status: active
---

# Splunk Token Meter: Local-First Usage and Cost Dashboard for AI Coding Agents

## Summary

Token Meter is an open-source dashboard from Splunk. Its README presents it as "local-first usage and cost insights" for coding agents. It reads the session files that agents already store on the machine and shows token usage, estimated cost, context pressure, time and tool activity for nine runtimes:

- Claude
- Codex
- Cursor
- OpenCode
- Kiro
- Pi
- Antigravity
- Grok
- Freehand

The README opens with four findings it says "your bill won't tell you": cache writes, unused tool definitions, subagent scoping and reasoning-effort share. It then qualifies them: "These numbers come from one engineer's laptop, estimated at public list prices. Yours will differ." The rest describes the product's pages, an MCP interface and a privacy model.

This is a vendor README. The figures are single-user anecdotes, and the product claims are self-descriptions.

## Key claims

### "Things your bill won't tell you" (one engineer, list-price estimates)

- "**6% of tokens were 55% of the dollars.** On Claude Opus 5.5, cache writes cost 25 times as much as cache reads."
- "**83,907 tokens of tool definitions** were loaded into prompts and never called."
- "**Subagent runs fell from $6.04 to $0.96 each** in a month, by giving them short, narrowly scoped tasks."
- "**Cutting xhigh reasoning from 70% to 22% of spend** helped lift output per dollar 73% in three months."

The README does not say what the 6% of tokens were, though the next sentence implies cache writes. It also does not say whether the 73% gain has causes other than the xhigh cut ("helped lift").

### Design principles

- "**Local only.** Python standard library; no telemetry; no provider API keys required. The dashboard and API run on loopback."
- "**Honest numbers.** Estimates are labelled; missing evidence stays unavailable, never zero."
- "Only sessions stored locally are visible, and agent databases are opened read-only." The dashboard runs at `127.0.0.1:8722` and shows data only to the account running it.
- Platform support: macOS and Linux are supported; Windows is "Beta".

### What it measures

- **Sessions.** Live cost, output per dollar, context in use, speed, tools, subagent activity, and per-session budgets.
- **Compare.** Up to four sessions side by side, for example the same prompt on Haiku, Sonnet and Opus. "It measures effort, not answer quality."
- **By branch.** Spend grouped by Git branch, taken from each app's session files. Claude Code and Codex record the branch; other apps show "No branch recorded".
- **Spend.** A monthly budget with a projection. Negotiated discounts can be entered, so costs show what you pay with the list price alongside.
- **Models.** "The same model name in two apps is tracked as two histories."
- **Subagents.** Cost per run, run time and output per dollar for each child-agent role.
- **Tools.** "Unused tool definitions, skills and MCP servers that never ran, and which tools return the most output."
- **Efficiency.** Four signals:

| Signal | Meaning | Better |
| --- | --- | --- |
| Output / $ | Output tokens per dollar | Higher |
| Reasoning ratio | Reasoning share of output | Lower or stable |
| Context load | Input tokens per output token | Lower |
| Cache hit ratio | Cache-read share of input | Higher |

  Goals can target spend, tokens, output per dollar, context load, reasoning ratio, frontier share or cost per 1K pushed lines.
- **Work** (macOS only). Opt-in "Work insights" use a local Gemma 4 E4B model in Ollama (a "~5 GB model", needing "about 10 GB of memory") to label each request's area, kind of work and complexity, and to spot pushback. The page then offers three things:
  - right-sizing suggestions: cheaper models or lower effort "that would likely have done the same job"
  - cost per resolved task
  - a model scorecard

  "Labels are estimates."
- **Git.** Spend per 1K pushed lines and push yield, from local git only. "A mechanical signal, not a productivity score." Branch scoring estimates rework spend after a branch's first push.

### Agent access and privacy

- The MCP server offers "ten read-only evidence tools" and "two session-budget setters that require `confirm: true`". It returns "allowlisted structure and numbers, not raw trace content".
- Optional skills add usage-review, budget-pacing, skill-hygiene and debug workflows to Claude Code or Codex.
- Traces, prompts and analytics "never leave your machine". However, "Agents you connect may send" the MCP's derived numbers "to their model provider".
- "Codex uses public API rates, which can differ from subscription billing."

## Why it matters

The README offers a practitioner-level version of [[Agent Observability]] for cost: read the agents' own local transcripts, and show "unavailable" rather than zero when evidence is missing. Each of its four headline numbers bears on an existing page:

- **[[KV Cache]].** A cache write priced at 25 times a read means a prefix that is written and not reused is the expensive case.
- **[[Tool Roster Economics]].** The 83,907 unused tool-definition tokens are a single-laptop measurement of resident roster cost.
- **[[Reasoning Effort Control]].** The xhigh share is treated as a spend lever.
- **[[Agent Delegation]].** Narrowly scoped subagent tasks cut the cost per run.

The Compare page's caveat, "effort, not answer quality", marks where this kind of telemetry stops. It can rank cost but cannot say which run was right.

## Tensions / open questions

- **Every headline number is one engineer's estimate at list prices**, with no stated period beyond "in a month" and "in three months", no workload description, and no quality check. "Output per dollar" counts output tokens. More output per dollar is not the same as more useful work, which the README partly concedes ("effort, not answer quality"; "not a productivity score").
- **The cache-write ratio does not match the vault's recorded prices.** The vault's [[KV Cache]] page records Anthropic's standard-tier ratios: a read at one tenth of input, and a write at 1.25x (5-minute) or 2x (1-hour). Those ratios make a write 12.5 or 20 times a read, not 25. The README gives the ratio, not the underlying prices or cache duration, so it is unclear whether Opus 5.5 is priced differently or the comparison is computed another way.
- **The right-sizing suggestions are unvalidated.** They rest on a small local model's labels ("Labels are estimates") and say what "would likely have done the same job". The README does not say whether any suggestion was tested by re-running a task.
- **Cost can be wrong where billing is not per token.** Codex subscription users see API-rate estimates, so the dashboard's dollar figures may not match what they pay.
- **Privacy has an opt-in exception.** With Work insights on, prompts and commit messages go to a local model. They stay on the machine, but they are a wider input than the rest of the product reads.

## Affected pages

- [[Agent Observability]]
- [[Tool Roster Economics]]
- [[Reasoning Effort Control]]
- [[KV Cache]]

## Raw capture

- [[knowledge-base/raw/sources/splunktoken-meter Open-source, local-first AI coding agent usage and cost dashboard for Claude Code, Codex, Cursor, OpenCode, Grok, Kiro, and Pi]]

## Citations

- Canonical URL: <https://github.com/splunk/token-meter/blob/main/README.md>
- The capture has no author and no published date.
  - The author is given as Splunk because the repository is under the `splunk` GitHub organization, the README header reads "Splunk by Cisco · Token Meter", and it links a Splunk launch blog.
  - The source date is the capture date, December 16, 2026, which matches the date the capture was added to the vault.
- The README links a launch blog, a talk deck and a "Five levers" page. None was captured, so no figures from them are used here.
- All figures are vendor-reported, from one user's machine at public list prices.

## Related pages

- [[Agent Observability]]
- [[Tool Roster Economics]]
- [[Reasoning Effort Control]]
- [[KV Cache]]
- [[Agent Delegation]]
- [[Model Context Protocol]]
- [[Model Routing]]
- [[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]]
- [[AI Builder Club - AI Agent Runaway Cost - Why Your Bill Is Wrong (2026)]]
