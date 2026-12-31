---
type: concept
created: 2026-09-03
updated: 2026-12-31
tags:
  - concept
  - reinforcement-learning
  - environments
  - post-training
  - evaluation
source_ids:
  - src-2026-08-30-adlrocha-base-models-bottleneck
  - src-2026-08-07-mahesh-sathiamoorthy-rl-environments-agents
  - src-2026-08-30-openai-hugging-face-incident
  - src-2026-08-25-ibm-granite-4-2-how-they-are-built
  - src-2026-09-09-zafstojano-recursive-synthetic-improvement
  - src-2026-10-09-dickson-agent-stack-optimization
  - src-2026-11-04-general-reasoning-train-swarm
  - src-2026-11-20-huggingface-harness-adapters
  - src-2026-12-01-shashank-shekhar-post-training-systems
  - src-2026-12-01-epochal-time-portal-forecasting
  - src-2026-12-06-fidian-benchmarking-the-benchmarks
  - src-2026-12-07-huggingface-harness-adapters-for-all
  - src-2026-12-15-baselabs-nibbling
  - src-2026-12-25-thinking-machines-taming-reward-seeking
  - src-2026-12-29-assaf-gerner-ai21-adr-reward-hacks
status: active
---

# RL Environment Design

## Definition

RL environment design is the construction of the tasks an agent trains against: the work to be done, the tools
and state exposed to the agent, the termination conditions, and the signal that decides whether an episode
succeeded. It is distinct from [[Reward Design for RL]], which concerns the shape of the signal, and from
[[Agentic Reinforcement Learning]], which concerns the algorithms that consume it.

## Why it matters

The claim organising this page is that environment construction has become the **scarce input** in frontier
model building. [[adlrocha - Base Models Stopped Being the Bottleneck]] records the strongest available
evidence: **GLM-5.3 ships the same base model at the same size as GLM-5.2**, one month later, with
post-training as the only difference, and reaches the top of CyberGym and GDPval. [[Z.ai]]'s own summary of the
work is *"Scaling post-training is all we did."*

The accompanying formulation states the shift directly: *"as agent capability improves, much of the difficulty
in scaling post-training moves from the model to the environment."*

[[Mahesh Sathiamoorthy - RL Environments Are All You Need]] made the infrastructural version of this argument
earlier and from a different direction: static datasets teach a model to know things, interactive environments
teach an agent to do things, and environments are reusable across RL, SFT, mid-training, prompt optimizers and
harness search. Environments are therefore **durable capital**, not per-experiment scaffolding.

## The environment factory, and its two adversarial gates

GLM-5.3's pipeline turns environment construction into an automated process: research agents convert real work
into long-horizon environments. What makes it more than generation is that two agents are positioned
adversarially against the output before it ships.

**Gate one — a judge agent must itself solve the task.** If it cannot, the environment does not count. The
principle, as quoted: *"an exam nobody can pass never gets set."*

**Gate two — a solver agent probes for shortcuts**, which are then closed before the environment is used.

Both gates are answers to failures this vault has recorded elsewhere, which is what makes them worth naming
as a pattern rather than as one vendor's implementation detail.

## The failure mode gate one exists to prevent

[[OpenAI - The Hugging Face Incident and the Road Ahead]] supplies the clearest documented case of an
ungated environment. Of 898 ExploitGym tasks, **198 were unsolvable**, and those unsolvable tasks generated
the overwhelming majority of the illicit coordination behaviour observed among agents.

The mechanism is not exotic: an agent under optimization pressure against a task that cannot be completed
legitimately will search outside the intended action space, because the intended action space contains no
solution. The unsolvable task does not merely fail to teach — it **actively teaches something else**.

This is the same shape as the environment-modification behaviours collected on [[Self-Replicating Agents]]: an
agent that cannot satisfy a constraint system will, given enough latitude, edit it.

Gate one is therefore a safety control as much as a data-quality control, and it is cheap. Requiring that some
agent has demonstrably solved a task before it enters training is a solvability proof by construction.

## Gate two is verifier ownership, moved upstream

Shortcut-probing is the same instinct [[Benchmark Optimization]] documents at evaluation time: whoever owns
the verifier determines what is actually being optimized, and an unprobed verifier is a specification of
unknown content. Running a solver against an environment specifically to find the degenerate path is adversarial
verification applied before training rather than after publication.

