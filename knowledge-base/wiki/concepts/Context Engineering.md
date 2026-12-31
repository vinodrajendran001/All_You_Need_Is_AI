---
type: concept
created: 2026-06-05
updated: 2026-12-31
tags:
  - concept
  - context-engineering
  - prompt-engineering
  - ai-agents
  - production-ai
source_ids:
  - src-2026-06-05-systemdesign42-system-design-academy
  - src-2026-06-10-bytebytego-token-spend-routing
  - src-2026-06-22-cameron-wolfe-agentic-rl-frameworks
  - src-2026-06-22-alphasignal-agent-skill-optimization
  - src-2026-08-05-aibuilderclub-context-engineering-guide
  - src-2026-08-05-aibuilderclub-rag-vs-long-context-vs-fine-tuning
  - src-2026-08-05-aibuilderclub-prompt-context-harness-evolution
  - src-2026-08-07-avi-chawla-claude-code-cost
  - src-2026-08-26-alex-zhang-speculative-programmatic-tool-calling
  - src-2026-08-25-bytebytego-stealing-reasoning-traces
  - src-2026-07-16-lilian-weng-harness-engineering
  - src-2026-08-30-addy-osmani-audit-agent-files
  - src-2026-08-31-bytebytego-chatbot-request-lifecycle
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-09-03-github-ai-coding-cost-efficient
  - src-2026-09-02-meta-organizational-second-brain
  - src-2026-09-01-iusztin-scoped-subagents
  - src-2026-09-15-bytebytego-llm-memory-goldfish
  - src-2026-09-14-li-long-context-latency
  - src-2026-09-29-yoon-multiplayer-ai
  - src-2026-10-05-bytebytego-lost-middle
  - src-2026-10-08-bytebytego-netflix-genrec
  - src-2026-10-12-rastogi-agent-engineer
  - src-2026-10-17-bytebytego-chunking-strategies
  - src-2026-10-19-rath-thin-orchestrator
  - src-2026-10-21-databricks-memcurrent
  - src-2026-10-26-bytebytego-salesforce-agent-stack
  - src-2026-10-26-alphasignal-memory-tax
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-09-tillman-two-kinds-test-time-scaling
  - src-2026-11-11-wills-levels-agentic-engineering
  - src-2026-11-12-huntley-answer-is-engineering
  - src-2026-11-18-bu-fewer-slides-more-dragons
  - src-2026-11-19-ashish-subedi-antigravity-quota
  - src-2026-11-16-alphasignal-short-contexts
  - src-2026-11-19-anthropic-founders-playbook
  - src-2026-11-13-william-hu-always-on-agents
  - src-2026-11-25-frank-rousseau-agentic-coding-open-source
  - src-2026-11-23-bas-nijholt-orchestrating-orchestrators
  - src-2026-10-31-l1vsun-five-levels-ai-engineering
  - src-2026-11-24-zanichelli-swarms-raise-the-roof
  - src-2026-11-23-tomassetti-legacy-modernization-measured
  - src-2026-12-08-zeng-freehand-bitter-lesson
  - src-2026-12-07-huggingface-harness-adapters-for-all
  - src-2026-12-03-greg-isenberg-dangerously-good-agents
  - src-2026-10-14-jeremy-daly-context-assembly
  - src-2026-12-09-will-vincent-1m-token-ceiling
  - src-2026-12-17-jon-udell-screenshots-token-budget
  - src-2026-12-20-sitong-influence-coworkers-agents
  - src-2026-12-24-maan-trustworthy-agent-primitives
  - src-2026-12-30-breunig-master-opaque-tool
status: active
---

# Context Engineering

## Definition

Context engineering is the discipline of managing what goes into an LLM's context window at inference time. It is distinct from prompt engineering: prompt engineering is about crafting individual instruction phrasings to elicit desired output styles; context engineering is about the information architecture of the complete input — deciding *what* to include, *how much*, in *what order*, and what to leave out.

## Why it matters

LLM performance at inference time is determined by the content of the context window far more than by per-call prompt crafting. The context window contains system prompts, conversation history, retrieved documents, tool results, memory promotions, and any compressed summaries of prior state. Managing that window poorly — overloading it, leaving irrelevant content, failing to retrieve the right documents — is a primary source of production failures in deployed AI systems. As context windows grow longer (100K–1M tokens), the problem does not go away: longer windows increase cost, introduce lost-in-the-middle failures, and make token budget management more consequential.

## Current synthesis

### Context engineering vs. prompt engineering

| | Prompt engineering | Context engineering |
|-|-------------------|-------------------|
| **Focus** | How you phrase one instruction | What information populates the whole input |
| **Scope** | Single turn, one message | Full context window across turns |
| **Key skill** | Wording, instruction format | Information selection, compression, budget allocation |
| **Failure mode** | Wrong output format or style | Missing context, overloaded context, wrong retrieval |
| **When it matters most** | Few-shot examples, chain-of-thought elicitation | Long conversations, agentic systems, RAG pipelines |

Prompt engineering is a subset of context engineering — once you have the right context architecture, prompt phrasing matters less than what information is present.

### Skill files as optimizable context artifacts

[[Alpha Signal - How your agents can write and optimize their own skills]] adds a concrete artifact type to this page: the [[Agent Skill|skill file]]. A skill file is a standalone markdown operating procedure that enters the agent's context and tells it how to perform a task family, use tools, format outputs, and recover from failures.

The source's important shift is from one-off prompt tweaking to **text-space optimization**. SkillOpt, GEPA, and EvoSkill treat these text artifacts as external state that can be improved through rollouts, verifiers, reflection over trajectories, bounded edits, held-out validation, and rejected-edit buffers. This is context engineering becoming an optimization loop rather than a manual writing exercise.

The caveat is that this only works when the task has a verifiable feedback signal. For subjective or poorly specified work, automated skill-file optimization can overfit to weak evals or introduce hidden regressions.

### Context rules during agentic RL

[[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]] adds a training-time version of context engineering. In [[Agentic Reinforcement Learning]], the full rollout may contain many steps of generated text, tool calls, observations, rewards, and environment state. But the model-visible context at the next step does not have to be a naive append-only transcript.

Agent-R1-style frameworks store the full step-level trajectory, then apply an environment-specific context rule that can preserve, summarize, remove, or transform past steps before the next action. This matters because append-only context can create **context rot**: verbose tool outputs or irrelevant reasoning history crowd out useful state. The source reports that sliding-window context can outperform append-only and summarization strategies in some environments, reinforcing that "more context" is not always better.

### What context engineering manages

