---
type: concept
created: 2026-09-04
updated: 2026-12-18
tags:
  - concept
  - ai-agents
  - tool-use
  - cost
source_ids:
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-09-03-github-ai-coding-cost-efficient
  - src-2026-09-27-fd-agent-muse-compute-demand
  - src-2026-09-30-bytebytego-doordash-agent-gateway
  - src-2026-10-26-bytebytego-salesforce-agent-stack
  - src-2026-10-25-rastogi-agentcore-enterprise
  - src-2026-07-29-bytebytego-chatgpt-agent-loop-optimization
  - src-2026-10-28-bytebytego-uber-mcp-gateway
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-01-philipp-schmid-code-mode
  - src-2026-11-08-rastogi-agentcore-enterprise-part-2
  - src-2026-11-11-openrouter-mcp-cli-skills
  - src-2026-11-24-uber-agent-skill-evals
  - src-2026-12-08-zeng-freehand-bitter-lesson
  - src-2026-12-08-lance-martin-unhobbling-agent-harnesses
  - src-2026-12-16-splunk-token-meter
status: active
---

# Tool Roster Economics

## Definition

Tool roster economics is the study of what a harness pays for every tool it exposes to a model — in latency, in
tokens, in decoding constraints, and in the model's attention — and how to decide which capabilities deserve a
schema-defined tool versus a command behind a general execution surface.

## Why it matters

Tool count is usually treated as a feature list: more tools, more capability. Two independent 2026 sources
measured the cost side and found it larger and stranger than expected.

**Latency scales with the roster, and not only through prompt length.** A wall-clock experiment on one task
(`sol`), median of six fresh sessions, compared harnesses stripped to different rosters:

| Configuration | Median wall clock |
|---|---|
| omp, 5 essential tools | **36.6s** |
| Pi, default roster | 37.0s |
| Codex, default roster | 42.2s |

The experiment began as a complaint that omp was slower than Codex on wall clock, which the author expected to be
a "nothing-burger" and found to be true — **almost two times** slower. Cutting omp's roster to five tools is what
produced 36.6s. **The before/after on omp is the controlled result; the Pi and Codex figures are external
reference points at their own default rosters, not a roster sweep.**

The mechanism named for this is **constrained decoding**: every tool schema becomes part of the grammar the
sampler must satisfy, so the roster taxes generation itself, not merely the prompt. Description tokens are the
visible cost; the decoding constraint is the invisible one.

**Tokens spent per turn are measurable and worth single-digit percentages.** Four separate A/B experiments on an
AI-credit cost metric, from a production coding agent:

| Change | Effect on cost metric |
|---|---|
| Remove `view` line-number prefixes | **3.1%** reduction |
| Selective output compaction | **5.5%** reduction |
| Shortened task-tool prompt | **2.9%** reduction |
| Batched notification roundtrips | **2.3%** reduction |

The source is explicit that **these are not additive** — they overlap and interact, so the sum is not the
achievable total. That caveat is itself the finding most often lost when such numbers travel.

## Current synthesis

**The design rule: bounded operation sets get schemas, open-ended ones get a code surface.** Stated directly:
*"Bounded operation set: schema. Open-ended operation set: code surface."* A tool schema is a good fit when the
operations are few and enumerable. When they are not, the alternative is one execution tool plus a discoverable
CLI — the concrete proposal being a `dyn` command behind Bash, so an integration exposes zero additional tools
and its surface is discovered on demand rather than resident in every prompt.

[[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]] argues for the code surface but
against the discoverable-CLI half of that proposal. Given custom CLIs in `bash`, he writes, models "tend
to over-explore before acting, burning turns and tokens running `--help` across subcommands"; typed
interface definitions compiled into one JavaScript or Python tool "give the agent a contract upfront so it
can act immediately". Both designs keep one resident tool. They differ in where the interface lives:
discovered on demand from help text, or declared up front as type declarations compiled from the tool
schemas. The
"exploration tax" is an observation without a measurement, so it sharpens the open question below about
discovery overhead rather than answering it.

This resolves the tension the [[Model Context Protocol]] page carries. MCP's value is a shared integration
protocol; its cost is that every connected server's tools land in the roster. Roster economics says the protocol
is not the problem — **residency** is.

