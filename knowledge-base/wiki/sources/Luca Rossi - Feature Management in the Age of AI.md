---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-luca-rossi-feature-management
source_title: "Feature management in the age of AI"
source_author: "Luca Rossi"
source_url: "https://refactoring.fm/p/how-to-separate-deploy-and-release"
tags:
  - source/summary
  - feature-flags
  - release-management
  - ai-native-sdlc
  - human-oversight
source_ids:
  - src-2026-12-16-luca-rossi-feature-management
status: active
---

# Feature Management in the Age of AI

## Summary

Luca Rossi's Refactoring newsletter argues that when agents produce more code than people can review
closely, the **release** step becomes the place where humans keep control. That only works if
release is kept separate from **deploy**, which is what feature flags do. The piece covers why flags
matter more with agents, a traffic-light scheme for deciding which changes need a person, how to keep
flag debt from piling up, and whether to build or buy the flag system. It closes with a five-question
checklist. The piece was written **in partnership with LaunchDarkly**, whose CPO Jonathan Nolen was
"looped in", and it describes three LaunchDarkly products. The author says he will "only write my
unbiased opinion", but it should be read as **sponsored** practitioner opinion. It contains no
measurements.

## Key claims

### Deploy is not release

- **Deploy** "puts new code on production servers"; **release** "exposes it to users". Flags
  separate the two and act as "the swiss knife of continuous delivery". They allow trunk-based
  development (unfinished work merged behind a flag), gradual rollouts ("1% of users, then 10%, then
  everyone"), and a kill switch that turns off a misbehaving feature without rolling back code.
- What changed is volume. When a person shipped a couple of PRs a day, flags were arguably "a *nice
  to have*". With agents, more changes mean more to review, more to break and more to roll back.
  Rossi repeats his earlier view that staging alone is not enough: the answer is small diffs, flags,
  progressive delivery and production observability.
- Three questions for every released change: can you **control** who sees it, **measure** it on its
  own, and **switch it off** without touching everything else? If so, "a mistake in agent-written
  code reaches a small group of users and gets switched off, rather than becoming an incident."

### Where humans sit: a traffic light by damage

- Nolen calls full autonomy "a seductive trap". Rossi ties release rules to designing "the production
  system as a whole", an idea from his earlier piece on the software factory.
- Changes are sorted by how much damage they can do:
  - 🟢 agents ship and roll out alone (copy changes, internal tools, small UI fixes);
  - 🟡 agents ship behind a flag, "with automatic rollback and a person watching" (a new feature for a
    slice of users);
  - 🔴 a human approves the rollout (hard-to-revert changes such as payments, auth, data migrations).
- The classification can itself be automated: a system classifies each PR's risk and adds a flag
  where needed. Rossi suggests starting with recommendations a person approves and expanding "as
  trust builds up": trust "shouldn't be blind, or all-or-nothing".

### Flag debt

- Flags only pay off with discipline. Without it you get **flag debt**: stale flags, inconsistent
  naming, no owner. AI makes this harder (more flags) and easier (maintenance can be automated).
  Rossi's "strong opinion" is that easier maintenance is "*immensely* more relevant" than more frequent
  changes.
- Three strategies he says are easy to automate: open the flag's removal PR when the flag is created;
  cap temporary flags so that adding one means removing another, checked at PR time; and set aside
  fixed time for cleanup. He also recommends separating permanent flags from temporary ones.

### Build or buy

- A basic flag system (rules storage, an evaluation function, a way to change rules) is cheaper to
  build with agents, but it tends to grow into A/B tests, targeting and audit logs. It can become
  "the system with the highest throughput in your product", and an outage in it hits everything that
  depends on it.
- For most teams Rossi prefers a managed or self-hosted service (Unleash, GrowthBook, or a paid
  product). He describes LaunchDarkly's **CodeControl** (rollouts, automated rollbacks,
  experimentation), **AgentControl** (changing an agent's model provider, system prompt and tool access
  in production without redeploying), and **Release Autopilot** (classifies PR risk, adds a flag, rolls
  out against metrics, then opens a PR removing the old code and archiving the flag). These are
  vendor descriptions; no evaluation is given.

### Checklist

Can you roll back one change without redeploying? Is it written down who approves what? How do you
catch a misbehaving change in production, and how fast? For each risky area, is there a named person
who owns the kill switch? How do flags get deleted, and who owns that?

## Why it matters

Most of the vault's material on review risk tiers is about the merge step. This piece moves the same
logic one step later, to **who sees a change and how fast it can be turned off**. It matches the
practice reported in [[Addy Osmani - How the Claude Code Team Does Code Review]], where risk tiers set
human approvals and changes ship behind flags to employees, then `latest`, then `stable`. Rossi's
traffic light differs in one respect: his middle tier relies on a flag, automatic rollback, and "a
person watching" rather than on an approval. AgentControl also treats an agent's model, prompt and
tools as flags that can be switched at runtime. That links release practice to the runtime-control
side of [[Agent Security and Governance]], and it names a question that page rarely asks: who owns the
kill switch.

## Tensions / open questions

- **Sponsored.** The piece is a LaunchDarkly partnership, the hosted-platform section is mostly that
  vendor's product list, and the closing link goes to a LaunchDarkly guide. The "buy the plumbing"
  advice should be read with that in mind, even though open-source options are named.
- **No evidence.** The traffic-light tiers, the claim that flags make systems more stable, and the claim
  that easier maintenance outweighs volume are argued, not measured.
- Automating risk classification shifts trust to the classifier. The piece does not say how a
  misclassified red change would be caught. Osmani's source answers this partly with sensitive paths
  that always require a person.
- A "person watching" a yellow rollout is weaker than an approval. How much attention per change can
  people sustain at agent volumes?

## Affected pages

- [[AI-Native Software Development Lifecycle]]
- [[Agent Security and Governance]]

## Raw capture

- [[knowledge-base/raw/sources/Feature management in the age of AI]]

## Citations

- Canonical URL: <https://refactoring.fm/p/how-to-separate-deploy-and-release> (the captured link carried
  Substack `publication_id`, `post_id`, `isFreemail`, `r` and `triedRedirect` parameters, removed here).
- By Luca Rossi in the Refactoring newsletter, published 2026-12-16; captured 2026-12-16. The piece
  carries a partnership disclaimer for LaunchDarkly; gift-subscription and video blocks were excluded.

## Related pages

- [[AI-Native Software Development Lifecycle]]
- [[Agent Security and Governance]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[AI Code Review]]
- [[AI Agents in Production]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
