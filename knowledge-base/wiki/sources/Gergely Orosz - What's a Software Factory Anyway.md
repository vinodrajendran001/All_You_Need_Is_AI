---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-gergely-orosz-software-factory
source_title: "What's a \"software factory\" anyway?"
source_author: "Gergely Orosz"
source_url: "https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory"
tags:
  - source/summary
  - software-factory
  - sdlc
  - history
  - coding-agents
source_ids:
  - src-2026-12-08-gergely-orosz-software-factory
status: active
---

# What's a Software Factory Anyway

## Summary

Gergely Orosz, in The Pragmatic Engineer newsletter, nominates "software factory" as the software
engineering phrase of 2026 and asks whether the idea is new. He traces it to 1968, describes the first
factories at Hitachi and System Development Corporation (SDC) in the 1970s, follows the AI-era path from
Ralph loops through "loop engineering" to the company "factories" of mid-2026, and gives his verdict on
those: "What I saw was improved developer tooling". His thread is that factories have historically
succeeded when they standardised engineering practice and failed when they tried to automate away
judgment. **The capture is truncated**: it ends at the heading of section 4, so the vendor discussion,
Lauren Tan's account, the advice on "dark loops", and the conclusion are known only from the article's
seven-point outline.

## Key claims

### The term is from 1968

Bob Bemer coined "software factory" in the 1968 paper "The economics of software production": "a
programming environment residing upon and controlled by a computer", with standard tools, efficiency
data, and historical cost estimates to "reduce the variability of human programmers" at General
Electric. GE exited the computer business in 1970, "so Bemer's vision never came to pass there."
Months later, Douglas McIlroy's NATO conference talk "Mass-Produced Software
Components" proposed sellable modules.

### Practice beat automation in the first factories

- **Hitachi** "built the first-ever 'software factory' and it worked surprisingly well – when the focus
  was on development practices and not automation." Standardised design and training cut late projects:
  "By 1974, only seven percent of projects were behind schedule compared to 74% in 1970; a circa 10x
  improvement" (the capture misspells "only" as "onIy"). After Hitachi invested in tools in the late
  1970s, "between 1976 and 1985, the rate of
  late projects consistently hovered at around 13-19%". Orosz's reading is that tooling did not improve
  on the training gains.
- **SDC** built a copyrighted "Software Factory" from 1976 to 1978, a facility of about 200 programmers in
  Santa Monica. "10 projects went through this factory and nine finished on time." The tenth, for the Los
  Angeles Police Department, broke it: the team lacked domain knowledge, "The requirements analysis alone
  of the LAPD project took two years", and SDC "reverted to its former job-shop structure" with a
  dedicated team, quoting Michael Cusumano's research.
- By 2020, CI/CD and automated testing had met most 1970s factory goals; a 2018 US Department of Defense
  report already called such toolchains "software factories", though Orosz does not recall engineers
  using the term.

### From Ralph loops to "loop engineering" and back

