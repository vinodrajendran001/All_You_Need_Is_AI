---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-kieran-gill-state-of-agentic-engineering
source_title: "The State of Agentic Engineering"
source_author: "Kieran Gill"
source_url: "https://blog.kierangill.xyz/state-of-agentic-engineering"
tags:
  - source/summary
  - coding-agents
  - code-review
  - sdlc
  - engineering-leadership
source_ids:
  - src-2026-12-09-kieran-gill-state-of-agentic-engineering
status: active
---

# The State of Agentic Engineering

## Summary

Kieran Gill, who sets technical direction for an engineering team at a healthcare company, shares what he has been seeing among
engineers "that I respect and who make great products", then the 2027 technical roadmap he proposed to
his own team. The first half is a set of observations about leading agent-heavy teams: committing
straight to main, agent-triaged review, cloud agents, extreme ownership, and "absurd" requests to
agents. The second half turns them into goals constrained by "security, reliability, and positive
health outcomes for our patients". He keeps one distance from the hype: agentic development "comes with
a lot of hype ('software factories')", but "there's also a lot of really impressive work being done with
agents." Nothing is measured; the observations are unnamed and anecdotal, and the post was first an
internal memo.

## Key claims

### What leading teams do (observations)

- **No pull requests.** "Engineering teams are committing directly to main. There are no PRs or PR
  reviews." They practise trunk-based development with much smaller commits and heavy feature flags;
  "reverting technical debt comes as quickly as committing it."
- **Review is risk-triaged by agents.** "Those who still have code review have automated most of it."
  Teams write their risk tolerance into a document; agents then judge whether a PR is risky or safe and
  whether it "needs zero, one, or two humans to review" (linking Warp's open `merge-risk` skill and the
  post summarised in [[Addy Osmani - How the Claude Code Team Does Code Review]]). Review agents also see
  usage instrumentation, for example whether a route is still hit before deleting it.
- **Agents watch production.** With anonymized access to logs, production data, and traces, "Fixing
  production takes less effort than breaking it."
- **No local development.** Agents run in the cloud with bash, Chromium, Docker, and mobile simulators,
  and work "when their laptop is closed"; engineers reach the running software over a private connection
  (linking Amp's "portals").
- **Extreme ownership.** "Whoever prompts a mess cleans it up." If the author is away, someone else ships
  the fix.
- **"Absurd" requests.** Agents QA work and attach "a video reproduction of the before/after to the PR";
  teams ask for "irrefutable proof" (linking Thorsten Ball); agents build "50 different permutations of a
  component, architecture, landing page" that are then thrown away.
- **Experience still matters.** These organisations are "full of the most senior engineers in the
  industry. And yet they aren't reading the code (or are claiming to not read the code)." He poses the
  obvious objection (why not hire a new grad instead?) and a pointed question: "If Anthropic's products
  work so well, why have they stopped hiring juniors?" His answer is that intuition from years of
  practice lets seniors "cut the line of 'architectural review'".
- **Many are building harnesses.** He recommends trying Amp and T3Code. The teams he observes stay
  current by following leaders such as "Thorsten Ball, Poteto, Matt Pocock, Boris".

### His 2027 goals

- **Cloud agents as first-class citizens**: the full stack (Django, web, mobile) usable in the cloud,
  with agents able to QA every facet, such as submitting a visit and triaging it in the EMR.
- **Background agents** that monitor releases, go on call ("As soon as a Sev-1 fires") and open a pull
  request, and watch internal feedback channels.
- **Merge Risk.** "We have developed our own standard of 'Merge Risk', which is a criteria built after
  reviewing past PRs and bugs that made it to production. Every PR is tagged with how risky it is to
  merge."
- **Automated review for most PRs.** "We've automated code review for 80% of PRs. We've built
  well-defined standards, backtested them on previous PRs, and have our agents address the comments
  before an engineer intervenes", without unnecessarily adding code each round, because "Poorly steered
  agents have a tendency to continuously inflate the LOC on a PR on each review cycle."
- **Technical debt** as a precondition for agents: one-shotting works better on a well-factored codebase.
  He quotes Theo ("if they're not better in your codebase, that's because your codebase sucks") and says
  of benchmarks such as SlopBench, which measure whether agents can maintain codebases autonomously, "They
  aren't, yet." Goals: delete unused code, enforce module boundaries through linting, clean data debt
  (splitting a Profile god-model into Doctor and Parent), and pay debt down gradually rather than "trying
  to land a -21,000 line change in one go".
- He hedges the review goal: "While we may not automate code review in 2027, we can at least build
  tooling and systems to decrease code review burden."

## Why it matters

The post is a compact snapshot of how review is changing at the leading edge, from a leader who must
apply it under regulatory and patient-safety constraints. It adds two points to [[AI Code Review]]:
some teams have dropped PR review entirely in favour of trunk-based development and fast reverts, and
others turn review into an agent-scored risk tier set by a written risk-tolerance document (his
proposed "Merge Risk" goal would build it from past PRs and bugs). For the
[[AI-Native Software Development Lifecycle]], it treats codebase
modularity and data debt as preconditions for agent leverage, in line with that page's emphasis on the
environment rather than the model. It also documents a known failure in agent review loops: line counts
growing each round.

## Tensions / open questions

- **Observation, not evidence.** The teams are unnamed and the claims unmeasured. Gill himself flags that
  some only *claim* not to read code.
- **No PR versus risk-tiered PRs.** Committing straight to main and the Osmani-style 0/1/2-human tiering
  are presented side by side; they imply different control points (after-merge revert versus
  before-merge approval), and the post does not compare outcomes.
- **Agent-to-agent review loops.** "Have our agents address the comments before an engineer intervenes"
  is the loop that, in [[Michal Przadka - I Am a Factory Worker Now]], once ran 35 rounds; Gill's LOC
  inflation warning names the same risk.
- **Is "Poteto" Lauren Tan?** The handle resembles the "potato" nickname given for Lauren Tan in
  [[Avi Chawla - Anatomy of an AI Software Factory]], but this capture does not identify the person.
- **SlopBench** links to scbench.ai. "SCB" is the abbreviation for SlopCodeBench in
  [[Gabe Orlanski - Slop Is Moving Up the Stack]], so this is probably the same benchmark, but the
  capture does not say so.

## Affected pages

- [[AI Code Review]]
- [[AI-Native Software Development Lifecycle]]
- [[Lauren Tan]]

## Raw capture

- [[knowledge-base/raw/sources/The State of Agentic Engineering]]

## Citations

- Canonical URL: <https://blog.kierangill.xyz/state-of-agentic-engineering> (the captured link carried a
  `utm_source=tldrnewsletter` parameter, removed here).
- The capture has no `author` or `published` field. The author name is taken from the blog domain
  (kierangill.xyz). The live page says "Written in December, 2026" with no day, so the source ID uses the
  capture date, December 9, 2026.
- The company is not named; "patients", "visit", "EMR", and the Doctor/Parent example indicate a
  healthcare organisation. "Blueberry" appears as an earlier workplace and is not otherwise explained.

## Related pages

- [[AI Code Review]]
- [[AI-Native Software Development Lifecycle]]
- [[Agentic Testing]]
- [[Coding Agent Harness]]
- [[Agent Workflow Maturity]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Michal Przadka - I Am a Factory Worker Now]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[Gabe Orlanski - Slop Is Moving Up the Stack]]
