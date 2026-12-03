---
title: "Your agent team is not an org chart"
source: "https://thebeach.dev/posts/agent-human-team-topology-roles/?utm_source=tldrnewsletter"
author:
published: 2026-12-02
created: 2026-12-03
description: "Start with one agent carrying a change from requirement to verified code. Where it struggles can tell you when to split the work, who needs independent authority and what a human should review."
tags:
  - "clippings"
---
*The topology of human-agent teams, part one*

A pattern keeps showing up in enterprise AI programmes.

Someone proposes bringing agents into the software development life cycle (SDLC). The architecture diagram appears shortly afterwards. There is a requirements agent, an architecture agent, a developer agent, a testing agent and perhaps a security agent. Work moves between them in roughly the same order that it moves between teams today.

It is an understandable design. Enterprises already have requirements processes, architecture reviews, development teams and test functions. Mapping agents onto those structures makes the proposal easier to explain. It also makes procurement and governance feel familiar.

But I think we should be more suspicious of this instinct.

A general-purpose coding agent can already investigate a requirement, inspect a repository, propose a design, implement a change, write tests, run them, repair failures and update documentation. It will not do all of these things reliably without supervision. Neither will a newly formed human team. The important point is that these activities do not inherently require separate agents.

Treating the current org chart as the natural architecture for agent-enabled development risks rebuilding yesterday’s handoffs with more expensive technology.

## What the bitter lesson does—and does not—tell us

Rich Sutton’s [“The Bitter Lesson”](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) describes a recurring pattern in AI research: methods that build in human knowledge often produce useful short-term gains, but general methods that can take advantage of increasing computation tend to win over time. Sutton particularly emphasises search and learning.

This is not a theorem about software organisations. It does not prove that one generalist agent will outperform several specialised agents on your next delivery. Applying it directly to team design would be sloppy.

It is still a useful warning.

When we hard-code today’s professional boundaries into an agent architecture, we are embedding human knowledge about how work is organised. We are deciding in advance that understanding requirements, shaping an implementation and verifying the result are different identities rather than activities that a capable participant might move between.

That may be appropriate in some circumstances. It should not be the default simply because the boxes are familiar.

The more durable investment is usually elsewhere: better tools, accessible repositories, useful specifications, fast feedback, executable checks and environments in which an agent can learn what happened when it tried something. Those improvements help general and specialised agents alike. They also survive changes in model capability.

## Process is not a staffing model

Spec-driven development is sometimes pulled into the same discussion, but the two concerns are separable.

