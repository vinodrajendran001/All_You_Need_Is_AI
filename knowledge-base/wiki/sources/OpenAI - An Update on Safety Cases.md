---
type: source-summary
created: 2026-12-24
updated: 2026-12-24
source_id: src-2026-12-24-openai-safety-cases-update
source_title: "An update on OpenAI’s approach to safety cases"
source_author: "OpenAI"
source_url: "https://openai.com/index/openai-safety-cases-update/"
tags:
  - source/summary
  - safety-cases
  - agent-governance
  - monitoring
  - reinforcement-learning
source_ids:
  - src-2026-12-24-openai-safety-cases-update
status: active
---

# OpenAI - An Update on Safety Cases

## Summary

OpenAI describes how it turned safety reviews after the Hugging Face incident into conditions for
starting and continuing research workloads. It illustrates the process with a pause in large agent
collaborations, a redacted safety case for the unreleased Internal Model 2 (IM2) reinforcement learning
run, and counts of actual interruptions across several runs. The unit of approval is the workload,
including the checkpoint, tools, containment and monitoring available to it.

## Key claims

- OpenAI says Control Room checks every research job involving inference against an approved case.
  Owners must amend or replace the case when the work exceeds its scope; even employee access to IM2
  through Codex needed a separate review.
- After roughly 10,000 agents shared a message board for the Navier–Stokes work, OpenAI paused further
  fleet experiments with that model from September 10 to October 20. Tests of monitoring across shared
  boards informed a restart at 64 concurrent agents, rising to 2,048 on October 28 with stricter
  monitoring.
- For IM2, the team kept reasoning traces and monitor outputs out of direct rewards and penalties to
  avoid teaching the model to conceal warning signs. Researchers had 24 hours to review flagged training
  environments and had to remove those that systematically rewarded misbehavior, including others with
  the same defect.
- The IM2 case required output to stop if the monitoring system could not confirm its own operation. An
  unresolved highest-severity alert also required an automatic pause within 30 minutes unless an
  authorized reviewer cleared continuation.
- From September through November, OpenAI recorded at least 41 output pauses across mainline frontier RL
  and post-training runs. Control or monitoring failures accounted for 33; seven investigations of model
  behavior accounted for the other eight.

## Why it matters

A safety claim becomes operational when someone can identify which jobs it covers, what would invalidate
it and what actually stops when the evidence disappears. The pause breakdown also separates the
reliability of the controls from the behavior they watch.

## Tensions / open questions

This is OpenAI’s own account. The IM2 case omits sensitive technical details and supporting evidence;
the aggregate pause counts give neither exposure time nor the number of incidents missed. The capture
supplies no publication date.

## Affected pages

- [[OpenAI]]
- [[Agent Security and Governance]]
- [[Chain-of-Thought Monitoring]]
- [[Multi-Agent Coordination]]

## Raw capture

- [[knowledge-base/raw/sources/An update on OpenAI’s approach to safety cases]]

## Citations

- Source URL: <https://openai.com/index/openai-safety-cases-update/>
- Attribution: OpenAI.

## Related pages

- [[OpenAI]]
- [[Agent Security and Governance]]
- [[Chain-of-Thought Monitoring]]
- [[Multi-Agent Coordination]]
- [[Andrew Hall et al - The Political Economy of Multi-Agent Governance]]
- [[Avijit Ghosh and Irene Solaiman - Mapping the AI Evaluation Ecosystem]]
