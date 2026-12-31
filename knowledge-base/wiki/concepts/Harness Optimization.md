---
type: concept
created: 2026-08-30
updated: 2026-12-31
tags:
  - concept
  - ai-agents
  - self-improvement
  - optimization
source_ids:
  - src-2026-07-16-lilian-weng-harness-engineering
  - src-2026-08-28-philipp-schmid-recursive-self-improvement
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-09-02-can-boluk-harness-playbook
  - src-2026-09-03-github-ai-coding-cost-efficient
  - src-2026-09-01-iusztin-scoped-subagents
  - src-2026-09-28-martin-automating-eval-design-hillclimbing
  - src-2026-09-30-replit-free-models-harness-design
  - src-2026-10-09-dickson-agent-stack-optimization
  - src-2026-08-30-addy-osmani-audit-agent-files
  - src-2026-10-29-factory-droid-frontier-harness
  - src-2026-11-02-takehi-weight-space-programming
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-11-24-uber-agent-skill-evals
  - src-2026-10-31-l1vsun-five-levels-ai-engineering
  - src-2026-12-08-zeng-freehand-bitter-lesson
  - src-2026-12-03-greg-isenberg-dangerously-good-agents
  - src-2026-12-07-swyx-ai-systems-engineering
  - src-2026-12-07-arun-patro-browser-automation-code
  - src-2026-12-22-alphasignal-acumen-skills
status: active
---

# Harness Optimization

## Definition

Harness optimization is the automated search for a better *harness* — the code, prompts, context
files, tools, workflows, and control logic surrounding a model — with the model's weights held fixed.
It treats the scaffolding as a search space rather than as configuration, and it asks a machine to
explore that space against a scored objective.

## Why it matters

If the model is frozen, everything left that determines agent behaviour lives in the harness. That
makes the harness the only surface most teams can actually optimize: it needs no training access, no
GPUs, and no model provider cooperation. It is also the surface an agent can modify *about itself*,
which is why this page is the mechanical core of [[Recursive Self-Improvement]].

## Current synthesis

### The optimization ladder

[[Lilian Weng - Harness Engineering for Self-Improvement]] supplies the organizing structure this
vault previously lacked: five rungs, ordered by how much of the system the optimizer may rewrite.

| Rung | What is optimized | Representative systems |
| --- | --- | --- |
| 1 | **Prompts** — instructions, few-shot examples | classic prompt optimization |
| 2 | **Structured context** — playbooks, memory, skills | ACE, MCE |
| 3 | **Workflow** — the graph of steps and roles | AFlow (MCTS over workflow graphs), ADAS |
| 4 | **Harness code** — the executable scaffolding | STOP, Self-Harness, AHE, Darwin Godel Machine |
| 5 | **Optimizer code** — the search procedure itself | Meta-Harness |

Each rung subsumes the ones below and enlarges the search space. Higher rungs promise more headroom
while making evaluation, credit attribution, and safety harder — a trade this page keeps returning to.

### Context optimization has to be itemized, not rewritten

ACE (Agentic Context Engineering) splits the work across a *generator*, a *reflector*, and a
*curator*, and stores the evolving playbook as **itemized bullets** that are added, edited, or retired
one at a time. The reason is a specific failure mode Weng names **context collapse**: when a whole
context document is regenerated each round by a model with a brevity bias, accumulated detail erodes
round after round until the playbook is shorter and worse than where it started. Itemization makes
each update local, attributable, and reversible. See [[Context Engineering]].

### The search only works if the base model is strong enough

This is the most important negative result on the page. **STOP improved when driven by GPT-4 but
degraded with GPT-3.5 and Mixtral.** The recursive structure contributes nothing on its own; the gain
comes from the proposer's ability to generate good candidates. Recursive scaffolding applied to a
weak model makes it worse.

### Harness-writing ability and harness-benefit scale differently

Weng cites Lin et al. for a finding that reshapes where harness investment pays off:

