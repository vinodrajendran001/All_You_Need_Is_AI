---
type: social-post
created: 2026-12-24
updated: 2026-12-24
tags:
  - post
  - llm-inference
  - workload-scheduling
platforms:
  - linkedin
  - x
pages_used:
  - "[[Serving Benchmarks and Goodput]]"
  - "[[Fireworks AI - Flex and Spot for Background Agents]]"
  - "[[Eaternity - From AWS to Hetzner in Three Weeks]]"
  - "[[LLM Application Resilience]]"
  - "[[Post Archive]]"
  - "[[Akruti Acharya - NVIDIA NOCA and Computer Use Authority]]"
  - "[[Alexander Yue - Timing the Skydive Computer Use Loop]]"
  - "[[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]"
  - "[[Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents]]"
topics:
  - deadline-aware inference
  - overnight work queues
  - spare capacity
  - cost of on-time completion
covers_from: 2026-12-18
covers_through: 2026-12-24
status: draft
---

# Time to First Present

> **Superseded draft.** Replaced before publication by [[2026-12-24 How Late Can You Say Wait]].
> This version does not advance coverage or start a cooldown.

## LinkedIn post

Santa just broke the world record for Time to First Present.

One kid got a bike. Everyone else got a tracking number.

If I ask a coding assistant why a test failed, I care how soon it starts answering. If I leave it a pile of code changes to review overnight, I'm happy to sleep through that milestone.

On December 22, a company that runs language models announced two discounts for background work. To pick one, I'd want to know which kind of slow I can afford.

In one case, the model writes more slowly. The provider says it won't interrupt a request once it's running.

In the other, I get to use spare capacity. On a busy night I might have to wait and try again just to get started.

A team that calculates the climate impact of food described a server move the next day. They had a luxury I'd love to have in traffic: they could schedule their own rush hour.

Their biggest spike in demand came from recalculating results for all their customers every evening. The team picked the start time.

The new servers could run 640 calculations at once, down from about 1,600. In the team's December 2 test, the nightly job took about 12 hours instead of 8.5.

Those were food calculations, not a language model benchmark. The lower bill was still an estimate, and the team now had to look after the database and disks themselves.

What I'd borrow is the question of who controls the start time. If I control it, I can start a longer job earlier. With spare capacity, I might just start waiting earlier.

So I'd give the cheap queue a deadline of its own.

I'd measure how long the regular service needs to finish the remaining code reviews on a busy day. Then I'd work backwards from the morning meeting and move any waiting jobs over while I still have that much time left, plus a little room for error.

The provider published prices. I'd also like to see how long jobs waited on busy nights and what retries and switching cost.

At dawn, I'd count what's still in the sleigh. Only then would I compare the full bill for getting the same set of usable reviews done on time.

Which job on your team runs "immediately" when "by breakfast" would do?

#ModelServing #WorkloadScheduling

Sources:
https://fireworks.ai/blog/flex-spot-generally-available
https://eaternity.org/blog/aws-to-hetzner-in-three-weeks/

## X post

Each link counts as 23 characters on X. Counts include line breaks, not the numbering or fences.

**A) Standalone** (252 chars):

```text
Santa set a record for Time to First Present. One kid got a bike. Everyone else got a tracking number.

I'd judge an overnight coding assistant by how many usable reviews arrive by breakfast and what they cost, retries included.
https://fireworks.ai/blog/flex-spot-generally-available
```

**B) Thread:**

1. (257 chars)

```text
Santa broke the record for Time to First Present. One kid got a bike. Everyone else got a tracking number.

That's the danger of judging an overnight coding assistant by how fast it starts typing. I'd check how much of the queue is still there at breakfast.
```

2. (195 chars)

```text
If I'm debugging with the assistant, a quick reply matters. If I'm asleep, I'd happily trade speed for a lower bill on code reviews. The awkward bit is that there are two different kinds of slow.
```

3. (269 chars)

```text
On December 22, a language model provider announced two discounts. With one, the model writes more slowly but the provider says it won't interrupt a running request. With the other, you use spare capacity. If it's busy, you may have to wait and try again just to start.
```

4. (247 chars)

```text
A team that calculates the climate impact of food described a server move the next day. They could choose when to start their biggest job, a nightly recalculation. In their December 2 test, it took about 12 hours on the new servers instead of 8.5.
```

5. (241 chars)

```text
Those timings tell me nothing about how fast a language model runs. What I'd borrow is the question of who picks the start time. If I control it, I can start a longer job earlier. If I need spare capacity, I might just start waiting earlier.
```

6. (258 chars)

```text
For the reviews, I'd give the cheap queue its own deadline. Time how long the regular service needs to clear what's left on a busy day. Work back from the meeting, leave a margin and move any jobs still waiting. Switching at the deadline is already too late.
```

7. (252 chars)

```text
I wouldn't promise savings. The new server bill was an estimate, with disk and database work now on the team. The provider gave prices but no breakdown of waits or measured cost of retries and switching. I'd want those figures over several busy nights.
```

8. (182 chars)

```text
At dawn, count what's still in the sleigh. I'd compare the full cost of getting the same set of usable reviews done on time.

Sources:
https://fireworks.ai/blog/flex-spot-generally-available
https://eaternity.org/blog/aws-to-hetzner-in-three-weeks/
```

