---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-30-anomalyco-bloodshot
source_title: "anomalyco/bloodshot: A code-first film studio written in Blood"
source_author: "anomalyco (repository owner)"
source_url: "https://github.com/anomalyco/bloodshot"
tags:
  - source/summary
  - developer-tools
  - rendering
  - video
  - ai-agents
source_ids:
  - src-2026-12-30-anomalyco-bloodshot
status: active
---

# anomalyco - Bloodshot

## Summary

This is the README of a GitHub repository. Every capability below is the project's own description: the
capture contains no benchmarks, render timings or outside evaluation.

Bloodshot calls itself "A code-first film studio written in Blood". Blood is the language its films are
written in (`.blood` files, a pinned "Blood toolchain"). The README links Blood to a repository in the
same `anomalyco` GitHub organization.

- **A film as a program.** Instead of "clicking through five different apps", the author writes the film
  as one program. That program covers 3D modeling, path tracing, simulation, 2D motion graphics,
  compositing, editing and sound mixing.
- **One binary.** The program compiles to "a single ~5 MB native binary".

Two design choices make it relevant to agent work.

- **Deterministic frames.** Every frame renders independently with deterministic output. Any frame can be
  previewed, verified or split across machines, in any order, and "get the same pixels and audio".
- **Built for agents.** The README calls the project "Built for fast iteration and agents". Every frame
  can be checked on the CPU "in milliseconds for clipping, overlaps, and pops before rendering". There
  are also command-line tools to inspect pixels, search the API, measure renders and change typed
  parameters without recompiling.

The README links a filmmaking guide at `skills/bloodshot/SKILL.md` and contributing instructions at
`AGENTS.md`. Neither file is included in the capture.

The project is explicitly early: version `0.1.0`, which "will change a lot, with no backward
compatibility before `1.0`". It targets Blood `0.0.23`.

## Key claims

### One codebase, one binary

The README lists these feature areas:

- **3D modeling and textures.** Lathes, sweeps, lofts, splines, subdivision, and sparse SDF sculpting and
  booleans "up to `1024³`". It bakes 16-bit procedural PBR textures and imports and exports glTF/GLB.
- **Path tracing.** Hardware-accelerated MetalRT on Apple Silicon, "plus headless Linux CPU/WGSL", with
  OpenPBR materials, physical cameras and optional Open Image Denoise.
- **Simulation and effects.** Fluids, cloth, fracture, hair, particles, and character rigging with
  lip-sync visemes.
- **2D motion and compositing.** Kinetic typography, masks, mattes, tracking and custom GPU shaders.
- **Editing and delivery.** A multi-track timeline, with H.264, HEVC, ProRes and EXR export.
- **Sound and mastering.** One beat grid for picture and sound, synthesized foley and music, and
  mastering "to a BS.1770-4 loudness target".

The ~5 MB binary's dependencies differ by platform. On macOS it needs only system frameworks, plus
optional OIDN. On Linux and Windows it uses `wgpu-native`, FFmpeg and system media and font libraries.

Picture and sound share one clock. In the Copper Relay example, "the same beat triggers a sound and fades
the lamp on over 64 ms".

### Determinism and agent-facing checks

- **Same output anywhere.** "every frame renders independently with deterministic output — so you can
  preview, verify, or split any frame across machines in any order and get the same pixels and audio."
- **Checks before rendering.** CPU checks for clipping, overlaps and pops run "in milliseconds", before
  any render.
- **Inspection tools.**
  - `--pick` inspects any pixel.
  - `catalog` searches the API.
  - `measure` and `qa` measure renders.
  - `--set` adjusts typed parameters "without recompiling".
- **Example.** The README re-renders a Celadon still with `--set glaze=0.4 --set key_width=4.8`.

### Examples and installation

- **Celadon.** "a 193-line 3D path-traced study of a turned ceramic cup with depth of field, live `--set`
  parameters, and GLB export". The build renders a single 1080p frame, and a separate command renders
  "the full 2-second 1080p60 film".
