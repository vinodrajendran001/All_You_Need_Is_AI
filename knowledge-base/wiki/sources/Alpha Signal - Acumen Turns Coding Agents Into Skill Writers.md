---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-22-alphasignal-acumen-skills
source_title: "Stanford Builds Acumen to Turn Coding Agents Into Self-Improving Instruction Writers"
source_author: "AlphaSignal newsroom"
source_url: "https://alphasignal.ai/paper/stanford-builds-acumen-to-turn-coding-agents-into-self-improving-instruction"
tags:
  - source/summary
  - agent-skills
  - coding-agents
  - optimization
  - evaluation
source_ids:
  - src-2026-12-22-alphasignal-acumen-skills
status: active
---

# Alpha Signal - Acumen Turns Coding Agents Into Skill Writers

## Summary

This is a secondhand report: [[Alpha Signal]]'s newsroom relays a paper about Acumen, an open-source framework for optimizing package-specific agent skills. The paper's authors are the claimants. The article credits "Researchers from Stanford, Helmholtz Munich, and the scverse project"; the headline says only "Stanford". Acumen measures two things separately: whether coding agents load a `SKILL.md` file, and whether the instructions help them finish tasks. It then runs a loop in which a meta-agent rewrites the skill from the transcripts of agent runs. On decoupler, a single scientific Python package, the reported result is large: skills optimized by Claude Fable 5.1 raised mean held-out success "from 54% to 93% across seven Anthropic and OpenAI models". Skills written in one shot gave no significant gain. A wiki-style memory added cost without a significant improvement. The paper was not read for this summary.

## Key claims

### Loading and usefulness fail separately

- Skills use progressive disclosure. An agent first sees "a one-line description, then decides whether to open the full `SKILL.md`".
- Acumen tracks two failure modes. An agent may skip a relevant skill "because its description fails to match the task". Or it may load the skill and "still fail because the instructions omit a required workflow step".
- The test package is decoupler, "a Python package for identifying biological pathways and regulators associated with omics measurements".

### Skills written in one shot

- "skills generated from the codebase with one prompt produced no significant gain over the no-skill baseline".
- One-shot drafts written by Fable "loaded in 45% of runs on average", and drafts written by Astra in 46%. "Claude Haiku 4.5 loaded those files in only 4% to 14% of runs."
- After loading, the drafts still failed the two hardest workflow tasks. Their lists of API functions "did not specify the required order of preprocessing operations".

### The optimization loop

- Curated task instances are split into training, validation and test sets. Each split "exercises the same underlying workflow with different inputs".
- A panel of coding agents runs the training tasks in a sandbox. A separate meta-agent reads the transcripts, drafts a skill, and revises it after later runs. Each revision is tested on the validation split.
- Optimization stops "after two revision cycles with gains of five percentage points or less, after validation reaches 100%, or after ten cycles". The best validated skill then runs once on the held-out test split.
- Each run records whether the skill loaded, whether the answer matched exactly, and the cost. "Exact matching treats formatting or textual differences as failures, even when an answer may be semantically similar."
- The panel is Claude Haiku 4.5, Sonnet 5.5, Opus 5.5, Fable 5.1, GPT-6 Luna, GPT-6.1 Sol and GPT-6 Astra. Every run was capped "at 40 agent turns and $3".

### Results as reported

- "Skills iteratively optimized by Claude Fable 5.1 raised mean exact-match success on held-out tasks from 54% to 93% across seven Anthropic and OpenAI models." The article does not say whether the 54% is the no-skill baseline or the one-shot skill.
- "Mean skill loading rose from 45% to 85%, while mean execution cost per evaluated task remained unchanged."
- Skills optimized with GPT-6 Astra as the meta-agent "reached 62%, showing that the model writing the skill strongly affected the result".
- The authors "link that gap" to the first optimization cycle. There, "Fable executed package code 8.3 times on average, compared with 2.7 executions for Astra". Fable's skills also held "about twice as many distinct API references and parameter names".
- A WikiSkill-style memory, in which separate agents kept structured notes for each task across revision cycles, "produced no statistically significant improvement":

| Skill author | Without wiki | With wiki | Added cost |
| --- | --- | --- | --- |
| Fable 5.1 | 93% | 91% | About $32 per optimization run |
| GPT-6 Astra | 62% | 58% | About $11 per optimization run |

