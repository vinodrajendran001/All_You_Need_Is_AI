---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-22-chen-kay-chatgpt-intelligent-ui
source_title: "How we built Intelligent UI in ChatGPT"
source_author: "Andrew Chen and Ethan Kay (OpenAI)"
source_url: "https://openai.com/index/how-we-built-intelligent-ui/"
tags:
  - source/summary
  - generative-ui
  - chatgpt
  - streaming
  - sandboxing
source_ids:
  - src-2026-12-22-chen-kay-chatgpt-intelligent-ui
status: active
---

# Andrew Chen and Ethan Kay - How We Built Intelligent UI in ChatGPT

## Summary

OpenAI engineers Chen and Kay explain why ChatGPT moved beyond text, fixed answer cards and full HTML
pages toward a response that can become interactive while the model is still composing it. Their
engineering account follows a response from familiar source syntax through a streaming compiler,
isolated client runtime and native renderers, with examples of the design trade-offs and first-party
performance measurements.

## Key claims

- Fixed cards were economical but awkward for requests such as comparing two forecasts side by side.
  Full HTML required more generation and mobile WebViews, so the team combined Markdown, JavaScript and
  JSX-like primitives with built-in visual defaults, retaining inline HTML for exceptional cases.
- The server compiles a response into JavaScript incrementally. It supplies implicit closing tags and
  can launch an image search as soon as the corresponding tag is complete, inserting the result later
  while generation continues.
- A control’s logic can arrive just before the control rather than at the end of the answer. The client
  reconciler preserves component identity and local state across program revisions so a user’s slider
  change survives the next streamed update.
- Model-authored logic runs in a sandbox that sends UI changes and limited action requests to the host
  instead of receiving direct network privileges. On mobile, native views implement platform
  interactions such as gestures and navigation.
- OpenAI says early load tests more than doubled server CPU use on every workload tested. After parallel
  profiling with Codex and engineering changes, it reports a low single-digit percentage of additional
  CPU use at launch.

## Why it matters

Time to the first usable control differs from time to the first visible text or the final token.
Preserving an action taken against a partial answer makes streaming a state-management problem as well
as a rendering problem.

## Tensions / open questions

The account does not publish the load-test mix, independent containment results, a stable component API
or a cross-session storage contract. It does not validate every implementation detail inferred from
prior web observations. The byline appears at the end of the capture; no publication date is given.

## Affected pages

- [[Generative User Interface]]
- [[LLM-Native Extensible Software]]
- [[OpenAI]]
- [[Agent Security and Governance]]

## Raw capture

- [[knowledge-base/raw/sources/How we built Intelligent UI in ChatGPT]]

## Citations

- Source URL: <https://openai.com/index/how-we-built-intelligent-ui/>
- Attribution: Andrew Chen and Ethan Kay (OpenAI).

## Related pages

- [[Generative User Interface]]
- [[LLM-Native Extensible Software]]
- [[OpenAI]]
- [[Agent Security and Governance]]
- [[Georgios Konstantopoulos - The Dawn of Liquid Software]]
- [[dmtrKovalenko - fframes]]
