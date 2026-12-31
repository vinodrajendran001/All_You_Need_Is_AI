---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-22-supermemory-learner-1
source_title: "Introducing Learner-1, the frontier model for dreaming"
source_author: "Prasanna AP and Dhravya Shah"
source_url: "https://supermemory.ai/learner-1/"
tags:
  - source/summary
  - agent-memory
  - reinforcement-learning
  - continual-learning
  - evaluation
source_ids:
  - src-2026-12-22-supermemory-learner-1
status: active
---

# Prasanna AP and Dhravya Shah - Introducing Learner-1

## Summary

This is a vendor launch post with a training write-up, from Supermemory. It introduces Learner-1,
"our most advanced dreamer model yet". Learner-1 is a separate model that writes an agent's memory,
built so that "the model which does the task is not the one which writes its memory". It reads each
new source together with the memories already stored, and its output is a set of operations on that
store. Supermemory trained it with supervised fine-tuning and then GRPO, against a verifier it built
because "there is no test which we can run on a memory".

The headline is a cost claim on an internal benchmark: "Supermemory achieving 94.3% accuracy at a
fraction of frontier cost". Three frontier models score higher in the same chart. An appendix adds
five public benchmarks run on the whole Supermemory system. Every figure is Supermemory's own, the
base model is never named, and no result separates Learner-1 from the rest of the system.

## Key claims

### Why a separate writer

- **The problem.** When the working model writes its own notes, "the notes keep growing as the agent
  finds new things, and 95% of the written notes are never read or used". The post gives no method
  for the 95%.
- **Dreaming.** The post uses the word for consolidation that runs "after a certain threshold, or
  after a certain duration". It "merges notes, corrects the ones that were wrong and removes the
  stale ones". It relays OpenAI and Anthropic posts as converging on this idea. It also relays that
  "dreaming is expensive, and it does not scale well", and that OpenAI brought it to free users only
  "after cutting its compute by about 5x".
- **Self-attribution bias.** "A model is up to 5x more likely to accept a bad patch if it reviews it
  in the same thread" (Khullar et al., relayed). Learner-1 therefore treats every session as another
  model's work. "It is trained only to write memory", and "Learner-1 is at the frontier of memory
  without being a frontier model."

### The headline chart

The caption reads: "262 questions about ten people, after fourteen months of chats and emails. Claude
Sonnet 5.6 answers from each model's notes. Cost per task includes writing the memory. This is an
internal benchmark."

| Labelled point | Accuracy | Cost per task |
| --- | --- | --- |
| GPT-6.3 Astra | 98.5% | $0.099 |
| Opus 5.6 | 96.6% | $0.065 |
| Gemini 4 Neon | 95.8% | $0.083 |
| Supermemory ("50 results") | 94.3% | $0.028 |

Two more points are labelled "20 results" and "10 results". Seven other models, Inkling 2 Small among
them, appear by name only. By my arithmetic the three higher scorers cost about 2.3 to 3.5 times as
much per task.

### How it writes

- **Inputs.** A new source (an agent session, a chat or a document), the existing memories, and
  optional organization-level or namespace-level context for steering.
- **Reasoning as a state machine.** The sample trace moves through SOURCE, KNOWN, WORKING, TOOLS,
  ROLES, PATTERN, WRITE, DERIVE and LEAVE, keeping only each step's result. The relayed precedent
  used "74.4% fewer tokens". Reasoning comes to "about 120 words, plus 50 more for every memory it
  writes". Across 291 traces its rank correlation was 0.91 with memories written and 0.59 with
  source length. "The longest quarter of the sources is 56 times longer than the shortest quarter,
  with its reasoning only 2.4 times longer." "For 44 of them the model wrote nothing, and the longest
  of those is 5,143 words and still took only 160 words of reasoning."
- **Five operations.** These are new, update, extend, derive and forget. An update keeps the old
  memory as the previous version. Derive merges several memories into one inferred from them. Forget
  carries a date after which the memory goes.
- **Three forms.** These are memories (facts and preferences), learnings, and computed reasoning, an
  instruction to later agents that can also serve as a profile memory. Asked to learn, the model
  records "the intrinsic behavior of a tool, a system or a game rather than remembering things", as
  in "16 gravel yielded only 2 flint".

### Data and training

- **Data.** Supermemory's own platform, Dojo, runs "a large-scale data flywheel". Training used
  "hundreds of millions of tokens of synthetic and real data". Hand-curated seeds expand into worlds
  covering 47 categories, and real sources are replayed through the same pipeline. A frontier model
  writes the reference operations for each step. The worlds are multilingual because Supermemory "is
  used in more than 15 countries". The team also removed the "propaganda and censorship on
  politically sensitive topics" that "the base model comes with".
- **Density over length.** Following Trajectory's "intelligence density", Supermemory optimizes cost
  per task. It reports "the reward going up, while the tokens per write came down", with no figure.
  It relays that a standard RL run in that work had a held-out score "of only 5.7% (versus 55.6% for
  the density-aware run)".
- **The verifier.** An LLM judge compares each written memory with the reference and the source. A
  rollout that fails the format check or the cap on memory count "is not graded and gets the lowest
  reward". The reward gives credit for matching reference memories. It counts unsupported memories
  against the score twice, which "keeps the model from writing a memory which it is not reasonably
  sure of". True claims beyond the reference also lower it. If the reference is empty, only writing
  nothing earns the full reward. Yet "our reward does not penalize length at all", because the easy
  way to stay within a token budget is to drop a memory the next session needs.
