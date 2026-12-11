---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-avi-chawla-ai-software-factory
source_title: "Anatomy of an AI Software Factory"
source_author: "Avi Chawla"
source_url: "https://www.dailydoseofds.com/p/anatomy-of-an-ai-software-factory/"
tags:
  - source/summary
  - coding-agents
  - software-factory
  - sdlc
  - verification
source_ids:
  - src-2026-12-07-avi-chawla-ai-software-factory
status: active
---

# Anatomy of an AI Software Factory

## Summary

Avi Chawla, writing for Daily Dose of Data Science, defines an **AI software factory** as a process
around ordinary coding agents rather than a smarter agent, then builds one as an open-source Claude
Code plugin and follows a real ticket through it. His definition: "a defined, repeatable process that
takes a request, runs it through stations staffed by coding agents in isolated workspaces, verifies
the result independently of the agent that built it, merges it safely, and records what happened so
the process itself can be improved." It borrows car-plant vocabulary (stations, Toyota's andon cord, kaizen) and maps each idea to a
plain file: subagents for workers, skills for procedures, hooks for checks, a git worktree per agent. It is a tutorial and demonstration on a deliberately simple demo app (a paper tracker), not a
measured study; the only run data are from one walkthrough ticket.

## Key claims

### The problem appears at the second and third agent

With one agent you read the diff. With several, "two of them edit the same file and one quietly
overwrites the other", and every session reports "done". Chawla names three failure modes, each
answered by one factory part:

- **Physical collisions** (agents sharing a checkout) → isolated stations.
- **Logical collisions** (separate branches that each work alone but conflict when combined) → a
  merge queue.
- **Self-grading** → an independent inspector. He relays an Anthropic finding that agents asked to
  grade their own output "reliably praise it", while a separate agent told to be skeptical gives
  "far more honest grades" (secondhand; the vault has not read that Anthropic post).

### Factory sits above loop and harness

The loop is the model calling a tool, reading the result, and choosing the next step; the harness
(Claude Code) wraps it with tools, memory, context, and guardrails. "A harness is one worker at one
workstation." A factory joins workstations into a defined process with checks between them and a
record. The definition rules things out: an agent looping overnight is one station, Claude Code in
the cloud is a workstation elsewhere, and a team of agents with no independent checks "is missing the
inspection station."

### Eight parts

1. **Intake.** A ticket is a Markdown file, hand-written or created from a GitHub issue labeled
   `factory`.
2. **Ledger.** Each ticket carries a status from ready to merged; only the supervisor skill
   (`/factory:run`, which "never writes product code itself") updates it.
3. **Work order.** A spec-writer agent turns a ticket into "three to six acceptance criteria", each
   naming the test or screenshot that will prove it, and flags a person if the ticket is ambiguous.
4. **Isolated stations.** Each builder runs in its own git worktree (`isolation: worktree`; the sample
   builder definition uses `model: sonnet`).
5. **Builders.** One ticket per fresh session; rework goes to a new session that receives earlier work
   through git and the inspector's feedback in its prompt.
6. **Independent inspection.** An evaluator that "never saw the build" reruns tests, screenshots the
   running app, and checks each criterion against its own evidence. It has no edit tools.
7. **Gates.** Two hooks act as the andon cord: `check-edit.sh` runs a fast type check after every
   edit (in the first run it caught a builder importing two functions it had not written yet), and
   `builder-gate.sh` stops a builder finishing while checks fail or work is uncommitted, "with a cap so
   it cannot loop forever." An approver agent then merges or escalates; schema changes, the factory's
   own configuration, and dependency edits always go to a person. A merge queue merges one branch at a
   time and reruns checks on the combined code, implemented as a deterministic CLI script so this step
   "does not depend on an LLM."
8. **Measurement.** Each ticket leaves a run record (timing, build rounds, verdicts, outcome); problems
   with the factory go into `kaizen.md`.

### One ticket, end to end

Ticket T-002 (search by title or author) got six criteria. The builder wrote five Playwright tests,
reported "e2e: pass (35/35)", and admitted criterion 6 was "only partly checked" (it had not checked
the Tab focus ring by eye). The evaluator ignored the report, reran both suites, took four screenshots,
and wrote its own script to tab into the box, closing that gap. The approver found that "Eight files
and 171 changed lines trip none of the hard rules", read the diff, and decided MERGE. Because T-011 had
merged minutes earlier, the queue reran checks on the combined code. "From spec to merge took nine
minutes."

### Operating limits