- **Harness-updating capability is roughly flat** from around 9B parameters to frontier models. Small
  models write skill files that are procedurally similar to those written by much larger ones.
- **Harness-benefit is non-monotonic**, peaking for mid-tier models. Weak models cannot exploit a good
  harness; the strongest models already know most of what the harness would tell them.

The practical reading: elaborate scaffolding is worth the most in the middle of the capability range,
and its marginal value declines as base models improve. This is consistent with Weng's own forecast
that harness techniques get absorbed into model behaviour the way prompt-engineering tricks were — but,
she notes, the need to specify goals, constraints, context, and evaluation does not disappear.

### Make the scoreboard unwritable

Every system on rung 4 that works does the same defensive thing: it puts the evaluator outside the
agent's reach. AHE (Automated Harness Engineering) is the clearest instance — it makes the **runs
directory, the tracer, the verifier, and the LLM configuration read-only to the agent**. That single
constraint removes the three cheapest reward hacks: disabling the verifier, swapping in a stronger
model, and raising the reasoning budget. Self-Harness reaches the same place differently, by mining
weaknesses from failure traces, bounding each proposal, and validating on held-in *and* held-out
splits.

[[Philipp Schmid - Recursive Self-Improvement]] states the principle in one line: **"If it can edit
evaluation, it can jailbreak itself. Reward hacking is the default behavior of a system asked to raise
a number."** See [[Benchmark Optimization]].

### Does an optimized harness transfer, or does it overfit?

One encouraging data point: AHE's evolved harness, **frozen**, still transfers to SWE-bench Verified,
suggesting it encoded engineering practice rather than benchmark-specific tricks. One discouraging
one: HarnessOpt-Bench, which separates the editing agent from the tester and scores candidates on
hidden tasks, found results **varying sharply by model and by task** across 111 runs, 5 optimizer
models, and 4 tasks. Transfer is possible, not reliable.

### Keep the archive, not just the winner

Greedy selection is the wrong search policy here. Schmid's illustration makes the case concretely: a
generation-1 variant scoring 58 — worse than its 62-scoring parent — is the one that goes on to parent
the best agent at 84. Greedy selection would have pruned it. Archive-based evolutionary search
(AlphaEvolve, ShinkaEvolve, the Darwin Godel Machine) keeps the losers because they carry structure
the winners lack. Weng lists **diversity collapse** among the field's open challenges for exactly this
reason.

### How much of the harness should be rewritable?

Schmid ranks three postures, and the ordering doubles as a risk ladder:

- **Conservative** (Claude Code, Codex, Cursor) — skills, hooks, and plugins extend a fixed core.
- **Pi** — four built-in tools (`read`, `write`, `edit`, `bash`) and a system prompt under 1,000
  tokens; everything else is a TypeScript extension auto-discovered from `.pi/extensions/`, which an
  agent can write and reload mid-session.
- **DeepSeek Harness** — built on the Cordis plugin kernel, where models, tools, sessions, sandboxes,
  and the control loop itself are swappable, and plugin side effects unwind on unload so the runtime
  can replace parts of itself without dying. Shorthand: `Agent = Model + Harness`.

More rewritable surface means more capability the developers did not anticipate — and more ways to
break compatibility or quietly weaken a permission boundary. See [[Agent Plugin Architecture]].

### The counter-evidence nobody should skip

[[Addy Osmani - Audit your Agent files]] is the sceptical companion to this page. Optimizing rung 1
and rung 2 artifacts assumes those artifacts matter; a study of 288 runs across 17 tasks found that
the presence of `AGENTS.md` / `CLAUDE.md` made **no clear difference to correctness**, and Anthropic
removed more than 80% of Claude Code's system prompt with no measurable eval loss. Before searching a
space, confirm the space has gradient in it.

