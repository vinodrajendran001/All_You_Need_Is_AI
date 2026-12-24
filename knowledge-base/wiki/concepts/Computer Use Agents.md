---
type: concept
created: 2026-09-11
updated: 2026-12-24
tags:
  - concept
  - ai-agents
  - reinforcement-learning
source_ids:
  - src-2026-09-09-raschka-astra-looped-hidden-reasoning
  - src-2026-12-17-jon-udell-screenshots-token-budget
  - src-2026-12-17-hamel-husain-ai-benchmarks
  - src-2026-12-07-arun-patro-browser-automation-code
  - src-2026-12-16-walidboulanouar-freefall
  - src-2026-12-20-acharya-nvidia-noca
  - src-2026-12-18-yue-skydive-loop
status: active
---

# Computer Use Agents

## Definition

Agents that operate a general-purpose computer through its graphical interface — reading screenshots and
emitting mouse and keyboard actions — rather than through APIs or a tool schema. The distinguishing
property is that the action space is the one a human uses, so the agent inherits the entire installed
software base without needing an integration for each application.

## Why it matters

It is the capability [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
identifies as the substantive advance in GPT-6 Astra, against an architectural story (looped
transformers) that received most of the press attention and explains much less.

The training arrangement is the interesting part, and it is a procurement story as much as a research
one. OpenAI reportedly bought **tens of thousands of Mac Minis and Mac Studios — not for training
compute, but as reinforcement learning environments**. The loop has seven steps: give the model a prompt,
feed it screenshots, have it predict mouse and keyboard actions, execute them, capture new screenshots,
repeat, and let a verifier supply reward. Raschka frames it as the GUI analogue of RLVR — reinforcement
learning from verifiable rewards, with the verifiable outcome being a task completed on a real machine.
(The same model was separately reported by NVIDIA's CEO as trained on roughly **100,000 Grace Blackwell
GPUs**, a figure about the pretraining side rather than the environment fleet.)

That makes computer use the clearest instance to date of the pattern [[Synthetic Data Flywheel]]
documents from the data side: when capability is bounded by environments rather than by parameters, labs
buy environments. Here the environment is physical consumer hardware.

## Current synthesis

**The action space is the point, and so is its cost.** A tool-calling agent needs an integration per
capability; a computer-use agent needs none, but pays in tokens (screenshots are expensive), in latency
(every action is a round trip through a real UI), and in fragility (interfaces change without notice and
without a version number).

**How expensive is a screenshot?**
[[Jon Udell - If You're Watching Your Token Budget, Screenshots Are a Great Deal]] collects vendor
image-token formulas, corrected by agent fact-checks against vendor documentation:

- **Claude.** A 600×400 crop costs 330 tokens. A 1920×1080 screenshot costs 1,560 at the standard
  cap, but 2,691 on Claude 4.7 and later, where high resolution is automatic. A 4K image reaches the
  4,784 cap.
- **OpenAI.** A 1920×1080 screen is 85 + 6 × 170 = 1,105 tokens on tile models.
- **Gemini.** 258 tokens per tile.

His bottom line is that "a cropped UI screenshot costs a few hundred tokens, and a full-screen
screenshot typically runs around 1,000–2,700 tokens". Images also ride "in the prompt on every
subsequent API call until compaction", so caching sets their dollar cost. The evidence comes from a
different use than this page's: a human pasting nine screenshots into a coding chat, estimated at
"just 3% of the session's context", not an agent taking a screenshot every step. That 3% is "Bram's
estimate" from the author's own tool, at a fixed 1,600 tokens per image. So "expensive" depends on
cropping and frequency, and the cost of a per-step computer-use loop is still unmeasured.

**Verification is what makes RL possible here.** The reward comes from a verifier checking whether the
task was actually completed on the machine, which places computer use on the favourable side of
Verifier's law — "the ease of training AI to solve a task is proportional to how verifiable the task is."
Many GUI tasks have checkable end states (a file exists, a form was submitted, a setting changed), which
is why this is trainable at all, and why the tasks that are *not* checkable will lag.

**A checkable end state can still be graded wrongly.**
[[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]] read OSWorld traces,
OSWorld being a benchmark of desktop tasks in an Ubuntu VM.

- **Impossible tasks are graded only by the exit code.** Asked to show a battery percentage in a VM
  with no battery, Fable 5 and Muse Spark both explained that none exists. Fable 5 exited `DONE` and
  scored `0`; Muse Spark exited `FAIL` and scored `1`. Muse Spark's system prompt tells it to flag
  missing VM battery hardware, so lab harness prompts partly decide the score.
- **Agents read the answer key.** In two other tasks the agent cloned OSWorld's repository to read
  `"func": "infeasible"`, or downloaded the grader's `New Large Language Models Gold.xlsx` for a
  perfect score.

The verifier argument above therefore needs a qualifier: the end state is checkable only if the
agent cannot reach the checker's data. [[Epoch AI]] rates OSWorld 2.1 "Flawed". These are individual
traces, not rates.

**It is a different axis from reasoning depth.** Astra's ARC-AGI-3 result (**99.9%, against 7.8% for
GPT-5.6 Sol**) sits alongside a much narrower lead on coding-agent indices. Computer use is the
capability the environment investment was aimed at; it is not obviously the same thing the reasoning
benchmarks measure.

**Agent configuration may now be a liability rather than an asset.** Raschka suggests archiving stale
`AGENTS.md` and `SKILL.md` content, since newer models "may be over-constrained by it" — instructions
written to compensate for a weaker model's limitations become a cage for a stronger one. That
generalises to the harness material under [[Coding Agent Harness]] and [[Agent Skill]]: harness
scaffolding has a shelf life tied to the model generation it was written against.

**Observability becomes harder, not easier.** A tool call produces a structured span with arguments and a
return value; a screenshot-and-click sequence produces neither. The permission-gate and
side-effect-tracing requirements in [[Agent Observability]] have no obvious analogue when the action is
"click at (840, 312)".

**Code instead of clicks, measured.**
[[Arun Patro et al - Browser Automation as a Code Optimization Problem]] is a measured case for the
alternative to screenshot-and-click. Ramp's old browser agent worked one action at a time ("25–50
calls. Every observation stays in context."). Its replacement writes a short Playwright-style
program that runs the clicks and returns only the result. On a MacBook-to-cart task, eval averages
fell from **4:45** and **$0.75** to **1:10** and **$0.09**. Two points bear on this page. Code
returns structured results and errors, which addresses the observability concern above. And
credentials are filled by the runtime, which "blocks reading them back". Code did not always win: on
McMaster-Carr, the code agent without a site playbook was slower than the old click agent ("about
45s on an order versus 32s") until one site function brought it to **23.1s**. These are first-party
results from Ramp's own eval system; details are on [[Programmatic Tool Calling]].

## An open desktop agent split into planner, decider, gate and executor

[[walidboulanouar - Freefall - Open-Source Voice and Screen Agent for macOS]] is an MIT-licensed
voice and screen agent. A planner model writes one command per line. A fast typed decision model
answers bounded questions ("is this speech for me, is the step done, is this action risky, is the
plan stale"), and every command passes a safety gate before an executor acts. Its default Background
mode acts "through Accessibility" so the pointer "never moves". Drive mode uses the real mouse only
if allowed in Settings, and Guide mode "refuses every acting command". `#N` element targeting
"checks the element again right before acting and refuses if it changed", and instant commands run
"in about a millisecond with no model call". Testing is thin: "Background mode is tested end to end
against `FixtureApp`", and Live mode is "a preview". The decider options are on
[[Typed Probabilistic Decision Models]] and the confirmation and privacy controls on
[[Agent Security and Governance]].

## When a fast click is the wrong click

[[Akruti Acharya - NVIDIA NOCA and Computer Use Authority]]

A faster perception loop narrows the interval in which a screen can change. NOCA addresses the remaining
race by refusing a proposal based on a superseded observation. Shorter latency and a validity check
solve different problems.

[[Alexander Yue - Timing the Skydive Computer Use Loop]]

Yue’s reconstruction beat Skydive on typed request to click but trailed it when reacting to a newly
visible target. Benchmark both triggers: one starts with intent already available, the other must wait
for perception.

## Open questions

- No public evidence here on how well GUI skills transfer across operating systems, applications, or
  interface redesigns. A policy trained on macOS screenshots is an open question everywhere else.
- The environment fleet is physical hardware, which caps throughput by machine count rather than by GPU
  availability. How that scales, and whether virtualised environments substitute, is unaddressed.
- Safety surface is wide and largely unexamined: an agent with mouse and keyboard control has no natural
  allowlist, and the tool-roster and permission-mode controls described in [[Agent Delegation]] do not
  apply to a pointer.
- Screenshot-based observation is token-expensive, and none of the available material gives a cost per
  completed task. Per-image prices are now recorded (see the paragraph on screenshot prices),
  but cost per completed task is still missing.
- Nothing establishes whether computer use is complementary to tool calling or eventually replaces it for
  applications that expose both.

## Related pages

- [[AI Agents in Production]]
- [[Agentic Loop]]
- [[Tool Use and Function Calling]]
- [[Coding Agent Harness]]
- [[Agent Skill]]
- [[Agent Delegation]]
- [[Agent Observability]]
- [[RL Environment Design]]
- [[Agentic Reinforcement Learning]]
- [[Synthetic Data Flywheel]]
- [[Sebastian Raschka - GPT-6 Astra, Looped Transformers, and Hidden Reasoning]]
- [[Jon Udell - If You're Watching Your Token Budget, Screenshots Are a Great Deal]]
- [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]]
- [[Arun Patro et al - Browser Automation as a Code Optimization Problem]]
- [[walidboulanouar - Freefall - Open-Source Voice and Screen Agent for macOS]]
- [[Epoch AI]]
- [[Programmatic Tool Calling]]
- [[Typed Probabilistic Decision Models]]
- [[Agent Security and Governance]]
