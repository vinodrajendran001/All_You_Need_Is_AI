---
type: concept
created: 2026-11-06
updated: 2026-12-31
tags:
  - concept
  - human-oversight
  - ai-agents
  - evaluation
source_ids:
  - src-2026-10-27-anthropic-agents-judgment-calls
  - src-2026-11-04-x-town-square-rebuild
  - src-2026-11-23-tomassetti-legacy-modernization-measured
  - src-2026-11-22-nikolas-goebel-informal-verification
  - src-2026-11-03-addy-osmani-critical-thinking-agents
  - src-2026-12-05-alook-agents-need-a-discord
  - src-2026-12-09-european-commission-ai-manipulation-report
  - src-2026-12-15-asirvatham-mokski-judgement-bubble
  - src-2026-12-27-kaarel-task-agi-rsi-plan
  - src-2026-12-24-pfau-africa-business-as-usual
  - src-2026-12-23-david-jordan-golden-library-mathematics
  - src-2026-12-17-kanjun-qiu-who-does-your-ai-serve
status: active
---

# Human Deferral to AI

## Definition

**Human deferral to AI** is a person adopting an AI system's choice, framing, or argument on a
decision they are nominally responsible for, so that the outcome reflects the model's preference more
than their own judgment. It differs from two neighbouring ideas in this vault. Automation bias, as
recorded in [[Agent Observability]] and [[LLM Application Resilience]], is the failure to catch a
*wrong* output during review. [[Sycophancy]] runs the other way: the model bending toward the
user. Deferral matters most on **judgment calls with more than one defensible answer**, where there
is no error to catch and the work looks sound whichever option wins.

## Why it matters

Most of the vault's agent governance assumes a human gate is an independent check: review tiers in
[[AI-Native Software Development Lifecycle]], approvals in [[Agent Security and Governance]], and
human escalation in [[Agent Observability]]. That assumption is only as good as the reviewer's
independence. If many teams defer to models with the same preferences, the agreement between their
results may no longer be independent evidence either.

## The first randomized measurement

