---
type: concept
created: 2026-08-26
updated: 2026-12-18
tags:
  - concept
  - ai-agents
  - tool-use
  - agent-harness
  - code-execution
source_ids:
  - src-2026-08-26-alex-zhang-speculative-programmatic-tool-calling
  - src-2026-08-24-openai-builders-guide-gpt-5-6
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-01-philipp-schmid-code-mode
  - src-2026-11-19-paul-kinlan-chrome-extensions-prompts
  - src-2026-11-24-uber-agent-skill-evals
  - src-2026-11-23-tomassetti-legacy-modernization-measured
  - src-2026-11-26-philipp-schmid-mcp-2027
  - src-2026-12-15-georgios-konstantopoulos-nanocode
  - src-2026-12-07-arun-patro-browser-automation-code
status: active
---

# Programmatic Tool Calling

## Definition

**Programmatic tool calling (PTC)** makes executable code the agent's action space. Instead of emitting a JSON object naming one tool and its arguments, the model writes a program — typically Python in a REPL — and the available tools are ordinary functions callable from inside it. The strong form of the position, argued by [[Alex L. Zhang - Speculative Programmatic Tool Calling]], is that **code in a REPL is the only tool a system needs, and every other tool should be a function in that code.**

## Why it matters

The action space is not an implementation detail; it decides what the agent can express in one turn and what the runtime can optimize.

JSON tool calling is a request-response protocol: one call, one result, back to the model. Anything compositional — loop over these chunks, run these three in parallel, filter then aggregate — costs one full model turn per step, with the entire intermediate result passing back through context. PTC collapses that into a single generation. Control flow, data reduction, and fan-out all happen in the interpreter, and only the answer returns.

This has three consequences that the vault's earlier tool-use material does not capture:

- **Context economy.** A program that processes a large intermediate result can return a summary of it. Under JSON tool calling that result must traverse the context window to be acted on. This is the same pressure [[Context Engineering]] describes, addressed at the protocol layer.
- **Composition without orchestration.** Fan-out over sub-agents is a list comprehension rather than a graph the harness author had to build in advance. Compare [[Graph Engineering]] and [[Loop Engineering]], which solve the same problem by structuring the harness instead of the action.
- **An optimization surface.** Because the action is a program with a parseable structure, the runtime can reason about it — see [[Speculative Tool Execution]], where a harness starts running calls it finds in code the model is still writing. JSON tool calling offers almost nothing to optimize: by the time the call is fully specified, generation is nearly over.

## What it costs

PTC trades a constrained action space for an unconstrained one, and the constraint was doing security work.

A JSON tool call is a bounded request against a known schema; a program is arbitrary code the model wrote. Sandboxing becomes load-bearing rather than defensive-in-depth, and the blast radius of a successful prompt injection widens from "call one tool with bad arguments" to "execute anything the interpreter can reach." [[Agent Security and Governance]] applies directly, and the capability-budget framing there is arguably more necessary here than anywhere else.

Purity also becomes a first-class concern. Once a runtime wants to analyse, reorder, or pre-run parts of a program, it needs to know which functions have side effects — a question JSON tool calling never had to ask because it never ran anything twice or early.

## Relationship to the vault's existing tool material