- The researchers suggest persistent notes "may become useful with larger task collections or weaker meta-agents". The article adds that for this package and benchmark, "the original execution transcripts supplied enough evidence for revision".

### Cost and distribution

- A complete optimization run cost "approximately $200 to $440". Agent evaluations were "86% to 98%" of that, while the meta-agent averaged "$3 to $18". The article says package maintainers therefore "incur most of the expense", because candidate skills are tested repeatedly across the model panel.
- `acumen ship` adds a `<package>-install-skills` console script that installs the skill for users. It also opens a pull request with the packaging changes. The code is MIT-licensed, and the authors plan to test other scverse packages.

### Stated limits

- The study covers one scientific Python package and grades by exact string match.
- Each condition has "three independent optimization runs".
- Training, validation and test cases share workflows, so the results measure "transfer to new inputs instead of unseen package functionality".

## Why it matters

The study splits a skill's value into two measurable steps: being loaded, and being right once loaded. The one-shot results show both steps failing. Some models rarely opened the files, and loaded drafts still missed a required step order. The description acts as a retrieval key: if it does not match the task, the procedure is never read, however good it is. That is a measured version of the progressive-disclosure step described on [[Agent Skill]]. For [[Harness Optimization]], the writing model mattered a great deal: 93% against 62% on the same loop. The cost also sits in evaluating candidates, not in writing them. For [[Persistent Wiki]], the memory comparison is the first isolated result in the vault for a WikiSkill-style layer, and it is a null: lower point estimates at a higher cost, on one package.

## Tensions / open questions

- **Secondhand and unverified.** These are the paper's claims relayed by AlphaSignal. The arXiv paper and repository links were not followed, so the figures are as reported.
- **An unlabelled baseline.** The 54% starting point is not identified. The 45% starting load rate equals the figure given for one-shot Fable drafts, but the article does not say the comparison is against those drafts.
- **The best author is also on the panel.** Editorial observation: Fable 5.1 writes the best skills and is one of the seven evaluated models. The article gives no per-model success figures, so it cannot show whether skills written by Fable help Fable most.
- **Correlation offered as cause.** The 8.3 against 2.7 code executions is the authors' explanation for the gap between writing models, not an ablation.
- **Small, narrow evidence.** One package, three runs per condition, and shared workflows across splits. The memory result is a null at that sample size, with point estimates lower and costs higher, not proof that memory never helps.
- **The "weaker meta-agents" suggestion is untested here.** Editorial observation: Astra, the weaker of the two meta-agents in this study, did not benefit from the wiki either (62% without, 58% with). The researchers' suggestion is a hypothesis that these runs do not support.
- **Grading can understate success.** Exact matching counts semantically similar answers as failures.

## Affected pages

- [[Alpha Signal]]
- [[Agent Skill]]
- [[Harness Optimization]]
- [[Persistent Wiki]]

## Raw capture

- [[knowledge-base/raw/sources/Stanford Builds Acumen to Turn Coding Agents Into Self-Improving Instruction Writers]]

## Citations

- Source URL: <https://alphasignal.ai/paper/stanford-builds-acumen-to-turn-coding-agents-into-self-improving-instruction>
- Attribution: AlphaSignal newsroom (capture author field), reporting a paper by researchers from Stanford, Helmholtz Munich and the scverse project. The article links the paper as arXiv 2612.27552v1 and the code as the scverse/acumen GitHub repository. Neither was read here.
- Dates: published 2026-12-22 per the capture; captured 2026-12-25. The source ID uses the publication date. The source URL had no tracking parameters; the paper and repository links inside the article carry `utm_source=alphasignal`.
- Excluded: the "2 of 3 free Pro articles left" paywall banner, an "NVIDIA AI" company link that the article body never mentions, and page-interface text ("Set AI source", "Copy page"). The article body itself appears complete.

## Related pages

- [[Alpha Signal]]
- [[Agent Skill]]
- [[Harness Optimization]]
- [[Persistent Wiki]]
- [[Arjun Kumar - The Bitter Lesson for Agent Memory]]
- [[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]]
- [[Alpha Signal - How your agents can write and optimize their own skills]]
- [[Uber Engineering - How Uber Evals 1 Million Agent Skill Invocations a Month]]
- [[Drew Breunig - Can You Master a Tool You Can't Understand]]
- [[anomalyco - Bloodshot]]
