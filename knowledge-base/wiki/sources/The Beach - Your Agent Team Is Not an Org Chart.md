---
type: source-summary
created: 2026-12-04
updated: 2026-12-11
source_id: src-2026-12-02-the-beach-agent-team-not-org-chart
source_title: "Your agent team is not an org chart"
source_author: "The Beach"
source_url: "https://thebeach.dev/posts/agent-human-team-topology-roles/"
tags:
  - source/summary
  - multi-agent
  - agent-topology
  - software-engineering
source_ids:
  - src-2026-12-02-the-beach-agent-team-not-org-chart
status: active
---

# The Beach - Your Agent Team Is Not an Org Chart

## Summary

This essay, part one of a series titled "The topology of human-agent teams", argues against a common
enterprise design for agents in the software development life cycle: a requirements agent, an
architecture agent, a developer agent, a testing agent and perhaps a security agent, passing work "in
roughly the same order that it moves between teams today". The author's view is that this "risks
rebuilding yesterday's handoffs with more expensive technology". The recommended default is "one
capable generalist, a vertical slice of real work, a shared and inspectable record, fast executable
feedback, and clear human accountability", with extra agents added only for specific engineering
reasons once the generalist is seen to fail. The essay is argument, not measurement. It cites
research on both sides and repeatedly hedges its own use of that research. It is unsigned (see
Citations).

## Key claims

### The bitter lesson is a warning, not a proof

Rich Sutton's "The Bitter Lesson" says methods that build in human knowledge often give useful
short-term gains while general methods that use more computation tend to win over time. The author
says this "is not a theorem about software organisations" and that applying it directly "would be
sloppy", but treats it as a warning: hard-coding professional boundaries into agents decides in
advance that requirements, design and verification are "different identities rather than
activities". The durable investment is "better tools, accessible repositories, useful
specifications, fast feedback, executable checks and environments in which an agent can learn",
which help generalist and specialist agents alike and "survive changes in model capability".

### Process is not a staffing model

GitHub's Spec Kit moves from specification to plan, tasks, implementation and convergence, but
"nothing in that model requires a separate permanent agent for every stage". A specification can
coordinate "without becoming a handoff between occupational tribes"; a test can be an independent check
"without needing to be owned by an agent called 'QA'". "The SDLC describes responsibilities and
feedback loops. It does not tell us how many participants we need."

### The handoff tax

Features fail when "an assumption was lost between stages" or verification misses "the behaviour that
matters", and "every handoff creates another opportunity for that to happen". A generalist on a
vertical slice can keep "the thread between intent, implementation and evidence". The author concedes
"long contexts degrade, agents pursue bad hypotheses and generated tests can repeat the same
misunderstanding as the code", but says role agents do not remove those problems and add context
boundaries.

Evidence cited, with the author's own hedges:

- A 2026 study of **106** papers on LLM multi-agent systems for software engineering found role-based
  cooperation the most frequent pattern; this shows popularity, "not ... the natural maturity
  endpoint". The study is not named or linked in the capture.
- "Why Do Multi-Agent LLM Systems Fail?" assembled "more than **1,600** annotated traces across
  **seven** frameworks" and a taxonomy of **14** failure modes in three groups (system design,
  inter-agent misalignment, task verification), observing that multi-agent gains on popular
  benchmarks "are often minimal".

### Generalists are a serious baseline, and the counter-evidence

OpenHands' generalist CodeAct agent works through one action space (talk to people, edit files, run
commands, browse) and was evaluated across **15** tasks. Agentless replaced open-ended agent behaviour
with localisation, repair and patch validation, and "at the time of submission" had the best reported
result among the open-source systems its authors compared on SWE-bench Lite, at low cost. The author
says this is "tied to its benchmark and point in time" and that "neither paper settles the
single-versus-multi-agent question." On the other side, a 2026 evaluation across **12** real-world Java
projects found agentic approaches with reflective assessment gave better structure and scenario
representation for medium and complex systems, while standalone LLMs did well on simple ones and the
agentic approach "could also over-engineer simple applications" (also unnamed in the capture). The
stated position: "Use the simplest topology that completes the work safely."

### Specialise the constraint, not the job title

