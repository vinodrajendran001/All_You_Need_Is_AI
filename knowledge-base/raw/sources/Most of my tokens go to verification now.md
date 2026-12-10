---
title: "Most of my tokens go to verification now"
source: "https://ryanmccue.ca/writing/most-of-my-tokens-go-to-verification/?utm_source=tldrnewsletter"
author:
published: 2026-12-08
created: 2026-12-10
description: "After hearing that 70% of an engineer's tokens should go to verification, I audited two weeks of my coding agent logs. Writing first-pass code was under 10%, and adding independent proof checks caught gaps in nearly half of runs."
tags:
  - "clippings"
---
I was listening to [Lauren Tan's talk](https://www.youtube.com/watch?v=O_zcc6Xl12g) recently when she mentioned that about 70% of her tokens go to verification. Since I had just spent the weekend adding a bunch of new verification skills to my [fleet setup](https://ryanmccue.ca/writing/manage-my-coding-agent-fleet-from-one-project/), I figured it was worth pulling my own numbers from the week before and the week after to see where my tokens were actually going.

Going in, I expected my verification share to jump once all the new checks kicked in. What actually showed up in the logs surprised me quite a bit. Across two weeks of coding, I was already spending roughly three quarters of all my tokens on verification, and writing the first pass of code was under 10%.

It is clear now, writing code is hands down the cheapest part now, so most of your tokens should go to verifying that it actually works. When you give your agents strong verification tools and independent proof checks, you stop getting stuck reading every line of every pull request and you can ship way faster.

Reference line at 70%. Week before overhaul (~75% verif + loop): direct verification 59%, rework and loop overhead 15%, first-pass code 9%, planning, research, and coordination 17%. Week after overhaul (~77% verif + loop): direct verification 69%, rework and loop overhead 8%, first-pass code 8%, planning, research, and coordination 15%. Shipping work only (2 weeks) (~89% verif + loop): direct verification 75%, rework and loop overhead 14%, first-pass code 11%. Shifts after overhaul: Plan councils 2% → 7%: Catching design flaws before coding starts. Formal proofs 0% → 7%: TLA+, Lean 4, and property-based checks. Proof checks 0% → 2.5%: 148 cross-provider audits in 4 days. Rework & loop churn 15% → 8%: Post-review fixes cut nearly in half.

Across two weeks of coding, verification was already past 70% overall and ~89% on shipping work. Moving checks earlier into plans, formal models, and proof checks cut post-review rework nearly in half while first-pass code stayed under 10%.

## Where my tokens actually went

I audited two weeks of T3 Code session logs across my two main coding machines, covering ~24.3 billion coding tokens across 13 days. To keep the comparison fair, I ran the same classification rules across both weeks and split every turn into four buckets: direct verification (councils, tests, live QA, formal proofs, guardrails, and proof checks), verification rework and loop overhead, first-pass code writing, and upfront planning, research, and coordination.

| Bucket (all coding work) | Week before overhaul | Week after overhaul |
| --- | --- | --- |
| Direct verification | 59% | 69% |
| Rework and verification-loop overhead | 15% | 8% |
| First-pass code writing | 9% | 8% |
| Planning, research, and coordination | 17% | 15% |

Two things stood out.

First, I was already past 70% before the weekend overhaul even landed. Counting direct verification plus the rework and loop turns that come out of it, verification was ~75% of all coding tokens the week before and ~77% the week after. Narrow it down to actual feature-shipping work, leaving out research and planning threads, and verification was ~89% to 90% of tokens. Writing the first pass of code was the smallest slice of the whole setup, at ~8% to 9% overall (~6% in the second week if you leave out a big batch of throwaway trial builds from a prompt experiment).

Second, what my weekend overhaul actually changed wasn't the headline total, it was where those verification tokens went. Direct verification jumped by ten points, from 59% to 69%, while post-review rework and loop churn got cut nearly in half, from 15% down to 8%.

A big piece of that came from moving review earlier and adding deeper layers. Plan-review councils jumped from 2% of tokens to 7%, catching bad designs before an agent even started editing files. Formal proofs went from 0% to ~7%, live QA climbed from 5% to 7%, and a brand-new independent proof-check step added ~2.5%. Spending more upfront meant agents spent way less time churning on review fixes and failed CI runs later.

## Stacking verification to match the change

Earlier I wrote about individual pieces of this loop: [multi-model code reviews](https://ryanmccue.ca/writing/council-reviews-it-first/), [making agents boot the app for hands-on QA](https://ryanmccue.ca/writing/dont-just-review-make-agents-run-it/), and [having agents write formal proofs](https://ryanmccue.ca/writing/coding-agents-formal-proofs/). Over the past week I pulled those together and filled in the gaps between them in my fleet skills, borrowing heavily from Lauren's [pstack](https://github.com/cursor/plugins/tree/main/pstack) skills.

The idea is to match the verification method to what a diff actually touches, running every heavy check in a disposable [Boat](https://ryanmccue.ca/writing/moving-my-coding-agents-around/) cloud sandbox:

- **Performance and query changes.** Back-to-back base-versus-head benchmarks in the same sandbox, checking CPU steal and running `EXPLAIN ANALYZE` as the real database role instead of trusting a single timing.
- **Parsers, state transforms, and domain math.** Property-based tests (`proptest`, `fast-check`) and malformed-input fuzzing alongside unit tests.
- **Interactive UI changes.** Short Playwright invariant sweeps clicking, reloading, and navigating randomly to catch console errors, bad responses, or wedged states.
- **Repo-local verify skills and guardrails.** Feature maps and reusable driver scripts so agents stop burning tokens figuring out how to boot and click through an app every run, plus comment hygiene and encoding repeat mistakes into types, lints, or tests instead of piling on more prose rules.
- **A tighter council bar.** Raising the review council target to 8/10 per seat and requiring the agent to write down why it skipped any finding on a seat below 8.

None of those are exotic on their own, and most of them are honestly checks engineers already know they should run. The difference with coding agents is that once you encode them into your skills and give the agent cloud sandboxes to run them, they actually happen on every change instead of getting skipped when you're busy or not thinking straight.

## Reviewing proof instead of diffs

The biggest change I made this week wasn't adding another test runner though. It was changing how my autonomous shipping skills (`full-send` and `full-stop`) prove a change is actually done.

Before this week, the proof on a pull request was mostly the agent's own word. A PR description would say "QA passed, 10 flows," with nothing to click or open, and the same agent that wrote the code also wrote the test plan, ran it, and graded itself.

Now my shipping skills start from a blunt rule: nobody is going to read the diff, so kept proof has to stand in for it. Every behavior change requires before-and-after evidence saved per commit (showing the bug or new test failing on the base commit and passing on the head) and a compact evidence block at the top of the pull request:

```md
## Evidence (head <short SHA>)

| Claim | Checked by | Base | Head | Open |
| --- | --- | --- | --- | --- |
| A lost sign-in reply no longer signs the app out | QA: real gateway and account service | signed out | stays signed in | [recording](...) |
| The new tests can fail | old rule put back | not run | 6 tests fail | output below |

Checks: build, unit and lint pass in Boat.
QA: 14 flows in a Boat sandbox, all pass.
Proof check: GPT 6.2 Astra, 5 of 5 claims proven.
Not proven: a real cache stall on dev.
Tests removed, skipped or loosened: none.
Stand-ins on the proven path: Mailpit for email.
Undo: revert the PR. No migration.
```

Right after QA finishes, while the sandbox is still up, a fresh agent from a [different AI provider](https://ryanmccue.ca/writing/one-ai-provider-isnt-enough-anymore/) runs an independent proof check. It gets my original request, the diff, and the evidence folder, but never the builder's PR description or summary. It writes down what must be true from my request alone, opens the evidence files, re-runs up to three core claims itself in the live sandbox, scans the diff for weakened tests or mocks pretending to be real, and rules on whether any skipped QA step was actually allowed.

I actually had to add that QA-skip check a couple of days in after an agent skipped QA on a broker-handoff fix claiming it was too hard to reproduce short of a real rebalance, and nothing downstream pushed back. Now "hard to set up" isn't a valid skip, and the proof checker rejects claims that rely on a fake stand-in for the part that changed.

01 Build, test, and council review (Builder): Implements the change, runs checks, and clears the three-provider review loop. 02 Live QA and kept evidence (Boat sandbox): Runs the real app, saves base-vs-head proof per claim, and leaves the sandbox up. Boundary: No builder summary crosses. The checker gets only my request, the diff, the evidence folder, and the live sandbox. 03 Independent proof check (Different provider): Writes acceptance criteria from my request alone, re-runs up to three core claims live, hunts for loosened tests or fake stand-ins, and rules on any QA skip. First four days (148 runs: 88 first-pass, 60 re-checks, ~2.5% of tokens): PROVEN: 78 (Passed gate); GAPS / FAIL: 66 (Sent back to builder); Incomplete: 4 (Capacity or rebase). 04 My review (Proof, not the diff): I read the evidence table, what is explicitly listed as not proven, and the checker verdict instead of auditing every line of generated code.

Separating the builder from an independent proof checker cost ~2.5% of the week's tokens across 148 runs and caught gaps or failures 66 times before merge.

Over the first four days with proof checks live, I ran 148 proof checks across my machines (88 first-pass checks and 60 re-checks). They took only ~2.5% of the week's tokens, and they came back with `GAPS` or `FAIL` 66 times (versus 78 `PROVEN` and 4 incomplete runs). Nearly half of first-pass proof checks caught a real problem before merge:

- **A fake green QA pass.** On one change, the checker found that a QA pass had been marked all green by hand even though its scripted probes had actually timed out.
- **A missed latency target.** On a performance change, the builder claimed a pass at the throughput cap. Re-running the load scenario in the sandbox measured end-to-end p95 latency at 1.61x baseline against a 1.5x limit.
- **An edge-case overflow.** Reproducing an edge case directly in the sandbox showed that a very large valid retry-delay header overflowed and triggered an early retry.
- **Fake stand-ins and missed flows.** On two separate app changes, the checker rejected a WebSocket reconnect fix proven only through a fake unit socket, and a browser reload guard proven with a synthetic `beforeunload` event that left three requested user flows untested.
- **Residual concurrency and test gaps.** On another couple of fixes, the checker flagged a separate three-transaction deadlock cycle still left open after a lock-order fix, and a rebuild test that stopped right before the retried turn actually ran.

For `full-stop` runs, the agent also renders a clean proof page inline in my thread with the claims, what wasn't proven, side-by-side before-and-after output, and the proof checker's verdict. For `full-send` runs, the agent merges once the gate passes, watches the post-merge deploy, checks the changed flow live read-only, and reverts if it broke.

## Why spending more tokens speeds you up

Spending eight or nine times more tokens verifying code than writing the first pass of it sounds wasteful if you still think of tokens like developer hours. But in my experience, it's the exact opposite.

Once agents can turn out working diffs in minutes, you become the bottleneck. If you're still trying to read every single line of code on every pull request, your throughput caps out at how fast you can read diffs. Pushing the heavy verification onto agents changes what you spend your attention on. Instead of auditing every line of generated code, you review the proof: what changed for the user, what failed before and passed after, what an independent model re-ran, and what is explicitly listed as not proven.

There is a real catch though... This only works once you've got the codebase dialed in. You need clean sandboxes, fast and honest test suites, solid verification skills, and guardrails that catch sloppy shortcuts. If your tests are flaky or your agents are grading their own homework, throwing more verification tokens at a messy repo just burns compute and gives you false confidence.

When the verification loop is actually solid, spending most of my tokens on verification is what lets me trust my agents and build way more without living inside pull request diffs all day.