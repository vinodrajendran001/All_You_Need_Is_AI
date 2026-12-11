---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-03-greg-isenberg-dangerously-good-agents
source_title: "How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)"
source_author: "Greg Isenberg (@gregisenberg)"
source_url: "https://x.com/gregisenberg/status/2128546860163879229"
tags:
  - source/summary
  - ai-agents
  - agent-skills
  - evaluation
  - agent-memory
source_ids:
  - src-2026-12-03-greg-isenberg-dangerously-good-agents
status: active
---

# How to Get Dangerously Good with AI Agents

## Summary

A long practitioner guide on X by Greg Isenberg arguing that people "getting a real edge" use the
same models as everyone else but build "a setup around the model: a way of briefing it, a memory it
can read, written instructions for the jobs they repeat, and a way to test whether any of it is
working". It has seven parts (briefs, memory, skills, evals, taste and agency, parallel agents, tools
and schedules), each with copyable prompts and file layouts, plus a setup prompt that has the agent
build the system with you. The closing thesis is that every part is "the same move": take something
that lived only in your head "and you write it down where an agent can read it". It is
experience-based advice with no measurements, and the opening promise that readers will "use AI
better than 99.9% of people" is rhetoric. Despite the title, Gemini is never discussed; the named
tools are Claude Code, Codex, Hermes Agent, OpenClaw and, as the author's "personal fav", [[Grok Bot]].

## Key claims

### Two places agents live

Local agents (Claude Code, Codex, Hermes Agent, OpenClaw) run "inside a folder of files" you can keep
in git and point different models at. Cloud agents stay on when the laptop is closed; in Grok Bot each
bot has a role and "keeps its own memory while skills are shared across all of your bots", schedules
are called routines, and parallel work becomes a group chat with a routing bot and a checking bot.
Whichever you pick, keep memory, skills and evals "as plain files, so you can move when something
better comes along".

### Briefs and memory

A brief has Goal, Context, Done looks like, Avoid, and Check your work, ending with "ask me up to five
questions about anything unclear", which the author says "does more work than the rest of it". He
recommends dictating briefs, listing failed past attempts under Avoid, asking the agent what it would
do differently because "Agents also agree with you by default", and fixing the brief rather than the
output.

Memory is "a folder of plain text files" (`AGENTS.md`, `me.md`, `voice.md`, `facts.md`,
`decisions.md`, `people/`, `projects/`). `AGENTS.md` sets rules: read the core files first, never
delete, date new facts, and "If two files disagree, tell me and ask which one is right." Every task ends
by asking the agent to update the folder. Each file is kept to "about a page" because a longer file is
more likely to have something missed, and a weekly prompt lists stale, conflicting and duplicated
entries before any change. For long sessions he names "context rot" and advises starting fresh
sessions "far more often than feels natural", carrying state in a `handoff.md` under one page, and
sending research to a subagent so only a summary returns.

### Skills built from a corrected run

A skill is "a one page set of instructions for one job". Rather than starting blank, do the job once
with the agent, correct it, then have it write `skills/[name]/SKILL.md` with when to use it, steps,
checks and "every mistake I corrected you on today". The description line "deserves the most care"
because the agent decides whether to use the skill "from that line alone". Corrections become new
lines, and "After five or six runs it does the job the way you would." Reasons belong in the steps
("Never estimate a number, because people forward this email") so the agent can generalise. A skill is
finished when a fresh session with no prior conversation produces the right result from the skill
alone; "If you find yourself adding context in the chat, that context belongs in the file."

### Evals: read sessions first, then pass/fail checks with a different-model judge

The author calls evals "the part that matters most". The first step is reading "the last thirty times
it ran that job" and marking pass or fail, which surfaces "the same four or five failures". Then:
about **twenty** real cases with input and a great result, at least **a third** of them hard; script
checks where possible and otherwise a judge from "a different model" because "models tend to go easy on
their own output"; **three to six** yes-or-no questions drawn from observed failures, with pass/fail
preferred over a 1 to 5 scale; grading **ten** results by hand and rewriting the rubric until the judge
mostly agrees; blind pairwise comparison for writing and design; each case run **three** times to see
spread; cost and time logged with every score; and **five** held-back cases never looked at while
tuning. Running the eval with a step on and off shows "whether it's earning its place".

