---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-03-joshcons0-internal-ai-team
source_title: "How to Build an Internal AI Team From Scratch"
source_author: "@joshcons0"
source_url: "https://x.com/joshcons0/status/2128205536097103969"
tags:
  - source/summary
  - enterprise-ai
  - organization-design
  - ai-economics
source_ids:
  - src-2026-12-03-joshcons0-internal-ai-team
status: active
---

# How to Build an Internal AI Team From Scratch

## Summary

An X article by @joshcons0 on how an
upper-mid-market or enterprise business should stand up an in-house AI engineering function. The
author writes from conversations "with a number of upper-mid-market and enterprise businesses" and
answers nine questions: who to hire first, how to account for the team, who to hire next, where it
reports, how to allocate capacity, how much to reserve for maintenance, when to use external
partners, what the first 12 months look like, and how to evaluate the team. The through-line is that
an internal AI function should be run "with the financial discipline of a standalone business unit",
judged by independently verified economic value rather than by agent counts or usage. It is
prescriptive opinion. Every dollar figure is a constructed example for a hypothetical distribution
business; nothing is measured.

## Key claims

### The first hire is a technical operator, not a technologist

The first hire should be "equally comfortable discussing a departmental P&L with a CFO and discussing
systems architecture with a software engineer". The role runs a business unit with its own budget and
is "held accountable for the economic value those resources generate". The author lists the KPIs such
a person must understand in a distribution business (for example days sales outstanding in accounts
receivable, inventory turnover in procurement, freight expenditure in supply chain, month-end close
duration in financial reporting). The test is whether they can spend two hours with an unfamiliar
department and leave with a workflow map, a view of the systems those workflows depend on, an
automation assessment, "a defensible estimate of the economic opportunity" and a technical plan.

### A ledger per deployment, validated by finance

For every deployment the team should track build cost, recurring infrastructure, inference and
maintenance cost, the target departmental KPI and its baseline, the expected and the actual
attributable improvement, and the time to realise it. The worked example is an accounts-receivable
system that costs **$80,000** to build and **$20,000** a year to run. Returns differ in kind: "A $2M
reduction in outstanding receivables isn't $2M of additional profit. It's a working capital
improvement." Finance should "independently validate the realized value", with the department leader
sharing accountability.

### Small pods with a commercial owner and a technical owner

The starting team is two or three people: the technical operator, a forward-deployed engineer who
works directly with business functions, and a systems engineer for integrations, data infrastructure
and reliability. No dedicated researchers, product managers or departmental AI specialists at first.
As it grows, the team splits into deployment pods with a **commercial owner** (discovery, workflow
mapping, economic underwriting, KPIs, value realisation) and a **technical owner** (architecture,
integrations, testing, deployment, reliability). One strong forward-deployed engineer can hold both
roles early on. The author resists a large centralised team with separate discovery, product,
engineering and implementation functions, because "Every additional handoff creates an opportunity for
business context to get lost."

### Three reporting relationships