**Removing a tool's output can cost more than it saves.** The strongest cautionary result is the **local metric
trap**. An aggressive response compressor ("Rust Token Killer") shortened outputs and reduced per-response
tokens, but agents reopened files and re-ran commands to recover what had been removed: *"We saved tokens locally
and spent more globally."* The measured win came only after the policy became conservative — preserve
source-like output (`cat`, `git diff`, `git show`), reorganise search results losslessly, and compress only
repetitive build/install/test noise when savings are substantial. The honest framing of that outcome: the
compressor is *"conservative not because the goal was to build a conservative compressor, but because that is
what the evaluations supported."*

A useful corollary: **the recovery path doubles as the evaluation signal.** If the agent re-reads what you
compressed, the compression was wrong, and you can measure that without a human judging output quality.

**Formatting affordances outlive their consumers.** Line-number prefixes on `view` output existed to support an
edit tool that had since stopped needing them. Nothing depended on them; they had simply never been removed.
Deleting them was worth **~5% offline and ~3% online per user**. Roster economics is partly archaeology — the
cheapest wins are affordances whose consumer is gone.

**Tool schemas are model-facing protocols, so validate and correct.** Different model families emit malformed
calls in family-specific ways: one emits a `Grep` tool that does not exist in the roster; another sends an array
parameter as a delimited string. Rejecting these wastes a turn. The position taken is that the harness should
repair recoverable deviations rather than treat the schema as a contract the model is expected to honour
perfectly.

**Forcing a tool call is a three-tier decision, not a boolean.** The recommended policy: always add the soft
prompt (because a hard constraint applied by an inference server the caller did not choose is a surprise the
caller never opted into); set the native forcing flag only when it is free (one major provider's implementation
causes a conversation-wide cache miss); and escalate on non-compliance, because *"correctness wins over the cache
once persuasion has failed."*

**Roundtrips are a roster cost too.** Delivering two background results as separate notifications produced
**four model calls where one would do** — a 2.3% cost reduction from batching alone. The unit of waste is not
only the token but the turn.

**Prompt reductions need behavioural tests.** A meta-prompting loop halved a task-tool prompt and, in doing so,
rewrote cautious parallelism guidance into a hard scheduling policy that **serialised independent agents** — a
regression invisible offline and caught only in production, fixed by restoring one sentence. The durable lesson:
*"Prompt behavior needs tests. If a behavior is not tested, a shorter prompt can remove it without anyone
noticing."*

**Evidence is local to the workload.** A file-tool change that reduced cost in code review **increased** it in
the CLI agent. An earlier migration of code review onto shared file tools cut cost ~20%. The same change, the
same tools, opposite signs — so roster decisions do not transfer between products without re-measurement.

**None of this makes the model smarter.** The closing framing is worth preserving as the boundary of the whole
practice: *"None of these changes made the model smarter. They removed work the model never needed to do."*

## At fleet scale the execution surface is about a tenth of the bill; deliberation is the rest

Everything above measures a roster inside one turn - description tokens, decoding constraints,
roundtrips, compression that backfires. [[FD - Agent Muse Compute Demand]] supplies the other end of
the same ledger, and it reorders which of those savings matter. The caveat has to travel with every
figure: this is a **bottom-up scenario estimate** built on assumptions, not a measurement of anyone's
infrastructure, and the **100M DAU** premise is hypothetical.

