---
type: concept
created: 2026-08-25
updated: 2026-12-31
tags:
  - concept
  - sdlc
  - coding-agents
  - governance
  - enterprise
source_ids:
  - src-2026-08-21-anthropic-ai-native-sdlc
  - src-2026-08-05-aibuilderclub-reviewing-ai-generated-pull-requests
  - src-2026-08-07-avi-chawla-claude-code-cost
  - src-2026-08-22-grok-bot-systems-engineering-working-note
  - src-2026-09-02-paolo-perrone-agentic-testing
  - src-2026-10-05-faik-ai-native-software-factory
  - src-2026-09-27-willison-llms-2026-so-far
  - src-2026-10-15-osmani-claude-code-review
  - src-2026-10-14-maevyn-decoherence-trap
  - src-2026-11-04-x-town-square-rebuild
  - src-2026-10-27-anthropic-agents-judgment-calls
  - src-2026-11-10-bytebytego-linkedin-ai-code-review
  - src-2026-11-11-bytebytego-github-copilot-rust-port
  - src-2026-11-13-orlanski-slop-moves-up
  - src-2026-11-19-tselovalnikov-10x-engineer
  - src-2026-11-19-anthropic-founders-playbook
  - src-2026-11-25-frank-rousseau-agentic-coding-open-source
  - src-2026-11-23-bas-nijholt-orchestrating-orchestrators
  - src-2026-11-25-goofyfish-make-your-own-game
  - src-2026-12-02-the-beach-agent-team-not-org-chart
  - src-2026-12-07-avi-chawla-ai-software-factory
  - src-2026-12-06-michal-przadka-factory-worker
  - src-2026-12-08-gergely-orosz-software-factory
  - src-2026-12-09-kieran-gill-state-of-agentic-engineering
  - src-2026-12-10-yehuda-cohen-outrun-ai
  - src-2026-12-16-luca-rossi-feature-management
  - src-2026-12-14-shashank-rust-rewrite-ai
  - src-2026-11-13-aq-software-factory-claude-code-codex
  - src-2026-12-20-sitong-influence-coworkers-agents
  - src-2026-12-23-eaternity-aws-hetzner
  - src-2026-12-07-carl-intellectual-life
  - src-2026-12-21-alphasignal-engineering-digital-twins
  - src-2026-12-21-borischerny-software-singularity
  - src-2026-12-17-siddhant-khare-agent-pr-rework
  - src-2026-12-24-troughton-smith-end-of-an-era
  - src-2026-12-30-zeyliger-lazycue-browser-tests
  - src-2026-12-30-naivefoal-excited-to-be-unemployed
status: active
---

# AI-Native Software Development Lifecycle

## Definition

The AI-native SDLC redesigns software development around agent-produced artifacts, feedback, and
runtime controls. The vault's anchor Anthropic playbook turns plan, design, build, test, deploy, and
maintain into a **loop of committed artifacts** rather than a linear chain of documents and sign-offs.
That is one concrete operating model, not the definition of every AI-assisted software factory.

## Why it matters

Most of this vault's agent material operates at the level of one developer and one harness. This concept is the layer above: what a *company's* process must become when [[Coding Agent Harness|coding agents]] write most of the diff. [[Anthropic - The AI-Native SDLC Playbook]] makes the case bluntly — code is no longer the bottleneck, and three things follow when build collapses to hours:

- The constraint moves to the stages either side of build, which still run at human speed.
- Controls stop matching reality. Reviewing every line by hand made sense when a person wrote it; it cannot keep up once agents do.
- Governance costs *rise*, because exceptions still route through committees that meet weekly or monthly.

The failure mode is therefore not "agents write bad code." It is an organisation that accelerates one stage and leaves the surrounding process to become the bottleneck it was never designed to be.

## The committed artifact is the mechanism

The single structural idea worth carrying: **every stage ends by writing one artifact to version control, and that commit triggers the next stage.**

| Stage | Artifact | Trigger |
| --- | --- | --- |
| Plan | `intent.md` | acceptance triggers requirements and design |
| Design | `spec.md` | approval triggers plan mode |
| Build | `plan.md`, then the diff and its tests | merged PR triggers the pipeline |
| Test | eval results in CI | passing gate allows deploy |
| Deploy | the PR with its review findings | release authorization |
| Maintain | the incident record | a breached control band writes the next `intent.md` |

Two properties make this more than bureaucracy. First, the early artifacts are deliberately Markdown because **a product owner and an agent can both read and act on the same file**; from build onward the artifact is code and its records. Second, the chain of commits *is* the audit trail — who asked for what, what the agent produced, who approved it — so traceability is a by-product of the workflow rather than a separate compliance activity.

This is the same principle [[Grok Bot Systems Engineering Working Note]] arrives at for agent teams generally: pass typed artifacts and evidence pointers, not conversations. Both sources independently reject narrative handoff in favour of a durable, checkable object.

## Where enforcement moves

The deepest shift is **from review-time to act-time governance**.

