---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-30-breunig-master-opaque-tool
source_title: "Can You Master a Tool You Can’t Understand?"
source_author: "Drew Breunig"
source_url: "https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html"
tags:
  - source/summary
  - context-engineering
  - coding-agents
  - agent-harness
  - anthropic
source_ids:
  - src-2026-12-30-breunig-master-opaque-tool
status: active
---

# Drew Breunig - Can You Master a Tool You Can't Understand

## Summary

This is an opinion essay built around a small personal investigation. Drew Breunig suspected that Claude Code's auto-compaction had got worse. To check, he read his own agent traces and the compaction prompt's history in Claude Code's public source. He reports three findings:

- The compaction prompt lost its `analysis` scratchpad on December 9th, after two months of testing.
- Opus 5.6's summaries replaced detailed notes on files with short pointers.
- In the first turn after compaction, Opus 5.6 reads far more file content than the summary contains.

All figures come from his own sessions, not a controlled test. He concedes that "we still can't be sure" this explains why Opus 5.6 "frequently feels off". He uses the case to argue that experience with opaque, frequently changing models loses its value. The lasting work, in his view, is shaping the environment the models read.

## Key claims

### The complaint and the method

- His opening claim: "Opaque tools require experience to master. When those tools frequently change, experience is harder to accumulate." He adds that labs share less about how their models work, and that "model reasoning is now hidden".
- On his SideQuestions project, Opus 5.6 "frequently changed several variables at once, leaving me with better results and no idea why". The problems "seemed to crop up during longer sessions, especially when I'd return to a task after auto-compaction".
- His workaround was to start new sessions "religiously, running `/clear` and issuing my own recaps".
- He asked whether that habit was cargo culting. To find out, he examined his traces and Claude Code's public source.

### Finding 1: the compaction prompt dropped its scratchpad

- "The compaction prompt changed significantly for the first time in at least 6 months."
- The old prompt asked for an `analysis` section before the `summary`. This was a scratchpad covering the user's requests, key decisions, file names, "full code snippets", errors and user feedback.
- "After two months of testing, and seven candidate prompts, this section was removed for good on December 9th. Today, Claude writes a single `summary` during compaction."
- His median compaction time "dropped by half":

| Model | Prompt | Median time | Tokens (estimated) |
| --- | --- | --- | --- |
| Opus 5.5 | With analysis | 62 sec | ~7,100 |
| Opus 5.5 | Analysis optional | 44 sec | ~5,500 |
| Opus 5.5 | No analysis | 36 sec | ~4,300 |
| Opus 5.6 | No analysis | 33 sec | ~4,300 |

- "Token counts are estimates. Opus 5.5 with no analysis covers only two compactions." The number of compactions behind the other rows is not given.

### Finding 2: notes on files became pointers

Around "the removal of the `analysis` tag and Opus 5.6's arrival", the median characters per summary section changed sharply:

| Section | Opus 5.5 | Opus 5.6 | Change |
| --- | --- | --- | --- |
| Primary Request | 1,510 | 1,036 | −31% |
| Key Technical Concepts | 1,665 | 1,663 | 0% |
| Files and Code | 4,972 | 2,658 | −47% |
| Errors and Fixes | 1,134 | 843 | −26% |
| Problem Solving | 734 | 1,816 | +147% |
| All User Messages | 1,615 | 3,366 | +108% |
| Pending Tasks | 421 | 341 | −19% |
| Current Work | 607 | 458 | −25% |
| Next Step | 486 | 668 | +37% |

- He compares summaries from similar projects, files and work.
  - An Opus 5.5 entry explains a file's methods and edge cases in nested detail.
  - An Opus 5.6 entry is a line naming the file and its functions.
  - "The details are gone. What's left is a map tailored for `grep` and other file reading."
- The prompt does not ask for this: "Weirdly, the compaction prompt *doesn't specify this behavioral change*."
  - An October candidate prompt called `lean` said "Detail you can fetch again needs only a pointer to it: a path, a command, a name". But "that line didn't survive the test period".
  - The current template still lists "[Important Code Snippet]" under each file.
- How Files and Code sections are written changed from Opus 5.5 to Opus 5.6:
  - "Has a code snippet": 56% to 9% of sections.
  - "Nests notes under files": 93% to 30% of sections.
  - "Groups several files": 16% to 59% of entries within sections.
- Opus 5.6 includes more user messages, but "presented in a simple list, mostly detached from context", such as "Status?".

### Finding 3: the model reads more, so files dominate after compaction

These are his baseline figures for reading in general, not only after compaction:

| Model | Average files opened per call | Median lines requested per read |
| --- | --- | --- |
| Opus 4.8 | 1.1 | 40 |
| Opus 5 | 1.4 | 41 |
| Opus 5.5 | 1.3 | 36 |
| Opus 5.6 | 2.0 | 76 |

- Average characters in the first turn after compaction, before the user's next message:

| Model | From the summary | From files read | Ratio |
| --- | --- | --- | --- |
| Opus 5.5 | 15,603 | 11,366 | 0.7x |
| Opus 5.6 | 14,900 | 39,150 | 2.6x |

- His reading: "what Opus 5.6 found in the files is overwhelming your intent."
  - In a tidy repository "you might be good".
  - With "a trail of scratch files", "Opus might run amok with cues from the environment".
