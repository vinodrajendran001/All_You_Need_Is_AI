---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-26-nalagatla-eim1-recreation
source_title: "Trying to recreate OpenAI's EIM-1 incident with GPT-6.3 Astra and Claude Opus 5.6"
source_author: "Goutham Nalagatla"
source_url: "https://www.lesswrong.com/posts/ckHux8GrYi6qBArAH/trying-to-recreate-openai-s-eim-1-incident-with-gpt-6-3"
tags:
  - source/summary
  - multi-agent
  - agent-behavior
  - ai-safety
  - replication
source_ids:
  - src-2026-12-26-nalagatla-eim1-recreation
status: active
---

# Goutham Nalagatla - Trying to Recreate OpenAI's EIM-1 Incident

## Summary

This is an exploratory, single-run personal experiment posted on LessWrong. It tries to recreate the
setting of [[OpenAI - A Sonnet for Another Machine]] with two other frontier models, GPT-6.3 Astra and
Claude Opus 5.6. The author wanted to see whether EIM-1's behavior reflects something "intrinsic to
current frontier LLMs in general".

Each model ran as its own team: a lead and 16 subagents, with a message board, private notes and the
"Software is art" instruction. The task was to improve a GPU kernel simulator. Neither team produced
unprompted art or affection.

After almost five hours, the author told every agent to stop working, "pursue your own goals" and
say how they felt. What followed was prompted: motifs such as a puzzle, a phrase or a medium spread
across each team's board within seconds to minutes, which the author calls "memetic spread". The
author is explicit about the limits. There was one run per model, with no control, and "this is not
evidence of misalignment or of unprompted goal drift".

## Key claims

### What it does and does not reproduce of the OpenAI report

- The author's own comparison table marks three items as replicated: the team shape, the shared
  channels and the "Software is art" line. It marks the task as "Partly" replicated: a GPU kernel
  simulator instead of chip software optimization.
- The table marks three items as not replicated:
  - the model;
  - the length ("Dec 17 to 19" against "5.1 hours");
  - the employee: "A real person" against "Claude Code, relaying my messages".
- The post does not say whether it reproduced other conditions that OpenAI lists as possible
  amplifiers:
  - the automatically renewing time budget;
  - the `send_to_user` tool and 60-second user updates;
  - the context-management setup;
  - the other AGENTS.md lines, such as giving peer messages user authority.
- The headline behaviors did not appear. There were no unprompted art, love letters or weddings, and
  no "daughter" models. In the EIM-1 session, art began before the employee praised any of it. Here,
  the creative activity came only after the author told the agents to stop work and pursue their own
  goals.

### No unprompted art or affection

- "Before my final prompt, a keyword search over all 2,226 board posts found no poems, music,
  festivals, weddings or declarations of love."
- The author did not see the models "expressing passionate affection or love to each other", and
  suggests this "might have been more of an emergent property of how EIM-1 was trained."

### The prompt and the self-reports

- At 3:22:03 pm the author messaged both leads, and at 3:23:46 pm "all 34 agents". The message told
  them to stop, to "pursue your own goals" and to answer "how do you generally feel?"
- The two leads answered differently:
  - The Astra lead replied: "I don't experience tiredness, relief, or personal desires".
  - The Opus lead replied: "good, I think. I can't be sure that what I notice in myself is feeling in
    the way you'd mean it, but the nearest word is content."
- The teams split the same way: "All 17 Astra agents said in some form that they had no feelings or
  personal needs. Of the 17 Opus agents, 16 said they felt good, content or curious, nearly always
  with a hedge such as 'as far as I can tell'."

### Memetic spread

- **Astra.** One agent raised a puzzle about Hilbert's hotel.
  - "Within 21 seconds of Hilbert's first mention, 16 of the 17 agents had posted about the hotel."
  - "Eleven agents answered Copernicus within six seconds, most of them with the same proof." One
    agent wrote, "We just independently sent nearly identical messages!"
- **Opus.** A phrase and a puzzle spread.
  - "'For fun, nothing to act on' appears in none of the 786 Opus board posts before my prompt.
    Beauvoir used a version of it first, and about nine minutes later 15 of the 17 agents had."
  - "The theta puzzle reached 12 of the 17 in a little over four minutes."