Under those assumptions, the environment the tools run in is the small term. A concurrency chain of
100M DAU x **two active hours per day** / 24, x a **2.5x peak-to-average ratio**, plus **~20%
headroom** yields **~25M provisioned live VMs**. At a base case of **0.5 physical cores per live VM**
(a deliberately *less* efficient assumption than the **~0.23** implied by DeepSeek's DSec paper) that
is **12.5M physical cores**, or **~50K CPUs** at 256 cores each, estimated at **~$800M**; memory,
extrapolated from a single observed instance using **~3 GB** of an exposed 8 GB, gives **75 PB** at
**~$2B**. Those totals exclude networking, storage, orchestration, redundancy, facilities, cooling,
depreciation, and operations - and they still come to an estimated **~0.1 GW** for the entire
sandbox/VM layer against **~1-2 GW** of total average power.

The dominant term is the model calls the roster exists to trigger. FD derives energy per event from a
Microsoft study's median of **~0.31 Wh per normal query**, notes a long reasoning query at roughly
**15x the token count** using about **13x the energy** (**~4 Wh**), and widens that to an assumed
**5-10 Wh** per heavy reasoning-equivalent event. At **50 reasoning-equivalent events per DAU per
day** and 5 Wh each, that is **25 GWh/day**, or **~1.0 GW**. The quoted **3-4 GW** is a sensitivity
conclusion under higher reasoning demand, not a forecast.

The consequence for roster economics is a sorting rule, not a correction. This page's four A/B results
are measured and remain so; but under FD's assumed structure, demand tracks **reasoning-equivalent
events per user, not user count** - an agent that deliberates more per task raises compute demand
without acquiring a single new user. That splits the page's wins into two classes. Changes that remove
a *turn* - batching two notifications that produced **four model calls where one would do**, worth
**2.3%** - remove units of the dominant term. Changes that shorten what travels inside a turn, like
the **3.1%** from dropping `view` line-number prefixes, move tokens within an event that still
happens. Both are real; only the first compounds against the term FD estimates at roughly ten times
the sandbox layer.

Read that way, the local metric trap gets a second, structural reading. The Rust Token Killer saved
tokens per response and cost more overall because agents reopened files and re-ran commands - which is
to say it converted a cheap intra-turn saving into *additional reasoning-equivalent events*, the exact
currency FD's chain says dominates. None of this is measured end to end: no source here connects a
harness-level token saving to a watt-hour, and FD's per-event energy band is itself an assumption
stretched from one study.

## Catalogue size and resident roster size need not grow together

[[ByteByteGo - How DoorDash Built a Toolbox for AI Agents]] describes a shared gateway with
200+ servers while task-specific bundles and filters curate `tools/list`. That separates
organizational integration coverage from the tools resident in one agent's context, without
abandoning MCP.

The optimization has a distinct security boundary: hiding a tool from discovery is not proof that
it cannot be invoked. `tools/call` still rechecks authorization and applies the appropriate
downstream credential. Discovery overhead and task quality need measurement too; the source reports
adoption, not a controlled latency or token-saving result from bundle curation, and its more
dynamic discovery design remains planned work.

## A searchable tool index trades resident schemas for extra calls

Two new sources take the DoorDash move a step further: instead of a curated list, the agent holds a
search tool. [[ByteByteGo - A Deep Dive into Salesforce's Agent Tech Stack]] relays [[Salesforce]]'s
version, which starts from the residency cost this page measures: "When there are hundreds of tools,
they will consume a large share of the context with definitions the agent will rarely use." Its answer
is that "The Salesforce MCP Server works this way with just four tools". `discover` runs a semantic
search over APIs and skills, `describe` returns a skill's contract, and `dispatch` routes the call and
checks the user's access; the fourth tool is not named. In
[[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 1)]], AgentCore
Gateway offers semantic tool search "instead of loading hundreds of schemas into context", and its
policy engine filters `tools/list` per caller, "which also shrinks the prompt".

Both keep DoorDash's split between discovery and authority. Salesforce's `dispatch` checks access when
the call is made, and AgentCore's Cedar engine sits "in front of every tool call at the Gateway" and
sees arguments as well as tool names, so hiding a tool is again not the only check. The pattern also
extends this page's design rule: the code-surface proposal in [[Can Bölük - The Harness Playbook]]
puts an open-ended operation set behind one execution tool, while a search tool puts a large catalogue
of schema-defined operations behind one lookup and keeps each call schema-shaped once found.

Neither source measures the trade. The index removes resident definitions from every request, but
Salesforce's example request takes three calls (discover, describe, dispatch). By the sorting rule
above, that buys an intra-turn token saving with extra turns, the term
[[FD - Agent Muse Compute Demand]] estimates as dominant. AgentCore's promise of "Fewer tokens, and
less chance the model picks the wrong tool" is likewise unmeasured.

Rastogi adds the quality side: "these tool docstrings become prompts", so "a vague docstring is a bug",
and the instruction is to "Cover tool descriptions with evals." That is this page's behavioural-test
rule applied to tool descriptions; it names no tool-specific method and no cost, though its general
evaluation mode is to "run a fixed set of cases in CI, wait for traces to land, score, and fail the
pipeline below your thresholds". His scale reference is [[Uber]]'s MCP Gateway, at over 800 MCP servers
and more than 5,000 tools, with a registry, a proxy, and an AutoCrawler that generates definitions as
APIs change; the figures are Uber's, relayed secondhand.

The limits are a vendor design relayed through interviews and a practitioner who uses AgentCore at
work. Neither reports latency, tokens, or wrong-tool rates for search-based discovery against a
resident roster.

[[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 2)]] turns the Part 1
promises into configuration and adds the tool-side rules that make a large catalogue usable. Setting
`search_type = "SEMANTIC"` adds the built-in search tool: "With 200 tools it's how an agent finds the five
that matter without loading every schema into its context." The docstring rule becomes a template —
"**Docstrings are prompts**", so each one says "what comes back, what to do next, and what an empty result
means" — and tools return `{"error": ...}` instead of raising, because "A model can read an error and
recover." Per-user `tools/list` filtering in `ENFORCE` mode means "the prompt shrinks too." Part 2 also
moves the credential cost off the roster: agents hold zero tool credentials and the gateway role holds
them all, which "kills the N-agents-times-M-tools secrets problem." The repository still reports no
tokens, latency, or wrong-tool rates for search against a resident roster, so these remain design claims.

An earlier capture in the vault shows the same move at OpenAI.
[[ByteByteGo - How ChatGPT Optimizes its Agent Loop]] describes a harness that keeps core tools plus one
`tool_search` tool in the prompt and loads other definitions on demand, ranked by BM25, a lexical search.
Its stated lesson is to "use lexical search instead of embeddings for tool discovery", whereas
Salesforce's `discover` and AgentCore Gateway both search semantically.

## Discovery, response projection, and code processing reduce different context costs

[[ByteByteGo - How Uber Built a Gateway for AI Agents to Access Tools]] separates three
controls that a single tool-count metric would miss. Omni MCP discovers a server, then its
tools, then a full schema through `discover_server`, `discover_tools`, and `get_tool_schema`.
Response projection selects only needed result fields. Code Mode processes files with shell
tools instead of exposing every intermediate result to the model.

The first changes **resident definitions**, the second **returned content**, and the third
**where intermediate computation happens**. They can complement one another, but discovery
calls and code execution still have costs. Unlike the older secondhand Uber scale reference,
this capture supplies the mechanism; it supplies no measured latency, token, or task-quality
gain with which to price the trade.

There is a catalog-quality gate too: the AutoCrawler derives schemas from service contracts
and uses LLM-generated descriptions, but discoveries remain disabled until owners approve
them. A cheap description that steers the agent incorrectly is not an economic win. Discovery
review and invocation authorization are distinct controls, as in the earlier gateway cases.

## Deferred definitions have a cache cost that depends on where they land

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] adds a coding-harness case with
before-and-after token counts for the resident roster. Between Droid 0.170.0 and 0.250.0,
[[Factory AI]] cut the tool definitions sent up front from **11** to **2**, with rarely used tools
loaded on demand when the model needs them. Tool-definition tokens on the first request fell from
**15,798** to **8,528**, the largest part of a cut from **20,887** to **13,055** in total. The two
releases ran on different models with different tokenizers; measured in characters, the whole
request fell **35%**. This is the resident-schema saving the gateway sources above describe but do
not measure.

