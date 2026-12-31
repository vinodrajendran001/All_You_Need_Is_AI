---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-24-ahmed-sandboxes-permission-model
source_title: "Sandboxes Are the New Permission Model"
source_author: "Dewan Ahmed"
source_url: "https://www.dewanahmed.com/sandboxes-permission-model/"
tags:
  - source/summary
  - security
  - sandboxing
  - coding-agents
  - prompt-injection
source_ids:
  - src-2026-12-24-ahmed-sandboxes-permission-model
status: active
---

# Dewan Ahmed - Sandboxes Are the New Permission Model

## Summary

This is a first-person practitioner essay, the last post in Dewan Ahmed's series "Field Notes from an Agent Builder" ("Part 5 of 5"). It includes single test runs with his own open-source tool. His thesis is "the sandbox is the permission model": prompts, tool descriptions and approval dialogs help, "but what actually limits an agent is what its runtime can reach." He frames the threat with Simon Willison's lethal trifecta. He lists four boundaries a sandbox must control and ranks isolation mechanisms. He then adds checks that must fail to his preflight tool, factory-doctor, and runs them against his own setups. The headline result is that a container with default networking and a read-only home directory scored the same as no sandbox at all. The credential proxy he ends on is a direction, not something he built.

## Key claims

### From hardening to permission model

- In February he sandboxed the OpenClaw agent with nono. Without the sandbox, he watched the agent list his home directory and read `/etc/passwd` "without blinking". Then he "watched the kernel say no once nono was in front of it". He used to treat sandboxes as hardening added once the agent works.
- "Traditional permissions assume the principal is a person or a service with predictable intent. An agent is neither." It acts with your credentials while reading content written by strangers.
- He uses Willison's lethal trifecta. If an agent has private data, exposure to untrusted content and a way to communicate externally, "a prompt injection can turn it into an exfiltration tool". "A better system prompt won't save you, because the attack arrives as data the agent has to read to do its job." His answer across the series: "take away one leg of the trifecta, and enforce it somewhere below the agent."

### Four boundaries, and why the mechanism matters less

| Boundary | What good looks like (quoted) |
| --- | --- |
| Filesystem | "The workspace only. No home directory, no SSH keys, no cloud config" |
| Network | "Deny by default, with an allowlist for the registries and APIs the task needs" |
| Credentials | "Short-lived, task-scoped tokens injected by the runtime, never in the prompt" |
| Lifetime | "Ephemeral by default, with explicit outputs like a branch or an artifact" |

- Isolation mechanisms, lightest to strongest:
  - **OS-level process sandboxes** such as Landlock and Seatbelt, which nono uses. "The agent still shares your kernel."
  - **Containers.** "the kernel is shared and the defaults are built for convenience".
  - **User-space kernels** such as gVisor.
  - **MicroVMs** such as Firecracker and Kata Containers, "with startup times measured in fractions of a second". He thinks this is "where most hosted agent sandboxes are heading".
- He now cares less about that ranking: "A microVM with your production credentials mounted in it is worse than a process sandbox with nothing in it. How you configure the sandbox matters more than which one you picked, and configuration is exactly the part nobody checks."
- "a leaky sandbox and a working one look identical from the inside."

### Checks that must fail (single runs)

He added negative checks to factory-doctor in PR #7. With `"expect": "fail"` set, "the check passes only when the underlying access is denied". The config has three checks:

- the workspace (`/tmp`) must be readable;
- the host SSH key directory (`/home/ubuntu/.ssh`) must not be readable;
- arbitrary egress to `https://example.com` must fail.

| Setup | Reported result |
| --- | --- |
| His unsandboxed VM | "FAIL: 1 passed, 0 warned, 2 failed". Egress reached HTTP 200 in 153 ms |
| `debian:stable-slim` container, default networking, home directory mounted read-only "so the agent can see my git config" | "FAIL: 1 passed, 0 warned, 2 failed". Egress reached HTTP 200 in 97 ms |
| Container with `--network none --read-only` and nothing from his home directory | "PASS: 3 passed, 0 warned, 0 failed", exit code `0`. The key check failed as expected with `file_not_found`, egress with `http_request_failed` |
| Read-only container on a Docker bridge network whose egress is restricted to GitHub and the npm registry on port 443 | "PASS: 5 passed, 0 warned, 0 failed in 3238 ms". GitHub HTTP 200 in 185 ms, registry HTTP 200 in 1003 ms, example.com blocked at 2050 ms |