### Handing the improvement loop to the agent

Once the eval is trusted, the agent may edit one file (the skill) to raise one number (the pass rate),
one change at a time, keeping a change only if the pass rate rises, for up to **20** rounds, stopping
early at **95 percent**, then running the five held-back cases once. The cases and grader are locked
because an agent that can edit them "may make the test easier when it should be making the skill
better". The author attributes the pattern's popularity to [[Andrej Karpathy]] using it on training
code; that attribution is secondhand.

### Taste, agency, parallel agents and schedules

A `taste.md` file of loved and hated examples grows through written reasons for each rejection, and a
reviewer agent judges work against it ("ship, fix, or start over") without rewriting. For agency, keep
a list of annoyances and refuse "the first no". `AGENTS.md` should list decisions the agent may make
alone (easy to undo) and ones that "always come to you" (spending money, anything sent to a customer).
Parallel work starts with two or three agents in separate git worktrees, a manager agent, and a
reviewer "running on a different lab's model"; the binding constraint becomes "your own time to
review". Use the strongest model for planning and review and a cheaper one for bulk work. Before
buying more usage, ask "whether your agents are waiting on the limit or waiting on you"; top plans
"run a couple hundred dollars a month each". Tools are connected one at a time, read-only first, often
through MCP. A nightly review ("Some people call this dreaming") proposes memory and skill edits to
`brain/proposed/` without changing the real files. New routines stay in draft mode until "you've agreed
with its drafts ten times in a row".

## Why it matters

The guide collects, in one practitioner voice, several patterns the vault tracks separately and
states specific numbers for each. Its skill-authoring loop (do once, correct, write down, test in a
fresh session) extends [[Agent Skill]]. Its eval recipe lines up closely with [[LLM-as-a-Judge]]
material (trace reading first, binary checks, cross-model judging, hand calibration). Its locked-grader
improvement loop is a consumer version of [[Harness Optimization]], with a different keep rule from the
vault's stricter sources. Its restart-with-handoff advice is practitioner support for the controlled
restart result in [[Context Engineering]], and it adds user-side product detail to [[Grok Bot]].

## Tensions / open questions

- **No evidence.** All thresholds (five or six runs, twenty cases, ten-in-a-row, 95%) are the author's
  rules of thumb, not measurements.
- **The keep rule can overfit.** The loop keeps a change if the pass rate on the tuning cases rises and
  checks the held-back cases once at the end. [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
  keeps a patch only when train and test both improve each round.
- **The 95% stop target sits where other sources say a judge stops resolving.** Uber and Martin, in
  [[LLM-as-a-Judge]], warn that evals near or at 100% may miss meaningful changes.
- **A different-model judge is not necessarily independent.** The vault records judges and reviewers
  sharing blind spots across models.
- **Product claims about Grok Bot** (per-bot memory, shared skills, routines, learning a skill from a
  watched browser session) are one user's description, not documentation.
- The author promotes his own agency and products in a footer (excluded here), and the guide is
  written as a conversion piece.

## Affected pages

- [[Agent Skill]]
- [[LLM-as-a-Judge]]
- [[Harness Optimization]]
- [[Context Engineering]]
- [[Grok Bot]]
- [[Agent Workflow Maturity]]

## Raw capture

- [[knowledge-base/raw/sources/How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)]]

## Citations

- Canonical URL: <https://x.com/gregisenberg/status/2128546860163879229>
- X article by @gregisenberg, published 2026-12-03 (source ID date), captured 2026-12-05. The capture's
  frontmatter gives only the handle; the article is signed "Greg Isenberg", host of @startupideaspod.
  The closing promotional block for his agency and sites is excluded.

## Related pages

- [[Agent Skill]]
- [[LLM-as-a-Judge]]
- [[Harness Optimization]]
- [[Context Engineering]]
- [[Grok Bot]]
- [[Agent Memory]]
- [[Agent Workflow Maturity]]
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Shreya Shankar and Hamel Husain - Evals for AI Engineers]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Grok Bot Systems Engineering Working Note]]