The new point is about placement. Providers cache requests by prefix, and tool definitions sit near
the top, so loading a tool mid-session by inserting it into the tool list invalidates everything
after it. Droid now appends newly discovered tools to the end of the request. In Factory's
illustration of a request of about **100,000** tokens, insertion meant **73,500** tokens processed
fresh and **28,000** reused; appending meant **1,500** fresh and **100,000** reused. A
before-and-after test on Azure reported all **26,400** tokens reused after a new tool loaded.
On-demand loading is therefore cheap only if it preserves the cached prefix. The Codex case in
[[Agentic Loop]] shows the same rule from the other direction: tool definitions serialized in a
different order on each request broke the prefix match.

Two limits apply. The extra-call side of on-demand loading is not reported, so this page's open
question about whether a search-first roster pays for its extra calls is still unanswered. The post
also shows tool descriptions as a tuning surface: making models choose Droid's Script tool required
rewriting the descriptions of the tools called inside it, alongside prompt and result-format
changes. See [[Programmatic Tool Calling]].

## A whole-task measurement of loaded, deferred, and CLI rosters

[[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]] prices one GitHub task three ways
on four models (medians of three runs). On Sonnet 5.5 every route answered correctly: the `gh` CLI
used **1,421** input tokens, a CLI-plus-skill route **3,315**, and the GitHub MCP server with its 46
default tools **59,417**, which is **42 times** the tokens and **17 times** the cost (**$127 against
$7.50 per 1,000 tasks**).

