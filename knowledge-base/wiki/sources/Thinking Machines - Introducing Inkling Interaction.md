---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-20-thinking-machines-inkling-interaction
source_title: "Introducing Inkling Interaction"
source_author: "Thinking Machines Lab"
source_url: "https://thinkingmachines.ai/news/inkling-interaction/"
tags:
  - source/summary
  - real-time-voice
  - multimodal-models
  - agent-delegation
  - inference
source_ids:
  - src-2026-12-20-thinking-machines-inkling-interaction
status: active
---

# Thinking Machines - Introducing Inkling Interaction

## Summary

Thinking Machines presents Inkling Interaction as a full-duplex voice, video and screen model that can
keep a conversation going while it manages several tasks. The release describes training for timing as
well as content, parallel decoding and live session handoffs. Partner demos and a mix of external and
in-house benchmark results illustrate the distinction between the standalone model and a system that can
delegate to a reasoning backend.

## Key claims

- The Inkling 2 variant has about 410B total and 11.6B active parameters. Moving from 20 Hz to 10 Hz
  audio leaves two tokens in each direction per 200 ms frame; the lab says the same token budget then
  accommodates roughly 1.5 times as much audio.
- The lab expanded full-duplex data to 400B tokens and separated losses for what to say and when to say
  it. Post-training targets context-sensitive timing, including silence, and errors such as reacting
  before an event could have been observed.
- A single token can start a branch sharing the conversation prefix by reference. The branch writes a
  tool call or starts a longer backend session, and its result rejoins the live stream without requiring
  the speaking and listening loop to wait.
- For long conversations, a separate model compacts history while the live session continues. A
  replacement session processes frames that arrived in the meantime over successive rounds, then takes
  over once it catches up.
- With an in-house Inkling 2 backend at medium reasoning effort, reported τ-Banking scores rose from
  12.4 standalone to 34.0 and τ-Voice 2.0 from 78.9 to 88.4, while τ-Entity fell from 57.0 to 55.5.
  Artificial Analysis measured roughly half a second to first audio on clear Big Bench Audio questions.

## Why it matters

A system can speak quickly yet start useful work late, or stay responsive while losing dependencies
across calls. Evaluating timing, delegation and final task correctness separately makes those
differences visible.

## Tensions / open questions

The playground uses Inkling 2 Small at low effort, not the benchmark backend, and samples video at one
frame per second. The lab reports missed motion, misread text, late tool starts and, in standalone mode,
difficulty with long chains of dependent calls. Playground sessions are recorded and may be reviewed; the clinical demo used synthetic
data. No publication date appears in the capture.

## Affected pages

- [[Thinking Machines]]
- [[Real-Time Voice AI]]
- [[Agent Delegation]]
- [[LLM Inference]]

## Raw capture

- [[knowledge-base/raw/sources/Introducing Inkling Interaction]]

## Citations

- Source URL: <https://thinkingmachines.ai/news/inkling-interaction/>
- Attribution: Thinking Machines Lab.

## Related pages

- [[Thinking Machines]]
- [[Real-Time Voice AI]]
- [[Agent Delegation]]
- [[LLM Inference]]
- [[Alexander Yue - Timing the Skydive Computer Use Loop]]