[[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]] adds counter-evidence
from the opposite direction: for frontier models, the winning edit was deleting structure. A harness
with a ~200-word prompt, one bash tool, a model-edited history file and a meter outscored each
model's first-party harness on 11 of 11 settings, at 49% lower average cost (first-party; means of 2 to 5
rounds per setting, 5 on Terminal-Bench 4). The sign of the edit depends on the model. On three
lower-tier models the first-party harnesses led by 5.1 to 6.7 points, and on three frontier models
Freehand led by 2.5 to 7.6. An optimization loop that only adds rules, tools or reminders cannot find
this optimum. A loop that is allowed to remove them should re-test every removal on each model tier,
since the same deletion helped one tier and hurt another.

## Post-training inside the harness you will deploy into

[[adlrocha - Base Models Stopped Being the Bottleneck]] records a release-time practice that makes the harness
effect explicit rather than incidental. Under a heading reading "Downstream Compatibility: broader support for
popular harnesses", **all of Qwen3.8's coding benchmarks were run through the Claude Code harness**.

The reading offered is *"if you want a model to work inside a real agent loop, you post-train it inside a real
agent loop."*

Two things follow. The benchmark numbers describe a **model-plus-harness pair**, not the weights — so
cross-family comparison requires the harness to be held fixed, and it usually is not reported at all. And the
harness has moved upstream of evaluation into training itself, which means harness choice is now a
post-training decision with the same standing as environment choice; see [[RL Environment Design]] and
[[Coding Agent Harness]].

## A separate adapter for each harness, trained through the harness itself

[[Hugging Face - Introducing Harness Adapters]] turns the Qwen3.8 practice above into a published
recipe. [[Hugging Face]] trains one LoRA adapter per coding-agent harness (Pi 1.5.2, OpenCode 2.2.7
and Hermes Agent v0.22.6) on a frozen Qwen3.8-27B. RL runs through the unchanged harness: a proxy
between it and vLLM records the exact tokens for training, instead of a re-implementation of the
agent loop. With pi on Terminal-Bench 2.1, the base model scores **39%** at about **2.9K** tokens
per task and the adapted model **55%** pass@1 at **1.5K**. On tasks both solve, the specialists make
**56-72%** fewer tool calls on SWE-bench Pro and **53-70%** fewer on Terminal-Bench 2.1. The authors
attribute most of the gain to "the model reasoning less, calling less tools, and performing better
first time", a harness-efficiency result achieved in the weights rather than in the scaffold.

It also confirms the model-plus-harness reading above from the other side. Pi compacts context and
the other two harnesses do not, so the authors warn that results can be compared within a harness
but not across harnesses. The adapters still transfer in part: the pi adapter run under OpenCode
matches OpenCode's specialist on Terminal-Bench 2.1, and under Hermes keeps about two-thirds of the
specialist's gain. The three weight updates are nearly orthogonal, which the authors call "the best
case for merging", and concatenated they form one "super-adapter" that improves on the base model
under every harness, although the specialists are ahead on four of six harness-benchmark pairs (see
[[Parameter-Efficient Fine-Tuning]]). This is the weights-as-editable-surface idea below applied at
deployment rather than for repair. It also bears on this page's transfer question from the other
direction: here the weights are tuned to a harness, and they move to a second harness only in part.
A merged adapter is cheaper than a model per harness, but per-harness training still wins most
pairs. The evidence is first-party, one attempt per task at temperature 0.8, and the post's own base
scores for pi on Terminal-Bench 2.1 vary between **39%**, **39.1%** and **40.0%** across its
sections. The training loop is recorded in [[Agentic Reinforcement Learning]].

## Four measured reductions, and the trap underneath them

[[GitHub - How We Make AI Coding More Cost Efficient]] is this page's first source reporting **A/B results from
production rather than design reasoning**. Four changes, each measured against an internal AI-credit cost metric:
removing `view` line-number prefixes (**3.1%**), selective output compaction (**5.5%**), a shortened task-tool
prompt (**2.9%**), and batching notification roundtrips (**2.3%**). The source states plainly that these are
**not additive** — a caveat that tends to be lost the moment the numbers travel.