It also gives this page's oldest open question its first numbers. With all 46 tools deferred behind
OpenRouter's Tool Search, whole-task input went from **59,417 to 30,334** on Sonnet 5.5 and from
**116,282 to 25,544** on GPT-6 Luna (whose loaded figure "includes the 100-issue request" it chose to
make), barely moved on Gemini 3.8 Flash (**35,409 to 37,568**), and rose on Haiku 5.5 (**99,319 to
154,623**) because Haiku retried a malformed call three or four times. So whether a search-first
roster pays for its extra calls is model-dependent.

Results matter as much as definitions: one `get_latest_release` result of **42,182** characters added
about **20,400** tokens, more than all 46 definitions. Asking `list_issues` for three fields cut its
result from **8,336** to **714** characters, while a 4,000-character cap worked "only because of where
the fields happened to sit". This is the result-side control the Uber section above calls response
projection, now with a measurement. Prompt caching does not change the count: cached input "lowers
the price of those tokens but doesn't remove them". This is a vendor post selling Tool Search; the
authors "tested one server on one task".

## A first-party resident-roster count, and cost measured per skill invocation

[[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]] is Uber's own
account, and it adds a second resident-roster figure to OpenRouter's. "The default MCP install in an
LLM client" loaded every tool's full description into every call: "With more than 100 tools, those
definitions took 50,000 to 70,000 tokens before the user typed anything." That is the same order as
OpenRouter's **59,417**-token whole task through one server with **46** default tools, though Uber's
figure counts definitions alone for more than 100 tools and comes without a model, a task or a
method. Uber's response was Code Mode: repeated flows such as running a query, reading a Slack
message or searching remote code moved into scripts that call tools through its gateway, so the
agent "read only the parts of each result that it needed". Uber says the scripts improved success
rate, latency and cost for its most-used flows but gives no figures, and the token counts in its
Figure 14 are labelled estimates. The earlier secondhand gateway account above also gave no measured
gain, so Code Mode at Uber is now first-party but still unpriced.

The post's more useful contribution is a unit. Uber measures cost per skill invocation, the session
total just after a call minus the total just before it, summed per skill per day and divided by the
number of calls. The window includes the turns that follow and any other tool calls in it, so the
figure is an attribution rather than an isolated cost. With it Uber reports three levers on the
deliberation side of the ledger. Moving a tracing skill's work into a worker subagent on a cheaper
model cut its cost per invocation by **46%**, while a deployment skill showed no drop in its first
week. Running a script at load time took a search skill from four turns to three and cut its mean cost
by **32%**, the turn-removal effect this page asks about. And in the **20** highest-spend sessions,
notification turns were about a third of spend, so pull-request polling moved to a background agent
on a cheaper model. These are before-and-after comparisons on single skills, without quality
measures for the two cost cuts; the routing side is in [[Model Routing]].

A third resident-roster figure comes from a cost dashboard rather than a vendor benchmark.
[[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]] reports
"**83,907 tokens of tool definitions** were loaded into prompts and never called". Its Tools page
lists "Unused tool definitions, skills and MCP servers that never ran, and which tools return the
most output". That makes the roster-pruning decision a standing report rather than a one-off audit.
The figure is not comparable to Uber's "50,000 to 70,000 tokens" or OpenRouter's **59,417**. It is a
cumulative count over an unstated period on "one engineer's laptop, estimated at public list
prices", with no task or model given.

## One bash tool or general tools, and where a narrow tool still earns its place

Two sources from this ingest argue against preset narrow tools from different directions, and
disagree about whether any narrow tool should remain.

### One bash tool against a preset roster, in two single-run cases