[GitHub’s Spec Kit](https://github.com/github/spec-kit), for example, provides a process for moving from specification to plan, tasks, implementation and convergence. It also supports bug fixing and idea assessment. Nothing in that model requires a separate permanent agent for every stage. The same coding agent can participate throughout, with a human reviewing the artifacts and evidence along the way.

That distinction matters.

A specification can be a shared coordination artifact without becoming a handoff between occupational tribes. A plan can help one agent maintain coherence just as easily as it can coordinate ten agents. A test can provide an independent check without needing to be owned by an agent called “QA”.

The SDLC describes responsibilities and feedback loops. It does not tell us how many participants we need, human or otherwise.

## The handoff tax still applies

A feature rarely fails because nobody performed an activity called “architecture” or “testing”. It fails because the implementation does not satisfy the actual need, an assumption was lost between stages, or the verification does not exercise the behaviour that matters.

Every handoff creates another opportunity for that to happen.

A generalist agent working through a vertical slice can retain the thread between intent, implementation and evidence. When a test fails, it can revisit the design. When the repository reveals an awkward constraint, it can revise the plan. When the requirement turns out to be ambiguous, it can ask a question before building the wrong thing.

This continuity is not guaranteed. Long contexts degrade, agents pursue bad hypotheses and generated tests can repeat the same misunderstanding as the code. But adding more role-specific agents does not remove those problems. It introduces additional context boundaries through which the original intent must travel.

The research gives us reasons to be cautious in both directions.

A 2026 study of 106 papers on LLM-based multi-agent systems for software engineering found that role-based cooperation was the most frequently used design pattern. Code generation was the most common task, and improving generated-code quality was the most common rationale. That tells us role-based designs are popular. It does not establish them as the natural maturity endpoint.

Meanwhile, the researchers behind [“Why Do Multi-Agent LLM Systems Fail?”](https://arxiv.org/abs/2503.13657) assembled more than 1,600 annotated traces across seven frameworks. Their taxonomy identifies 14 failure modes grouped into system-design problems, inter-agent misalignment, and task verification. The opening observation is uncomfortable: performance gains from multi-agent systems on popular benchmarks are often minimal.

More participants mean more coordination. That is true for humans and agents.

## Generalists are a serious baseline

The alternative is not an agent with a magical prompt and unrestricted production access. It is a general-purpose participant with a bounded task, useful tools and strong feedback.

[OpenHands](https://arxiv.org/abs/2407.16741) is a useful research example. Its generalist CodeAct agent can communicate with people, edit files, execute commands and browse the web through a common action space. The platform was evaluated across 15 tasks spanning software engineering, web browsing and other forms of assistance. This is a different architectural bet from recreating a software company out of prompted personas.

The [Agentless](https://dl.acm.org/doi/10.1145/3715754) work makes a related but distinct point. Its authors replaced open-ended agent behaviour with a straightforward sequence of localisation, repair and patch validation. At the time of submission, this comparatively simple approach achieved the best reported result among the open-source systems they compared on SWE-bench Lite, at low cost. That result is tied to its benchmark and point in time, but it remains a good reminder that architectural sophistication is not the same thing as effectiveness.

Neither paper settles the single-versus-multi-agent question. They do something more useful: they prevent us from treating the elaborate option as the obvious starting point.

There is also evidence on the other side. A 2026 evaluation across 12 real-world Java projects found that agentic approaches with reflective assessment produced better structure and scenario representation for medium and complex systems, while standalone LLMs performed well on trivial and simple ones. The agentic approach could also over-engineer simple applications.

That is the pragmatic position. Use the simplest topology that completes the work safely. Add structure when the work and the evidence justify it.

## Specialise the constraint, not the job title

There are good reasons to introduce separate agents.

Independent test design can reduce the chance that implementation and verification share the same assumptions. A security reviewer may need different context and permissions. Parallel investigators can explore alternatives faster than one sequential process. A long-running task may exceed a practical context window. Some tools and data should only be available to tightly constrained participants.

These are specific engineering reasons. They are stronger than “we have a QA department, so we need a QA agent”.

It also helps to separate four things that architecture diagrams often bundle together:

- **Activity:** what needs doing, such as clarifying a requirement or testing a change.
- **Context:** what information and history the participant can see.
- **Authority:** what the participant is allowed to change or approve.
- **Accountability:** who answers for the outcome.

A single agent can perform several activities while operating under restricted authority. Two agents can use the same model but receive different evidence. A human can remain accountable without personally performing every review. Separation of duties may require separate approval, but it does not automatically require a cast of permanent personas.

This is where experienced engineers should feel at home. We already know that modularity can reduce coupling or create distributed complexity. Agent topologies have the same trade-off.

## A better maturity model

Agent-enabled development maturity should not be measured by counting role-specific agents. I would look for four increasingly useful capabilities.

**1\. Complete a vertical slice.**  
Can the human-agent team move from a bounded need to a working change, including the tests, documentation and operational updates that the change requires?

**2\. Produce evidence, not just output.**  
Can it show which requirements were addressed, what was run, what failed, what changed as a result and what remains uncertain?

**3\. Adapt the topology to the work.**  
Can a generalist carry the coherent core while additional participants are introduced for parallel exploration, independent verification or restricted authority? Or does every task have to pass through the same assembly line?

**4\. Improve the delivery system.**  
Do failures lead to better tests, clearer contracts, safer tools and shorter feedback loops? Or does the organisation respond by adding another agent and another prompt?

You can observe each of these capabilities in a single change. Counting eight agents tells you little about how that change went.

The measures should be similarly practical: lead time to a verified change, rework, change failures, review effort, recovery time, cost and the frequency with which important context is lost. The number of agents is an implementation detail.

This also fits the broader delivery evidence. The [2025 DORA report](https://dora.dev/dora-report-2025/) describes AI primarily as an amplifier of an organisation’s existing strengths and weaknesses, with the greatest returns associated with improvements to the underlying organisational system rather than the tools alone. DORA also reports associations between greater AI adoption, improved throughput and increased instability. Faster production without a corresponding verification system is not maturity.

## Start smaller than the diagram

My default starting point is now fairly simple: one capable generalist, a vertical slice of real work, a shared and inspectable record, fast executable feedback, and clear human accountability.

Then watch where it fails.

If independent verification catches repeated blind spots, add it. If two investigations are genuinely parallel, parallelise them. If a participant needs dangerous privileges, isolate them. If the task cannot retain enough context, improve the artifacts and boundaries.

Do not begin with the org chart and then search for work to keep it busy.

The interesting questions in human-agent team design are not how many agents we have or what job titles we gave them. They are where context lives, how decisions travel, which feedback can be trusted, and how responsibility moves between people and machines.

That is the topology worth designing.