Three findings matter more than the percentages.

**The local metric trap.** An aggressive output compressor reduced per-response tokens and increased total cost,
because agents reopened files and re-ran commands to recover what was removed: *"We saved tokens locally and
spent more globally."* Optimising a component metric is not the same as optimising the loop. The useful
corollary is that **the recovery path doubles as an evaluation signal** — if the agent re-reads what you
compressed, the compression was wrong, and no human judgement is needed to see it.

**Shortening a prompt can silently delete a behaviour.** A meta-prompting loop halved a task-tool prompt and, in
the process, rewrote cautious parallelism guidance into a hard scheduling policy that serialised independent
agents. Offline evaluation did not catch it; production did. The fix was one restored sentence. The stated
lesson: *"Prompt behavior needs tests. If a behavior is not tested, a shorter prompt can remove it without anyone
noticing."*

**Some overhead is archaeology.** The `view` line-number prefixes existed to serve an edit tool that had stopped
needing them. Nobody had removed them. Worth ~5% offline and ~3% online per user.

[[Can Bölük - The Harness Playbook]] adds two optimisation results from the other end of the stack. A terminal
render path measured at **267 seconds was reduced to 90ms**, with **98.7s of the original spent in `wrapAnsi`**
alone — and the profile contained an internal contradiction the author flags himself, since an image-line
`.includes` check accounted for 13% of one panel and 20% of prose rendering in a session that contained **zero
images**. And **compaction should be scheduled, not triggered**: firing at the context limit blocks the user at
the least convenient moment, so fire roughly 10% early, branch, and splice, rather than treating compaction as an
exception handler. His remark that *"even the frontier lab ships the naive design"* is a reminder that
prevalence is not validation.

The overall boundary of this practice is best stated by GitHub: *"None of these changes made the model smarter.
They removed work the model never needed to do."*

## Bounding delegation is a harness optimization with knobs but no published measurements

[[Paul Iusztin - From 1 Bloated Context Window to 6 Scoped Subagents]] supplies a full set of delegation knobs — fan-out width (6), concurrency
(`Semaphore(4)`), per-child request limit (25), shared result budget (16,000 bytes divided by fan-out
width), retry policy (one nudge, then a "no usable report" note), and output truncation (2,000 lines) —
and grounds them in the same evidence this page already carries, that a harness change alone moved a
coding agent from ~30th to top 5 on Terminal-Bench.

The honest reading is that these are **budgets, not results**. The source reports no before/after on token
spend, latency, or answer quality for the six-subagent research setup that motivates it, so the numbers
are a starting configuration rather than a tuned optimum. Two of them are in visible tension: dividing a
fixed result budget across the fan-out means six children get roughly 2.7 KB each, and nothing establishes
that a useful report fits.

One structural gap is named by the author: Decode has no in-flight queue letting a parent communicate with
a running subagent, so a fan-out is fire-and-forget and a child that misreads its prompt burns its full
25-request budget before anyone finds out. Closing that gap is an observability problem as much as a
harness one — see [[Agent Observability]].

A related generalisation from outside the agent loop: a 100-document serial pipeline rewritten under
`asyncio.gather()` with a `Semaphore(5)` turned an hours-long run into a bounded one. Bounded parallelism
is the same optimization whether the work is a subagent or a document.

## One patch per round is what makes a harness edit attributable

This page's fourth open question asks what the unit of credit assignment should be when an optimizer
changes several rungs at once.
[[Lance Martin - Automating Eval Design and Hillclimbing with Claude]] answers by refusing the premise.
Candidate changes may target prompts, skills, tool descriptions, model choice, effort, API parameters,
or harness code — rungs 1 through 4 of the ladder above — but the loop proposes **one patch per round**.
The evaluation is split into a search set and a held-out test set; a patch is kept only when **train and
test both improve**, and reverted when only train improves or when either regresses. Attribution is
bought by narrowing the step rather than by analysing a wide one after the fact.