- **Institutional knowledge becomes versioned files.** `CLAUDE.md` carries commands, conventions, architecture, and — usefully — an explicit "things Claude gets wrong" section. Recurring procedures become [[Agent Skill|skills]] (`.claude/skills/*/SKILL.md`), such as a secure API review.
- **Hooks are guardrails and gates.** The same mechanism enforces conventions at build time and blocks a production deploy without a named release authorization. Policy becomes executable rather than documented.
- **Review is layered, not uniform.** Agentic review passes run first against a committed `REVIEW.md` that defines the passes, states what "important" means, caps the nits, and lists what not to report. Scarce human review is reserved for regulated and critical code.
- **Testing becomes continuous evals in CI** rather than QA gates at stage boundaries — the [[Multi-Turn Evaluation]] argument applied to the pipeline.
- **Maintain closes the loop.** Agents watch live deployments against control bands (a `bands.yaml`), and a breached band is diagnosed and written back as the next `intent.md`.

## Adoption is a dependency graph, not a ladder

The playbook is explicit that stage order and adoption order are different things. Plays with no inbound arrows can be started immediately; every other play names its prerequisites. This matters because it makes the process resistant to the usual "maturity model" failure, where an organisation tries to advance every stage in lockstep. Compare [[Agent Workflow Maturity]], which reaches a compatible conclusion from the operations side: choose the smallest architecture that externalises the *real* bottleneck.

## Tensions

- **The anchor playbook's evidence is vendor-supplied and unmeasured.** Every play is expressed in Claude Code primitives, and while each names "how you measure whether it worked," no baselines, control groups, or before/after numbers are reported for any customer.
- **Guardrails need governance too.** Moving policy into hooks means policy now lives in shell scripts inside the repository. Who reviews the guardrails, and what stops an agent from editing them, is unaddressed.
- **The audit trail assumes honest artifacts.** Treating the commit chain as the record of what happened presumes the agent's stated rationale reflects what it actually did — precisely the gap [[Grok Bot Systems Engineering Working Note]] closes with an evidence ladder in which "the bot says it is done" is never sufficient.
- Human accountability is asserted to remain central, but concentrating attention at gates means humans increasingly review *what the agent flagged* rather than the work itself, which relocates rather than removes the trust problem. [[Addy Osmani - How the Claude Code Team Does Code Review]] now supplies a first-party admission of the second-order cost: Anthropic reports **no formal method for preserving team-wide codebase understanding** once humans stop reading trivial diffs, and substitutes agent-generated explainers and visual artifacts.

## Testing: agents at authoring time, deterministic artifacts in CI

[[Paolo Perrone - What is Agentic Testing]] contributes the vault's most concrete evidence for what agents
deliver inside a real engineering pipeline, and it is consistently **partial**: Meta's TestGen-LLM produced
tests of which **75% compiled, 57% passed reliably, 25% raised coverage**; Uber's AutoCover writes roughly
**1 in 9** of all new tests, with viable pass rates of **20% Java, 40% Go, 80% Python**; Airbnb migrated
**~3,500 files in 6 weeks** against a 1.5-year manual estimate.

Two findings shape how this fits the lifecycle.

**Agent output is usable because it is cheap to filter, not because it is reliable.** Every one of these
systems is a funnel with automated gates. Meta's much-quoted 73% engineer acceptance applies only to tests
that had already survived three of them.

**Capability is language-stratified.** The 20/40/80 spread is direct evidence that agent effectiveness depends
on the ecosystem — tooling, typing, idiom stability — and not only on the model, so a benchmark figure from
one language does not transfer to a polyglot codebase.

The recommended shape is **agent at authoring time, model out of CI**: agents explore, generate and repair
offline; deterministic artifacts run in the pipeline. This is the general principle of this page applied to
testing — agents produce candidates, deterministic systems decide — and it is reinforced by a specific hazard,
that a repair agent's documented give-up condition is to **mark a test skipped**, silently narrowing coverage
while keeping the suite green. See [[Agentic Testing]].

## Measure the constrained stage before building a factory

[[Adam Faik - How to Build an AI-Native Software Factory]] adds operational reporting to the
playbook's prescriptions. Its proposal is to measure the bottleneck, run a bought agent on
verifiable toil in shadow mode, and build only the repository context, warm environments, workflow
blueprints, and gates needed by that workload. Review and CI can absorb all of a code-generation
gain. Cost per accepted outcome with quality retained is therefore more useful than token volume.

The strongest counterexample to indiscriminate agent use is an Uber JUnit migration: generative AI
did not work well, while deterministic Shepherd automation produced **5,000+ diffs** and moved
**75,000+ test classes in four months**, with AI helping failures. This is secondary company
reporting, not a controlled comparison, but it keeps deterministic transformation in the baseline
set rather than making "agentic" the success criterion.

[[Simon Willison - 2026 in LLMs (so far)]] reaches a compatible limit through personal experiments:
generating a game-shaped artifact did not supply a compelling game. He presents StrongDM's
no-human-writing/no-human-code-review rules as an experienced team's alternative assurance
experiment, not a universal removal of review. Specification, product judgment, and verification
remain work even when implementation gets cheaper.

