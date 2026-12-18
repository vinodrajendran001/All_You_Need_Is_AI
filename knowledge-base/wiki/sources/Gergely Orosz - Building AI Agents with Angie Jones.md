---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-gergely-orosz-angie-jones
source_title: "Building AI agents with Angie Jones"
source_author: "Gergely Orosz"
source_url: "https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones"
tags:
  - source/summary
  - enterprise-adoption
  - agent-maturity
  - model-context-protocol
  - agent-building
source_ids:
  - src-2026-12-16-gergely-orosz-angie-jones
status: active
---

# Building AI Agents with Angie Jones

## Summary

These are Gergely Orosz's show notes for a Pragmatic Engineer podcast episode with **Angie Jones**,
VP of Developer Experience at the Agentic AI Foundation (AAIF), a Java Champion, and a maintainer of
**Goose**, an open-source AI agent. At Block she led AI education. The notes say a transcript is at
the top of the page, but **the capture does not include it**. What was captured is a list of ten
takeaways written by Orosz, an episode description, timestamps, and links. Everything below is
therefore Orosz's paraphrase of a conversation, not Jones's own words, apart from one quoted passage.
Sponsor blocks (turbopuffer, WorkOS Agent Auth, Linear) are excluded.

## Key claims

### Block: high adoption, flat velocity, then agents

- "At Block, 95% of ~3,500 engineers used AI, but developer velocity stayed flat." Jones looked into
  it and found that "at the end of 2025 engineers used AI mostly for autocomplete". Her team set the
  goal of making agents members of sprint teams that "pick up tickets from the board". "When they
  started to make progress on AI agents being more autonomous, engineering productivity rose." The
  episode description credits the improvement to teams "delegating work to agents in Slack and CI".
  No productivity figure is given.
- Block "was well ahead of the industry in AI adoption and usage, and early this year the productivity
  benefits began to show. That all changed in February when Block laid off 40% of its staff." Orosz
  says "it remains the biggest AI-related layoff in tech". Jones and her whole team were let go. She
  wondered whether high AI adoption had made the layoffs larger: "We'll never know." All found new
  jobs quickly.

### Goose and MCP

- Jones is the "#5 contributor to Goose by lines added and deleted" and a maintainer of this Rust
  project "without learning Rust". She relies on the agent "to get the syntax right".
- "Goose was the first-ever MCP client, and Block built it with Anthropic." Block ML engineer Bradley
  Axen had built an agent before models had tool calling, writing one-off integrations for every
  system. Block approached Anthropic, which was creating MCP and "happened to be seeking a design
  partner", and Block "went on to heavily influence the first version of the MCP protocol".
- The episode also covers skills versus AGENTS.md, how Goose combines unit tests with evals, model
  routing, and Block's security team red-teaming Goose. The captured notes give no detail on these.

### Mental models

- **Maturity model:** Level 0 not using AI; 1 autocomplete; 2 conversational use; 3 delegating a piece
  of a bigger task; 4 delegating entire pieces of work; 5 "the agent picks its own work and ships it".
  Orosz suggests comparing it with Steve Yegge's eight levels of AI adoption.
- **Agent primitives:** the agent loop ("the harness"); the model ("stateless and nondeterministic");
  system instructions; tools ("CLIs and MCPs"); and context plus memory, including a store for context
  that does not fit in the window.
- In 2018, before ChatGPT, Jones argued that AI applications need "a *lot more* testing" than
  deterministic ones. That was about ML systems; Orosz says it applies to LLMs.

### The Agentic AI Foundation

- Founded by Anthropic, OpenAI, and Block, AAIF "has more than 300 member companies today, and owns 10
  projects", including MCP, OpenSandbox, AGENTS.md and Goose. Orosz calls it "the fastest-growing
  open-source foundation". Jones is working on agentic commerce, where "Visa, Shopify, and Stripe meet
  once a fortnight to make progress on a new agentic protocol".

### Careers

- Jones expects coding interviews to "fall out of favor". Employers will value hands-on agent use and
  a track record of building and deploying agents.
- Her advice, quoted: "The time is coming very soon when you'll be expected to create agents for your
  company or build agentic capabilities into customer-facing applications." Engineers should ask what
  sets them apart from "the 'Bob' in marketing, who's a beast at *using* these agents". She suggests
  picking a framework (she likes Mastra) and building an agent that does anything "*except* coding".

## Why it matters

The Block figure is a clean example of the adoption-versus-return gap on [[Enterprise AI Adoption]]:
near-universal usage, mostly autocomplete, produced no velocity change until agents were given whole
tickets. It is one more maturity ladder for [[Agent Workflow Maturity]], ordered by how much work is
delegated. It also gives first-hand context on MCP's origin, with Block as the design partner and Goose
as the first client, for [[Model Context Protocol]].

## Tensions / open questions

- **No transcript.** The takeaways are Orosz's summary. The "95%" and "~3,500" figures, "velocity
  stayed flat", and "productivity rose" have no stated metric, period, or comparison.
- The layoff is placed right after productivity "began to show", and Jones asks whether adoption made
  it larger. The notes do not claim a causal link, and Orosz's "biggest AI-related layoff in tech" is
  his characterization.
- Like Wills's and Netflix's ladders on the maturity page, Jones's levels track delegation, not
  demonstrated reliability. Level 5 ("picks its own work and ships it") has no exit test.
- "Fastest-growing open-source foundation" is asserted without a comparison.

## Affected pages

- [[Enterprise AI Adoption]]
- [[Agent Workflow Maturity]]
- [[Model Context Protocol]]

## Raw capture

- [[knowledge-base/raw/sources/Building AI agents with Angie Jones]]

## Citations

- Canonical URL: <https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones> (the
  captured link carried a `utm_source` tracking parameter, removed here).
- The Pragmatic Engineer, by Gergely Orosz, published 2026-12-16; captured 2026-12-18. Podcast show
  notes; the episode transcript is not in the capture. Sponsor blocks were excluded.

## Related pages

- [[Enterprise AI Adoption]]
- [[Agent Workflow Maturity]]
- [[Model Context Protocol]]
- [[Anthropic]]
- [[OpenAI]]
- [[Agent Frameworks]]
- [[Agent Memory]]
- [[Agentic Testing]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
