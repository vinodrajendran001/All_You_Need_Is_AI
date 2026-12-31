---
type: concept
created: 2026-11-13
updated: 2026-12-31
tags:
  - concept
  - code-review
  - coding-agents
  - evaluation
source_ids:
  - src-2026-11-10-bytebytego-linkedin-ai-code-review
  - src-2026-11-11-bytebytego-github-copilot-rust-port
  - src-2026-10-15-osmani-claude-code-review
  - src-2026-10-20-cloudflare-inference-bill
  - src-2026-08-05-aibuilderclub-reviewing-ai-generated-pull-requests
  - src-2026-11-13-orlanski-slop-moves-up
  - src-2026-11-12-huntley-answer-is-engineering
  - src-2026-11-22-nikolas-goebel-informal-verification
  - src-2026-11-23-tomassetti-legacy-modernization-measured
  - src-2026-11-23-bas-nijholt-orchestrating-orchestrators
  - src-2026-11-25-frank-rousseau-agentic-coding-open-source
  - src-2026-11-03-addy-osmani-critical-thinking-agents
  - src-2026-12-09-kieran-gill-state-of-agentic-engineering
  - src-2026-12-08-ryan-mccue-tokens-verification
  - src-2026-10-18-birep-llm-ui-smells
  - src-2026-12-07-swyx-ai-systems-engineering
  - src-2026-12-10-cloudflare-security-audit-skill
  - src-2026-12-16-lydia-hallie-claude-code-best-practices
  - src-2026-12-14-jon-williams-loop-engineering-principles
  - src-2026-12-14-meta-ai-research-code-proof
  - src-2026-11-13-aq-software-factory-claude-code-codex
  - src-2026-12-12-shirey-et-al-multi-agent-coding-guardrails
  - src-2026-12-17-siddhant-khare-agent-pr-rework
  - src-2026-12-24-matsakis-rust-runtime-safety
status: active
---

# AI Code Review

## Definition

AI code review uses language-model reviewers to read a pull request before, or alongside, human
reviewers and post line-level findings. It is usually several agents coordinated by a harness, not
one model. In the vault's sources the AI takes the first pass and a human, or a human-owned policy,
decides what merges. They differ on how much authority the machine gets, how reviewers are made
independent, and how reviewer quality is measured.

## Why it matters