- **Copper Relay.** "a minimal 2.5-second 2D-and-audio starter".
- **Platforms.** Standalone command-line builds exist for macOS arm64 and Linux x86_64. Windows x64 is
  experimental and must be built from source. The pinned Blood toolchain installs for `macos-arm64`,
  `linux-x86_64` and `linux-arm64`.
- **Install routes.** Installation is through a `curl … | sh` script, Homebrew or the AUR. According to
  the README, the script verifies a macOS code signature or a Linux ed25519 signature.
- **Not run.** None of these commands was run for this summary.
- **License.** MIT.

### Documentation lives in a skill folder

Several README links point into the repository's skill folder:

- "Make a film" and the "first-film guide" point to `skills/bloodshot/references/first-film.md`.
- The "Filmmaking guide" is `skills/bloodshot/SKILL.md`.
- One of the two Copper Relay links points to `skills/bloodshot/examples/`. The other points to
  `src/examples/flagship/`.

"Contributing" points to `AGENTS.md`.

The README therefore routes human onboarding through the same directory an agent would load as a skill.
What the skill says, and how agents use it, is not in the capture.

## Why it matters

[[Loop Engineering]] holds that the verifier is the scarce component. That page's Yoko Li material adds
that turning an opaque output into structured code, SVG paths or a scene graph can move a task into a
regime where repair is possible. Bloodshot applies that premise to film:

- the film is source code with typed parameters;
- frames are deterministic and can be rendered independently;
- CPU checks that take "milliseconds" run before the render.

In principle, that gives an agent a fast generate-check-repair loop for video. The README does not show
whether the checks catch the failures that matter most, such as composition, pacing or taste.

For [[Agent Skill]], this is another domain tool that ships its own skill, like the AlphaFold Kinome skill
on that page. Here the skill folder also serves as the user documentation.

The vault already has two programmatic-video sources.

- [[dmtrKovalenko - fframes]] turns human annotations into structured, frame-addressed observations for
  an editing agent.
- [[harry0703 - MoneyPrinterTurbo]] orchestrates scripts, footage, speech and music into short videos.

Bloodshot differs in scope. It puts modeling, simulation, path tracing and audio in one language and one
binary, and the film itself is the source code.

## Tensions / open questions

- **Self-description only.** There are no render times, no quality comparison with existing tools and no
  evidence about how well agents use it.
- **What "milliseconds" covers.** The figure applies to the pre-render checks, not to rendering. The
  README gives no path-tracing render times.
- **Scope of determinism.** The README promises "the same pixels and audio" across machines. It does not
  say whether this holds across rendering backends (MetalRT versus Linux CPU/WGSL) or with optional
  denoising enabled.
- **Early stage.** Version `0.1.0` has no backward-compatibility promise, and Windows support is
  experimental.
- **Pipe-to-shell install.** The README says signatures are verified, but the vault cannot check that.
  The command was not run.
- **No agent demonstration.** The README calls the tool "Built for fast iteration and agents" but shows
  no agent making a film. The contents of the skill and of `AGENTS.md` are not captured.

## Affected pages

- [[Agent Skill]]
- [[Loop Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/anomalycobloodshot A code-first film studio written in Blood]]

## Citations

- Source URL: <https://github.com/anomalyco/bloodshot> (the `utm_source` parameter has been removed).
- Attribution: anomalyco (repository owner). The capture has no author field, and the README names no
  individuals. It names its release host as Anomaly Releases (`anoma.ly`).
- Date: no publication date is given. The ID uses the capture's `created` date, 2026-12-30.
- Linked but not captured: `skills/bloodshot/SKILL.md`, `AGENTS.md`, `ARCHITECTURE.md` and the `docs`
  folder. No instructions from the repository were followed, and no install command was run.

## Related pages

- [[Agent Skill]]
- [[Loop Engineering]]
- [[dmtrKovalenko - fframes]]
- [[harry0703 - MoneyPrinterTurbo]]
- [[Coding Agent Harness]]
- [[Agent Frameworks]]
- [[Alpha Signal - Acumen Turns Coding Agents Into Skill Writers]]
