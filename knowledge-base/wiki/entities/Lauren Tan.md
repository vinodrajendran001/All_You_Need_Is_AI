---
type: entity
created: 2026-12-11
updated: 2026-12-24
entity_kind: person
tags:
  - entity
  - person
  - coding-agents
  - verification
source_ids:
  - src-2026-12-07-avi-chawla-ai-software-factory
  - src-2026-12-08-gergely-orosz-software-factory
  - src-2026-12-08-ryan-mccue-tokens-verification
  - src-2026-08-22-grok-bot-systems-engineering-working-note
  - src-2026-12-09-kieran-gill-state-of-agentic-engineering
  - src-2026-12-06-michal-przadka-factory-worker
  - src-2026-12-20-sitong-influence-coworkers-agents
status: active
---

# Lauren Tan

## What it is

An engineer cited across several December 2026 sources as an unusually high-throughput user of coding
agents and an advocate of verification over "factory" framing. The vault has no first-party material
from her; everything here is secondhand. Sources describe her differently:
[[Avi Chawla - Anatomy of an AI Software Factory]] calls her "Lauren Tan (aka potato), a principal
engineer at SpaceX", and [[Gergely Orosz - What's a Software Factory Anyway]] calls her "the most
prolific contributor to Grok Bot". [[Ryan McCue - Most of My Tokens Go to Verification Now]] links
her `pstack` skills in Cursor's plugins repository, and the raw capture behind
[[Grok Bot Systems Engineering Working Note]] calls her a "Cursor engineer" who spoke at an August 2026
[[Grok Bot]] workshop.

## Why it matters here

She is the reference point for two claims that recur in the vault's coding-agent pages:

- **Throughput with low reverts.** Chawla: she "shipped 3,127 pull requests to production in
  October. Her team shipped about 11,000 that month, and roughly half a percent of them were
  reverted." Orosz's outline: her team "got to 10,000 PRs per month" through "engineering rigor,
  static analysis, verification, and formal methods". The Grok Bot working note's capture gives an
  earlier, smaller self-report from the August workshop: waking to about 20 agent-authored changes
  already merged, "roughly 1,000 changes in the prior month", and more than 600 changes used to refactor
  Grok Bot into a stricter architecture, which the note itself says "should not be treated as a
  universal benchmark".
- **Verification as the main spend.** McCue reports her saying in a talk that "about 70% of her
  tokens go to verification", and used it as the reference line for auditing his own logs (see
  [[Agentic Testing]] and [[AI Code Review]]).

Chawla adds that in her talk ("All Code Is Slop (Except Mine)", AI Engineer Code Summit) every
correction becomes a deterministic check, so her review "has shrunk to looking at the evidence those
checks produce." The Grok Bot working note's capture describes the same habit earlier: she built
PStack "by observing agent failure modes and encoding durable responses", and it quotes her: "The most
important skill that you should have in your toolbox when you work with agents is verification."
Orosz reports that she says the "software factory" phrase "should be retired" (see
[[AI-Native Software Development Lifecycle]]).

## Notes

- All figures are secondhand relays of talks; the vault has not watched them. The PR counts differ
  (about 11,000 in October versus 10,000 per month, and about 1,000 changes in the month before
  August in the working note) and none of the sources gives a primary citation. The counts may cover
  different periods, people (her versus her team) and units (pull requests versus changes).
- Affiliation differs by source (SpaceX in Chawla; Grok Bot in Orosz; Cursor in McCue's link and the
  working note's capture). Left unresolved.
- Her section of the Orosz article is beyond the truncated capture; only its outline was available.
- The working-note details above come from its raw capture; the summary itself records only that the
  note's reference list cites "talks by Lauren Tan". The note is unattributed and disclaims official
  status.
- Possibly the "Poteto" among the leaders Kieran Gill says the teams he observes follow
  ([[Kieran Gill - The State of Agentic Engineering]]); unconfirmed.
- [[Michal Przadka - I Am a Factory Worker Now]] links the same YouTube talk (at 280 seconds) without
  naming her.

## Changing the examples that future agents copy

[[@sitong - How to Influence Your Coworker’s Agents]]

The author credits Tan's talk for putting codebase conventions and static analysis first, then describes
a separate team's typed-mock migration. The 24,000 type assertions removed from tests belong to that
implementation, not to Tan's reported throughput figures.

## Related pages

- [[Agentic Testing]]
- [[AI Code Review]]
- [[AI-Native Software Development Lifecycle]]
- [[Grok Bot]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[Grok Bot Systems Engineering Working Note]]
- [[Kieran Gill - The State of Agentic Engineering]]
- [[Michal Przadka - I Am a Factory Worker Now]]
