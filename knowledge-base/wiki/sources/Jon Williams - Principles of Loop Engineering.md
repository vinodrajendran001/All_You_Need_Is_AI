---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-jon-williams-loop-engineering-principles
source_title: "Principles of Loop Engineering"
source_author: "Jon Williams"
source_url: "https://jonathannen.com/principles-of-loop-engineering/"
tags:
  - source/summary
  - loop-engineering
  - code-review
  - orchestration
source_ids:
  - src-2026-12-14-jon-williams-loop-engineering-principles
status: active
---

# Principles of Loop Engineering

## Summary

Jon Williams, who builds with agent loops at Pyn, sets out "nine principles I apply when building and
testing agent loops, so they keep incrementing towards better and get paused or corrected when they
don't." Two things are needed first:

1. "a strong understanding of what you are iterating towards", ideally measurable;
2. "tolerance for a level of regression", with the ability to test, control and revert.

The principles are framed with control-theory and queueing language. Several are backed by his own
operating figures: a throughput formula, CI times and cold-read grade rates. All numbers are
self-reported from one company's practice, and the post links to many of his earlier posts for
detail.

## Key claims

### The nine principles

1. **Backpressure.** Stop a loop at "a limit L of open PRs". Throughput is T = C/(1 − A), with C the
   manual review capacity and A the automerge share. "The day I merged 100 PRs, 23 of them automerged
   and I merged the other 77 by hand. That's 77 / (1 − 0.23) = 100." Reaching 200 came from
   "improving the automerge process", not from reviewing more. In fact "I was reviewing *less*".
   Footnotes: "At 60% automerge the same 77 reviews carry about 190 PRs a day", and "My goal is 10
   detailed reviews a day." As A nears 100%, CI speed and users' ability to absorb changes become
   the limits.
2. **Avoid cycles.** "If two agents own the same asset, you have the chance of oscillation." Treat
   loops as a DAG with single-writer outputs (his keyword-research loop is the only writer of keyword
   data). For code, where ownership is hard, he tracks merge conflicts as a proxy and pauses the
   loop at a threshold.
3. **Close the loop.** Many teams "have built one half", shipping without seeing how changes land. At
   Pyn an agent watches PostHog session recordings, finds problems (stale data after navigating back,
   a missing login error message) and fixes them.
4. **Give loops a purpose.** One measurable purpose per loop, no "mega loops". Agents have "tunnel
   vision", so documentation is a separate scheduled loop that "never saw the tasks that made those
   changes".
5. **The codebase is the harness.** Bots' markdown files, databases and MCPs live "in one monorepo
   with the product". "A bug fix fixes one bug. A change to the instructions applies to every change
   after it." Half of each day goes to the harness, on his "Axe Branch". Support documentation,
   patching and customer-reported bugs "run without me".
6. **A loop has to be able to subtract.** Refactoring, deprecation and the old backlog should be
   loops. "A hook that was essential last quarter is noise this quarter", so harness tools are
   deleted "as readily as I build them".
7. **Slow feedback makes a loop unstable.** A `PostToolUse` hook runs lint after every write, with
   "each error message ... written as a prompt". In January, CI at 100 PRs a day "came to more than
   13 hours of builds". It went "from ten minutes to ninety seconds", and "A third of that" came
   from listing already-run checks in a git trailer so the PR build skips them. A **cold read**
   follows: an agent that hasn't seen the PR description describes the diff, and a judge grades
   agreement. "PRs graded C or worse went from 33% in September to 15% a month later and 8% in
   November." The footnote says PRs shrank "from a median of 106 changed lines to 37", and that
   holding size mix constant gives "28%, 13% and 10%".
8. **The loop cannot rewrite its own instructions** ... "But a supervisor loop can rewrite
   subordinate instructions." Reviewers did not write the PR, and review "runs on a different model".
9. **Stop triggers and a kill switch.** The two stop triggers are the open-PR limit and the
   merge-conflict threshold, "written as a number the loop can check". An evaluator decides how many
   eyes a PR needs. Architecture, security or interface changes wait for him, and a PR the cold read
   grades below an A "can't automerge". The kill switch is an andon cord: "stop the line when a PR
   goes wrong, and fix the tool before carrying on."

## Why it matters

[[Loop Engineering]] has mostly been described through vendor primitives and secondary guides. This
is a practitioner's operating manual with numbers. It turns the stop rule into checkable thresholds,
puts a formula on the relation between review capacity and automerge rate, and treats instruction
changes as a separate supervisor loop. That is the separation [[Recursive Self-Improvement]] asks
for when it keeps the evaluator out of the loop's reach.

For [[AI Code Review]], the cold read is a distinct review design: describe the diff blind, then
compare it with the stated intent. Williams also reports its trend with a size-adjusted correction,
which is rarer than the headline figure. For [[Coding Agent Harness]], "the codebase is the harness"
and "a loop has to be able to subtract" give a working version of the eval-or-delete discipline.

## Tensions / open questions

- **Self-reported, one company, no counterfactual.** The PR counts, CI times and grade rates come
  from his own systems. The cold-read improvement coincides with PRs getting much smaller. He
  discloses this, and the size-adjusted series (28%, 13%, 10%) is the one to quote. Its last step
  goes from 13% to 10%, against 15% to 8% unadjusted.
- **Throughput is not value.** The formula counts merged PRs. He says tying loops to "value" or
  revenue is "a long bow to draw" and anchors on usage and bugs instead, but reports no defect or
  rollback rate for automerged PRs.
- **The grader's validity is unmeasured.** The cold read uses an LLM judge. The post gives no
  agreement with human review and no false-pass rate for A-graded automerges.
- **The supervisor rule is partial.** He also rewrites instructions himself after reviewing PRs. Who
  supervises the supervisor loop is not discussed.
- How should L and the merge-conflict threshold be set? Neither value is given.

## Affected pages

- [[Loop Engineering]]
- [[AI Code Review]]
- [[Coding Agent Harness]]

## Raw capture

- [[knowledge-base/raw/sources/Principles of Loop Engineering]]

## Citations

- Canonical URL: <https://jonathannen.com/principles-of-loop-engineering/> (utm parameter removed).
- Blog post by Jon Williams on jonathannen.com, published December 14, 2026; captured December 15,
  2026.

## Related pages

- [[Loop Engineering]]
- [[AI Code Review]]
- [[Coding Agent Harness]]
- [[Recursive Self-Improvement]]
- [[Harness Optimization]]
- [[Michal Przadka - I Am a Factory Worker Now]]
- [[Kieran Gill - The State of Agentic Engineering]]
- [[Lydia Hallie - Rethinking Claude Code Best Practices]]
