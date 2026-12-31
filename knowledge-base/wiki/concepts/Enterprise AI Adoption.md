---
type: concept
created: 2026-12-11
updated: 2026-12-31
tags:
  - concept
  - enterprise-ai
  - ai-strategy
source_ids:
  - src-2026-12-03-joshcons0-internal-ai-team
  - src-2026-12-04-domanic-messy-data-agents
  - src-2026-12-07-swyx-ai-systems-engineering
  - src-2026-11-11-wills-levels-agentic-engineering
  - src-2026-12-02-the-beach-agent-team-not-org-chart
  - src-2026-10-19-bytebytego-uber-genie
  - src-2026-12-10-yehuda-cohen-outrun-ai
  - src-2026-12-16-gergely-orosz-angie-jones
  - src-2026-12-24-gil-ai-acceleration
  - src-2026-12-23-eaternity-aws-hetzner
  - src-2026-12-30-annelies-gamble-what-ai-needs-next
  - src-2026-12-28-watkins-robot-billion-tokens
  - src-2026-12-30-naivefoal-excited-to-be-unemployed
status: active
---

# Enterprise AI Adoption

## Definition

How an organisation turns access to AI models and agents into verified business value: who owns the
work, how it is funded and prioritised, what data and policy conditions it needs, and how its return
is measured against the process it replaces. The page covers the organisational layer around agent
systems, not the systems themselves.

## Why it matters

Usage numbers are easy to produce and return is not. The vault's sources agree that agent counts,
seat adoption and hours "theoretically saved" are poor measures, and that the binding constraints in
companies are often ownership, review policy, infrastructure and data trust rather than model
capability. Without a page for this layer, those findings sit in maturity and production pages that
ask what a system can demonstrate, not who pays for it and how its value is proven.

## Current synthesis

### Run AI work as an accountable business unit

[[@joshcons0 - How to Build an Internal AI Team From Scratch]] treats an internal AI team as a
business unit judged by "independently verified economic value". The first hire is a technical
operator who can talk P&L with a CFO and architecture with engineers; the starting team is two or
three people; growth is in pods with a commercial owner and a technical owner. Each deployment gets a
ledger (build cost, run cost, target KPI and baseline, expected and actual attributable improvement),
validated by finance. Opportunities are ranked by expected net value per engineering week, then by
reuse. A suggested split for an established team is **60%** new deployments, **20%** maintenance,
**15%** shared infrastructure and **5%** experimentation. The team should not be judged by "how many
agents it has deployed". All figures are constructed examples; nothing is measured. The ledger as an
outer gate on the evidence ladder is discussed on [[Agent Workflow Maturity]].

### The wall is usually organisational

[[Zach Wills - The Levels of Agentic Engineering]] finds the limit by shipping a greenfield prototype
and then a real backlog ticket; at every company the wall "has usually been infrastructure", with
policies ("How many humans have to review a change?") as the other.
[[The Beach - Your Agent Team Is Not an Org Chart]] refuses to count agents, proposes lead time to a
verified change, rework and review effort as measures, and relays the 2025 DORA report's description
of AI as "an amplifier" (the vault has not read DORA).

### A headline rate is not a return

[[ByteByteGo - How Uber Built a Genie to Answer Questions Correctly]] reports a **48.9%** helpfulness
rate with no baseline, which shows the measurement gap the sources above describe: without the prior
process's numbers, a rate cannot be turned into value.

[[Gergely Orosz - Building AI Agents with Angie Jones]] gives an adoption rate that explicitly produced
no return. "At Block, 95% of ~3,500 engineers used AI, but developer velocity stayed flat." Angie
Jones, who led AI education there, found that "at the end of 2025 engineers used AI mostly for
autocomplete". Her team set the goal of agents that "pick up tickets from the board", and "When they
started to make progress on AI agents being more autonomous, engineering productivity rose." The
figures come from podcast show notes that paraphrase the conversation. No velocity metric, period or
productivity number is given, and the transcript was not captured. Block then "laid off 40% of its
staff" in February, which Orosz calls "the biggest AI-related layoff in tech". Jones wondered whether
higher adoption made the cuts larger; the notes leave that open ("We'll never know").

### Data readiness as a design constraint, not a precondition

[[Michael Domanic - Your Data Is a Mess, Build Agents Anyway]] argues that a company waiting for clean
data "has made a decision to never build agents", because "the data will never be clean". The goal
shifts from making data "easy to process" to making it "safe to interpret". His one-month plan is to
connect core systems "in a controlled environment, with a small group of users and read-only access",
document how people decide which data to trust, have first agents find and propose fixes for
disagreements between systems with a person approving each. Separately, he says to measure agents
against a test set of past cases, because "That is the baseline the agent has to beat, not
perfection." He says enterprises have
"about six months", to the end of Q2 2027, stated as "My view" and conceding "Plenty of smart data
leaders will disagree with me". It is opinion from a vendor whose own agents are the examples. The
trust-rule mechanism itself is on [[Institutional Knowledge Agents]].