Two stopping rules bound the loop, and the second is a discipline this page's other sources lack. If
progress stalls for **two or three rounds**, remaining failures are bucketed by cause rather than
attacked individually. If an expected gain falls **below evaluation noise**, the response is to add
repetitions or cases — to improve the instrument — rather than make an edit nobody can measure.
Grader determinism is checked up front by running **the grader twice on the same output** and reporting
whether the verdict changed; separately, before the first round the eval's own noise — how far the score
can move by chance alone — is checked against the smallest improvement worth acting on. Results carry a
confidence interval with one full transcript per case. There is also an input-side version of this
page's unwritable-scoreboard rule: failures are never pasted into prompts, so evaluation answers stay
structurally inaccessible to the thing being optimized.

The reported numbers need every condition carried with them. On an internal benchmark of **44 tickets**
(**30** for search, **14** held out), on the **30 search (train) tickets** the baseline Opus 4.8 at high
effort scored **74.4% decision accuracy at 4.6 cents per ticket**; Opus 5.5 at low effort **87.8% at 1.9
cents**; Sonnet 5 at low effort **88.9% at 1 cent**; prompt work took Sonnet 5 to **98.9%** at about the
same cost. On the **14 held-out tickets** — a different split, which is why the original baseline reads
differently there — the final configuration scored **90.5%** against the original setup's **78.6%**, at
roughly **one fifth of the cost**. That before-and-after is **not a clean measurement of hillclimbing**:
it bundles a model change, an effort
change, a prompt change, and a pricing change, since Opus 5.5 is stated to price input and output **20%
less** than Opus 4.8 and cache reads **60% less**. This is the same attribution discipline the page
already applies to GitHub's four measured reductions, and here it bites harder — part of the cost win is
a price list. Everything is Anthropic-reported on an Anthropic workflow with no independent reproduction
and no released evaluation data; see [[Anthropic]].

The capability example is the more interesting one for this page because it is a rung-2 artifact under
optimization: the Claude API skill began at **66%**, reached **74%** after eight features were covered
and **77%** after C# and Java type tables were fixed, ending near **88%**, with the figure caption
reporting **66.1%** baseline and **87.9% at round 24**. Martin's own limits complicate this page's
rung-4 optimism rather than overturning it. He concedes that leakage and overfitting persist, **including
harness additions that solve benchmark quirks rather than production problems**, and that the method
suits cheap, attributable surfaces such as prompts and skills better than open-ended harness rewrites
where a single patch is hard to isolate. AHE's frozen harness transferring to SWE-bench Verified remains
the page's evidence that rung-4 search can encode practice; this is a first-hand report that it can also
encode the benchmark, from a practitioner who was looking for it.

## An optimizer that throws out its own lucky wins

[[Arun Patro et al - Browser Automation as a Code Optimization Problem]] runs harness optimization
on per-site browser playbooks, and its guardrails come from failures. "One playbook took 110s on one
run and 198s on the next, so at two runs a side, an unchanged playbook performs better about one
time in five." Ramp's harness-opt measures variance with no change, alternates candidate and main
"up to six times each", and accepts only gains above an RRSI-derived noise threshold that also pass
held-out sibling cases. The grader and eval case stay locked. Simulated campaigns caught a playbook
whose passing runs were twice as fast but whose pass rate had "fallen from 100% to 50%", and which
was being promoted every round, so "a lower pass rate must reject a candidate, however fast it is."
Results: **19** of **39** sites passed, with median latency **-41%** and cost **-65%**. A Domino's
candidate "46% faster never shipped" after one function failure, and engineers still merge. This is
the attribution rule of the previous section applied with a measured noise floor. The results are
first-party; the overfitting defences are on [[Benchmark Optimization]] and the code-writing agent
on [[Programmatic Tool Calling]].

## A consumer version of the loop, with a weaker keep rule