Geoffrey Huntley published "Ralph Wiggum as a software engineer" in mid-2025 ("In its purest form, Ralph
is a Bash loop"). The method "blew up at the start of this year" with Opus 4.5 and GPT-5.2. "Loop
engineering" was "a buzzword for a few months earlier this year", possibly started by a Peter Steinberger
tweet, but "as quickly as loop engineering emerged, it was gone": harnesses such as Codex and Claude Code
built looping in "behind a simple command", so most developers "no longer need to know much about
looping or playing with context windows, unless building a harness".

### Mid-2026: factories everywhere, or better tooling

Steve Yegge's Gas Town launched on the first day of 2026 as an early factory attempt. Dex Horthy, who
coined "context engineering", told Orosz in July that he spent much of the previous year building a dark
factory, which "had worked for a few months until the codebase got so complex that it could no longer be
understood and bugs could not be fixed. So he threw it away." Horthy's alternative: "In the micro, you can
have many loops that are 'dark'", such as a review agent sending a problem back to the builder, but keep
humans in the loop overall, because "the same rule is always slop in, slop out."

OpenAI, Ramp, Uber, Stripe, Monzo and others built "factories" from cloud coding harnesses, AI code
review, review agents that make narrated videos of UI fixes, agentic rollouts and feature flags,
production-log monitoring, and on-call helpers. Orosz: "What I saw was improved developer tooling", which
produces far more code to review and makes human review "look like it's doomed"; "There's renewed
appetite for formal verification approaches".

### Outline only (beyond the capture)

- Vendors "like Factory and Warp" sell configurable factories that need customising; source-control
  vendors will add components, "like Entire does with Trails."
- "Lauren Tan, the most prolific contributor to Grok Bot, explains how her team got to 10,000 PRs per
  month: it was with engineering rigor, static analysis, verification, and formal methods. She says the
  'software factory' phrase should be retired."
- Add "dark loops," instead of building a "dark factory."
- The factory "fell out of fashion in the 1970s when focus shifted onto good engineering practices.
  Something similar could happen again today."

## Why it matters

This is the skeptic's counterweight to the two practitioner captures in this batch,
[[Avi Chawla - Anatomy of an AI Software Factory]] and [[Michal Przadka - I Am a Factory Worker Now]].
The historical record (Hitachi's gains from training, SDC's collapse on an unfamiliar domain) suggests
that what the [[AI-Native Software Development Lifecycle]] calls a factory may succeed for the same
reasons as good engineering practice and fail where requirements are unclear. Horthy's abandoned dark
factory is a concrete failure case for fully autonomous pipelines. The claim that loop engineering is
"gone" bears directly on [[Loop Engineering]].

## Tensions / open questions

- **Is loop engineering dead?** Orosz says harnesses absorbed it, but the vault's [[Loop Engineering]]
  page, and Przadka's shifts and goal-staleness problems, treat loop design as ongoing work above the
  harness. Both can hold: simple loops became a command, while multi-agent, long-running ones still need
  design.
- **Internal inconsistencies.** The outline says "The world's first 'Software Factory' was built and
  abandoned in 1976", while the body credits Hitachi with the "first-ever" factory and dates SDC's to
  1976–1978. The outline places Ralph loops "early this year", the body in mid-2025. Chawla dates
  Hitachi's Software Works to 1969.
- **Lauren Tan's figure** of 10,000 PRs per month differs from Chawla's about 11,000 in October; both are
  secondhand, and her affiliation is given as Grok Bot here and SpaceX in Chawla.
- **Which "Factory"?** The outline's vendor "Factory" may be [[Factory AI]], but the truncated capture
  does not say.
- **Verdict without measurement.** "Improved developer tooling" is a judgment from Orosz's reporting, not
  from outcome data, and the truncated sections may qualify it.

## Affected pages

- [[AI-Native Software Development Lifecycle]]
- [[Loop Engineering]]
- [[Lauren Tan]]

## Raw capture

- [[knowledge-base/raw/sources/What’s a “software factory” anyway]]

## Citations

- Canonical URL: <https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory>
- By Gergely Orosz, published December 8, 2026; captured December 10, 2026.
- **Truncated capture.** The body ends at "## 4. Vendors start selling software factories"; sections 4–7
  (likely paywalled) are summarised only from the article's outline and are marked as such above.
- The capture spells Bemer's name "Bremer" once; this summary uses "Bemer", as in the rest of the text
  and the linked archive.
- A Pragmatic Summit promotion at the top of the capture is excluded.
- The original title uses curly quotes; the summary filename uses straight ASCII.

## Related pages

- [[AI-Native Software Development Lifecycle]]
- [[Loop Engineering]]
- [[Lauren Tan]]
- [[Grok Bot]]
- [[Factory AI]]
- [[AI Code Review]]
- [[Context Engineering]]
- [[Coding Agent Harness]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Michal Przadka - I Am a Factory Worker Now]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[Geoffrey Huntley - The Answer to AI Is Engineering]]
- [[AI Builder Club - Peter Steinberger's Loops or Graphs Tweet (2026)]]
- [[Adam Faik - How to Build an AI-Native Software Factory]]
- [[Nikolas Göbel - Informal Verification]]
