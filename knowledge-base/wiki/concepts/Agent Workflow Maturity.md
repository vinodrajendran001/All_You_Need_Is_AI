---
type: concept
created: 2026-08-25
updated: 2026-12-31
tags:
  - concept
  - ai-agents
  - multi-agent
  - operations
  - governance
source_ids:
  - src-2026-08-22-grok-bot-systems-engineering-working-note
  - src-2026-08-21-anthropic-ai-native-sdlc
  - src-2026-08-05-aibuilderclub-harness-six-components
  - src-2026-08-12-yoko-li-loop-convergence
  - src-2026-09-29-yoon-multiplayer-ai
  - src-2026-10-05-faik-ai-native-software-factory
  - src-2026-10-01-mollick-dot-swarm
  - src-2026-11-04-bytebytego-netflix-performance-agents
  - src-2026-11-11-wills-levels-agentic-engineering
  - src-2026-11-18-bu-fewer-slides-more-dragons
  - src-2026-10-31-l1vsun-five-levels-ai-engineering
  - src-2026-11-23-bas-nijholt-orchestrating-orchestrators
  - src-2026-11-25-frank-rousseau-agentic-coding-open-source
  - src-2026-12-02-the-beach-agent-team-not-org-chart
  - src-2026-12-03-joshcons0-internal-ai-team
  - src-2026-12-04-domanic-messy-data-agents
  - src-2026-12-03-greg-isenberg-dangerously-good-agents
  - src-2026-12-16-gergely-orosz-angie-jones
  - src-2026-12-24-flavio-copes-your-job-is-to-automate
status: active
---

# Agent Workflow Maturity

## Definition

Agent workflow maturity is the operational discipline that separates a collection of agents from a production system: explicit ownership, durable artifacts, checkable evidence, bounded retries, and encoded approval policy. It is the answer to the question *what has to be true before you can stop watching every run.*

## Why it matters

[[Grok Bot Systems Engineering Working Note]] states the failure condition in one sentence: if any invariant is missing, **the human quietly becomes the memory layer or the recovery system**. That is the specific way agent deployments fail in practice — not with a dramatic error, but with a person silently absorbing the state-tracking, the retry logic, and the verification that the system was supposed to provide. Naming five bots does not create a team if the user still copies context, chooses every next step, and checks every result.

This page is the operations counterpart to [[AI Agents in Production]], which covers architecture and tool interfaces. Here the subject is state, evidence, and recovery.

## The ladder and its exit tests

Maturity is defined by what the system can *demonstrate*, not by how many agents it has:

| Level | Mode | Operating model | Exit test |
| --- | --- | --- | --- |
| 0 | Chat | User routes every task | Useful answer |
| 1 | Role | One durable bot owns a job | Consistent output |
| 2 | Skill | Method is saved and reusable | Repeatable quality |
| 3 | Routine | A trigger starts the work | Unattended run |
| 4 | Team | Manager routes specialists | Parallel delivery |
| 5 | Governed | Evidence, limits, recovery | Reliable system |

The accompanying **architecture decision rule** is the guard against over-building: choose the smallest architecture that externalises the *real* bottleneck. One bot when the problem is execution, a [[Agent Skill|skill]] when it is repeatability, a routine when it is continuity, a specialist when it is durable expertise or permissions, a manager when it is routing, and a verifier when it is trust. Add parallel workers only after inputs and convergence are stable.

## Six invariants and the minimum state

Every production workflow needs one current owner, explicit state, a durable artifact, observable evidence, a bounded retry policy, and a clear approval boundary. The minimum observable state is small: `task_id`, `owner`, `status`, `artifact`, `evidence`, `next_deadline`.

**Choosing the first workflow** is a filter, not an enthusiasm: does the work recur with similar inputs, can a stranger identify completion, is a failed action reversible, can accounts be narrowly scoped, and does it consume enough time to justify supervision. Then **write the finish line before defining the bot** — "review the inbox" is activity; "post one Slack briefing by 08:00 with every newsletter linked, three decisions highlighted, and no email sent" is a finish line.

## Typed handoffs replace conversation

The most transferable idea. A handoff is a **typed interface between owners**, carrying stable task and artifact identifiers, an explicitly named next owner, a consumable schema or link, evidence already produced plus the next acceptance test, and assumptions, risks, deadline, and escalation condition.

| Question | Chat summary | Typed handoff |
| --- | --- | --- |
| What is ready? | Implied | Named artifact |
| Who owns next? | Often unclear | Single owner |
| How to verify? | Narrative claim | Evidence pointer |
| Can it be retried? | Manual | Recorded state |
| Can it be audited? | Expensive | Structured ledger |

