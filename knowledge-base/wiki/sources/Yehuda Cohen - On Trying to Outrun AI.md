---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-10-yehuda-cohen-outrun-ai
source_title: "On Trying to Outrun AI..."
source_author: "Yehuda Cohen"
source_url: "https://yehudacohen.substack.com/p/on-trying-to-outrun-ai"
tags:
  - source/summary
  - software-engineering
  - coding-agents
  - enterprise-adoption
  - management
source_ids:
  - src-2026-12-10-yehuda-cohen-outrun-ai
status: active
---

# On Trying to Outrun AI

## Summary

Yehuda Cohen writes as two things at once: an engineer building with coding agents on "nights and
weekends", and a manager at the services firm Sela US, where four engineering teams report to him
(Cloud Migration, Cloud Ops, Data Engineering and Application Engineering). He describes what he
changed in each role. As an engineer, he dropped spec-driven workflows and his own harnesses for
light-touch orchestration, and declares "Coding is a solved problem". He then lists six things agents
still do badly. As a manager, he rewrote evaluation around customer satisfaction and reports that
demand for his teams' services *rose* after an initial lull. He also declares Scrum, Kanban and Agile
"dead", sets QA guardrails, and closes on unease: "I fear that the bear of AI might consume the very
idea of white-collar work as we know it". Everything is first-person and anecdotal. Sela is the
author's employer, and the post also promotes his open-source projects. There are no measured
outcomes.

## Key claims

### Light touch beats ceremony

He was a fan of Kiro's spec-driven workflow for "a short month or two", then built two harnesses of
his own: Open Artisan for OpenCode, and a second one for Hermes Agent and OpenCode. New model releases
"rendered its coordination overhead wasteful and token-hungry", and "Vanilla Codex started feeling
better", around the GPT-5.5 release. He now runs "Claude Code supervising and orchestrating several
Codex agents", and recently Google's Antigravity "with Gemini Neon primarily", with the same patterns.
His claim: newer models "are constrained rather than liberated when harnesses aim to guide them", and
"a light guiding touch is far more effective than rigorous ceremony." He cites Microsoft's Freehand,
"a minimal 200-word prompt, a bash tool, and control over its own context", as corroboration and says
it "outperforms other harnesses both in speed and outcomes when used with frontier models".

### What agents still do badly

"Coding is a solved problem". He and "most productive engineers" now "code in English". Six
weaknesses remain:

1. **Distributed systems understanding.** Agents put functionality "in the wrong place in a system".
2. **Context assembly.** Agents are "eager to build" without the full context.
3. **User experience.** It needs "explicit guidance".
4. **Multi-tasking and prioritization.** With competing objectives, agents "need structure".
5. **Reinventing the wheel.** Agents build from scratch instead of reaching for the right toolchain.
6. **Drifting from specifications.** This is worse "as the context window fills up and needs to be
   compressed".

He is "skeptical that the current class of transformer models ... will be able to fully replace
engineers", absent better data, longer context and "dramatically improved intelligence density".

### Management: incentives, demand and the vertical stack

- **Evaluation.** He rewrote the rubric so performance is "overwhelmingly weighted" by the
  satisfaction of three customer classes: managers, coworkers and assigned Sela clients. "Since making
  these changes, team morale has surprisingly risen, and customer outcomes have improved." No measure
  is given.
- **Demand rebounded.** After watching "Opus 4.6 absolutely demolish some of my own terraform", he
  "started sweating". But "after an initial short lull ... the market quickly rebounded". Demand came
  from GPU clusters, cloud migrations, AI observability and governance. "As the cost of engineering
  falls, more projects become economically worthwhile." Moving from Datadog to open-source
  observability "often renders a $1,000,000 observability bill unnecessary". Internally, replacing
  services is "achieving cost savings on the order of hundreds of thousands of dollars".
- **Vertical stacks.** Customers increasingly run open-source alternatives on their own
  infrastructure instead of paying for "an expensive SaaS or PaaS offering", with Sela providing day-2
  managed operations. AI is embedded in every team rather than spun off into an AI team.

### Collaboration and quality assurance

"Scrum, Kanban, and Agile are dead, at least as we've traditionally practiced them." Work should go in
workstreams assigned to engineers, with integration points and code boundaries defined early. Pair
programming is now "so that they can learn about their agents' code together", and "one engineer for a
project along with their coding agent" is enough. Human code review is "still" required, but "I'm not
sure how much longer". His QA guideline: "define the domain model, interfaces and tests early", encode
boundary behavior in "a very rigorous test suite", and "changing test conditions should require a
human approval accompanied by a rationale." He adds that these recommendations "might age like milk".

### Governance and security

Engineers follow customer AI policies, or Sela's own where customers have none. Agents are sandboxed
and tools reviewed to meet ISO 27001. He cites agent-driven exploitation, supply-chain attacks, credential
exfiltration seen at client teams, and the NSA's post-quantum guidance as signs that breaches "might be
only just beginning".

### Reflections

He quotes Andrej Karpathy's October 12, 2026 post on a "widening" gap in shared understanding of LLM
capability. He asks: "Can humans really outpace swarms of collaborating machines in the long run? I am
not sure."

## Why it matters

The post is a practitioner's account of [[AI-Native Software Development Lifecycle]] changes in a
services firm: the team topology, the end of story-level planning, and test-boundary approval gates.
It is also a rare report for [[Enterprise AI Adoption]] that demand *grew*, in a Jevons-like way, for
the work agents were expected to replace. Its harness trajectory supports, anecdotally, the "less
scaffolding for stronger models" pattern in [[Coding Agent Harness]] and [[Harness Optimization]]. Its
rule that test changes need human approval is a concrete guard for [[Agentic Testing]].

## Tensions / open questions

- **The Freehand speed claim is overstated.** The vault's
  [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] reports score leads on
  frontier models, but first-party harnesses lead on lower-tier models. Freehand's own table has it at
  **58.9** minutes against Codex's **35.3** on Terminal-Bench Science. "Outperforms ... in speed" is
  not what that source shows.
- "Coding is a solved problem" sits beside six unsolved weaknesses, a still-mandatory human review,
  and his doubts about current transformers.
- Rising morale, improved outcomes, a "$1,000,000" bill made unnecessary, and "hundreds of thousands"
  saved are unquantified anecdotes from one firm. The author has a commercial stake in the demand
  story.
- The model names (GPT-5.5, Opus 4.6, Gemini Neon) are his tool timeline, not evaluations.

## Affected pages

- [[AI-Native Software Development Lifecycle]]
- [[Enterprise AI Adoption]]
- [[Coding Agent Harness]]
- [[Agentic Testing]]

## Raw capture

- [[knowledge-base/raw/sources/On Trying to Outrun AI]]

## Citations

- Canonical URL: <https://yehudacohen.substack.com/p/on-trying-to-outrun-ai>
- By Yehuda Cohen on Substack, published December 10, 2026; captured December 14, 2026. The capture's
  title is "On Trying to Outrun AI...". The captured link carried a `utm_source` parameter, removed
  here.
- Self-promotional links to TypeKro and Open Artisan are omitted. The embedded Karpathy post is quoted
  only in fragment.

## Related pages

- [[AI-Native Software Development Lifecycle]]
- [[Enterprise AI Adoption]]
- [[Coding Agent Harness]]
- [[Harness Optimization]]
- [[Agentic Testing]]
- [[Legacy Code Modernization with AI Agents]]
- [[Agent Security and Governance]]
- [[Andrej Karpathy]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
