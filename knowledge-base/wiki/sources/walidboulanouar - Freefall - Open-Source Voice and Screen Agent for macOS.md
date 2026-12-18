---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-16-walidboulanouar-freefall
source_title: "walidboulanouar/freefall: The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model."
source_author: "walidboulanouar"
source_url: "https://github.com/walidboulanouar/freefall/blob/main/README.md"
tags:
  - source/summary
  - computer-use
  - voice-ai
  - agent-safety
  - open-source
source_ids:
  - src-2026-12-16-walidboulanouar-freefall
status: active
---

# Freefall: Open-Source Voice and Screen Agent for macOS

## Summary

Freefall is an MIT-licensed voice and screen agent for macOS, published as a GitHub README. It
"works with any model", including OpenAI, Anthropic, Google Gemini, OpenRouter or a local model. It
"streams your screen and your voice, starts acting while you are still talking, and hands quick
judgments to a fast decision model so the big model only plans." It is positioned as "The #1
open-source alternative to OpenAI Skydive". That is a self-description, not a measured ranking.

The README is useful mainly for its architecture and its documented safety design. A big planner
model writes one command per line. A fast typed decision model answers bounded yes/no questions.
Every command passes a safety gate before an executor acts, either through Accessibility or the real
pointer. The README says where performance claims are single runs or previews.

## Key claims

### Architecture and modes

- Planner, decider, gate and executor. "Bounded questions (is this speech for me, is the step done,
  is this action risky, is the plan stale) go to a typed decision backend": OpenAI Decisions,
  structured output from any provider, TypeSafe, or an offline heuristic.
- Decider options are `openai:gpt-6-luna`, `structured:<provider>`, `jev` (TypeSafe, also via
  OpenRouter as `typesafe/jev-1.14`), `nemotron` and `local`. `nemotron` is NVIDIA Nemotron 3.5
  Decision 8B, text only, where "the safety gate keeps its offline check as a floor".
- "On one screenshot, five typed judgments took 736 ms on the OpenAI Decisions API versus 2,619 ms to
  first text on the Responses API (single run, not a benchmark)."
- There are four modes:
  - **Dry-run** "Posts nothing".
  - **Background** is the app default. It acts in the target app "through Accessibility", and the
    pointer "never moves".
  - **Drive** uses the real mouse and keyboard and must be allowed in Settings.
  - **Guide** "Never clicks or types: the app refuses every acting command in this mode."
- Instant commands such as "scroll down" or "next tab" run "in about a millisecond with no model
  call", through the same gate.
- `#N` element targeting lets the model act on a numbered accessibility element. "The app checks the
  element again right before acting and refuses if it changed."
- There is an optional Dexter-1 0.8B pointer lane (Steelman Labs, Apache 2.0). "On an M1 Pro (MLX) a
  step takes about 0.95 s; a 4090-class GPU is built for about 0.13 s."
- It runs on macOS 14+ on Apple silicon. v0.2.0 adds Windows (unsigned MSI) and Linux (AppImage)
  previews.

### Safety and privacy

- It "Asks only before what you cannot undo": sending, deleting, "purchases and payments" and
  "entering credentials". "Everything else runs without a prompt. Settings > Safety turns
  confirmations off entirely."
- Confirmations appear as a countdown pill ("Press Search in 30 seconds", with Cancel and Now).
- "Esc twice" within one second stops everything. In Drive and Dry-run, touching the mouse or
  keyboard interrupts the agent.
- Per-app notes are scoped to one app and "never turn confirmations off".
- It never reads password field values. Private mode captures one app only and "never falls back to
  sharing your whole display".
- "No telemetry". However, the whole screen (by default), voice and app text go to the chosen
  providers. `--stt whisper-local` sends audio only to a loopback address.
- An MCP server runs over stdio, or over HTTP on `127.0.0.1` with a bearer token. "Anyone with the
  token can use the same brain and see screen images."

### Maturity

- "Background mode is tested end to end against `FixtureApp`", a small test app in the package.
- Live mode streams about 1 frame a second and "is a preview". "The OpenAI Realtime backend has not
  been run against the live API yet."
- Its comparison table lists OpenAI Skydive as closed, at "ChatGPT Pro, from $100 a month", and
  HeyClicky at "Free tier, $20 and $100 plans". Freefall is "Free, you pay your model usage".

## Why it matters

Freefall is a detailed open design for [[Computer Use Agents]] on the desktop. It separates the
planner from a typed decider, which puts [[Typed Probabilistic Decision Models]] in the role their
proponents describe: a fast specialist answering bounded questions inside a larger agent, with an
offline floor when the decider is weak. It also gives
[[Agent Security and Governance]] a concrete list of controls for an agent that sees the whole screen
and hears the room. These are irreversibility-scoped confirmations, a double-Esc kill switch,
re-checking an element before acting, and per-app scoping. Prompt injection from screen content is
not discussed. For [[Real-Time Voice AI]], it is another case of voice as the front end to a general
tool-using agent. That pattern also appears in
[[Paul Kinlan - My Voice Harness Is My New Operating System]].

## Tensions / open questions

- **Confirmations can be disabled globally.** A single setting turns them off entirely, and
  irreversible actions then run unprompted. The countdown pill suggests a timed default, but the
  README does not say whether the action runs when the countdown ends.
- **"No telemetry" is not "no data leaves".** By default the whole screen goes to third-party model
  providers. Only local models or Private mode reduce that.
- **Untrusted screen content.** The planner reads whatever is on screen. The gate checks action types
  (send, delete, pay), but the README does not describe defences against instructions embedded in
  pages or messages.
- **Thin evaluation.** The end-to-end test is one fixture app. The decider latency comparison is
  "single run, not a benchmark", and Live mode with real models is "still being measured".
- **Self-positioning.** "#1 open-source alternative" is the author's claim, and the comparison table
  is written by the project.
- **Metadata gap.** The capture has no author or publication date.

## Affected pages

- [[Computer Use Agents]]
- [[Typed Probabilistic Decision Models]]
- [[Agent Security and Governance]]
- [[Real-Time Voice AI]]

## Raw capture

- [[knowledge-base/raw/sources/walidboulanouarfreefall The 1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model]]

## Citations

- Canonical URL: <https://github.com/walidboulanouar/freefall/blob/main/README.md>.
- GitHub README for the `walidboulanouar/freefall` repository (v0.2.0 per its FAQ). The capture has
  no author or published fields. The author is given as the repository owner. The date in the source
  ID is the capture date (December 16, 2026), which is also when the capture was first added to this
  vault's repository.
- An install command in the capture is omitted here.

## Related pages

- [[Computer Use Agents]]
- [[Typed Probabilistic Decision Models]]
- [[Agent Security and Governance]]
- [[Real-Time Voice AI]]
- [[TypeSafe AI]]
- [[NVIDIA]]
- [[OpenAI]]
- [[Paul Kinlan - My Voice Harness Is My New Operating System]]
