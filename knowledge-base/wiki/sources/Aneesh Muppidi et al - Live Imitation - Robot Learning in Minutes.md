---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-muppidi-live-imitation
source_title: "Live Imitation: Robot Learning in Minutes"
source_author: "Aneesh Muppidi, Lars Ankile, John Hua Yao, Ajay Sridhar, Ji Woong Kim, Chelsea Finn (Stanford University, IRIS Lab)"
source_url: "https://aneeshers.github.io/live-imitation/"
tags:
  - source/summary
  - robotics
  - imitation-learning
  - reinforcement-learning
source_ids:
  - src-2026-12-09-muppidi-live-imitation
status: active
---

# Live Imitation: Robot Learning in Minutes

## Summary

A Stanford IRIS Lab project page presents **live imitation**, a way to train a real robot policy
from **random weights** with an operator in the loop, measured in **wall-clock time from robot
power-on** rather than in samples. The operator first demonstrates and then takes over whenever the
policy goes wrong (human-gated DAgger, HG-DAgger); a diffusion policy trains **concurrently** with
collection; and every policy query uses the newest weights, even mid-episode. There is no offline
demonstration stage, no pretraining and no reward classifier. Across nine real-world bimanual tasks
the page reports **88–100%** success on seven tasks in **17–40 minutes** from power-on, and **63–69%**
on the two hardest within an hour, with residual RL or IDQL added on three tasks. The page argues
that sample-efficiency metrics hide where real time goes. It is a first-party project page; trial
and seed counts are not stated in the capture.

## Key claims

### Sample counts hide the time that matters

Prior real-world methods "add machinery" such as offline demonstrations, offline pretraining and
offline data for value learning to get more from each sample. The page's objection is that "sample
efficiency ignores the time spent training on each sample, and counting only online samples hides
the cost of the offline stages." Its x-axis is therefore minutes from power-on, with online-only
minutes shown separately.

### The method in three steps

- **Start at power-on.** Random weights and an empty buffer, "with no demonstrations, pretraining or
  reward classifier".
- **Intervene.** The operator demonstrates by hand, then takes over when the policy errs; each
  episode enters the buffer as soon as it ends.
- **Train and deploy concurrently.** The learner trains "on the operator's actions from successful
  episodes", and "every policy query uses the newest weights, a median of **115 ms** old", helped by
  custom kernel optimizations.

What the page claims is new is learning "from scratch, with no offline stages", and learning from
each intervention "as quickly as possible"; the data rule (HG-DAgger) and the policy class (diffusion
policy) are existing work.

### Three findings behind the speed-up

1. **Fully online beats batch rounds.** Interactive imitation usually alternates collection under a
   fixed policy with retraining, so "the GPU idles while the robot collects, and the robot and
   operator wait while the GPU trains". Training concurrently removes the idle time, borrowing from
   asynchronous RL.
2. **Fully online is also more sample efficient.** Each intervention corrects a policy that has
   already learned from the previous ones, so the operator stops correcting mistakes the policy has
   already learned to avoid. "At matched sample counts, fully online learning reaches **100%** on
   cutting paper and pouring wine, against **69%** and **75%** for retraining rounds, in half the
   wall-clock time."
3. **The offline stage is not needed.** On cutting paper, "collecting **30** demonstrations and
   training on them takes an hour"; a policy trained from random weights with interventions
   "overtakes the pretrained policy within **10** minutes of online learning". One reason given is
   that "offline demonstrations dilute the later interventions in each training batch". The page's
   caption limits the claim: "The benefits of offline pretraining are short-lived on cutting paper."
   A further figure says doubling the offline samples "does not close the gap", even when each
   offline policy trains until its success stops improving.

### RL on the same buffer, with no reward classifier

For corrections finer than an operator can give by hand, such as threading a needle, RL is added on
top. Because the buffer already holds every demonstration, intervention and autonomous rollout
since power-on, residual RL "can start right there, on the frozen policy and that data", needing "no
offline demonstrations, no offline-to-online sampling ratio and no reward classifier", which the
page says prior sample-efficient real-world RL from sparse rewards required.

### Against three baselines on four tasks

