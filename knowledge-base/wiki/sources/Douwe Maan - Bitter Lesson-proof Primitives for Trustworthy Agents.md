---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-24-maan-trustworthy-agent-primitives
source_title: "Bitter Lesson-proof primitives for trustworthy AI agents"
source_author: "Douwe Maan"
source_url: "https://pydantic.dev/articles/trustworthy-agent-primitives"
tags:
  - source/summary
  - coding-agents
  - agent-harness
  - security
  - prompt-injection
  - context-engineering
source_ids:
  - src-2026-12-24-maan-trustworthy-agent-primitives
status: active
---

# Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents

## Summary

This is a first-person vendor essay and release note. Douwe Maan writes for the [[Pydantic]] team ("we announced", "At Pydantic, we're up to the challenge"). He opens with the 1.0 release of Pydantic AI Harness and the Pax terminal agent. He then argues that, as the Bitter Lesson strips away what a harness decides for the model, one job remains: keeping the model's world model accurate. That means recording who said what, when, and with what authority. He reports Pydantic's own research into how harnesses, SDKs and LLM proxies translate message histories. He calls some of the failures privilege escalation. He announces new Pydantic AI primitives that attach a source and an authority level to every piece of injected text. The findings are self-reported. The tested products are not named, and no measurements are given.

## Key claims

### The release, and a harness that decides less

- Pydantic announced the 1.0 release of Pydantic AI Harness and Pax "Last Tuesday (December 22)". The Harness SDK, released as v0 in June, "has grown to 100+ production-grade capabilities and integrations, including more than a dozen sandboxes and durable execution engines, computer and browser use". It includes presets named `Coder()` and `Freehand()`. Pax had its beta release in November.
- Maan's colleague Mike built the Pydantic AI-based coding agent Code Puppy at Walmart. Maan says it reached "nearly 75,000 users" inside the company, a figure he links to Business Insider. Mike's work fed into Harness, Pax and Paxie, "the soon-to-be-open-sourced personal assistant-style agent and swarm orchestrator".
- Maan quotes the abstract of what he calls "Microsoft's Freehand": "Freehand is better, cheaper, and faster at the same time" and "As models grow stronger, the best harness is the one that decides the least."
- He says Pax's default `Coder()` preset "performs very well across different model classes at lower-than-first-party cost". He gives no figures.
- The new `Freehand()` preset is "for scenarios where you can afford a frontier model and are comfortable giving it (sandboxed!) `shell` and rewrite-your-own-mind access". Pydantic is "looking into combining the ideas behind Freehand with a Pydantic Monty sandbox".
- He extends the lesson to tooling. The "best practices" that suited one frontier model "turn out to hold back the top performance of their successors".

### Trust has to scale past human oversight

- He argues that "human oversight has no chance of scaling". He calls it a Catch-22. Giving an agent arbitrary code and web access "is by far the best thing you can do for overall performance, but effectively impossible to monitor without agentic means". Monitoring large agentic organizations will be "a big theme" of Pydantic's Logfire roadmap in 2027.
- He calls the harness the "only line of defense" between the AI and the world. That responsibility is "shared with any guardrails and history rewriting set up at API gateways and inference servers".
- He says publicly released frontier models "have so far proved to be remarkably trustworthy and reliable". He adds that hallucination and sensitivity to prompt injection have been "trained out of frontier models quite effectively". But an agent "can only ever be as good as the context the model is given or able to obtain". If that picture is wrong, the model cannot be expected to act correctly, and the context window is "maintained primarily by its harness".

### Source and order make up the world model

- The source of a piece of text gives it its authority: system operator, user, or untrusted data. He notes that "there is no official way to tag some text as having come from another agent".
- Untrusted text presented as user-written is "a trivial prompt injection". He continues: "If any user-written text arrives to the model as system instructions, this is privilege escalation, as it is when operator instructions are shown to the model as user text instead". His analogy is an agent at a bank that loses track of who is the client and who is the teller.
- Order matters too. A model reads each message "as having happened in full awareness of all the messages that came before it". So "it's almost always better to treat the message history as append-only and inform the model of updates to the situation at the moment they happen in the history".

### Where translation goes wrong (self-reported findings)

- Every layer between harness and model translates the history. Each translation "may be lossy or world-model-corrupting".
- The common workaround puts tags such as `<system>` or `<system-reminder>` inside user messages. The leading prompt then explains which tags are real and marks forged ones. Maan says "This mostly works with frontier and recently sub-frontier models", and flagging forged tags "can actually *improve* lower-tier models' prompt injection resistance".
- Downgrading a user message to data is weaker: "weaker models have a much harder time resisting prompt injections inside such a 'downgraded' user message than a real tool result".
- Labs added native mid-conversation system messages "starting in the early summer, with Google last of the major labs to add support earlier this month". There is still no native way to send external data that is not a tool result. He wishes for data parts "to complete the trifecta" of system, user and data. This is not the security "lethal trifecta".
- Pydantic reports three failure patterns:
  - "multiple proxies and agent frameworks" send mid-conversation system parts to models or APIs without native support as user messages with `<system>` tags or a plain `System:` prefix, with no announcement in the instructions. He calls this "a form of privilege escalation".
  - In "multiple instances", system parts are "simply dropped".
  - "some frameworks and gateways" hoist them into the leading instructions, "busting the cache and fundamentally misrepresenting the world to the model". Linking Pydantic's docs, Maan says this "can weaken rule-following in commonly used sub-frontier models".
