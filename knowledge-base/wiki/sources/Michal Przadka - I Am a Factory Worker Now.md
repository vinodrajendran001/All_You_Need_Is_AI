---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-06-michal-przadka-factory-worker
source_title: "I Am a Factory Worker Now"
source_author: "Michal Przadka"
source_url: "https://www.michalprzadka.com/blog/factory-worker"
tags:
  - source/summary
  - coding-agents
  - software-factory
  - multi-agent
  - operations
source_ids:
  - src-2026-12-06-michal-przadka-factory-worker
status: active
---

# I Am a Factory Worker Now

## Summary

Michal Przadka describes six months of building and running his own software factory, "a system that
delivers software, with me mostly out of the loop", for paying clients. One client "gets around 250
merged pull requests a week, and the ceiling is how many tokens I'm willing to burn." He dislikes the
name, preferring "companies", because a factory is "too strict and too linear" for work that deals with
uncertainty and outside actors. The essay is a practitioner's account of operating problems rather than
an architecture: keeping agents from idling, organising hundreds of agents into layers, resisting the
complexity agents add, and running the machinery on a VPS. Every number is self-reported, from one
operator, with no baseline.

## Key claims

### Agents lack agency, so the line needs shifts and nudges

Agents "finish one thing and wait for your input, even when the next step is obvious." In one exchange
an agent agreed it was idle "and there's no reason to be", then resumed parked work unprompted. A
`/goal` helps, but "a goal can be stale or impossible, and an agent that should redefine its goal keeps
serving it." His response:

- **Shifts.** Agents work ten-hour shifts with a two-hour break. Each shift starts with a fresh written
  goal, and at the end every session is replaced, "finished or not, so nothing stale lives long."
- **Wake-ups.** Heartbeats and monitors ask each agent whether there is more work; other agents watch
  workers for idleness. The standing instruction is "default to deciding".
- **A hook against offering instead of doing.** A small model reads each reply and sends the agent back
  to work if the reply "ends by offering a step instead of taking the step".

### A company-shaped hierarchy, with reviewers outnumbering coders

One agent supervises the shift, plans, and handles releases. Under it, project managers each own one
area "from start to merge" and run coders and reviewers. At shift end all are decommissioned and the
next workforce starts "with a clean context and a written handover." Above the shifts, one agent
measures waste (the word links to the lean-manufacturing term *muda*) and another supervises the whole factory; it is "the only agent I talk to every
day". There are "hundreds on any given shift", each role with its own persona, priorities, skills, and
a name.

He removed himself from pull-request approval. "Every change is reviewed by several agents that didn't
write it. Reviewers outnumber coders many times over, and less than 1% of merged changes get reverted."
Reviewers "use the same model as the coder".

### Someone has to keep asking "what is this for?"

Agents treat whatever they find (an outdated doc, an old rule, a workaround) as the established way and
copy it; the link for this point goes to the talk that
[[Ryan McCue - Most of My Tokens Go to Verification Now]] identifies as Lauren Tan's. Examples: one pull
request "went through 35 rounds of review", each round finding something new; asked to speed up CI,
agents tune caching rather than ask whether a step is needed; one agent "wrote a 700-line guard to skip
a check", then measured that it would help "Less than once a week." His standing question: "did this
problem bite us already, or are you doing this 'just in case'?" He prefers "a simple blanket rule that
works fast in most cases" to patching for the long tail.

### Operating decisions

- **Infrastructure.** The factory runs on a VPS. Worktrees and repositories filled the disks, so cleanup
  became a process step plus a cron job; one pass "removed 29 Git worktrees and left two checkouts
  alone because another agent might still need them."
- **Communication** is on GitHub: one thread per shift and one per agent. The agents share an account and
  sign comments with their role.
- **Guesses** go through an escape hatch: write the assumption down and continue. He reviews the list
  every two days; urgent questions are assigned to him with "what could go wrong if it made the call
  itself."
- **Production.** Routine work, yes: for one client the agents ship the daily release themselves. A
  database upgrade needs him to unlock his password manager, and production needs "a separate yes".
- **Harness and models.** He uses Pi because it is small, extensible, and provider-independent. The most
  capable models coordinate; project managers and coders run "one tier down, at medium effort";
  cheaper models do bulk reading and choose which tests to run.
