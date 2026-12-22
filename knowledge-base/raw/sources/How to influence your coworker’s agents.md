---
title: "How to influence your coworker’s agents"
source: "https://www.sitongpeng.com/writing/how-to-influence-your-coworkers-agents?utm_source=tldrnewsletter"
author:
  - "[[@sitong]]"
published: 2026-12-20
created: 2026-12-22
description: "Rules in AGENTS.md are either ineffective micromanagement or context bloat. Here's how codebase patterns and static analysis steer your coworkers' agents at scale."
tags:
  - "clippings"
---
I don’t want to ship slop.

When it’s just my agent, I can babysit it - correct a habit, invoke a skill, or catch questionable output during review. The harder problem is working in a team where everyone’s agents are shipping into the same repos every day and none of them can see my prompts.

There are easy ways to try to steer agents across a team. Most either don’t work or don’t scale.

## Avoid micromanaging

- Manual intervention via a prompt
- Manual intervention via a skill
- Automatic directive via `AGENTS.md` locally
- Automatic directive via `AGENTS.md` in your team workspace

None of these scale well. They either keep you in the loop, fail to steer your coworkers’ agents, or lose effectiveness over time.

If you take one thing from this post: rules in `AGENTS.md` are either ineffective micromanagement or context bloat.

## So what’s scalable?

Agents work like humans, just faster. They’ve been trained not to go down rabbit holes, so they copy nearby patterns and cut corners to reach a solution.

**You want the right decision to be the easy decision for your agents.**

I subscribe to Lauren Tan (poteto)’s school of thought: agent trust starts in the codebase and static analysis layers. Together, those two layers form a flywheel that steers your coworkers’ agents.

![Diagram from Lauren Tan's All Code is Slop (Except Mine) talk: agent trust is earned in the codebase and static analysis layers first](https://www.sitongpeng.com/media/how-to-influence-your-coworkers-agents.webp)

*Image source: [Lauren Tan, “All Code is Slop (Except Mine)”](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine), AI Engineer*

In the codebase, we want opinionated architecture with (1) plenty of good examples and (2) zero bad ones. Like humans, agents follow local conventions and copy pasta when planning and implementing. Make it easy for them to match your standards.

Static analysis in CI is a great place to guide agents toward the right decisions.

- Deterministic - runs quickly and cheaply, so we can run it frequently.
- Expressive - custom lint rules catch undesired behavior.
- Targeted - violations can point agents toward the preferred solutions.

## How I’ve done this in practice

I recently used these principles on a code gardening project at work. We had 24,000 type assertions in our TypeScript tests, growing by 3,000 a month. I drove that count to zero and steered everyone’s agents away from the pattern, all while normal development continued during a regular work week.

Here’s how I did it, in four phases:

- **Build the right patterns in the codebase.** This meant wiring all our tests through `tsc` and building a library of reusable, well-typed mocks for frequently tested systems.
- **Freeze existing violations with a lint rule.** In practice, this meant writing a script to generate a baseline file mapping each filename to its count of type-assertion violations.
- **Point the lint rule at the right behavior.** Blocking the wrong pattern isn’t enough, agents will just work around it or invent a new bad one. My rule pointed agents to the mock libraries to find or add a typed mock instead of using type assertions.
- **Sweep through violations and clean them up.** Removing the bad examples leaves agents with only good ones to copy. Do this well and you’ll barely need the lint rule. Agents will do the right thing the first time, and the rule only stays around to catch rogue ones.

## That’s how you win coworkers and influence agents

This combination of codebase refactoring and static analysis gates is a reliable way to influence your coworkers’ agents. It’s also the clickbait title I gave this article 😈. My real goal is to spread code gardening 🌱 and tidy code.

Please give these techniques a try and let me know how they work for you! Happy gardening:)

## Resources

Lauren Tan “All Code is Slop (Except Mine)” - [https://ai.engineer/talks/O\_zcc6Xl12g-all-code-is-slop-except-mine](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)