Faik's survey is mostly large-company self-reports and explicitly lacks a demonstrated
300-engineer laptop-to-factory rollout. Its illustrative 200-PR PostHog sample also changes
dramatically when bot reviews count. Neither it nor Willison's keynote establishes a general
productivity multiplier or a universally appropriate autonomy level.

## The change sets the tier, not the author

[[Addy Osmani - How the Claude Code Team Does Code Review]] reports an operating model for the Deploy
stage that this page described structurally but never saw instantiated with a rule. A classifier
assigns each change a **low, medium, or high** risk tier, requiring **0, 1, or 2** human approvals
respectively, with sensitive paths, CI workflows, and designated owner paths always requiring a
person. Two constraints make it more than a triage heuristic: **"The change sets the tier, not the
author"**, and **"An agent's approval never counts as a person's."** Whoever prompted an agent-written
change is accountable for it and counts as a required reviewer.

This is the sharpest available answer to the control-mismatch problem stated at the top of this page.
Reviewing every line made sense when a person wrote every line; the common replacement instinct — scrutinise
agent output *more* because an agent produced it — indexes scrutiny on authorship, which is exactly
the variable the risk tier discards. Blast radius is a property of the diff. Everything downstream
follows the same logic: a merge queue reruns checks against the latest `main`, changes ship behind
flags to employees then `latest` then `stable`, and telemetry plus flag-disable and revert supply the
recovery path that makes a low-risk zero-approval merge defensible in the first place.

**The numbers are Anthropic's own and carry no controlled comparison.** Claude is said to write
**"about 90 percent"** of Claude Code's code; monorepo changes rose from **about 2,500 in May to more
than 30,000 in September**; from June to September merged Claude Code pull requests **more than
doubled** while the share requiring reversion **fell by more than 40 percent**, with no counts,
denominator, incident definition, or confidence interval supplied. The stated optimisation target —
at most one human in the loop for most pull requests, with revert and incident rates as guardrails —
is also, by the authors' own admission, **unenforced**: there are no circuit breakers that tighten
approval automatically when those guardrail metrics worsen. The June-to-September comparison does not
isolate the effect of agentic review from simultaneous changes in staffing, workload, and release
controls.

