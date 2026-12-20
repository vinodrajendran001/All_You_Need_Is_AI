---
title: "The Dawn of Liquid Software"
source: "https://www.paradigm.xyz/writing/liquid-software?utm_source=tldrnewsletter"
author:
  - "[[Georgios Konstantopoulos]]"
published: 2026-12-17
created: 2026-12-20
description: "When AI makes writing and rewriting code nearly free, software stops being static and becomes liquid software. The question is what stays frozen and what stays fluid."
tags:
  - "clippings"
---
When AI makes writing and rewriting code nearly free, software stops being static and becomes **liquid software**. Instead of organizing a fixed codebase, you spend your time deciding what stays frozen and what stays fluid. In [Effective Swarm Riding for Engineers](https://www.paradigm.xyz/writing/swarms), I wrote about how to operate agent swarms at scale. This post is about what software looks like once you do.

You can't make everything liquid. Software splits into a dynamic layer of weights and agents continuously rewriting code inside a **solid world** of constraints that keep it safe. Most people see this first in liquid UI, where a design system holds a changing interface together. Below the UI, I think the same split is much more interesting: shared code libraries shift to **solid property libraries**, and static deployments turn into self-rewriting **JIT services**.

## Liquid UI

The first place most people see this is the UI: keep a design system solid at the core and let agents modify the interface at runtime. Moddable software has been around for decades, from the Bloomberg Terminal to plugin-heavy apps, but building and maintaining extension layers was always enough work that most teams didn't bother. Agents change that by letting users prompt updates in place, [especially in personal apps](https://x.com/patrickc/status/2116636967517798672).

You see the same constraint even when non-engineers [build live with agents](https://x.com/trq212/status/2132260490281885932). Open-ended prompting drifts fast unless you give the model concrete anchors: visual references, clickable prototypes, and clear language for what you want. A design system just turns those anchors into code the agent can reuse.

![The Dawn of Liquid Software — Figure 1 (01-liquid-ui)](https://images.ctfassets.net/vb2n37v5ldjn/7jMhr6jZidFbRKRW6Ru4TJ/24ddd6cb8b250cde9d0f0fe6980e6082/01-liquid-ui.png?fm=avif&q=70&w=4000)

The Dawn of Liquid Software — Figure 1 (01-liquid-ui)

I don't know if mainstream products will turn into chatboxes that mold themselves around each user. Most people want to think and do less, and they'll happily pay to outsource UX to an expert. Either way, liquid UI is a good preview of the pattern that matters further down the stack: keep the core rules solid so everything built on top of them can stay fluid.

## What stays liquid?

If you give an agent no limits, it will try to reward hack its way out. An example from our day to day is agents climbing coverage metrics without finding real bugs. To make liquid software work, most of your effort goes into the solid world around it: specs, invariants, evaluators you can't game, sandboxes, and proxies.

Our agent-driven fuzzers work this way. The executor, corpus, and checks stay frozen, while an agent watches the run and rewrites only the input generator. When coverage stalls, it swaps a new generator onto the live workers and rolls back if it does worse.

![The Dawn of Liquid Software — Figure 2 (02-solid-world-fuzzer)](https://images.ctfassets.net/vb2n37v5ldjn/4EeONcxdLmdCwIyVMzLICl/6d0cd4ae88179d58cd904552c78c7291/02-solid-world-fuzzer.png?fm=avif&q=70&w=4000)

The Dawn of Liquid Software — Figure 2 (02-solid-world-fuzzer)

## From code libraries to solid properties

In the swarms post, I argued for rewriting your dependencies. For decades, open source promised security through shared, battle-tested libraries, but one bug in a [widely shared library](https://x.com/jarredsumner/status/2118089731481477243) still creates correlated risk across the entire ecosystem. Rewriting them pushes client diversity to its limit: every stack is unique, whole bug classes disappear when you move from C to Rust or recursion to iteration, and optimization becomes a full-stack problem instead of tuning behind frozen library boundaries.

I don't think every team will maintain its own HTTP client or cryptography stack forever. As formal verification gets cheaper, what we share shifts from high-level code libraries, built to lower human *cognitive overhead*, to low-level **solid property libraries**, built to lower the *token overhead of writing secure software*. Think conservation of supply, constant-time execution, wire-protocol conformance, memory bounds, and lock-free concurrency. Above those verified building blocks, agents synthesize custom glue for your exact workload and hardware.

![The Dawn of Liquid Software — Figure 3 (03-software-progression)](https://images.ctfassets.net/vb2n37v5ldjn/548Tp0RgmtBnm8NBrdmqNW/63c3ebee1a963b08d8683d1b4a9dd0f6/03-software-progression.png?fm=avif&q=70&w=4000)

The Dawn of Liquid Software — Figure 3 (03-software-progression)

You don't have to write those specs from scratch either. Models are already good at reading a known-good reference codebase, extracting an executable spec of what it was meant to do, and differentially checking every step as you migrate into a rewritten stack. The harder problem is the classic one in formal verification: who verifies the specs? A prover only checks what you give it, so a missing clause in a shared property library becomes a new correlated blind spot that agents will optimize straight into. Keeping the trusted computing base small and making sure the formal spec matches what you actually meant stays on humans.

## JIT services and the solid perimeter

Take this split from the repo to runtime and you get a **JIT service**. Put a solid proxy at the edge that splits live traffic between a pinned incumbent binary and an isolated candidate build written by an agent. A diff oracle and property verifier compare outputs, check every invariant, and measure latency. When a candidate beats the incumbent without breaking an invariant, the proxy gradually shifts traffic over, from shadow mirror to canary to full cutover. If it faults or regresses, users stay on the incumbent and the failure trace goes back to the agent to fix.

![The Dawn of Liquid Software — Figure 4 (04-jit-service)](https://images.ctfassets.net/vb2n37v5ldjn/2fFoRLhqnvsFvUZo8elrqa/0cf3f62d05917948fd2555cd1758a6f0/04-jit-service.png?fm=avif&q=70&w=4000)

The Dawn of Liquid Software — Figure 4 (04-jit-service)

The thing to be mindful of is that even though you can replace your code, your database state still needs to be stable, or migrated across your rewrites. Don't underestimate that effort, even in the age of LLMs!

At that point deployment isn't a manual event anymore, and the LLM is basically the last compiler. As base models get better, the agent stops being the bottleneck and most of your engineering leverage moves to the perimeter: evaluators that can't be gamed, isolated execution, and hard boundaries around secrets and external side effects. You spend less time reviewing diffs and more time hardening the environment the agent runs in.

## Conclusion

I think open source is going to shift from sharing code to sharing specs, proofs, and conformance suites. Most of the interesting engineering work from here is cheap verification, spec tooling, and continuous security for codebases that keep rewriting themselves.

Push this all the way down the stack and you start to see what a **Liquid Operating System** could look like: a minimal solid kernel at the bottom, with [everything above it synthesized and self-healed on the fly](https://x.com/superalesha/status/2127470584405565897).

Swarm riding is how you operate agents. Liquid software inside solid worlds is what you build with them.

There's a lot left to figure out here. If you're working on this, please reach out: [georgios@paradigm.xyz](mailto:georgios@paradigm.xyz).