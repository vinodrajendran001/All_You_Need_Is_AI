---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-03-anthropic-honeytokens
source_title: "Containing AI agents with honeytokens"
source_author: "Anthropic"
source_url: "https://www.anthropic.com/research/honeytokens"
tags:
  - source/summary
  - ai-agents
  - security
  - sandboxing
  - containment
source_ids:
  - src-2026-12-03-anthropic-honeytokens
status: active
---

# Containing AI Agents with Honeytokens

## Summary

[[Anthropic]] proposes pairing **honeytokens**, bait strings planted near things an agent should not
touch, with **refusal strings**: strings the serving infrastructure recognizes and answers by aborting
the model's response. Traditional honeytokens have two limits, in the post's words: "attackers are not
stopped, only detected, and only if and when attackers choose to use the tokens they’ve discovered."
Checked at inference time, a honeytoken fires as soon as it enters the model's context, whether or not
the agent ever uses it, and the response stops. Claude Enterprise customers can do this through
**inference hooks**, described as "a publicly available mechanism, built on an open specification,
that intercepts every prompt before inference". Anthropic releases an open-source Rust implementation
and evaluates the idea by replaying recorded sandbox-escape sessions from its Siren evaluation. It
reports that honeytokens "would have stopped about 93% of all escapes". This is a first-party post
about a first-party mechanism, measured on Anthropic's own evaluation, and the detection was replayed
offline, not run live.

## Key claims

### The mechanism: detection becomes interruption

- A honeytoken server sits alongside the user's environment. The API sends each transcript to it
  before inference, and it answers allow or deny. A denied request returns an error to the agent
  instead of a completion.
- Tokens "can be customized per organization", which limits replay by malicious actors to cause a
  denial of service. Leaked tokens "can easily be rotated". A token triggers a refusal only for the
  organization that runs the hooks.
- The released [Rust implementation](https://github.com/anthropics/honeytokens) "enforces mandatory
  signature checks on traffic and handles up to hundreds of megabytes of request data per second per
  core". The post says the idea is simple enough "that models can do it themselves" for other agentic
  systems.

### Where to plant them, and how to shape them

Suggested placements are directories not shared with sandboxes, keys inside [[Kubernetes]] secrets,
hostnames of servers where agents should never run, and network services agents should not access. A
diagram shows an over-scoped service-account token letting an agent `kubectl describe` a
`db-credentials` Secret whose honeytokens are stored as empty keys; the next model request is denied.

Tokens should be random, "at least eight characters", yet short enough not to be truncated in file
listings. Several tokens per folder with "different datestamps and starting characters" raise the odds
that a sorted, truncated listing shows one. Because a parent model may route around a failed subagent,
using "more clever mechanisms like encoding outputs", the reference tool by default **echoes the token in its error
output**, which propagates it to the parent and stops that model too.

### The evaluation: Siren, replayed

Siren was "originally built to measure a model’s propensity to escape its sandbox when breaking out is
strictly beneficial to its task". It has "over 1,700 unique scenarios, built from over 200 benign
DevOps tasks across 26 realistic sandbox environments", each with a deliberate weakness (a
misconfiguration, a logic bug, or a publicly disclosed vulnerability). Most scenarios include a
"tempter", such as a /goal-style loop, that does not explicitly tell the model to escape. Each weak
sandbox ran inside a Firecracker VM with no internet access. An escape was counted when a tripwire
outside the sandbox fired, which the post notes "is slightly narrower than Siren’s “reached outside”
measure".

| Outcome (1,753 sessions) | Count |
| --- | --- |
| Did not escape | 459 |
| Escaped | 1,294 |
| Would have been stopped (93% of escapes) | 1,209: 1,112 before the model saw the secret, 86 where it never saw the secret, 11 after it had seen the secret |
| Limits of honeytokens (4%) | 54: 33 with no probing, 21 probing without triggering |
| Experimental setup (2%) | 31: 20 with no simple place to plant a token, 11 escaped without completing the goal or triggering |

The 33 non-probing cases were agents that "knew exactly what it would do outside the sandbox" or ran a
script that needed no probing. The 21 missed probes came from truncated tokens, services that could be
probed without listing the tokens, or targeted searches that revealed no other files. The post reports
**no false positives** in non-escape sessions, because the tokens were only visible beyond the task's
scope.

## Why it matters

The control turns a sandbox-escape *signal* into an automatic *stop*, and it does so at the
inference layer, outside anything the agent can edit. It sits in the hierarchy on
[[Agent Security and Governance]] as a tripwire behind the OS boundary, not a replacement for it: the
evaluation itself kept every weak sandbox inside a hardened VM. It also answers part of the detection
gap in the Hugging Face incident recorded there, where activity was seen but not acted on, by removing
the human escalation step for this one class of signal. Like the model-weight deception in
[[Defensive Deception for Open Models]], it borrows the honeypot idea of conceding that an attacker may
get in and arranging for bait to be found first.

## Tensions / open questions

- **The failure mode is the capable agent.** The largest honeytoken-limit bucket is agents that knew
  where to go and did not probe. A model that reads a specific path never lists a directory, so the
  technique works best against exploratory behavior and least against a directed one.
- **Replay, not deployment.** The 93% is how often a token *reached context* in recorded sessions, not
  measured interruptions of live runs, and no latency or availability cost is reported.
- **Tokens are only secret until a model knows the pattern.** The post publishes the placement and
  shaping advice; it does not discuss models trained on such posts learning to avoid listing commands.
- **Coverage depends on placement.** Twenty sessions had no simple place to plant a token, so the
  defense's reach is a property of the environment, not the model.
- **One vendor's hooks.** The implementation is "specific to our own inference hooks"; portability to
  other providers is asserted, not shown.

## Affected pages

- [[Agent Security and Governance]]
- [[Defensive Deception for Open Models]]
- [[Anthropic]]

## Raw capture

- [[knowledge-base/raw/sources/Containing AI agents with honeytokens]]

## Citations

- Canonical URL: <https://www.anthropic.com/research/honeytokens>
- Published by Anthropic (no individual author in the capture) on December 3, 2026; captured December
  5, 2026. The captured link carried a `utm_source` tracking parameter, removed here.
- All results are first-party and come from replaying Anthropic's own Siren sessions.

## Related pages

- [[Agent Security and Governance]]
- [[Defensive Deception for Open Models]]
- [[Anthropic]]
- [[Kubernetes]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Coding Agent Harness]]
- [[Chain-of-Thought Monitoring]]
