---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-lance-martin-unhobbling-agent-harnesses
source_title: "Unhobbling agent harnesses / claude.dev Blog"
source_author: "Lance Martin"
source_url: "https://claude.dev/blog/unhobbling-agent-harnesses/"
tags:
  - source/summary
  - harness-engineering
  - prompt-engineering
  - multi-agent
  - anthropic
source_ids:
  - src-2026-12-08-lance-martin-unhobbling-agent-harnesses
status: active
---

# Unhobbling Agent Harnesses

## Summary

Lance Martin's post on Anthropic's claude.dev blog argues that harnesses must balance "adding
structure" against "getting out of Claude's way". The "goldilocks" zone of structure "changes from
model to model". Structure added to patch weaknesses in earlier Claude models becomes an anti-pattern
once the model no longer has that weakness. The post groups the anti-patterns into three families:

- patching a gap the model no longer has;
- telling the model how to solve problems;
- hiding or distorting resource signals (time, tokens, effort).

Most anti-patterns are illustrated on Anthropic's own toy support-desk benchmark, where most raise
cost; the post reports no accuracy gain for the ritual and reviewer tests, and an undersized budget
cut late-shift resolution. The post ends with guidance and three audit commands
(`/claude-api prompt-audit` and `/claude-api harness-audit` in Anthropic's `claude-api` skill, plus
`/doctor prompt-audit` in Claude Code). The measurements are first-party, small, and on a benchmark
the authors describe as a toy. The audit result comes from anti-patterns they planted themselves,
which they call "illustrative".

## Key claims

### Patching a gap the model no longer has

- **Verification rituals.** Starting with Opus 5, models "began to check their own work without being
  asked". An instruction to look the order up again after any refund or escalation "raised cost by
  ~23% per ticket on average across all 44 tickets" (1.59¢ to 1.95¢) "without any gain in
  performance".
- **Redundant review.** The game-maker harness moved from an evaluator after each build stage (Opus
  4.5) to "a single work completion check of the final application" (Opus 4.6). Now `/goal` in Claude
  Code or dynamic workflows in Claude Managed Agents can run that final check. A reviewer checking every tool call
  "raised cost per ticket by ~89% and didn't improve accuracy" (1.81¢ to 3.42¢).
- **Reasoning scaffolds.** With Opus 5.5, "instructions that ask Claude to write out its reasoning may
  even cause a request to be declined."

### Telling the model how to solve problems

- **Fixed process guidance.** For Opus 5 and Fable 5, Claude Code "removed over 80% of its system
  prompt, including many fixed rules, with no measurable loss on coding evaluations". For example,
  the rule to avoid comments was replaced by matching the surrounding code's "comment density, naming,
  and idiom".
- **Fermat's Last Theorem.** The first formalization needed Prove2Me, a platform that organized the
  agents' work. A later run, using an early Fable 5.2 rather than a model "roughly comparable to
  Claude Fable 5.1" and "Starting with parts of the earlier proof", replaced it with "general tools,
  like git and a SQL database", finished faster and "used one-third of the output tokens". The lead
  agent created its own tables. A 1,000-agent team reached "36,612 writes and 311,734 reads" by hour
  30.
- **Narrow tools.** These help weaker models, but "a narrow tool can become a ceiling because its
  author decides in advance what it can do."
- **Mis-calibrated sub-agents.** Requiring Claude to delegate fact-finding to a specialist, rather than
  just offering one, "raised cost per ticket by ~55%" (1.63¢ to 2.52¢). Claude often looked the order
  up again anyway.

### Hiding or distorting resource signals

- **Undersized budgets.** The setup was a visible 6,000-token countdown for a shift of 12 tickets.
  "Nothing enforced the limit", but Claude stopped and "wrote hand-off notes that nothing picked up".
  It resolved 37 of 90 late-shift tickets (41%) against 90 of 90 with a 40,000-token countdown.
- **No sense of time.** Opus 5.5 is "highly responsive to elapsed time" when a harness shows it, which
  helps pace sub-agents.
- **Boosters.** "Be extra careful on every ticket" raised cost about 11% (1.59¢ to 1.77¢).

### Guidance and audits

- The guidance:
  - give general tools (shell, SQL), but "Keep narrow tools that enforce a boundary";
  - avoid mandatory delegation and fixed sub-agent roles that mirror an org chart;
  - control depth with effort rather than boosters ("If work looks shallow, try higher effort before
    adding instructions");
  - show real time and token limits, and keep hard limits as backstops.
- `/doctor prompt-audit`, `/claude-api prompt-audit` and `/claude-api harness-audit` look for these
  patterns. On eight planted anti-patterns (five prompt, three harness), the audits cut cost per
  ticket from 2.23¢ to 1.72¢ (about 23%), and accuracy rose from 99.1% to 99.9%.
- For unattended runs, give Claude "a tool to report problems with its task or environment".

## Why it matters

The post turns the vault's "the instructions may not be doing much" thread in [[Coding Agent Harness]]
into a named catalogue with per-pattern cost figures from Anthropic itself. Its mandatory-delegation
result is a measured cost for a choice [[Agent Delegation]] discusses mostly in design terms. Its
tool-design guidance gives a narrow-versus-general rule for [[Tool Roster Economics]], with an
exception for tools that enforce a boundary. Its effort and budget results belong in
[[Reasoning Effort Control]]: effort is the recommended dial, and a visible but undersized budget
degrades work even when nothing enforces it.

## Tensions / open questions

- **Toy benchmark, small deltas, vendor source.** The support-desk tickets are cheap (1.59¢ to 3.42¢)
  and accuracy is near ceiling (99.1% to 99.9%). The post does not show that cost overheads of this
  size, or the lack of accuracy gains, hold on hard tasks. Run counts and variance are not reported
  except for the ritual test (44 tickets) and the budget test (18 shifts).
- **The audit result is circular by construction.** The patterns were planted one at a time and then
  found by audits written to find them. The authors say so.
- **Unmeasured claims.** The 80% prompt removal, the Fermat's Last Theorem token saving and the
  reasoning-scaffold decline are reported without the underlying evals in this post. The 80% figure is
  already in the vault via [[Addy Osmani - Audit your Agent files]].
- **Agreement and disagreement elsewhere.** It agrees with
  [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] that strong models need
  less structure. But Freehand drops nearly all tools and rules, while this post keeps boundary tools,
  required approvals and hard limits. The budget finding also qualifies Freehand's "meter": a meter
  helps only if the limit it shows is sized to the work.
- Is the "goldilocks" zone measurable per model before deployment, or only by running audits after
  each model release?

## Affected pages

- [[Coding Agent Harness]]
- [[Agent Delegation]]
- [[Tool Roster Economics]]
- [[Reasoning Effort Control]]

## Raw capture

- [[knowledge-base/raw/sources/Unhobbling agent harnesses  claude.dev Blog]]

## Citations

- Canonical URL: <https://claude.dev/blog/unhobbling-agent-harnesses/>.
- Post on the claude.dev blog by Lance Martin, published December 8, 2026; captured December 10, 2026.
  The capture's title is "Unhobbling agent harnesses / claude.dev Blog".

## Related pages

- [[Coding Agent Harness]]
- [[Agent Delegation]]
- [[Tool Roster Economics]]
- [[Reasoning Effort Control]]
- [[Harness Optimization]]
- [[Anthropic]]
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
- [[Addy Osmani - Audit your Agent files]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