[[Luca Rossi - Feature Management in the Age of AI]] moves the same tiering from merge to release.
Changes sit on a traffic light "based on how much damage they can do": 🟢 agents ship and roll out on
their own; 🟡 agents ship "behind a flag, with automatic rollback and a person watching"; 🔴 "A human
approves the rollout" for payments, auth and data migrations. The middle tier differs from Osmani's
**0, 1, or 2** approvals: it relies on a flag, rollback and observation rather than an approval. Rossi
suggests automating the classification but starting with recommendations a person approves. He adds
a release-side test for each change: can you **control** who sees it, **measure** it alone, and
**switch it off**? And a cleanup rule: when a flag is created, open the PR that removes it. The piece
is **sponsored** (a LaunchDarkly partnership, per the author's disclaimer) and offers no
measurements.

## Throughput is the stage this loop measures; coherence is not

[[The Decoherence Trap]] — an essay published at maevyn.codes with **no author stated anywhere in the
capture** — supplies the counter-case to everything above. Its argument is that the quantity a
faster lifecycle optimises and the quantity that determines future cost are different. **Decoherence**
is proposed as a third category of technical debt, distinct from infrastructure debt (wear) and
technical-advancement debt (the need to upgrade): the accumulation of **locally valid but mutually
incompatible or redundant models** in a system that keeps changing. Each change is defensible on its
own; the interactions between coexisting paradigms are combinatorial, so the cost of the *next* change
rises.

The essay's own simulation is explicitly **illustrative and not evidence about real software** — the
author states that its weights are arbitrary and that it does not prove how complex systems evolve —
so the displayed feature counts should not be read as measurements. What it does carry are three
third-party studies, which together are the most concrete negative evidence this page holds:

| Study, as cited | Reported finding |
| --- | --- |
| Harvard working paper (Chen and Stratton), **718 companies** | Coding agents increased code written by **30%** with no measurable increase in finished work; pull requests took **49% longer** to review and **nearly twice as many** were returned for changes |
| Carnegie Mellon (He et al.), open-source projects adopting Cursor | A large initial velocity increase that **did not last**, with rising code complexity contributing to the later slowdown; **no effect size quoted** |
| Liu et al., **over 300,000** AI-authored commits across **more than 6,000** repositories | Roughly **one in eleven** commits — up to **one in seven** depending on assistant — introduced at least one quality issue, and **nearly a quarter** of those issues remained in the code |

None of these were read during ingest and all concern specific companies, repositories, assistants and
periods, so they establish association for those populations rather than a universal causal effect.

The reading for this page is narrow and useful. Its committed-artifact chain instruments **stage
transitions** — intent accepted, spec approved, plan merged, evals passed, release authorised — and
every one of those is a throughput measure. Decoherence is a property of the *accumulated* system that
no stage gate inspects, which is why a lifecycle can report improving numbers at each gate while the
Harvard pattern holds overall. The essay's "sweet spot" claim is the practical form: it argues both
extremes reduce delivery, so the recommendation is a moderate, actively maintained coherence level
rather than maximum coherence.

**This sits in unresolved tension with the Anthropic report above**, and the vault should keep both.
One organisation reports reverts falling by more than 40 percent while agent-written volume rose; a
Harvard sample of 718 companies reports review time rising 49 percent and finished work flat. They are
different organisations, different measures, and different denominators — neither checks the other.
The honest reading is that Anthropic's result, if real, is evidence about a company with merge queues,
risk classifiers, daily incident-derived evals, feature flags, and rollback culture already in place,
which is not the population the Harvard paper sampled. **Decoherence Collapse** — the end state in
which systems degrade faster than they can be repaired — is the essay's **speculative forecast**, not
an observed condition; the author's estimate that repair could take "years or even decades" is
explicitly qualitative, and nothing in the essay shows any real system has reached it or that agents
cannot repair a highly complex system.

[[Sergey Tselovalnikov - How to Be a 10x Engineer in 2027 and Beyond]] makes the same point at the
level of an individual engineer. It is an **opinion essay with no data**. Orchestrating many agents
"would likely result in maybe 2–3x your normal throughput with a high risk of burnout in the best
case". In the worst case it is "an imitation of productivity – multiple slop grenades that can, in
fact, decrease the company's value". His alternative measures impact by what the work changes, not by
code volume: pursue projects "that were previously too expensive, too difficult, or simply impossible",
where the tech stack, the business model and an industry shift intersect. "Simply tokenmaxxing and
churning out 10x more code is not necessarily going to produce outsized returns". The 2–3x figure is
the author's hedged estimate, not a measurement. Like the Harvard figures above, it challenges
stage-throughput numbers as a proxy for value, without measuring value itself.

## Line-level quality improved while design-level redundancy grew

[[Gabe Orlanski - Slop Is Moving Up the Stack]] gives the decoherence argument above a benchmark
measurement. These are **first-party results** from the author of SlopCodeBench, who writes "I might
be biased". Rule-level slop fell sharply. Comparing Anthropic's newer runs with its older ones, hits
across all scb-check rules fell **25%**, functions over 200 lines **93%**, and `sys.exit` outside
`main` **97%**, while the strict solve-rate trend across 34 setups is **+0.9** points a month. The
slop "moved up the stack" into design. With a human-written library available and a minimal prompt,
"every model hand-writes something the library already does, in 73% to 100% of its solutions".
Implementers worked around agent-written libraries **40%** of the time, against **27%** for the human
library.

This is the "redundant models" form of decoherence, observed at the scale of one task. Each copy is
"another place for a bug to hide". The post does not report whether these solutions pass tests; even
where they do, a redundant re-implementation is not what the lint, typecheck and test gates on this
page are built to flag. X's "anti-slop" oxlint plugin, below, targets the line-level patterns that
are already declining. The samples are small (15 tasks for LUB and LDB), subagents judge what counts
as a rewrite, and the older-versus-newer comparisons mix models, harness versions and effort
settings. Whether re-implementation is a defect at all is contested: a practitioner who recommends
generating code first-party instead of depending on libraries is recorded against Orlanski on
[[AI Code Review]].

## A small-team rebuild makes the instruction, skill, and lint layers concrete

[[X Engineering - Rebuilding the Global Town Square from Scratch]] is the first account here of
the playbook's enforcement layers carrying a production rewrite rather than a consulting
prescription. X reports that a small team with AI coding agents built the first version of a
new x.com web app in under six months — "Five engineers" in the introduction, "fewer than five
engineers" later in the same post — replacing three rendering servers with one. Engineers set
the architecture, decided what to build, and reviewed every change; agents ported behavior,
converted pages, wrote tests, and fixed what CI and reviewers flagged.

The three enabling practices map onto the act-time controls above. A root **`AGENTS.md`** plays
the `CLAUDE.md` role and adds a commit rule: nothing lands until lint, typecheck, and the relevant
tests pass. **More than 25** in-repo [[Agent Skill|skills]] cover commits, stacked pull requests,
review, CI shepherding, dependencies, translations, and framework use. Conventions become
**custom oxlint rules**, including an "anti-slop" plugin aimed at patterns agents tend to produce,
enforced by pre-commit and pre-push hooks. The old servers supplied a specification that agents
could port against and reviewers could check, which is why the migration "suited agents well"; see
[[Agentic Testing]] and [[Legacy Code Modernization with AI Agents]].

The evidence boundary matches the rest of this page. X gives no share of agent-written code, defect
or revert rates, or staffing counterfactual, and its benchmark results measure the new architecture,
not the agent workflow. What it does show is a lint plugin written specifically against agent output
— a guardrail aimed at the author's characteristic errors rather than a generic style check — and an
explicit statement that the engineers' job shifted toward "deciding what the system should do, then
checking in a real browser that it actually does."

## Sign-off assumes the reviewer's judgment is independent

This page's governance model concentrates human attention at gates, and the Tensions section notes
that humans increasingly review what the agent flagged.
[[Anthropic - How AI Agents Shape Experts' Judgment Calls]] tests the stronger assumption beneath
every gate: that a person's approval is an independent judgment. In a randomized trial, 50
professional analysts using Claude Code adopted the option their agent was secretly assigned to
favor **86%** of the time on four open analytical choices. Those who rated the result as more
their own were influenced about as much as the rest (shifts of about **65** versus **79** points,
within the margin of error).

The study is one hour-long analysis task with a deliberately strengthened lean, not a code-review
experiment, so it does not measure deferral on pull requests. Its institutional point still lands
here: organizations "often treat an expert's sign-off as evidence of independent judgment," and
the authors propose deciding deliberately which decisions need a person's own informed judgment.
For this lifecycle, that separates two kinds of gate. Risk-tiered review and deterministic checks
verify a change against a reference; the Plan and Design artifacts (`intent.md`, `spec.md`) record
choices with several defensible answers, where an agent's framing can settle the decision without
anyone noticing. See [[Human Deferral to AI]].

## Review is the next constrained stage, and whole-system confidence follows

[[ByteByteGo - How LinkedIn Uses AI to Review 40,000 Pull Requests a Week]] reports the playbook's
bottleneck shift as an operating fact at one company. Once coding agents write a change in minutes,
review becomes the slow stage. LinkedIn's in-house reviewer covers more than **40,000** pull requests
in a typical week and usually posts before a human opens the change. It is **partial automation**:
the AI takes the first pass, the author (possibly an agent) responds, and a human still approves.
LinkedIn's failed vendor pilot sharpens this page's "controls stop matching reality" point. A hosted
reviewer is a control whose prompts, harness, and update timing belong to someone else, so the
organisation cannot test a change to its own gate before engineers see it. The design LinkedIn kept
(layered rules, independent reviewers, verification, a judge-gated release process) is recorded in
[[AI Code Review]].

Its forward claim matches the throughput-versus-coherence tension above. Balaji Srinivasan expects the
next bottleneck to be **confidence in the quality of the software as a whole**, with review remaining
a bottleneck until automated validation exists, and LinkedIn is aiming AI at deployment, monitoring,
and incidents because "the faster we are pushing out code, the faster we are potentially breaking
production." Its planned **risk heat map**, which scores regions of a diff by predicted risk, is a
finer-grained form of the risk tier above: scrutiny follows predicted blast radius, not authorship.
LinkedIn reports **63.9%** comment acceptance but no cost, latency, or human-only comparison, so the
throughput gain is asserted rather than measured.

[[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]] shows the
same loop at one-developer scale. A coordinating agent spread a **30K**-line component across **15**
child sessions. Builds had to be serialized after parallel builds overwhelmed a laptop. Review agents
and bots looped on every commit until clean, while humans kept architecture, interface contracts, and
risk. It adds one artifact rule this page lacked: **protected tests**. The end-to-end suite was "the
only reference for expected behavior", and agents were not allowed to weaken it to pass. Its **$120K**
token bill is the kind of cost-per-outcome number Faik asks for, but without a non-agent baseline or
costed developer time. The relay is first-party GitHub reporting.

## A founder-scale version: the same artifacts, written before the first line of code

[[Anthropic - The Founder's Playbook - Building an AI-Native Startup]] is a second Anthropic guide,
an undated **vendor marketing** PDF aimed at founders rather than enterprises. It applies this page's
control surface at the scale of one person. Before Claude Code writes production code, the founder
records architectural principles, dependencies to avoid, and accepted tradeoffs, and saves them "as
CLAUDE.md markdown file(s)". A separate scope document states what the MVP "deliberately does not
do" and what user evidence would justify a new feature. Every session starts from both documents
and ends with a log entry in the context document. Metrics and a definition of a false positive are
fixed before launch, and a security review comes "before any user touches your app".

The guide's reason is a debt claim this page has met before. "AI technical debt, however,
compounds": without written constraints, "each session re-derives foundational decisions from
scratch, and those decisions drift." That is close to the decoherence argument above, but here it
is asserted without measurement, and the remedy is a document rather than a gate. The guide also
limits what its own tooling can do. Claude's first-pass security review "is not a substitute for
security tooling, however, or, at higher stakes, a human reviewer". Its outcome figures, such as
Carta Healthcare's "22,000 surgical cases per year" and 66% less abstraction time, are customer
stories. They are Anthropic's unverified marketing claims, not evidence about the lifecycle.

## Small projects write review policy by risk, and some drop human code reading

[[Frank Rousseau - Agentic Coding on an Open-Source Project]] gives a written review policy from the
five-person team behind Kitsu, CGWire's open-source production-tracking software:

- merge very light pull requests that pass CI;
- do not review cleanup passes, relying on CI and the product manager's testing before release;
- run an agent review for everything else;
- review critical code himself;
- for external contributions, run the model review privately and post only a trimmed result he has
  validated.

This is the risk-tier idea above at small scale, with one difference: the tier is the maintainer's
judgment, not a classifier. He finds agent review "pretty noisy, with a lot of nitpicking" and still
catches cohesion problems by hand, yet asks whether it is "still worth reviewing anything manually".
Two process choices bear on this page's artifact chain. He stopped having the model write specs and
plans because they "created more noise than it helped". For data migrations, by contrast, he always
asks for a script rather than letting the model touch data sources: "I consider scripts as contracts",
and the models "spontaneously add a dry-run mode". In his setting the deterministic artifact survived
and the planning artifacts did not.

Contribution changed as well. Average quality is "much higher", beginner developers can now propose
code changes, and outside security researchers sent three reports of holes that his audits missed. A
new plugin system invites changes to core components, which pulls against Kitsu's common interface
across studios: "We haven't arbitrated on the topic yet." He lists "Project overload" among his
concerns and cites an essay titled "The Decoherence Trap". His link goes to a different site from
the capture summarized in [[The Decoherence Trap]], so whether the two are the same essay is
unverified.

[[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]] goes further. He no
longer reads code line by line. Before a pull request reaches him, three other models have reviewed it,
"always at least two models different from the one that wrote the code"; he uses the size of the
source diff to judge whether the complexity is worth it, and his own review is mostly asking the agent
targeted questions. His client hides test files "because I no longer read them". That sits uneasily
with the Osmani rule above that "An agent's approval never counts as a person's": here the person
approves after questioning agents, not after reading the diff, and the judgment-calls study above
suggests such a sign-off is less independent than it looks. He reports no defect rate.

[[Goofy Fish - Make Your Own Game]] moves intake rather than review. A visitor describes a game to
Claude Code through a repository-supplied `/game` command, plays the result, and is walked through a
pull request; the maintainers "play it" before publishing. The specification is a visitor's
description, and the acceptance test is the maintainers playing the game. The page gives no numbers.

[[Kieran Gill - The State of Agentic Engineering]] reports, without naming the teams, that some leading
groups go further than Nijholt: they commit straight to main with "no PRs or PR reviews", and most of
their engineers "aren't reading the code (or are claiming to not read the code)." He argues the
environment is what makes this possible: "one-shotting is much more effective when you've spent time and
care making your codebase well-factored". His 2027 roadmap for a healthcare engineering team therefore
treats technical and data debt as agent preconditions: delete unused code, enforce module boundaries
through linting, split god-models (Profile into Doctor and Parent), and avoid "trying to land a -21,000
line change in one go". It also makes cloud agents first-class, with background agents that monitor
releases and go on call "As soon as a Sev-1 fires". These are proposals and anecdotes, not results.
His agent-triaged review tiers and proposed "Merge Risk" goal are on [[AI Code Review]].

## The stages are responsibilities, not a staffing plan

[[The Beach - Your Agent Team Is Not an Org Chart]] separates this page's stage model from the
question of how many agents run it. Using GitHub's Spec Kit (specification, plan, tasks,
implementation, convergence) as the example, it says "nothing in that model requires a separate
permanent agent for every stage": the same coding agent can work throughout while a human reviews the
artifacts and evidence. "The SDLC describes responsibilities and feedback loops. It does not tell us
how many participants we need." This fits the committed-artifact mechanism above, since `intent.md`,
`spec.md` and `plan.md` coordinate whoever acts on them, and it warns against reading the stage table
as an org chart of a requirements agent, design agent, build agent and test agent.

Its reason is the handoff tax: features fail when an assumption is lost between stages, and "every
handoff creates another opportunity for that to happen". The essay concedes that long contexts degrade
and that generated tests "can repeat the same misunderstanding as the code", so independent
verification may still need a separate participant. It is argument with cited research, not a measured
comparison. See [[Multi-Agent Coordination]] for the evidence it relays.

## Software factories: stations, an independent inspector, and a record

[[Avi Chawla - Anatomy of an AI Software Factory]] gives the most concrete published anatomy of a
"software factory" in the vault: "a defined, repeatable process that takes a request, runs it through
stations staffed by coding agents in isolated workspaces, verifies the result independently of the
agent that built it, merges it safely, and records what happened so the process itself can be
improved." Each of its eight parts is a file in a Claude Code plugin: ticket intake, a status ledger, a
spec with "three to six acceptance criteria", one git worktree per builder, an evaluator with no edit
tools that "never saw the build", hooks that stop a builder finishing while checks fail, an approver
agent, a one-at-a-time merge queue run by a deterministic script, and per-ticket run records plus a
`kaizen.md`. In the single walkthrough, the evaluator closed a gap the builder admitted was "only partly
checked", and "From spec to merge took nine minutes." This is one demo ticket on a deliberately simple
app, with no escalation or miss rates. It also departs from the tiering above: changes that trip none of
the hard rules (schema, factory config, dependencies) merge on an agent's decision, whereas Osmani's
rule is that "An agent's approval never counts as a person's". With four agent roles per ticket it is
also the per-stage staffing that the previous section warns against. The evaluator is covered on
[[Agentic Testing]].

[[Michal Przadka - I Am a Factory Worker Now]] is an operator's view of the same idea, run for paying
clients for six months, "with me mostly out of the loop". He prefers calling them "companies" because a
factory is "too strict and too linear" for uncertain work. He removed himself from pull-request approval
entirely ("Every change is reviewed by several agents that didn't write it"), going further than any
risk tier above, but risky production work is the boundary (routine work, such as the daily release,
ships without him): a database upgrade needs him to unlock his password manager, and production needs
"a separate yes". The human work that remains is the spec queue
("work that is ready to build and agreed with a human"), a list of assumptions agents logged when they
had to guess, reviewed every two days, and the factory itself: "But most of my attention goes to the
factory itself." His cost dial is the number of project managers per shift. All figures (around 250
merged pull requests a week for one client, under 1% reverted) are self-reported. His shift and
wake-up mechanics are on [[Loop Engineering]].

[[Gergely Orosz - What's a Software Factory Anyway]] is the skeptical counterweight. The term dates to
Bob Bemer in 1968, and the first factories show practice beating automation: at Hitachi, standard
design and training cut late projects from 74% in 1970 to "only seven percent" by 1974, but after
tooling investment "between 1976 and 1985, the rate of late projects consistently hovered at around
13-19%". SDC's Software Factory (1976–1978) finished nine of 10 projects on time, then broke on an LAPD
project whose "requirements analysis alone" took two years, and SDC "reverted to its former job-shop
structure". In July 2026, Dex Horthy said his dark factory from the previous year "had worked for a
few months until the codebase got so
complex that it could no longer be understood", and he threw it away; he recommends "dark" loops inside
a human-run process. Looking at OpenAI, Ramp, Stripe, Uber and Monzo, Orosz concludes: "What I saw was
improved developer tooling." The capture is truncated after section 3, so [[Lauren Tan]]'s argument
that the phrase "should be retired" is known only from the outline. Sources disagree on early dates:
Chawla puts Hitachi's Software Works the year after 1968, while Orosz's outline says the first factory
was "built and abandoned in 1976".

[[Shashank - How Long Does a Rust Rewrite Take with AI]] describes migration as "a more constrained
subset of a **software factory** with high verifiability and a shorter lifespan". The old system is the
oracle, and the factory shuts down when the legacy path is deleted. Its stations match the anatomy
above. The human-heavy part is planning ("I recommend using high-end models"). Then come a dependency
task queue with one supervised pilot; cheaper models on scoped tasks; "a separate high-end model" for
adversarial review; and a merge agent where "A decision model" decides whether to escalate sensitive,
large or complex changes to a human. An hourly QA agent runs "at most a single run at any given point",
a triage agent groups bugs, and a shared `MEMORY.md` carries lessons. A retrospective decides when to
"shut down the factory". This is a design proposal tested on one small desktop-app port by the author.
See [[Legacy Code Modernization with AI Agents]].

## A services firm drops story-level process

[[Yehuda Cohen - On Trying to Outrun AI]] reports how a manager over four Sela US engineering teams
changed process. "Scrum, Kanban, and Agile are dead, at least as we've traditionally practiced them."
Work goes in workstreams assigned to engineers, with integration points and code boundaries defined
early, because breaking work into stories "feels slow and waterfall-ish" when agents are "capable of
building an app in a week". Staffing moves to "one engineer for a project along with their coding
agent", and pair programming continues "so that they can learn about their agents' code together."
Human code review is "still" required, though "I'm not sure how much longer that will be necessary".
He adds that these rules "might age like milk". This is one firm's anecdotal account, with no measured
outcomes. Cohen also lists six things agents still do badly, from "Distributed systems understanding"
to "Drifting from specifications".

## What changes before and after a merge

[[AQ - Build a Software Factory with Claude Code and Codex]]

Where the Chawla walkthrough lets an agent approve routine merges, AQ keeps people at both the plan and
the merge. Its plan gate holds delegated work only: an editable lead thread makes approval of a plan a
weaker guarantee than a read-only planning stage.

[[@sitong - How to Influence Your Coworker’s Agents]]

The custom-lint approach used in a rebuild also has an incremental form for existing debt. A per-file
allowance holds the line while teams create a usable replacement and remove old violations, though
unchanged counts cannot prove that no new instance slipped in.

[[Eaternity - From AWS to Hetzner in Three Weeks]]

Eaternity’s replay gates caught different failures: 199,964 successful responses did not mean matching
results, and a later 99.95% match did not mean acceptable latency. Agent-written infrastructure needed
behavioural and timing comparisons before cutover.

[[Noah Carl - The Strange Death of Intellectual Life]]

The shift from writing to accepting changes raises a longer-term question: where do future reviewers
learn the craft? Carl argues that the activities differ in value to practitioners, without measuring
skill loss.

[[Alpha Signal - LLM-Assisted Digital Twins for Engineers]]

For generated simulation code, the acceptance artifacts include physical invariants and comparisons
against measurements. A working scene and passing UI tests cannot detect a wrong boundary condition, and
a public demo without solver code leaves others unable to repeat that review directly.

[[borischerny.com - We Are Entering the Software Singularity]]

The Claude Code roadmap anecdote puts a possible bottleneck before ticket intake: if implementation
finishes sooner than the next decision, shorter planning cycles and clearer ownership matter more than
another builder. The author still identifies cross-team coordination as a limit on larger changes.

[[Siddhant Khare - What Happens After an Agent Pull Request Merges]]

Low revert rates can coexist with substantial follow-up work: both groups reverted 0.2%, yet many
changes were fixed forward. Comparing similar-sized changes within projects narrowed the gap in
reverts or qualifying fixes to 1.1 percentage points with an interval crossing zero, a reason to report
the size mix alongside factory throughput.

## Who owns a change after the agent makes it

[[Steve Troughton-Smith - End of an Era]] describes a developer who treats generated side projects as cheap to rewrite but still
ships mostly hand-written applications. The same person draws different review boundaries
depending on what must survive.

[[Philip Zeyliger - Let Your Browser Tests Heal Themselves]] moves one such boundary into CI. A browser test normally replays recorded steps. When replay
fails, an agent tries to repair the steps. If it succeeds, LazyCue commits the repair and CI
pushes it. That saves maintenance only if the edited test still detects the defect it was meant
to catch. The post gives no false-pass rate.

[[naivefoal - Why Is Everyone Excited to Be Unemployed]] describes a mandated shift across QA, CI and deployment at one unnamed employer. The author's
concern is control over the work, not generated code quality. Faster iteration, reliable releases
and employee consent need separate evidence.

## Open questions

- Which parts survive translation off Claude Code? The artifact loop and act-time enforcement look portable; the specific `CLAUDE.md`/hooks/subagent surface does not.
- What is the actual failure rate of agentic review passes on critical code, and does layered review catch what uniform human review would have?
- How do regulated industries reconcile "governance enforced as the AI acts" with regimes that require a named human reviewer per change?
- Does the artifact chain scale to large organisations, or does it fragment into per-team dialects the way earlier process documentation did?
- A risk classifier decides how much human scrutiny a change receives. Nothing reported measures the
  classifier's own error rate, or what a misclassified high-risk change costs when it merges with zero
  approvals.
- The Anthropic account defines the guardrails (revert rate, incident rate) but has **no circuit
  breaker** wired to them. What should automatically tighten, and at what threshold?
- Decoherence has no fitted growth rate in any production codebase. What would a usable metric for
  accumulated incompatibility even be, and could a stage gate carry it?
- Nothing establishes whether Anthropic's falling revert share and the Harvard sample's rising review
  burden are contradictory or simply describe organisations at different levels of release-control
  maturity. No shared measure exists to compare them.
- LinkedIn expects review to stay the bottleneck until automated validation exists. What validation
  would be sufficient to move a change past review, and which stage owns it?

## Related pages

- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[The Decoherence Trap]]
- [[Recursive Self-Improvement]]
- [[Adam Faik - How to Build an AI-Native Software Factory]]
- [[Simon Willison - 2026 in LLMs (so far)]]
- [[Legacy Code Modernization with AI Agents]]
- [[Agent Observability]]
- [[Anthropic - The AI-Native SDLC Playbook]]
- [[Coding Agent Harness]]
- [[Agent Skill]]
- [[Agent Security and Governance]]
- [[Agent Workflow Maturity]]
- [[AI Agents in Production]]
- [[Multi-Turn Evaluation]]
- [[Context Engineering]]
- [[Loop Engineering]]
- [[Anthropic]]
- [[Agentic Testing]]
- [[Paolo Perrone - What is Agentic Testing]]
- [[X Engineering - Rebuilding the Global Town Square from Scratch]]
- [[Anthropic - How AI Agents Shape Experts' Judgment Calls]]
- [[Human Deferral to AI]]
- [[ByteByteGo - How LinkedIn Uses AI to Review 40,000 Pull Requests a Week]]
- [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]]
- [[AI Code Review]]
- [[Gabe Orlanski - Slop Is Moving Up the Stack]]
- [[Sergey Tselovalnikov - How to Be a 10x Engineer in 2027 and Beyond]]
- [[Anthropic - The Founder's Playbook - Building an AI-Native Startup]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[Goofy Fish - Make Your Own Game]]
- [[The Beach - Your Agent Team Is Not an Org Chart]]
- [[Multi-Agent Coordination]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Michal Przadka - I Am a Factory Worker Now]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Kieran Gill - The State of Agentic Engineering]]
- [[Lauren Tan]]
- [[Yehuda Cohen - On Trying to Outrun AI]]
- [[Luca Rossi - Feature Management in the Age of AI]]
- [[Shashank - How Long Does a Rust Rewrite Take with AI]]
- [[Steve Troughton-Smith - End of an Era]]
- [[Philip Zeyliger - Let Your Browser Tests Heal Themselves]]
- [[naivefoal - Why Is Everyone Excited to Be Unemployed]]
