---
title: "Feature management in the age of AI"
source: "https://refactoring.fm/p/how-to-separate-deploy-and-release?publication_id=64099&post_id=229020512&isFreemail=true&r=3h37kw&triedRedirect=true"
author:
  - "[[Luca Rossi]]"
published: 2026-12-16
created: 2026-12-16
description: "How to keep humans in charge when agents write and ship the code"
tags:
  - "clippings"
---
![Refactoring](https://substackcdn.com/image/fetch/$s_!CR5A!,w_120,h_120,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b19138f-e653-496f-a117-a85305715dba_400x400.png)

Send the gift of Refactoring this holiday season

[Send a gift](https://refactoring.fm/subscribe?gift=true&utm_source=holiday-gifting-header&utm_medium=web)

Hey there! Today we are going to talk about **feature management**, continuing our journey into how the various parts of the dev process are changing with AI.

I also recorded a video version of this! It’s fast-paced and **respects your time**, so let me know what you think about it!

<video controls=""></video>

It’s no secret that, with teams pushing a lot more code than a year ago, each change gets less human attention than it used to. We discussed recently what this does to [review and context](https://refactoring.fm/p/we-are-still-not-giving-agents-good), and then to your [CI/CD pipeline](https://refactoring.fm/p/how-ai-is-changing-cicd), so today I want to look at what happens **after the code is merged**: when a change reaches real users.

Do we need more review? Do we need more tests to keep up? Or do we need a different way to put changes in front of users? We’ll see!

For sure the *release* step, for us humans, looks like the last line of defense – where we are going to keep control for the foreseeable future. But **release** can (and should) be a different thing from **deploy**, and this difference is what feature management is about.

I wrote about this [back in 2022](https://refactoring.fm/p/feature-flags) already, way before AI, and as with many good engineering practices, this is now a topic whose importance has been *amplified* – so here we go again!

To write about this, I looped in [Jonathan Nolen](https://www.linkedin.com/in/jnolen), CPO at [LaunchDarkly](https://fandf.co/3UErCjN). I am a long-time fan of his product, which back then I called “*arguably the most widely used tool for feature flags out there”*. LaunchDarkly indeed started as a tool for feature flags, but today they describe themselves as **the runtime control layer for AI development**.

So here is the agenda for today:

- 🚦 **Deploy is not release** — flags, progressive rollouts and rollbacks, and why they matter more now.
- 🧑✈️ **Where humans sit in the loop** — intent, policy, guardrails, and a simple way to decide which changes need to be reviewed by a person.
- 🧹 **Keep the release factory clean** — flag debt and stale config, and automating the boring parts.
- 🛠️ **How do you implement this?** — build it yourself or use a hosted platform.
- ✅ **A checklist for your release process** — questions any team can ask of its own setup.

Let’s dive in!

---

*Disclaimer: I am thankful to [LaunchDarkly](https://fandf.co/3UErCjN) for partnering on this piece and sharing how they think about release in the age of agents. I am a fan of what they build and you should check it out.*

*However, as always I will only write my unbiased opinion on the practices and tools covered, LaunchDarkly included.*

---

## 🚦 Deploy is not release

Let’s start with definitions:

- **Deploy** – puts new code on production servers
- **Release** – exposes it to users

These are conceptually two different things, even though, in most workflows, they happen at the same time. A way to *decouple* these is, of course, feature flags, that act like a switch between the two.

Back in 2022 I argued that shipping small and often makes systems *more* stable, which is counterintuitive and pretty unique to software, and flags are one of the practices that make it possible. In fact, flags are like the swiss knife of continuous delivery, single-handedly empowering all sorts of good practices, like:

- 🌳 **Trunk-based development** — unfinished work gets merged behind a flag, so there are no long-lived branches.
- 📶 **Gradual rollouts** — a change can go out to 1% of users, then 10%, then everyone, so mistakes get intercepted early, when the blast radius is small.
- 🛑 **Kill switch** — you can *instantly* turn off a feature that misbehaves, without rolling back the code.

None of this is new, but the *volume* has dramatically changed since then. When a person shipped a couple of PRs a day, you could make the argument that feature management was, for most teams, a *nice to have*: you could rely on review and staging to catch most problems, and roll back a whole deploy when something slipped.

With agents, more changes equal more stuff to review, more stuff that can break, or more stuff we may need to rollback. It’s the same argument I used to advocate for [upgrading your CI/CD](https://refactoring.fm/p/how-ai-is-changing-cicd), shifted to production.

This is also why I have been skeptical of leaning on staging alone. In [Do You Need Staging in 2026](https://refactoring.fm/p/do-you-need-staging-in-2026) I wrote that the way out is small diffs, feature flags, progressive delivery and good observability in production, so that problems in prod are smaller, and you are fast at catching them.

So, you can ask yourself the following questions about your setup. For every change that gets released:

1. Can you **control** who sees it?
2. Can you **measure** it on its own?
3. Can you **switch it off** without touching everything else?

If you can, a mistake in agent-written code reaches a small group of users and gets switched off, rather than becoming an incident.

---

## 🧑✈️ Where humans sit in the loop

So, if agents write the code and the release is automated, where do humans fit?

No one would trust a fully hands-off process, where nobody looks at what ships, with anything that matters. Jonathan calls full autonomy *“a seductive trap”*, and it’s the same idea that I explored with Rob Zuber in [The Era of the Software Factory](https://refactoring.fm/p/the-era-of-the-software-factory): we are stopping optimizing individual developers, and start designing the production system as a whole, and the *release* is the part of that system, so, as humans, we need to decide the rules.

In practice, I like to think about changes on a traffic-light scale, based on how much damage they can do:

1. 🟢 **Agents ship and roll out on their own** — e.g. copy changes, internal tools, small UI fixes.
2. 🟡 **Agents ship behind a flag, with automatic rollback and a person watching** — e.g. a new feature for a slice of users.
3. 🔴 **A human approves the rollout** — migration-heavy, hard-to-revert changes: e.g. payments, auth, data migrations.

The classification itself can be automated, too: a system can look at each PR and **classify its risk**, then for the changes that need it add a flag and roll it out against the metrics you define.

And you can start small with the classification as well: at first the system might only make recommendations, with a person approving them, and gradually expand from there as trust builds up. Again, trust in AI systems shouldn’t be blind, or all-or-nothing: you can dial it up and down.

---

## 🧹 Keep the release factory clean

One of the reasons feature flags have never been universally adopted, in human teams, is maintenance. Flags belong to that category of practices, like docs and tests, that only pay off if you are disciplined about them.

In this case, the opposite of discipline is **flag debt**: stale flags, inconsistent naming, and no clear ownership. This is a domain where AI is a double-edged sword:

- **It makes things harder** – because with more changes, you get more flags and more maintenance to do, but also...
- **It makes things easier** – because a lot of this maintenance can now be automated.

My strong opinion here is that these two factors do not weigh the same: maintenance being easier is *immensely* more relevant than changes being more frequent.

Most of this stuff can truly be automated now, making feature flags an absolute no brainer for teams who truly want to ship on-demand, multiple times a day.

Here some strategies that can be easily automated today:

1. **Cleanup branches** — whenever you create a flag, you also open the PR that removes it, and keep it open until you are ready.
2. **A cap on temporary flags** — when you hit the cap, adding a new flag means removing an old one, which you can check at PR time.
3. **Dedicated cleanup** — allocate fixed time to cleanup flags + more mundane maintenance tasks.

Naming discipline also helps: you can bucket flags by module or area, and **separate permanent flags from temporary ones**, so the temporary ones are easy to find and delete.

---

## 🛠️ How do you implement this?

Everything above needs one piece of infrastructure: a system that decides at runtime who sees what, and that you can change without redeploying. You have several ways to get it, on a spectrum that goes from pure building to pure buying.

### 1) Build it yourself

When it comes to building it yourself, I feel this is easier than it used to be.

A basic flag system is a place to store the rules, a function that evaluates them in your code, and a way to change them. With agents writing a first version, this costs a fraction of what it did a few years ago.

The catch is that this kind of system is prone to scope creep. People will ask for A/B tests, then for metrics and targeting, then for audit logs of who changed what, and before you realize it the flag service is a product on its own.

It also needs to be extremely reliable. Once you have flags everywhere, the service gets called all the time, and it easily becomes the system with the highest throughput in your product, while an outage in it can hit everything that depends on it. Keeping it fast and reliable is what makes all of this non-trivial.

### 2) Use a hosted platform

For most teams, this is closer to plumbing than something you want to build an edge on, so a managed service still makes sense, and my take hasn’t changed much since 2022. You can host an open source tool, like [Unleash](https://www.getunleash.io/) or [GrowthBook](https://www.growthbook.io/), or pay for a hosted one.

[LaunchDarkly](https://fandf.co/3UErCjN) is the one we partnered with for this piece, and the one I have personally used the most in the past. It started as a feature flag tool, and the parts that map to the ideas above are:

- **CodeControl** — flags with progressive rollouts, automated rollbacks, observability and experimentation.
- **AgentControl** — changing an agent’s model provider, system prompt and tool access in production, without redeploying.
- **Release Autopilot** — it classifies the risk of each PR, adds a flag when the change needs one and rolls it out against your metrics. Once a release succeeds, it opens a PR that removes the old code and archives the flag.

So, how do you choose? With a handful of short-lived flags, a config file and some discipline can go a long way. When the number of changes, flags and agents grows to the point where nobody has the full picture anymore, I would go with a managed service, and keep my engineers on the product.

---

## ✅ A checklist for your release process

Here are some questions you can ask yourself (or your team), with or without a vendor:

1. **Roll back one change** — can you turn off a single change without redeploying, and without rolling back everything else that shipped with it?
2. **Know who approves what** — is it written down which changes ship on their own and which ones need a person?
3. **Catch it in production** — how do you find out that a change misbehaves, and how long does it take.
4. **Own the kill switch** — for each risky area, is there a person who can turn things off, and do they know it?
5. **Remove flags** — how do flags get deleted, and who owns that?

---

## 📌 Bottom line

And that’s it for today! A few takeaways:

- **Separate deploy from release** — flags let you control, measure and switch off each change on its own, and the same goes for an agent’s model, prompt and tools, so a mistake stays small.
- **Write down who approves what** — sort changes by how much damage they can do, and let only the low-risk ones ship on their own.
- **Clean up in the same loop** — agents create flags fast, so the agent that adds a flag should also open the PR that removes it.
- **Buy the plumbing** — a flag system is easy to start and hard to run at scale, so unless you want an edge there, use a managed one.

If your team is shipping a lot of AI-written code, LaunchDarkly also wrote a guide on what happens after deploy, [The AI software factory doesn’t end at deploy](https://fandf.co/3UErCjN). You can find it, together with their engineers’ stories, here 👇

And that’s it for today! If agents are already shipping to production in your team, hit reply and tell me how you decide what they can release on their own. I’d love to compare notes!

I wish you a great week.

Sincerely 👋  
Luca