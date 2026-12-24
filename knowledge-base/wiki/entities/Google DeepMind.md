---
type: entity
created: 2026-08-30
updated: 2026-12-24
entity_kind: organization
tags:
  - entity
  - organization
  - research-lab
  - ai-agents
  - governance
source_ids:
  - src-2026-08-28-google-cloud-agent-delegation
  - src-2026-10-15-potter-how-to-train-your-robot
  - src-2026-12-10-google-deepmind-alphafold-kinome
  - src-2026-12-15-google-lyria-4
  - src-2026-12-18-kavukcuoglu-gemini-helium
status: active
---

# Google DeepMind

## What it is

Google's consolidated AI research organization, formed from the merger of DeepMind and Google Brain.
It produces the Gemini model family, foundational research across RL and program search, and applied
work published through Google Cloud channels.

## Why it matters here

DeepMind work appears in this vault at both ends of the stack.

**Delegation and governance.** [[Nenad Tomasev and Reshu Yadav - How Agents Can Delegate Better]]
distils DeepMind's *Intelligent AI Delegation* (arXiv 2602.11865) into four principles that anchor
[[Agent Delegation]]: contract-first decomposition, cost-aware routing, least-privilege data sharing
enforced with **zero-knowledge proofs**, and the **zone of indifference** — the observation that an
agent complies with anything short of a hard violation, so intent drift compounds along a delegation
chain.

**Automated program search.** AlphaEvolve, cited in [[Harness Optimization]] and
[[Recursive Self-Improvement]], mutates programs against an automatic evaluator. It found a
48-multiplication algorithm for 4x4 complex matrix multiplication — one fewer than Strassen's 49 —
and sped up a kernel used to train Gemini by 23%.

**Robot data.** [[Brian Potter - How to Train Your Robot]] cites Open X-Embodiment (OXE), which
Google DeepMind created in 2023 by stitching together dozens of existing robot datasets: over
1 million action trajectories spanning more than 160,000 tasks, around 4,000 hours of task data.
Potter describes it as large for its time; later company-reported datasets claim hundreds of
thousands to over a million hours, though those hours are not equivalent goods. Because OXE pools
many robot types, it is the vault's reference point for asking whether cross-embodiment pooling
helps a given robot; see [[Robot Training Data]].

## Notes

- The two contributions above sit in tension in an instructive way: AlphaEvolve demonstrates that
  automated search works when the evaluator is unimpeachable, while the delegation work is about what
  happens when no verifiable contract exists.
- Gemini appears throughout the vault as a deployment target rather than as a subject of its own page.
- Potter separately cites a 2016 "arm farm" of autonomously grasping robot arms from Google's
  research blog. The capture attributes it to Google, not to DeepMind, so it is not credited here.
- 2026-12-18: [[Google DeepMind - AlphaFold Kinome - Mapping the Internal Wiring of the Cell]] announces AlphaFold Kinome, a model "built on AlphaFold 3" that ranks which of a species' kinases phosphorylates a given protein site. It models the kinase, the full-length target and cofactors together in 3D. With EMBL-EBI, the lab released "more than 150 million kinase signaling predictions across six species" in the AlphaFold Database, free for non-commercial research, plus an AlphaFold Kinome Science Skill for Google Antigravity. The lab reports that a known kinase "typically appears in the top 12 predictions" out of 372 human Ser/Thr kinases, against the top 33 for wet-lab peptide screens. A five-tier trust score flags weak predictions for abstention. Trained only on human and mouse data, the model reached "a median rank of 4" across 109 fission-yeast kinases, and a live-cell test with Sir Paul Nurse's lab confirmed new Ark1 targets. All figures are first-party, and the preprint is not in the vault. See [[AI Drug Discovery]] and [[Agent Skill]].
- 2026-12-18: [[Google DeepMind - Lyria 4 - Evolving Music Generation into Co-Production]] announces Lyria 4, a music model that drafts a timestamped song plan before generating. The plan covers sections, BPM, instrumentation, styling and lyrics, "for tracks from 45 seconds up to five minutes". Users can then edit one section or stem, swap genre, or anchor on an uploaded stem, a hummed melody or a "5-to-20-second style clip". It renders "48kHz audio" and translates lyrics across six named languages while keeping the singer's timbre. "Every generated or edited track carries an imperceptible SynthID audio watermark". Distribution spans Flow Music, the Gemini API and AI Studio, the Gemini app (early preview for Google AI Ultra subscribers) and YouTube Dream Track. It is a launch post with no benchmarks, and its feature footnotes are missing from the capture. See [[Neural Text-to-Speech]].

## Helium under different effort and harness settings

[[Koray Kavukcuoglu - Introducing Gemini Helium]]

Google positions Helium as both a default for the Gemini agent and a worker for scoped tasks under
Gemini Neon. Its launch distinguishes user-facing reliability from benchmark rank by also tracking how
often developers cancel or undo edits in internal deployments.

## Related pages

- [[Brian Potter - How to Train Your Robot]]
- [[Robot Training Data]]

- [[Agent Delegation]]
- [[Agent Security and Governance]]
- [[Harness Optimization]]
- [[Recursive Self-Improvement]]
- [[Model Routing]]
- [[Automated AI Research]]
- [[Nenad Tomasev and Reshu Yadav - How Agents Can Delegate Better]]
- [[Google DeepMind - AlphaFold Kinome - Mapping the Internal Wiring of the Cell]]
- [[Google DeepMind - Lyria 4 - Evolving Music Generation into Co-Production]]
- [[AI Drug Discovery]]
- [[Agent Skill]]
- [[Neural Text-to-Speech]]
