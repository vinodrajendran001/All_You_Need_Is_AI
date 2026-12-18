---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-lydia-hallie-claude-code-best-practices
source_title: "Rethinking Claude Code best practices"
source_author: "Lydia Hallie"
source_url: "https://claude.dev/blog/rethinking-claude-code-best-practices/"
tags:
  - source/summary
  - harness-engineering
  - agent-security
  - code-review
  - anthropic
source_ids:
  - src-2026-12-16-lydia-hallie-claude-code-best-practices
status: active
---

# Rethinking Claude Code Best Practices

## Summary

Lydia Hallie's post on Anthropic's claude.dev blog argues that Claude Code best practice "moved from
the prompt to your setup". Earlier in the year a developer steered, approved, said no, checked
output and started sessions. In long-running, parallel sessions that is "no longer feasible at every
step". Everywhere the human steps out, "something else has to take over": the **model**, the
**harness** (Claude Code itself) or the **environment** (laptop, sandbox, cloud machine).

The post has four parts (steering, approving, checking, orchestrating), each with copyable prompts.
It ends with a ten-point setup prompt. It is first-party vendor guidance. Its one quantitative result
is from an earlier Anthropic study, and the post itself limits how that result should be read.

## Key claims

### Steering: remove instructions, keep reasons, enforce the rest elsewhere

- Older-model habits "can even work against you". `IMPORTANT: always use the auth helper` makes a
  newer model "go off track". `/doctor prompt-audit` checks CLAUDE.md and skills "against the model
  you're running it on". The post advises rerunning it on every model change.
- It gives a removal table:
  - folder-structure descriptions;
  - "Think hard" (use the effort level instead);
  - IMPORTANT/MUST in caps ("Claude applies those too widely");
  - step-by-step instructions (a real procedure "fits better in a skill");
  - fixes for old mistakes;
  - anything a linter or hook can check.
- State the reason for each rule you keep. "A never or always in your CLAUDE.md **is still up to the
  model**", so an unbreakable rule "should be a deny rule, a hook or a CI check".

### Approving: auto mode, and what bypasses it

- Auto mode has been the default permission mode since August. It runs a classifier, "really just a
  second model", on most actions other than reading or editing project files. After blocks "three
  times in a row (or twenty times in total)" it asks the user.
- In an August study, "1,053 paid testers" saw one permission prompt swapped for "a clearly dangerous
  command". "Only about 14% of people caught it. Auto mode blocked 89% of those same commands". The
  commands were planted, so the numbers "don't tell you how often a command like that comes up or
  gets through in a normal session."
- Old allow rules bypass the classifier: "`Bash(git push *)` also matches `git push --force`".
  Trusted repos and hosts go in `autoMode` (`environment`, `allow`, `soft_deny`, `hard_deny`), which
  is read from the user's settings, not the repo. A "don't push" instruction given in conversation
  "can be gone after a compaction".

### Saying no: deny rules and the sandbox

- "If a tool call matches a deny rule, the classifier never even sees it." The test for needing a rule
  is "if Claude gets this wrong once, can you take it back?"
- Bash rules match command text only: `Bash(git checkout -- *)` misses `git checkout .` and
  `sh -c '...'`. Read rules miss `grep -r`, `cat .env*` and `source .env`.
- Deny rules "only see the command, not what it does". A compromised dependency inside `npm test` can
  read `.env` and send it out. The OS-enforced sandbox blocks this, but exported shell tokens remain
  readable "until you add a rule". The sandbox "isn't a security boundary", and a cloned repo's own
  `.claude/settings.json` "can loosen these settings or even turn the sandbox off".
- Cloud sessions start from a fresh clone with no `.env`, SSH keys or GitHub token on the machine (the
  token is added "after the request leaves the machine"). Network access is Limited by default.

### Checking: tests, a Stop hook, CI and a fresh reviewer

- Write acceptance tests before code changes (end-to-end, property, differential). Add a `verify`
  skill, which "is still an instruction, so Claude can skip it". Optionally set `/goal`.
