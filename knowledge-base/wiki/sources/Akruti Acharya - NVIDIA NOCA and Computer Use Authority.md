---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-20-acharya-nvidia-noca
source_title: "NVIDIA's Open-Source NOCA Locks Down AI Agents Hitting 88% on OSWorld"
source_author: "Akruti Acharya (AlphaSignal)"
source_url: "https://alphasignal.ai/news/nvidia-s-open-source-noca-locks-down-ai-agents-hitting-88-on-osworld"
tags:
  - source/summary
  - computer-use
  - governance
source_ids:
  - src-2026-12-20-acharya-nvidia-noca
status: active
---

# Akruti Acharya - NVIDIA NOCA and Computer Use Authority

## Summary

Acharya describes NVIDIA’s NOCA research harness. A model proposes a desktop action, but the runtime
decides whether the observation still supports it, whether the approval applies and whether there is
enough evidence to call the task complete.

## Key claims

- Host services keep credentials outside the agent sandbox. Controllers mediate actions on the target,
  which still exposes the permissions of its signed-in account.
- An approval covers an operation, its arguments and a versioned observation. A changed screen
  invalidates the decision. An interrupted action has an unknown outcome until fresh evidence or human
  review resolves it.
- The runtime requires current-run observations for every requirement. With Claude Opus 5.5, NVIDIA
  reports 88.1% full success on OSWorld 1.0 and 76.4% pass on WebArena-Verified, single attempt.

## Why it matters

A desktop action can be appropriate when proposed and wrong when it lands. The identity of the
observation belongs in the approval record.

## Tensions / open questions

Secondary coverage of vendor measurements. The scores are task outcomes, not security rates. The native
runtime provides controls not guaranteed by the controllers alone, and the assessor can misinterpret the
screen.

## Affected pages

- [[Computer Use Agents]]
- [[Agent Security and Governance]]
- [[LLM Application Resilience]]
- [[NVIDIA]]
- [[Alpha Signal]]

## Raw capture

- [[knowledge-base/raw/sources/NVIDIA's Open-Source NOCA Locks Down AI Agents Hitting 88% on OSWorld]]

## Citations

- Source URL: <https://alphasignal.ai/news/nvidia-s-open-source-noca-locks-down-ai-agents-hitting-88-on-osworld>
- Attribution: Akruti Acharya (AlphaSignal).

## Related pages

- [[Computer Use Agents]]
- [[Agent Security and Governance]]
- [[LLM Application Resilience]]
- [[NVIDIA]]
- [[Alpha Signal]]
- [[BitterSecurity - Decepticon Governance and Scope]]
- [[Alexander Yue - Timing the Skydive Computer Use Loop]]