**Ship:** neither. Superseded before release.

## Post image

Withdrawn before the illustration was completed. The replacement has its own comic.

## Hook variants

1. **Comic:** Santa just broke the world record for Time to First Present. One kid got a bike.
   Everyone else got a tracking number.
2. **Dry:** I'd hate to be the second house on a route that pays Santa for the first delivery.
3. **Factual contrast:** A team moved to servers that could run 640 calculations at once
   instead of about 1,600. They had one useful advantage: they got to pick rush hour.

**Recommended:** 1 for both platforms. A tracking number is a terrible Christmas present.
The contrast between the first delivery and the work still waiting needs no technical setup.

## Why this topic

**Window:** December 18 through December 24, 2026, inclusive. The last ready draft in
[[Post Archive]] covered through December 18. The two logged ingests and Git account for
42 summaries on December 18 (already considered that day) and 45 on December 24. Both
selected articles are from the latter batch. Dates below are publication dates in the
captures, not the day they were filed.

Scores out of 5. Clarity, completeness and lens fit each have to reach 4.

| Angle | Clarity | Completeness | Lens fit | Surprise | Concreteness | Reach | Freshness | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Time to First Present | 5 | 5 | 5 | 4 | 5 | 5 | 5 | 34 |
| Permission expires before the click | 5 | 4 | 5 | 4 | 4 | 5 | 4 | 31 |
| The download fits. Does the conversation? | 5 | 4 | 5 | 4 | 5 | 4 | 3 | 30 |

- **Selected:** [[Fireworks AI - Flex and Spot for Background Agents]] (December 22,
  mechanism) separates slower generation from waiting for capacity.
  [[Eaternity - From AWS to Hetzner in Three Weeks]] (December 23, practical contrast)
  shows what planning around a longer run looks like when you control peak demand.
  A new pricing choice makes the distinction timely. Set the switch time from the work still
  due, then compare the cost of delivering it on time. A speedster wins the first delivery
  and faces a full sleigh at dawn. The Christmas Eve timing makes the mismatch visible.
- **Permission expires before the click:** [[Akruti Acharya - NVIDIA NOCA and Computer Use Authority]]
  (December 20, mechanism: screen changes invalidate approval) and
  [[Alexander Yue - Timing the Skydive Computer Use Loop]] (December 18, one user's spoken
  correction test) suggest checking that an action is still wanted just before executing it.
  A hero catches a finger about to press a button whose label just changed. Timely for fast
  desktop assistants, but close to the template's last-second intervention.
- **The download fits:** [[Alpha Signal - LoyalAI Packs a 27B Agent Model Into 6GB]]
  (December 18, memory estimate and runtime caveat) and
  [[Meta Superintelligence Labs - Muse Glimmer 1.5 for Local Agents]] (December 18, choices
  about where to run the vision component) suggest testing peak memory with a full conversation.
  A hero fits a tiny suitcase in the boot, then opens it and a whole office springs out.
  Relevant to the new local releases, but older and adjacent to the archive's runtime-fit candidate.

**Spine:** [[Serving Benchmarks and Goodput]] last led the September 11 accelerator comparison,
outside the six-week cooldown. The December 18 post concerned context passed between model
calls. Here the decision is when to stop waiting for spare capacity on the same model.

## Reader check

Did not pass. The shift from Christmas deliveries to code reviews and food calculations
made it hard to see what the reader could use. The replacement follows one example.

## Fact check

Stopped before sign-off. This draft is retained for history only.

## Takeaway and opinion basis

- **Connection:** [[Eaternity - From AWS to Hetzner in Three Weeks]] explains who chooses the
  start of peak demand. [[Fireworks AI - Flex and Spot for Background Agents]] distinguishes
  running slowly from waiting for admission. A longer run can be planned around if the start
  is controllable. No claim that Flex guarantees a start time or that Spot always waits.
- **Decision:** the Fireworks passage in [[LLM Application Resilience]] supports a bounded
  wait and fallback. Working backwards from how long the regular service needs for the
  remaining queue, with a margin, is my proposed way to set that bound. Neither report tested it.
- **Measurement:** [[Serving Benchmarks and Goodput#What a background job pays for waiting]]
  counts successful jobs by morning per dollar. I'd check the work left at the deadline
  before comparing bills, so finishing only the easiest jobs can't win on cost alone.
- **Missing evidence:** the Fireworks summary's open questions identify the missing wait
  distribution and retry and fallback costs. Repeating the comparison on busy nights is
  a proposed test. The operator's outstanding invoice and maintenance costs are a separate
  reason to avoid promising savings.

## Attribution

- Mechanism and primary article: **Fireworks AI**, "Cost-efficient inference for background agents with Flex and Spot" - https://fireworks.ai/blog/flex-spot-generally-available
- Practical contrast: **Eaternity Team**, "How we moved from AWS to Hetzner in three weeks" - https://eaternity.org/blog/aws-to-hetzner-in-three-weeks/

## Hashtags

LinkedIn: `#ModelServing #WorkloadScheduling`

X: none.

## Related pages

- [[Post Archive]]
- [[Serving Benchmarks and Goodput]]
- [[LLM Application Resilience]]
- [[Fireworks AI - Flex and Spot for Background Agents]]
- [[Eaternity - From AWS to Hetzner in Three Weeks]]
