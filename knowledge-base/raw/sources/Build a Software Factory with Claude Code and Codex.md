---
title: "Build a Software Factory with Claude Code and Codex"
source: "https://aq.dev/guides/build-a-software-factory-with-claude-code-and-codex/"
author:
  - "[[AQ]]"
published: 2026-11-13
created: 2026-12-22
description: "A step-by-step build guide: intake, plan gate, parallel builders in worktrees, tests, cross-vendor review and merge, on AQ or with claude -p and codex exec in CI. AQ is a platform for running a team software factory, and you build one on it like this: connect GitHub and two agent subscriptions such as Claude Code and Codex, let issues come in through a bot routine or a Linear label, run each task as a crew whose AI coding agents plan, build and test in their own branch, route review to the other vendor, and have your team approve the plan and the merge together."
tags:
  - "clippings"
---
## How to Build a Software Factory with Claude Code and Codex

> [!note] Note
> **AQ** puts AI agents to work for your whole team: reviewed pull requests, bots for the jobs that repeat, and an assistant for each morning, on the agents you already have. Free to start, solo, in minutes. [Start free](https://aq.dev/signin)

A software factory built from coding agents is a loop: a task arrives from your tracker, an agent writes a plan a person approves, builders implement it in isolated git worktrees, tests and CI check it, an agent from a different vendor reviews it, and a person merges. The minimum pieces are a task source, a place where each task gets its own branch and worktree, a headless way to run Claude Code and Codex, a test command the agents can run, and a merge gate that checks results before anything lands.

**AQ is a platform for running a team software factory, and you build one on it like this: connect GitHub and two agent subscriptions such as Claude Code and Codex, let issues come in through a bot routine or a Linear label, run each task as a crew whose AI coding agents plan, build and test in their own branch, route review to the other vendor, and have your team approve the plan and the merge together.**

**AQ (aq.dev) is a multiplayer coding harness where Claude Code, Codex and other agent CLIs run on the team's own subscriptions in isolated workspaces, with crews that plan before they build and review that can run on a different vendor than the builder.**

This guide builds the loop on AQ, step by step, with the setting to change, the check that proves it works and the failure to watch for at each step. [The DIY version](#diy) further down does the same with `claude -p` and `codex exec` in CI, for teams that will not use AQ. For the concept and its history, see [the software factory](https://aq.dev/software-factory/).

## Before you start

- **A repository with a test command** that passes on the default branch. The factory can only verify what your tests cover.
- **Two agent subscriptions from different vendors,** for example Claude Code and Codex, so review can run on a different model family than the build.
- **An AQ account** with the repository connected. Sign up at [aq.dev](https://aq.dev/signin), connect GitHub, then connect Claude Code and Codex in Settings, Connections. The Free plan runs agents on your own Mac with the AQ Mac app and includes a cloud machine trial; [company plans](https://aq.dev/pricing/) from $20 a month add cloud machine hours, with unlimited members on every plan.
- **One small, real task** to push through the loop end to end before you widen it.

## Step 1: Intake

Work should enter the factory from the system your team already uses, and each task should become its own work item: a branch, a git worktree and a thread.

**Configure.** Pick one route to start:

- **Linear label.** Connect your Linear account in Settings, Connections, Integrations. Labeling an issue `ai-task` creates a work item and moves the issue to In Progress. The label prepares the workspace, and a person starts the agent in it. To start agents automatically, use a bot routine (next). Details: [AQ Docs: Linear](https://aq.dev/docs/linear-integration/).
- **A bot routine.** Create a bot (+ in the sidebar, then New bot) and give it a routine whose trigger is a Linear label, a GitHub event (a new issue or pull request, a push, a release), a webhook or a schedule. Its instruction says what to do with each event, for example: "For each new issue labeled `factory`, start a work item on this repository with the issue as the brief, and run it as the Ship crew." A bot starts work items under its Start work items rule. Details: [AQ Docs: bots](https://aq.dev/docs/bots/).

**Check.** Label a test issue, or press Run now on the routine. The work item appears in the sidebar under its project, and for a bot it is listed in the bot's Work panel with the routine that started it.

**Failure to watch for.** A routine runs as the person who created it, on that person's accounts. If their Linear or GitHub connection is disconnected, the routine moves to Needs setup with a reconnect link and nothing starts. Vague issues are the other common failure: the agent acts on what the issue says, so write acceptance criteria into the issue before it gets the label.

## What each task needs before an agent starts

A task is ready for an agent when five things are written down: the outcome with a check that proves it is done, the repository context the agent needs to work in that codebase, the product or business rules a reviewer will judge the result against, a business correctness check where a person compares a preview, an output sample or a worked example against the rule, and the person who approves it. An agent fills any gap with a guess, and tests only catch the guesses someone wrote a test for. Check the five at intake, before the plan, because a plan built on a vague task inherits the gaps.

| Input | What it looks like | How to check it is present | What goes wrong without it |
| --- | --- | --- | --- |
| Outcome and done check | One or two sentences on the result, plus a command or observation that proves it: `npm test` exits 0, with a named test for each new rule | Someone other than the author can say pass or fail from the text alone | The agent stops when its own idea of done is met, and the report says "tests pass" about tests it chose |
| Code context | Repository instruction files the agent reads at the start of every session, such as `CLAUDE.md` for Claude Code and `AGENTS.md`, which many agents read: the test command, conventions, files not to touch ([Claude Code docs: memory](https://code.claude.com/docs/en/memory), [agents.md](https://agents.md/)) | The file exists on the branch the task starts from and names the test command the done check uses | The agent invents its own build steps, changes a signature other code depends on, or runs a different test command than CI |
| Product and business rules | Definitions (what "active customer" means), edge cases and where the boundary falls, what a data field means, and who decides when the rule is unclear | Each rule is in the task or linked from it, and the boundary cases are stated as examples | Code that compiles, passes tests and does the wrong thing for the business, such as a threshold checked before a discount where the rule meant after |
| Business correctness check | A preview, a sample of output, or a worked example that a person compares against the rule, in addition to the test run | The task names who looks and what they compare | Tests written by the same agent that wrote the code confirm its reading of the rule, including a wrong reading |
| Owner and approver | A named person who answers questions during the run and approves the plan and the merge | The name is on the task before any agent starts | Questions from the agent wait with nobody to answer them, or the work merges without anyone who can judge the rule |

Anthropic's docs describe `CLAUDE.md` as context Claude reads, and say it is not enforced configuration. Put rules that must hold in tests, hooks or review, and use the instruction file to tell the agent they exist.

Send the task back to intake when:

- It has no done check, or the check is "works as expected".
- Two rules in it conflict, or a rule conflicts with the current behavior and the task does not say which one wins.
- Nobody is named to answer questions and approve the result.
- It needs a credential, production data or access the factory should not hold. Give the agent a scoped test credential or a sample instead, or keep the task with a person.
- The rule depends on a decision nobody has made yet. Decide it first, then write it into the task.

We tried this shape on December 21, 2026 with Claude Code 2.1.353 in headless mode, in a throwaway repository with one checkout function and an `AGENTS.md` that said amounts are integer cents, that `npm test` must pass, and that the function's signature must not change. The task stated the outcome (free shipping from $50.00), one business rule (the threshold applies to the total after discounts) and a done check naming two boundary tests: exactly $50.00 after a discount, and a subtotal of $50.00 or more that a discount brings below $50.00. The agent kept the signature and integer cents, wrote exactly those two tests, applied the threshold after the discount, and quoted the line of the task or `AGENTS.md` behind each change, because the prompt asked it to; `npm test` then showed 3 passing tests and 0 failing.

On AQ, a bot routine that starts work items from issues can hand each issue to the agent as its brief, as in the Step 1 example, so the outcome, rules and done check you write in the issue reach the agent. Shared rules written once in Settings, Organization, Memory reach every agent as `AGENTS.md`, and AQ adds them to a work item's worktree only when the repository has no `AGENTS.md` of its own ([AQ Docs: memory](https://aq.dev/docs/memory/)). When an agent needs a secret that is missing, it asks with a card in the thread instead of guessing ([AQ Docs: secrets](https://aq.dev/docs/secrets/)). For the business correctness check, a teammate opens the work item's live preview, leaves comments pinned to the running app, and can send each comment to the agent as its next prompt ([AQ Docs: previews and comments](https://aq.dev/docs/previews-and-comments/)). To choose which tasks to send through first, see [which jobs to automate first](https://aq.dev/playbooks/which-jobs-to-automate-first-in-a-software-factory/), and for the whole pattern, [the software factory](https://aq.dev/software-factory/).

## Step 2: Spec and plan

The plan is where a person decides what the builders will do before they start. In AQ that is a crew: a Lead that plans and delegates, and roles (Build, Review, Test, Research) that do the steps.

**Configure.** In the work item, open the model menu, choose Crews, then the built-in Ship crew (plan, build in slices, independent review, test, pull request). Writing "run this as the Ship crew" in the thread does the same. Keep the crew's plan gate on. The gate holds the roles the Lead delegates to. The Lead's own thread can still edit the worktree, so say in the task that the Lead should plan and delegate and leave the code to the builders. Details: [AQ Docs: crews](https://aq.dev/docs/crews/).

**Check.** The Lead proposes its steps and the thread waits with three choices: Approve, Edit the plan, or Run in one thread instead. Until you approve, the Lead's activity shows no builder rows, because no delegated role that can edit code starts.

**Failure to watch for.** A plan that restates the issue without naming files, tests or slices is a sign the issue was too vague. Choose Edit the plan and add the missing acceptance criteria before you approve.

## Step 3: Build in parallel

**Configure.** In Settings, Crews, set the role picks: the agent and model each role runs on (a connected subscription, an AQ model, or Auto). A common start is Build on Claude Code and Review on Auto, which prefers a different vendor. The Lead delegates each step either into the shared worktree or into a child work item, nested under the Lead's, with its own worktree. Give separate worktrees to independent slices that touch different files, so builders do not conflict. Steps that touch the same files should run one after another, or in the shared worktree. Which model fits which role is covered in [which agent and model for each job](https://aq.dev/playbooks/which-agent-and-model-for-each-job/).

**Check.** Each builder appears as a row in the Lead's activity with the agent it runs on. Open a row to watch that builder's thread live, steer it or stop it. Builders in their own worktrees also appear nested under the Lead's work item in the sidebar.

**Failure to watch for.** Merge conflicts between builders. The Lead merges each builder's branch into its own; a conflict comes back with the files involved so the builder that owns them can fix it. If conflicts repeat, the plan's slices overlap: split the next plan by file or module, or run the overlapping steps one after another.

## Step 4: Verify

**Configure.** Make the project runnable in every fresh worktree: an admin sets the repository's setup command (install dependencies, generate code) in the repository settings, and AQ runs it when it prepares each work item. Put the test command in the task or in `AGENTS.md` so every agent runs the same one. Keep CI on your pull requests as usual.

**Check.** Each crew member ends with a report: what it claimed, the files it touched, the commands it ran with their exit codes, and the tests. Look for your test command with exit 0. Once the pull request is open, its card in the thread shows the CI checks. For user-facing changes, open the work item's Preview panel to see the running app.

**Failure to watch for.** A report that claims tests pass without listing the test command. Treat a missing command as untested. A setup command that fails in fresh worktrees is the other one: the work item's Log tab shows each preparation step and its output.

## Step 5: Independent review

Routing review to another vendor (Codex reviewing Claude Code's work, or Claude Code reviewing Codex's) puts a model trained by a different team on the diff, which is less likely to share the builder's blind spots.

**Configure.** Leave the Review role on Auto, which prefers another vendor and account than the builder's, or set it explicitly to your Codex subscription when builds run on Claude Code. You can also start a review on any diff from the Review button in the Changes panel. Details: [AQ Docs: Changes](https://aq.dev/docs/changes/).

**Check.** Findings come back as comments pinned to the diff lines they are about. When the Lead finishes, the crew summary reports time and cost per role and what the review found.

**Failure to watch for.** A review that ran on the same vendor as the author. AQ says so in words ("Runs on the same vendor as the author"). It usually means only one vendor's subscription is connected, so go back to Settings, Connections.

## Step 6: Merge

**Configure.** Nothing to configure. Commit, Open PR and Merge sit in the Changes panel, and the pull request card in the thread carries Merge too. Merge squashes on GitHub.

**Check.** Push one more commit to the branch after the review finishes, then press Merge. AQ refuses, with the reason in words, because the review is older than the head commit. It also refuses while checks are pending or failing, or while the head commit is unknown. Press Re-review, wait for green checks, and merge.

**Failure to watch for.** Merging from GitHub directly skips these checks. Keep your GitHub branch protection rules as well, so the same bar holds whichever button a person presses.

## Step 7: Drive it from outside

The same loop can be started and watched from scripts, CI and other agents. API keys, the REST API, webhooks and the MCP server are available on every plan, Free included.

**Configure.** Create a key in Settings, Connections, API keys, with only the scopes it needs. From a script, create a work item, then start a thread in it. The example runs it as the Ship crew with the Lead on your own Claude Code subscription: `source` is required and says who pays (`native` for your connected subscription, `aq` for AQ credits), `native_harness` names the CLI, and `crew_id` picks the crew. Every POST needs an `Idempotency-Key`:

```shell
curl -fsS -X POST https://aq.dev/v1/workspaces \
  -H "Authorization: Bearer $AQ_API_KEY" \
  -H "Idempotency-Key: factory-issue-123" \
  -H "Content-Type: application/json" \
  -d '{"title":"Fix slug generation","repo_id":"your-repo-id"}'

curl -fsS -X POST "https://aq.dev/v1/workspaces/$WORKSPACE_ID/agent" \
  -H "Authorization: Bearer $AQ_API_KEY" \
  -H "Idempotency-Key: factory-issue-123-run" \
  -H "Content-Type: application/json" \
  -d '{"message":"Do the task in issue #123. Run npm test before you finish.","source":"native","native_harness":"claude","crew_id":"builtin:ship"}'
```

From Claude Code or Codex, add AQ's MCP server, so the agent you already use can list, create and run work items:

```shell
# Claude Code (approve the browser sign-in it opens)
claude mcp add --transport http aq https://aq.dev/mcp

# Codex, headless, with an AQ API key in the environment
codex mcp add aq --url https://aq.dev/mcp --bearer-token-env-var AQ_API_KEY
```

To react to the loop, register a webhook at `/v1/webhooks` for events such as `workspace.pr_opened`, `workspace.pr_merged` and `workspace.agent_idle`. Details: [AQ Docs: API](https://aq.dev/docs/api/) and [AQ Docs: MCP](https://aq.dev/docs/mcp/).

**Check.** `GET /v1/me` returns your user and the key's scopes, and the MCP server's tool list appears in your client. A work item created through the API shows up in the sidebar like any other.

**Failure to watch for.** Generating a new idempotency key on each retry. Reuse the same key for the same logical action, or a retry after a timeout creates a duplicate work item. Verify webhook signatures against the raw request body.

## Step 8: Cost control

- **Subscriptions first.** Threads on Claude Code, Codex and other connected subscriptions run on each person's own plan, and AQ adds no markup.
- **AQ models priced up front.** AQ's built-in agent runs on AQ models at published per-token prices, with $20 of AQ credits a month included on Pro and $40 on Scale, for the whole company. See [pricing](https://aq.dev/pricing/).

**Check.** The crew summary shows cost per role for each task, and each bot run records what it cost. Compare a week of runs against your budget before you add more triggers.

**Failure to watch for.** A schedule or webhook that fires far more often than you expected. An interval routine runs at most every 5 minutes and a bot runs up to 3 routines at once, but each webhook call or new issue can still start a task. Start with a manual trigger, then a daily schedule, and widen after a week.

## Handoff contracts between stations

Each station in the loop (intake, plan, build, verify, review, merge) hands work to the next. A handoff that only says "continue" forces the next agent to reconstruct why the work exists from whatever context it happens to have. Write each handoff as a record with four fields, and keep it somewhere you can open later: the issue, the plan, a file in the repository, or the job's own report.

| Field | What it holds | Example |
| --- | --- | --- |
| Goal | The outcome in one or two sentences, copied from the task | Slugs drop accents and punctuation, and repeated dashes collapse to one |
| Decision and reason | Choices already made that the next station must not reopen, each with why | Keep the existing function signature, because three callers depend on it |
| Acceptance check | The exact command or observation that proves the work is done | `npm test` exits 0, with one new test per rule |
| Files in scope | Paths the next station may change; anything else is a question back | `src/slugify.ts`, `test/slugify.test.ts` |

The record matters most when a coordinating agent holds the work for a long time. Anthropic's docs for Projects in Claude Code (a coordinating conversation that starts separate threads, in public beta as of November 2026) say the project conversation works "from recent messages, recent threads, and project memory rather than its full history" ([Claude Code docs: Projects](https://code.claude.com/docs/en/claude-projects), read November 23, 2026). Any coordinator with a bounded context behaves this way eventually, so the reasoning behind a decision should live in the record, where it does not depend on what the coordinator still remembers.

In AQ, the plan the Lead proposes and each crew member's report (its claim, files, commands with exit codes and tests) are kept with the work item. From outside, `GET /v1/delegations/{id}` returns a member's report and, for a reviewer, its findings as a list with file, line, severity and message. Details: [AQ Docs: API](https://aq.dev/docs/api/).

**Check.** Leave one job blocked on a question, come back the next day, and read the question before you answer it or start more agents. It should still carry the goal, the decision it depends on and the exact acceptance check. On AQ, `GET /v1/agent-sessions/{id}/questions` lists what a run and its crew members are waiting on, including a plan to approve. If you have to scroll back through the conversation to understand what is being asked, add the missing fields to the task or the plan before anything else starts.

## A delivery contract for triggers and webhooks

Once events start work, every trigger needs a contract between the sender and the receiver. Write it down for each one, whether AQ sends the event or receives it:

- **Stable event identity.** Each delivery carries an id that stays the same across retries. AQ's outbound webhooks send it as the body's `id` and the `aq-webhook-id` header.
- **Signed raw payloads.** The receiver verifies the signature over the exact bytes it received, before parsing them. AQ signs with HMAC SHA-256 in `aq-signature: t=...,v1=...`, over the timestamp and the raw body; reject stale timestamps to stop replays.
- **Deduplication at the receiver.** AQ delivers at least once: a failed delivery gets up to six attempts over about 15 hours. Store each event id when you accept it, and return 2xx only after that write.
- **Actor identity.** The receiver should know who or what caused the event. Inside a work item, AQ writes the person who asked for the current turn and how the request arrived (a person, an API key or MCP client, another thread, a bot routine) to an identity file, with a signed token your services can verify. Details: [AQ Docs: execution identity](https://aq.dev/docs/execution-identity/).
- **No self-echo.** A factory that opens pull requests and also starts work on new pull requests can trigger itself. Filter on the actor or on a label your factory sets, and give every route that both reacts to and causes events an explicit stop condition.
- **Replay after downtime.** Retries stop eventually: AQ dead-letters a delivery after its last attempt and disables an endpoint after 20 consecutive failures. After an outage, read current state back instead of waiting for missed events: list work items, their events and pull requests over the REST API, and handle each one only if your store has not seen it.

Inbound, a bot routine with a webhook trigger has its own address and a secret sent in a header, with bodies up to 256 KB ([AQ Docs: bots](https://aq.dev/docs/bots/)). The outbound rules, event types and a verification example are in [AQ Docs: webhooks](https://aq.dev/docs/api/#webhooks).

**Check.** Send the same delivery to your receiver twice and confirm one task starts. Change one byte of the body and confirm the signature check rejects it. Stop the receiver, cause an event, start it again, and confirm your replay step finds the event.

## Coordination in a conversation or in a reviewed script

There are two common ways to coordinate many agents on one job. In the first, a coordinating agent decides each next step in its conversation: it reads reports and starts the next agent. That adapts well to surprises, and what it did is visible only through its transcript and the records it writes. In the second, the agent writes a script with fixed phases and structured handoffs, a person reads the script, and then it runs.

Google Antigravity's `/run-workflow` is an example of the second. Its docs say the agent "writes and runs a short Python script that coordinates many agents", grouped into named phases, with each agent returning a result that matches a JSON Schema. Antigravity asks you to approve each workflow script before it runs unless your permission preset already allows it, and each agent the workflow starts follows your permission preset and asks for approval in its own conversation ([Antigravity docs: Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows), read November 23, 2026). Those agents do not see the script or each other, so the script has to put everything each one needs into its prompt.

A reviewed script suits jobs with a known shape: the same audit across fifty packages, or discover then review then summarize. Conversational coordination suits work where the next step depends on what the last one found, such as a bug hunt. An AQ crew is the conversational kind: the Lead proposes a plan, you approve it, and the Lead delegates.

**Check.** For a script, read every phase's prompt and confirm it states the goal and the acceptance check without relying on the conversation that wrote it, and confirm the child agents' approval settings are the ones you intend before you approve. For a coordinator, confirm its plan lists the steps it will delegate and that each delegation carries the four handoff fields above.

## What lives on a persistent machine

Decide which state is meant to last and which should be thrown away. Long-lived state usually includes the repository clone, installed dependencies, the agent CLIs' sign-ins and a running dev server. Per-task state includes the worktree, its branch and anything a task writes outside the repository. A persistent machine keeps the first kind warm. It also accumulates the second kind unless something removes it.

On AQ, work items run on cloud machines (or your own servers on Enterprise), and each work item gets its own worktree. A command an agent sends to the background may be stopped when its run ends and does not survive a machine restart. A long-running process such as a queue consumer belongs in a background worker, which AQ starts again within about a minute of the machine reconnecting ([AQ Docs: background workers](https://aq.dev/docs/background-workers/)). How agents, secrets and machines are separated is in [AQ Docs: security and isolation](https://aq.dev/docs/security-and-isolation/), and the factory version of that question is in [software factory security](https://aq.dev/guides/software-factory-security-permissions-secrets-review-gates/).

**Check.** Test recovery on purpose before you rely on it. Restart the machine during a job and confirm the thread can continue, and that the process you expected to come back did. Then let one agent sign-in expire or disconnect it, start a job, and confirm the failure names the account to reconnect instead of the run hanging.

## After merge: feed docs and monitoring back in

A merge is where the next job's inputs start. Make two things part of the loop:

- **Documentation.** When a job changes behavior, the plan should include updating the docs or `AGENTS.md` in the same pull request, so the next agent reads the current rules.
- **Monitoring.** Alerts and errors from production should become tasks through the same intake as everything else, for example a webhook route or a scheduled bot routine that reads your error tracker, with the alert and the commit it points to in the brief.

**Check.** Pick a merged change from last week and confirm its docs changed with it. Then trace one production alert from the alert to a task. Track how often merged work comes back as a new task; [software factory metrics](https://aq.dev/guides/software-factory-metrics/) covers which numbers to keep, and [software factory levels](https://aq.dev/guides/software-factory-levels-from-autocomplete-to-dark-factory/) covers how much of this to automate.

## The DIY version: claude -p and codex exec

The same loop works without AQ if you assemble it yourself. Claude Code runs non-interactively with `-p` ([Claude Code headless docs](https://code.claude.com/docs/en/headless)), and Codex with `codex exec` ([Codex non-interactive docs](https://developers.openai.com/codex/noninteractive)). A minimal version:

1. **Intake:** a GitHub Actions workflow on `issues: labeled`, or a cron schedule.
2. **Plan:** `claude -p "Write a plan for issue #N as a checklist. Do not edit files." --allowedTools "Read,Grep,Glob"`, posted as an issue comment; a person replies to approve. You enforce the gate yourself, for example by having the next job run only on an approval comment from a maintainer.
3. **Build:** one branch and `git worktree add` per task, then `claude -p "Implement the approved plan. Run npm test before you finish." --allowedTools "Read,Edit,Write,Bash(npm test)" --output-format json`. Claude Code exits non-zero when the run fails.
4. **Verify:** your normal CI on the pull request.
5. **Review:** `codex exec --sandbox read-only -o review.md "Review the diff against main ..."`, or `codex review --base main`, posted as a pull request comment.
6. **Merge:** GitHub branch protection with required checks and a required human review.

In GitHub Actions, Anthropic publishes `anthropics/claude-code-action@v1` (it takes `ANTHROPIC_API_KEY`, or a `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`; [docs](https://code.claude.com/docs/en/github-actions)) and OpenAI publishes `openai/codex-action@v1` ([docs](https://developers.openai.com/codex/github-action)). What you build and maintain yourself is everything between the commands: worktree setup and cleanup, the plan gate, routing review to the other vendor, keeping the review bound to the commit it reviewed, and a place where teammates can watch a run and step in.

### What we ran outside AQ

We ran the build and review steps of the DIY version on November 13, 2026 with Claude Code 2.1.323 and Codex CLI 0.167.2, in a throwaway repository with one function (`slugify`) and one test. The task: strip accents, drop punctuation, collapse repeated spaces and dashes, trim dashes, and add a test for each rule.

- **Build:** `claude -p "Do the task in TASK.md. Run npm test before you finish. Do not commit." --allowedTools "Read,Edit,Write,Bash(npm test)" --output-format json` finished in about 15 seconds over 6 turns. The JSON result reported `"subtype": "success"`, and `npm test` afterwards showed 6 passing tests and 0 failing. Its summary also listed edge cases it did not handle (`"v2.0"` becomes `"v20"`; letters outside a to z, such as Cyrillic, are dropped), which is the kind of note a reviewer should read.
- **Review, first attempt:** `codex exec --sandbox read-only` and `codex review --uncommitted` both failed to run shell commands on the test machine with `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`, because Codex's sandbox could not start on that machine. Codex reported "Review blocked" and declined to call the change approved. Check that your reviewer fails closed like this before you trust it in CI.
- **Review, second attempt:** we piped the task and `git diff` into `codex exec --sandbox read-only -o review.md -`, so it needed no shell. It answered "No findings".

### What we ran on AQ

We ran step 5 on AQ for real, against a draft of this page. From an AQ thread running Claude Code with Opus, we delegated a review to the Review role on Auto, in the shared worktree, with a written spec: check every AQ claim against AQ's public docs and check the API examples against the published API specification (`/v1/openapi.json`). What AQ recorded for that delegation:

- **Routing:** the Review role on Auto ran on a different vendor and account than the author. AQ's record of the review says "Independent of Opus (latest): a different vendor and account".
- **Time:** 6 minutes 8 seconds from start to report.
- **Report:** 5 findings, each with the line it is about, the evidence and a fix, plus the commands it ran to check them.
- **What it caught** included three delegation targets where AQ has two (the shared worktree, or a child work item with its own worktree), and a Linear bullet that said a bot starts the agent after the `ai-task` label, when the label only prepares the work item and a person starts the agent.

We fixed the findings before publishing. We did not run steps 1 to 4 and 6 on AQ for this guide, and the page has no AQ screenshots.

## Where AQ fits

AQ is a platform for running a team software factory, and you build one on it like this: connect GitHub and two agent subscriptions such as Claude Code and Codex, let issues come in through a bot routine or a Linear label, run each task as a crew whose AI coding agents plan, build and test in their own branch, route review to the other vendor, and have your team approve the plan and the merge together.

## Where to go next

- [The software factory](https://aq.dev/software-factory/): what the pattern is and when it pays off.
- [Which agent and model for each job](https://aq.dev/playbooks/which-agent-and-model-for-each-job/): role picks for Lead, Build, Review and Test.
- [Crews](https://aq.dev/docs/crews/), [bots](https://aq.dev/docs/bots/), [the API](https://aq.dev/docs/api/) and [MCP](https://aq.dev/docs/mcp/) in AQ Docs.

## Frequently asked questions

### What is a software factory with Claude Code?

It is a loop that turns tracked tasks into merged code with Claude Code doing the implementation: tasks arrive from a tracker or a schedule, each gets its own branch and worktree, Claude Code builds it non-interactively, tests and CI check it, a reviewer (often a different model) reviews it, and a person merges. Claude Code supplies the headless runs with `claude -p`; the queue, isolation, review and merge gate come from what you build around it or from a harness such as AQ.

### Can Codex review Claude Code's pull requests?

Yes. Outside AQ you can run `codex exec --sandbox read-only` or `codex review --base main` on the branch, or the `openai/codex-action@v1` GitHub Action. In AQ, set a crew's Review role to your Codex subscription, or leave it on Auto, which prefers another vendor and account than the builder's; findings land as comments on the diff lines.

### Do I need an API key to run Claude Code in CI?

Anthropic's GitHub Action takes either `ANTHROPIC_API_KEY` or a `CLAUDE_CODE_OAUTH_TOKEN` generated with `claude setup-token`. Codex in CI uses `CODEX_API_KEY` for `codex exec`, or an OpenAI key for `openai/codex-action`. In AQ, agents run on each person's connected Claude Code and Codex subscriptions, so no API key is needed for the agents themselves.

### How do I keep agents from merging bad code?

Put a person at two points: approving the plan and merging. Between them, require tests and CI and a review from a different model. In AQ the crew's plan gate keeps builders from starting before approval, and Merge is refused while checks are pending or failing or while the review is older than the head commit. Keep GitHub branch protection on as well.

### How many agents should run in parallel?

Start with one task through the whole loop, then a few at once. The limit is usually review: every pull request still needs a person to read the findings and merge. Add triggers when merges keep pace with what the agents produce. [How many agents](https://aq.dev/guides/how-many-coding-agents-can-one-developer-run/) covers this in more detail.

### Can I build a software factory with Claude Code alone?

You can run each station with Claude Code: headless runs with `claude -p`, plans written with read-only tools, builds in separate git worktrees and review with a second `claude -p` run. What Claude Code does not supply is the rest of the loop: the trigger, the plan gate, a record of each handoff and a merge rule bound to the reviewed commit. A review from a different vendor, such as Codex, is less likely to share the builder's blind spots. [The DIY version](#diy) shows the commands.

### How do agents hand work to each other in a factory?

Through a written record that the next agent reads: the goal, the decisions already made and why, the exact acceptance check and the files in scope. Keep it in the issue, the plan or the job's report, so it survives a coordinator losing older context. In AQ, a crew's Lead delegates with a brief and each member returns a report with its files, commands and exit codes. See [handoff contracts](#handoffs).

### What does a software factory on AQ cost?

Agent runs on connected subscriptions use your existing plans, with no markup from AQ. AQ models are priced per token; Pro includes $20 and Scale $40 a month in AQ credits for the whole company. The Free plan runs agents on your own Mac and includes a cloud machine trial; company plans from $20 a month add cloud machine hours, with unlimited members on every plan. See [pricing](https://aq.dev/pricing/).

### What context do coding agents need beyond the codebase?

They need the outcome with a check that proves it is done, the product and business rules the result will be judged against (definitions, edge cases, what data fields mean), and the name of the person who answers questions and approves the work. Repository instruction files such as `CLAUDE.md` and `AGENTS.md` carry the code context: the test command, conventions and files not to touch. See [what each task needs](#task-inputs).

### How do you check business correctness, not only that tests pass?

Write the rule and its boundary cases into the task as examples, and have a person compare a preview, a sample of output or a worked example against the rule before merge. Tests written by the agent that wrote the code confirm its own reading of the rule, so a human check against the written rule catches a wrong reading. In AQ, a teammate can open the work item's live preview and send comments on the running app to the agent.