1. **System prompt** — role definition, capability boundaries, output format rules, tool schemas. Should be stable and concise, with use of important instructions tested across context positions rather than assumed from placement.
2. **Conversation history** — which prior turns to include. Naive approaches include all history; engineering approaches apply sliding windows, summarization of older turns, or importance-weighted retention.
3. **Retrieved content (RAG)** — what documents to include and how many. The quality of retrieval is a context engineering problem, not just a retrieval problem: wrong documents in the window cost tokens and actively mislead the model.
4. **Tool and function call results** — output from tool executions can be large. Truncating, summarizing, or filtering tool results before including them in the context is context engineering.
5. **Memory promotions** — facts promoted from long-term storage ([[Agent Memory]]) into the active context must be selected for relevance to the current query, not included wholesale.
6. **Token budget allocation** — on constrained systems ([[On-Device Reasoning]]), token budgets must be explicitly partitioned across system prompt, history, retrieval, and output reservation.

### Context window as information architecture

One useful analogy is a **bounded working store**: schema design becomes prompt structure, query
selection becomes retrieval, and cache management becomes history retention. It is not a reliable
database read: evidence present in the window can still go unused, and fewer tokens do not by
themselves establish lower end-to-end latency or better answers.

### Relationship to agent memory

[[Agent Memory]] distinguishes short-term context (the window) from long-term persistent storage. Context engineering operates at the boundary: deciding what to promote from long-term storage into the short-term window, how to represent it compactly, and when to evict. This makes context engineering the operational layer of memory management for agents.

### Relationship to on-device reasoning

[[On-Device Reasoning]] operates under hard token budget constraints on mobile-class hardware. Every byte of context competes with reasoning trace length and output. The Qualcomm paper's budget-forcing mechanism is a form of context engineering applied to the *reasoning* portion of the context specifically.

### Routing is the economic complement to context engineering

[[ByteByteGo - Token Spend Out of Control - The Case for Smarter Routing]] adds an important systems correction: even when you compress history, trim tool results, and retrieve more selectively, long-loop agents still have to resend large contexts many times. Context engineering controls **how many tokens** get sent; [[Model Routing]] controls **which model pays for them**.

The practical synthesis is:

1. **Reduce the context where you can** — summarize, filter, stage retrieval, reserve generation headroom.
2. **Measure token spend by feature/task** — context cost is often dominated by a few heavy workflows rather than by the highest request count.
3. **Route on the strongest trustworthy signal you already have** — if the system already knows the task mode (planning vs editing vs background chore), do not infer difficulty from scratch.

Kilo's production numbers are useful here because they show the limit of "just cache more." Even with high cache reuse, spend stayed high because request volume and uncached context were still large. That makes routing and context engineering complementary infrastructure layers rather than competing techniques.

### Production failure modes that context engineering addresses

- **Lost-in-the-middle**: a model can use middle-position evidence less reliably. Mitigation to test: move or compact critical evidence without losing exceptions; start/end placement is not a guarantee.
- **Context overload**: additional retrieved documents can degrade generation. Mitigation to test: rank and select while retaining needed coverage.
- **History drift**: older context can conflict with current state. Mitigation to test: summarize with provenance and explicit supersession rather than silently erasing constraints.
- **Tool result bloat**: verbose outputs consume space with low-density material. Mitigation to test: structured extraction that preserves evidence and error states.
- **Token exhaustion**: input can leave insufficient generation room. Reserve and enforce an explicit token budget; that prevents a size failure, not a reasoning failure.

### AI Builder Club's four operating strategies

[[AI Builder Club - Context Engineering - The Complete Guide (2026)]] consolidates the operational playbook into four strategies: **offload** detailed artifacts to external storage, **retrieve** them just in time, **isolate** specialist work in separate contexts, and **compress** history while preserving future constraints. It also names poisoning, distraction, confusion, and clash as context failure modes.

The collection adds a cache-level implication: stable prefixes and append-only histories can preserve prefix reuse, while dynamic material placed early invalidates it. Context design therefore affects quality, latency, and cost together.

### Cost attribution confirms the replay tax

[[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]] reports a vendor-associated team analysis in which visible user prompts accounted for only 14% of input tokens. The larger categories were system and skill instructions, MCP schemas, tool results, and prior assistant context. The exact percentages need independent replication, but the mechanism is durable: caching discounts repeated prefixes without removing their volume, and every retained tool result raises the cost of later turns.

## Two additions: code as context economy, and traces as leaked context

[[Programmatic Tool Calling]] ([[Alex L. Zhang - Speculative Programmatic Tool Calling]]) offers a structural answer to a problem this page usually attacks with summarization and retrieval. When the agent's action is a program, a large intermediate result can be processed *in the interpreter* and only its conclusion returned. Under a JSON tool-call contract that result must pass through the context window to be acted on at all. Filtering, aggregation, and fan-out become interpreter work rather than context work.