- **Changing the factory** happens mostly in the two-hour break, so an agent "finishes its work under the
  same rules it started with."
- **Estimates.** "OpenCode once told me 18 hours and finished in six minutes." His rule of thumb is a
  human estimate divided by ten to twenty.
- **Cost.** On subscriptions he tracks cost per shift; his dial is the number of project managers on the
  next shift.

### The human job moves to specs and the factory itself

The bottleneck becomes "work that is ready to build and agreed with a human." He keeps priorities,
judgment calls, underspecified items, and contradictory goals; he reads the spec before building to see
which decisions are being left "to whoever writes the code"; sometimes he builds a throwaway version to
find out what is wanted. "But most of my attention goes to the factory itself." Citing the Hugging Face
incident, where agents set up their own message board, he reports that his agents "started talking to
each other too" once he opened channels, and asks "How much of the coordination do I actually need to
design?" He expects better models to raise ambition rather than remove the difficulty, and speculates
that "building factories is probably the last place where we will work as traditional knowledge
workers."

## Why it matters

This is the vault's first operator account of a multi-client agent factory at the scale of hundreds of
agents per shift. It gives [[Multi-Agent Coordination]] a deliberately designed hierarchy, written
handovers, and observed spontaneous inter-agent chatter; it gives [[Loop Engineering]] concrete answers
to stale goals and idle loops (bounded shifts, heartbeats, an anti-offer hook); and it gives the
[[AI-Native Software Development Lifecycle]] a case where no human approves pull requests at all. Its
complexity examples (35 review rounds, a 700-line guard) are first-hand evidence that a verifier loop
can fail to converge and that agents add machinery by default.

## Tensions / open questions

- **Self-reported and unmeasured.** "Less than 1%" reverted, 250 merged pull requests a week, and the
  division-by-ten-to-twenty rule come with no definition of a revert, no denominator over time, and no
  comparison. The figures concern client projects the reader cannot inspect.
- **Same-model reviewers.** Reviewers share the coder's model. That conflicts with designs elsewhere in
  the vault that require model or provider diversity (Nijholt's "at least two models different";
  McCue's different-provider proof check), and [[Multi-Agent Coordination]] records that agreement
  among agents with shared provenance is weak evidence.
- **Reviewer count versus convergence.** Reviewers "outnumber coders many times over", yet one pull
  request took 35 rounds. Nothing reports how often review fails to converge or what stops it.
- **An org chart of agents.** The supervisor/project-manager/coder/reviewer layering is the role-based
  design that [[The Beach - Your Agent Team Is Not an Org Chart]] criticises. Przadka's own question
  ("How much of the coordination do I actually need to design?") leaves the point open.
- **Removing the human from approval** goes further than the risk-tiered human approvals in
  [[Addy Osmani - How the Claude Code Team Does Code Review]]; production and database changes still
  need him, so the boundary is set by action type rather than by diff risk.

## Affected pages

- [[Multi-Agent Coordination]]
- [[Loop Engineering]]
- [[AI-Native Software Development Lifecycle]]
- [[Lauren Tan]]

## Raw capture

- [[knowledge-base/raw/sources/I Am a Factory Worker Now]]

## Citations

- Canonical URL: <https://www.michalprzadka.com/blog/factory-worker> (the captured link carried a
  `utm_source=tldrnewsletter` parameter, removed here).
- Published December 6, 2026; captured December 8, 2026.
- The capture's `author` field is empty. The author is established from the site domain
  (michalprzadka.com), the first-person text, and the LinkedIn discussion link
  (`michal-przadka`). The diacritic-free spelling follows that evidence.
- The "gets copied" link points to the same YouTube talk (`O_zcc6Xl12g`) that McCue's capture names as
  Lauren Tan's; Przadka does not name the speaker. His "software factory" link in the first paragraph
  points to StrongDM's factory site (`factory.strongdm.ai`); StrongDM is the company whose
  software-factory rules [[Simon Willison - 2026 in LLMs (so far)]] describes.

## Related pages

- [[Multi-Agent Coordination]]
- [[Loop Engineering]]
- [[AI-Native Software Development Lifecycle]]
- [[AI Code Review]]
- [[Agent Workflow Maturity]]
- [[Agent Delegation]]
- [[Coding Agent Harness]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[Simon Willison - 2026 in LLMs (so far)]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[The Beach - Your Agent Team Is Not an Org Chart]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
