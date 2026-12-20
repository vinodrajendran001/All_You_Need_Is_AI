---
title: "Choose the right topology for AI agents"
source: "https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents?utm_source=substack&utm_medium=email"
author:
  - "[[Drake Williams]]"
  - "[[Maya Wang]]"
published: 2026-12-11
created: 2026-12-20
description: "Architect a secure, high-performance GKE environment for autonomous AI agents using Agent Substrate and the Agent Executor (AX)."
tags:
  - "clippings"
---
AI infrastructure

## How to choose the right architecture for your AI agents

##### Drake Williams

Product Manager

##### Maya Wang

Staff Software Engineer

##### Try Gemini today

The front door to AI in the workplace

[Try now](https://enterprise.gemini.google.com/signup/gemini_team)

For almost every team, moving AI agents from prototypes to production workloads exposes the same operational headaches: You need repeatable environments with the right repos and tools ready to go. You need a way to run untrusted code without putting sensitive API keys inside the sandbox, as well as guardrails so unattended loops cannot burn through tokens or spend budgets. Finally, you need an independent way to verify that an agent actually finished the job.

Solving those problems starts with how you place an agent's reasoning loop relative to the sandbox executing its tools, and how multiple agents hand off work across trust boundaries.

Teams leveraging [Google’s open infrastructure for autonomous agents](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf), such as [Agent Substrate](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate) and [Agent Executor (AX)](https://github.com/google/ax), can build a single secure and performant Kubernetes platform that supports all their different agentic use cases. In this blog post, we look at the various patterns you can use, and the pros and cons of each for various workloads, and how to begin implementing them using Agent Substrate and AX.

### The agent’s “brains” and “hands”

Every agent has two parts. The **brain** is the reasoning loop and planner that calls a model and picks the next step. The **hands** are the sandboxes — such as gVisor or microVM-backed containers — holding the shell, repository files, compilers, and tools needed to execute work and return results.

Where you run the brain relative to the hands shapes how you protect credentials and the reasoning loop, how many sandboxes a single agent can drive, and how you pause idle work to save compute. In practice, production workloads on Google Kubernetes Engine (GKE) use one of three topologies:

- **Co-located.** The brain and hands run together inside one sandbox.
- **Decoupled.** The brain runs outside the sandbox and drives one or more isolated sandboxes for tool execution.
- **Multi-agent.** Separate brains with distinct permissions pass work and workspace state across trust boundaries.

The first two topologies cover single-agent execution. The third covers multi-agent workflows where one agent should not hold every permission, such as a coding agent handing off its changes to an independent verifier. Let’s take a look at each of these topologies.

### Co-located: brain and hands in one sandbox

In the co-located topology, the reasoning loop and tools run together inside one stateful sandbox, attached to a prepared workspace that holds the necessary context and dependencies. One sandbox maps to one agent.

This approach brings three clear benefits. First, it keeps latency low for tool-heavy workloads. A coding agent that runs thousands of file reads, searches, and builds per turn talks to the local filesystem rather than paying a network round-trip on every step. Second, it simplifies packaging and onboarding. Teams can run an existing CLI agent harness as a single container image without splitting its loop from its tools, and start from a pre-warmed workspace snapshot so every run gets the same repo and dependencies in seconds. Third, it fits private VPC or air-gapped clusters cleanly because both reasoning and execution stay inside one network perimeter.

Choosing the co-located topology doesn't necessarily mean compromising on security or wasting compute. Many teams keep sensitive credentials outside the sandbox by injecting model API keys and tokens at the egress gateway on approved outbound HTTPS calls. Agent Substrate and AX support this natively by verifying each sandbox's cryptographic workload identity outside the container, keeping raw secrets out of container environment variables and filesystems. Using Agent Substrate's checkpoint and suspend primitives, you can persist an idle sandbox's workspace state to storage, release its compute, and restore it when work resumes.

### Decoupled: brain outside the sandbox

In the decoupled topology, the reasoning loop runs outside the tool sandbox in a separate trusted boundary, and one brain can drive one or more isolated sandboxes from the same prepared workspace snapshot. While many cases run the brain and hands within the same cluster, this topology also supports an external brain running outside your cluster, such as a managed agent service driving sandboxes on your GKE cluster.

Teams choose the decoupled topology whenever untrusted tool execution must stay separate from the planner loop, runtime guardrails, and model keys, or when pairing a managed agent service with self-hosted sandboxes in their own VPC.

Depending on where the brain runs and what your network allows, the brain and sandbox can connect in two ways:

- **Brain connects into the sandbox.** The sandbox blocks all outbound network access to help prevent untrusted code from exfiltrating data, and the brain initiates connections into the sandbox to wake it and run tools. This works well when both live inside the same GKE cluster or private VPC.
- **Sandbox connects out to the brain.** The sandbox exposes no inbound ports. Instead, it opens an outbound connection strictly to the brain while egress policy blocks all other destinations. This works well when an external brain, such as a managed agent service, cannot reach private sandboxes through your cluster firewall.

In both setups, the brain controls when to suspend an idle sandbox and when to resume it for the next step.

![https://storage.googleapis.com/gweb-cloudblog-publish/images/1\_c8qyE3g.max-1400x1400.png](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_c8qyE3g.max-1400x1400.png)

Figure 1: Single-agent execution topologies. The co-located topology runs brain and hands inside one sandbox behind a host-enforced egress gateway. The decoupled topology keeps the brain and model keys outside the sandbox while driving isolated hands in Kubernetes.

### Multi-agent handoff: separate brains across trust boundaries

The multi-agent topology covers distinct agent brains collaborating across separate trust boundaries, each with its own identity, permissions, budget, and audit trail.

Teams use multi-agent topologies for two types of boundaries. Least-privilege separation of duties prevents a prompt-injected coder agent from approving its own pull request by handing off its work to an independent verifier running with separate credentials in a different sandbox. Similarly, a user-facing agent holding non-exportable personal credentials (such as a user OAuth token) can stay inside a trusted boundary while delegating code execution to a shared cluster that never receives those credentials.

Multi-agent handoff never shares live TCP sockets or process memory across boundaries. Co-located sandboxes hand off across a clean disk boundary after the first sandbox suspends or exits. Decoupled brains hand off over a brokered control-plane protocol, such as Model Context Protocol (MCP), Agent2Agent (A2A) protocol, or a Task API, paired with immutable copy-on-write workspace snapshots so the verifier inspects frozen state.

![https://storage.googleapis.com/gweb-cloudblog-publish/images/2\_4tKLJ7t.max-1400x1400.png](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_4tKLJ7t.max-1400x1400.png)

Figure 2: Multi-agent handoff topology. Distinct Coder and Verifier agents keep separate credentials and hand off work through a control-plane broker paired with a clean disk boundary or immutable copy-on-write workspace snapshot, without sharing live sockets or memory.

### Choose the right topology for your workload

Match the topology to local data gravity, control-loop isolation, and separation-of-duties needs.  

| **Dimension** | **Co-located** | **Decoupled** | **Multi-agent handoff** |
| --- | --- | --- | --- |
| **When to pick it** | High local file gravity, monolithic harnesses, air-gapped clusters | High-risk untrusted code, 1:N parallel sandboxes, or external managed brains driving VPC sandboxes | Multi-stage workflows needing separation of duties |
| **Loop placement** | Inside the sandbox | Outside the sandbox in the same cluster or an external service | Separate loops across trust boundaries |
| **Identity and credentials** | 1:1 workload identity; host egress injects keys | 1:N sandboxes; brain holds model keys, host gates egress and injects tool credentials | N distinct agents; per-role credentials and audit trails |
| **Suspend and handoff** | Caller- or agent-initiated suspend | Brain initiates suspend and resume | Clean disk handoff or brokered A2A/Task API plus snapshot |

### Building the open agentic stack with Agent Substrate and AX

Supporting all three topologies on GKE does not require three separate platforms. Agent Substrate and AX split the problem into two layers that work together on any Kubernetes cluster. Agent Substrate is the sandbox runtime that handles **where and how** an agent runs safely and performantly, while AX defines **what** the agent works on and what files and context it needs.

AX’s [developer preview](https://github.com/google/ax) turns your agents and their context into a portable, declarative environment for any agent harness or container. You declare a Task as the unit of work and a Workspace that packages the context the agent needs such as repos and tools into a reusable warm snapshot. Because those specs stay independent of the underlying cluster, you can test an agent on your laptop and promote the same manifest to GKE. With this foundation, AX’s roadmap now tackles the core agentic capabilities teams otherwise build from scratch such as platform-enforced budgets, verification as a first-class input, and higher level abstractions and tools to handle goal-or swarm-oriented workloads.

![https://storage.googleapis.com/gweb-cloudblog-publish/images/3\_21Hj2LB.max-1400x1400.png](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_21Hj2LB.max-1400x1400.png)

Figure 3: One Kubernetes stack across local development and GKE, with ax promote moving manifests from a laptop to GKE without exporting cluster Secrets.

### Get started

**Go deeper**: Read the Google for Developers blog posts “[Agents are sessions, not requests: size GKE node pools for AI agent sessions](https://developers.googleblog.com/agents-are-sessions-not-requests-size-gke-node-pools-for-ai-agent-sessions/)” and “[Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](https://developers.googleblog.com/en/run-ai-agents-on-kubernetes-with-ax/)” or explore the [always-on-agent reference implementation](https://github.com/agent-substrate/always-on-agent) for a live example of suspendable agents on Agent Substrate.

**Try it:** Run the open-source [AX developer preview](https://github.com/google/ax) and read the [Agent Substrate documentation](https://ate.dev/docs/). Deploy on GKE when you’re ready by following the [Agent Substrate on GKE installation guide](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate) and the [GKE agent workload architecture guide](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-workloads) to match each workload to the right runtime.