Every station runs on the user's Claude plan and shares its usage limits, and "a single ticket
already means at least four agent sessions." The advice is to start with `/factory:run 1` and add
parallel builders "only as fast as you can review what escalates", because "a factory that outruns its
reviewers only builds up a queue of changes nobody has reviewed." The one hard requirement for a new
repository is a single check command that passes on a clean checkout.

### Scale claims relayed from others

- Lauren Tan ("aka potato"), described as a principal engineer at SpaceX, "shipped 3,127 pull requests
  to production in October. Her team shipped about 11,000 that month, and roughly half a percent of
  them were reverted." In her talk, every correction becomes a deterministic check and her review "has
  shrunk to looking at the evidence those checks produce." Secondhand, from an AI Engineer Code Summit
  talk.
- Stripe's agents produce "more than a thousand merged pull requests a week, each reviewed by a human";
  Spotify reports "millions of automated maintenance changes merged, most without a human in the loop."
  Both relayed from company posts.
- History: Bob Bemer at General Electric proposed a "software factory" in 1968, and Hitachi opened its
  Software Works "the following year". What is new, Chawla argues, is that agents now do the
  programmer's part and every station is a version-controlled file.

## Why it matters

This is the most concrete published anatomy of a "software factory" the vault holds: each component is
a file someone can read, and the walkthrough shows the inspector catching a gap the builder admitted.
It turns several principles already in the vault into running parts: the committed-artifact chain and
risk-based escalation of the [[AI-Native Software Development Lifecycle]], the separate evaluator of
[[Agentic Testing]] and [[Loop Engineering]], and the evidence gates of [[Agent Workflow Maturity]].
It is also one of three captures in this batch about "software factories", alongside
[[Michal Przadka - I Am a Factory Worker Now]] (a practitioner running one for clients) and
[[Gergely Orosz - What's a Software Factory Anyway]] (a skeptical history of the term).

## Tensions / open questions

- **One demo, no rates.** The evidence is one ticket on a demo app the author "deliberately kept" simple. No
  evaluator miss rate, escalation rate, rework rate, or cost per merged ticket is reported. The opening
  promise that readers will "use coding agents better than 99.9% of people" is promotional.
- **The approver is an agent.** Changes that trip no hard rule merge on an agent's decision. That is
  stricter than nothing but looser than [[Addy Osmani - How the Claude Code Team Does Code Review]],
  where "An agent's approval never counts as a person's" for tiers that need human approval.
- **Independence is asserted by process, not model diversity.** The evaluator never saw the build and
  cannot edit, but nothing says it runs on a different model from the builder; compare
  [[Ryan McCue - Most of My Tokens Go to Verification Now]], whose proof checker uses a different
  provider.
- **Role-per-station design.** Four agents per ticket (spec writer, builder, evaluator, approver) is
  the role-based pattern that [[The Beach - Your Agent Team Is Not an Org Chart]] warns can rebuild
  old handoffs, and that [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
  calls "very anti-Bitter Lesson".
- **Lauren Tan's numbers differ across sources.** This article gives about 11,000 team PRs in October;
  [[Gergely Orosz - What's a Software Factory Anyway]] says her team "got to 10,000 PRs per month". Both
  are secondhand and need not conflict, but neither cites a primary count.
- **History differs.** Chawla dates Hitachi's Software Works to the year after 1968; Orosz's account
  dates the first factories to the mid-1970s. See the Orosz summary.

## Affected pages

- [[AI-Native Software Development Lifecycle]]
- [[Agentic Testing]]
- [[Lauren Tan]]

## Raw capture

- [[knowledge-base/raw/sources/Anatomy of an AI Software Factory]]

## Citations

- Canonical URL: <https://www.dailydoseofds.com/p/anatomy-of-an-ai-software-factory/>
- By Avi Chawla on Daily Dose of Data Science, published December 7, 2026 (capture frontmatter and
  the article's closing line "Published on Dec 7, 2026"); captured the same day.
- A membership upsell at the top of the capture is excluded. Many images in the capture carry the same
  unrelated caption ("Finding the two FlashAttention papers before T-002 and after it..."), apparently
  a clipping artifact; captions were not used as evidence.
- The factory code is at `github.com/patchy631/ai-software-factory` as linked in the article; it was
  not inspected during ingest.

## Related pages

- [[AI-Native Software Development Lifecycle]]
- [[Agentic Testing]]
- [[Lauren Tan]]
- [[Loop Engineering]]
- [[Agent Workflow Maturity]]
- [[AI Code Review]]
- [[Agent Delegation]]
- [[Coding Agent Harness]]
- [[Agent Plugin Architecture]]
- [[Adam Faik - How to Build an AI-Native Software Factory]]
- [[Michal Przadka - I Am a Factory Worker Now]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