[[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] tests the smallest
possible roster: one bash tool, with the model writing "the scripts and tools each task needs". Two of
its single-run case studies isolate what a preset roster costs.

- **GUI booking.** Codex with 20+ GUI tools spends calls on acting, capturing and viewing separately.
  That came to 430 calls, 76 minutes, 50.7M tokens and $57.45, and the booking failed. Freehand
  scripted clicks and screenshots in one bash call each: 316 GUI actions in 139 calls, $9.95, and the
  tickets were booked.
- **Timeouts.** mini-swe-agent's fixed 30-second timeout forced 334 polling steps ($70.77). Freehand
  set its own timeout and waited 24 minutes in one call ($2.28).

The cost here is not schema tokens but the call pattern a fixed tool imposes. Both cases are chosen
illustrations from the authors' own project page, not samples, and lower-tier models did better with
the presets.

### General tools over narrow ones, except where the tool is the boundary

[[Lance Martin - Unhobbling Agent Harnesses]] gives Anthropic's current tool-design rule. Narrow
tools help weaker models find an action, but "a narrow tool can become a ceiling because its author
decides in advance what it can do". The guidance is to "Give Claude general tools with simple
interfaces (e.g., shell or SQL)", "Avoid overlapping, single-purpose tools", and "Keep narrow tools
that enforce a boundary or that testing shows are useful". The example is Fermat's Last Theorem. A
shared SQL database replaced a messaging tool and the Prove2Me coordination platform, and the lead
agent designed its own tables. A 1,000-agent team reached 36,612 writes and 311,734 reads by hour
30. The authors report the later run used "one-third of the output tokens", but the comparison also
changed the model (an early Fable 5.2 against a model "roughly comparable to Claude Fable 5.1") and
started from "parts of the earlier proof", so the tool change is not isolated. The boundary
exception is the point of disagreement with Freehand's single-bash roster.

## Open questions

- **How much of the 36.6s vs 42.2s gap is roster size versus other harness differences?** The comparison is
  across different harnesses on one task, so roster is confounded with implementation.
- **Where is the floor?** Five tools was the stripped configuration tested; no curve of latency versus tool count
  is published, so the shape of the trade-off is unknown.
- **Does the code-surface approach move the cost rather than remove it?** A discoverable CLI still needs its
  help text read, and reading it consumes turns. No measurement of discovery overhead is offered. Schmid's
  claim that typed declarations avoid this "exploration tax" is likewise unmeasured.
- **Are the four A/B percentages stable over time?** They are measured on one product with one model mix; the
  sources give no re-measurement after model upgrades.
- **How do you test prompt behaviour cheaply?** The requirement is stated forcefully but no methodology,
  harness, or cost for behavioural prompt tests is described. Rastogi's AgentCore article describes a
  general CI evaluation gate but gives no cost.
- **Does removing a turn actually remove a reasoning-equivalent event?** Batching cut four model calls
  to one in one measured case, but nothing here tracks whether the deliberation reappears later in the
  loop rather than disappearing.
- **What is the exchange rate between a token saved in the harness and a watt-hour?** FD's **5-10 Wh**
  band is an assumption widened from one study's **~0.31 Wh** median, so the two ends of this ledger
  are not yet in the same units.
- **Does a search-first roster pay for its extra calls?** Salesforce's example needs discover, describe,
  and dispatch for one request, and neither it nor AgentCore reports tokens, latency, or wrong-tool
  rates against a resident roster. OpenRouter's single-task test answers yes for Sonnet 5.5 and
  GPT-6 Luna, slightly no for Gemini 3.8 Flash, and no for Haiku 5.5, where retries after deferral
  cost more than the resident roster; no wrong-tool rate or latency is reported.

## Related pages

- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Factory AI]]
- [[Programmatic Tool Calling]]
- [[KV Cache]]
- [[ByteByteGo - How Uber Built a Gateway for AI Agents to Access Tools]]
- [[ByteByteGo - How DoorDash Built a Toolbox for AI Agents]]
- [[DoorDash]]
- [[ByteByteGo - A Deep Dive into Salesforce's Agent Tech Stack]]
- [[Salesforce]]
- [[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 1)]]
- [[Sarthak Rastogi - How to Build an Enterprise AI Agent System with AgentCore (Part 2)]]
- [[Sarthak Rastogi]]
- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[Philipp Schmid]]
- [[Uber]]
- [[Agent Security and Governance]]
- [[Can Bölük - The Harness Playbook]]
- [[GitHub - How We Make AI Coding More Cost Efficient]]
- [[FD - Agent Muse Compute Demand]]
- [[Tool Use and Function Calling]]
- [[Model Context Protocol]]
- [[Coding Agent Harness]]
- [[Harness Optimization]]
- [[Harness State Authority]]
- [[Context Engineering]]
- [[Inference Efficiency Frontier]]
- [[Agentic Testing]]
- [[Agent Delegation]]
- [[Benchmark Optimization]]
- [[Agentic Loop]]
- [[Test-Time Scaling]]
- [[Multi-Tenant Agent Architecture]]
- [[Meta]]
- [[DeepSeek]]
- [[ByteByteGo - How ChatGPT Optimizes its Agent Loop]]
- [[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]]
- [[Agent Skill]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Model Routing]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
- [[OpenRouter]]
- [[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]]