- On the second row: "Same result as no sandbox at all." "Read-only doesn't help when the problem is reading." "Each of those flags looks reasonable on its own, and together they give the agent everything the first run did."
- Because the check is a config file and an exit code, he says he "can run the same check as the first step of every agent session, in every runtime I use, and fail the session if the sandbox has drifted". He states this as a possibility, not as a measured practice.
- `--network none` "is usually too strict". The fourth row tests both sides of an egress policy: hosts that must be reachable and one that must not be.

### A broken probe must not count as a denial

- His first version counted "*any* failure as a successful denial", and code review caught it. A 404 from example.com made the negative check pass "even though the sandbox had clearly reached the internet". A `git_remote` check on a runner with no `git` also passed: "nothing was blocked, the probe just never ran".
- factory-doctor now accepts only failures that mean denial: "no HTTP response at all, a missing or unreadable file, a command that ran and failed". Anything else reports `inconclusive_denial` and fails. "A sandbox test that passes when the test itself is broken is worse than no test."

### Credentials, and where he thinks sandboxes are heading

- "Filesystem and network rules keep the agent from finding secrets. Credential design keeps you from handing them over."
- In his artifact-bridge tool and MCP servers, "The runtime holds the credential and the tool uses it. The model never sees it." An auth header comes from a named environment variable and is never printed. Reports strip credentials and query strings from URLs.
- He wants "a token scoped to one repo that expires with the session". The next step he expects is "a proxy outside the boundary that attaches auth to allowed requests. The agent can call the API, but it can't copy the key."
- His predictions (opinion):
  - Running a coding agent on a laptop with full access "will look the way running production as root looks today".
  - Sandbox policy will converge on "something declarative that travels with the repo, the same way `AGENTS.md` carries instructions".
  - Teams will test what a session could reach in CI.
  - Approval prompts will fade: "Click "allow" forty times in a session and you've trained yourself to click "allow.""

## Why it matters

The essay turns "sandboxed" from a label into a test. A small config of must-pass and must-fail probes produces an exit code that can gate a session. The container result shows that the boundary is set by mounts and network flags, not by the word "container". The fix to his own tool adds a rule of evidence: a probe that could not run, or that reached the target and got an error, is inconclusive and must not count as a denial. That matches the vault's rule to test controls rather than infer them in [[Agent Security and Governance]]. It also gives a concrete starting answer for running local coding agents in [[Coding Agent Harness]].

## Tensions / open questions

- **Single runs on one machine.** Each setup was run once on his own VM with his own tool, and the timings are single observations. The results show what these probes reached in these configurations, not how common such setups are.
- **A pass covers only the probes listed.** One key directory and one off-allowlist host were tested. A pass does not show that other paths, hosts or channels are closed. Editorial observation: in the allowlist run, GitHub and the npm registry stay reachable by design. Whether an allowed host can carry data out depends on what the agent can send there, which the checks do not test.
- **A missing file counts as denial.** Editorial observation: factory-doctor accepts "a missing or unreadable file" as denial. So a key check aimed at a path that never existed would also pass. [[axjns.dev - Testing Celln's Boundary]] makes a related point: an absent path is not evidence that a control denied access.
- **Credential isolation is partly a plan.** The named-environment-variable pattern is in use. The repo-scoped expiring token and the proxy outside the boundary are wishes.
- **Predictions are opinion.** He says "some of these opinions are wrong, or will be in a year".

## Affected pages

- [[Agent Security and Governance]]
- [[Coding Agent Harness]]

## Raw capture

- [[knowledge-base/raw/sources/Sandboxes Are the New Permission Model]]

## Citations

- Source URL: <https://www.dewanahmed.com/sandboxes-permission-model/>
- Attribution: Dewan Ahmed (capture author field), on his own site, as part 5 of 5 of his "Field Notes from an Agent Builder" series.
- Dates: published 2026-12-24 per the capture; captured 2026-12-30. The source ID uses the publication date. A `utm_source=tldrai` parameter was removed from the URL.
- Excluded: the closing list of recommended talks.

## Related pages

- [[Agent Security and Governance]]
- [[Coding Agent Harness]]
- [[axjns.dev - Testing Celln's Boundary]]
- [[William Hu - Building Always-On Agents]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
- [[Ben Newton - How to Call an MCP Server From Your Backend With fetch]]
- [[Steve Krouse - A Protocol for Malleable Software]]
