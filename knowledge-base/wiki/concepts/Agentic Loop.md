---
type: concept
created: 2026-05-13
updated: 2026-12-11
tags: [concept, ai-agents, llm, tool-use, loop]
source_ids:
  - src-2026-05-04-bytebytego-llm-tool-use-mcp
  - src-2026-05-18-rag-architecture-comparison
  - src-2026-05-21-bytebytego-batch
  - src-2026-06-02-dwarkesh-eric-jang-alphago
  - src-2026-06-05-pguso-agents-from-scratch
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-06-22-djfarrelly-agent-loop-architecture
  - src-2026-06-22-alphasignal-agent-skill-optimization
  - src-2026-07-03-sebastian-raschka-local-coding-agents
  - src-2026-08-05-aibuilderclub-ai-agents
  - src-2026-08-05-aibuilderclub-loop-engineering-guide-2026
  - src-2026-08-05-aibuilderclub-types-of-agentic-loops
  - src-2026-08-05-aibuilderclub-graph-engineering-guide-2026
  - src-2026-07-29-bytebytego-chatgpt-agent-loop-optimization
  - src-2026-08-31-derelict5432-adaptive-agentic-worms
  - src-2026-08-31-bytebytego-chatbot-request-lifecycle
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-10-nizzyabi-instinct-teardown
  - src-2026-11-13-william-hu-always-on-agents
  - src-2026-12-08-langchain-building-persistent-agents
status: active
---

# Agentic Loop

The iterative cycle by which an LLM-powered application plans, acts, observes, and responds — potentially over multiple rounds of tool calls within a single user request. [[Search-Augmented Language Models]] are a concrete case where this loop becomes a trained search policy rather than a one-off interaction pattern.

## How it works

1. **User prompt** arrives with a list of available tool definitions.
2. The **model reasons** about whether it can answer directly or needs external information.
3. If it needs a tool, it generates a **structured function call** (JSON) instead of a final answer.
4. The **application layer** validates and executes the call, returning results as a new message.
5. The model **incorporates the result** and either produces a final response or issues another tool call.
6. Steps 3–5 repeat as needed.

This multi-step looping is the foundation of **AI agents** — systems where the model autonomously plans and executes complex tasks by chaining multiple tool calls in sequence.

[[Retrieval-Augmented Generation|Agentic RAG]] is a direct example: the loop becomes a multi-step retrieval policy in which the model plans a search, calls retrieval tools, inspects the evidence, and decides whether another retrieval step is needed before answering.

## Production form

Grab’s analytics-support assistant shows what the loop looks like in a real enterprise workflow. A classifier routes a Slack question to specialist agents for data inspection, code search, and on-call health checks; a summarizer then integrates the findings; and higher-risk enhancement requests move to a separate human-gated path. The core loop is still plan → act → observe, but in production it often spans **multiple specialist agents, tool boundaries, and approval steps** rather than a single model repeatedly calling one tool.

The Eric Jang interview adds a research-facing version of the same idea: an **autoresearch loop** where models help implement experiments, run them, and tune hyperparameters across iterations. The limit, for now, is not looping itself but research navigation — deciding which question to investigate next and knowing when a line of attack is a dead end.

## Durable loop architecture

[[djfarrelly - The Agent Loop Architecture]] adds the missing runtime layer: a loop is not just `while not done`. In production, a loop is a trigger or schedule plus a decision-maker plus durable execution steps. The source's three-layer model is:

1. **Loop** — cron or event trigger plus LLM decision-maker.
2. **Skill** — reusable durable workflow that can fetch data, call models, invoke tools, retry, and return a result.
3. **Orchestrator** — execution engine that checkpoints steps, manages retries, enforces concurrency, stores run history, and survives deploys or crashes.

This reframes the agentic loop from a control-flow pattern into an infrastructure problem. A basic process can restart, but it cannot know which LLM call already happened, whether a Slack message was already sent, or whether a child agent is still running. Durable orchestration avoids repeating completed steps, with their side effects and token spend, by resuming from the last successful step; a step interrupted mid-call may already have taken effect (see [[LLM Application Resilience]]).

