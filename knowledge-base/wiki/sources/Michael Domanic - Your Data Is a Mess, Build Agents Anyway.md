---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-04-domanic-messy-data-agents
source_title: "Your data is a mess. Build agents anyway."
source_author: "Michael Domanic (Section, Head of AI)"
source_url: "https://www.sectionai.com/blog/your-data-is-a-mess-build-agents-anyway"
tags:
  - source/summary
  - enterprise-ai
  - data-quality
  - ai-agents
source_ids:
  - src-2026-12-04-domanic-messy-data-agents
status: active
---

# Your Data Is a Mess. Build Agents Anyway.

## Summary

Michael Domanic, Head of AI at Section, argues against the common enterprise position "We'd love to
build them, but our data isn't ready." His two reasons: a company that waits for clean data "has made a
decision to never build agents", because "the data will never be clean"; and leaders are applying "old
and outdated thinking about data cleanliness to AI". He redefines clean data for AI as information
that is "current, attributable, relevant, and explicit about what is fact, what is tentative, and what
wins when sources conflict", then gives five design tactics and a one-month starting plan. It is an
opinion post from a practitioner whose company runs the agents it mentions; there are no measurements,
and his urgency claim (about six months, to the end of Q2 2027) is stated as "My view".

## Key claims

### What changes in "garbage in, garbage out"

In traditional software and BI, clean "usually meant structured, standardized, and valid": consistent
date formats, customer names matched to IDs, duplicates removed, missing values handled, and one
definition of "revenue" or "closed deal", because "The software followed predetermined rules." With
AI, "information can be messy in format and still useful, or coherent in format and still dangerous."
Structure matters less; what matters is whether the model can tell "an old document vs. a new one, or a
final piece of work vs. someone brainstorming". The shift is "from making data *easy to process* toward
making information *safe to interpret*."

He names three recurring enterprise problems: systems that disagree, "years of outdated context", and
information so scattered that "nobody can say with confidence where the authoritative version of
anything lives". A data overhaul "usually takes years", while models improve "every few months".

### Five tactics for agents on messy data

1. **Start where the mess doesn't hurt.** Language models handle "call transcripts, email threads,
   contracts, support tickets, meeting notes". Section's own examples are agents that turn customer
   calls into account intelligence, triage inbound requests, and draft proposals "from the hundred
   we've already written", all useful "while its ERP stays a disaster".
2. **Give broad context and teach how people judge it.** Restricting an agent to a few clean sources
   "gives up most of the value", because signals sit in connections, such as a support complaint plus
   "a frosty sales call and a slipping renewal date". Ask the people who use each system how they
   decide what to trust, and write the rules into the agent's instructions: "which source wins when two
   disagree, how to treat old documents, and when to flag a conflict instead of picking a side". He
   says teams "should be able to document those judgement calls within a week".
3. **Make cleaning the data the agent's first job.** A CRM hygiene agent flags duplicates, stale
   contacts and opportunities whose stage contradicts the last call; a reconciliation agent compares two
   systems that should agree. They are "low risk, because a person approves every change", and the
   overhaul "starts happening as a side effect of building".
4. **Show uncertainty instead of hiding it.** Require a citation for every claim, have the agent say
   when sources conflict or a field is missing "rather than guessing", produce drafts before actions,
   and extend autonomy on a task "only after it has earned trust there". An agent that says "the CRM
   and the contract disagree on the renewal date, here are both" beats one that "confidently picks the
   wrong one".
5. **Measure against today's process.** People already decide on the same messy data and get some
   decisions wrong: "That is the baseline the agent has to beat, not perfection." Build a test set of
   past cases with known answers, compare the agent with the team, and log each data-caused error.
   "Within a couple of months" this yields "an evidence-based list of which data problems actually cost
   you money and which ones never come up."

### The one-month plan

Connect core systems "in a controlled environment, with a small group of users and read-only access";
document how people decide which data to trust; build first agents to find where systems disagree;
have them propose fixes with a person approving each; and feed what is learned into the next agents'
instructions. None of it "requires a data overhaul, a new platform, or a budget cycle". Messy data is
"a design constraint you build around, the way your best people already do."

## Why it matters

The post moves the data-readiness question from the data platform to the agent's instructions. Its
central mechanism, interviewing the people who work in a system and writing their trust rules into the
agent, is a fourth route to the encoded organisational judgement described in
[[Institutional Knowledge Agents]], and its agents that find disagreements between systems use the
assistant as a data-quality instrument, as Uber's Genie uses answer failures to score documents. Its
"baseline is today's process, not perfection" rule and its six-month urgency feed the proposed
[[Enterprise AI Adoption]] page. Drafts first and autonomy earned per task match the evidence-gated
autonomy in [[Agent Workflow Maturity]].

## Tensions / open questions

- **The window is asserted.** "about six months" and "before the window closes in June" carry no
  evidence; Domanic concedes "Plenty of smart data leaders will disagree with me".
- **Broad access versus least privilege.** Tactic 2 recommends broad access, softened in the plan to
  read-only access for a small group. The post does not discuss permissions beyond that, which the
  vault's [[Multi-Tenant Agent Architecture]] and [[Agent Security and Governance]] pages treat as
  central.
- **Trust rules in prose are untested.** Whether written "which source wins" rules are followed
  consistently is not measured; the vault has evidence that persisted instructions are not always used.
- **Tactic 1 sidesteps rather than answers the objection.** Starting with transcripts and documents
  avoids structured systems instead of showing agents can work on a broken ERP.
- **Vendor context.** Section publishes the post and runs the cited agents; no outcome data for them is
  given.

## Affected pages

- [[Institutional Knowledge Agents]]
- [[Enterprise AI Adoption]]
- [[Agent Workflow Maturity]]

## Raw capture

- [[knowledge-base/raw/sources/Your data is a mess. Build agents anyway]]

## Citations

- Canonical URL: <https://www.sectionai.com/blog/your-data-is-a-mess-build-agents-anyway>
- Blog post on Section's site, byline "By Michael Domanic, Section Head of AI". The capture's
  `published` field is empty; the body is dated December 4, 2026, which is used for the source ID.
  Captured 2026-12-07. The capture's author list also contains "Section Head of AI" as a separate
  entry, which is the byline's job title rather than a second author.

## Related pages

- [[Institutional Knowledge Agents]]
- [[Enterprise AI Adoption]]
- [[Agent Workflow Maturity]]
- [[ByteByteGo - How Uber Built a Genie to Answer Questions Correctly]]
- [[Meta - An Organizational Second Brain]]
- [[Jina Yoon - We're Building Multiplayer AI]]
- [[Retrieval-Augmented Generation]]
- [[@joshcons0 - How to Build an Internal AI Team From Scratch]]
- [[Greg Isenberg - How to Get Dangerously Good with AI Agents]]
