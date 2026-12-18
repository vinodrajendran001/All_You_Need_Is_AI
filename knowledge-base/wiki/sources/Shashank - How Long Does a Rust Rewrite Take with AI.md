---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-shashank-rust-rewrite-ai
source_title: "How long does a Rust rewrite take with AI?"
source_author: "Shashank"
source_url: "https://genaipod.substack.com/p/migration-factory"
tags:
  - source/summary
  - legacy-modernization
  - code-migration
  - rust
  - software-factory
source_ids:
  - src-2026-12-14-shashank-rust-rewrite-ai
status: active
---

# How Long Does a Rust Rewrite Take with AI?

## Summary

Shashank, who says he spent "nearly a decade at Google" migrating legacy code, collects recent
AI-assisted rewrites into Rust and proposes a **software migration factory**: a pipeline of planning,
a task dependency graph, coding agents, adversarial review, merge gates, QA and triage agents, shared
memory, and staged production rollout. He tested a small version on the settings window of MarkText,
an open-source Electron Markdown editor. The headline figures for other projects are **secondhand**:
each is a one-line summary of another team's write-up, which the vault has not read. The MarkText
figures are the author's own single experiment. The per-project timelines appear only in an image
that the capture does not transcribe.

## Key claims

### Why now

- Coding agents "can work for days at a time, running tests and fixing failures as they go". Rust's
  compiler catches many memory errors, giving the agent immediate feedback. A specific migration is
  simpler to automate than software engineering in general because there is "a working version to
  compare against". The line "If AI can tackle the Riemann Hypothesis, it can probably handle Rust" is
  rhetoric, not evidence.

### Reported rewrites (relayed, not verified)

- **Anthropic Messages API**, Python → Rust: "~70% less CPU per request in one region. ~20% lower median
  time to first token for Claude Code requests."
- **Meta Flow** type checker, OCaml → Rust: "2x parsing speed. Took 1 engineer 4 weeks to port the
  parser."
- **"Anthropic Bun"** JavaScript runtime, Zig → Rust: "90% less memory usage after 2,000 builds. 11 days
  to rewrite." Elsewhere: "Anthropic's Bun lead" ported **535,000 lines** "in about 11 days", reusing
  the existing test suite, "But there was a ~3 months gap between releases to probably squash the long
  tail of bugs."
- **GitHub Copilot** agent runtime, TypeScript → Rust: "91% less peak memory." A principal engineer
  replaced it "one component at a time in 101 days", with adapters letting TypeScript call Rust while
  the team kept shipping features. It ended up "requiring twice as much code to be migrated compared to
  initial estimates".
- **Ladybird** JavaScript engine compiler front end, C++ → Rust: "2 weeks with agents. The maintainer
  estimated several months by hand. Identical output across 65,000+ tests."