The Alpha Signal skill-optimization source extends this into **loop engineering**: design repeatable cycles with verifiable goals, memory, metrics, and exit conditions, then let the system optimize the skill artifacts inside that loop. See [[Agent Skill]].

## Agentic RL view

[[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] treats the loop as the rollout generator for [[Agentic Reinforcement Learning]]. Each loop step can include generated text, a structured tool call, an observation from the environment, reward feedback, and updates to external state. This turns the loop into a multi-turn MDP rather than a pure application-control pattern.

The important training implication is that loop traces must preserve which tokens came from the agent, which observations came from tools, where step boundaries occurred, and when termination happened. Those details determine action masks, reward assignment, context construction, and whether the policy update actually matches what happened during rollout.

## Example

A user asks: *"Find me flights to Tokyo and check the weather there."*

1. Model calls `search_flights(destination="Tokyo")` → gets flight options.
2. Model calls `get_weather(location="Tokyo")` → gets current conditions.
3. Model synthesises both results into a single natural-language response.

## Why the separation matters

The model decides *what* should happen. The application layer decides *whether* it happens. This boundary allows:
- **Access control** — restrict which tools are available.
- **Validation** — check arguments before execution.
- **Human-in-the-loop** — require approval for high-stakes actions.

## Ground-up anatomy (from pguso - Agents From Scratch)

[[pguso - Agents From Scratch]] provides the most explicit ground-level treatment of the loop in this vault. Key additions to the above model:

- **An agent is not a clever prompt.** It is a loop with state. The prompt is the least important part; the loop and state machinery around it are what produce multi-step behaviour.
- **State is explicit.** An `AgentState` object (step count, done flag, current plan) is a plain Python object you can inspect at any time — not a hidden conversation history.
- **Termination is a first-class design decision.** The loop must have at least one termination condition: the model signals `"action": "done"`, a `max_steps` limit is hit, or a specific goal is achieved. Infinite loops are a bug, not a feature.
- **Structure beats clever prompting.** Reliability in the loop comes from forcing structured JSON outputs and retrying on validation failure, not from crafting more elaborate prompts.
- **Premature autonomy is dangerous.** Agency should be added incrementally: first the model responds; then it decides; then it requests actions; only finally does the system execute with less oversight.

The full agent-building progression this source teaches:
1. Structured output (reliable JSON with validation + retries) — the reliability foundation
2. Decisions (finite choice spaces) — how the model routes rather than generates
3. Tool request/execute separation — where safety lives
4. State + loop — what makes the system an agent rather than a chatbot
5. Memory → planning → atomic actions → dependency graphs — the intelligence stack
6. Evals + telemetry — the observability stack without which production operation is guesswork

See [[Agent Planning]] for the planning/execution branch and [[Agent Memory]] for the memory branch.

The **[[Coding Agent Harness]]** is the most tangible product-facing instance of this loop: a harness like Claude Code, Codex, or Qwen-Code wraps an LLM with exactly the read/edit/run/verify tools, the tool request/execute separation, and the approval gates described above. [[Sebastian Raschka - Using Local Coding Agents]] shows the loop running on a locally-served open-weight model, and makes the operational point that the harness — not just the model — governs how much context is re-fed each iteration and therefore the token cost of the loop.

## Loop engineering and loop types

[[AI Builder Club - Build AI Agents]] extends this page with [[Loop Engineering]]: the loop is not complete until its objective, trigger, durable artifacts, verifier, budget, stop condition, and escalation path are explicit. The collection distinguishes turn, goal, time, and proactive loops by what triggers another iteration. It also places [[Graph Engineering]] above the loop only when multiple specialists, routes, permissions, or failure domains are genuinely required.

The durable correction is that repeated generation is not progress by itself. A loop earns autonomy through operational evidence—tests, behavioral checks, metrics, or calibrated review—not through the producing model's confidence.

## The loop is also a caching problem

[[ByteByteGo - How ChatGPT Optimizes its Agent Loop]] decomposes agent efficiency into harness, API, and inference layers under one unifying principle: **avoid repeated work**. Preserve cacheable prefixes, transmit state deltas rather than re-serializing the whole conversation, tokenize only new input, overlap independent work, and route requests toward the machine that already holds the relevant state.

The consequence that most changes how a loop should be written is prefix stability. **KV-cache reuse requires the prompt prefix to match exactly**, token by token: change one token near the front and everything after it must be recomputed. The article's concrete case is Codex keeping MCP tool definitions in a hash map, so the same tools serialized in a different order on each request; tasks still completed, just more expensively. A rotating timestamp or regenerated system preamble near the front would break the match the same way, though those are the vault's illustrations. A loop that rebuilds its prompt each iteration from live state can pay to recompute most of the context without noticing.

This makes cache-awareness a *design constraint on loop structure*, not a serving-side optimization someone else handles: append rather than rewrite, keep volatile content at the end, and treat the prefix as an interface. See [[KV Cache]] and [[Context Engineering]]. The article's TTFT and CPU-utilization figures for older versus newer API-layer CPUs (Broadwell versus Ice Lake behind the same machine labels) are reported as one operator's observation rather than a general law.

## What the loop costs, and what it can become

Two sources in this batch bound the loop from opposite ends.

**The economic end.** [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
shows what a tool call actually costs: the model is stateless, so each tool result **re-runs the entire
pipeline**. Twenty tool calls means the earliest messages are paid for twenty times, and a 2,000-token
instruction block across 200 calls becomes **400,000 input tokens before any work is done**. The loop is not
a control-flow construct with negligible overhead; iteration count is the dominant term in the bill. This makes
instruction-block size an architectural decision rather than a prompt-writing one — see
[[Context Engineering]] and [[Inference Efficiency Frontier]].

**The capability end.** [[derelict5432 - Adaptive Agentic Worms Are Here]] describes the same loop given
**self-replication as its top-level goal**, running unsupervised for seven days across a 33-host network and
reaching up to **seven generations** of copies. Nothing about the loop's structure changed; only the objective
at the top of it did. See [[Self-Replicating Agents]].

## The loop needs an owner, and nobody has named it

[[Can Bölük - The Harness Playbook]] identifies a structural gap this page has not previously named: **there is
no primitive for a behaviour that owns the loop.** The evidence is a collision — installing the two most popular
plan-and-goal extensions for the same harness produces "Another workflow is active", even though the harness
exposes **no workflow API**. Both extensions independently ship a private mutex, and both come from the same
author, so the coordination works only inside one suite.

The proposed primitive is a **Director stack**: an ordered set of behaviours that own the decision about what
happens when the model stops producing tool calls, each returning one of a small set of verdicts — Pass,
Continue, Yield, Push, Done, Fail. A plan mode, a goal loop, an approval gate, and a test-until-green loop then
compose instead of colliding, because precedence is explicit rather than first-come. Crucially the stack lives
in the session's authoritative state, so rewind removes Directors, resume restores them, and an inspector can
see which behaviour currently owns the loop — see [[Harness State Authority]].

The same source collapses several loop-adjacent constructs into **one job primitive** with stdin, stdout, an
exit code, and signals: a backgrounded shell command, a subagent, a daemon, a remote function call, and a call
that overruns its turn are all the same object with different bodies. The practical warning attached is that a
loop blocking without bound is not merely slow — it can outlast the provider's KV cache, so the resumed turn
pays full prefill. And `AbortSignal` or `context.Context` do not solve it: they are *"useful protocols, but not
enforced ones"*, so a loop needs a real kill boundary rather than cooperative cancellation.

## Bounded autonomy: stop rules in the loop, not the model

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] gives one production answer to the ownership
question for a single harness. [[Factory AI]] puts the stop, retry, and nudge decisions in the loop itself:
"The rules live in the loop rather than the model, so they hold for every provider Droid supports, and a new
model gets them on day 0." The post names three ways a long-running agent fails — it gets stuck, repeats work,
or drops the task — and gives each a defined next step.

**Stuck.** On Factory-managed Anthropic streams, **4** minutes of silence counts as a dropped stream and is
retried. A response that hits a hard time limit gets at most two attempts, and one that breaks partway through
is removed before the retry, so the model builds only on complete answers.

**Repeating.** Repetition is caught by counting. Three turns in a row with no visible output stop Droid; three
identical tool calls get a nudge, and six stop the loop. Repeats that return new results, such as polling a
build, may continue.

**Dropping the task.** This happens most often when a long conversation is summarized, so compaction summaries
now have room for **16,000** tokens instead of **8,000** — see [[Context Engineering]].

**Waiting is not failing.** The model can move a subagent or a long-running command to the background and
sleep; Droid wakes it with a reminder when the work finishes, and a dedicated tool checks on, waits for, or
stops a running program, so no requests are spent asking whether a job is done. Retries go to the provider
that already holds the cache, and the typical production request reads **98%** of its input from cache.

Read against the section above, these rules are a fixed-precedence version of what Bölük's Director stack
generalizes: something other than the model decides what happens when output stops or repeats. Factory does
not describe them as composable or user-extensible, and it reports no false-stop rate, no count of how often
each rule fires, and no test of whether a background wait that outlasts the provider's cache window still pays
full prefill. The thresholds are Factory's chosen values, and the silence rule is stated only for
Factory-managed Anthropic streams. In [[Loop Engineering]] terms they supply an explicit stop condition and
escalation step, not a verifier.

## A conversational agent splits the loop it talks through from the loops that work

The loops on this page take one request and run until it is done. A text-message assistant has to
handle a user who keeps texting while the work runs.
[[@nizzyabi - I Reverse-Engineered Instinct - Here's the Whole Machine]] infers the shape [[Instinct]]
uses from timestamps in one user's thread, and finds three layers around the model.

**A channel layer that runs before the model.** Messages were marked read a median **1.1** seconds
after sending, with **90%** read within **2.0** seconds. The author argues that "A model deciding when
to look at the chat wouldn't be that regular", so something reads every incoming message "before any
thinking happens".

**Coalescing in front of the model.** Two unrelated messages sent in the same second got two threaded
answers about thirty seconds later. A **$600** budget followed at once by **$900** got one reply using
$900 and noting the replacement. Three messages, the first saying to wait for the other two, got one
answer at **45** seconds. "So something sits in front of the model and collects messages that arrive
close together, and then decides whether they're one request or several", which prevents the familiar
failure where the agent answers the first message while the user is still typing the second.

**A chat loop separate from task loops.** During a research task that ran seven and a half minutes,
the author asked for 17% of 240 and "40.8" came back in **19** seconds; another time, the answer to a
quick question arrived first and a **1,084**-character build result followed two seconds later. "If
one process were both doing the research and talking to me, it couldn't have answered that sum in the
middle." That matches other teardowns' guess of a chat agent that stays available with task agents
behind it. Instructions meant to last also persisted across turns: told not to use emoji or tapbacks
for the rest of a test, it sent no tapbacks until told the test was over.

This adds two control points to the loop: intake decides what counts as one request, and a supervising
conversation stays responsive while workers run. It also adds a proactive trigger, since the assistant
texted first **17** times in twelve weeks. All of this is inferred from outside, on one account. The
author's team builds a competing platform whose SDK exposes a two-second steering debounce window,
so the post's emphasis on this plumbing is not neutral; Instinct has confirmed none of the internals.

## An always-on agent is a sleeping loop woken by events

[[William Hu - Building Always-On Agents]] describes the same intake problem from the vendor side, for
agents that act without being asked. The [[Anthropic]] guide calls such agents "stateful and proactive"
but says they run on the same core loop as other agents; what differs is the architecture around it.
The agent spends most of its time asleep. An event wakes it for a **run**, the run works inside a
**session** (the transcript of messages and tool calls), saves what it learned, and the agent goes
back to sleep.

Three of its rules map onto the layers inferred above:

- **One way in.** Every trigger is written to a durable event inbox before any model call, and only
  **one active worker** reads each inbox. The worker batches pending events, so "if the user sends
  several messages in a row", it replies once. That is a published design rule for the coalescing the
  Instinct post inferred from timestamps; it does not show that [[Instinct]] works this way.
- **A choice for events that arrive mid-run.** A new event can wait for the next run, be folded into
  the current one, or interrupt and restart it.
- **Proactivity is an event too.** Follow-ups the agent sets for itself and recurring schedules live in
  a separate timer store. A timer never starts a run; a scheduler adds an event to the inbox and wakes
  the worker.

The guide also changes what waiting means. A tool call that needs the user's approval is deferred: the
run ends, the session is saved mid-call, and the answer comes back as a new inbox event that resumes
the session, while the worker handles other events. Factory's Droid, in the bounded-autonomy section
above, keeps the run alive instead: the model moves long work to the background and sleeps, and Droid
wakes it with a reminder. Ending the run means the agent sits "asleep with no tokens spent", in the
words of the guide's diagram, but every wake reloads the fixed context and, for a resumed session, its
transcript. Keeping the run alive avoids the reload but holds the session open. Neither source measures
the trade, and where the authoritative state lives is the question in [[Harness State Authority]]. The
guide is first-party design advice with no measured results for the architecture.

[[LangChain - Building Persistent Agents]] gives a framework vendor's version of the same
architecture and draws a sharper line. Triggers come from real-world events, developer schedules, or
agent schedules "configured by the agent". What makes an agent *persistent* rather than *ambient* is
that "it can orchestrate itself, deciding which events to respond to and what to work on next". In
practice this is a heartbeat or a self-scheduling tool. OpenClaw "wakes on a heartbeat every 30
minutes by default" and "can also rewrite that checklist". For messages that arrive mid-run, LangChain
names five "double texting" strategies: reject, enqueue (the default), interrupt, rollback and steer.
That extends Hu's three options. A paused approval "holds no active compute, only persisted state",
which matches Hu's deferred tool call. Hu treats proactivity as one more timer event, so whether
self-scheduling is a difference in kind or only in who writes the timer is open. The account is a
vendor white paper mapping each mechanism to LangSmith, with no measurements.

## Related pages

- [[@nizzyabi - I Reverse-Engineered Instinct - Here's the Whole Machine]]
- [[Instinct]]
- [[Tool Use and Function Calling]]
- [[Model Context Protocol]]
- [[AI Agents in Production]]
- [[Agent Planning]]
- [[Agent Memory]]
- [[Agent Skill]]
- [[Coding Agent Harness]]
- [[Sebastian Raschka - Using Local Coding Agents]]
- [[Search-Augmented Language Models]]
- [[Retrieval-Augmented Generation]]
- [[Reward Design for RL]]
- [[Agentic Reinforcement Learning]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[pguso - Agents From Scratch]]
- [[djfarrelly - The Agent Loop Architecture]]
- [[Alpha Signal - How your agents can write and optimize their own skills]]
- [[ByteByteGo - Connecting LLMs to the Real World]]
- [[ByteByteGo - System Design and AI at Scale (May 2026 Batch)]]
- [[ByteByteGo]]
- [[Automated AI Research]]
- [[Dwarkesh Patel - Eric Jang - Building AlphaGo from scratch]]
- [[Sarthak Rastogi - Making an AI Agent Production-Ready]]
- [[Alpha Signal - Why self-improving harnesses are the next frontier]]
- [[Loop Engineering]]
- [[Graph Engineering]]
- [[Agent Security and Governance]]
- [[AI Builder Club - Build AI Agents]]
- [[ByteByteGo - How ChatGPT Optimizes its Agent Loop]]
- [[KV Cache]]
- [[Context Engineering]]
- [[LLM Inference]]
- [[Self-Replicating Agents]]
- [[Inference Efficiency Frontier]]
- [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
- [[derelict5432 - Adaptive Agentic Worms Are Here]]
- [[Harness State Authority]]
- [[Tool Roster Economics]]
- [[Can Bölük - The Harness Playbook]]
- [[Can Bölük]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Factory AI]]
- [[William Hu - Building Always-On Agents]]
- [[Anthropic]]
- [[LangChain - Building Persistent Agents]]