[[Tool Use and Function Calling]] describes the JSON-era contract: schemas, argument validation, and the round-trip. [[Model Context Protocol]] standardizes how tools are *published* and is orthogonal — MCP servers can be exposed as functions inside a PTC namespace just as easily as as JSON tools. Vendor guidance in [[OpenAI - The Builder's Guide to GPT-5.6]] treats programmatic tool calling as a selectable mode, which is the commercial signal that this is no longer a research preference.

## A production default, with a measured replay and a long tail

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] is the vault's first account of PTC
shipped as the **default** action mode of a multi-model coding harness. [[Factory AI]]'s Script tool
runs model-written JavaScript in a sandbox with no file, network, or system access of its own; the
harness's tools are callable from inside it, printed output is capped, full results are logged where
the model can search them later, and independent calls run concurrently. It answers this page's
language question for one product (JavaScript, not Python) and sits beside, rather than replacing,
direct tool calls.

The evidence comes in three grades, and they should not be merged:

- **Measured replay.** One common session — fixing a failing unit test on GPT-6.1 Sol — replayed both
  ways made the same **15** tool calls in **10** model calls directly and **5** with Script. Model
  time fell from **42.3 s** to **28.0 s** and the task from **56.8 s** to **41.6 s**. Tool durations
  were measured; the direct run's call placement was reconstructed.
- **Reported aggregate.** Script mode cuts Droid's cost by **15%** on Claude Opus 5.5, with the
  savings concentrated in the **12.5%** of Scripts that make six or more tool calls. The method behind
  the 15% is not stated. Most Scripts are small, so the benefit is a long-tail effect rather than a
  per-call one.
- **Modeled examples.** For a CI sweep over **5,384** jobs, the Script made **550** calls in **2**
  requests where direct calling would take an estimated **59 to 187**, and under **0.1%** of tool
  results reached the model's context. The direct-call side is an estimate.

Two findings bear on this page's open questions. First, on the capability bar: Factory says frontier
models "already get the most out of" PTC because stronger models plan further ahead and write more
complex Scripts, and Script is on by default for ten named models while Factory's automation tracks
more than **20**. That is consistent with PTC being a frontier-model pattern, though the post
reports nothing for models left off the list. Second, **getting models to use the mode is itself a
tuning problem**: on four models, reaching the goal that models choose Script when both modes are
available took changes to the prompt, to the descriptions of tools called inside Script, and to
Script's result format, and no single change worked on every model. The design rules that mattered —
whole files and typed results inside programs, raw blocks for literal text, short edit results, a
**5**-minute wait before returning partial output, and a dedicated tool instead of polling — are
harness engineering around the action space, not properties of code-as-action itself.

The security cost this page describes is not discussed. The sandbox's lack of direct file or network
access does not bound what the tools called inside it can do, and the post says nothing about how a
program is approved before it runs. The reliability claim — loops in code cannot "be lazy and drop a
case" — also only holds if the model wrote the loop correctly.

## One tool on the model surface: Code Mode

[[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]] restates this page's strong form as
a convergence claim: harnesses are collapsing their catalog into a single `exec(code)` tool, which he
calls **Code Mode (or Programmatic Tool Calling)**. His framing adds a history this page lacked. Tool
search and progressive disclosure solved catalog size, but left standard calling at "*one* action per
turn"; Code Mode targets the round trip that remains. He names three enablers — models "trained
heavily on code", providers "post-training models for Code Mode", and MCP servers that ship an
`outputSchema`, so a script can chain Tool A into Tool B before seeing runtime output — none of which
the essay measures.

The essay makes the host side concrete. Tool schemas are compiled into compact TypeScript declarations
rather than "80 separate JSON Schema tool objects"; a large catalog can stay behind tool search or an
`ALL_TOOLS` map inside the sandbox; and explicit helpers decide what returns: `text()`, `image()`, and
`audio()`, with "only what is passed here" entering the context, and `store()` / `load()` for state
outside it. That turns Factory's capped printed output into a declared return channel, and adds
multimodal results, which a shell cannot return.

It also gives a partial answer to the approval question below. Every `await tools.*` call crosses a
bridge where the host "can inject OAuth tokens outside the sandbox, validate schemas, or pause for user
confirmation on destructive calls". Approval can therefore attach to individual calls inside a running
program without approving the whole program up front — though a paused script holds partial side
effects, and the essay does not say how destructive calls are identified. On language, Schmid prefers
JavaScript or Python to `bash`: typed calls with `Promise.all` and `try`/`catch`, and no "CLI
exploration tax" of `--help` probing. That is an experience-based argument, not a comparison.

The essay's evidence for adoption needs a correction. It says "Factory switched Droid 1.0 to Code Mode,
improving their Terminal-Bench 4 accuracy by +3.5 points and cutting model spend by 15%." In
[[Factory Research - Droid 1.0 - Building a Frontier Harness]], **3.5** points is Droid's margin over
Codex on GPT-6.1 Sol in a whole-harness comparison, and **15%** is Script mode's reported cost saving
on Claude Opus 5.5, graded above as a reported aggregate. Neither isolates a switch to code-as-action,
so the vault keeps Factory's own figures and grading. Schmid
closes with "Not necessarily" to his title: tools, CLIs, and Agent Skills built for `bash` and
human-readable text may need rework before they fit a typed code surface.

Schmid's follow-up, [[Philipp Schmid - Why I'm Bullish on MCP for 2027]], widens the adoption claim.
His November 1 essay said Pi, Factory Droid, and OpenAI Codex "now ship with or default to Code
Mode"; the follow-up says Code Mode is "already becoming the default in OpenCode 2.0, Claude Code,
OpenAI Codex, Pi, and Factory Droid", adding two harnesses while softening the claim to "becoming
the default". Apart from the earlier essay's note that Factory switched Droid 1.0 to Code Mode,
neither essay documents the defaults. The follow-up also says why the code surface
needs typed outputs: with an MCP `outputSchema`, the client generates typed stubs and returns
`structuredContent` directly, so the model can filter and join two servers' results inside one
script and "Only the joined summary enters model context". His example joins Linear priority-1
issues with Sentry error counts. It is illustrative, with no token or latency figures.