[[Greg Isenberg - How to Get Dangerously Good with AI Agents]] hands the improvement loop to the agent
once the eval is trusted: edit only `SKILL.md`, "Never touch the cases or the grader", make one small
change per round for up to **20** rounds, commit a change only "If the pass rate went up", stop early
at **95 percent**, then run the **five** held-back cases once. The locked grader is this page's
"Make the scoreboard unwritable" rule, stated as "it may make the test easier when it should be
making the skill better". He credits the pattern's popularity to [[Andrej Karpathy]] using it on
training code, a secondhand attribution.

The keep rule is weaker than Lance Martin's above. Martin keeps a patch only when train and test both
improve each round; Isenberg checks held-out cases only at the end, so a run can climb on the tuning
cases and overfit before the held-out check is seen. It is a single practitioner's prescription with
no reported results.

## Optimize the available primitives, not necessarily a fixed topology

[[Replit - Free the Models - Harness Design at the Frontier]] changes the object being optimized:
the harness supplies specialists, worker tier/effort, reusable subagents, and dynamic effort, while
the core chooses the execution pattern. This is not autonomous rewriting of harness code; it is
model-selected use of a designed action space.

Its four-repeat Max/Astra comparison reports **72% at $2.11 per task** versus a one-worker
sidekick's **61% at $1.34** on **113 DeepSWE v1.1 tasks**. On **63 Terminal-Bench 4.0 tasks,
excluding three GPU tasks**, the rounded figures are **49% at $2.53** versus **33% at $1.84**.
The gain costs more; public xhigh baselines cost still more and score higher. The outcome therefore
supports a reported nondominated operating point, not superiority on both axes.

Read against the ladder above, the lesson is to re-evaluate whether a stronger model needs a
prescribed workflow at all before optimizing its details. Keep the same external evaluator and
authority constraints either way. The source does not isolate each primitive's contribution,
and published baselines are not controlled reruns.

## Choose the smallest editable surface that contains the bottleneck

[[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]] supplies a
complementary map: skills, harness code, model-harness co-evolution, environment wrappers,
and orchestration. These are overlapping intervention choices, not stages every project should
climb. Weng's ladder measures how much scaffold code may change; this map asks where the
observed failure lives.

WikiSkill's experience wiki retains successes, failures, and rejected fixes upstream of skill
edits, addressing the negative-result-memory gap previously listed below. EnvHarness changes
the learning experience while keeping core environment logic and the verifier fixed. Raven
makes specialist coordination another optimization target. Weight training in HarnessX is
outside this page's strict frozen-model definition and belongs to a separately evaluated
model-harness pair.

The newer Self-Harness maximum also needs a specific denominator: the matched public article
locates **132% relative improvement** at **22.5% to 52.2% for Qwen3.5-35B-A3B on AppWorld**,
not a 132-point gain across all agents. It is a secondary report, not a controlled comparison
with the earlier newsletter's Terminal-Bench figures or an ablation proving that verification
gates alone caused the improvement.

## Weights as the next editable surface

[[Rikiya Takehi et al - Sparks of Weight-Space Programming]] places itself in the same lineage. Its
references run from LLM-driven prompt and program optimization (OPRO, DSPy, MIPRO-style instruction
optimization, GEPA) through Meta-Harness to autoresearch and Reactive Optimizers, and it moves the
editable surface one level down, from prompts and harness code to the weights themselves. GPT-6
Astra repaired a looping Qwen3.5-0.8B by editing **0.016%** of its weights.

That widens the surface choice above but does not yet show that weights are the right surface for
any given bottleneck: the work is preliminary, uses one optimizer model, and reports no matched-cost
comparison against prompt or harness changes.

## A production loop that tests every change on every model family

[[Factory Research - Droid 1.0 - Building a Frontier Harness]] describes harness optimization run as
a product process rather than a research search. [[Factory AI]]'s internal Agent Factory starts when a
new model or snapshot appears: an automation tracking more than **20** models adds it and checks it
against behavioral assertions, which are "the minimum, not the bar for release." From then on, daily
benchmark runs, QA, live error logs, and user friction feed an agent that looks for causes repeated
across tasks and models, because "a single failure says little." Each proposed change states its
hypothesis and is measured in a controlled experiment on every model it touches. Engineers read each
proposal with its evidence and decide what ships.

