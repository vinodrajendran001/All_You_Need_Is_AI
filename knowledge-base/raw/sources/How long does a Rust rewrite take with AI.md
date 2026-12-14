---
title: "How long does a Rust rewrite take with AI?"
source: "https://genaipod.substack.com/p/migration-factory"
author:
  - "[[Shashank]]"
published: 2026-12-14
created: 2026-12-14
description: "Bun merged its rewrite in 11 days. GitHub took 101 days to port the Copilot runtime."
tags:
  - "clippings"
---
Teams at OpenAI, Anthropic, Google, Microsoft, Meta, and Discord have been moving production apps and services to Rust in just a few weeks if not days.

I was a software engineer for nearly a decade at Google. And spent a lot of that time migrating legacy code, switching frameworks, languages, and stacks with several engineers across multiple teams. It was tedious, error prone, and took time away from adding features to our products. I’m glad no one has to do that anymore.

### Why now?

- Coding agents can work for days at a time, running tests and fixing failures as they go.
- Rust catches many memory errors at compile time. The agent gets immediate feedback and can try again. If AI can tackle the Riemann Hypothesis, it can probably handle Rust.
- A specific migration is much simpler to automate than all of software engineering. You already have [a working version to compare against](https://ladybird.org/posts/adopting-rust/).

### AI-assisted Rust rewrites

**[Anthropic Messages API](https://www.anthropic.com/research/migrating-api-to-rust) | Python → Rust**  
~70% less CPU per request in one region. ~20% lower median time to first token for Claude Code requests.

**[Meta Flow](https://medium.com/flow-type/flows-ocaml-to-rust-port-78b95bcf49e9) | Type checker, OCaml → Rust**  
2x parsing speed. Took 1 engineer 4 weeks to port the parser.

**[Anthropic Bun](https://bun.com/blog/bun-in-rust) | JavaScript runtime, Zig → Rust**  
90% less memory usage after 2,000 builds. 11 days to rewrite.

**[GitHub Copilot](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) | Agent runtime, TypeScript → Rust**  
91% less peak memory. One engineer completed migration while the team continued to ship features.

**[Ladybird JavaScript engine](https://ladybird.org/posts/adopting-rust/) | Compiler front end, C++ → Rust**  
2 weeks with agents. The maintainer estimated several months by hand. Identical output across 65,000+ tests.

### Migration reports by project

[Anthropic Messages API](https://www.anthropic.com/research/migrating-api-to-rust) (Python → Rust) · [Meta Flow](https://medium.com/flow-type/flows-ocaml-to-rust-port-78b95bcf49e9) (OCaml → Rust) · [Anthropic Bun](https://bun.com/blog/bun-in-rust) (Zig → Rust) · [GitHub Copilot](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) (TypeScript → Rust) · [Ladybird JavaScript engine](https://ladybird.org/posts/adopting-rust/) (C++ → Rust, front end only) · [OpenAI Habitat](https://openai.com/index/scaling-storage-one-billion-users-part-one/) (Python → Rust) · [Prime Intellect Prime Agent](https://www.primeintellect.ai/blog/prime-agent-rust) (TypeScript → Rust) · [pnpm 12](https://podrocket.logrocket.com/pnpm-11-deep-dive-with-lead-maintainer-zoltan-kochan) (TypeScript → Rust) · [Turso Database](https://turso.tech/blog/what-happens-with-oss-in-the-age-of-ai) (SQLite in C → Rust) · [React Compiler](https://github.com/react/react/pull/36173) (TypeScript → Rust) · [Cursor video renderer](https://cursor.com/blog/scaling-agents) (port to Rust) · [Cap desktop app](https://cap.so/blog/rebuilding-cap-in-gpui) (Tauri → GPUI) · [Anthropic internal CLI](https://claude.com/resources/articles/ai-code-migration) (Python → TypeScript) · [Cursor product UI](https://cursor.com/blog/scaling-agents) (Solid → React) · [Cursor styling systems](https://cursor.com/blog/projects#migrations) (replacement across hundreds of PRs) · [Cloudflare vinext](https://blog.cloudflare.com/vinext/) (Next.js API rebuilt on Vite) · [chardet](https://dan-blanchard.github.io/blog/chardet-rewrite-controversy/) (Python rewrite) · [Amazon Java apps](https://aws.amazon.com/blogs/devops/amazon-q-developer-just-reached-a-260-million-dollar-milestone/) (Java 8/11 → Java 17) · [Microsoft Windows](https://commandline.microsoft.com/agentic-software-engineering-large-scale-code-migration-language-modernization-spec-driven-development/) (added Clang/LLVM support) · [Microsoft service ports](https://commandline.microsoft.com/agentic-software-engineering-large-scale-code-migration-language-modernization-spec-driven-development/) (x86 → Arm) · [Google Ads identifiers](https://arxiv.org/html/2504.09691v1) (32-bit → 64-bit) · [Airbnb frontend tests](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/) (Enzyme → React Testing Library) · [Google Java tests](https://arxiv.org/html/2501.06972v1#S5) (JUnit 3 → JUnit 4) · [Google date and time APIs](https://arxiv.org/html/2501.06972v1#S6) (Joda-Time → java.time) · [Scott Logic coding game](https://blog.scottlogic.com/2026/08/04/ai-migration-techniques.html) (Java → Rust) · [my MarkText settings window](https://github.com/shashu10/marktext/blob/2cfbb240f84082c20dce07059daea72f299a13d4/docs/WRITEUP.md) (Electron/Vue → Rust/GPUI) · [Cursor research preview](https://cursor.com/blog/long-running-agents) (web app → mobile app) · [Microsoft language modernization](https://commandline.microsoft.com/agentic-software-engineering-large-scale-code-migration-language-modernization-spec-driven-development/) (C/C++ → Rust) · [Intel DARPA TRACTOR](https://www.intel.com/content/www/us/en/security/security-practices/blogs/ideas-for-tractor.html) (C → safe Rust) · [Bosch translation experiments](https://arxiv.org/abs/2512.02567) (C → Rust) · [Anthropic cosmology solver](https://www.anthropic.com/research/long-running-claude) (CLASS in C → JAX) · [Epoch AI MirrorCode](https://epoch.ai/MirrorCode) (rebuilds from behavior alone)

## Timelines for rewrites with and without AI

[![Rust migration timelines, with two weeks per circle and the milestone for each project](https://substackcdn.com/image/fetch/$s_!DI-G!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2813a67a-d89f-42c4-bb5c-f9c28548cd0e_1680x2635.png)](https://substackcdn.com/image/fetch/$s_!DI-G!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2813a67a-d89f-42c4-bb5c-f9c28548cd0e_1680x2635.png)

Rust migration timelines, with two weeks per circle and the milestone for each project

## The architecture of a software migration factory

The migration use case is a more constrained subset of a **software factory** with high verifiability and a shorter lifespan. The migration owner needs to justify the benefits with profiling & benchmarks, estimate costs & timelines, and create a migration plan. After some manual setup, the system can mostly be automated with coding agents completing tasks with automated checks. Most of the existing tooling and CI/CD must be repurposed to ensure the migration is working as intended. Additional agents for QA and bug triage will help maintain a high quality bar.

[![Migration and fix tickets enter a shared task queue. Coding agents pull ready tasks, read and update shared memory, and retry failed reviews or CI checks. QA compares both apps before cohort rollout. Regressions return to triage. The old path retires after its callers and fallbacks are gone and the rollback window closes.](https://substackcdn.com/image/fetch/$s_!D96G!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fda935709-9199-4bd5-ae66-7bd032da631b_2400x1260.png)](https://substackcdn.com/image/fetch/$s_!D96G!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fda935709-9199-4bd5-ae66-7bd032da631b_2400x1260.png)

The Software Migration Factory

### Planning

This is the most human intensive part of the migration. A migration owner must [profile the production workload](https://openai.com/index/scaling-storage-one-billion-users-part-one/) to figure out bottlenecks to improve. Then benchmark potential solutions to propose the best option. There are a lot of existing examples above which might be helpful in making this decision. I recommend using high-end models for this planning phase.

#### Migration strategy

Do you migrate everything in one go, in pieces? If it’s a service, you can have two versions running in tandem to ensure it works reliably until you port traffic. If it’s a client app that’s harder but still possible with runtime feature flags. There’s several ways to do this. I’m going to compare two options for app migrations.

**In-place replacement ([Strangler fig pattern](https://en.wikipedia.org/wiki/Strangler_fig_pattern)):** [GitHub](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/)’s Principal engineer replaced the Copilot agent runtime one component at a time in 101 days. Adapters let TypeScript call Rust code. This was an active project while the rest of the team was shipping features while it was being migrated. Eventually requiring twice as much code to be migrated compared to initial estimates. It was still less risky than migrating everything at once since bugs could be attributed to specific releases.

**Full rewrite:** [Anthropic’s Bun lead](https://bun.com/blog/bun-in-rust) ported 535,000 lines from Zig to Rust in about 11 days. They repurposed their existing test suite to ensure the migration was successful. But there was a ~3 months gap between releases to probably squash the long tail of bugs.

#### Dependency graph and pilot

Once you’ve decided on a migration strategy, the agents need a comprehensive plan to follow. A detailed task queue with clear dependencies that will allow parallelization of as many tasks as possible. Map the various interfaces, its callers, shared data, user journeys, etc to help you here.  
  
Finally try migrating one thing with human intervention to find the obvious issues in the system and tweak your prompts. Does it follow your instructions? Does it add experiment flags? Does it use best practices? Does it address comments on PRs and wait for merge requirements?

You can also optimize the agent environment for this specific task, run scripts, adjust the VM resources, create snapshots, etc to make sure new agent runs are faster and take up fewer resources.  
  
After a successful agent run, you can set up a loop that takes the next task in the graph and starts an agent session to complete it.

### Build, verify, review

Agents perform better the more context and feedback they have. Give the agents access to the entire **development environment** with linters, tests, code reviews, and the ability to build, run, and test things end to end. Repurpose as much of the existing legacy environment to the migration goal environment.

After an agent writes code to fix a well scoped task and runs available **CI** checks, I have it document what changed - screenshots, memory, CPU, latency, etc. Here we don’t need the best model. We can also have a router that picks models based on the complexity of the task.

I then have a separate high-end model **review code changes** in an adversarial fashion. Address obvious software design best practices, CVEs, performance, a11y, etc. Check whether the changes preserved the original behavior especially when the coding agents also alter the tests.

> [Anthropic found more than 100 weakened assertions](https://www.anthropic.com/research/migrating-api-to-rust) in the migrated tests.

#### Merge gates

When to merge is a subjective decision. You can put the burden of verifying early or later with QA agents, or end users. I’d suggest verifying as much as feasibly possible.

A separate agent can enforce merge criteria. Routine changes with all passing checks are OK. Changes that are sensitive, large, or complex may need to be flagged. A decision model can take all the inputs from the previous stage to decide whether to escalate to a human.

#### Independent QA and bug triage agents

I had a separate QA agent running every hour doing what a manual QA person would have done in the past. Click around, verify migrated features work correctly and if not, file bugs with severity tags. This is a resource intensive step which needs to spin up a cloud instance, build and run the app end to end, and have an LLM verify the features and can take about an hour. So I try to have at most a single run at any given point. It will pull the git logs and only test the features that changed since the last QA run.

> [Prime Intellect](https://www.primeintellect.ai/blog/prime-agent-rust)’s QA step compared terminal output, session transcripts and outgoing model requests across its TypeScript and Rust implementations.

QA uses standard reporting guidelines: notes unexpected differences, the expected inputs/outputs, and reproduction steps.  
  
The bug triage agent does the converse. Takes a bunch of user reported bugs, groups duplicates, traces the failure to the change that caused it and proposes a fix. The next coding agent run takes the triaged bugs off a stack and uses these comments to fix the code, and increase test coverage to prevent future regressions.

#### Learning & memory

Having every agent run start from a blank state is quite wasteful and burns unnecessary tokens. These agents have access to the entire repo and version control history but parsing that takes time and costs tokens. It’s more efficient to have a learning mechanism for agents doing useful repetitive work to document their insights into a shared memory across similar agents. There are a lot of agent memory frameworks but I’ve found that a simple `MEMORY.md` markdown file works well.

> [Airbnb](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/) grouped similar failures and revised its prompts and scripts. Their team tested each fix on 5 to 10 files before running it on the rest of the batch.

### Production

Have sensible staged rollouts and rollback mechanisms with feature flags as has been done in traditional software development practices. What’s different here is to send all the signals to agents. Particularly the triage agent to record and classify incoming bugs by severity to decide whether to escalate to a human.

Another optional agent here might be an SRE agent that monitors the production health of the software and responds to monitoring and alerts and takes appropriate actions to manage the rollout.

Have some retrospective analysis stage to survey the work that was done, compare the actual results with the expected outcome and decide whether to delete the legacy codepaths and shut down the factory.

For long lived web services this can be harder to handle.

> [Cloudflare](https://blog.cloudflare.com/20-percent-internet-upgrade/) measured how much traffic reached its new proxy and how often that proxy handed requests back to the old one. Even at 100% rollout, the old proxy may still be serving some requests.

## My experiment migrating a simple desktop app

**TL;DR**

- **~4 hours of my time** to move the settings window from Electron/Vue to Rust/GPUI.
- **6 autonomous agents in parallel.** All 6 PRs opened and merged in **39 minutes**. Several more manual runs for setup, bug fixes and polish.
- **5,595 lines migrated.** That’s 99.6% of the settings code.
- **77% less RAM** to open Settings on my Mac (180 MB → 41 MB).

At Google Home we migrated smart displays one piece at a time over several years. I wanted to see how well that would work today with [MarkText](https://github.com/shashu10/marktext/blob/2cfbb240f84082c20dce07059daea72f299a13d4/docs/WRITEUP.md), an open-source Electron Markdown editor.

I worked through [one settings pane](https://github.com/shashu10/marktext/pull/5) with a cloud agent and tested it myself. I wrote down what we learned in [MEMORY.md](https://github.com/shashu10/marktext/pull/6) and updated `AGENTS.md`.

Then I gave the next six panes to Cursor Cloud Agents. I used [Codex for review](https://github.com/shashu10/marktext/pull/9) because I wanted a different model checking the work.

I first ran the Rust panes inside Electron using WebAssembly, then moved the same code into a [native GPUI window](https://github.com/shashu10/marktext/pull/21).

My [QA agent](https://github.com/shashu10/marktext/blob/2cfbb240f84082c20dce07059daea72f299a13d4/docs/migration/QA_RUBRIC.md) filed nine bugs. I found several more on my Mac. I also picked up a few ideas from other teams’ write-ups.

It was still far less painful than doing it all by hand.