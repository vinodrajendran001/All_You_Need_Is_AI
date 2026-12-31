---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-24-flavio-copes-your-job-is-to-automate
source_title: "Your job is to automate"
source_author: "Flavio Copes"
source_url: "https://flaviocopes.com/your-job-is-to-automate/"
tags:
  - source/summary
  - coding-agents
  - automation
  - engineering-productivity
  - opinion
source_ids:
  - src-2026-12-24-flavio-copes-your-job-is-to-automate
status: active
---

# Flavio Copes - Your Job Is to Automate

## Summary

A **short practitioner essay** by Flavio Copes, tagged "Essays" on his site. Its thesis is in the
title: "Your job is to automate." Software has always automated other people's manual work.
Developers should now point the same habit at their own routines, because coding agents have made small
automations cheap. The essay adds two brakes: do a task by hand a few times before automating it, and
keep a human gate on irreversible actions. All figures are the author's illustrative arithmetic or his
personal rules of thumb. Nothing is measured.

## Key claims

### The five-minute chore trap

Developers have been "surprisingly slow at automating our own" work. The usual calculation is that
"Doing it by hand takes five minutes, and writing a clean script to handle it takes an hour." That
looks sensible on day one but "falls apart over a year": "You end up doing that five-minute chore
eighty times, which is almost seven hours gone." Manual repetition also invites error, "on run
sixty-four you are tired, you skip step seven", and friction makes people put work off: a task with
"ten fussy clicks" gets delayed. "Once you turn that routine into one command, you do it 10x more often,
and the quality of your work goes up with it." The 10x is a claim from experience, not a measurement.

### Coding agents moved the break-even line

The "5 minutes by hand vs 1 hour to automate" tradeoff used to be real. "Coding agents blew that math
apart." "A small helper script that used to take an afternoon now takes 10 minutes to describe,
generate, and test on real files. You don't have to wait until you have repeated a chore 50 times to
justify automating it." His personal trigger: "If I catch myself repeating the same mechanical sequence
3 times in a week, I stop and turn it into a command or a hook." The role changes from executing the
checklist to being "the person who designs the system, checks its output, and fixes the edge cases".

### The fear of automating yourself away

If a developer's main value is "repeating well-understood steps by hand, that part of the job is
already on borrowed time". The people who stay valuable "notice the messy process, figure out how to
make it reliable, and take responsibility for what happens when it runs". He compares this with shell
scripts replacing manual server setup and CI replacing manual builds.

### Do it by hand first

"You should not automate something the first time you do it." Doing it "by hand 3 or 4 times" surfaces
the real-world details a plan misses. His examples: one API returns dates in a different timezone, "A
folder sometimes has spaces.", and "A server takes 10 seconds to flush the cache before a check
passes." Automating too early means "you just turn a vague process into a fast way to produce broken
output". Once the surprises stop, "write the script, wire the hook, or hand the routine to an agent."

### Know where to stop

- One-off jobs: building a reusable framework for a single migration "is just procrastination in
  disguise".
- Irreversible actions: "If a mistake only produces a bad diff I can discard, I am happy to automate
  it and review the result later. If a mistake spends money, sends an email to real customers, or
  touches a live database without a rollback, I want a human gate in the way."
- Scheduled runs need a reason; automation run "just to feel busy creates noise". "Good automation
  stays quiet when everything is fine and speaks up clearly when something needs your judgment."
- "Judgment is the part you keep": deciding what to build, noticing clunky products, talking to users,
  and "drawing the safety boundaries around your tools".

## Why it matters

For [[Agent Workflow Maturity]] the essay gives a concrete trigger for climbing a level: repetition
("3 times in a week") rather than scale, with the human role moving to design, checking and edge
cases. For [[Agent Security and Governance]] it states an approval rule in plain terms, keyed to
reversibility: discardable output runs unattended, while money, customer email and live data without
rollback need "a human gate". That matches the reversibility logic already on the page, but as one
practitioner's rule with no enforcement mechanism. Its "stays quiet" line also matches the advice in
[[William Hu - Building Always-On Agents]] that an always-on agent should "start quiet".

## Tensions / open questions

- The arithmetic is illustrative ("eighty times", "almost seven hours"), and the 10-minute script and
  "10x more often" figures are personal estimates.
- Cheaper automation shifts cost to review. The essay's answer is the person who "checks its output",
  but it gives no estimate of that checking time.
- Many small generated automations are also code to maintain. The quirks the essay lists (a timezone,
  a cache delay) can change, and it does not say who notices when a quiet automation starts failing.
- A human gate is only as good as its enforcement. The essay does not say whether the gate is a
  permission system, a hook or a habit.

## Affected pages

- [[Agent Workflow Maturity]]
- [[Agent Security and Governance]]

## Raw capture

- [[knowledge-base/raw/sources/Your job is to automate]]

## Citations

- Source URL: <https://flaviocopes.com/your-job-is-to-automate/> (`utm_source` removed).
- Author: Flavio Copes, from the capture's author field.
- Date: ID date 2026-12-24 from the capture's `published` field. Captured 2026-12-25.
- Not read: his linked posts "Things I let coding agents do unattended, and things I never do" and
  "What are your agents doing all night?"

## Related pages

- [[Agent Workflow Maturity]]
- [[Agent Security and Governance]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[Grok Bot Systems Engineering Working Note]]
- [[William Hu - Building Always-On Agents]]
- [[Loop Engineering]]
- [[Agent Skill]]
- [[naivefoal - Why Is Everyone Excited to Be Unemployed]]