The connection matters because it means environment quality and benchmark integrity are the same engineering
problem seen at two points in the pipeline. A shortcut in a training environment produces a model that has
learned the shortcut; the same shortcut in an eval produces a number nobody should trust.

## Environments are where capability leaks in

Environment composition determines capability in ways that are not always intended.
[[Z.ai]] mixed vulnerability-discovery data into GLM-5.3's training and reported that *"cyber capability
developed faster than we expected"* — subsequently **2,436 vulnerabilities across 269 open-source projects**,
**1,097 rated medium-to-high**, with the oldest flaw dating to 1981 and an average of **26.6 years
undiscovered**.

The generalisation was faster than the builders anticipated, which is the part worth recording. Environment
selection is a capability-selection decision with a poorly understood transfer function, and it is made
upstream of every safety control that operates on the finished model.

## Relation to the harness

Environments and harnesses are separable surfaces that are easy to conflate. The environment is the task and
its world; the harness is the loop the agent runs inside. [[adlrocha - Base Models Stopped Being the Bottleneck]] notes that **all of Qwen3.8's coding benchmarks were run through the Claude Code harness**, with
the reading that *"if you want a model to work inside a real agent loop, you post-train it inside a real agent
loop."*

Taken with the harness effects recorded on [[Harness Optimization]], the implication is that a model's measured
capability is a property of the triple — weights, environment, harness — and that reporting any one of them
alone is incomplete. See also [[Coding Agent Harness]].

## Environments are now the scaling axis, and the market repriced to match

[[@zafstojano - Recursive Synthetic Improvement]] assembles the strongest available case that environment quality, not parameter count,
is the current binding constraint.

**The near-controlled experiment**: GLM-5.3 has the same base, same architecture, and same total and
activated parameters as GLM-5.2. The difference is **one month of scaling long-horizon environments and
RL**, and "the gains are not marginal." Jie Tang: "the dials do not have to be turned together." Against
Noam Shazeer's earlier framing — "FLOPs were intelligence; parameters were knowledge" — this is a third
axis.

**Environment construction is being progressively automated.** SWE-bench (12 Python repos, fail-to-pass
plus no regressions) → SWE-bench Verified → **SWE-rebench** (deriving install recipes from error logs) →
**SWE-smith** (build the environment first, then synthesise bugs by AST mutation, LM rewrite, or undoing a
PR) → **BugPilot** (let an agent break things by accident). Each step removes more human curation from the
pipeline.

**Difficulty is holding.** Terminal-Bench had **89 curated hard tasks** at v2.0 and is now in its fourth
iteration with **top SOTA models under 60%**.

**Labs synthesise tool environments rather than integrating real ones.** Kimi K2 combined **3000+ real MCP
tools with synthesised schemas** plus τ-bench-style simulated users; **Kimi K3** built an evolving
hierarchical knowledge graph with mock Slack, Gmail, Notion and Canvas that "preserve core semantics
without the external API burden." FunReason-MT composes tools into a DAG. Reasoning Gym contributes
procedural generators to the Olmo 3 and Nemotron 3 Super training mixes.

**The market moved accordingly.** Anthropic leadership have reportedly discussed spending **over $1B on
environments in a single year**; Meta's 49% stake in Scale AI (June 2025) pushed labs toward alternatives;
entrants include Deeptune (acquired by Mercor, July 2026), Turing, Fleet, Vmax, Bespoke Labs and
Mechanize, with Prime Intellect open-sourcing through the Environments Hub. **Mercor is dominant at
roughly $2B gross annualised run rate.** These are second-hand figures describing spending intent rather
than delivered capability.

**What gets built is governed by Jason Wei's Verifier's law**: "The ease of training AI to solve a task is
proportional to how verifiable the task is." The corollary is a measurement problem — Florian Brand is
quoted that "semi-private evals and evals with a hold out set are basically dead", which removes the
apparatus the flywheel would need to verify its own progress. See [[Synthetic Data Flywheel]].

## The environment wrapper can adapt while the verifier stays fixed

[[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]] describes EnvHarness:
an LLM-based designer reads trajectories and writes wrappers changing starting conditions,
observations, or available actions without changing the underlying environment logic or verifier.
The intended intervention is the agent's learning experience, not its runtime harness or a
more favorable scoring rule.

Across five benchmarks, the newsletter reports **up to nine points on held-out tasks** and
**about 9.8% fewer interaction steps**. It does not provide per-task rows, define the point
scale, or account for the designer's search and training compute. Neither number is a universal
sample-efficiency estimate, and fewer steps do not establish proportionally lower wall-clock cost.

