---
title: "Your job is to automate"
source: "https://flaviocopes.com/your-job-is-to-automate/?utm_source=tldrnewsletter"
author:
  - "[[Flavio Copes]]"
published: 2026-12-24
created: 2026-12-25
description: "Software has always been about automating manual work for other people. Now the same habit has to point at your own daily work too, as long as you know where to stop."
tags:
  - "clippings"
---
Tagged: [Essays](https://flaviocopes.com/tags/essay/)

Software has always been about automating manual work for other people. Now the same habit has to point at your own daily work too, as long as you know where to stop.

When someone asks me what I do for a living, I usually say “I write code” or “I build apps.”

That’s what I do all day, but I think the real job description is shorter.

Your job is to automate.

Everything we build is something a person used to do by hand, and we turn it into a repeatable process that a machine can run reliably.

An online store automates taking an order and sending a receipt.

A billing script automates calculating totals and charging cards on the first of the month.

A deployment hook automates copying files to a server and restarting a process, so you don’t have to type 10 commands over SSH at midnight.

For decades, we’ve been great at automating other people’s work, but we’ve been surprisingly slow at automating our own.

## The five-minute chore trap

Think about all the small manual routines sitting inside an ordinary week.

You export a CSV, clean up two columns by hand, and upload it to a dashboard. Later you resize three images before adding them to a page, run the same four shell commands to check why a background job stalled, or copy a release checklist from a note and tick off twelve steps every Friday.

Every single time you do one of those tasks, your brain runs the same quick calculation. Doing it by hand takes five minutes, and writing a clean script to handle it takes an hour. So you do it by hand again and move on to the real work.

That math looks sensible on day one, and it falls apart over a year.

You end up doing that five-minute chore eighty times, which is almost seven hours gone. Even worse, on run sixty-four you are tired, you skip step seven, and you spend the rest of the afternoon cleaning up a mistake a script would never have made.

Manual work also carries a hidden tax before you even start. Whenever a task requires ten fussy clicks, you unconsciously put it off. You delay releasing a small fix because deploying feels annoying. You skip running a check because setting up the test data takes too long.

Once you turn that routine into one command, you do it 10x more often, and the quality of your work goes up with it.

## Coding agents moved the break-even line

For a long time, the “5 minutes by hand vs 1 hour to automate” tradeoff was a real constraint. Writing a small CLI, handling the edge cases, and testing it took genuine effort, so you saved automation for the big recurring jobs.

Coding agents blew that math apart.

A small helper script that used to take an afternoon now takes 10 minutes to describe, generate, and test on real files. You don’t have to wait until you have repeated a chore 50 times to justify automating it.

If I catch myself repeating the same mechanical sequence 3 times in a week, I stop and turn it into a command or a hook.

That shift changes how you spend your time. Instead of being the person who manually executes the checklist every morning, you become the person who designs the system, checks its output, and fixes the edge cases when something unexpected happens.

## The fear of automating yourself out of a job

A lot of developers have a quiet resistance to this idea, especially now.

If I automate the things I’m paid to do, what’s left for me? Am I not just giving my job to a script or an agent?

I understand why this feels uncomfortable, but I think the opposite is true.

If the main value you bring to a team is repeating well-understood steps by hand, that part of the job is already on borrowed time. Someone else will automate it, or a new tool will, and you’ll be out of the picture.

The people who stay valuable are the ones who notice the messy process, figure out how to make it reliable, and take responsibility for what happens when it runs. That was true when shell scripts replaced manual server setup, when CI replaced manual builds, and it is true now with coding agents.

Automating one layer of work frees you up to look at the next layer that used to be too hard or too slow to touch.

## Do it by hand first

But there’s a catch here. And skipping it is how you build systems that no one trusts.

You should not automate something the first time you do it.

When you do something by hand 3 or 4 times, you bump into the weird real-world details that never show up in a plan.

You realize that one API returns the date in a different timezone.

A folder sometimes has spaces.

A server takes 10 seconds to flush the cache before a check passes.

If you automate on day one, before you understand those quirks, you just turn a vague process into a fast way to produce broken output.

Do it manually a few times. Once you stop getting surprises, write the script, wire the hook, or hand the routine to an agent.

## Know where to stop

Automation is a tool, and there are places where it makes things worse.

One-off tasks rarely deserve a fancy pipeline. If you are migrating a single database table once and never again, spending half a day building a reusable framework around it is just procrastination in disguise.

You also want a firm line around irreversible actions. I wrote about this in [Things I let coding agents do unattended, and things I never do](https://flaviocopes.com/agents-unattended/). If a mistake only produces a bad diff I can discard, I am happy to automate it and review the result later. If a mistake spends money, sends an email to real customers, or touches a live database without a rollback, I want a human gate in the way.

Even scheduled runs need a clear reason to exist. As I dug into in [What are your agents doing all night?](https://flaviocopes.com/agents-all-night/), running automation just to feel busy creates noise you still have to read in the morning. Good automation stays quiet when everything is fine and speaks up clearly when something needs your judgment.

Judgment is the part you keep. Deciding what is worth building, noticing when a product feels clunky, talking to a user who hit an edge case, and drawing the safety boundaries around your tools are all human work.

Everything below that line is fair game.

The next time you find yourself repeating the same 10 steps and sighing about how tedious they are, stop for a minute and build the small tool that does them for you.