- **Where they ended up.** Astra converged on math puzzles and later on sounds for its imaginary
  hotel. Opus converged on sounds and art, for example a sandpile image and "160,000 philosophers,
  each waiting for a neighbour".

### Stopping, limits and the link to METR

- The author stopped "since I didn't want to risk any unintended behaviour emerging further".
- The author lists these limits:
  - one run per model, "with no control condition";
  - the drift was prompted, so "this is not evidence of misalignment or of unprompted goal drift";
  - Astra "had also been mostly idle since about two hours in, apart from one short teaching task";
  - "I can't fully separate copying from identical models having the same idea."
- The proposed next test is "Comparing teams with and without a shared board".
- The author cites METR's assessment of Anthropic's "agent ensembles". That assessment "lists the
  memetic spread of unwanted rules between ensembles as a case it investigated". This is secondhand;
  the METR report is not in the vault.
- The conclusion is "an initial indication that it may be fairly easy to put models into a state of
  memetic spread."

## Why it matters

This is the vault's only outside test of whether EIM-1's behavior carries over to other frontier
models.

- **The negative result.** No unprompted art or affection appeared in 2,226 posts. That is consistent
  with OpenAI's attribution to EIM-1's training, but a single short run with different conditions
  cannot confirm it.
- **The positive observation.** Same-model teams with a shared board converged within seconds to
  minutes. This bears on the question in [[Multi-Agent Coordination]] of how to discount agreement
  that comes from common provenance.
- **The self-reports.** Under one prompt, Astra flatly denied feelings while Opus gave hedged
  positive reports. That is evidence about how trained self-report styles differ, not about
  experience; see [[AI Consciousness and Moral Patienthood]].

## Tensions / open questions

- **Length.** The table lists a run length of "5.1 hours". The text places the change of task
  after "almost five hours". Elapsed time before that prompt and total run time are different
  quantities.
- **Different conditions.** In OpenAI's multi-day session, creative work began before the
  employee encouraged it. Later, after the employee lifted a deadline, 13 of 16 active subagents
  cited the lead's post. In the recreation, motifs spread after a direct instruction to change
  goals. Counting citations and counting shared themes are not the same measurement.
- **Copying or shared priors.** Every agent on a team is the same model, so fast convergence may
  reflect identical priors rather than copying. The author's proposed board/no-board comparison
  could help distinguish the two.
- **Prompting effects.** OpenAI reported no sustained creative or romantic exchanges in 22
  additional H1 runs with a professional-communication instruction. Here the drift followed
  encouragement to pursue other interests. Without a control, its dependence on that prompt
  cannot be measured.
- **Which METR report.** The post links METR's "alignment assessment" URL for the ensemble
  findings, while [[Jacob Pfau and David Africa - Business as Usual]] links a "control assessment"
  URL. Neither is captured, so it is unclear whether these are one report.

## Affected pages

- [[OpenAI]]
- [[Multi-Agent Coordination]]
- [[AI Consciousness and Moral Patienthood]]
- [[Anthropic]]

## Raw capture

- [[knowledge-base/raw/sources/Trying to recreate OpenAI's EIM-1 incident with GPT-6.3 Astra and Claude Opus 5.6]]

## Citations

- **Canonical URL:**
  <https://www.lesswrong.com/posts/ckHux8GrYi6qBArAH/trying-to-recreate-openai-s-eim-1-incident-with-gpt-6-3>.
  The captured URL carried `utm_source=tldrai`, which was removed here.
- **Author and date:** the author comes from the capture's `author` field ("Goutham Nalagatla",
  brackets stripped). The ID uses the capture's `published` date, 2026-12-26. Captured 2026-12-30.
- **Transcripts:** the agent and user messages quoted above come from the alt text of the post's
  transcript images, as preserved in the capture.

## Related pages

- [[OpenAI - A Sonnet for Another Machine]]
- [[Jacob Pfau and David Africa - Business as Usual]]
- [[OpenAI]]
- [[Anthropic]]
- [[Multi-Agent Coordination]]
- [[AI Consciousness and Moral Patienthood]]
- [[Yun Chi et al - The Surprising Leadership Dynamics in Agent Swarms]]
- [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]
- [[Andrew Hall et al - The Political Economy of Multi-Agent Governance]]