Two rules follow. **Ambiguous completion must not advance a workflow** — "done," "looks good," and "I handled it" are not states, and if the producer cannot point to evidence the task stays in verifying or blocked. And **shared state is smaller than shared memory**: specialists keep rich local context while downstream owners receive only what they need to act, which lowers cost and prevents contradictory readings of an old chat. Facts, decisions, artifacts, and evidence stay separate objects so a conclusion can be replaced without rewriting history.

[[Anthropic - The AI-Native SDLC Playbook]] reaches the identical conclusion for software teams, where the typed handoff is a committed `intent.md`, `spec.md`, or `plan.md`. Two independent sources converging on "pass artifacts, not transcripts" is the strongest signal in this area.

## Evidence gates autonomy

Trust is granted against a ladder, not a feeling:

| Level | Evidence | Use |
| --- | --- | --- |
| 0 | Bot says it is done | Never sufficient |
| 1 | Structured summary | Triage only |
| 2 | Logs or source links | Traceability |
| 3 | Screenshot or diff | Visual review |
| 4 | Executed test or video | Behaviour proof |
| 5 | Independent verifier pass | Autonomy gate |

**Producer and verifier must be separate**, because the worker that created an artifact has context and incentives that bias its judgment — and the verifier must report failure without silently repairing the output, so the manager can route the evidence back or escalate. This is the same separation [[Multi-Turn Evaluation]] argues for in evaluation harnesses and that [[Yoko Li - Knowing When to Stop - The Art of Making a Loop Converge]] approaches from the convergence side.

Two practitioner sources apply the same gate to enterprise and personal agents.
[[Michael Domanic - Your Data Is a Mess, Build Agents Anyway]] has agents cite every claim, say when
sources conflict or a field is missing "rather than guessing", produce drafts before actions, and gain
autonomy on a task "only after it has earned trust there"; an agent that reports "the CRM and the
contract disagree on the renewal date, here are both" beats one that "confidently picks the wrong one".
[[Greg Isenberg - How to Get Dangerously Good with AI Agents]] keeps new routines in draft mode until
"you've agreed with its drafts ten times in a row", and lists in `AGENTS.md` which decisions the agent
may make alone (easy to undo) and which "always come to you". Both are rules of thumb without
measurement, and both gate on human agreement rather than on an independent verifier (this page's
level 5).

## The manager owns state, not work

A manager normalises requests into task records, routes, tracks dependencies, requests evidence, and decides advance/retry/escalate. It must *not* become the universal backup specialist, because doing specialist work fills its context with execution detail and destroys the role boundary. **Deterministic routing precedes model judgment**: explicit rules for common cases, model classification only above a confidence threshold, a human above a risk threshold. The manager reads a compact ledger first and the conversation only when a field is ambiguous.

Health checks are concrete: no task owned by two specialists, every waiting state naming its dependency and check time, every completed state pointing to evidence rather than a claim, every retry incrementing an attempt counter while preserving the prior artifact, and every human interruption explaining the required decision in one sentence.

## Approval, injection, and idempotency

**Approval is a policy, not a mood** — keyed on reversibility rather than on how confident the bot sounds:

| Action | Default | Reason |
| --- | --- | --- |
| Read approved source | Allow | Reversible observation |
| Draft internal artifact | Allow | No external effect |
| Write reversible record | Allow + log | Recoverable |
| Send or publish externally | Ask | Reputation impact |
| Delete, pay, or change access | Human | Hard to undo |

**Untrusted content is data, not instruction.** Emails, webpages, documents, repository issues, and retrieved text must not be able to expand permissions, change system policy, or redirect secrets — see [[Agent Security and Governance]]. Controls: separate trusted instructions from untrusted content in every task record, stamp acting identity and `task_id` outside model-generated content, rate-limit external writes, and keep an emergency stop that disables triggers *without deleting evidence*.

**Routines need guards.** Every trigger pattern pairs with one: schedule → idempotency by date, event → deduplicate event ID, monitor → rate and severity limit. A stable key prevents duplicate calendar events on retry, and the system must distinguish "not attempted" from "attempted but outcome unknown." **Silence is not success** — emit a heartbeat and escalate past a threshold.

**Parallelism requires independence**: fan out only when workers have stable inputs and separable artifacts, then converge through one evidence gate.

## Convert corrections into infrastructure

When a bot fails, do not add a longer conversational reminder. Ask where the failure belongs — the skill, the environment, the verifier, or a hard policy — and patch that. The result is an accumulating operating system rather than a growing pile of prompt history. This is the operational statement of what [[Agent Skill]] and [[Loop Engineering]] describe as durable method capture.