Once coding agents write a change in minutes, fixed human review hours become the constraint.
[[ByteByteGo - How LinkedIn Uses AI to Review 40,000 Pull Requests a Week]] makes that argument
directly, and [[Addy Osmani - How the Claude Code Team Does Code Review]] frames Anthropic's answer as
"we did move most of the reading to machines". The reviewer is then an AI system with its own failure
modes. A noisy reviewer loses trust: LinkedIn's engineers opted out of a vendor reviewer. A reviewer
that keeps re-flagging code loops: one Claude Code change went through more than fifty review rounds.
And reviewers cost money: [[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization|Cloudflare's]]
average review rose to about $2.46 before optimization. Building a reviewer is therefore an
evaluation and governance problem as much as a prompting one.

## Current synthesis

### Authority: the AI reads first, and approval is a policy decision

- LinkedIn uses **partial automation**: the AI comments first, the author (possibly a coding agent)
  responds, and a human approves. It says full automation is where "most labs are not there yet".
- Anthropic's Claude Code team lets a classifier set the risk tier, which requires **0, 1, or 2**
  human approvals; "The change sets the tier, not the author", and "An agent's approval never counts
  as a person's." The zero-approval tier lets low-risk changes from trusted authors merge once
  automated review and security checks pass, unless a second classifier calls for a person. That
  goes further than LinkedIn.
- [[AI Builder Club - How to Review AI-Generated Pull Requests (2026)]] is stricter: a second model
  produces a worklist and never approves, and the submitter must be able to explain and own every line.
- In [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time|GitHub's Copilot runtime port]],
  Copilot Code Review and other bots checked every commit, and human reviewers concentrated on
  architecture, interface contracts, and flagged risks.

These are not contradictory designs so much as different settings of one variable. The open question
is which evidence justifies the zero-human tier, since none of the sources publishes the miss rate of
automated clearance.

### Architecture: independent reviewers, then merge and verify

- LinkedIn's orchestrator sends the same diff to subagents that **never see each other's findings**,
  merges duplicates with a deterministic line-range pass followed by an LLM same-problem check, and
  sends findings raised by only one subagent to another model to verify against the code. Cosmetic
  findings, issues fixed in a later commit, and findings against established repository patterns are
  suppressed.
- Anthropic runs parallel bug hunters and **verifier votes**; findings survive only with enough
  agreement. Cloudflare's coordinator hands each merge request to **specialist reviewers**, with risk
  tiers setting intensity.
- GitHub's port review is a different task: agents on different models compared new Rust against the
  old TypeScript line by line. A reference implementation turns review into a parity check, which
  is easier to ground than judging a novel change.

Independence carries the weight in these designs. LinkedIn argues that agreement between isolated
reviewers "counts as evidence", yet [[Multi-Agent Coordination]] records that quorum is not proof
when agents share models, prompts, and evidence. LinkedIn's own history points the same way: using a
**different model for review than for writing did not fix hallucination**. What helped was a
verification step that checks a finding against the code. No source reports how correlated its
reviewers' errors are.

### Context: rules come in layers

LinkedIn splits review rules into company-wide, repository, and pull-request layers, each with an
owner and a dedicated subagent, and argues that a single injected rules file cannot combine them.
Anthropic's split is between `CLAUDE.md` for project context and `REVIEW.md` for repository-specific
failure modes, evidence requirements, skip paths, and limits on stylistic findings. Both treat
reviewer context as owned configuration. LinkedIn's vendor experience shows the opposite case: a
hosted reviewer meets the codebase only through a rules file while the vendor controls the prompts,
the harness, and update timing.

### Measurement: did the code change, against what baseline, and was it right

- **Production proxy.** LinkedIn counts a comment as accepted when "the code actually changed" and
  reports **63.9%**. Cloudflare uses the same proxy with a **coincidence baseline**: lines 30 to 40
  away changed about **15%** of the time. Against that, authors acted on **59%** of serious
  code-quality findings, up from **34%**. LinkedIn reports no baseline, so the two rates are not
  comparable. Cloudflare's caveat applies to both: a changed line "shows they did something, not that
  the finding was right."
- **Judges for comparisons.** LinkedIn gates every prompt, model, and harness change with an LLM judge
  scoring production against candidate on **six weighted yes-or-no criteria**. Cloudflare had two
  models from different providers judge a blinded sample of **657** findings. See [[LLM-as-a-Judge]].
- **Ground truth.** LinkedIn's golden dataset of real pull requests captured when a bug was found is
  built, with the eval still in progress. Anthropic turns incidents and reverts into daily evaluation
  cases and runs the reviewer on **known-clean** pull requests as a negative control. Only a labelled
  set yields recall, and no source yet reports one.

### Noise and convergence are explicit controls

Anthropic caps review at three rounds, narrows later passes to the diff, and suppresses repeated
findings. It found about **59%** of repeatedly flagged code predated the reviewer's first pass, and
its one-round pass rate rose from **65%** to **78%**. LinkedIn suppresses at posting time and runs a
daily acceptance trend report that decides which rules to disable. Both trade some recall for trust.
LinkedIn's "against established patterns" filter in particular could hide a real bug in a widespread
pattern, and neither source reports what suppression costs; Anthropic says only that it A/B tested
its filters on its own PRs.

### The slop worth reviewing has moved from lines to design

[[Gabe Orlanski - Slop Is Moving Up the Stack]] suggests that rule-based review targets are aging
out. Orlanski authored SlopCodeBench, LibraryDesignBench and LibraryUseBench, so these are
**first-party benchmark results** from the person who built the benchmarks; he writes "I might be
biased" and closes by asking to be hired. Line patterns fell: `return None, error` tuples in both
the Claude and GPT families, and giant functions sharply in Anthropic's newer runs (the newer GPT
runs got worse on giant functions). The regressions are now design choices: "Error handling got
worse for all three families". New GPT runs have **49–74** except clauses that put
`KeyError`/`TypeError` next to I/O errors, against **2** and **10** for GPT-5.4 and 5.5, so a
programming bug reaches the user as an operational error ("rollback failed"). Some flagged patterns
were patched around rather than fixed. `except Exception:` became `except OSError: return None`,
which in one example means "the protected operation runs with no role check". And on
LibraryUseBench, "every model hand-writes something the library already does, in 73% to 100% of its
solutions".

For a reviewer, the important question shifts from whether a line matches a known anti-pattern to
whether the change should exist at all, given what the codebase or a dependency already provides.
None of the reviewer designs above reports recall on that class. The samples are small (LUB and LDB
use 15 tasks), and what counts as a rewrite or a workaround is judged by subagents, with no human
agreement rate reported.

### Interface and copy slop has its own checklist

[[birep - LLM UI Smells]] extends Orlanski's point that slop has moved up the stack from code design to
what users see. The gist's test for every flourish is: "Does this flourish communicate a state change
or guide attention to a high-priority action?" It catalogues eight smells with fixes: monospace
"eyebrows" over every header; context leakage, where prompt details become user copy ("100%
Client-Side WebAssembly Processing"); pulsing badges on states that never change; the "unprovoked
`#6366f1` / `#8b5cf6`" purple monoculture; cards nested in cards; emoji headings; performative copy
(*Elevate, Supercharge, Unleash*); and a second-order "tasteful AI" style of cream paper and editorial
serifs, because "The counter-trend to slop has itself become a statistical average." Its seven-row
audit table (Motivation, Eyebrows, Telemetry, Leakage, Copy Voice, Containers, Iconography) is
directly encodable as a review skill or lint. The gist offers no measurements; its causes
(convergence on 2019–2024 template pages, an RLHF "flamboyance" trap, prompt leakage) are the
author's hypotheses. Its closing rule: "If a design choice only exists to announce that the creator
knew how to make it, delete it."

### Deterministic back pressure as the first reviewer

[[Geoffrey Huntley - The Answer to AI Is Engineering]] argues that much of what reviewers catch should
never reach review. "Ralph was never just about loops. It was about stopping the loop from closing on
bad code." The mechanism is deterministic: pre-commit or prek hooks that block a push that does not
compile, plus static rules such as "this domain must never be coupled to that domain" (SQL must not
reference the API). That would normally be an architecture review, he says, "but agents are pretty
dumb and will do it anyway". His claim is that teams can "engineer away much of the need for code
review" with checks like these.

This is the same move as LinkedIn's deterministic duplicate pass and Anthropic's known-clean controls:
put cheap, exact checks ahead of probabilistic reviewers. Huntley's is the strongest version, and it is
**argument, not evidence**: a practitioner talk with personal demos and no miss-rate comparison.
Deterministic checks catch only what someone encoded. Orlanski's design-level slop is the class such
rules have not yet captured, and his "slop that moved" examples show agents patching around the rules
that do exist.

### Re-implementing library code: defect or policy?

The two sources disagree directly on a behaviour a reviewer has to rule on. **Orlanski** counts
hand-written copies of library functionality as slop, "another place for a bug to hide", and measures
it: 73% to 100% of LibraryUseBench solutions do it, and implementers had to work around agent-written
libraries **40%** of the time against **27%** for a human-written one. **Huntley** recommends the
opposite as policy. He says "I don't think we need libraries anymore", reports that he no longer uses
much open source above the kernel and other low-level software, and advises to "either generate it
first-party, or vendor the open-source software" so agents can patch it without waiting on upstream.
His reason is supply-chain and incident-response cost, not code quality, and he excludes cryptography.

Neither weighs the other's cost. Orlanski measures quality on a benchmark with no supply-chain term;
Huntley argues from an incident list he does not source, with no quality measurement. A review rule
therefore has to choose explicitly (flag re-implementation as redundancy, or accept it where a
vendoring or generation policy exists), and nothing in the vault shows which choice produces fewer
defects. Both positions come with an interest attached: Orlanski is promoting his own benchmarks, and
Huntley works at [[Antithesis]], which makes the verification libraries his talk recommends.

### A reviewable argument instead of a verdict

[[Nikolas Göbel - Informal Verification]] proposes a different review artifact. Instead of asking a
reviewer for findings, an agent writes an informal proof of a property: premises grounded in code or
documentation, then small reasoning steps, each checked by a fast "System One" model
([[TypeSafe AI]]'s Jev in his demonstrations) that accepts obvious steps and rejects false, ambiguous,
or overly large ones. His example, "purely for illustration", is the claim that `GET /invoices/:id`
never returns another tenant's invoice. Four premises cite their witnesses: middleware that sets the
current tenant, the model's tenant default scope, the Rails documentation on scopes, and a controller
that loads the invoice with `find_for_display`. The checker accepts the first two steps and rejects
the third, that the loaded invoice belongs to the current tenant, because nothing says how
`find_for_display` builds its query. It uses `find_by_sql`, which "runs the query as written, default
scope or not". The checker did not need to know that; it "simply refused a step whose conclusion
doesn't *obviously* follow from the premises."

The value claimed is for the human gate rather than for detection: instead of "a single agentic
thumbs-up at the end", the reviewer gets "seven concrete claims (four premises and three reasoning
steps)" to match against their own understanding, and the proof can be "cheaply re-checked against
future revisions without an agent in the loop". Göbel lists the failure modes himself. The checker is
not perfectly deterministic near its threshold, it resolves an ambiguous sentence the way a fluent
reader would (**95%** confident in one reading of a sentence that admits another), and it silently
fills in facts it treats as common knowledge. He calls its cost and latency "negligible" without
figures and reports no rate of accepted false arguments, which is the measurement this page lacks for
every reviewer design above. The proof is also the agent's own argument, so it shows what the agent
chose to claim, not what it left out; see [[Human Deferral to AI]].

### Review the proof, not the diff

[[Ryan McCue - Most of My Tokens Go to Verification Now]] puts Göbel's idea into a shipping rule:
"nobody is going to read the diff, so kept proof has to stand in for it." Every behaviour change needs
before-and-after evidence (failing on the base commit, passing on head) and an evidence block at the top
of the pull request: each claim, who checked it, what is "Not proven", which tests were removed or
loosened, which stand-ins were on the proven path, and how to undo. An independent checker from a
different provider then re-runs core claims. The human reads that block and the checker's verdict
"instead of auditing every line of generated code." He matches checks to the diff (benchmarks and
`EXPLAIN ANALYZE` for queries, property-based tests and fuzzing for parsers, Playwright sweeps for UI)
and raised his review council bar to 8/10 per seat. His caveat: "This only works once you've got the
codebase dialed in", otherwise verification "just burns compute and gives you false confidence."
Unlike Göbel's proof, the evidence block lists what was not proven, which partly answers the
omission problem noted above. Results are self-reported by one developer. His 70% reference line
and verification skills borrow from [[Lauren Tan]].

[[Meta AI Research - Code Proof For Everybody]] takes "review the proof" literally. An LLM writes a proof about the code, and Lean checks it. For the twice-patched Apache path-traversal bug (CVE-2021-41773, then CVE-2021-42013), the proof about version 2.4.51 shows that a matching request yields the alias directory plus a suffix with no `.` or `..` segments. That is "a guarantee about the path string Apache builds, not about how the filesystem resolves it". What the reviewer must still read is the statement and its assumptions: on an internal C++ service, Meta reports that human review of verification assumptions is still time-consuming. Unlike McCue's evidence block, which lists what was "Not proven", a proof shows what *was* proven, and the reader must infer the gaps. Meta's released code-proof agent skill packages these methods. This is first-party research that also promotes Meta's Muse Code product.

### Comparison finds disagreements, not shared errors

[[Federico Tomassetti - Legacy Modernization with LLMs, Measured]] states why comparison has a
floor. Isolated agent translations of the same code each contained errors, some present in one run
and not the next, and others "that all the runs have in common, and that therefore you cannot
discover by comparing them". This is the correlated-error question in the open questions below, met
in another setting: comparing runs works like independent reviewers only for the errors the runs do
not share. Tomassetti's checks combined manual exploration with Claude Opus 5.5, Fable 5.2, and
GPT-6 Astra, and its finding that "two models measured all 5,737 files separately and agree" is
agreement between models, not ground truth. GitHub's port review above compared against a runnable
reference; Tomassetti had none, because no IBM i was available to run the originals.

### Where review goes next

LinkedIn plans an optional **risk heat map** that scores diff regions by predicted risk, and expects
the next bottleneck to be confidence in the whole system rather than in each change. That connects
review to [[Agentic Testing]] and to the release and monitoring stages of the
[[AI-Native Software Development Lifecycle]]: review alone cannot carry quality once code arrives
faster than people can read it.

[[swyx - The Case for AI Systems Engineering]] gives the bottleneck a queueing explanation. By
Little's Law, "If throughput is capped at the bottleneck and AI floods WIP (PRs, prototypes, branches),
cycle time doesn't shrink — it explodes"; by Kingman's Formula, cycle time grows "non-linearly as
utilization approaches 100%, *multiplied by variance*", which he says LLMs add "particularly on longer
and longer horizon tasks". He links this to Uber's merge-queue problem and to Latent Space's earlier
"How to Kill the Code Review" piece, and adds Goldratt's point that most such constraints are policy
(how many humans must review a change), which can be changed rather than worked harder. It is a
conceptual argument with no measured review queue. The organisational side is on
[[Enterprise AI Adoption]].

### Practitioners: model-only review before a human, and risk tiers set by hand

[[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]] has three other
models review each pull request before he sees it, "always at least two models different from the
one that wrote the code", and after a fix round a fresh reviewer checks the whole diff. He no longer
reads code line by line; his own review is asking the agent targeted questions and judging the size
of the source diff. [[Frank Rousseau - Agentic Coding on an Open-Source Project]] finds agent review
"pretty noisy, with a lot of nitpicking" and still catches cohesion problems by hand. His policy
merges very light pull requests that pass CI, skips review of cleanup passes, runs agent review for
the rest, reviews critical code himself, and posts only a trimmed, validated model review on
external contributions. Neither reports review accuracy or a defect rate, and Rousseau notes that
outside researchers sent three reports of security holes his audits missed.

The vendor version of this pattern appears in [[Lydia Hallie - Rethinking Claude Code Best Practices]]. A fresh Claude reviewer reviews every PR first, and REVIEW.md caps nits at five, because "One of our PRs went through more than fifty rounds" overnight. Trusted authors' PRs get zero, one or two human reviewers by risk tier, and "You don't want the author to pick which one it is"; CODEOWNERS and branch rules set it. The work splits into three jobs: a fresh agent finds problems, the PR's agent fixes them, and pre-written rules decide the merge. The post also warns that in CI "A skipped job also counts as passed", and that automated approvals should start "in observe mode". It is Anthropic's own guidance and doubles as a tour of its review products, with no accuracy figures.

### Merge risk calibrated on your own bugs, or no pull requests at all

[[Kieran Gill - The State of Agentic Engineering]] reports two patterns among teams he respects, both as
unmeasured observation. Some have dropped review: "Engineering teams are committing directly to main.
There are no PRs or PR reviews", relying on trunk-based development, much smaller commits, and feature
flags. Others triage with agents: teams write their risk tolerance into a document, and agents judge
whether a change "needs zero, one, or two humans to review", with access to usage instrumentation (for
example, whether a route is still hit). His own 2027 goals turn that into a "Merge Risk" standard "built
after reviewing past PRs and bugs that made it to production", and automated review for 80% of PRs with
standards "backtested them on previous PRs". Backtesting is the step this page's risk-tier sources have
not reported; done, it would give the review standards an error rate on known history. He also names a
loop failure:
"Poorly steered agents have a tendency to continuously inflate the LOC on a PR on each review cycle."
In a healthcare setting he hedges: "we may not automate code review in 2027".

### A cold read as the automerge gate

[[Jon Williams - Principles of Loop Engineering]] uses a "cold read". An agent that has not seen the PR description describes the change from the diff, and a judge grades how well the two descriptions agree. A PR graded below an A "can't automerge", and an evaluator decides how many human eyes a PR needs; architecture, security and interface changes always wait for him. He reports "PRs graded C or worse went from 33% in September to 15% a month later and 8% in November". Over the same period PRs shrank "from a median of 106 changed lines to 37", and holding the size mix constant gives "28%, 13% and 10%", so the size-adjusted series is the one to quote. Review "runs on a different model" from authoring. The figures are self-reported from one company, and no agreement rate with human review or false-pass rate for A-graded automerges is reported.

### The reviewer's own failure mode: reviewing only for what you expected

[[Addy Osmani - Critical Thinking When Agents Do the Work]] describes the human side of review once
agent output is usually right. In his example, a 600-line pull request gets a structural skim,
reasonable names and passing tests, and is approved while "a subtle ordering change in a transaction
boundary, or a flipped default on an edge case" goes through: "You did review it, I guess, but only
for what you already knew you'd find." His countermeasures are to read "the diff as if the AI didn't
write it", to look past the diff at what the agent decided (defaults, scope, which clashing
requirement was reinterpreted), to have it list "the decisions and assumptions it made", to quiz
yourself on random lines, and to cap volume. He calls the gap "between what your agents generate and
what you'd feel comfortable putting your name on" the **orchestration tax**: "When you're producing
more than you can stand behind, you're no longer reviewing. You're hoping." He also quotes a rule from
the Claude Code review write-up summarized in
[[Addy Osmani - How the Claude Code Team Does Code Review]]: "If you can't say what the checks would
miss, ask for a real review rather than a quick approval."

This is first-person advice without measurement. It contrasts with Nijholt, above, who no longer reads
code line by line, and his suggestion to have more than one model argue the opposite side has the
limit recorded under comparison above: models that share a blind spot will not argue against it.

### A security audit rebuilt as a harness because prompts could not enforce coverage

[[Cloudflare - Open-Sourcing the New Security-Audit Skill]] describes why the first version of its
open-source audit skill was replaced. "Some runs did all of that and some didn’t, and from the outside
you couldn’t really tell which kind you’d got." One model claimed it "successfully executed" an exploit
when nothing had run, "and a second model read that and agreed".

The new version is "kind of a harness pretending to be a skill". Scripts split the code into units for
read-only reviewers. A cross-unit pass follows leads between files, and a separate checker re-verifies
each finding. "It isn’t a vote." Where it cannot settle a finding, it answers "unclear".

The results are first-party. In a blind test on 10 previously fixed internal bugs, it found 7, found the
critical part of an 8th and missed 2, at "about $19 a repo". Runs agreed on "nearly 90% of the known
bugs they found". The only comparison is an unnamed open-source tool at "roughly 50%", with no
per-tool data. See [[Agent Skill]] for the skill-versus-harness reading and [[Cloudflare]] for the
deployment.

## From independent review to post-merge evidence

[[AQ - Build a Software Factory with Claude Code and Codex]]

The evidence block also needs a revision identifier. A clean verdict on an earlier head cannot authorize
a later commit, and a reviewer unable to run its tools has a different evidentiary basis from one that
reran the checks.

[[Joe Shirey et al - Designing Better Loops for Multi-Agent Coding]]

Closing 149 of 149 flagged requirements would look perfect in a findings dashboard. The unflagged set
failed at 6.8% versus 5.1% without the gate, which makes sampling untouched requirements a necessary
complement to tracking review resolution.

[[Siddhant Khare - What Happens After an Agent Pull Request Merges]]

An approval is a weak proxy for what review prevented. Within repositories the recorded human-review
association for agent changes was −0.9 percentage points (95% interval −3.8 to +2.1), whereas green CI
was associated with −2.3 points. Neither comparison accounts for every reason a risky change might
attract review.

## A proof changes what the reviewer must read

[[Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal]] proposes shipping Rust proofs that CI rechecks on each change. Two review questions survive
even a successful run: did the contract cover the assumptions of the unsafe code, and did it rule
out panics in the safe callers? A program can be memory-safe and still panic on an unexpected input.
Matsakis gives a Verus example, not a measured reduction in review time or production incidents.

## Open questions

- How correlated are "independent" reviewers' errors when they share base models, rules, or
  retrieved context?
- What miss rate would justify a zero-human approval tier, and who measures it after deployment?
- Can acceptance-based metrics be compared across organisations without a shared coincidence
  baseline and category sample sizes?
- What do suppression filters cost in recall, and how would a team detect a suppressed true bug?
- How does per-review cost (reported only by Cloudflare) scale with the fan-out and verification
  steps LinkedIn and Anthropic describe?
- Can a reviewer reliably detect re-implementation of functionality the codebase or a dependency
  already provides, and should it flag it where a team generates or vendors code by policy? Orlanski
  measures the quality cost and Huntley argues the supply-chain benefit; no source compares both.
- What share of today's review findings could deterministic hooks and coupling rules catch before
  review? Huntley says "much"; no source measures it.
- Would a checked argument for a property, such as Göbel's tenant-isolation proof, catch defects that
  diff review misses, and how often does the checker accept a decomposition of a false claim? His
  example is constructed and reports no rates.

## Related pages

- [[ByteByteGo - How LinkedIn Uses AI to Review 40,000 Pull Requests a Week]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]]
- [[AI Builder Club - How to Review AI-Generated Pull Requests (2026)]]
- [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]]
- [[Agentic Testing]]
- [[LLM-as-a-Judge]]
- [[AI-Native Software Development Lifecycle]]
- [[Multi-Agent Coordination]]
- [[Model Routing]]
- [[Reasoning Effort Control]]
- [[Coding Agent Harness]]
- [[GitHub]]
- [[Gabe Orlanski - Slop Is Moving Up the Stack]]
- [[Geoffrey Huntley - The Answer to AI Is Engineering]]
- [[Nikolas Göbel - Informal Verification]]
- [[Federico Tomassetti - Legacy Modernization with LLMs, Measured]]
- [[Antithesis]]
- [[TypeSafe AI]]
- [[Human Deferral to AI]]
- [[Bas Nijholt - I Used to Orchestrate Agents, Now I Orchestrate Orchestrators]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
- [[Addy Osmani - Critical Thinking When Agents Do the Work]]
- [[Kieran Gill - The State of Agentic Engineering]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[birep - LLM UI Smells]]
- [[swyx - The Case for AI Systems Engineering]]
- [[Cloudflare - Open-Sourcing the New Security-Audit Skill]]
- [[Cloudflare]]
- [[Agent Skill]]
- [[Lauren Tan]]
- [[Enterprise AI Adoption]]
- [[Lydia Hallie - Rethinking Claude Code Best Practices]]
- [[Jon Williams - Principles of Loop Engineering]]
- [[Meta AI Research - Code Proof For Everybody]]
- [[Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal]]
