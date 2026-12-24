---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-18-yue-skydive-loop
source_title: "Post by @Alezander9 on X"
source_author: "Alexander Yue (@Alezander9)"
source_url: "https://x.com/Alezander9/status/2133656429634707813"
tags:
  - source/summary
  - computer-use
  - voice
  - latency
source_ids:
  - src-2026-12-18-yue-skydive-loop
status: active
---

# Alexander Yue - Timing the Skydive Computer Use Loop

## Summary

Yue compares a conventional screenshot-and-reply loop, Skydive and a public-API reconstruction. The
ranking changes with the event that starts the clock. The end-to-end timings do not isolate time
spent waiting for an observation or establish how the service works internally.

## Key claims

- Typed instruction to click: the author reports 0.56–0.62 seconds for the reconstruction, 0.78 for
  Skydive and 2.9–3.5 for the conventional loop.
- For a target appearing on screen the ranking changes: 0.64–0.82 seconds for the reconstruction, 0.54
  for Skydive and 1.3–1.6 for the conventional loop.
- When Yue asked Skydive to click A and then corrected the instruction to B, it clicked A first in
  all 15 trials. This tests one spoken correction, not how often the system acts prematurely in general.

## Why it matters

The starting event is part of a latency measurement. Time from a completed typed request cannot
substitute for reaction to a new visual event or to a speaker changing their mind.

## Tensions / open questions

One user’s timing study. The server-side queue and persistent model are inferences from telemetry.
Replies question the timing and frame-selection details; there is no controlled tail-latency study.

## Affected pages

- [[Computer Use Agents]]
- [[Real-Time Voice AI]]
- [[OpenAI]]

## Raw capture

- [[knowledge-base/raw/sources/Post by @Alezander9 on X]]

## Citations

- Source URL: <https://x.com/Alezander9/status/2133656429634707813>
- Attribution: Alexander Yue (@Alezander9).

## Related pages

- [[Computer Use Agents]]
- [[Real-Time Voice AI]]
- [[OpenAI]]
- [[Thinking Machines - Introducing Inkling Interaction]]
- [[Akruti Acharya - NVIDIA NOCA and Computer Use Authority]]
