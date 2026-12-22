---
title: "NVIDIA's Open-Source NOCA Locks Down AI Agents Hitting 88% on OSWorld"
source: "https://alphasignal.ai/news/nvidia-s-open-source-noca-locks-down-ai-agents-hitting-88-on-osworld?utm_campaign=ecbd198db214f42e&utm_source=newsletter"
author:
  - "[[Akruti Acharya]]"
published: 2026-12-20
created: 2026-12-22
description: "NVIDIA's open-source NOCA harness enforces agent security outside the model, with sandboxed runs, exact-call approvals and 88.1% on OSWorld 1.0."
tags:
  - "clippings"
---
Set AI source

Copy page

[Repo, Full Access](https://alphasignal.ai/auth/signin?returnTo=%2Fnews%2Fnvidia-s-open-source-noca-locks-down-ai-agents-hitting-88-on-osworld%3Futm_campaign%3Decbd198db214f42e%26utm_source%3Dnewsletter)

## Takeaways

- NVIDIA open-sourced [NOCA](https://github.com/NVIDIA/NOCA?utm_source=alphasignal), a research harness that enforces security around computer-use agents from outside the model.
- Five controls: authority separation, observation-bound actions, reconciliation over replay, exact-call approvals, evidence-gated completion.
- Agent runs in an [OpenShell](https://github.com/NVIDIA/OpenShell?utm_source=alphasignal) sandbox that never sees host credentials like API keys or SSH logins.
- Hits 88.1% on OSWorld 1.0 and 76.4% on WebArena-Verified with Claude Opus 5.5, single attempt.
- Honest limits: agent still inherits the target account's permissions; controls only apply in native runtime.
- Full details in the [research blog](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope?utm_source=alphasignal) and [white paper](https://github.com/NVIDIA/NOCA/blob/main/whitepaper/noca-whitepaper-preview.pdf?utm_source=alphasignal).

NVIDIA has released the open-source NVIDIA-Labs Open Computer Agent, available in the [NOCA repository](https://github.com/NVIDIA/NOCA?utm_source=alphasignal). The research framework places security enforcement in deterministic code around the model, where explicit checks control credentials, access, actions, approvals, and task completion. This design aims to contain prompt injection and execution errors when agents operate browsers, desktop applications, and terminals with a user’s authority.

## Authority moves into the harness

Computer-use agents operate graphical interfaces much as people do, allowing them to work with legacy applications, internal tools, websites, and other software without custom API integrations. That reach also exposes them to malicious instructions embedded in webpages, emails, and documents. Prompt injection can alter a model’s plan, while stale screens, interrupted connections, and repeated actions can produce unintended effects.

NOCA assigns distinct responsibilities to the model and its surrounding harness, as described in NVIDIA’s [security analysis](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope?utm_source=alphasignal). Models propose plans, actions, and completion claims. Code outside the model’s control decides which resources are reachable, whether an action remains valid, and whether the available evidence supports completion. The security model therefore treats model output as untrusted input.

## Four components divide the trust

![Diagram showing NOCA's sandbox, host services, controllers, and task runtime](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/c2d4641e-1a5e-4cc9-0cea-d2c2b606a500/public)

NOCA separates agent execution, credentials, target control, and task validation.

NOCA divides execution across four components so a compromised agent process cannot directly control the entire system:

- **OpenShell sandbox:** Runs the agent while enforcing filesystem, network, and process policies. OpenShell is maintained as a [separate project](https://github.com/NVIDIA/OpenShell?utm_source=alphasignal).
- **Host services:** Retain model keys, SSH credentials, and tool tokens so those secrets never enter the sandbox.
- **Target controllers:** Translate proposals into desktop, browser, or terminal operations and expose the target state needed for validation.
- **Task runtime:** Validates proposals, records actions, manages approvals and interruptions, and accepts completion only when the evidence meets its requirements.

## Five controls surround each run

1. **Separation of authority.** Host credentials remain outside the sandbox. Even after a sandbox compromise, the agent can reach only its configured network allowlist and the controllers assigned to its target.
2. **Observation-bound actions.** A screen can change between observation and execution, creating a time-of-check/time-of-use race. NOCA assigns each observation an identity and version, which every proposed action must reference. The runtime refuses the action when the current screen no longer matches.
3. **Reconciliation after interruptions.** Retrying an action after a dropped connection could submit a form, payment, or command twice. NOCA records the outcome as uncertain, gathers fresh target observations, and determines whether the action took effect. It requests human review when the target state cannot resolve the uncertainty.
4. **Exact-call approvals.** Human approval applies to a specific operation, its arguments, and the observation reviewed by the approver. A change in target state invalidates that approval before execution resumes.
5. **Evidence-gated completion.** A planner divides the task into typed requirements, and an assessor evaluates each requirement. The runtime accepts completion only when every requirement is satisfied, each claim cites an eligible observation from the current run, and every action has a resolved outcome.

## Benchmark scores under enforcement

NVIDIA reports the following single-attempt results with observation-bound actions and evidence-gated completion enabled. The evaluation used no best-of-N selection, which would run a task repeatedly and retain the strongest result.

NVIDIA-reported NOCA benchmark results

| Benchmark | Model | Reported result |
| --- | --- | --- |
| OSWorld 1.0 | [Claude Opus 5.5](https://alphasignal.ai/company/claudeai) | 88.1% full / 90.8% partial |
| OSWorld 2.1 | Claude Opus 5.5 | 44.4% full / 83.0% partial |
| WebArena-Verified | Claude Opus 5.5 | 76.4% pass |
| MyPCBench | Claude Opus 4.8 | 63.6% perfect |
| WeaveBench | Claude Opus 4.7 | 42.1% pass at ≥0.80 |

Each benchmark defines its own full, partial, pass, and perfect metrics, so percentages should be interpreted within their respective test suites. These results measure task execution under NOCA’s controls. Adversarial robustness requires separate testing against prompt injection, compromised content, credential abuse, and controller failures.

## The security boundary has hard edges

NOCA’s controllers act through a user session, giving the agent access to everything available to that account. A browser allowlist cannot prevent information from leaving through another permitted channel, such as the clipboard or a terminal command. Deployments still need restricted target accounts, operating-system permissions, network controls, and narrowly scoped credentials.

Security guarantees also depend on the native NOCA task runtime. Developers who drive the same controllers through Codex or Lite mode lose exact-call approvals, interruption reconciliation, and evidence-gated completion. The host services, controllers, and runtime form part of the trusted computing base, making vulnerabilities in those components consequential.

Evidence gating provides assurance only within the quality of the assessor and its recorded observations. A cited screenshot can be misleading, an assessor can classify a requirement incorrectly, and malicious content can still influence the model’s plan. The surrounding controls constrain which resulting actions can execute and which resources they can reach.

## A reference stack for agent builders

![Diagram of NOCA's framework for measuring agent behavior and control outcomes](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/460ea4b2-a8d0-4fb1-468b-d6aac3f7d000/public)

NOCA’s measurement framework records agent actions, observations, and control outcomes.

NOCA gives developers and researchers a reference implementation for separating model reasoning from execution authority. It can support comparative agent evaluations under consistent sandbox policies, experiments with approval workflows, and testing of recovery behavior after uncertain actions. Production adoption would require application-specific threat modeling, target hardening, identity scoping, audit retention, monitoring, and adversarial testing.

The [white paper](https://github.com/NVIDIA/NOCA/blob/main/whitepaper/noca-whitepaper-preview.pdf?utm_source=alphasignal) maps controls to the system’s entry points, while the [quickstart guide](https://docs.nvidia.com/noca/docs/quickstart?utm_source=alphasignal) covers an initial run. The underlying design also applies beyond graphical interfaces: models can propose actions while a deterministic policy layer retains credentials, validates current state, and controls effects on persistent or shared systems.