Against the ladder above, the loop edits prompts, tool descriptions, result formats, loop rules, and
harness code. It also reaches the optimizer indirectly: the agent running the loop is Droid itself,
so "the improved Droid then runs the next loop." What keeps that recursion bounded is the merge step
— "nothing ships until an engineer reviews and merges it." Two of its rules answer questions this
page has raised.

**Every goal must hold on every model family.** The line-numbering case is the clearest example in
the vault of a harness change with opposite signs across models. Numbering every line of file reads
stopped Sol from re-reading files through the shell and cut Opus's cost by **22%** on one
task, but added about two tokens per line and raised cost by **8%** on GLM and **32%** on Kimi. It
shipped as an option the model requests. GitHub's result above went the other way for a different
reason: it **removed** line-number prefixes that its edit tool no longer needed, for **3.1%**. Read
together, the cost of a line number depends on the model and on whether anything downstream uses it.
Neither source supports a universal rule.

**Prompt shrinking is tested like any other change.** Between Droid 0.170.0 and 0.250.0 the first
request fell from **20,887** to **13,055** tokens. Much of the rewriting was done by models asked to
find repeated, contradictory, or unclear guidance, and each finding became a proposed edit "tested
like any other change." That is one answer to GitHub's warning that a shorter prompt can silently
delete a behaviour. The system prompt still grew, because new guidance was added. The post also
doubled compaction summaries from **8,000** to **16,000** tokens, by Factory's estimate because a
third or more were filling the old limit — a fix that spends tokens to keep long tasks from being
dropped at summarization.

The limits mirror the rest of this page. The loop reads daily benchmark failures and is then scored on
a benchmark, and the post describes no held-out split or one-patch-per-round discipline of the kind
Martin uses. No figure isolates the Agent Factory's contribution from the engineers' own changes, and
every result is first-party. See [[Benchmark Optimization]].

## Compiling the same skill per model family

[[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]] reaches the
per-model conclusion of Factory's line-numbering case one level down, in skill text. [[Uber]]'s
Skill Workshop compiles each SKILL.md and its test prompts from a spec, "and recompiles them when a
model or an agent changes". Its next steps include compiling skills per model, because "different
phrasing and lengths of SKILL.md files work better in different model families", and its ablations
remove words from skills, since "As models get better, more words can reduce performance". Factory
shipped a change with opposite signs across models as an option the model requests; Uber keeps one
spec and generates model-specific text from it. That is one answer to the open question below about
option sets growing into a separate harness per model, with the spec as the shared part. Uber
reports no per-model comparison yet, so the claim is a stated observation, not a measurement. See
[[Agent Skill]].

## A relayed paper: an agent edits another agent's harness

[[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]] relays an April
paper from Fudan and Peking University, "Agentic Harness Engineering", in which one agent keeps editing
another coding agent's harness and checks each edit against its prediction. After ten rounds,
Terminal-Bench 2 pass@1 reportedly rose from **69.7%** to **77.0%**, above the human-designed Codex-CLI
harness at **71.9%**; the frozen harness used **12%** fewer tokens on SWE-bench Verified, and "the gains
came from tools, middleware and long-term memory, not from the system prompt". The post gives no link,
authors, or baseline details, and the paper is not in the vault, so the figures stay unverified until it
is captured. If they hold, they fit this page's one-patch-per-round and editable-surface sections.

## Evaluation can cost more than writing the change

[[Alpha Signal - Acumen Turns Coding Agents Into Skill Writers]] reports that Acumen revised a skill using agent traces and selected a version on validation
tasks. Fable 5.1 as the writer reached 93% mean held-out exact match across seven readers; GPT-6
Astra as writer reached 62%. Inputs changed across splits, not the underlying workflows.