## Saving a generated script turns a prompt into a program

[[Paul Kinlan - My Chrome Extensions Are Just Prompts]] adds a browser-side Code Mode. Reading 50 tabs
by calling `tab_read` 50 times means 50 model round trips, slow and "hella expensive". Following Pi,
`code_mode` has the model write a small async script that reads tabs in parallel, and "only the
distilled result goes back into the conversation", reportedly "from minutes per run to seconds in
some cases". The isolation chain is explicit: scripts pass through an offscreen document into a
sandboxed iframe with an opaque origin, no `chrome.*` APIs, and `connect-src 'none'`. Its only
capability is calling tools by `postMessage`, and each call is rechecked against the manifest.

The step this page has not recorded is reuse. The agent can save a script (`saveAs`) and bind it to a
Chrome event, and the saved script runs first the next time the event fires. A prompt can start fully
non-deterministic and compile its repeatable parts, to "reduce the token cost to almost zero if it
chooses". Kinlan says he is "in two minds" about it. The post does not say how a stale or wrong saved
script is detected or retired, and it describes no per-call approval for granted tools. Its speed-up
and the "almost zero" cost are unmeasured.

## Code Mode as shared packages behind a tool gateway

[[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]] reports an
enterprise adoption of the pattern, "Inspired by [[Cloudflare]]'s Code Mode". Uber saw many tokens
going to the same tool calls (run a query and read the response, read and send a Slack message,
search remote code, read and send email), where "The agent wanted only the result". It moved these
flows into utility scripts that call tools through its gateway and aifx. In its configuration that
avoided preloading the tool definitions, and Figure 14 describes the result going to a file rather
than into the context window, the same split between a declared return and the full result that
Factory and Schmid draw above. Uber says the scripts improved the success rate, the latency and the
cost of its most-used flows, without figures.

What is new here is reuse at company scale. "The code mode skills became packages that the rest of
the company's skills reference by name, which lets them depend on high-quality implementations for
their flows." That is Kinlan's saved script promoted from one user's browser to a shared dependency,
with the same open question attached: the post does not say how a package that has drifted from the
tool behind it is detected. Uber's framing is narrower than Schmid's single-tool convergence. "Steps
that never vary run in scripts", so code takes the deterministic part of a workflow while the model
keeps the judgement, which is closer to the boundary question below than to "all tools become
functions". It also blocks `.mcp.json` files, which install tool servers, in skills and plugins.

Nanocode ([[Georgios Konstantopoulos - Introducing Nanocode 1.0]]) makes Code Mode the default tool
surface of a durable cloud harness: every tool is an async JavaScript function in an embedded
runtime. On the vendor's 20-service-log example, direct tool calls put "~321k raw tokens" into
context, while one JS cell "emits ~172 tokens". The same cell can spawn subagents with typed
`output_contract` schemas and await them with `wait_agent`, so delegation also happens inside code
rather than through separate tool round trips. Most turns run in-process against a database-backed
virtual filesystem with a WASM-compiled POSIX shell, and a remote sandbox is woken only for
`cargo test`, Docker, a browser or a GPU. The token figures are a single illustrative task, not a
benchmark, and the post gives no permission model for what a cell may send to a remote execution
node. The harness itself is on [[Coding Agent Harness]].

