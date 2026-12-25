---
title: "Stanford Builds Acumen to Turn Coding Agents Into Self-Improving Instruction Writers"
source: "https://alphasignal.ai/paper/stanford-builds-acumen-to-turn-coding-agents-into-self-improving-instruction"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-22
created: 2026-12-25
description: "Acumen, a Stanford open-source framework, iteratively optimizes agent skill files, raising decoupler held-out success from 54% to 93% across seven models."
tags:
  - "clippings"
---
**2 of 3 free Pro articles left.** Pro has no limit. [Upgrade](https://alphasignal.ai/pricing)

[NVIDIA AI](https://alphasignal.ai/company/nvidiaai)

![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/91e32b60-6461-4956-7488-82c86d2bba00/w1440)

Set AI source

Copy page

[Paper](https://arxiv.org/html/2612.27552v1?utm_source=alphasignal) [Repo](https://github.com/scverse/acumen?utm_source=alphasignal)

## Takeaways

- acumen is an open-source framework for iteratively optimizing package-specific agent skills ([GitHub](https://github.com/scverse/acumen?utm_source=alphasignal)).
- Skills drafted from source alone gave no significant gain; load rate stuck near 45%.
- Fable-optimized skills lifted mean test success from 54% to 93% across seven Anthropic and OpenAI models.
- Astra as meta-agent only reached 62%, tied to less package execution during first-epoch drafting.
- Wiki-style long-term memory added cost but no measurable improvement in this setting.
- A full optimization run costs roughly $200 to $440, dominated by agent evaluations rather than skill writing.

Coding agents such as [Claude](https://alphasignal.ai/company/claudeai) Code and Codex can learn package-specific workflows from Markdown instructions stored in `SKILL.md` files, sometimes alongside reference material. Researchers from Stanford, Helmholtz Munich, and the scverse project built [Acumen](https://github.com/scverse/acumen?utm_source=alphasignal) to measure whether agents load those instructions and whether the instructions improve task completion.

The team evaluated Acumen with decoupler, a Python package for identifying biological pathways and regulators associated with omics measurements. According to the [paper](https://arxiv.org/html/2612.27552v1?utm_source=alphasignal), skills generated from the codebase with one prompt produced no significant gain over the no-skill baseline. Skills iteratively optimized by Claude Fable 5.1 raised mean exact-match success on held-out tasks from 54% to 93% across seven [Anthropic](https://alphasignal.ai/company/anthropicai) and [OpenAI](https://alphasignal.ai/company/openai) models. Mean skill loading rose from 45% to 85%, while mean execution cost per evaluated task remained unchanged.

## Why useful skills go unread

Agent skills use progressive disclosure: an agent initially sees a one-line description, then decides whether to open the full `SKILL.md`. Acumen tracks two distinct failure modes. An agent may skip a relevant skill because its description fails to match the task, or it may load the file and still fail because the instructions omit a required workflow step.

With one-shot skill generation, drafts authored by Fable loaded in 45% of runs on average, while Astra-authored drafts loaded in 46%. Claude Haiku 4.5 loaded those files in only 4% to 14% of runs. The drafts also failed on the two hardest workflow tasks after loading because lists of relevant API functions did not specify the required order of preprocessing operations.

![Pareto plot comparing unoptimized skills with the no-skill baseline](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/6ff24169-f034-49f6-30c6-a56d0ddb3500/public)

Unoptimized skill drafts delivered little improvement over the no-skill baseline.

## Acumen closes the loop with test runs

Acumen divides curated task instances into training, validation, and test splits. Each split exercises the same underlying workflow with different inputs, allowing the framework to refine instructions without exposing the final evaluation cases.

1. A panel of coding agents runs the training tasks in a sandbox.
2. A separate meta-agent examines the transcripts, drafts a skill, and revises it after subsequent runs.
3. Each revision is tested on the validation split.
4. Optimization stops after two revision cycles with gains of five percentage points or less, after validation reaches 100%, or after ten cycles.
5. The best validated skill runs once against the held-out test split.

Each agent run records whether the skill loaded, whether the final answer matched the expected string exactly, and how much the run cost. Exact matching treats formatting or textual differences as failures, even when an answer may be semantically similar.

The evaluation panel included Claude Haiku 4.5, Sonnet 5.5, Opus 5.5, Fable 5.1, GPT-6 Luna, GPT-6.1 Sol, and GPT-6 Astra. Every run was capped at 40 agent turns and $3 to contain unproductive execution loops.

![Pareto plot showing optimized skills improving success across seven agent models](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/a5da5cdf-4525-4461-4dd1-76cd0cbaae00/public)

Fable-authored optimized skills improved held-out success across the seven-model panel.

## Better authors probe the package

Across all seven agent models, Fable-authored optimized skills raised mean held-out success from 54% to 93%. Astra-authored optimized skills reached 62%, showing that the model writing the skill strongly affected the result.

The authors link that gap to behavior during the first optimization cycle. Fable executed package code 8.3 times on average, compared with 2.7 executions for Astra, and its skills contained about twice as many distinct API references and parameter names. Directly testing the package gave the meta-agent evidence for correcting incomplete or inaccurate instructions.

A WikiSkill-style memory system, in which separate agents maintained structured notes for each task across revision cycles, produced no statistically significant improvement.

| Skill author | Without wiki | With wiki | Added cost |
| --- | --- | --- | --- |
| Fable 5.1 | 93% | 91% | About $32 per optimization run |
| GPT-6 Astra | 62% | 58% | About $11 per optimization run |

The researchers suggest persistent notes may become useful with larger task collections or weaker meta-agents. For this package and benchmark, the original execution transcripts supplied enough evidence for revision.

## Hundreds upfront, one reusable artifact

A complete optimization run cost approximately $200 to $440. Agent evaluations accounted for 86% to 98% of that total, while the meta-agent cost averaged $3 to $18. Package maintainers therefore incur most of the expense while repeatedly testing candidate skills across the model panel.

After optimization, maintainers can distribute the resulting skill without repeating that process for each user. The `acumen ship` command adds a `<package>-install-skills` console script, which installs the generated skill for users, and opens a pull request containing the packaging changes.

## The benchmark’s boundaries

The study’s design leaves several questions for broader evaluations:

- It covers one scientific Python package.
- It uses exact string matching to grade task completion.
- Each condition has three independent optimization runs.
- Training, validation, and test cases share underlying workflows, so the results measure transfer to new inputs instead of unseen package functionality.

Acumen’s code is available under an [MIT license](https://github.com/scverse/acumen?utm_source=alphasignal). The authors plan to test the approach with additional packages in the [scverse ecosystem](https://www.scverse.org/?utm_source=alphasignal).