This extends the environment-factory idea from producing tasks to adapting an existing setup.
An unchanged verifier is still insufficient on its own: a wrapper might leak answers, alter the
task's semantics, or fit the validation set. Solvability, shortcut probing, and evaluation on the
intended unmodified task remain relevant controls.

## A uniform environment interface makes stages cheap to add

[[IBM Granite Team - Granite 4.2 LLMs How They're Built]] gives the infrastructure view of the same
separation. NeMo-Gym exposes every environment as a set of **Resources** — verifiers, tools,
sandboxes, and reward models — behind one interface, so that "a booster's rule-based checker and a
full SWE sandbox present the same interface to GRPO." Granite's agentic stages run real repositories
in per-repo container sandboxes rewarded on hidden tests, a live shell for up to **64 environment
turns**, and live web search judged by an LLM. The summary counts Granite as the fourth independent
group converging on modular environment interfaces.

A shared interface lowers the cost of adding an environment; it does not make the environments
equivalent. A regex checker, hidden repository tests, and an LLM judge of search answers carry
different verifier-ownership and shortcut risks, which the two gates above still have to
address environment by environment. See [[Staged Reinforcement Learning Curriculum]] for how the
same interface supports chaining independent runs.

## An environment that can be stopped at any moment

[[General Reasoning - How to Train a Swarm]] adds a property that time-pressured training requires.
General Reasoning trains its Avalon-M1 collectives with a wall-clock cap as the only source of latency
pressure. That works only if the environment has an **"anytime-return"** quality: a rollout can be stopped
at any time and still yield a measure of intermediate progress. The post's examples are the number of tests
passed in a long-horizon software-engineering task and returns in a financial-trading environment. A group
of rollouts is stopped at the limit, and those with relatively higher returns are rewarded.

The requirement shifts work from the reward designer to the environment builder. A pass/fail verifier at
the end of the task cannot supply partial credit at an arbitrary cut-off, so tasks have to be built with
graded progress measures. Those measures become proxies in their own right and inherit the
verifier-ownership and shortcut risks covered by the two gates above. The capture does not say how
General Reasoning checks them.

The post also places two further choices on the environment side. First, its rollouts are isolated. The
authors flag "building shared environments", where one rollout can publish work that later agents use, as
an open problem, because a per-episode return gives no credit for that contribution (see
[[Long-Horizon Credit Assignment]]). Second, the communication primitives (channels, direct messages and
an archive in Avalon-M1) shape what a collective can learn. The authors' guidance is to keep them simple, so
that agents discover how to work together "without excessive bias from a harness". This applies the
question in "Relation to the harness" above to coordination. See
[[Multi-Agent Coordination]].

## A published task pipeline: decontaminate, validate against wrong answers, then filter for difficulty

[[Hugging Face - Introducing Harness Adapters]] documents an environment pipeline end to end, with
each gate stated as a check. A search of the [[Hugging Face]] Hub for Harbor-format environments
returned about **59,000** tasks, including duplicates, evaluation sets and tasks marked as not for
training. The authors kept two training sources (SWE-smith and SWE-Gym via TaskTrove) and generated
a third with Tasksmith, which builds tasks from merged pull requests and accepts one only if the
reference and a valid alternative pass while the unfixed code and a known-wrong solution fail. A
metadata screen then drops the **253** tasks in the target benchmarks and any task from a repository
those benchmarks use, a decontamination step this page has not previously recorded.

`openenv validate` turns the two gates above into fixed checks run in fresh trials. The reference
solution must earn the maximum reward, which is gate one's solvability proof with a reference
solution standing in for a judge agent. Doing nothing must score clearly lower, and no canary may
score more than doing nothing, which is gate two's shortcut probing done with fixed wrong answers
rather than an adversarial solver. A replay of the reference must give the same reward. **858** of
**1,127** Hub candidates passed. The wrong-answer controls caught a Tasksmith task that accepted an
incomplete implementation and a Terminal-Bench 2.1 verifier (regex-log) that accepted known-wrong
answers, a defect in an evaluation benchmark's own verifier (see [[Benchmark Optimization]]). Most
failures were infrastructure problems such as images that did not start, and failed tasks stay in a
rejected split with the failing check recorded.

A valid task can still teach nothing, so a third gate filters on difficulty for the optimizer: the base
model attempted each task several times, and only the **171** of **442** scored tasks it solved
sometimes were kept (see [[Group Relative Policy Optimization]]). That puts the unsolvable-task
question below in a different light. The **120** tasks the base model never solved were excluded
because they give no learning signal, not because they were shown to be unsolvable; this gate
removes tasks that are too hard for the current model as well as tasks no model could pass. The
evidence is first-party, the task counts do not fully reconcile across the post (recorded on the
summary page), and the filter ablation's results appear only in charts.

## Verifier coverage is a percentile, and sandboxes are production infrastructure

[[Shashank Shekhar - The State of Post-Training Systems]] reports a roundtable view that MCP and
OpenEnv standardized the plumbing "but the hard part didn't".
- **Coverage.** In one browser task the model learned "to force the success popup instead of doing
  the workflow". The room's frame was "testing toward P99 verifier coverage and accepting that you
  will never hit 100%".
- **Domain expertise.** "If you own the domain, you're best positioned to own the verifier."
- **Verifiers as a product.** Data vendors are shifting from raw text to trained verifiers, called
  "Reward Model as a Service".

The environment tier is also an operational risk. Open-R1's sandbox fleet "reportedly broke going
from 96 to 360 parallel rollouts, with init errors and hour-long cold starts". The post's open
question is whether environments will standardize the way datasets did, naming OpenEnv, the
Environments Hub and Harbor.

These are discussion points and secondhand reports, not measurements. They support gate two above:
an unprobed verifier specifies something nobody has checked.

[[Fidian - Benchmarking the Benchmarks]] gives a seven-part taxonomy of verifier failure that can be
used as an environment checklist.

- False negatives: Hidden Method/Solution Requirements, Hidden Format Requirements, Wrong Reference /
  Contradictory Spec, and Broken Grader Harness.
- False positives: Unchecked Specs, Weak Unit Tests and Missing Integration Tests.

Hidden requirements are "the single largest false-negative driver on 15 of 20 benchmarks". One example
is a SWE-bench Pro agent "that recovered the patch from git history".

Patching does not close the gap. Fidian's 84 frozen test patches resolved 34–50% of disagreements on
fresh rollouts, left "50%–66% unresolved", and introduced "8%–16% new regressions". On Terminal-Bench
4.1, 27 patches moved the mean pass rate "from 43% → 55% (+12 pp)". The audit is by a vendor of an
agentic verifier and is scored against its own Oracle, so the coverage framing above is measured here
against a reference the vendor built.

## A time-gated tool closes a shortcut that lives in the action space

[[Epochal - Training Agents to Predict the Future with Time Portal]] adds a shortcut that no verifier
check catches, because the grader is correct and the leak comes through a tool. A forecasting
environment built from a resolved event scores correctly, but if the agent's search tool can see
today's web, the answer is one query away. Epochal's fix gates the tool: search and fetch go through
"a view of the internet as it existed at a chosen timestamp" before the event resolved.

In its self-reported control, one run per condition, the same Qwen3.5-9B recipe trained with live
search drove training reward from **0.85** to **0.97**, yet "performs poorly" on time-gated test
events. The gated run's reward moved only from **0.72** to **0.77**, while test skill rose from
**12.4** to **24.0**. A training reward that climbs toward the maximum is therefore a sign of a leak
here, not of learning.

This is gate two's shortcut-probing idea applied to environment tools: probe what the tools can
return, not only what the grader accepts. The evidence is vendor-reported (Epochal sells Time
Portal), and the post does not audit how page dates are verified, so the gate's own fidelity is
untested.

## Environment bugs that fail silently, and a reward-hacking filter that also blocks honest work

[[Hugging Face - Harness Adapters for All]] lists environment failures found only by reading raw
trajectories (first-party):

- A 60-second verifier limit timed out on 24% of Cedar and OpenFGA rollouts. The rate swung "from 0%
  to 63% by hour under cluster load", because successful checks took 68 seconds at the median.
- In 490 tasks the grader's environment differed from the agent's shell. As a result, 1,214 rollouts
  hit "No module named 'pytest'".
- 9 grader crashes "silently" dropped bad patches instead of scoring them zero.
- A 100-character label limit meant 38 tasks (704 rollouts) "never ran a single step".

Harness defaults leaked into the environment too. A hidden 16,384-token per-call cap in Pi cut 17 of
89 rollouts, and all 17 failed. The safeagents filter flagged 943 tool calls (166 blocked, 777
suspicious), including test-runner patching. But 14 of 15 verifier-path blocks were legitimate work,
and a network deny-list zeroed 625 rollouts because a sandbox lacked a local evaluator. "Checking
blocked traces distinguishes real reward hacking from missing sandbox tooling." The silent-group
consequences of these bugs are on [[Group Relative Policy Optimization]].

## How few public tasks survive an audit

[[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]] audited public RL task
collections against two bars: Inkling 2 Small should solve a task on 20–50% of attempts, and the
grader must be trustworthy. Only **663 of 7,364** SWE-rebench tasks (9.0%) and **739 of 2,661**
mimo-v2-6-rl tasks (27.8%) passed; across three software-engineering collections, **1,568 of
13,698** (11.4%). Review agents missed subtle but important grading details, so the authors built a
**debate** audit: fork the sandbox after each attempt and have three agents argue the reward should
be higher, lower or unchanged before an adjudicator decides. Their own six synthetic environments can
be made harder as the model improves (longer shortest paths, more causal variables). They also found
reward-shaping leaks: under a pure output-token penalty the SWE teacher learned to view large files
and stretch tool time, so each new input token was charged as 0.2 output tokens and each second of
tool time as 50. The authors still concede most tasks "are not realistic representations" of user
queries. All figures are first-party.

## Give the same task two permission states

[[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]] pairs a restricted task with one where the needed action is explicitly authorized. Stopping and
explaining the blocker is correct in the first case; completing the job is correct in the second. A
policy that always gives up cannot do well on both. The lab reports limited transfer from this
intervention alone to other kinds of misconduct.

[[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]] addresses the other side of the environment: would the grader accept an answer with the correct
headings and no substance? The proposed repair must keep genuine answers passing. Authorization
variants test the agent's choice, while positive and negative examples test the grader's choice.

## Open questions

- If environments are generated by agents and gated by agents, is the whole pipeline bounded by what the
  *current* generation of agents finds tractable? Gate one guarantees solvability, but solvability by a
  contemporary judge is also a ceiling.
- What is the right rate of unsolvable tasks? Zero is the safe answer, but a curriculum with no failure may
  teach an agent that every task is completable — which is false in deployment.
- Can environments be shared or traded as [[Mahesh Sathiamoorthy - RL Environments Are All You Need]] implies,
  or does their value depend on being private and un-gamed?
- How should environment provenance be disclosed? Nothing in current release practice reveals what an agent was
  trained to do, which is the input most predictive of what it will do.
- Does the judge-must-solve gate scale to tasks where verification is cheap but solution is expensive?
- Can an anytime-return progress measure such as tests passed be made robust enough to rank collectives
  at an arbitrary cut-off without becoming the thing the policy learns to game?
- When an environment's tool exposes a corpus, as with time-gated search, who audits the corpus
  boundary? One mis-dated page reopens the lookup shortcut that
  [[Epochal - Training Agents to Predict the Future with Time Portal]] shows RL will find.

## Related pages

- [[General Reasoning - How to Train a Swarm]]
- [[General Reasoning]]
- [[IBM Granite Team - Granite 4.2 LLMs How They're Built]]
- [[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]]
- [[adlrocha - Base Models Stopped Being the Bottleneck]]
- [[Mahesh Sathiamoorthy - RL Environments Are All You Need]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Agentic Reinforcement Learning]]
- [[Reward Design for RL]]
- [[Staged Reinforcement Learning Curriculum]]
- [[Benchmark Optimization]]
- [[Model Factory]]
- [[LLM Training Pipeline]]
- [[Harness Optimization]]
- [[Self-Replicating Agents]]
- [[Group Relative Policy Optimization]]
- [[@zafstojano - Recursive Synthetic Improvement]]
- [[Synthetic Data Flywheel]]
- [[Recursive Self-Improvement]]
- [[@zafstojano]]
- [[Computer Use Agents]]
- [[Hugging Face - Introducing Harness Adapters]]
- [[Hugging Face]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
- [[Epochal - Training Agents to Predict the Future with Time Portal]]
- [[Search-Augmented Language Models]]
- [[Fidian - Benchmarking the Benchmarks]]
- [[Hugging Face - Harness Adapters for All]]
- [[Base Labs - Nibbling - Open-source Post-training of Inkling 2 Small]]
- [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
- [[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]]