## An agent that wrote its own translators

[[Federico Tomassetti - Legacy Modernization with LLMs, Measured]] reports the same move at project
scale, unprompted. Asked only to translate a large RPG application to Java, the coding agent, "without
being asked, wrote seven code generators in Python and used them to produce a large part of the Java
project". The result is uniform on the surface, with generated records and screens, but about **30**
generated files disagree with their own generator, and later sessions never revisited earlier work.

This is the stale-script question above in another form: once a model writes a program that produces
artifacts, the program and its outputs can drift apart, and nothing in the run checks one against the
other. The article does not say how much of the project the generators produced, and the consistency
finding comes from two models measuring the files, not from human review.

## A browser agent that writes code, measured on real sites

[[Arun Patro et al - Browser Automation as a Code Optimization Problem]] reports Ramp replacing
**13** browser tools with one `RunCode` tool, which "more than doubled our eval pass rate". On
**28** purchase sites, the non-blocked pass rate went "from 33.5% to 81.5%, with 59% fewer tokens
per passing run". On a MacBook-to-cart task, the old agent averaged **4:45**, about **40** calls,
**1.63M** tokens and **$0.75**, against **1:10**, **7** calls, **119K** tokens and **$0.09** for the
new one (eval averages). Three design choices are worth noting. The API mirrors Playwright because
"the model has read a lot of Playwright and TypeScript and none of ours". Partial success is
reported (`actions_completed`, and "safe to retry" only when the action never reached the page).
Errors are compact: "a missed locator lists up to five similar controls". The sandbox allows no
shell, no filesystem beyond downloads, and no network beyond the page. These are first-party results
from Ramp's own eval system. The click-agent comparison is on [[Computer Use Agents]], and the
per-site playbook optimizer on [[Harness Optimization]].

## Open questions

- Where is the boundary? Some tools genuinely want a constrained schema — irreversible actions, anything with an approval gate. Does PTC mean *all* tools become functions, or that a code tool sits alongside a small set of governed JSON tools?
- How should approval work when the unit of action is a program? Approving a program is approving everything it might do; approving each call inside it forfeits the composition benefit.
- Does PTC shift the model-capability bar? Writing correct multi-step programs is harder than filling a schema, which may make it a frontier-model-only pattern and worsen the tiering asymmetry described in [[Reasoning Trace Privacy]].
- Language choice is unsettled — current implementations span Python, bash, and Bun, with no evidence about which suits which harness. Schmid's case for JavaScript or Python over `bash` is qualitative.
- If most Scripts are small and the savings sit in the **12.5%** that make six or more calls, should a harness
  steer models toward Script only when a step is predicted to fan out, rather than by default?
- When a model-written script is saved and replayed on later events, what detects that it has gone
  stale, and could untrusted content that shaped the original run be replayed without the model?

## Related pages

- [[Philipp Schmid - Why Agents Are Soon Only Going to Have 1 Tool]]
- [[Philipp Schmid]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Factory AI]]
- [[Tool Roster Economics]]
- [[Alex L. Zhang - Speculative Programmatic Tool Calling]]
- [[Speculative Tool Execution]]
- [[Tool Use and Function Calling]]
- [[Coding Agent Harness]]
- [[Agent Security and Governance]]
- [[Context Engineering]]
- [[Model Context Protocol]]
- [[Loop Engineering]]
- [[Graph Engineering]]
- [[Agent Planning]]
- [[Paul Kinlan - My Chrome Extensions Are Just Prompts]]
- [[Paul Kinlan]]
- [[LLM-Native Extensible Software]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Uber]]
- [[Cloudflare]]
- [[Federico Tomassetti - Legacy Modernization with LLMs, Measured]]
- [[Philipp Schmid - Why I'm Bullish on MCP for 2027]]
- [[Georgios Konstantopoulos - Introducing Nanocode 1.0]]
- [[Arun Patro et al - Browser Automation as a Code Optimization Problem]]
- [[Computer Use Agents]]
- [[Harness Optimization]]