- A Stop hook decides by exit code. 0 lets Claude stop. 2 sends it back with stderr. "1 or anything
  else" is treated as a broken hook, so Claude "just finishes". Hooks run outside the sandbox, so the
  example runs checks only when `CLAUDE_CODE_REMOTE` is true. It should give up after three tries,
  and hooks are cancelled after ten minutes. Deny rules protect the hook, settings, `check.sh` and the
  acceptance tests from edits.
- CI on every PR, with CODEOWNERS and branch rules. "A skipped job also counts as passed."
- A fresh Claude reviewer reviews every PR first. REVIEW.md caps nits at five, because "One of our PRs
  went through more than fifty rounds" overnight.
- Risk tiers for trusted authors: zero, one or two human reviewers. "You don't want the author to pick
  which one it is." The work splits into three jobs: a fresh agent finds problems, the PR's agent
  fixes them, and pre-written rules decide the merge. Claude Ship (Code Review, PR Steward beta,
  Claude Approvals beta) automates this. Approvals should start "in observe mode".

### Orchestrating: a coordinator, and what threads lose

- In Claude Code Projects a coordinator starts cloud threads. "Cloud threads don't read the
  `.claude/settings.json` in your repo", so deny rules and hooks do not apply, and "CI and your review
  really have to catch it". The prompt "Run three at a time at most" is, the post admits, "really
  just a request".

## Why it matters

This is a vendor restating its own harness as a hierarchy of enforcement. Prompts are advisory, the
classifier is probabilistic, deny rules are deterministic but match text only, the sandbox is
OS-enforced but "isn't a security boundary", and CI and branch rules are the final backstop. That
gives [[Agent Security and Governance]] a first-party map of what each layer cannot catch.

For [[Coding Agent Harness]] it extends [[Lance Martin - Unhobbling Agent Harnesses]] from "delete
outdated structure" to "move hard rules out of prose". For [[AI Code Review]] it supplies an
author/reviewer/merge-rule split and a nit cap tied to a fifty-round failure. For [[Loop Engineering]]
the Stop-hook exit-code semantics are a concrete stop rule with a retry cap.

## Tensions / open questions

- **One study number, read narrowly.** The 14% vs 89% result comes from planted commands in a test
  environment. The post explicitly declines to turn it into a real-world rate, and it reports no
  false-positive rate.
- **Layer gaps are admitted, not closed.** Text-only Bash rules, Read-rule bypasses, a sandbox that
  repo settings can loosen, and cloud threads that ignore repo settings each leave a gap. The post
  hands the cloud-thread gap to CI and review; the others fall back to the classifier, the sandbox or
  a manual check of the repo's settings file.
- **The three-try give-up lets failing code through**, and the post says so ("failing code can still
  get past this hook").
- **Product promotion.** Projects, PR Steward and Approvals are in beta, scheduled tasks are a
  research preview, Claude Ship is limited to Team and Enterprise, and the guide doubles as a product
  tour.
- How does the advice not to over-steer square with the many deny rules, hooks and CODEOWNERS
  entries it recommends? The post's answer is that enforcement belongs outside the model, not in the
  prompt.

## Affected pages

- [[Agent Security and Governance]]
- [[Coding Agent Harness]]
- [[AI Code Review]]
- [[Loop Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/Rethinking Claude Code best practices]]

## Citations

- Canonical URL: <https://claude.dev/blog/rethinking-claude-code-best-practices/> (utm parameter
  removed).
- Post by Lydia Hallie on Anthropic's claude.dev blog, published December 16, 2026; captured
  December 18, 2026. It links to an Addy Osmani post on verification and to Anthropic's code-review
  post; the Unhobbling post appears only in the site's article list.

## Related pages

- [[Agent Security and Governance]]
- [[Coding Agent Harness]]
- [[AI Code Review]]
- [[Loop Engineering]]
- [[Anthropic]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
- [[Addy Osmani - Audit your Agent files]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[William Hu - Building Always-On Agents]]
- [[Michal Przadka - I Am a Factory Worker Now]]
