---
title: "What happens after an agent pull request merges"
source: "https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges?utm_source=tldrai"
author:
  - "[[Siddhant Khare]]"
published: 2026-12-17
created: 2026-12-20
description: "In 200 popular repositories, 13.7% of agent pull requests were reverted or fixed within 28 days, against 7.0% of human ones. Most of the gap was size. Human review did not predict which agent pull requests went bad. Passing CI did, a little."
tags:
  - "clippings"
---
In November I wrote about [what agent pull requests carry for their reviewer](https://siddhantkhare.com/writing/what-agent-pull-requests-carry-for-reviewers). Most of them merged with no review from another person. A reader asked the question that matters more to the people who run the teams: when an agent pull request merges, how often does the team pay for it later, and what does it cost?

So I took 200 popular, active public repositories where coding agents open pull requests, and every pull request merged into them from September 1 to October 26, 2026. I traced every line each one added through the default branch for 28 days, and recorded which later changes reverted those lines or fixed them. Then I compared agent pull requests with human pull requests merged into the same repositories in the same weeks. That is 84,589 pull requests: 66,767 with an agent's marker and 17,822 from people who never used one there. The [method](#method) section has the details, and the protocol, scripts and full results are public in [agent-pr-studies](https://github.com/Siddhant-K-code/agent-pr-studies).

Every number here is an association in public repositories. None of them says agents, reviews or tests cause anything.

I build [agent-trace](https://github.com/Siddhant-K-code/agent-trace), an open source tool that records what coding agents do, so I had a reason to want certain answers. I wrote the [protocol](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/PROTOCOL.md) down and froze it in a commit before collecting the data, and I flag every analysis I added after seeing results.

## A bad merge: reverted, or fixed on its own lines

I call a merged pull request a **bad merge** when, within 28 days, it was reverted, or a later fix changed the lines it added. A fix counts when it names the pull request, or when it changes at least 2 of its lines, those lines are at least half of what the fix changed in tracked pull requests, and it lands within 14 days. I chose those thresholds on a [5-repository pilot](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/PROTOCOL.md#pilot-and-calibration-before-the-freeze), before the full collection.

A fix that touches a line does not prove the line was wrong. A later feature can be titled `fix(...)`, and a refactor can touch lines in passing. So I checked a sample of 200 flagged and unflagged pull requests, with one important caveat: the checking was done by two AI models, not a person. More on that below.

## Agent pull requests were fixed twice as often, and size explains most of the gap

| Within 28 days of merge | Agent pull requests | Human pull requests |
| --- | --- | --- |
| Bad merge (reverted or fixed) | 13.7% | 7.0% |
| Reverted | 0.2% | 0.2% |
| Bad merge, fixed within 72 hours | 10.1% | 5.2% |
| Any later change to its lines | 62.6% | 41.8% |

"Human" here means the strict comparison group: pull requests from people with no agent marker, who never opened a marked pull request in that repository. Intervals and the looser variants are in the [method](#method) section.

I'll give differences in percentage points: 13.7% minus 7.0% is 6.7 points, which means about 7 more bad merges per 100 agent pull requests than per 100 human ones. That raw gap shrinks when you compare like with like:

- **In the same repository**, agent pull requests were bad merges 3.5 points more often, about 3 or 4 more per 100 (95% interval +2.3 to +4.8, across 167 repositories). The agent rate was higher in 109 of them, lower in 47, and equal in 11.
- **In the same repository and the same size band**, the gap was 1.1 points, about 1 more per 100 (−0.2 to +2.4, 140 repositories). That interval includes zero.

The reason is size. 29% of agent pull requests changed more than 500 lines, against 15% of human ones. Large pull requests got fixed more often in both groups. Among agent bad merges, 58% were large.

Some measures stay above zero at equal size, among them fixes that explicitly name the pull request (+1.7 points, +0.3 to +3.1) and any later change to its lines (+7.1 points). Agent code gets reworked more in general, not only fixed.

![A hand-drawn bar chart, to scale: agent minus human bad-merge rate. All repositories pooled, 6.7 points. Same repository, 3.5 points. Same repository and size, 1.1 points, with an interval from minus 0.2 to plus 2.4 that includes zero. Below: agent pull requests were large twice as often; 29% changed over 500 lines, against 15% of human ones.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/size-explains-the-gap.svg)

The gap between agent and human bad-merge rates, as the comparison gets fairer, in percentage points: 1 point is about 1 more bad merge per 100 pull requests. Bars to scale. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/size-explains-the-gap.svg)

Agent pull requests were large twice as often

Small: up to 50 changed lines

Agent **22%** Human **43%**

Medium: 51 to 500 changed lines

Agent **49%** Human **42%**

Large: over 500 changed lines

Agent **29%** Human **15%**

Each bar is the share of that group's pull requests in the size band, so each group's three bars add up to 100%. Changed lines are lines added plus lines deleted. Agent: 66,767 pull requests. Human: 17,822. Among agent bad merges, 58% were large.

87% of the agent pull requests carry a Claude Code marker, so these are mostly Claude Code numbers. Claude Code (+3.7 points) and Cursor (+3.0) were above the human rate in the same repositories. Copilot coding agent and Devin appear in only 16 and 10 repositories, and their intervals include zero.

## About half the flags were real defects

Two [AI raters](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/PROTOCOL.md#raters) read 200 audited pull requests and the changes that revised them. Each rater coded every row without seeing the group, the tool, the author, or the other rater's labels. Rater 1 was Claude Opus 5.5, the same model that wrote the study's scripts and set the thresholds. Rater 2 was Claude Fable 5.2, in a separate session. **No person checked these labels.** I had planned to code them myself and did not.

| Flagged bad merges confirmed as a defect the pull request introduced | Agent | Human |
| --- | --- | --- |
| Rater 1 | 42% (25 of 60) | 50% (30 of 60) |
| Rater 2 | 43% (26 of 60) | 47% (28 of 60) |

The two raters agreed on 93.5% of rows (Cohen's kappa 0.85, 95% interval 0.76 to 0.92). The [audit section of the results](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/results/RESULTS.md#audit) has every table. Precision was similar for both groups, so the comparison above is not skewed much by it. But the rates are. Weighted by precision, about **6% of agent pull requests and 3.5% of human ones** introduced a defect that was fixed or reverted within 28 days.

Few defects hid outside the flags. Among pull requests that only a looser rule flagged, 5% to 15% were real defects. Among reworked pull requests that no rule flagged, 5%. Fixes with neutral titles, like "update parser", are invisible to this method.

## An agent bug cost about the same, and was fixed sooner by the same author

Among bad merges, the fixes revised a median of 8 of the agent pull request's lines (7 for human ones) and took one change. The first fix came after a median of **34 hours** for agent pull requests and 53 hours for human ones.

Who fixed them is the striking part. For **79%** of agent bad merges, the fix was itself an agent pull request, and for 64% it came from the same author. For human bad merges, those shares were 26% and 35%. The usual loop is an agent change, then an agent fix a day or two later, from the same person.

![A hand-drawn loop. A person and their agent send a pull request that merges, then turns out to have a defect. An arrow loops from the defect back to the same agent: the first fix, a median 34 hours later. Below: 79% fixed by another agent pull request, 64% fixed by the same author, and 0.2% of agent pull requests were reverted.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/the-fix-loop.svg)

The usual path of an agent bad merge: fixed forward, fast, and usually by the same author's agent. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/the-fix-loop.svg)

The extra cost shows up in frequency, not size. Per 100 merged pull requests, agent ones drew 19.5 fixing changes, against 9.0 for human ones. That figure is not adjusted for repository or size.

## A human review made no difference for agent pull requests

Only 34% of agent pull requests got a human review before merge, against 59% of human ones. Comparing reviewed and unreviewed pull requests in the same repository:

| Signal at merge | Agent: share with it | Agent: change in bad-merge rate | Same, at equal size | Human: share | Human: change | Same, at equal size |
| --- | --- | --- | --- | --- | --- | --- |
| Human review | 34% | −0.9 (−3.8 to +2.1) | −1.1 (−4.0 to +1.5) | 59% | −2.5 (−7.7 to +1.7) | −3.0 (−8.1 to +0.2) |
| CI passing | 76% | **−2.3 (−3.4 to −1.2)** | **−1.8 (−2.8 to −0.7)** | 84% | **−3.2 (−5.6 to −1.1)** | **−2.4 (−4.4 to −0.7)** |
| Tests in the diff | 68% | +10.5 (+9.2 to +11.9) | +4.8 (+3.5 to +6.1) | 54% | +7.0 (+5.3 to +9.3) | +2.9 (+1.4 to +4.9) |
| Review threads | 38% | +8.4 (+6.3 to +10.5) | +3.9 (+2.0 to +5.5) | 35% | +4.8 (+3.0 to +7.0) | +1.8 (+0.7 to +3.6) |

Differences are in percentage points: −2 means about 2 fewer bad merges per 100 pull requests with the signal than without it. I added the "at equal size" columns after I saw the first two, so treat them as exploratory.

A reviewed agent pull request went bad about as often as an unreviewed one, at any size. Approving a pull request is not the same as catching what is wrong with it.

For human pull requests there is a weak hint the other way. At equal size, reviewed ones went bad 3 points less often, with an interval that just reaches zero, in only 34 repositories. It is a lead worth testing, not a finding.

## Passing CI was the one signal that went with fewer fixes

Pull requests whose last commit had passing CI were bad merges about 2 percentage points less often, about 2 fewer per 100, in both groups, in the same repository and at equal size. Of agent pull requests with a CI result, 76% were passing. Of the agent pull requests that went bad, 69% were.

GitHub has deleted checks, workflow runs and commit statuses after the retention period since October 1, 2026 ([changelog](https://blog.github.com/changelog/2026-10-01-actions-retention-now-covers-checks-runs-and-statuses/)). That is at most 90 days for public repositories. Some repositories in this study were fetched more than 90 days after their earliest merges, so I left their oldest CI results out rather than read a deleted check as "no CI". I also reran the CI analysis on the 135 repositories fetched in November, when none of their merges was 90 days old yet. It gave the same answer.

![Two hand-drawn panels about agent pull requests, compared within the same repository. Left, a person approved it: a reviewer with a magnifying glass over an approved pull request; bad merges about the same, minus 0.9 points, interval minus 3.8 to plus 2.1. Right, CI passed: a list of passing checks copied at merge into a box labelled kept, because GitHub deletes checks after 90 days; bad merges about 2 points fewer, minus 2.3 points, interval minus 3.4 to minus 1.2. Associations, not causes.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/review-and-ci.svg)

An approval did not change the odds for agent pull requests. A passing check did, a little: about 2 fewer bad merges per 100. GitHub deletes the check after 90 days. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/review-and-ci.svg)

## Tests in the diff went with more fixes, not fewer

Pull requests that changed a test file went bad more often. Holding size equal cut that difference in half (+4.8 points for agents), but did not remove it. Review threads and automated review behaved the same way.

I don't read this as "tests cause bugs". A test file comes with changes to behavior rather than to docs or config. Its lines can be revised by later fixes too: 80% of fixes touched test files. And as I wrote in [the last post](https://siddhantkhare.com/writing/what-your-next-coding-agent-can-learn-from-the-last-run), a changed test file tells you where to look, not what ran.

## Five bad merges, without names

These come from the agent bad merges that both raters confirmed and that a revert, a referencing fix, or a closed issue documents. I picked them to show different kinds of failure, so they illustrate the numbers above and estimate nothing. They name no repository and no person.

1. **A live-updates outage, fixed the same day.** In a collaboration app with 5,000 to 20,000 stars, a Claude Code pull request (about 1,250 changed lines) changed how the app signs in to its team service. It merged an hour after it opened, with passing CI and no human review. A background sync it added reset every team's live connection on each run, so other people's messages stopped appearing. The same author fixed it 10 hours later with a two-line change.
2. **A large feature port with ten follow-up fixes.** In a web platform with 5,000 to 20,000 stars, a Claude Code pull request ported a whole feature: about 27,000 added lines. It merged with no human review, and its CI read as failing. The feature listed entries on only one of the platform's sites, and a judging page brought back pairs the user had just skipped. A release was tagged before the first fix, which came 36 hours after merge. Ten fixes by two people followed.
3. **A reviewed change that broke some requests for a week.** In a Python developer library with more than 20,000 stars, a Devin pull request of about 180 lines added a content check to the request router. A person reviewed and approved it. The check ran on every route and turned some unrelated requests into server errors. A scheduled integration run caught it, and the one-line fix landed about 7 days later, after a release was tagged.
4. **A release pipeline that needed 25 fixes.** In a developer tool with more than 20,000 stars, a Claude Code pull request added a desktop app and its release jobs, among about 230,000 added lines, self-merged with passing CI and no human review. The release jobs could not build or sign the app on Windows and macOS. The first fix came 4 hours later. In all, the detector counted 25 fixing changes by three people.
5. **A test that turned every pull request red.** In a C# framework with 1,000 to 5,000 stars, a Claude Code pull request shipped a fix with a new test. It merged within minutes, with no human review and CI failing. The test passed on the author's machine and failed in CI, so other contributors' pull requests failed for 8.5 hours, until the same author fixed the test.
![A hand-drawn timeline on a log scale from 2 hours to over a week: hours from merge to the first fix for the five cases. Release jobs, 4 hours. Red test, 8.5 hours. Live updates, 10 hours. Feature port, 36 hours. Reviewed change, 7 days. A dashed marker shows the median for all agent bad merges, 34 hours. Caption: four of the five had no human review.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/cases-timeline.svg)

The five cases on one timeline, against the median for all agent bad merges. Log scale. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/cases-timeline.svg)

Four of the five merged with no human review, and three with CI failing on their last commit. The one that was reviewed still shipped its defect for a week.

## What I'd do with this on a team

**1\. Give agent pull requests a size budget.** Most of the gap was size. Ask the agent to split work into pull requests under about 500 changed lines, and to keep refactors, generated files and behavior changes apart. When a change can't be split, that is the one that needs a person's time.

![A hand-drawn sketch: give agent pull requests a size budget. An agent produces one big pull request, which is split into three smaller ones: a refactor, generated files, and a behavior change. A person with a magnifying glass reads the behavior change. Captions: each under about 500 changed lines; a person reads this one.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/split-the-big-one.svg)

Split by kind of change, and spend the review on the one that changes behavior. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/split-the-big-one.svg)

**2\. Don't merge agent pull requests on red or pending CI.** Passing CI was the only signal at merge that went with fewer fixes. Make your checks required, and don't let auto-merge fire before the slow checks report. Three of the five cases above merged with CI failing.

**3\. Keep the CI result with the change.** If CI at merge is the best predictor you have, don't let it expire with GitHub's retention. Write down, at merge, which checks passed, failed or were still running, and store it where you keep audit records. [`agent-strace review`](https://github.com/Siddhant-K-code/agent-trace/blob/main/docs/review.md#change-record) can write that as a change record (`--ci-checks --change-record change-record.json`). A step that copies the check results to your own storage works too.

![Two hand-drawn panels. Not yet: a pull request with one failed check, marked with a cross, and one still running, marked with a clock; wait, even with auto-merge on. Merge: a pull request whose checks all pass, with the result copied into a box labelled kept; every check green, result kept. Caption: make the checks required, and let the slow ones finish.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/the-merge-gate.svg)

Merge on green, and keep the green. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/the-merge-gate.svg)

**4\. Aim human review at what CI can't see.** An approval did not change the odds. For the confirmed agent defects, the raters' most common reason it got through was that no person reviewed it. The next most common was a defect that showed up only in a specific environment: an OS, a runtime, a configuration. A few came from code outside the diff, including changes that each passed CI alone and broke main together. (The raters agreed only loosely on these reasons.) So ask reviewers to check where the change runs and what calls it, not to read every line. A merge queue, or a rule that branches must be up to date before merge, catches the last kind.

**5\. Ask for a test that fails without the change.** A test file in the diff did not mean fewer fixes. Ask the agent to add or change a test that fails without its change, and to say which command ran it.

**6\. Make every fix name what it fixes.** Most agent bugs were fixed within days by the same author's agent. You can only see that loop when the fix names the original pull request. Ask for "Fixes a regression from #1234" or "Reverts #1234" in the title or description.

**7\. Measure your own rate.** For last month's merged pull requests, count the reverts and the fixes that name a pull request within 28 days. Compare agent and human pull requests in the same repository and the same size band, not across the whole organization. If fixes name what they fix (step 6), this takes an afternoon. My scripts are in [agent-pr-studies](https://github.com/Siddhant-K-code/agent-pr-studies/tree/main/agent-pr-rework).

![A hand-drawn sketch: make every fix name what it fixes. A merged pull request numbered 1234, and a later fix whose description says Fixes a regression from #1234, with an arrow back to it: now the two are linked. Below, tally marks: and you can count them, agent and human, in the same repository and size band.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/fix-names-what-it-fixes.svg)

A fix that names the change it repairs turns a hidden loop into something you can count. The tally is illustrative. [Open the full-size sketch.](https://siddhantkhare.com/blog/what-happens-after-an-agent-pull-request-merges/fix-names-what-it-fixes.svg)

Most of this fits in a few lines of `AGENTS.md`:

```markdown
## Pull requests

- Keep each pull request under about 500 changed lines. Put refactors,
  generated files and behavior changes in separate pull requests.
- Do not ask for a merge while a required check is failing or still running.
- Add or change a test that fails without your change, and say which
  command ran it.
- When a change fixes or reverts an earlier pull request, name it in the
  title or description: "Fixes a regression from #1234" or "Reverts #1234".
```

## What this can't tell you

- **These are associations.** Agent and human pull requests differ in task, author and team, even inside one repository. Size explains part of that, and the rest is unmeasured.
- **About half the flags are wrong, and an AI decided which half.** Two Claude models coded the audit and agreed with each other, but they could share blind spots. No person checked their labels.
- **The agent group is mostly Claude Code.** The numbers say little about tools that appear in only a few repositories.
- **Public, popular repositories only.** 1,000+ stars, active, with agents already opening pull requests. The largest projects are under-represented, because some could not be enumerated or cloned.
- **Only fixes with fix-like titles are seen.** A fix titled "update parser" is invisible, and a fix after 14 days counts only if it names the pull request.
- **Review on GitHub only.** Review over a call or in chat does not count. Agent reviews posted from a person's account count as human.
- **CI was read at collection, not at merge.** A check that ran after the merge can show as the merge-time state.

## Method

I wrote the [protocol](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/PROTOCOL.md) and froze it in a commit on November 26, 2026, before the full collection. Changes after that are logged as deviations, with the date and whether any outcome had been computed. There are [ten](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/PROTOCOL.md#deviations). The ones that matter for reading this post are summarized below.

### Repositories

I nominated repositories from the agent pull request samples of my earlier studies, kept every repository with at least 2 confirmed agent pull requests, and looked each one up on GitHub.

| Step | Repositories |
| --- | --- |
| In the September and October agent pull request samples | 73,472 |
| Nominated (2 or more confirmed agent pull requests) | 21,812 |
| Eligible: 1,000+ stars, a push since November 1, at most 4 GB, not a fork, mirror, archive or tool vendor organization | 435 |
| Visited, in a seeded random order | 291 |
| **Included** | **200** |

A repository was included if, among pull requests merged September 1 to October 26, 2026, it had at least 30 merged pull requests, 5 human authors, 5 agent pull requests and 5 human ones, and at least 80% of them mapped to commits on the default branch. 72 visited repositories failed that rule, 11 failed the mapping, and 8 failed to collect in all four attempts. Of the 200, 89 have 1,000 to 5,000 stars, 55 have 5,000 to 20,000, and 56 have more than 20,000. The [frame list](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/results/repos.csv) names every eligible repository, with its frame decision and no outcome.

### Groups

- **Agent:** a pull request with a marker from a coding agent: a Claude Code footer or session link, a Cursor agent link, a Codex task link, an Entire trail, or the Copilot coding agent or Devin bot as author.
- **Human (strict):** opened by a person with no such marker, no AI co-author or "generated with" line, and no marked pull request of their own in that repository. Agent use that leaves no marker still counts as human, which pulls any difference toward zero.
- Bots that are not agents, such as dependency updates and release automation, are left out.

### Tracing and outcomes

For each repository I cloned the default branch, mapped each merge, squash or rebase commit back to its pull request, and replayed the first-parent history forward to November 24, 2026. Every non-blank line a pull request added was tracked, except lock files, vendored, generated and minified files. A later commit that modified or deleted a tracked line revised it. Each later change was classed as a revert, a fix, a trivial fix, mechanical, or other, from its title, branch and labels.

Rates have 95% intervals from resampling repositories (2,000 draws). "Same repository" is the size-weighted mean of within-repository differences, over repositories with at least 5 pull requests in each group. Size bands are up to 50 changed lines, up to 500, and more than 500.

| Outcome, 28 days | Agent | Human | Agent minus human, same repository | Same repository and size band |
| --- | --- | --- | --- | --- |
| Bad merge | 13.7% (12.1 to 15.2) | 7.0% (5.1 to 9.4) | +3.5 (+2.3 to +4.8) | +1.1 (−0.2 to +2.4) |
| Fixed within 72 hours | 10.1% | 5.2% | +2.1 (+1.1 to +3.3) | +0.5 (−0.6 to +1.5) |
| Fix names the pull request | 17.2% | 10.3% | +2.7 (+1.1 to +4.5) | +1.7 (+0.3 to +3.1) |
| No 14-day cap on line-overlap fixes | 16.4% | 8.5% | +4.0 (+2.6 to +5.5) | +1.1 (−0.4 to +2.5) |
| Any fix touching a line (draft rule) | 34.4% | 17.5% | +8.2 (+5.7 to +10.8) | +4.1 (+1.4 to +6.5) |

### Audit

The audit drew 100 pull requests per group with a fixed seed: 60 bad merges, 20 flagged only by the looser rule, and 20 reworked but unflagged. The sheets hid the group, the tool, the author and the sample. Each rater read the pull request, its revising changes and their diffs, and recorded whether a change fixed a defect, whether the pull request introduced it, and its type, miss mode and severity.

I had planned to code the whole sheet myself as the human rater, with Claude Opus 5.5 as the AI rater. I did not have the 17 to 33 hours it needed. In its place a second AI rater, Claude Fable 5.2, coded the whole sheet in a session that saw none of the first rater's labels. A 40-row human check was planned and dropped before any row was coded. Both changes are logged as deviations.

### Changes after the plan was fixed

The ones that matter for this post:

1. A second rater was added, then replaced by a second AI rater (above).
2. The audit sheet was changed so it no longer showed which rows the detector had flagged.
3. Collection paused for three weeks when the laptop running it slept. Because GitHub now deletes checks after the retention period, CI results are left out for pull requests merged more than 90 days before their repository was fetched, and the CI analysis was rerun on the repositories fetched in November.
4. Cases are published only without names.
5. Eight repositories that failed in all four collection attempts were left out. Five of them are large, busy projects.
6. The "at equal size" comparison of review signals was added after the first results were seen. It is exploratory.

## Data

The [protocol](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/PROTOCOL.md), the [scripts](https://github.com/Siddhant-K-code/agent-pr-studies/tree/main/agent-pr-rework), the [full results](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/results/RESULTS.md) with their [tables](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/results/tables.md), and the [list of the 435 eligible repositories](https://github.com/Siddhant-K-code/agent-pr-studies/blob/main/agent-pr-rework/results/repos.csv) are in [agent-pr-studies](https://github.com/Siddhant-K-code/agent-pr-studies), under MIT for code and CC BY 4.0 for the rest. The raw data stays private. The tables name no person, and no table ties an outcome to a repository.

---

*I write about AI coding agents, agent infrastructure and security. You can find all my writing on my [writing page](https://siddhantkhare.com/writing). Discuss this post with me on [X](https://x.com/siddhant_K_code) or connect with me on [LinkedIn](https://linkedin.com/in/siddhantkhare24).*