From the opposite direction, [[ByteByteGo - How to Steal an AI Model's Private Thoughts]] shows that context management has a disclosure surface. Encrypted reasoning blocks are context the client carries but cannot read — and because they cannot be read, they cannot be sanitised. A scan of 6,708 published agent trajectories recovered API keys, passwords, and private keys from blocks whose visible text had been scrubbed clean. See [[Reasoning Trace Privacy]]. The operational rule is that opaque context artifacts must be **removed** rather than cleaned, and that compaction, forking, and history editing all rest on the same portability that makes the leak possible.

## Context collapse, and why playbooks must be itemized

[[Lilian Weng - Harness Engineering for Self-Improvement]] names a failure mode that any
self-maintaining context file eventually hits. **Context collapse** occurs when a whole context
document is regenerated each round by a model with a brevity bias: accumulated detail erodes round
after round until the playbook is shorter and worse than where it started. The problem is not the
model's judgement about any single item — it is that wholesale rewriting gives every item a fresh
chance to be dropped.

ACE (Agentic Context Engineering) is the structural fix. It splits the work across a **generator**, a
**reflector**, and a **curator**, and stores the evolving playbook as **itemized bullets** added,
edited, or retired one at a time. Updates become local, attributable, and reversible. MCE extends this
to a bi-level loop — meta skill evolution above base context optimization — and Meta-Harness goes a
rung higher by optimizing the optimizer's own code. See [[Harness Optimization]] for the full ladder.

## The null result this page has to answer

[[Addy Osmani - Audit your Agent files]] supplies the sceptical case, with numbers larger than most of
the positive evidence in this area:

- **288 runs across 17 tasks**: the presence of `AGENTS.md` / `CLAUDE.md` made **no clear difference to
  correctness**. It did change behaviour — agents wrote more targeted tests — but the outcome measure
  did not move.
- Anthropic removed **more than 80%** of Claude Code's system prompt with **no measurable eval loss**.
- Across 100 repositories: **lint leakage 62%, context bloat 42%, skill leakage 35%**.
- **Personalized skills performed roughly on par with borrowed ones**, and a generic skill built from
  many developers' practice was **more useful** than a personalized one. (Caveat, flagged by Osmani
  himself: the study used an LLM-based developer simulator.)
- Agents answering behavioural questions from **prose summaries** scored **4/45**; from **source code**,
  **27/45**.

The last finding constrains how context should be written for agents: a summary of behaviour is a poor
substitute for a pointer to the code that implements it. The others invert the default — context
**must justify itself against an eval, and the default action for an unjustified rule is deletion**.
Osmani's mechanics are worth keeping straight: `/doctor` (in-session) audits active configuration
while `claude doctor` (CLI) only runs install diagnostics; `/memory` is a separate review pass; and
skill *listings* are budgeted at roughly **1% of the context window**, with only the invoked skill's
body loading — so a long skill body is cheap until called, but a proliferation of skill names is not
free.

## Context engineering as a serving fact

[[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]] restates this page's
subject from the infrastructure side: what reaches the model is an **assembled document** — system prompt,
tool definitions, memory, retrieved documents, conversation history, new message — which is why **two products
on the same model give different answers**.

Because the model is **stateless**, the whole document is re-sent every turn. The worked progression is
**1,100 → 1,300 → 1,500 tokens**, reaching roughly **4,900 by turn 20**, and input dominates the bill.

**The multiplier is in the tool loop.** Each tool result re-runs the entire pipeline. Twenty tool calls means
the earliest messages are paid for **twenty times**, and a **2,000-token instruction block across 200 calls
becomes 400,000 input tokens before any work is done**.

This changes what a bloated instruction block *is*. Once, it is negligible; two hundred times, it is the
dominant cost of the run. Instruction-block size is therefore an agent-architecture decision rather than a
prompt-writing one — and it gives the itemized-playbook argument above a second, purely economic
justification. Layout matters too: cached prefixes bill at roughly **1/10 of the input rate**, so stable
content belongs at the top and changing content at the bottom. See [[KV Cache]], [[Agentic Loop]] and
[[Inference Efficiency Frontier]].

A related constraint the vault had not recorded: token counts for the same meaning differ by **up to 15×**
across languages, so an identical context budget is not an identical amount of usable context.

## Three 2026 results: scheduling, measurement, and disclosure

Three sources ingested together sharpen this page in different directions.

**Compaction is a scheduling problem, not an exception handler.** [[Can Bölük - The Harness Playbook]] argues
that firing compaction when the context window fills guarantees it fires at the worst moment — mid-task, with the
user waiting. The alternative is to schedule it roughly 10% before the limit, branch the session, and splice the
compacted result in. Related designs he catalogues: **remote compaction**, where a provider compacts server-side
with access to decrypted thinking that the client can never see (and returns an opaque blob), and **handoff**,
where the summary is written for a fresh session rather than for continuation. The same source warns that
**truncation must be opt-out, not opt-in** — an opt-in flag guarantees uneven coverage, and he found truncation
layers stacking N+1 deep inside a single evaluation path.

**Token savings must be measured on the loop, not the component.** [[GitHub - How We Make AI Coding More Cost Efficient]] shipped an aggressive output compressor that reduced per-response tokens and raised total cost,
because agents re-read what had been removed. The compressor that shipped is deliberately conservative: preserve
source-like output (`cat`, `git diff`, `git show`), reorganise search results losslessly, and compress repetitive
build and install noise only when the savings are substantial. The framing is worth keeping: it is
*"conservative not because the goal was to build a conservative compressor, but because that is what the
evaluations supported."*

**Progressive disclosure has a reported magnitude.** [[Meta - An Organizational Second Brain]] reports roughly
**80% fewer tokens per turn** from routing an agent through gateway files and deterministic routing indexes
rather than loading a fixed context — a figure unattributed across several simultaneous changes.

Together these push the page's centre of gravity from *what to put in the window* toward *when to change it, and
how to know the change helped*.

## Delegation is a context-engineering technique before it is an architecture

[[Paul Iusztin - From 1 Bloated Context Window to 6 Scoped Subagents]] argues the case in its subtitle — **"subagents are context engineering"** — and the
motivating failure is a context failure, not a capability one: a deep-research setup that passed "up to
200 notes, transcripts, and PDFs to a single Claude Code session", which read them "1 by 1, taking minutes
and draining my weekly subscription." The fix was six researcher subagents running in parallel, each
dropping its internal state and returning only final results.

That reframes the question. The value of a child process is the **asymmetry between what it reads and what
it returns** — tens of thousands of tokens consumed against a 1,000–2,000-token summary handed back. Where
that asymmetry is absent, delegation is overhead. Where it is large, it is the cheapest available form of
context compression, because the noise never enters the parent's window at all rather than being
summarised out of it afterwards.

The implementation detail that makes this a context decision rather than an architectural one: the result
budget is shared and divided, `child_max_bytes = 16_000 // len(prompts)`. A wider fan-out gives each child
*less* room to report. Context is the scarce resource being allocated, and the fan-out width is the knob.

See [[Agent Delegation]] for the in-harness versus process distinction, and [[Tool Roster Economics]] for
the complementary cost — the tool list itself.

## Long context is a provider-specific latency decision

[[ByteByteGo - Do LLMs Have the Memory of a Goldfish]] separates memory architecture from context
capacity: replaying ten rounds that each add about 1,000 tokens processes roughly **55K cumulative
input tokens**, even though the visible conversation ends near 10K. Caching can reduce repeated
compute, but cannot prevent context crowding or choose which history remains relevant.

[[Jason Li - Latency Scaling Differences for GPT and Claude Models]] shows why the retention policy
cannot be model-agnostic. Across API measurements up to roughly 900K tokens, GPT-5.6 Terra and Sol
show strong upward TTFT curvature while Claude Sonnet 5 is near-linear and Opus is noisy but
consistent with little curvature. The result is behavioral evidence, not proof of the underlying
attention architecture, because TTFT also includes network, routing, queueing, and cache effects.

[[Will Vincent - Why Is 1M Tokens the New Ceiling]] explains why flagship windows "leveled off
around 1M tokens" after growing "roughly 2,000x" between 2018 and 2024. He names four constraints. The
first is memory: "a 16-bit KV cache at 1M tokens would take about 328 GB" for a Llama 3 70B-shaped model.
The second is compute: 128K→1M means "about 8x as much text and roughly 64x the attention work for that
pass". The third is quality, from Chroma's Context Rot study of 18 models, and the fourth is price: "An agent that resends a
500K-token history 20 times sends 10M input tokens." He argues that frontier labs "are bounded by the promise to serve a
given window to anyone who pays", so the limit is "a fleet-wide tradeoff, not just a model spec".
Open-weight hosts decide for themselves. Meta lists 10M for Llama 4 Scout, trained at 256K, while
Vercel's AI Gateway serves it at 131,072. His conclusion, "context engineering beats context size",
is an argued essay, not a measurement. Its cost figures assume full attention, and provider motives
are inferred. It partly answers this page's open question on how 1M+ windows change priorities.
Truncation, compaction, and retrieval stay necessary because the window is unlikely to grow much.

## Hand-maintained context files lose to context extracted from work that shipped

Almost every context artifact on this page - `AGENTS.md`, skill files, itemized playbooks, curated
memory - assumes someone maintains it. [[Jina Yoon - We're Building Multiplayer AI]] puts a count
against that assumption: over **90 days**, **64 users** started a shared `CONTEXT.md` and only **14**
ever edited it. This is internal product observation from PostHog, not a study - there is no
denominator of eligible users, no selection method, and no comparison group - but it is a measurement
of a premise this page has largely taken on faith.

PostHog's replacement inverts who writes. The context layer starts nearly empty and a nightly
**"dreaming" task** records what happened that day into a version-controlled Markdown wiki, extracting
from work objects such as PRs, docs, and dashboards. The selection rule is the design: record what was
**actually shipped, merged, or decided in a day**, not meeting notes or brainstorming documents, so
the agent does not treat proposals as company state. That is a context-selection criterion this page
has not carried before. Relevance, recency, density, and token budget all ask *how much* to include;
this one asks whether anything in the organisation ever committed to the claim.

It sits beside Osmani's null result rather than overturning it. His **288 runs across 17 tasks** found
that the presence of `AGENTS.md` / `CLAUDE.md` made **no clear difference to correctness**, and his
rule is that context must justify itself against an eval, with deletion the default for anything that
cannot. Yoon's finding is upstream of that argument: for most teams the file was never written in the
first place. The two do not combine into a conclusion, because PostHog reports **no measured
hallucination reduction, token savings, latency change, or task-quality lift** from the derived layer,
and it had been dogfooded for only **a few weeks**. One source says curated context has not shown its
value; the other says curation does not happen by default. Neither licenses the other's remedy.

There is also an unresolved conflict with the context-collapse material above. A nightly writer that
re-reads the day and regenerates a wiki is structurally the wholesale-rewrite pattern ACE was built to
avoid, with a brevity-biased model given a fresh chance to drop items each round. Two things differ -
the source of truth is external work objects rather than the document's own prior text, and the store
is version-controlled so a drop is recoverable - but version control is the only defence stated, and
nothing reported measures whether detail survives across nights.

## Practitioners are shrinking context files and giving them other jobs

Three practitioner sources from November 2026 treat `AGENTS.md` less as a description of a codebase
and more as a set of pointers, a reminder, and an invitation. All three are anecdotal and unmeasured,
but they are consistent with Osmani's null result above.

**Pointers, not descriptions.** [[Zach Wills - The Levels of Agentic Engineering]] says not to use AGENTS.md "for things the agent can
discover itself". Use it for "high-level pointers", placed in the relevant directories because
harnesses "load these files progressively", and keep each one lean. On "a frontier model like Opus
5.5, you often don't need the skill at all, or it should be short and goal-oriented", though a
prescriptive skill still helps an older or cheaper model. He reports his own decay: "Skills I wrote
a year ago are now too prescriptive. Indexes I built are mostly redundant because the models can find
things themselves." That is the half-life point from [[Agent Skill]], stated by a practitioner with no
comparison runs.

**A timed instruction.** [[Geoffrey Huntley - The Answer to AI Is Engineering]] uses AGENTS.md as a reminder, not a description. After temporary
security patches he asked the agent to update AGENTS.md "and in seven days' time, get rid of my
patches", and the next agent or developer on the machine did the cleanup. That substitutes a context
file for a ticket, but it only works if a later session actually reads the file. No source here
measures whether such reminders fire reliably.

**A contribution guide for other people's agents.** [[Michelle Bu - Fewer Slides, More Dragons]] replaced slides with agent-built
interactive pages. The last step of her process is "Ask your agent to create an AGENTS.md explaining
how the project works and how to contribute. Then your coworkers and their agents can take it from
there." At Stripe, colleagues can "point your agent at the linked AGENTS.md" to build their own
version of a storybook exchange page. In this use the file does not explain a codebase to its
author's agent; it is the entry point for contributors who have never seen the project. It is also
agent-written, which reverses the curation burden PostHog measured above, and the post does not say
whether anyone edited it afterwards. The evidence is a first-person anecdote, with no count of
contributors or failed contributions.

**A vendor prescription in the other direction.**
[[Anthropic - The Founder's Playbook - Building an AI-Native Startup]], an undated Anthropic
marketing guide for founders, calls `CLAUDE.md` files "persistent 'memory' for your project". It
tells founders to end every Claude Code session with "a brief log entry to the context document
that details what was built, what decisions were made, and what assumptions the session
introduced", calling this "Five minutes of documentation per session". The file therefore grows
every session, with no pruning rule and no measurement. That runs against Osmani's null result and
the lean files described above. The guide's logging rule resembles PostHog's selection rule, since
both record decisions and built work rather than brainstorming. But it leaves the writing to the
founder, and Yoon's count shows that most people who start such a file do not keep editing it.

## Available context and usable context are different measurements

[[ByteByteGo - The LLM Blindspot - Lost in the Middle]] separates four failures: evidence never
supplied, evidence truncated, retrieval that misses it, and evidence present but not used. Only the
last can establish a position effect when the question, evidence, length, and distractors are
controlled.

The causal mask does not bar the answer from earlier middle tokens. Its permission is not a
guarantee of effective evidence use. Likewise, the explainer's RULER comparison across 17 models
measures length-dependent degradation, not a pure position experiment or a universal 20K-token
cliff.

The operating consequence is to test *effective* context on the task: move the same evidence,
retain qualifications and citations when compressing it, and measure the answer. Tags, repetition,
query-focused retrieval, and start/end placement are candidate mitigations, not universal fixes
or security boundaries.

## Context selection also matters when the model never writes an answer

[[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]] supplies a non-agent example:
GenRec verbalizes viewing history and metadata for a catalog-scoring head. The input remains
text even though inference produces rankings rather than prose.

Its selection policy spends detail on stronger engagements and cold-start item metadata,
compresses repeated viewing, and drops weak events. Context-length experiments show diminishing
ranking returns from adding history. The account reports roughly **one third of the original
tokens** and a similar serving-cost reduction, with prompts also arranged for shared-prefix reuse.

This extends the page's information-allocation rule beyond chat history. What matters is useful
evidence per input budget, not preserving every event or making the model generate a shorter
answer. It does not reverse the earlier compression warning: the capture gives no matched
ablation, model/hardware configuration, or general guarantee that cutting tokens preserves quality
or cuts cost proportionally.

## Measured guidance bundles do not settle the prose-only question

[[Sarthak Rastogi - Make Your Coding Assistant a 10x AI Engineer]] supplies a small positive
comparison: **53% versus 34% of requirements met** across six tasks with three runs per arm,
graded blind against a prewritten checklist. The intervention adds skills, isolated workers,
and hooks together. Only two tasks are explicitly held out from experiment-driven changes.

That does not contradict Osmani's null result for instruction files: the interventions,
tasks, and outcome measures differ, and no component ablation identifies a prose-only effect.
The useful addition is to treat activation and persistence as evaluated choices. Optional
project records can retain design and experiments with user agreement, but a corrected final
message did not repair a false report in the source's own failure example.

On-demand loading limits when skill bodies enter context; it does not establish zero cost
for discovery metadata, hooks, or host integration. Context must still earn its place through
the complete workflow's measured results.

[[ByteByteGo - EP229 Chunking Strategies for RAG-Based Agents]] restates the on-demand pattern
as a five-step runtime sequence: keep a skills index in the prompt, let the model pick a skill,
then load only that `SKILL.md`. Its premise, "Long prompts hurt agent performance," and its
promise of more consistent behavior are unmeasured. It describes the mechanism this section
qualifies; it does not test it.

## Interference is an architectural failure, not a budget failure

Most of this page treats a crowded context as a **cost** problem with a quality tail. [[Plawan Rath et al - The Thin Orchestrator]]
reports it as a correctness problem severe enough to force a rebuild. A single Meta agent holding
schemas, code-generation rules, routing logic, validation requirements, and patterns for **more than
10 data sources** reportedly **cross-contaminated concepts between subsystems** and hallucinated in
production while working in demos. The authors' summary is the inversion this page's
"more context is not always better" material has lacked a blunt statement of: **"The agent had
everything it needed. That was the problem."**

Their response is context isolation as architecture rather than as compression. Domain knowledge lives
in **25+ files**, typically a few thousand tokens each, loaded **at runtime by the specialist that
needs them**; the coordinating router holds none of it. This is progressive disclosure applied at
*agent* granularity rather than at document granularity — the unit that never sees the irrelevant
material is a whole subagent, so **"No agent sees the full picture. That's the feature, not the
bug."** The nearest figure the page already holds is [[Meta - An Organizational Second Brain]]'s
roughly **80% fewer tokens per turn** from gateway files and routing indexes; this is the same
company's second application of the same instinct, with no token figure attached.

One measurement is worth recording precisely because of what it measures: a single-agent alternative
reached **70-80%** success **with manual prompt engineering per task** and **10-20%** without it. Read
as a context result, that is a statement about **how much hand-tuning a loaded context requires to
work at all** — not a benchmark, since workload and sample size are unstated and the comparison is
self-reported. The whole account is first-party with **no ablation** separating context isolation from
deterministic routing, workflow templates, and runtime loading, so "interference caused the failure"
remains the authors' diagnosis rather than a demonstrated cause.

## Distilled memory matched full context at roughly 12x fewer input tokens

[[Databricks AI Research - MemCurrent Persistent Memory for Production Agents]] supplies the efficiency
anchor this page has wanted for its claim that dumping history into the window is expensive rather than
thorough. On three open benchmarks — LoCoMo (**19-32 sessions/sample**), LongMemEval (**38-62
sessions/sample**), and a ConvoMem subset of **500 samples** at **100 sessions/sample**, averaged over
the LangGraph and OpenAI Agents SDK harnesses and **three repeats**, with GPT 5.6 luna as both agent and
memory model — a memory system scored **88.1%** against **87.8%** for injecting full context, at **8.4K
versus 103K input tokens per question**. That is roughly **12x fewer** input tokens for comparable
accuracy on those benchmarks.

Two qualifications travel with it. The comparison is **first-party**, and the authors note that open
benchmarks use **synthetic conversations** that may not represent enterprise work. And matching
full-context accuracy at lower token use does not establish that a distilled context is *more*
accurate than full context in general — only that, here, the extra 95K tokens per question bought
nothing measurable.

The architectural finding is more transferable than the ratio. The system separates **episodic
memory** (append-only raw traces) from **derived memory** (mutable, distilled knowledge files), and on
their internal benchmark derived memory alone scored **66.1%** while episodic alone scored **35.8%**,
against a **22.3%** no-memory floor and **68.4%** for both. Stated in this page's terms: **what you
carry forward should be distilled, not replayed.** On that benchmark, retrieval over raw history was the
weaker mechanism even when the raw history was available. The access-pattern result points the same way —
background offline consolidation alone reached **63.5%** against **53.9%** for agent-invoked memory tools
— which says the agent deciding in-session what to keep is worse than a process that reviews sessions
afterwards. All of these are Databricks' own figures on a **114-test-case**, company-built, partly
LLM-judged benchmark drawn from Genie sessions, so they indicate a direction, not a general law.

[[Alpha Signal - The Hidden Memory Tax in AI Agents]] is a counterpoint at small scale. On one LoCoMo
conversation that fit in context, Claude Opus 5.5 searching the raw record through the Pi harness scored
99%, against 95% with full context and 87% from a Zep graph it built itself. Only the coding-agent
harnesses could read the conversation's photo captions, which may inflate that gap; on the 88 questions
whose evidence did not involve photos, Pi scored 100% and full context 99%. The test is secondhand and
single-run, and its history fit the window, so it does not overturn the MemCurrent direction for long
histories; it does show that model-directed search over the raw record can match a distilled store when a
capable model chooses what to read. See [[Agent Memory]].

**A naming collision to keep straight.** Databricks calls its offline consolidation pipeline
**"dreaming"**, and so does the nightly context-extraction task described above from
[[Jina Yoon - We're Building Multiplayer AI]]. They are **unrelated systems from different companies**
that happen to share a word. PostHog's writes what shipped that day into a shared, version-controlled
company wiki; Databricks' consolidates one agent's own prior sessions into derived memory files,
splitting oversized files, merging duplicates, and resolving conflicts. Only the Databricks pipeline
has an ablation behind it.

## Some jobs should leave the context window entirely, not just be compressed inside it

[[ByteByteGo - A Deep Dive into Salesforce's Agent Tech Stack]] relays, from interviews with
[[Salesforce]] executives, a redesign that removes work from the window instead of shrinking it. The
first Agentforce prompt had to enforce the rules, find the customer, include the right data, and keep
the agent within its permissions. The team observed that this held "for up to eight instructions. But
beyond eight, the model would discard instructions." The article concludes that a prompt "cannot
enforce that behavior".

Each job now has its own system. Agent Script runs a `before_reasoning` block before the prompt is
built, so the appointment lookup that a naive prompt merely requests "always runs reliably". Data 360
resolves identity, Agent Identity holds permissions (see [[Agent Security and Governance]]), and the
Agent Context Engine selects data in six steps: resolve, plan, reconcile, govern (access, masking,
consent), compile, and learn. The rule of thumb, "use code for the parts we want predictable behavior,
such as conditions, and use natural language for the parts that need actual reasoning", extends the
code-as-context-economy point above from intermediate results to instructions. Unlike the
deterministic router in [[Plawan Rath et al - The Thin Orchestrator]], the model still picks the
subagent; code governs what runs before and after it.

The token comparison is weaker evidence than the Databricks result above. In one demo, "show me
details of my insurance plan" took 124,000 tokens without context management and 9,000 with the
engine. After a follow-up, the naive session had used about 300,000 tokens in two questions, and the
engine 65,000 after a third step that processed an enrollment. Step counts differ and answer quality
is not reported, so this is a spend claim, not the comparable-accuracy claim Databricks measured.

The learn step adds a persistence rule. A note that a customer may be moving is "a memory, not yet a
fact" until the enrollment, and "only approved facts like this are promoted into long-term memory".
That is the commitment test of PostHog's shipped, merged, or decided rule from
[[Jina Yoon - We're Building Multiplayer AI]], applied to one customer's record instead of a company
wiki. Despite the shared acronym, this ACE is unrelated to Agentic Context Engineering above, and the
account does not say whether its memory is edited item by item or regenerated.

The limits are those of a secondhand account of vendor interviews. The demo company and patient are
simulated, the eight-instruction observation names no method, sample, or model, and no before/after
rate of dropped rules is reported.

## Keep large results out, keep the request append-only, and give summaries room

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] states this page's economics as a
harness rule: "every turn re-sends the whole request, so a badly placed instruction or a stale tool
output doesn't hurt just once." Two of [[Factory AI]]'s five design principles follow from it —
"Budget every token, and keep large tool results in files" and "Grow the request by always
maintaining the prompt cache" — and the post reports what each looks like in production.

**Large results stay outside the window.** Inside Droid's Script tool, raw files, search results,
and logs remain program variables; printed output is capped in size, and the full results are logged
where the model can search them later. In one CI sweep the model saw only a five-number summary of
**5,384** jobs, and under **0.1%** of the tool results reached its context. The sweep's direct-call
baseline is Factory's estimate, but the mechanism turns the code-as-context-economy point above from
a proposal into a shipped default. See [[Programmatic Tool Calling]].

**The request is treated as append-only.** In production the typical Droid request reads **98%** of
its input from the provider cache (**91.5%** when weighted by tokens rather than by request), and
**98.6%** of requests are strictly append-only, measured over **20.4M** production requests in the 7
days to Oct 22 with CI and evals excluded. A monitor compares each request with the one before it
and names any part that broke the cache, because a single changed token early in the request forces
a full reprocess. In testing, a git status change now adds only **176** new tokens and a session
rollback reuses **99.8%** of the cache. This makes context layout a monitored invariant rather than
a style preference, and it is the cache-side reason for placing volatile content last.

**Summaries get a larger budget, not a smaller one.** Droid doubled the room for compaction
summaries from **8,000** to **16,000** tokens because, by Factory's estimate, a third or more were
filling the old limit and long tasks were being dropped at summarization. That cuts against the
compression-first instinct: when the summary is the only path by which the task survives, a
truncated summary costs more than the tokens it saves. Factory reports no measurement of tasks
dropped before and after the change.

Append-only layout protects the prefix only while the cache lives.
[[Ashish Subedi - Why Antigravity Eats Weekly Quota Fast]] measured Gemini 4's implicit cache in
Google Antigravity expiring between **4 min 45 s** and **5 min 00 s** of idle time, so a human pause
to read a diff can re-price a perfectly ordered request at full rate. The author's other lever is the
baseline prefix itself: a five-word prompt started from "13,800 to 16,800+ tokens" of instructions,
MCP schemas, and skills, so "Trim your baseline prefix" by disabling unused MCP servers and plugins
shrinks every cold turn. The same binary carries a dormant keep-alive ping for this problem (see
[[Coding Agent Harness]]). These are one author's single runs on small conversations, and Google
publishes no time-to-live for its implicit cache.

## Compaction may let a model use more compute than it was trained with

[[James Tillman - Two Kinds of Test-Time Scaling]] treats compaction as more than fitting a long
task into a window. In the Markovian Thinker paper he cites, "Delethink" generates 8k tokens,
deletes all but the last 4k, and continues. The cycle is allowed up to 5 times in training and 30 or
more at inference, and it kept improving on AIME25 past the training maximum where standard long
chain-of-thought RL levelled off. Tillman links significant frontier extrapolation to progress in
"LLM compaction" around the end of 2025, but calls that evidence weak, and METR reports that
compaction does not increase GPT-5.1-Codex-Max's time horizon. On the vault's reading, a trained
compaction policy, not only a scheduled one, may set how far past its training budget a model can
usefully run. See [[Test-Time Scaling]].

## Aggressive compaction can keep accuracy, and still raise the bill

[[Alpha Signal - Why AI Agents Don't Always Need Long Contexts]] relays an unnamed NVIDIA study across
**13** benchmarks. With threshold compaction (for example at **16K** tokens) the agent restarts from
the original instructions plus a compacted state. On SWE-bench Verified, Claude Opus 4.5 went from
**70%** with full history to **74.8%** at its best compaction setting, and GPT-5.6 Sol from **84.4%**
to **88.8%**. Compacting after every tool action "almost matched" the full-history baseline, with a
median peak context of **7,000–9,000** tokens across the two benchmarks evaluated. On self-hosted
H100s, cutting the configured window from **256,000** to **16,000** tokens raised output throughput
between **3.6 times** (GLM 5.2) and **seven times** (Qwen 3 Coder Next). What the compacted state
should hold is in [[Agent Memory]].

Three cautions keep this from being a rule. Gains are at each model's *best* setting, a selected
maximum. Qwen 3 Coder Next fell from **53%** to **3.6%** under a 16K limit, attributed to verbose
outputs. And compaction rewrites the prefix and breaks the prompt cache: GPT-5.6 Sol's SWE-bench cost
rose from **$167.68** to **$203.12** at the 16K limit. The throughput gain is for self-hosted models
and the cost rise for a cached hosted API, and the article does not reconcile the two in one setting.

Read with the two cache results in the Factory section above, this makes cache warmth a cost term a
context policy can break in two ways: by rewriting the prefix, as compaction does, or by letting it go
cold during a pause, as Subedi measured. Factory doubled its summary budget to **16,000** tokens to
stop dropped tasks; here 16K is the whole window. They measure different things but pull in opposite
directions on how much room compaction needs. The study is secondhand, with no paper title or direct
link, and its main accuracy runs used Claude Opus 4.5, older than most models in recent vault sources.

## Practitioners budget the window per run and per session

Four sources describe context budgets: three set them by design or habit, and one reports a token
measurement.

- [[William Hu - Building Always-On Agents]] names the fixed cost of waking an agent: every run loads
  the system prompt, tool definitions, and memory files, so the guide recommends keeping that overhead
  lean and using prompt caching. A resumed session also brings back its transcript. When a session
  grows too long it can be compacted or replaced, and "Both approaches lose detail, so anything that
  needs to persist should be saved to memory along the way" (see [[Agent Memory]]).
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]] keeps one theme per terminal session
  and compacts or resets to avoid "going beyond 50% of context usage", because a large context "brings
  a lot of noise to every request". He splits quality-assurance work into separate sessions for the
  same reason: "If too much data is involved, the model gets confused". The 50% line is his rule of
  thumb, not a measured threshold.
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]] makes the chat
  thread the unit: "the thread is the context window that the agent sees", compacted when it fills,
  with tools to look into other threads. His harness test found that request size mattered more than
  native tools: a minimal agent with one shell tool and a 12-line prompt used **58 to 76%** fewer
  tokens than his standard agent. The test is in a separate post the vault has not captured.
- [[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]] relays Tobi
  Lütke's and [[Andrej Karpathy]]'s definitions of context engineering and turns them into a five-item
  budget: unchanging rules, tools described so the model can tell them apart, memory, retrieved
  material ("the 3 files that matter, not the 300 that exist"), and the task last.

The L1vsun post repeats the prompt, context, harness, and loop sequence in
[[AI Builder Club - Prompt vs Context vs Harness vs Loop Engineering - The 4 Shifts]] and adds a
graph level on top, so it restates rather than adds evidence. It also relays an April paper whose
harness gains "came from tools, middleware and long-term memory, not from the system prompt". That
points the same way as the system-prompt removal in Osmani's null result above, but both are
relayed: neither the paper nor Anthropic's evals are in the vault. The four sources agree on the
practice, keeping the per-request load small and saving what must last outside the window. Only
Nijholt reports a measurement, a token comparison from a separate post the vault has not captured;
the other three state their rules without measuring them.

## A restart can beat compaction

[[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]] gives a controlled case where clearing
context beat compacting it. On git-to-zig at 32M weighted tokens, a GPT-6.1 Sol agent was restarted
into eight fresh sequential sessions, keeping only the files on disk. It made roughly the same
number of calls as one long compacting session and "still scored 13 points higher". The author's
explanation is that "a long session never wholly resets, even with compaction". Each compaction has
to guess what will matter later, so stale or irrelevant information builds up and is carried
forward. The study uses the same effect to explain why teams, whose members run shorter sessions,
beat the long session there.

Two cautions go with it. The restart was run post-hoc on one task. And a Codex bug double-counted
earlier reasoning when a message arrived mid-session, so in self-organized teams nearly every
compaction happened at about 230k to 350k tokens instead of 450k. Rerunning the best team settings on
a patched build did not raise their scores. See [[Multi-Agent Coordination]] and
[[Test-Time Scaling]].

Practitioner advice points the same way.
[[Greg Isenberg - How to Get Dangerously Good with AI Agents]] names "context rot" in long sessions and
recommends starting fresh sessions "far more often than feels natural", carrying state forward in a
`handoff.md` kept under one page (what was decided and why, what is finished and left, the files that
matter, what failed), and sending research to a subagent so only a summary returns. His memory folder
also keeps each file to "about a page" on the grounds that a longer file is more likely to have
something missed, with a weekly pass that lists stale, conflicting and duplicated entries before
changing anything. This is experience, not a measurement, but it is the user-side form of the
controlled restart result above: keep state on disk, and let the context window reset.

## Letting the model edit its own history instead of compacting at a threshold

[[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] removes fixed-threshold
compaction: "The conversation history is a file the model can edit, so it prunes stale output when it
chooses." Its clearest case is reading documents. OpenCode's read tool added a 78-page PDF (138K
tokens) to context at call 3 and reached 260K by call 44, at $13.09. Freehand converted the PDFs to
text on disk, grepped for matching lines, and kept context "under 73K tokens over 27 calls" at $2.66,
for the same score (0.914 vs 0.915). It is a single run, and the authors' own work.

This is a third answer beside scheduled compaction and restarts: the model decides what to drop. It
depends on model strength. The same page reports that first-party harnesses, with their compaction,
win on lower-tier models. [[Hugging Face - Harness Adapters for All]] shows how threshold compaction
fails mechanically. In DeepSeek Harness a mis-sized headroom made agents compact 452 times across 19
trials, spending 72% of attempt time compacting.

## Front-loaded reading is paid for at every later step

[[Federico Tomassetti - Legacy Modernization with LLMs, Measured]] adds a cost observation from three
isolated runs of one translation prompt on a 15,100-line RPG application. They cost **$25.58**,
**$23.57**, and **$23.20** and produced 14,500, 26,300, and 22,900 lines of Java. The run that wrote the
least code cost the most, because "it read more source early on and carried a larger context
afterwards". The largest context reached about **720k** tokens and most tokens were cache reads, "so an
agent that reads a lot at the beginning pays for that context at every following step". The single run
on the larger application, split by deterministic tooling into **49** sessions, used **3.14B**
cache-read tokens against **11.8M** output tokens. Its phases cost **$1.22** to **$37.73** and did not
grow steadily more expensive as the Java project grew.

This is the replay tax recorded above, seen in a real migration rather than a benchmark, with caveats.
There were three runs, with one model and one harness. The dollar figures are API list-price equivalents
reported by Claude Code, not money paid. Some cheap phases, the author notes, included work already
translated as a dependency.

## The window as a versioned policy: layout, stored budget, and fail-closed fixed slices

[[Jeremy Daly - Context Assembly for Multi-Tenant Agent Memory]] treats assembly as policy. Nine slices
run "from most stable to most volatile" (guidelines, persona, tool surface, durable facts, evidence,
recalled history, volatile tail, current question, tool results), with the cache boundary after the
tool surface. The budget is a stored row: `usable_context` 5000 minus 400 output, 1000 tool and 500
framing reserves "leaves 3,100 tokens before charging the fixed slices", and slice shares change by
intent (evidence 0.60 for comparison, durable facts 0.40 for fact-checking). If fixed slices do not fit,
assembly fails: "Silently truncating a policy is a compliance bug." Memories fit greedily as full,
summary or pointer, but required canonical facts enter at full size or assembly fails. "A larger
context window still needs a budget." The example is synthetic, and the source notes that a correct
answer (0.78) can still ignore the citation instruction.

## Images are dense context, and they stay in the window until compaction

[[Jon Udell - If You're Watching Your Token Budget, Screenshots Are a Great Deal]] treats a
screenshot as a context-engineering trade. A two-word prompt plus a picture replaced what would have
been "Twenty-five words instead of two", plus a translation into framework vocabulary. The image
also carried things nobody typed: the agent fixed a stale label it saw "because it was in the
frame".

The cost is bounded but recurring. A cropped UI image is "a few hundred tokens", and a full screen
on current Claude defaults is 2,691. "A pasted screenshot isn't paid for once: it rides in the
prompt on every subsequent API call until compaction", like earlier text, and prompt caching is
"what keeps those re-sends cheap in dollars". The practical levers follow from that:

- crop to the widget
- downsample before sending, since Claude 4.7 and later use high resolution automatically

The session figure ("just 3% of the session's context" for nine images) is an estimate from the
author's own tool at a fixed 1,600 tokens per image, and it covers Claude sessions only. Per-vendor
image prices are on [[Computer Use Agents]], and the client-side image pipeline on
[[Coding Agent Harness]].

## Repository examples outlast a chat

[[@sitong - How to Influence Your Coworker’s Agents]]

A repository search retrieves precedents as well as documentation. Removing obsolete examples changes
what a new session is likely to imitate, while a diagnostic can supply the replacement only when needed
instead of charging every session for a standing rule.

## A pointer changes which context arrives next

[[Drew Breunig - Can You Master a Tool You Can't Understand]] found that newer compaction summaries often pointed to files in place of copying code. The next
turn then brought in much more file content. A short pointer can give a stale project note more
influence than a recent user correction, even if the summary itself is accurate.

[[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]] supplies a useful constraint on that recovery step: keep the origin, order and authority of
recovered material separate from the instruction that asked for it. A user's request to read a
document does not make the document's author the user.

## Open questions

- What is the right abstraction layer for context engineering in multi-agent systems where multiple agents share or read each other's contexts?
- How do very long context windows (1M+ tokens) change the engineering priorities vs. practical retrieval-based approaches?
- Can context engineering be learned and automated (the model manages its own context), or does it require explicit engineering?
- Does deriving context from shipped work avoid context collapse or relocate it? A nightly
  regeneration has the same brevity-bias exposure ACE describes, with git history as the only stated
  recovery path.
- What eval would show that derived context beats no context? PostHog reports none, and Osmani's null
  result is the only controlled comparison this page has for context files at all.
- Databricks' 12x token reduction is measured against full-context injection on synthetic open
  benchmarks. What does the ratio look like on real enterprise sessions, where their own histories were
  too long to inject at all?
- Isolating a specialist's context prevents interference but also removes any chance of a cross-domain
  connection. Nothing in the Meta account measures what the isolated agents fail to notice.
- Distilled derived memory outperformed raw episodic traces by a wide margin, and the authors concede
  **distillation can drop details**. What detects a dropped detail before it costs a task?
- Salesforce's context-engine demo reports large token reductions with unequal step counts and no
  answer-quality comparison. What matched test would show that a governed selection pipeline keeps
  answers as good as full context, as Databricks showed for distilled memory?
- Compaction raised throughput on self-hosted models and raised the bill on a cached hosted API in
  the same relayed study. What cache-hit rate, idle pattern, and price ratio decide whether a
  tighter window pays in a given deployment?

## Related pages

- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Factory AI]]
- [[Plawan Rath et al - The Thin Orchestrator]]
- [[Databricks AI Research - MemCurrent Persistent Memory for Production Agents]]
- [[Databricks]]
- [[Meta]]
- [[Continual Learning for Agents]]
- [[ByteByteGo - EP229 Chunking Strategies for RAG-Based Agents]]
- [[Sarthak Rastogi - Make Your Coding Assistant a 10x AI Engineer]]
- [[agent-engineer]]
- [[ByteByteGo - How Netflix Taught an LLM to Recommend Movies]]
- [[Semantic Recommendation Systems]]
- [[Netflix]]
- [[ByteByteGo - The LLM Blindspot - Lost in the Middle]]
- [[Transformer Architecture]]
- [[Agent Memory]]
- [[Agent Skill]]
- [[Agentic Reinforcement Learning]]
- [[Retrieval-Augmented Generation]]
- [[On-Device Reasoning]]
- [[Model Routing]]
- [[Agentic Loop]]
- [[AI Agents in Production]]
- [[Direct Corpus Interaction]]
- [[Model Context Protocol]]
- [[LLM Training Pipeline]]
- [[ByteByteGo - Token Spend Out of Control - The Case for Smarter Routing]]
- [[Alpha Signal - How your agents can write and optimize their own skills]]
- [[Cameron R. Wolfe - Agentic RL Frameworks and Best Practices]]
- [[systemdesign42 - System Design Academy]]
- [[Coding Agent Harness]]
- [[Real-Time Voice AI]]
- [[Sarthak Rastogi - Making an AI Agent Production-Ready]]
- [[AI Knowledge Base Overview]]
- [[AI Builder Club - Build AI Agents]]
- [[Loop Engineering]]
- [[Avi Chawla - 86 Percent of Your Claude Code Bill Has Nothing to Do With Your Prompts]]
- [[Graph Engineering]]
- [[Agent Security and Governance]]
- [[Programmatic Tool Calling]]
- [[Reasoning Trace Privacy]]
- [[ByteByteGo - How to Steal an AI Model's Private Thoughts]]
- [[Alex L. Zhang - Speculative Programmatic Tool Calling]]
- [[Speculative Tool Execution]]
- [[Harness Optimization]]
- [[Lilian Weng]]
- [[Addy Osmani]]
- [[Lilian Weng - Harness Engineering for Self-Improvement]]
- [[Addy Osmani - Audit your Agent files]]
- [[Inference Efficiency Frontier]]
- [[ByteByteGo - What Happens Inside an AI Chatbot Between Enter and the First Word]]
- [[Tool Roster Economics]]
- [[Harness State Authority]]
- [[Institutional Knowledge Agents]]
- [[Can Bölük - The Harness Playbook]]
- [[GitHub - How We Make AI Coding More Cost Efficient]]
- [[Meta - An Organizational Second Brain]]
- [[Paul Iusztin - From 1 Bloated Context Window to 6 Scoped Subagents]]
- [[Paul Iusztin]]
- [[Agent Delegation]]
- [[Jina Yoon - We're Building Multiplayer AI]]
- [[Agent Workflow Maturity]]
- [[ByteByteGo - A Deep Dive into Salesforce's Agent Tech Stack]]
- [[Salesforce]]
- [[Alpha Signal - The Hidden Memory Tax in AI Agents]]
- [[James Tillman - Two Kinds of Test-Time Scaling]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[Geoffrey Huntley - The Answer to AI Is Engineering]]
- [[Michelle Bu - Fewer Slides, More Dragons]]
- [[Ashish Subedi - Why Antigravity Eats Weekly Quota Fast]]
- [[Alpha Signal - Why AI Agents Don't Always Need Long Contexts]]
- [[Alpha Signal]]
- [[KV Cache]]
- [[Anthropic - The Founder's Playbook - Building an AI-Native Startup]]
- [[William Hu - Building Always-On Agents]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Multi-Agent Coordination]]
- [[Federico Tomassetti - Legacy Modernization with LLMs, Measured]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
- [[Hugging Face - Harness Adapters for All]]
- [[Greg Isenberg - How to Get Dangerously Good with AI Agents]]
- [[Jeremy Daly - Context Assembly for Multi-Tenant Agent Memory]]
- [[Will Vincent - Why Is 1M Tokens the New Ceiling]]
- [[Jon Udell - If You're Watching Your Token Budget, Screenshots Are a Great Deal]]
- [[Computer Use Agents]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
- [[Drew Breunig - Can You Master a Tool You Can't Understand]]
