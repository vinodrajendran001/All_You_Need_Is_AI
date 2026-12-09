---
title: "The State of Agentic Engineering"
source: "https://blog.kierangill.xyz/state-of-agentic-engineering?utm_source=tldrnewsletter"
author:
published:
created: 2026-12-09
description:
tags:
  - "clippings"
---
I wanted to share what I’ve been [seeing in the industry](https://www.youtube.com/watch?v=Z7l1EHfCMU8) from engineers that I respect and who make great products. Agentic development comes with a lot of hype (“software factories”), but there’s also a lot of really impressive work being done with agents.

**Engineering teams are committing directly to main.** There are no PRs or PR reviews. They are practicing something called “trunk-based development”. Their commits are much smaller. They make liberal use of feature flags. In their world, reverting technical debt comes as quickly as committing it.

**Those who still have code review have automated most of it.** Teams have written down their risk tolerance into a document for an agent. Agents then [deem](https://github.com/warpdotdev/common-skills/blob/main/.agents/skills/merge-risk/SKILL.md) whether a PR is risky or safe, and whether it [needs zero, one, or two humans](https://claude.dev/blog/solving-code-review-at-anthropic/) to review. These review agents have access to instrumentation that tells them how a feature is used, whether something can be deleted safely (e.g., the route isn’t being hit), etc.

**Their agents monitor releases.** Their agents have anonymized access to logs, production data, and traces. Fixing production takes less effort than breaking it.

**They aren’t developing locally.** Often, they don’t have a local development server running. Their agents work when their laptop is closed (a very “2026” quirk that we will reminisce). Their agents run in the cloud and have all of the tools needed to write and test software (bash, Chromium, Docker, …). Agents even exercise mobile apps in simulators. Despite agents working in private sandboxes, engineers can still interact with the software they are building over a [private connection](https://ampcode.com/docs/orbs/portals).

**They operate in an extremely high-ownership environment.** Engineers see a problem and fix it, without 3 layers of approval. Engineers have a deep sense of what needs to be built because they are talking directly to customers and the business team.

Whoever prompts a mess cleans it up. People feel comfortable commenting on each other’s work to point out what they could’ve done better.

Ownership doesn’t create boundaries. If someone breaks something and they are unavailable, someone else picks up the fix and gets it out there. (This last aspect reminds me of Blueberry, and our egoless environment for shipping work; something for us to maintain as we scale!)

**They ask absurd things from their agents.** They use the leverage of cheap software to have agents QA their work and attach a video reproduction of the before/after to the PR. They ask for [irrefutable proof](https://x.com/thorstenball/status/2117633844773900543). Their agents build them 50 different permutations of a component, architecture, landing page, etc *and then they throw it away* when they get the answer they wanted. It would be considered torture if they demanded the same from their human coworkers just a few years back.

**They’ve removed themselves from the loop.** They’ve built systems and tools that disintermediate themselves from drudgery or low-skill work so they can focus on more ambitious projects. The “loop” could be tweaking a setting for someone in client success because it’s not available in the UI, or answering a basic question about how something works, or building a small internal tool for another department.

**They snap enterprise tooling into existence.** They care so deeply about quality that they consider [toolmaking](https://www.youtube.com/watch?v=_GpBkplsGus) *sine qua non* to building product. And to support that, they’ve become more ambitious with the tooling they’ve built for themselves. They throw away more tooling than they keep, and they don’t over-engineer, despite their free access to software. They don’t settle for slow tests, or slow build times, or a lack of tooling that prevents keeping production green.

**They constantly reassess what they know about agentic development.** The best tools and workflows change rapidly, so they stay up to date. (E.g., by subscribing to leaders in the field, like Thorsten Ball, Poteto, Matt Pocock, Boris, etc.)

**They value technical expertise.** These organizations are full of the most senior engineers in the industry. And yet they aren’t reading the code (or are claiming to not read the code). So can’t we skip the expense of an engineer in the first place and hire a new grad to take their place? If Anthropic’s products work so well, why have they stopped hiring juniors?

The most senior engineers once spent their mornings, nights, and weekends obsessing over code. They built toy compilers, they watched conference talks, they read books, they found open source codebases of tools or products they loved and read every line, they filled a graveyard with half-built experiments. They’ve seen hundreds of problems, and for each problem, they’ve seen a dozen different ways to solve that problem. This experience builds *intuition*. Great intuition lets you cut the line of “architectural review” and ship faster and higher-quality work. So, these organizations favor experience because that intuition gives them massive leverage.

**These companies are building AI agents.** Of course, the irony of this concentration of talent is that they believe so deeply in an agentic future that they are all building AI harnesses. But that gives everyone else the opportunity to reap the benefits of these skills in other industries. Despite the negative association with *yet another harness*, the products are actually good. Try Amp. Try T3Code. These tools feel great, are fast, do as advertised, and are of high quality. They’re good because they ship quickly and they work directly with customers. They ship so quickly that a detailed roadmap is impossible to maintain or forecast properly. They’ve sanded every imperfection through a relentless use of agents.

## Goals

> This was originally written for our Engineering team. However, after circulating this with some peers outside of our company, I decided to post it on my blog. If you are in a technical leadership position, feel free to copy and modify the goals below to fit your org.

For our 2027 technical roadmap, these are the initiatives I propose we focus on. The purpose of this list is to solicit feedback, ideas, and engineers who are interested in building these capabilities. While we will have a Platform Engineer to help unlock many of these capabilities, I believe platform-level tooling is best built in conjunction with its users.

We can’t, of course, be as aggressive as some companies because we need to be thoughtful of security, reliability, and positive health outcomes for our patients. While we may not automate code review in 2027, we can at least build tooling and systems to decrease code review burden.

**Cloud agents as first-class citizens**

*Goal*: Anyone in product or engineering can get full-stack web development done without having to run the stack locally. This doesn’t mean *kind of* done (I develop in the cloud and then pull code locally to run it), this means the experience of working is far superior in the cloud than it is locally. This means the entire stack: Django, web, mobile, is available to develop locally. This also means that agents can autonomously QA every facet of the application in the cloud: spin up the mobile app, submit a visit, open the EMR in Chrome, triage the visit, etc.

**Background agents**

Today, our agents require *us to* take an action to kick them off. We either have to prompt them in a terminal or open a ticket.

*Goal*: Cloud agents can monitor releases for you, checking logs, traces, database performance, and, when appropriate, visualizing the user interacting with the app (anonymized).

*Goal*: Cloud agents are on-call for us. As soon as a Sev-1 fires, they check logs, database performance, etc and use that information to debug an issue and open a pull request.

*Goal*: Cloud agents monitor internal feedback channels and provide users with help or open a PR to fix the issue.

**Make merging code quick and painless**

*Goal*: We have developed our own standard of "Merge Risk", which is a criteria built after reviewing past PRs and bugs that made it to production. Every PR is tagged with how risky it is to merge.

*Goal*: Similarly, we’ve automated code review for 80% of PRs. We’ve built well-defined standards, backtested them on previous PRs, and have our agents address the comments before an engineer intervenes. Importantly, we’ve done this in a way that doesn’t unnecessarily add ~~slop~~ code to a PR. (Poorly steered agents have a tendency to continuously inflate the LOC on a PR on each review cycle.)

**Technical debt**

If you have been running agents on side projects outside of work, you’ve probably noticed that one-shotting is much more effective when you’ve spent time and care making your codebase well-factored.

> *“Most agents are now better at code review than most humans. And if they’re not better in your codebase, that’s because your codebase sucks, not because the agents suck.” [Theo](https://youtu.be/TFCDWrEBaFM?si=5jLM98e0ZwmPcUYI)*

You may have also seen projects like [SlopBench](https://www.scbench.ai/), which aim to measure how good agents are at maintaining codebases autonomously. They aren’t, yet.

All that to say, engineers are still required to take a step back and ask: how do we decrease the risk of aberrant behavior through better modularity, abstractions, and boundaries?

We used to have a long way to go to move our legacy systems into a cohesive position. But today, agents can get us there quickly and safely - we just need to dedicate our focus to it.

*Goal*: We continue our culture of fixing technical debt as a part of product development. Most technical debt now can be addressed quickly through the use of agents and good commit hygiene (i.e., not trying to land a -21,000 line change in one go). So, engineers find opportunities to gradually pay down debt as they work. When larger debts require dedicated scoping, they get it on the roadmap. Engineers understand how to [measure](https://jackdanger.com/technical-debt-financing/) technical debt so that they choose the biggest bang-for-buck.

*Goal*: Delete all code that isn’t used. This includes product surface areas that are deemed legacy.

*Goal*: Legacy code has been factored into cohesive modules and the service boundaries are enforced through linting.

*Goal*: Data debt is cleaned up. There are no unused tables or columns in the database. We have factored out god-models into logical smaller models, as appropriate. (E.g., breaking up Profile into Doctor and Parent).

**Technical growth**

Beyond this roadmap, I want to invest in every engineer’s technical depth. I considered prescribing a book or course to read at work, but I’ve seen the best success in technical growth when engineers take their education into their own hands. So, please come to me with what you want to learn, and I will continue to provide the resources, funding, and space to get you there.