Day to day the pod works with the people doing the workflow ("The controller can explain what the
process is supposed to look like. The employees can show what it actually looks like."). An executive
sponsor, "typically the CFO or COO", owns capital allocation. The CIO, CTO or IT director keeps
authority over infrastructure, access controls, data governance and security. The summary rule: the
department owns the operational outcome, the CFO or COO owns economic accountability, IT owns
technical governance, and the AI team owns discovery, implementation and system performance.

### Prioritise by expected net value per engineering week, then by reuse

The team should keep an organisation-wide inventory of opportunities instead of serving "whichever
department is most vocal", scored on expected value, probability, cost, time to value, disruption,
data readiness, an available owner, and reusable components. The worked comparison:

| Opportunity | Annual gross value | Probability | Annual operating cost | Engineering weeks | Net value per engineering week |
| --- | --- | --- | --- | --- | --- |
| Freight auditing | $180k | 85% | $20k | 3 | ~$44,300 |
| Procurement intelligence | $500k | 65% | $50k | 12 | ~$22,900 |
| AR deduction recovery | $300k | 80% | $30k | 6 | ~$35,000 |

The figures are internally consistent (probability-adjusted value minus operating cost, divided by
weeks). Procurement is the largest absolute opportunity, but freight auditing "may be a more
attractive initial allocation". The author calls this "a simplified prioritization metric" that
ignores non-engineering implementation spend, useful life, dependencies and cash-flow timing. The
team should also favour deployments that make later ones cheaper, such as a reliable ERP integration,
and pursue "the sequence of investments that maximizes the return on the organization's entire AI
portfolio".

### Reserve capacity for systems already running

Allocating all capacity to new work is the named mistake, because document formats, ERP versions,
business rules and models keep changing. A suggested starting split for an established team is
**60%** new deployments, **20%** maintaining existing systems, **15%** shared infrastructure and
reusable components, and **5%** experimentation, to evolve with the production portfolio. One metric to
track is the engineering cost of comparable workflows: "If the tenth deployment requires as much
foundational engineering work as the first, the team may not be accumulating the technical leverage it
should be."

### External partners and the first year

External partners make sense for time to value (a backlog of six months against an opportunity worth
**$50,000** a month), specialised skills such as computer vision, cross-industry experience, and
bootstrapping the internal team. The organisation should keep the roadmap, business context, data
governance, architecture standards and accountability for outcomes. The 12-month sketch for a
hypothetical **$500M** distributor runs: hire and set up governance and measurement, then ship one or
two low-disruption systems (months 1-3); build shared infrastructure and "Hire against the
demonstrated bottleneck rather than a predetermined organizational chart" (4-6); add a second pod if
justified (7-9); and re-underwrite the portfolio before growing from three engineers to six or six to
twelve (10-12).

### Evaluate value, velocity, reliability, leverage and capability

The author would not evaluate the team by "how many agents it has deployed, how many employees are
using AI or how many hours its systems have theoretically saved". The five categories are economic
performance relative to fully loaded cost, deployment velocity, system reliability, technical leverage,
and organisational capability. "A team that deploys six reliable systems generating substantial,
independently verified economic value is more valuable than a team that deploys 60 agents whose
contribution to the business is unclear."

## Why it matters

The vault's maturity material asks what an agent system can demonstrate; this source asks who in a
company pays for it, who owns its outcome, and how its value is proven. It is the clearest statement
in the vault of AI adoption as a capital-allocation problem and anchors the proposed
[[Enterprise AI Adoption]] page. Its refusal to count agents agrees with the measures in
[[Agent Workflow Maturity]], and its 20% maintenance reserve treats production upkeep as a standing
budget line rather than an afterthought (see [[AI Agents in Production]] for the operational side).

## Tensions / open questions

- **No outcomes.** The ledger, table and 12-month plan are illustrative. The post reports no deployment
  the author ran and no realised return.
- **Possible interest.** The post speaks as "we" after talks with enterprises, and one section argues
  when to bring in external implementation partners. The capture names no firm, so any commercial
  interest is unstated rather than established.
- **Attribution is the hard part and is left open.** "The actual improvement attributable to the
  deployment" requires a baseline and a way to separate the system's effect from everything else;
  the post assigns validation to finance but gives no method.
- The per-week metric ranks opportunities by engineering time alone; the author concedes it omits
  dependencies, which the next paragraph says should drive sequencing.
- The 60/20/15/5 split is a starting suggestion, not an observed allocation.
- The capture's opportunity table is flattened into one line; the table above is reconstructed from it
  and checked against the stated per-week results.

## Affected pages

- [[Enterprise AI Adoption]]
- [[Agent Workflow Maturity]]

## Raw capture

- [[knowledge-base/raw/sources/How to Build an Internal AI Team From Scratch]]

## Citations

- Canonical URL: <https://x.com/joshcons0/status/2128205536097103969>
- X article by @joshcons0, published 2026-12-03 (source ID date), captured 2026-12-05. The capture
  gives only the handle; no real name or company is stated, so the handle is used as author.

## Related pages

- [[Enterprise AI Adoption]]
- [[Agent Workflow Maturity]]
- [[AI Agents in Production]]
- [[The Beach - Your Agent Team Is Not an Org Chart]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[Michael Domanic - Your Data Is a Mess, Build Agents Anyway]]
- [[swyx - The Case for AI Systems Engineering]]