- **Hardening before the run.** The team broke reference outputs on purpose ("dropping a memory,
  inventing a fact, swapping two people and so on") and checked that each broken version scored
  lower. This turned up a false positive: a write that only added "may have" or "reportedly" to every
  fact got the same reward as the reference. "A small version of this check runs before every run,
  and the run does not start if it fails."
- **GRPO changes.** Training was off-policy, with a KL penalty to the SFT model. The team removed
  GRPO's length and standard-deviation normalization and clipped importance-sampling weights.
  Derives, inferred memories and profile memories are needed by "only about a third of the sources",
  so those sources were sampled more often.

### Production and appendix

- Learner-1 "has been live in Supermemory Cloud for more than a month, where hundreds of thousands
  of memories are created in a day". Compared with the unnamed previous model, updates rose from 6%
  to 24% of memories written, inferred memories from 3% to 31%, and memories with a forget date from
  0.3% to 18%.
- "We ran five public memory benchmarks on Supermemory." Claude Sonnet 5.5 answered from "a single
  search" on four of them. DolphinBench ran gpt-5.6-luna in memorybench's agent loop.
  - LongMemEval-S scored 94.0% and LoCoMo 93.0%, "outperforming Mem0 v3, Honcho and Zep on both".
  - ATM-Bench scored 0.768, ahead of five named methods.
  - DolphinBench passed 498 of 600 tests (83.0%), "12.3 points ahead of Mem0, the next provider".
  - BEAM went from 0.753 at 100K tokens to 0.705 at 10M.
  - Rival figures are "the publicly available result where one exists".

## Why it matters

[[Agent Memory]] keeps finding that the writer is the weak point, and MemoryTax found that the writing
model "dictates the final quality of the answer". There are two opposite responses.
[[Arjun Kumar - The Bitter Lesson for Agent Memory]] removes the writer and searches raw logs.
Learner-1 trains a dedicated writer, and its chart holds the reader fixed while the writer varies.

For [[Continual Learning for Agents]], versioned updates and dated forgetting give model-written
memory part of a rollback path. No held-out gate on writes is described. The pre-run check gates
training runs, not what the model writes in production.

For [[Reward Design for RL]], this is an RL reward for a task with no test, built from a judge
against a frontier model's reference writes. Its mutation check is a third way to harden a grader
before training. [[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]] searches for hacks
with an optimizer. [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]] caught
its incident with a rollout monitor during the run itself. Here, hand-written corruptions of the
reference must score lower before a run may start.

## Tensions / open questions

- **DolphinBench disagreement.** Here Supermemory reports 83.0%, "12.3 points ahead of Mem0". The
  Arjun Kumar post reports Supermemory at **59.2% at $345.64** and Mem0 at **70.7% at $96.21**, from
  leaderboard files with GPT-5.6 Luna. 83.0 minus 12.3 is 70.7, which matches that post's Mem0
  figure (my arithmetic). "Next provider" leaves out Graphon V1's self-reported 84.0% and that post's
  own 85.7%. Neither post says which Supermemory version or configuration it scored, so this stays
  unresolved.
- **A cost claim, not top accuracy.** The benchmark is internal. The "results" labels and the way
  other models' notes were produced are not explained.
- **System, not model.** The appendix scores Supermemory as a whole. No public benchmark compares
  Learner-1 with the previous model. The production table shows a change in the mix of operations,
  not whether the writes are correct.
- **BEAM comparability.** Supermemory's scores leave out questions with faulty rubrics, while "The
  other systems retain their published scores."
- **Imitating the reference writer.** True claims that go beyond the frontier model's reference
  lower the reward, so on what the judge checks the reference may act as a ceiling (vault inference).
- **Model names.** The prose names "(Fable 5.2, GPT Astra 6.2)" as the expensive models, while the
  chart shows GPT-6.3 Astra. The chart's reader is Sonnet 5.6, and the appendix uses Sonnet 5.5.

## Affected pages

- [[Agent Memory]]
- [[Continual Learning for Agents]]
- [[Reward Design for RL]]
- [[Supermemory]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Learner-1, the frontier model for dreaming]]

## Citations

- Canonical URL: <https://supermemory.ai/learner-1/> (a `utm_source` parameter was removed).
- Attribution: the capture's author field is empty. The byline under the title names "Prasanna AP
  and Dhravya Shah". The post's bibtex entry gives the same authors, the title "Introducing
  Learner-1: Pushing the Memory Pareto Frontier", and "Supermemory Research" as the journal. This is a
  vendor account. Reference [3], on [[Instinct]], is an X post by Dhravya Shah.
- Date: published 2026-12-22, as given in the capture's `published` field. Captured 2026-12-30.
- Relayed references, not checked here:
  - OpenAI, "Dreaming: Better memory for a more helpful ChatGPT".
  - Lance Martin, "The components of agent memory" (Anthropic).
  - Khullar et al., arXiv:2603.04582.
  - Lee et al., arXiv:2505.23059.
  - Dian Ang Yap, "Intelligence Density" (Trajectory Field Notes).
  - Liu et al., arXiv:2503.20783.
  - MiniMax-M1, arXiv:2506.13585.

## Related pages

- [[Arjun Kumar - The Bitter Lesson for Agent Memory]]
- [[Alpha Signal - The Hidden Memory Tax in AI Agents]]
- [[Databricks AI Research - MemCurrent Persistent Memory for Production Agents]]
- [[@nizzyabi - I Reverse-Engineered Instinct - Here's the Whole Machine]]
- [[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]]
- [[Thinking Machines - Taming Reward Seeking in Inkling 2 Small and Mini]]
- [[Group Relative Policy Optimization]]
- [[LLM-as-a-Judge]]
- [[Synthetic Data Flywheel]]
- [[Persistent Wiki]]