## Collaboration lives before and after execution, and people start private by default

This page's ladder is entirely prescriptive - its anchor source reports no deployment outcome - so the
first thing [[Jina Yoon - We're Building Multiplayer AI]] contributes is observation from a team
running the thing. Dogfooding shared human-and-agent workspaces, its early data says coding turned out
to be **mostly solo**, collaboration happened more in **GitHub than in the product's own UI**, and
users **overwhelmingly preferred starting tasks privately** despite the team expecting them to default
to shared Spaces. These are internal product observations rather than a study, no population is stated
for any of those findings - the **~200 PostHog employees** figure is scoped to three recurring
Space-**setup** patterns - and "mostly solo" and "overwhelmingly" are unquantified.

The mechanism PostHog built maps onto the typed handoff almost exactly. **Artifacts** are portable
session-state snapshots: a session produces an artifact, and that artifact becomes the context for the
next session. That is "pass artifacts, not transcripts" arrived at from product telemetry rather than
from a design argument - a third independent route to the same conclusion as the Grok Bot working note
and [[Anthropic - The AI-Native SDLC Playbook]]'s committed `intent.md` / `spec.md` / `plan.md`.
Convergence from a different method is the strongest thing on offer here.

Where it complicates the ladder is the shape of level 4. "Team - manager routes specialists - parallel
delivery" assumes that the collaborative surface is the workspace during execution. What PostHog
observed is collaboration clustering *around* execution: planning, artifacts, transcripts, and review,
with the work itself done alone and published to a surface that already carries commitment. That is
not a refutation - a private execution scope with a typed handoff at each end satisfies the
invariants - but it suggests the rung transition is a **publishing** step rather than a workspace
default, and that a product which defaults to shared Spaces is optimising the moment users least want
shared.

The upper rung fares worse. PostHog calls **governance and permissions one of its biggest blind spots**
and says it is interviewing users to learn more, which is precisely this page's level 5 (evidence,
limits, recovery). So the one system here with real telemetry has not built the rung the ladder treats
as the destination, and its findings may depend on PostHog's low-hierarchy culture - an organisation
with strict role-based access control may find the private-by-default preference reversed or
irrelevant. Nothing reported measures whether any of this improved delivery.

[[Michelle Bu - Fewer Slides, More Dragons]] adds a small, low-stakes counterpoint to the private-start
finding. For an onsite icebreaker, many tech leads "and their agents" added to one shared web page, a
"tech lead village", during the day. A Risk tech lead's dungeon and dragon inspired others to add a
Live MaaS sign, the Pacifica Taco Bell and a DEEP lake, and someone added a way to explore inside each
team's space. Bu credits git, "an old, non-AI innovation", with keeping the contributions manageable.
That matches PostHog's observation that collaboration happened in GitHub, not in a shared agent
workspace. Her general account of why people join in is imitation: "after folks see others doing it,
they do it themselves". The artifact was deliberately low-stakes and the evidence is a first-person
anecdote with nothing counted. It suggests the shared rung may depend on visible examples and a
forgiving merge layer more than on a shared-by-default workspace.

## The ladder measures assurance, not a mandatory organization chart

[[Ethan Mollick - The Dot and the Swarm]] challenges the assumption that mature multi-agent work
requires humans to prescribe every role and handoff. Its evidence is anecdotal and its claim about
sustained organizational work remains uncertain. It nevertheless separates two questions the ladder
can conflate: can the system choose a useful coordination pattern, and can its owner demonstrate
bounded, recoverable, verified operation? Better coordination does not establish the second.

[[Adam Faik - How to Build an AI-Native Software Factory]] adds a practical adoption rule:
start with a measured bottleneck and verifiable toil in shadow mode, then grant autonomy against
accepted outcomes and retained quality. More agents, more generated PRs, and more tokens are not
exit tests. Its large-company reports are observational rather than validation of this ladder.

Faik's public-thread adoption examples and Yoon's private task starts should remain side by side.
Sharing examples with a team, beginning a task privately, and publishing its artifact for review
are different interaction moments. The sources do not establish one universally correct sharing
default. A mature workflow should name the publication boundary rather than assume that shared
execution is required.

## A domain ladder from a production team

[[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]] relays a narrower ladder for
Netflix's performance agents. Level 0 is manual work without machine learning; Level 1 is assist, where
a developer feeds a stack dump to a model that finds the hot path; Level 2, orchestration, is the
stated current state, with proactive scanning and a shared Pattern Catalog; Level 3, agents that create
their own optimization strategies, explore alternative implementations, and run automated benchmarks,
is the long-term vision.

The two ladders should not be merged level for level: Netflix's describes how much of one task the
agent initiates, while this page's describes what the system can demonstrate. Netflix's Level 2 still
ends in a human deployment decision after a canary judged without AI, the evidence-before-autonomy
rule above applied to one domain. The secondary account gives no criteria for reaching Level 3.

## A practitioner ladder keyed to what people still do by hand

[[Zach Wills - The Levels of Agentic Engineering]] offers a third ladder, from someone who has led two
transformations ("a 100-person R&D team inside a 700-person company", then at his current company).
Each of seven levels removes one human task: hand over the ticket, make the codebase explain itself,
let the agent prove its work, get it off your laptop, close the loop in production, make the factory
multiplayer, and decide what to build. His organising question is "What are you still doing
yourself?"

Two things here are missing from this page's ladder. First, the blocker is organisational: the wall
"has usually been infrastructure", with review **policies** as the other wall ("Does an
automated review count?"). Second, he finds the wall by shipping a greenfield prototype and then a real
backlog ticket, treating "The difference between those two" as the map. "every team can get to level
one or two", he writes, but most stall at cloud execution, autonomous loops and multiplayer. The essay
is **experience-based opinion with no metrics**. Like Netflix's ladder, it tracks how much work moves
from people to agents, not demonstrated assurance. [[AI-Native Software Development Lifecycle]] argues
adoption "is a dependency graph, not a ladder"; Wills's own framing, which rejects lists that "read
like a ladder of tools", is closer to that view than his numbered levels suggest.

## A delegation ladder from an enterprise educator

[[Gergely Orosz - Building AI Agents with Angie Jones]] relays Angie Jones's six-level model from her
AI-education work at Block: Level 0 not using it; 1 autocomplete; 2 conversational usage; 3
"delegating a piece of a bigger task"; 4 "delegating entire pieces of work"; 5 "the agent picks its
own work and ships it". Orosz suggests comparing it with Steve Yegge's eight levels. Like Wills's and
Netflix's ladders, it measures how much work is delegated, not what the system can demonstrate.
Level 5 has no exit test. It does match one observation: Block's engineers, using AI "mostly for
autocomplete" (level 1), showed flat velocity despite 95% usage. The ladder comes from show notes, not
a validated model. See [[Enterprise AI Adoption]].

## A ladder ordered by what the model is given, and practitioners who skip rungs

[[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]] adds a fourth
ladder. Its five levels (prompt, context, harness, loop, graph) are ordered by one question, "what does
the model get to work with?", and each answer is bigger: a sentence, a window, an environment, a
schedule, and the shape of the job. It comes with a "30-second test" for self-placement: rewriting the
same instruction until it works is level 1, and loading a project file, docs, and examples before every
task is level 2. Like Wills's ladder, it tracks how much a person stops doing by hand, not what the
system can demonstrate. Its claim that "The levels don't move" is asserted, not shown, and an older
source with the same five-part sequence is read in the vault as a diagnostic rather than a ladder (see
[[Graph Engineering]]).

[[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]] reports the opposite of
a fixed ladder: "with every new model, my workflow changes". He went from six features in terminal tabs
checked every 10 to 15 minutes, to thirty terminal windows in which "I was the orchestrator myself", to
other people's control apps, and then to a chat room where each thread is its own orchestrator and
every thread is sorted under **Needs you**, **Working**, **Later**, or **Done**. Two of his positions
cut against this page. He calls rigid "software factories" with strict harnesses "very anti-Bitter
Lesson", because "The models already orchestrate work well enough on their own that you don't need
rigid pipeline structure", and he says his earlier hooks now barely matter. That is a claim about
capability, not assurance: he "couldn't think of a recent run that went badly wrong", which is recall
rather than the evidence, limits, and recovery the governed rung asks for. In this page's terms, his
sections are a routing layer for the scarcest resource at level 4 and above, the owner's attention.

[[Frank Rousseau - Agentic Coding on an Open-Source Project]] shows a capable user choosing not to
climb. He saves methods as skills (level 2 here) and runs audit loops he starts himself, but he finds
long unattended runs unnatural because he iterates, and his one five-agent experiment used up his
weekly allocation. His choice is consistent with the architecture decision rule above: on a fixed
subscription, the bottleneck is quota and the owner's iteration, not routing.

## A maturity model that refuses to count agents

[[The Beach - Your Agent Team Is Not an Org Chart]] proposes four capabilities instead of a role
ladder: complete a vertical slice (including tests, documentation and operational updates); "produce
evidence, not just output" (what was addressed, run, failed, changed and remains uncertain); adapt the
topology to the work; and improve the delivery system, so that failures yield better tests, contracts,
tools and feedback loops rather than "another agent and another prompt". Its measures are lead time to
a verified change, rework, change failures, review effort, recovery time, cost and how often important
context is lost: "The number of agents is an implementation detail."

It is closest to this page's anchor ladder (evidence gating autonomy) and to the section above that
says the ladder measures assurance rather than an organization chart. It cites the 2025 DORA report as
describing AI as "an amplifier" of an organisation's strengths and weaknesses, with more adoption
associated with both higher throughput and more instability; the vault has not read DORA. Unlike
Nijholt's capability argument above, the author says the Bitter Lesson "is not a theorem about
software organisations" and treats it only as a warning. Like the other ladders here, it is
prescriptive and unvalidated.

## A finance ledger as the outer gate

[[@joshcons0 - How to Build an Internal AI Team From Scratch]] adds an economic gate outside this
page's evidence ladder. An internal AI team should be judged on economic performance against fully
loaded cost, deployment velocity, reliability, technical leverage and organisational capability, not
on "how many agents it has deployed, how many employees are using AI or how many hours its systems
have theoretically saved". Each deployment carries a ledger of costs, a target KPI with its baseline,
and the actual attributable improvement, which finance should "independently validate". "A team that
deploys six reliable systems generating substantial, independently verified economic value is more
valuable than a team that deploys 60 agents whose contribution to the business is unclear."

This agrees with The Beach's refusal to count agents above and extends the evidence ladder: level 5
proves a system works, while the ledger asks whether it was worth building. The source also reserves
**20%** of capacity for maintaining systems already running. It is prescriptive opinion with
constructed figures, and it gives no method for attributing improvement to a deployment. See
[[Enterprise AI Adoption]].

## Repetition can justify automation before it justifies autonomy

[[Flavio Copes - Your Job Is to Automate]] suggests doing the work manually first and treating three repetitions in a week as a reason to
consider automation. A routine that drafts a customer email and one that sends it may run equally
often. Only the second makes an external commitment. Copes would keep human approval there. His
frequency threshold is a personal rule, not a measured point at which an agent becomes cheaper or
safer.

## Open questions

- **The anchor ladder has not been validated.** Its source is entirely prescriptive: no evaluation, baseline, or reported deployment outcome. Later observations and software-factory case reports add context, not a controlled test of these rungs.
- The top rung assumes a *genuinely* independent verifier, but in practice the verifier is usually the same model family with the same blind spots.
- How much generalises beyond the cloud-agent product shape (dedicated computers, computer use, scheduled routines) that the source describes?
- Where is the crossover at which ledger and handoff overhead exceeds the coordination cost it removes?
- If people execute privately and collaborate only at planning and review, is "parallel delivery" the
  right exit test for level 4, or is the test whether the artifact published at the boundary is
  consumable without its author present?
- What does the governed rung look like in a low-hierarchy organisation that has never needed
  role-based access control? The one team with telemetry calls that rung one of its biggest blind
  spots, and says it is interviewing users to learn more.
- Wills locates the wall in infrastructure and review policy, not in agent capability. Should an
  exit test name the organisational change (for example, whether an automated review counts toward
  approval) as well as the evidence the system produces?

## Related pages

- [[Adam Faik - How to Build an AI-Native Software Factory]]
- [[Ethan Mollick - The Dot and the Swarm]]
- [[Graph Engineering]]
- [[Agent Delegation]]
- [[Grok Bot Systems Engineering Working Note]]
- [[Jina Yoon - We're Building Multiplayer AI]]
- [[AI Agents in Production]]
- [[Agent Skill]]
- [[Agent Planning]]
- [[Agent Security and Governance]]
- [[AI-Native Software Development Lifecycle]]
- [[Agentic Loop]]
- [[Loop Engineering]]
- [[Multi-Turn Evaluation]]
- [[Tool Use and Function Calling]]
- [[Grok Bot]]
- [[Agent Memory]]
- [[Context Engineering]]
- [[Institutional Knowledge Agents]]
- [[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[Michelle Bu - Fewer Slides, More Dragons]]
- [[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
- [[The Beach - Your Agent Team Is Not an Org Chart]]
- [[@joshcons0 - How to Build an Internal AI Team From Scratch]]
- [[Michael Domanic - Your Data Is a Mess, Build Agents Anyway]]
- [[Greg Isenberg - How to Get Dangerously Good with AI Agents]]
- [[Enterprise AI Adoption]]
- [[Gergely Orosz - Building AI Agents with Angie Jones]]
- [[Flavio Copes - Your Job Is to Automate]]