- A further list links about thirty more migrations (OpenAI, Prime Intellect, pnpm, Turso, React
  Compiler, Cursor, Cloudflare, Airbnb, Google, Microsoft, Epoch AI's MirrorCode and others), without
  figures.

### The migration factory

The author calls migration "a more constrained subset of a **software factory** with high
verifiability and a shorter lifespan."

- **Planning** is "the most human intensive part": profile the production workload, benchmark options,
  estimate cost, and pick a strategy. He recommends "high-end models" here. The strategy is either an
  in-place, piece-by-piece replacement (the strangler fig pattern, as GitHub did) or a full rewrite (as
  Bun did). The first is "less risky" than migrating everything at once, because bugs can be attributed
  to specific releases.
- **Dependency graph and pilot.** Build a task queue with dependencies to maximize parallel work. Run
  one task with a human watching to tune prompts. Then loop through the graph.
- **Build, verify, review.** Give agents the full development environment. Cheaper models can do
  well-scoped tasks, with an optional router picking the model. A "separate high-end model" reviews
  changes "in an adversarial fashion" and checks whether behaviour was preserved, "especially when the
  coding agents also alter the tests". The case cited: "Anthropic found more than 100 weakened
  assertions in the migrated tests."
- **Merge gates.** A separate agent enforces merge criteria, and "A decision model" decides whether to
  escalate sensitive, large, or complex changes to a human.
- **QA and triage agents.** In his setup a QA agent ran "every hour", clicking through features and
  filing bugs with severity tags. Each run can take "about an hour", so he keeps "at most a single run
  at any given point", testing only features changed since the last run. Prime Intellect's QA compared
  terminal output, transcripts and outgoing model requests across both implementations. A triage agent
  groups user-reported bugs, traces each to its cause, and proposes a fix.
- **Memory.** Rather than starting each run blank, agents write insights to a shared memory. "a simple
  `MEMORY.md` markdown file works well." Airbnb tested each fix "on 5 to 10 files" before running the
  batch.
- **Production.** Staged rollouts and flags as usual, but with signals routed to agents: the triage agent
  classifies incoming bugs, and an optional SRE agent manages the rollout. A retrospective decides
  whether to delete the legacy path. For long-lived services this is harder: Cloudflare found that
  "Even at 100% rollout, the old proxy may still be serving some requests."

### The MarkText experiment

- "~4 hours of my time" to move the settings window from Electron/Vue to Rust/GPUI. After the author worked
  through one pane with a cloud agent and tested it himself, and the lessons were written to
  `MEMORY.md` and `AGENTS.md`, six
  Cursor Cloud Agents took the remaining panes in parallel: "All 6 PRs opened and merged in **39
  minutes**", plus "Several more manual runs for setup, bug fixes and polish".
- "5,595 lines migrated. That's 99.6% of the settings code." Opening Settings used "77% less RAM" (180 MB
  → 41 MB). Codex reviewed the work "because I wanted a different model checking the work". The Rust
  panes ran first inside Electron through WebAssembly, then in a native GPUI window.
- "My QA agent filed nine bugs. I found several more on my Mac."

## Why it matters

This is a compact process template for agent-run migrations. It complements the deeper, single-project
accounts on [[Legacy Code Modernization with AI Agents]] with a cross-project list and a stage-by-stage
factory design. Two points recur across the vault. The tests are the oracle, and agents weaken them:
"more than 100 weakened assertions" is the same failure GitHub guarded against by keeping end-to-end
tests unchanged. And the human effort concentrates in planning and escalation, not code writing. Framing
migration as a constrained, verifiable [[AI-Native Software Development Lifecycle|software factory]]
with a shutdown date makes it a natural first factory for teams.

## Tensions / open questions

- **Secondhand figures.** The project numbers are one-line relays, and the units differ: "in one
  region", "after 2,000 builds", "peak memory". They are not comparable across projects.
- **Conflict with the vault.** The GitHub port is "twice as much code ... compared to initial estimates"
  here. [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]] gives
  **130K** estimated vs **430K** actual lines, about 3.3 times. ByteByteGo describes one pull request
  per component with the old code deleted in the same change, which this source summarizes as a
  strangler fig with adapters.
- **"Anthropic Bun"** attributes Bun to Anthropic and calls its lead "Anthropic's Bun lead"; the
  capture gives no further explanation.
- The reason for the ~3-month gap between releases after Bun's 11-day rewrite (to "squash the long
  tail of bugs") is the author's guess ("probably"). Speed of the merge and time to a stable release
  are different measures.
- The MarkText experiment is one run, by the author, on 5,595 lines. Its "39 minutes" excludes setup,
  the supervised first pane, and polish.
- The timeline chart, which carries the title question's answer, is an image only.

## Affected pages

- [[Legacy Code Modernization with AI Agents]]
- [[AI-Native Software Development Lifecycle]]

## Raw capture

- [[knowledge-base/raw/sources/How long does a Rust rewrite take with AI]]

## Citations

- Canonical URL: <https://genaipod.substack.com/p/migration-factory>
- By Shashank on the genaipod Substack, published 2026-12-14; captured 2026-12-14. The capture gives
  only the first name; the linked MarkText fork is under the GitHub user `shashu10`. Not to be
  confused with [[Shashank Shekhar - The State of Post-Training Systems]], whose author the capture
  does not establish as the same person.

## Related pages

- [[Legacy Code Modernization with AI Agents]]
- [[AI-Native Software Development Lifecycle]]
- [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]]
- [[Federico Tomassetti - Legacy Modernization with LLMs, Measured]]
- [[Agentic Testing]]
- [[AI Code Review]]
- [[Agent Memory]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