Live imitation is compared with Online HG-DAgger, EXPO-FT and HIL-SERL on cutting paper, pouring
wine, taking a photo and striking a match. Each baseline "first collects 30 demonstrations, and
trains a policy, a reward classifier or both, before online learning". Reported: on all four tasks
live imitation reaches "the best baseline's final success in **2.9 to 6.5** times less wall-clock
time", it is "**12 to 25** points above the best baseline" at equal online time, and "3 of 4 tasks
reach high success before any baseline begins online learning". In online steps to reach a success
level (excluding the baselines' 30 demonstrations), it needs fewer steps than Online HG-DAgger on
cut paper (for example **0.8k** against **1.0k** to 50%) but more on striking a match to 50%
(**1.9k** with residual RL against **1.3k**). HIL-SERL never reaches 50% on any of the four tasks in
the table.

### Nine tasks

| Task | Result |
| --- | --- |
| Cut paper | 100% in 20 min |
| Strike a match | 88% in 17 min (with residual RL) |
| Pour wine | 100% in 22 min |
| Shoot an arrow | 100% in 40 min |
| Crack an egg | 88% in 40 min |
| Seal with wax | 100% in 40 min |
| Pour coffee | 100% in 40 min |
| Take a photo | 69% in 50 min (with IDQL) |
| Thread a needle | 63% in 60 min (with residual RL) |

## Why it matters

[[Robot Training Data]] treats data mainly as a stockpile measured in hours and asks which hours
transfer ("Hours are not a common currency"). Live imitation is a counterpoint at the other end of
the scale: a single-task policy where the scarce resource is operator minutes, and where the timing
of data relative to the current policy matters more than its volume. Its claim that offline
demonstrations dilute later interventions is a concrete data-mixture effect that page does not yet
record. It also gives [[Reinforcement Learning]] a real-robot case where RL is layered on an
imitation buffer without a learned reward model, and contrasts with the large-pretraining route in
[[Video Pre-training for Robot Policies]].

## Tensions / open questions

- **Best variant per task.** "Live imitation is its best variant on each task, with IDQL on taking
  a photo and residual RL on striking a match", so the headline comparison picks the better of
  several live-imitation variants per task.
- **No trial or seed counts** appear in the capture. *Vault inference:* values such as 88%, 69%,
  63% and gaps of +12.5 and +18.8 points are multiples of 6.25, consistent with evaluations of 8 or
  16 trials, so single-trial differences move results by 6–12 points.
- **Single-task, from scratch.** The setting is one policy per task with a skilled operator present;
  it does not address generalization across tasks, which is what pretraining and large datasets
  target. The "short-lived" pretraining benefit is stated for cutting paper.
- **Operator effort is in the clock but not separately measured.** Wall-clock from power-on
  includes the operator's demonstrations and interventions; the page does not report operator time
  or skill as a variable.
- **The step comparison is mixed**: fewer online steps than baselines on some tasks and levels, more
  on others; the wall-clock advantage depends on removing idle time and offline stages.
- **Overlap with cited work.** Coauthors Lars Ankile, Aneesh Muppidi and Chelsea Finn are authors
  of the cited Mulligan paper, Ankile of two cited residual-RL papers, and Finn of EXPO-FT, so several
  baselines and components come from the same group.

## Affected pages

- [[Robot Training Data]]

## Raw capture

- [[knowledge-base/raw/sources/Live Imitation Robot Learning in Minutes]]

## Citations

- Canonical URL: <https://aneeshers.github.io/live-imitation/> (a `utm_source=tldrai` parameter was
  removed).
- The capture has no published date and no author field. The source ID uses **2026-12-09**, the
  capture's created date and the day the file entered the repository.
- Authors and affiliation (Aneesh Muppidi, Lars Ankile, John Hua Yao, Ajay Sridhar, Ji Woong Kim,
  Chelsea Finn; Stanford University, IRIS Lab) were recovered from the public project page's own
  `content.js`, since the capture omitted the byline. The code repository is linked as
  `github.com/Aneeshers/live-imitation`.
- Videos and figures are not readable in the capture; numbers come from text, captions and the
  online-steps table.

## Related pages

- [[Robot Training Data]]
- [[Reinforcement Learning]]
- [[Video Pre-training for Robot Policies]]
- [[Diffusion Models]]
- [[Brian Potter - How to Train Your Robot]]
- [[NVIDIA - GR00T 2 - Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation]]
- [[Rhoda AI - Scaling Web-Video Pre-training for Real Robots]]
