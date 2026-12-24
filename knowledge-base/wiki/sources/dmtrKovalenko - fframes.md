---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-24-dmtrkovalenko-fframes
source_title: "dmtrKovalenko/fframes: programmatic video rendering framework that is actually fast"
source_author: "dmtrKovalenko (repository owner)"
source_url: "https://github.com/dmtrKovalenko/fframes"
tags:
  - source/summary
  - developer-tools
  - rendering
source_ids:
  - src-2026-12-24-dmtrkovalenko-fframes
status: active
---

# dmtrKovalenko - fframes

## Summary

The fframes project describes an agent-assisted editing loop for programmatic video. Its native preview
converts human annotations into structured observations about a particular scene and frame instead of
asking the agent to infer what a comment refers to.

## Key claims

- A submitted review event records the frame, timecode and overlapping scenes. Marks are expressed in
  video coordinates so resizing the preview need not change their meaning.
- Drawings can point to a local annotated image. The event does not itself begin another agent turn, and
  a remote agent cannot assume it can read that local path.
- The preview normally buffers up to four prepared scene trees, but prepares only the frame under the
  pointer when scrubbing. Decode and drawing backends can differ.

## Why it matters

A reviewer can identify an error precisely without describing its location from scratch. The receiver
still needs access to the referenced artifact.

## Tensions / open questions

Project documentation, not an independent performance comparison. The headline speedup lacks a matched
benchmark in this capture. Review comments live in memory unless exported; the rendered video itself
does not carry them.

## Affected pages

- [[Coding Agent Harness]]
- [[Software Performance Engineering]]

## Raw capture

- [[knowledge-base/raw/sources/dmtrKovalenkofframes programmatic video rendering framework that is actually fast]]

## Citations

- Source URL: <https://github.com/dmtrKovalenko/fframes>
- Attribution: dmtrKovalenko (repository owner).

## Related pages

- [[Coding Agent Harness]]
- [[Software Performance Engineering]]
- [[Andrew Chen and Ethan Kay - How We Built Intelligent UI in ChatGPT]]
