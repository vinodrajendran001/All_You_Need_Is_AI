---
title: "Anatomy of an AI Software Factory"
source: "https://www.dailydoseofds.com/p/anatomy-of-an-ai-software-factory/"
author:
  - "[[Avi Chawla]]"
published: 2026-12-07
created: 2026-12-07
description: "The de facto guide to using coding agents and getting more out of 'em. The most important skill to learn right now is running coding agents at scale while making sure they produce work that isn't slop.If you stick around to the end of this article, you'll"
tags:
  - "clippings"
---
👉

Hey! Enjoy the free article. It looks like you are from **India 🇮🇳**. So whenever you are ready, join by visiting this **[membership page](https://www.dailydoseofds.com/membership-JC183D6A-KSO31NS1A/)** for relief pricing of **50%** off on your full access, FOREVER.

---

The de facto guide to using coding agents and getting more out of 'em. The most important skill to learn right now is running coding agents at scale while making sure they produce work that isn't slop.

If you stick around to the end of this article, you'll probably be able to use coding agents better than 99.9% of people.

---

Most of us already use one coding agent. You give it a task, read the diff and decide whether to keep it, and that works fine.

The trouble starts when you open a second Claude Code session, then a third. For an hour it feels like you tripled your output.

Then two of them edit the same file and one quietly overwrites the other. Every session reports "done", and you spend the afternoon reading diffs to find out which of those claims are true.

Some engineers are already far past that wall. Lauren Tan (aka potato), a principal engineer at SpaceX, shipped 3,127 pull requests to production in October. Her team shipped about 11,000 that month, and roughly half a percent of them were reverted.

![Lauren Tan, &amp;quot;All Code Is Slop (Except Mine)&amp;quot;, AI Engineer Code Summit](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129597200892358656.jpg)

Lauren Tan, "All Code Is Slop (Except Mine)", AI Engineer Code Summit

She doesn't read 3,000 diffs. In the talk, every correction she makes to an agent becomes a deterministic check, and her review has shrunk to looking at the evidence those checks produce.

Engineers and teams shipping at this scale use the same models you do. What they have is a process around the agents. It decides who works on what, checks the work with something other than the agent that wrote it, and stops a bad change before it lands.

That process is an AI software factory. So I built one, ran real tickets through it on a small demo app, and took it apart.

This article covers the eight parts of an AI software factory and follows one ticket from start to finish. It ends with the whole factory as a Claude Code plugin of plain files, which you can read, install in your own repo and run today.

## What you will learn

By the end of this article, you will know how to:

- split software delivery into stations, each run by an agent with one job and only the tools it needs
- run several tickets at once without agents stepping on each other, using git worktrees
- keep the agent that builds a change from grading it, and make the grader collect its own evidence
- write hard rules that decide which changes a person must see, so you review the risky few instead of every diff
- merge parallel work safely, one branch at a time, with tests run on the merged result
- prepare a codebase for agents with one-command checks, offline tests, a screenshot command and a CLAUDE.md they can follow
- improve the factory itself when it gets something wrong

Lifecycle of 3 tickets running in parallel:

<video src="https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/media/2026/12/13_2129598082400813057.mp4" controls="true"></video>

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

## What a factory actually does

In a car plant, a chassis enters at one end and moves through a series of stations, each doing one job the same way every time. That sequence is what makes it a factory.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129599912119791617.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

Three ideas make that sequence work.

- **Each station has written instructions.** Toyota calls this standard work, and it means the task gets done the same way on every shift.
- **Each station checks its own output.** A defect gets caught where it happens, instead of stations later when it is expensive to undo.
- **Anyone can stop the line.** Toyota's andon cord lets any worker halt production, and its machines stop themselves when they detect a fault.

There is also a person who never builds a car. The process engineer designs the line itself, measures where it slows down or produces defects, and changes the stations to fix that.

The line is the asset that lasts, because a better line improves every car built after the change.

Software has always had half of this factory for years. CI/CD builds, tests and deploys your code the same way on every commit, with no human involved.

The station that stayed manual was the first one, a person turning a task into code. Coding agents automate it, and an AI software factory extends the line upstream to include it.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129600258393116672.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

## Why a software factory is possible now

Bob Bemer at General Electric proposed a "software factory" in 1968, and Hitachi opened its Software Works the following year as the first facility run as a factory for software.

Those factories standardized tools and measurement, but writing the code was still craft, so they could only organize the work around the person doing it.

Two things are different today. A coding agent can now do the programmer's part of the job, reading the code, making the change, running the tests and fixing what breaks.

The rest of the factory has also become easy to build. In Claude Code, every station is a plain file, with a subagent for each worker, a skill for each procedure, a hook for each automatic check, and a git worktree giving each agent its own copy of the code.

Those files live in git and get improved like any other code, so the factory becomes something you can read.

Teams already work this way. Stripe's agents produce more than a thousand merged pull requests a week, each reviewed by a human ([Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2?ref=dailydoseofds.com)), and Spotify reports millions of automated maintenance changes merged, most without a human in the loop ([Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint?ref=dailydoseofds.com)).

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129600371463184384.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

## The hard part is many agents changing one codebase

The difficulty starts when several agents work on the same repository at once, and it shows up in three ways.

1. The first is physical collisions. Agents sharing one checkout edit the same files at once, one agent's half-finished change breaks another's test run, and nobody can tell whose edit caused what.
2. The second is logical collisions, which survive even when each agent has its own copy. Two agents change the same stylesheet in separate branches, each change works alone, and the two conflict when they meet.
3. The third is the hardest to see, an agent approving its own work. Anthropic found that agents asked to grade their own output reliably praise it, and that a separate agent told to be skeptical gives far more honest grades ([Anthropic](https://www.anthropic.com/research/harness-design-long-running-apps?ref=dailydoseofds.com)).
![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129600440967077888.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

A factory answers each problem with one part.

- isolated stations handle physical collisions,
- a merge queue handles logical ones,
- and an independent inspector handles self-grading.

## Where a factory sits next to loops and harnesses

A factory sits on top of two layers, the agent loop and the harness.

The loop is the core of a coding agent. The model calls a tool, reads the result and decides the next step, until the task is done.

The harness wraps that loop with tools, memory, context and guardrails. Claude Code is a harness, and the.claude/ folder configures it for a project.

A harness is one worker at one workstation. A factory joins many workstations into a defined process, with checks between them and a record of everything that passed through.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129600541001191425.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

> **An AI software factory** is a defined, repeatable process that takes a request, runs it through stations staffed by coding agents in isolated workspaces, verifies the result independently of the agent that built it, merges it safely, and records what happened so the process itself can be improved.

The definition also rules things out. An agent looping overnight is one station working continuously, Claude Code in the cloud is a workstation somewhere else, and a team of agents with no independent checks is missing the inspection station.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129600617798938625.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

## Anatomy of an AI software factory

An AI software factory has eight parts. Each one maps to a station on a physical line, and each one is a plain file in Claude Code.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129600701882150912.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

Laid out as a project, the whole factory fits in one small folder tree.

```
ai-software-factory/
├── CLAUDE.md                       # project rules every agent reads
├── .claude/settings.json           # permissions, worktree base
├── plugins/factory/                # the factory, as a Claude Code plugin
│   ├── agents/
│   │   ├── spec-writer.md          # writes the work order
│   │   ├── builder.md              # runs in its own worktree
│   │   ├── evaluator.md            # read-only inspector
│   │   └── approver.md             # merges or escalates
│   ├── skills/
│   │   ├── run/SKILL.md            # the line supervisor, /factory:run
│   │   ├── init/SKILL.md           # sets the factory up in your repo
│   │   └── board, approve, reject, add
│   ├── hooks/
│   │   ├── hooks.json              # wires the two hooks below
│   │   ├── check-edit.sh           # runs after every edit
│   │   └── builder-gate.sh         # runs when a builder tries to finish
│   ├── bin/factory                 # puts the CLI on Claude's PATH
│   └── scripts/
│       ├── cli.ts                  # the deterministic steps
│       └── listen-issues.sh        # GitHub issue intake
└── factory/
    ├── config.json                 # commands, edit checks, escalation rules
    ├── tickets/                    # the ledger, one file per ticket
    ├── specs/                      # work orders
    ├── runs/                       # run records and costs
    ├── evidence/                   # evaluator screenshots
    └── kaizen.md                   # improvements to the factory itself
```

The factory itself ships as a Claude Code plugin, and each project keeps only its own state in **factory/**. That split lets you reset the ledger without touching the factory, or change the factory without losing its history.

One skill, **/factory:run**, acts as the line supervisor. It moves each ticket from station to station, launches agents in parallel where it can, and never writes product code itself.

### 1\. Intake, where work enters

A ticket is a Markdown file in factory/tickets/, written by hand or created from a GitHub issue labeled factory. Work enters the line without anyone typing a prompt.

### 2\. The ledger, a shared board of what is in progress

Each ticket file carries a status that moves from ready to merged, like a card on a kanban board. Only the supervisor updates it, so parallel agents never fight over the board.

### 3\. The work order, a spec written before any code

The spec-writer agent turns each ticket into three to six acceptance criteria, each naming the test or screenshot that will prove it. If the ticket is ambiguous, it flags a person instead of guessing.

### 4\. Isolated stations, one checkout per agent

Each builder works in its own git worktree, a separate folder on its own branch, so two builders can edit the same file without seeing each other's half-finished work. One line in the builder's definition sets this up.

```markdown
---
name: builder
description: Implements exactly one factory ticket from its spec inside its own git worktree...
isolation: worktree
tools: Read, Edit, Write, Bash, Glob, Grep
model: sonnet
---
```

### 5\. Builders, one ticket per fresh session

A builder implements one spec, adds tests for its criteria, runs the checks and commits. Rework goes to a new builder session, which gets the earlier work through git and the inspector's feedback in its prompt.

### 6\. Independent inspection, where the builder never grades its own work

A separate evaluator agent, which never saw the build, reruns the tests, screenshots the running app and checks each criterion against its own evidence. It has no edit tools, so it can report a problem but never quietly fix it.

### 7\. Gates, the stop cord and the merge queue

Two hooks act as the andon cord (a plug, when pulled stops the production line). check-edit.sh runs a fast type check after every edit, and in the first run it caught a builder importing two functions it had not written yet. builder-gate.sh stops a builder from finishing while checks fail or work is uncommitted, with a cap so it cannot loop forever.

After inspection, the approver agent decides whether a change merges on its own or goes to a person. Schema changes, the factory's own configuration and dependency edits always go to a person.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129601046867795968.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

Approved changes go through a merge queue that merges one branch at a time and reruns the checks on the combined code before committing. Steps like this should never vary, so they live in a script, the factory CLI, which you can also run from your shell with **npm run factory --**.

So, the deterministic part of the factory remains deterministic and does not depend on an LLM.

### 8\. Measurement and improvement of the line itself

Every ticket leaves a run record in factory/runs/ with its timing, build rounds, evaluator verdicts and outcome. Problems with the factory itself go into factory/kaizen.md, and fixing an agent's instructions improves every ticket that follows.

With every part in place, the clearest way to see them work together is to follow one real ticket through the line.

## Following one ticket through the line

This is one real ticket from the factory's first run on the paper tracker, the demo app in the repo. I’ve deliberately kept the app simple so you can focus on understanding how the factory works rather than how the app works.

Ticket T-002 asks for a search box that narrows the list as you type.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129601232423829504.png)

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

**1.** The ticket is a Markdown file in factory/tickets/, written by hand or created by the listener from a GitHub issue labeled **factory**. This run started with /factory:run 3, which picked T-002 and two other tickets.

```markdown
---
id: T-002
title: Search papers by title or author
status: ready
priority: 2
---

## Request

Add a search box above the list that filters papers as you type, matching the
title or the authors, case-insensitive.
```

**2.** The spec writer reads the ticket, CLAUDE.md and the code, then writes factory/specs/T-002.md. Two of its six criteria, each with its check:

```markdown
2. Typing `dao` shows exactly 3 papers. Mamba matches only through its authors,
   "Gu and Dao". (check: e2e test)
6. At 1280px and 390px wide, in light and dark, the search box shows above the
   list and has a focus ring when reached with Tab. (check: screenshot)
```

**3.** The builder works in its own worktree beside the other two builders. It added the search box, filtering and an empty state, wrote five Playwright tests, ran the checks and committed. Its report ends with what it did:

```markdown
TICKET: T-002
TESTS: e2e/search.spec.ts (5 tests covering criteria 1-5) | check: pass | e2e: pass (35/35)
NOTES: Criterion 6 (screenshots) was only partly checked. [...] I did not check the Tab focus ring by eye.
```

Here is the change it made, before and after.

<video src="https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/media/2026/12/13_2129601780548046848.mp4" controls="true"></video>

Finding the two FlashAttention papers before T-002 and after it, recorded from the commits on either side of the run.

**4.** The evaluator ignores the report. It reran both test suites in the builder's worktree, took four screenshots, and wrote its own script to tab into the search box, closing the gap the builder left.

```json
{
  "ticket": "T-002",
  "verdict": "PASS",
  "checks": { "check": "pass", "e2e": "pass" },
  "criteria": [
    { "n": 6, "met": true, "evidence": "Pressing Tab reaches the box at both widths and in both themes, with computed outline '2px solid' in the --focus color." }
  ]
}
```

**5.** The approver runs the escalation check. Eight files and 171 changed lines trip none of the hard rules, so it reads the diff and decides.

```json
{
  "ticket": "T-002",
  "decision": "MERGE",
  "reason": "The escalation check passed and the change is a client-only search box that stays within the spec, with no changes to stored data, security or the server."
}
```

**6.** T-011 had merged a few minutes earlier, so the merge queue reran the checks on the combined code before committing.

```
$ npm run factory -- merge T-002 worktree-agent-ad561de7bc404e381
{"id":"T-002","result":"merged","branch":"worktree-agent-ad561de7bc404e381"}
```

Every step is recorded in factory/runs/T-002.json. From spec to merge took nine minutes, and this is what landed on main.

<video src="https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/media/2026/12/13_2129602385685475329.mp4" controls="true"></video>

The merged feature. The list filters as you type, the search carries over when you switch views, and a query with no matches gets its own empty state.

## Two tickets in parallel

You can also run multiple tickets in parallel, which is exactly what the factory is built for.

In this example, I ran two tickets simultaneously: one to add the search box we saw earlier, and another to add a dark mode toggle.

Once both tickets were complete, the factory created a consolidated PR on GitHub. You can review all the changes in that PR. Here’s what it looks like.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129602527905931264.png)

It also shows a side-by-side comparison of your app before and after the feature is added using screen shots:

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129602538857168896.png)

### Bringing the factory to your own project

The factory is not tied to the demo app. The agents, skills, hooks and CLI live in the plugin, and your repository keeps only its own config, tickets and run records.

The easiest way to do it is by using the following prompt. Just give this to your coding agent and it'll set up the factory for the project where your agent is running:

```
Set up the AI software factory from https://github.com/patchy631/ai-software-factory in this repository.

1. Read that repo's README, especially "Bring the factory to your own codebase".
2. Check this project against its readiness list: Node 22.18+, jq, a clean and green default branch, and one command each for setup, check (lint or type check plus unit tests, about a minute), e2e and screenshot. Use `true` for e2e or screenshot if one doesn't apply. Run each command. Tell me what passes and what's missing or flaky, and propose fixes. Don't change product code without my OK.
3. If there's no CLAUDE.md, draft one with the stack, commands, layout and conventions, and show it to me before saving.
4. Install the plugin at project scope:
   claude plugin marketplace add patchy631/ai-software-factory --scope project
   claude plugin install factory@ai-software-factory --scope project
5. Prepare my answers for /factory:init:
   - the four commands
   - the paths a person must always review: auth, billing, infra, CI config, dependency manifests, migrations, .claude/ and factory/
   - a suggested maxDiffLines
   - 3 to 5 small starter tickets taken from real gaps in this codebase, each with clear acceptance criteria
6. Stop. Don't commit anything. Tell me to restart Claude Code and run /factory:init, and give me your notes from step 5 to use there.
```

### Using plugin

Now let's look at how you can use it as a plugin. First, try it on the paper tracker, it takes four commands.

```bash
git clone https://github.com/patchy631/ai-software-factory.git ai-software-factory && cd ai-software-factory
npm ci && npx playwright install chromium
npm run check && npm run e2e
claude --plugin-dir plugins/factory
```

Inside Claude Code, /factory:board lists the tickets and /factory:run 1 sends one down the line.

Installing it in your own repository takes two commands from its root, and then the plugin fits itself to your project:

```bash
claude plugin marketplace add patchy631/ai-software-factory --scope project
claude plugin install factory@ai-software-factory --scope project
# then, inside Claude Code
/factory:init
```

/factory:init finds your install, check, end-to-end and screenshot commands and runs each to confirm it works. It writes them into factory/config.json with the permissions builders need and the paths that always go to a person, such as migrations, auth and CI config, and asks once before writing anything.

The one hard requirement is a single check command that runs your type checks and tests and passes on a clean checkout, because every station verifies against it.

One setup step is easy to miss. Headless runs, including the GitHub issue listener, ignore the project's.claude/settings.json until the folder has been trusted once in an interactive Claude Code session.

Every station runs on your Claude plan and shares its usage limits, and a single ticket already means at least four agent sessions. A good start is /factory:run 1 on a small, well-specified ticket, adding parallel builders only as fast as you can review what escalates.

Manufacturing calls this pacing production to demand, and a factory that outruns its reviewers only builds up a queue of changes nobody has reviewed.

The [README](https://github.com/patchy631/ai-software-factory?ref=dailydoseofds.com#bring-the-factory-to-your-own-codebase) covers the rest, including getting a repo ready, every config key, a Python example and customizing the plugin.

## The key takeaway

An AI software factory is not a smarter agent. It is a process around ordinary agents, with stations, independent checks, a way to stop, and a record of everything that went through it. The verification around the agents is what makes their output trustworthy.

Four ideas carry the design.

- **Define done before anyone builds.** Every station grades against a spec with checkable criteria.
- **Give every builder its own station.** One worktree per agent and one merge at a time keep parallel work from colliding.
- **Never let the builder grade its own work.** A read-only evaluator collects its own evidence, and hard rules decide what a person must see.
- **Record every run and improve the line.** One fix to an agent's instructions improves every ticket after it.

Treat the repo as a template, not something to copy. Its four stations are one working example, and yours might add a security-review station, a performance check, a migrations skill or an agent that knows your design system. Each is another plain file in the plugin or another entry in factory/config.json.

The line also improves itself. Escalations, failed inspections and rejections leave a record in factory/runs/ and factory/kaizen.md, and fixing the line there makes every later run better, so quality keeps pace with output.

Point it at work you can specify and keep a person on what escalates. The engineer's job shifts from writing each change to designing the line that writes them.

The factory, the paper tracker and its backlog are open source in the [repo](https://github.com/patchy631/ai-software-factory?ref=dailydoseofds.com), with a README covering setup, configuration and customization. It runs on your existing Claude plan, so one ticket through the line is enough to see it work, and the next step is designing a line of your own.

![](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/12/3_2129637418550829056.jpg)

---

Thanks for reading.

Cheers!:)

Published on Dec 7, 2026