- He treats the shift as expected design: "As models become better agents, it makes sense that compaction systems would *summarize less* and *reference more*."

### The argument

- His hedge: "we *still* can't be sure this is why Opus 5.6 frequently feels off".
  - Other possible causes he lists: "my repositories, my prompting, my lingering skill files, or `AGENTS.md` instructions", Anthropic's safeguards, or "a Manchurian Model".
  - This is "only an investigation of *one* issue".
- Around Astra 6.1 and Fable 5.2, "the agentic tricks we'd developed over the past year were nearly worthless".
- One answer is to accept the defaults: "The Anthropic engineers I talk to frequently encourage this approach, finding the in-distribution option rather than specifying an approach that fights the model's tendencies."
- He sees two problems with that:
  - "First, the path of least resistance might not be available to you." His examples: novel work, legacy projects, business constraints.
  - "Second, and more interestingly, the path of least resistance might not remain the path of least resistance." Opus 5's prose ran through docs, comments and skills, and "stuck around as Opus 5.5 and other models picked up cues left by Opus 5".
- His conclusion: "For years, context management meant worrying about what lands in the context window. With today's proactive models, we have to worry about everything in the environment."
- Can we master an opaque tool that keeps changing? "Probably not." The lasting skill is making the environment reflect "what we want", not "a model's quirks".
- A footnote recommends AgentsView, which "normalizes and centralizes your traces from many different agents".

## Why it matters

This is an outside look at the compaction step of Claude Code, one of this vault's reference harnesses. It combines the prompt's history, read from public source, with measurements of output from real sessions.

For [[Context Engineering]], the Opus 5.6 summary works as an index in his traces. The model rebuilds much of its context by reading files, which makes the state of the repository part of compaction. Editorial observation: the page's Factory section concerns cases where the summary is the only path by which a task survives. Here the files are a second path, and in the first turn they carry more text than the summary.

For [[Coding Agent Harness]], the harness's own prompt and the model have drifted apart. The template still asks for code snippets that the model now rarely writes, and only the traces showed it.

The advice from [[Anthropic]] engineers to stay in distribution is reported secondhand. His Opus 5 example shows what it costs when defaults change.

The measurements depended on traces he had kept; see [[Agent Observability]].

## Tensions / open questions

- **Prompt and model changed together.**
  - Only the Opus 5.5 rows of the timing table hold the model fixed while the prompt varies, and the no-analysis row covers two compactions.
  - The section, form and first-turn tables compare models around the date of the prompt change, so they cannot separate the two causes. The essay attributes the pointer style to "Opus 5.6 without the `analysis` instructions".
- **One user's sessions.**
  - The figures come from his traces on his projects, including experimental ones "which aren't structured cleanly".
  - He gives no session counts and no measure of task outcomes.
  - The link from pointer-style summaries to the "misplaced proactivity" he complains about is a hypothesis he does not confirm.
- **The summary did not shrink much in total.** Summary size in the first turn after compaction was similar (15,603 and 14,900 characters). What changed is the mix: fewer details on files, and more user messages and problem-solving notes.
- **A template the output no longer matches.** The template still asks for code snippets, yet Opus 5.6 included one in 9% of Files and Code sections. Editorial observation: a harness whose prompt template describes compaction output may be describing the previous model.
- **Defaults against control.** The advice he attributes to Anthropic engineers sits awkwardly with his finding that defaults change between models and leave residue in a codebase.
- **Contrast with Factory.** Editorial observation: [[Factory Research - Droid 1.0 - Building a Frontier Harness]] doubled its room for summaries so that long tasks would survive summarization. In Breunig's traces, Claude Code's summaries moved the other way, toward pointers and re-reading. Neither account measures task outcomes before and after the change.

## Affected pages

- [[Context Engineering]]
- [[Coding Agent Harness]]
- [[Anthropic]]
- [[Agent Observability]]

## Raw capture

- [[knowledge-base/raw/sources/Can You Master a Tool You Can’t Understand]]

## Citations

- Source URL: <https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html>
- Attribution: Drew Breunig (capture author field), on his blog dbreunig.com.
  - The prompt history comes from his reading of Claude Code's public source repository.
  - The measurements come from his own traces.
- Dates: published 2026-12-30 per the capture; captured 2026-12-31.
  - The URL path carries 2026/12/29; the source ID uses the capture's publication date.
  - A `utm_source=tldrai` parameter was removed from the URL.
- The essay's charts were captured as text; the tables here are rebuilt from those values.
- Linked posts, the linked YouTube video and AgentsView were not followed.
- The stem drops the title's question mark and uses a straight apostrophe. The raw capture's filename keeps the curly one.

## Related pages

- [[Context Engineering]]
- [[Coding Agent Harness]]
- [[Anthropic]]
- [[Agent Observability]]
- [[Factory Research - Droid 1.0 - Building a Frontier Harness]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Lydia Hallie - Rethinking Claude Code Best Practices]]
- [[Addy Osmani - Audit your Agent files]]
- [[@sitong - How to Influence Your Coworker’s Agents]]
- [[Alpha Signal - Acumen Turns Coding Agents Into Skill Writers]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
