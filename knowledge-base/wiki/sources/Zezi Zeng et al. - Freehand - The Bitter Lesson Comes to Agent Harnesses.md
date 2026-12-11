---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-08-zeng-freehand-bitter-lesson
source_title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
source_author: "Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Bohan Zhuang, Jihua Zhu, Chong Luo"
source_url: "https://microsoft.github.io/FreeHand/"
tags:
  - source/summary
  - harness-engineering
  - coding-agents
  - context-engineering
  - benchmarks
source_ids:
  - src-2026-12-08-zeng-freehand-bitter-lesson
status: active
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses

## Summary

Freehand is a general-purpose agent harness built on one rule: "give the model a shell, its own
memory, and a meter—and let it decide everything else". The project page argues that mainstream
harnesses fix strategy, execution and memory before the model has seen the task. Detailed
instructions, 20+ preset tools, runtime reminders and compaction at a fixed threshold are "a crutch"
for weaker models, but for frontier models "they become a cage". Freehand keeps four things: a
~200-word prompt that describes only how the runtime works, one bash interface where the model sets
each command's timeout, a conversation history stored as a file the model can edit and prune, and a
meter it reads after every turn. The page does not say exactly what the meter shows.

The headline claim is that Freehand beats the first-party harness of every frontier model it tests
(Codex, Claude Code, Gemini CLI) in all 11 settings. The margin is 5.1 points on average, at 49%
lower cost. With lower-tier models the order reverses and the first-party harnesses win. These are
the authors' own results from a project page that accompanies an arXiv preprint, with no independent
replication.

## Key claims

### Design: return strategy, execution and memory to the model

- The prompt has "No workflows, behavioral rules, or runtime reminders."
- There is one tool, bash, and the model "builds the scripts and tools each task needs".
- Context is self-managed: "The conversation history is a file the model can edit, so it prunes stale
  output when it chooses. No fixed-threshold compaction."
- The closing thesis: "As models grow stronger, the best harness is the one that decides the least."

### Headline results across five domains

- The benchmarks are Terminal-Bench 4 (63 tasks, 5 rounds), Terminal-Bench Science (70 tasks),
  Agents' Last Exam (105 tasks), OSWorld 2.1 (108 tasks) and AutomationBench. They are run with
  GPT-6-astra and Claude Opus 5.5. Gemini 4 Carbon was run on Terminal-Bench 4 only.
- The page reports "11 / 11 highest score" and "11 / 11 lowest cost" against the first-party
  harnesses. It also says Freehand "runs fastest on average: in a controlled side-by-side rerun, each
  of the other harnesses takes 17–62% longer". It reports beating OpenCode, Pi, DeepSeek Harness and
  mini-swe-agent, a bash-only harness "that still fixes its workflow and timeouts".
- Sample rows (score / cost per task in US dollars / minutes):
  - Terminal-Bench 4 with GPT-6-astra: Codex **54.6** / 5.88 / 19.0; Freehand **57.1** / 3.12 / 18.7.
  - Terminal-Bench 4 with Opus 5.5: Claude Code **54.9** / 4.91 / 43.6; Freehand **61.9** / 3.38 / 39.3.
  - OSWorld 2.1 with GPT-6-astra: Codex **68.3** / 14.94 / 23.2; Freehand **76.2** / 3.96 / 12.0.
  - Terminal-Bench 4 with Gemini 4 Carbon: Gemini CLI **49.5** / 13.72 / 108.1; Freehand **57.1** /
    8.76 / 107.9.

### From crutch to cage, measured

On Terminal-Bench 4 (mean of 5 rounds), "On all three lower-tier models the first-party harness still
helps, leading Freehand by 5.1 to 6.7 points. On all three frontier models the order reverses:
Freehand leads by 2.5 to 7.6." That is the page's evidence that preset structure is a crutch for weaker
models and a cage for stronger ones.

### Case studies (the first three are single runs)

- **GUI booking:** Codex, with 20+ GUI tools, used 430 calls, 76 minutes, 50.7M tokens and $57.45,
  and the booking failed. Freehand made 316 GUI actions in 139 calls (21 minutes, 2.86M tokens, $9.95)
  and booked the tickets.