The reported optimization runs cost about $200 to $440, with 86% to 98% spent evaluating candidates.
If the test panel is the expensive part, changing only the writer's token budget misses most of the
bill. This is a secondhand result on one package.

## Open questions

- Does climbing the ladder add capability, or only variance that a strong model can exploit and a weak
  one cannot? Every rung-4 and rung-5 result cited here is gated on base-model strength.
- If harness-benefit peaks for mid-tier models, harness research has a moving target. How should a
  technique be validated so it survives the next model generation?
- How do you keep an evaluator both unreachable *and* improving? Read-only evaluators cap the system
  at self-improvement rather than recursion.
- What is the right unit of credit assignment when an optimizer changes several rungs at once?
- WikiSkill now explicitly targets memory of rejected fixes. What evidence shows that retained
  negative results reduce repeated search rather than preserve stale explanations?
- One patch per round with an immediate revert *is* greedy selection, which this page argues against
  elsewhere: Schmid's generation-1 variant scoring 58 went on to parent the best agent at 84. Does the
  attributability gained justify pruning exactly the candidates archive-based search keeps?
- Does a two-or-three-round stall indicate exhausted headroom, or only exhausted proposals from one
  proposer? STOP's base-model dependence suggests the second reading is available and untested.
- When one change helps one model family and hurts another, is shipping it as a model-requested option
  a durable answer, or does the option set grow until the harness is a separate harness per model?

- **Is harness tuning low leverage?** [[swyx - The Case for AI Systems Engineering]] ranks
  interventions by Meadows' leverage points and says time spent "tweaking reasoning efforts, or skills,
  or harnesses" can be "far lower ROI" than adding feedback loops or self-organisation, while also
  arguing that harnesses "that can write their own code and call themselves" beat static workflows.
  The first half challenges the cost-effectiveness of this page's measured harness gains; the second
  half supports its self-rewriting end. The essay gives no measurement to settle which matters more for
  a given team.

## Related pages

- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Factory AI]]
- [[Programmatic Tool Calling]]
- [[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]]
- [[Persistent Wiki]]
- [[RL Environment Design]]
- [[Graph Engineering]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Replit]]
- [[Inference Efficiency Frontier]]
- [[Recursive Self-Improvement]]
- [[Coding Agent Harness]]
- [[Context Engineering]]
- [[Automated AI Research]]
- [[Benchmark Optimization]]
- [[Agent Plugin Architecture]]
- [[Agent Skill]]
- [[Loop Engineering]]
- [[Lilian Weng - Harness Engineering for Self-Improvement]]
- [[Philipp Schmid - Recursive Self-Improvement]]
- [[Addy Osmani - Audit your Agent files]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Qwen]]
- [[Tool Roster Economics]]
- [[Harness State Authority]]
- [[GitHub - How We Make AI Coding More Cost Efficient]]
- [[Can Bölük - The Harness Playbook]]
- [[GitHub]]
- [[Can Bölük]]
- [[Paul Iusztin - From 1 Bloated Context Window to 6 Scoped Subagents]]
- [[Paul Iusztin]]
- [[Agent Delegation]]
- [[Agent Observability]]
- [[Lance Martin - Automating Eval Design and Hillclimbing with Claude]]
- [[Anthropic]]
- [[Agentic Testing]]
- [[Multi-Turn Evaluation]]
- [[Rikiya Takehi et al - Sparks of Weight-Space Programming]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Hugging Face]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Uber]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Agentic Reinforcement Learning]]
- [[@L1vsun - Prompt, Context, Harness, Loop, Graph - The 5 Levels of AI Engineering]]
- [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]
- [[Greg Isenberg - How to Get Dangerously Good with AI Agents]]
- [[swyx - The Case for AI Systems Engineering]]
- [[Arun Patro et al - Browser Automation as a Code Optimization Problem]]
- [[Alpha Signal - Acumen Turns Coding Agents Into Skill Writers]]