### Diagnosing the ROI gap as a constraint problem

[[swyx - The Case for AI Systems Engineering]] frames the gap directly: "If AI makes us so productive,
why aren't we all rich yet?", noting "CFOs can't show ROI on exploding AI spend" and relaying a Goldman
Sachs and Federal Reserve estimate of AI "lifting GDP by just 0.1%" in 2026. He proposes four "bounds"
(intelligence, efficiency, context, throughput) to diagnose why AI cannot do a task, and borrows
Goldratt's point that most constraints are "*policy* (org charts, batching rules, rituals, role
handoffs)" rather than physical, which agrees with Wills's walls above. Little's Law adds a warning: if
AI floods work in progress past a capped bottleneck, "cycle time doesn't shrink — it explodes" (see
[[AI Code Review]] for the review-queue version). He pitches "AI Systems Engineering" as the
discipline for this. The essay offers frameworks, not measurements, and its macro figures are relayed.

### Demand for the work agents were expected to replace rose

[[Yehuda Cohen - On Trying to Outrun AI]] is a services-firm account in which demand grew rather than
shrank. After "an initial short lull ... the market quickly rebounded": GPU clusters, cloud
migrations, and AI observability and governance. "As the cost of engineering falls, more projects
become economically worthwhile." Moving from Datadog to open-source observability "often renders a
$1,000,000 observability bill unnecessary", and internal service replacements save "on the order of
hundreds of thousands of dollars". Customers are moving from "an expensive SaaS or PaaS offering" to
self-run open source. Evaluation was rewritten around satisfaction of three customer classes, after
which "team morale has surprisingly risen". All figures are unquantified anecdotes from the author's
employer, so this adds a reported direction to the open question on realised returns, not a measured
return.

## The delay before deployment and the bill afterwards

[[Elad Gil - AI 10X Acceleration in 2027]]

The forecast separates awareness lag from deployment lag. If the team already knows what a model can do,
an adoption campaign may leave the expensive step untouched: changing who owns the work and how its
output is checked.

[[Eaternity - From AWS to Hetzner in Three Weeks]]

Separate the cost of writing a migration from the cost of owning it. The projected 84% saving uses the
actual October AWS bill, not the lower estimate for a tuned AWS setup. It excludes an estimated one to
one and a half engineer-days per week, and nothing here isolates the contribution of agents.

## A changed workflow, a willing user and a paid workload

[[Annelies Gamble - What AI Needs Next]] relays managers' arguments for reorganizing work around AI rather than adding a tool to an
unchanged process. [[naivefoal - Why Is Everyone Excited to Be Unemployed]] describes the same kind of reorganization from inside an unnamed software
team, where some welcomed the change and others feared it. A mandate can move adoption counts
without resolving whether the work improved.

In [[David Watkins - What a Robot Does with a Billion Tokens a Day]], rising raw token volume on OpenRouter reportedly coexisted with roughly flat paid spend
through the fall. Neither activity metric answers the outcome question. A useful comparison would
follow a workflow through acceptance, rework and cost per completed job.

## Open questions

- **Attribution has no method.** Every source asks for value measured against a baseline; none says
  how to separate an agent's effect from other changes, or reports doing it.
- **No source reports realised returns.** The vault's adoption material is prescriptive or relayed.
- **Is the six-month urgency real?** Domanic's window is asserted, not evidenced.
- **Who owns data trust rules** once they are written into agent instructions: the department, IT, or
  the AI team?
- **Does the organisational wall move with capability?** If most constraints are policy, model
  improvements alone should not close the ROI gap; no source tests this.

## Related pages

- [[Agent Workflow Maturity]]
- [[AI Agents in Production]]
- [[Institutional Knowledge Agents]]
- [[AI Code Review]]
- [[Agent Observability]]
- [[AI-Native Software Development Lifecycle]]
- [[@joshcons0 - How to Build an Internal AI Team From Scratch]]
- [[Michael Domanic - Your Data Is a Mess, Build Agents Anyway]]
- [[swyx - The Case for AI Systems Engineering]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[The Beach - Your Agent Team Is Not an Org Chart]]
- [[ByteByteGo - How Uber Built a Genie to Answer Questions Correctly]]
- [[Yehuda Cohen - On Trying to Outrun AI]]
- [[Gergely Orosz - Building AI Agents with Angie Jones]]
- [[Annelies Gamble - What AI Needs Next]]
- [[David Watkins - What a Robot Does with a Billion Tokens a Day]]
- [[naivefoal - Why Is Everyone Excited to Be Unemployed]]