- **Large PDFs:** OpenCode's read tool loaded a 78-page PDF into context, and context reached 260K by
  call 44 ($13.09). Freehand converted the PDFs to text and grepped, kept context under 73K, and spent
  $2.66, for the same score (0.914 vs 0.915).
- **Timeouts:** mini-swe-agent's hardcoded 30-second timeout produced 334 polling steps and cost
  $70.77. Freehand set its own timeout, made one call that waited 24 minutes, and spent $2.28.
- **Refusal:** Codex's system prompt runs to more than 3,000 words. With it, the model refused to rank
  HIV protease docking poses "a false refusal in 10 of 10 runs". With Freehand's ~200-word prompt it
  ranked the 10 poses in 5 model calls, and 10 of 10 runs passed.

## Why it matters

This is the strongest measured version yet in the vault of the "less harness for stronger models"
argument. It extends [[Replit - Free the Models - Harness Design at the Frontier]] and the
prompt-deletion evidence in [[Coding Agent Harness]]. It changes the question in [[Harness Optimization]]
from which structure to add to which structure to remove, and it makes the answer depend on the model
tier. The single-bash design and the PDF case are concrete data for [[Tool Roster Economics]]. The
self-pruned history file is an alternative to threshold compaction that [[Context Engineering]] has so
far treated as a scheduling problem. The crutch-to-cage reversal also fits the vault's finding that
harness changes are model-specific.

## Tensions / open questions

- **First-party, unreplicated.** The authors built Freehand and ran every comparison. Rounds are 5 on
  Terminal-Bench 4 and 3 on most other benchmarks; no variance is printed in the table captured here.
- **"Fastest" depends on which timing is used.** The page claims Freehand is fastest on average from a
  separate side-by-side rerun. But its own table of normalized net agent time has slower Freehand
  cells. On Terminal-Bench Science with GPT-6-astra it takes **58.9** minutes against Codex's **35.3**,
  and on Terminal-Bench 4 with Opus 5.5 DeepSeek Harness takes **35.3** against Freehand's **39.3**.
  The two measurements are not reconciled on the page.
- **Some margins are thin.** On Terminal-Bench Science with Opus 5.5, Freehand scores **55.2** to Claude
  Code's **54.3**. On Terminal-Bench 4 with Opus, Pi (**57.1**) and DeepSeek Harness (**57.5**) also
  beat Claude Code, so a smaller third-party harness can match part of the gain.
- **Lower-tier models lose.** The rule is conditional on model strength, and the page gives no test for
  when a model has crossed from crutch to cage.
- **The first three case studies are single runs** and the refusal case is 10 runs per prompt; all
  four were chosen to illustrate failure modes, not sampled.
- **Safety and control are not evaluated.** One unrestricted bash tool and a model-edited history move
  enforcement entirely outside the prompt. The page does not discuss permissions or sandboxing.
- A commenter on [[Hugging Face - Harness Adapters for All]] suggests training a LoRA for Freehand,
  because "dumb models do poorly with FreeHand". That idea is untested.

## Affected pages

- [[Coding Agent Harness]]
- [[Harness Optimization]]
- [[Context Engineering]]
- [[Tool Roster Economics]]

## Raw capture

- [[knowledge-base/raw/sources/Freehand The Bitter Lesson Comes to Agent Harnesses]]

## Citations

- Canonical URL: <https://microsoft.github.io/FreeHand/> (the capture's `utm_source=tldrai` parameter
  removed). The page is a Microsoft GitHub Pages project site.
- Authors as listed in the capture: Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu,
  Kai Qiu, Bohan Zhuang, Jihua Zhu and Chong Luo. The page's BibTeX cites "arXiv preprint
  arXiv:2612.02442".
- The capture has no publication date and the URL has none. The source_id therefore uses the capture's
  `created` date, December 8, 2026.

## Related pages

- [[Coding Agent Harness]]
- [[Harness Optimization]]
- [[Context Engineering]]
- [[Tool Roster Economics]]
- [[Computer Use Agents]]
- [[Replit - Free the Models - Harness Design at the Frontier]]
- [[Lance Martin - Unhobbling Agent Harnesses]]
- [[Addy Osmani - Audit your Agent files]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Hugging Face - Harness Adapters for All]]