- His illustration is "a hypothetical conversation", not a reported test. The instructions say Dutch and later Spanish. If both rules are merged into the leading instructions, "many will happily continue in Dutch".
- Proxies that cannot translate these parts safely "should return an error". "Most of the issues we reported to harnesses and gateways that had clear solutions were fixed promptly, but some of the lossy translations remain in place."
- "So far, no harness or gateway has treated these types of issues as security vulnerabilities requiring responsible disclosure, us included." He favours changing that norm. He separates these bugs from prompt injection, which comes down to "an upstream model".

### Harnesses can escalate text themselves

- By default, "skill descriptions and MCP tool definitions are communicated to the model with system operator authority". On a platform where end users bring their own skills or MCP servers, a user "can inject instructions that can override those set by the real operator".
- The fixes are "tricks that harnesses typically don't make trivially available". One puts the skill catalog in a user message. Another routes MCP calls through a "bridge tool".
- User details or external state placed in system instructions carry the same risk. For a subagent's handoff brief he asks: "What if the parent agent had previously ingested (and may be repeating) untrusted content?"

### The primitives

- Typed message and state parts carry an `authority` of `'operator'`, `'user'` or `'none'`, plus a source such as `message from agent abc123` or `email from colleague@example.com`. The SDK translates them for each model and API.
- Skills and MCP take the same authority field, "including completely moving MCP tools out of the regular tool list". A skill or `mcp.json` loaded from an untrusted workspace "should cap" the authority of what it creates.
- Agent state needs an explicit authority. It is re-evaluated at every step, and changes go to the model as diffs.
- Shipped forms:
  - `CapabilityPart` subclasses with configurable `source` and `authority`;
  - `authority` fields on `MCP`, `Skills` and `LocalWorkspace`;
  - `@agent.state` and `@capability.state` decorators;
  - a `get_state` hook on `AbstractCapability` subclasses.
- Future ideas are not yet built:
  - refusing input that came from external data;
  - limiting tool calls once a context is "tainted";
  - deriving output confidentiality from inputs;
  - tracing a full provenance graph in Logfire.
- He calls the approach "crucial (though not sufficient)".

## Why it matters

The essay moves the harness's lasting job from adding capabilities to keeping provenance straight. Some failures look like model misbehaviour or prompt injection. Maan names them as harness and gateway bugs: wrong authority, lost authority, or reordered history. The operator/user/none vocabulary gives harness builders a check to run on any channel that injects text. Among those channels are loaded skills and MCP tool definitions. He argues that loading them is an authority decision, not only a capability decision.

## Tensions / open questions

- **Vendor claims, not measured.** This is a vendor essay promoting its own primitives. "dare I say, the most trustworthy and reliable ones you are likely to find as we close out 2026" is marketing. The research led to bug reports to "a number of well-known harnesses, AI SDKs, and LLM proxies". None is named, no count is given, and no failure rates or before-and-after results are reported.
- **The Freehand claim is relayed without its caveat.** Maan repeats "better, cheaper, and faster" from the abstract. [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] records that the paper's own table has slower Freehand cells, including **58.9** minutes against Codex's **35.3** on Terminal-Bench Science.
- **Trained out, yet central.** Maan says injection sensitivity has been "trained out of frontier models quite effectively". Yet the essay's case rests on injection and escalation routes. Its answer is that the fault lies in the world model the harness supplies, not in the model. He gives no data on how often mislabelled authority causes failures in practice.
- **Not attack-tested.** The authority caps and bridge tools are design statements ("should cap"). The essay does not test them against an adaptive attacker.
- **Weaker models are the exposed case.** The tag workarounds mostly work on frontier and recently sub-frontier models. Weaker models resist injection worse inside downgraded user messages. Maan also says "we still have the lower-tier models that need the crutches", so the least robust models are still in use.

## Affected pages

- [[Coding Agent Harness]]
- [[Agent Security and Governance]]
- [[Context Engineering]]
- [[Model Context Protocol]]
- [[Pydantic]]

## Raw capture

- [[knowledge-base/raw/sources/Bitter Lesson-proof primitives for trustworthy AI agents]]

## Citations

- Source URL: <https://pydantic.dev/articles/trustworthy-agent-primitives>
- Attribution: Douwe Maan (capture author field), writing for Pydantic.
- Dates: published 2026-12-24 per the capture; captured 2026-12-30. The source ID uses the publication date. A `utm_source=tldrai` parameter was removed from the URL.
- The Code Puppy user figure is Maan's, linked to Business Insider. It was not checked here.
- Excluded: the closing invitation to talk to Pydantic on Slack. The essay's try-it command for Pax was treated as text and not run.

## Related pages

- [[Pydantic]]
- [[Coding Agent Harness]]
- [[Agent Security and Governance]]
- [[Context Engineering]]
- [[Model Context Protocol]]
- [[Agent Frameworks]]
- [[Agent Observability]]
- [[Multi-Tenant Agent Architecture]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
- [[Dewan Ahmed - Sandboxes Are the New Permission Model]]
- [[Ben Newton - How to Call an MCP Server From Your Backend With fetch]]
- [[Drew Breunig - Can You Master a Tool You Can't Understand]]
