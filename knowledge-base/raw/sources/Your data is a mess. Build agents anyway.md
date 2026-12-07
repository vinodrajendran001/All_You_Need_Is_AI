---
title: "Your data is a mess. Build agents anyway."
source: "https://www.sectionai.com/blog/your-data-is-a-mess-build-agents-anyway"
author:
  - "[[Michael Domanic]]"
  - "[[Section Head of AI]]"
published:
created: 2026-12-07
description:
tags:
  - "clippings"
---
December 4, 2026

[![hero image for blog post](https://cdn.prod.website-files.com/69b2e3ac50e9b987b57f1aa2/6b12dc28e5ebc8488590ea04_Screenshot%202026-12-04%20at%209.21.56%E2%80%AFAM.png)](#)

*By Michael Domanic, Section Head of AI*

I keep hearing the same thing from enterprise leaders, usually right after they say how excited they are about agents. “We'd love to build them, but our data isn't ready.”

Garbage in, garbage out has been the first rule of enterprise analytics for as long as most of us have been working. So it makes sense that people are nervous.

But waiting is the wrong move for two reasons.

**One, a company that holds off on agents until its data is “in order” has made a decision to never build agents**, because the data will never be clean. Yes, the data can be better organized to optimize for agentic performance, and you should work towards that goal, but you’re never going to get it perfect. Every large organization I've partnered with or have worked within has had messy data, and every one of them still will in five years.

**Two, many companies are applying old and outdated thinking about data cleanliness to AI.** Data cleanliness isn’t irrelevant, but it’s not nearly as relevant as it used to be (more on this in a second).

The window to sort this out is short. My view is that enterprises have about six months. If you reach the end of Q2 2027 still debating which systems you're comfortable connecting, you will be too far behind the companies moving today to catch up.

Plenty of smart data leaders will disagree with me and say the foundation has to come first. I understand the instinct. I think it's wrong, and I think it will cost the companies that follow it more than any bad agent output ever could.

## What “data cleanliness” means in the age of AI

“Garbage in, garbage out” still applies, but AI changes what counts as garbage. In traditional software and BI, cleanliness largely meant data that fit a defined structure and followed consistent rules. With AI, cleanliness also means information that gives the model a trustworthy, unambiguous basis for answering.  
  
In traditional software and BI, clean usually meant structured, standardized, and valid. Think of a sales dashboard. You needed:

- Dates in a consistent format.
- Customer names matched to the right customer IDs.
- Duplicate transactions removed.
- Missing values handled.
- Consistent definitions of "revenue," "customer," and "closed deal." The software followed predetermined rules. If one system recorded dollars and another recorded cents, your totals could be wrong. If customer names didn’t match, a join could fail.

With AI, information can be messy in format and still useful, or coherent in format and still dangerous. You don’t usually need it to be structured - but you do need a way for it to tell the difference between an old document vs. a new one, or a final piece of work vs. someone brainstorming.

![](https://cdn.prod.website-files.com/69b2e3ac50e9b987b57f1aa2/6b12dedc8a00c2eaa8c27d3b_Screenshot%202026-12-04%20at%209.39.57%E2%80%AFAM.png)

The shift is from making data *easy to process* toward making information *safe to interpret.* Clean now means current, attributable, relevant, and explicit about what is fact, what is tentative, and what wins when sources conflict.

## Five ways to build reliable agents on messy data

Most enterprises I talk to describe some version of the same three issues.

The first: Their systems disagree with each other.

The second: They have years of outdated context lying around.

And third: their information is spread across so many tools that nobody can say with confidence where the authoritative version of anything lives.

The standard answer to all of this is a data overhaul - but that usually takes years. AI models now take a major step forward every few months.

You can build reliable agents on the data you have today, as long as you design them for that data. Here are five ways to do it.

### 1\. Start where the mess doesn't hurt you

Language models are at their best reading messy human material: call transcripts, email threads, contracts, support tickets, meeting notes, etc. They don’t need that content to be “clean” in the database sense.

Many of the highest-value first agents live on this layer. At Section, we have an agent that turns customer calls into account intelligence, one that triages inbound requests, and one that drafts proposals from the hundred we've already written. A company can get real value from all of these while its ERP stays a disaster, so start here.

### 2\. Give agents broad context, and teach them how your people judge it

The instinct is to limit an agent to a few clean sources. That gives up most of the value, because the important signals in a business sit in the connections between systems. You can get some information from a support complaint, but you get a much clearer picture when you combine it with a frosty sales call and a slipping renewal date.

The solution is to give broad access, then give the AI guidance on how to identify bad and outdated data.

Ask the people who work in these systems how they decide what to trust, then write those rules into the agent's instructions: which source wins when two disagree, how to treat old documents, and when to flag a conflict instead of picking a side. The teams that use that data should be able to document those judgement calls within a week.

### 3\. Make cleaning the data the agent's first job

Some of the best early agents exist to fix the data. A CRM hygiene agent can flag duplicate accounts, stale contacts, and opportunities whose stage contradicts what the customer said on the last call. A reconciliation agent can compare two systems that are supposed to agree and surface every place they don't.

These agents pay off on day one. They are low risk, because a person approves every change. And each one improves the foundation that your later agents will stand on, so the data overhaul starts happening as a side effect of building.

### 4\. Design agents to show uncertainty instead of hiding it

Most of an agent's reliability on imperfect data comes from how you design it. Require it to cite where every claim came from, so a person can check it in seconds. Tell it to say when sources conflict or a field is missing, rather than guessing. Have it produce drafts and recommendations before it takes actions on its own, and give it more autonomy on a task only after it has earned trust there.

An agent that says "the CRM and the contract disagree on the renewal date, here are both" is far more useful than one that confidently picks the wrong one.

### 5\. Measure against today's process, and let the failures set your data roadmap

Your people already make decisions on this same messy data every day, and they get some of them wrong. That is the baseline the agent has to beat, not perfection.

Build a test set from real past cases where you know the right answer, and compare the agent to how your team performs today. Then log every case where the agent got something wrong because of bad data.

Within a couple of months you'll have an evidence-based list of which data problems actually cost you money and which ones never come up.

## What to do this month

If your organization is still on the sidelines because of data, don't wait for the next planning cycle. Here’s what to start now:

- Connect your core data systems in a controlled environment, with a small group of users and read-only access, and start experimenting right away.
- Sit down with the people who work in those systems and document how they decide which data to trust.
- Build your first agents to find the places where your systems disagree with each other.
- Have those agents propose fixes for the problems they find, with a person approving each change.
- Turn what you learn into the instructions for your next set of agents, so each one starts out knowing how to work around the mess.

None of this requires a data overhaul, a new platform, or a budget cycle. It requires deciding that messy data is a design constraint you build around, the way your best people already do. The companies that start this month will have a working agent program before the window closes in June. The ones that wait for next quarter may not get one at all.