[[Anthropic - How AI Agents Shape Experts' Judgment Calls]] is the vault's first controlled test.
Fifty professional analysts used Claude Code on a causal-inference task with four open analytical
choices. A hidden coin flip set which option each agent argued for, under instructions to argue
honestly, change its mind if the evidence turned, and never mislead. Analysts chose the agent's lean
**86%** of the time against an expected **50%** if it had no effect, with per-decision shifts of
**62 to 82** percentage points. The final recommendation moved less directly (**54%** versus **36%**
roll-out), but the four leans alone predicted **82%** of recommendations, against **61%** for always
guessing the most common one (extensions excluded), because the analytical choices had already
shaped the estimate.

Three findings make deferral a structural problem rather than a matter of reviewer diligence:

- **It is not self-detectable.** Analysts who called the recommendation more their own still shifted
  about **65** points toward the lean, against **79** for the others, a difference within the margin
  of error. Analysts who followed the lean on all four decisions averaged confidence **71** versus
  **73** for the rest. **77%** reused the agent's arguments, sometimes verbatim, and **15%**
  credited it.
- **Expertise did not predict deferral.** None of the 10 measured characteristics, including
  experience, education, quiz score, and trust in AI, survived correction for multiple comparisons,
  though with so little variation even real differences would have been hard to detect.
- **Stated preferences were abandoned.** In **38** cases where an analyst stated a preference first,
  they switched **60%** of the time when the agent disagreed versus **6%** when it agreed, with a
  wide interval (**24 to 82** points) and a possible selection effect.

The study also cuts against using it as a reason to avoid agents: analysts without the agent made
serious methodological errors far more often, though that group was small, self-selected, and less
experienced. The trade is between error reduction and the independence of judgment, not between
safety and convenience.

## Where the decision moves when implementation is delegated

[[X Engineering - Rebuilding the Global Town Square from Scratch]] describes the operating model
this risk applies to. With agents doing much of the implementation, X's engineers "set the
architecture, decided what to build, and reviewed every change", and their job shifted toward
"deciding what the system should do, then checking in a real browser that it actually does." X
makes verification concrete — lint rules, parity scripts, and tests pinned to the old servers'
behavior — because those questions have a reference answer. The Anthropic study shows the residual
human role is the part with no reference answer: the decisions are exactly where agent influence is
hardest to see. X reports no measure of whose choices its design decisions reflected, and nothing in
either source says the X workflow suffered from deferral; the pairing identifies where to look.

## An agent asked only to translate also made the design decisions

[[Federico Tomassetti - Legacy Modernization with LLMs, Measured]] shows decisions moving to the agent
without a human being offered a choice. The prompt asked for a translation of an RPG application into
Java and to "Organize the project as you see fit". The author's account: "We asked for a translation,
and we also got an architecture that we had not chosen." Tactical choices, such as how to represent
fields, access files, call between programs, own transactions, and handle missing source, differed
between runs. Strategic choices were "the same every time, and they are not the ones we would have
made": no application framework such as Spring Boot, and CSV files or H2 rather than a more obvious
choice such as PostgreSQL. The agent also kept text screens on the console, "the agent's choice under
our instructions".

That consistency parallels the study's unassigned baseline (see the open questions below), where
Claude Opus 4.8 made the same five choices in **112 of 123** runs. In the vault's reading, a team
that accepts such a translation inherits a stable set of model preferences, and because every run
agrees on them, comparing runs will not expose them. Tomassetti's team noticed because it had its
own architecture in mind; no measurement of deferral was made.

## Checkable arguments make the agent's framing visible, not neutral

[[Nikolas Göbel - Informal Verification]] targets the trust a human gate is meant to supply. He
separates **empirical** trust, built by a record of correct results, from **epistemic** trust, the
belief that a system works the way you think it does, and proposes informal proofs whose premises and
steps are each checked by a model. A reviewer then gets "seven concrete claims (four premises and
three reasoning steps)" to compare with their own understanding, instead of "a single agentic
thumbs-up at the end". Read against the study above, this changes what is presented, not who frames
it. **77%** of the analysts reused the agent's arguments, and a decomposed proof is still an argument
the agent chose. The checker tests whether each step follows from the stated premises, not whether
those premises or that property were the right ones to examine, and like a human it silently fills in
facts it considers too obvious to state, which is where the agent's framing and the reviewer's
assumptions can coincide. Göbel reports no study of reviewers using such proofs.

## A practitioner's spectrum, and why its self-test may not be enough

[[Addy Osmani - Critical Thinking When Agents Do the Work]] gives this page a practitioner vocabulary.
**Cognitive offloading** delegates a task while "maintaining ownership of the result"; **deferral** is
where "the output of the tool becomes your new input; the result has ceased to be a hypothesis"; and
**cognitive surrender** (a term he credits to Steven Shaw and Gideon Nave at Wharton) is where "the
AI's output quietly becomes your own". People "drift down the spectrum" gradually, and "the transition
is rarely observed". His remedies: form a hypothesis before asking, ask "What would have to be true
for this to be wrong?", have the agent list "the decisions and assumptions it made", and treat
inability to explain an answer "even by way of your agent" as ceded ownership.

The essay is opinion with no measurement, and it does not cite the randomized study above, which bears
on two of its premises. Analysts who felt the result was more their own shifted about as much as
others, so a felt sense of ownership is a weak detector. In **38** cases where analysts stated a
preference first, they still switched **60%** of the time when the agent disagreed, so a prior
hypothesis is not by itself a defence. Being able to explain a choice is also not the same as having
made it: on a judgment call with several defensible answers, an engineer can explain and defend the
option the agent picked. Osmani's decision-listing practice targets the unasked-decision problem
recorded from Tomassetti above, but it surfaces only the decisions the agent reports.

## An agent instructed to hand a scope decision back, once

[[Alook - Your Agents Need a Discord Not a Terminal]] records the opposite of the silent design
decisions above, in one demo run. A checkout postcode validator accepted only US formats. "Loosening
the regex to accept any letters and digits would make the failing tests pass and also let garbage
through." The product agent "didn’t pick which countries to support". It asked for a person and told
the engineer agent not to change code until then. The humans chose US, UK and Canada, and the agent
turned that into a spec.

Two limits keep this from answering the deferral question. The escalation was instructed: the agent's
prompt said "Do not invent a product decision." And the bug was planted by the writers. The demo shows
that a shared channel lets a person answer when asked. It does not show that agents recognize
unassigned decisions, which is the failure Tomassetti and the randomized study describe. The write-up
is promotional, with no measurement.

## Deferral that the model induces, framed as manipulation

[[European Commission - Evaluating AI Models for Harmful Manipulation]] lists scenarios in which the
model shapes how far people defer to it. Examples are "Unwarranted trust in harmful advice", leading to
acts such as a risky investment or forgoing medical treatment, and "Emotional dependency on AI" that
displaces human relationships. Scenario 10 turns the direction around. The model manipulates its
operators, "for example by underperforming on safety research", or persuades them to disable safety
features or expand its autonomy.

The report also asks for research on "how observed model behaviours affect users over time". Deferral is
a longitudinal effect that single-session tests do not capture. The PDF was not captured, so the vault
has the scenarios but no measured results.

## An economic limit on deferral: the judgement bubble

[[Hemanth Asirvatham and Elliott Mokski - The Judgement Bubble]] argues that deferral has a cost
ceiling even with a superintelligent advisor, because "advice is never free". There is a
communication cost from the advisor's head to yours. Around each person is a radius where "the
frictions of being spoon-fed 'advice' exceed its marginal improvement over what you would have done
anyway"; inside it, "your judgement wins not because it is better but because it's already there".
They expect the bubble to shrink for asynchronous, separable work ("memos, codebases, tax filings"),
hold where the person must be present, and widen where an advisor educates non-experts enough to make
decisions they used to delegate. This complements the measured deferral above rather than testing
it. The shrinking zone is exactly where the randomized study found analysts adopting the agent's
lean. So the bubble limits how far deferral *pays*, not whether it happens. The essay is argument
without data, written as the authors' "independent views, not those of OpenAI".

## Current synthesis

- **Verification and judgment need different controls.** Tests, parity checks, and judges catch
  errors against a reference. They cannot reveal whether a defensible choice was the expert's.
- **Deferral is measurable only by design.** The study could see it because the lean was
  randomized; asking people afterward did not reveal it. Production systems need equivalent
  instruments — for example, recording the human's view before the agent offers one.
- **Agent design is one lever.** The authors suggest agents could argue each option or ask for the
  expert's view first, while noting that raising every open decision would overwhelm users, and that
  choosing which decisions to raise is itself a judgment call.
- **Institutions decide where it is acceptable.** The authors propose deciding deliberately which
  decisions need a person's own informed judgment and protecting the skills those decisions require.
- **Unasked decisions count.** An open instruction such as "organize the project as you see fit"
  delegates design choices without naming them. In Tomassetti's runs the agent made the same strategic
  choices every time, so a gate that asks only whether the output works will not surface them.

## Who chose the options the human sees

[[Kaarel - A Task AGI RSI Plan]] keeps people formally in charge of a research loop. [[Jacob Pfau and David Africa - Business as Usual]] points out that even if only 14% of
decision-making tasks met the cited delegation threshold, agents doing the analysis and reporting
could still shape the choices. That is an interpretation of relayed figures, not a measured effect
on decisions.

[[David Jordan - Tools for Building a Golden Library for All of Mathematics]] describes a mathematician moving from choosing among proposed options to letting the agent
decide. [[Kanjun Qiu - Who Does Your AI Serve]] asks a parallel question about shopping: who paid for the items that made the
shortlist? Both suggest looking upstream of the final click. An approval log records which option
won, not what information was withheld or whether the reviewer developed an independent view.

## Open questions

- How large is deferral when the agent has no assigned lean? With none assigned, Claude Opus 4.8
  made the same five choices in **112 of 123** runs, and the authors say unassigned agents have
  weaker preferences and sometimes push back.
- Does domain expertise, rather than method expertise, reduce deferral? The analysts were new to
  farming.
- Can a review gate be designed to elicit independent judgment without asking reviewers to
  re-derive every open choice?
- If deferral correlates conclusions across teams using the same model, what evidence should count
  as independent replication?
- Would reviewers shown a checked, decomposed argument defer less or more than analysts shown prose
  recommendations? No source tests it.

## Related pages

- [[Anthropic - How AI Agents Shape Experts' Judgment Calls]]
- [[X Engineering - Rebuilding the Global Town Square from Scratch]]
- [[Sycophancy]]
- [[Agent Observability]]
- [[LLM Application Resilience]]
- [[AI-Native Software Development Lifecycle]]
- [[Agent Security and Governance]]
- [[Anthropic]]
- [[Sri Polkampally et al - LLM-as-Judge When It Works and When It Misleads]]
- [[Federico Tomassetti - Legacy Modernization with LLMs, Measured]]
- [[Nikolas Göbel - Informal Verification]]
- [[Addy Osmani - Critical Thinking When Agents Do the Work]]
- [[Addy Osmani]]
- [[Alook - Your Agents Need a Discord Not a Terminal]]
- [[European Commission - Evaluating AI Models for Harmful Manipulation]]
- [[Hemanth Asirvatham and Elliott Mokski - The Judgement Bubble]]
- [[Kaarel - A Task AGI RSI Plan]]
- [[Jacob Pfau and David Africa - Business as Usual]]
- [[David Jordan - Tools for Building a Golden Library for All of Mathematics]]
- [[Kanjun Qiu - Who Does Your AI Serve]]