Good reasons for separate agents: independent test design that avoids shared assumptions, a security
reviewer needing different context and permissions, parallel investigation, work exceeding a practical
context window, and tools or data restricted to tightly constrained participants. These beat "we have
a QA department, so we need a QA agent". Diagrams bundle four things the author separates:
**activity** (what needs doing), **context** (what the participant can see), **authority** (what it may
change or approve) and **accountability** (who answers for the outcome). "Separation of duties may
require separate approval, but it does not automatically require a cast of permanent personas."

### A maturity model that does not count agents

Four capabilities: (1) complete a vertical slice, including tests, documentation and operational
updates; (2) produce evidence, not just output (what was addressed, run, failed, changed, and remains
uncertain); (3) adapt the topology to the work; (4) improve the delivery system, so that failures
produce better tests, contracts, tools and feedback loops rather than "another agent and another
prompt". Proposed measures: lead time to a verified change, rework, change failures, review effort,
recovery time, cost, and how often important context is lost. "The number of agents is an
implementation detail." The essay cites the 2025 DORA report as describing AI as "an amplifier" of an
organisation's strengths and weaknesses and reporting associations between more AI adoption, higher
throughput and more instability.

## Why it matters

[[Multi-Agent Coordination]] and [[Graph Engineering]] already hold the "smallest topology" rule and
evidence that more agents mostly buy speed; this essay applies it to the enterprise habit of mapping
agents onto departments and brings two outside sources the vault had not cited: the multi-agent
failure taxonomy and DORA. Its activity/context/authority/accountability split gives
[[Graph Engineering]] and [[Agent Delegation]] a compact vocabulary for *why* a node exists. Its
four-capability maturity model sits beside the ladders in [[Agent Workflow Maturity]] and rejects
agent count as a maturity signal, and its Spec Kit argument separates the stage list in
[[AI-Native Software Development Lifecycle]] from any staffing plan.

## Tensions / open questions

- **The generalist default is argued, not tested.** No experiment compares one generalist with a
  role-based team on the same work. The cited evidence is mixed, and the author says so.
- **Two of the cited 2026 studies are unnamed and unlinked** in the capture, so their methods cannot
  be checked from the vault.
- **Long-context degradation is conceded but not weighed.** On one task (git-to-zig),
  [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]] found a single agent restarted into eight
  fresh sessions removed the only team premium it saw, attributing long-session losses to stale
  context. That supports "improve the artifacts and boundaries" over adding agents, but it also means
  "one generalist" in practice may need restarts and handoffs to itself.
- **"Anti-Bitter Lesson" arguments now appear twice.** [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
  calls rigid software factories "very anti-Bitter Lesson" on capability grounds; this author is more
  careful, explicitly denying that the lesson proves anything about team design.
- **DORA's association between AI adoption and instability** is relayed in one sentence; the vault
  has not read the report.

## Affected pages

- [[Multi-Agent Coordination]]
- [[Graph Engineering]]
- [[Agent Workflow Maturity]]
- [[AI-Native Software Development Lifecycle]]
- [[Enterprise AI Adoption]]

## Raw capture

- [[knowledge-base/raw/sources/Your agent team is not an org chart]]

## Citations

- Canonical URL: <https://thebeach.dev/posts/agent-human-team-topology-roles/> (the captured link
  carried a `utm_source=tldrnewsletter` parameter, removed here).
- **No author recovered.** The capture's `author` field is empty and the body has no byline. A
  read-only fetch of the canonical page on 2026-12-04 found an empty `author` meta tag and site
  metadata naming the publisher "The Beach"; the site's linked social profiles use the handles
  `jamiebeach` and `jam1eb3ach`, which suggests but does not confirm an author named Jamie Beach. The
  site name is therefore used as author. The fetch confirmed the title and the date December 2, 2026;
  no figures were imported from it.
- Published 2026-12-02 (capture frontmatter); captured 2026-12-03. The `source_id` uses the
  publication date.
- Research named in the essay and relayed, not read by the vault: Sutton's "The Bitter Lesson";
  GitHub Spec Kit; "Why Do Multi-Agent LLM Systems Fail?" (arXiv 2503.13657); OpenHands (arXiv
  2407.16741); Agentless (ACM DL 10.1145/3715754); the 2025 DORA report; and two unnamed 2026 studies.

## Related pages

- [[Multi-Agent Coordination]]
- [[Graph Engineering]]
- [[Agent Workflow Maturity]]
- [[AI-Native Software Development Lifecycle]]
- [[Agent Delegation]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[Ramez Naam - Can a Million AI Agents Create Superintelligence]]
- [[Coding Agent Harness]]
- [[Agent Security and Governance]]
