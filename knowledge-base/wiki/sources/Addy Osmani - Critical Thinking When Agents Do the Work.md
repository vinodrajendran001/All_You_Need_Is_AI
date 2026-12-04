---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-11-03-addy-osmani-critical-thinking-agents
source_title: "Critical thinking when agents do the work"
source_author: "Addy Osmani"
source_url: "https://x.com/addyosmani/status/2117512471930167377"
tags:
  - source/summary
  - human-oversight
  - code-review
  - verification
  - coding-agents
source_ids:
  - src-2026-11-03-addy-osmani-critical-thinking-agents
status: active
---

# Addy Osmani - Critical Thinking When Agents Do the Work

## Summary

[[Addy Osmani]] writes, as a self-described "big fan" of agentic tools who is "not writing this to
advocate for less agentic workflows", that "increasingly, nothing in my day-to-day forces critical
thinking on me now that so much of my work runs through agents". His diagnosis is that better models
make the problem harder, not easier: "the percentage of obvious errors is lower", so many (he
suggests most) outputs will be "well-written and mostly correct" and "won't demand a second look",
while "you still only have one pair of eyes on the outputs". The essay offers a three-point spectrum
(offloading, deferral, surrender), a list of self-check questions, verification habits, review
practices, and weekly and monthly routines. It is a practitioner opinion essay posted as an X
article. It reports **no measurements of its own**; its evidence is personal practice, links to his
earlier posts, and quotations from Anthropic, Claude Code team members, and academic work.

## Key claims

### A spectrum from offloading to surrender

- **Cognitive offloading** (top): delegating a task while "maintaining ownership of the result". He
  does this "all day" and recommends it.
- **Deferral** (middle): "the output of the tool becomes your new input; the result has ceased to be a
  hypothesis."
- **Cognitive surrender** (bottom): "the AI's output quietly becomes your own, you feel no need to
  check it." He credits the term to Steven Shaw and Gideon Nave at Wharton.

People "drift down the spectrum" as trust (or laziness) rises, and "the transition is rarely
observed" because each step is gradual: you read one answer well, skim the next, scan "the skeleton"
of the one after, and then "can't explain" a line "even with your agent's help". Surrender is how
cognitive debt accumulates; he cites Margaret-Anne Storey on teams losing a shared system theory and
his own writing on **comprehension debt** (a term he credits to Jeremy Twei), which stays invisible
because "the codebase looks pristine and the tests pass" until someone has to change it.

### Rebuild understanding on demand; know what you do not have

He does not ask anyone to hold a full model of a large codebase. Citing the Claude Code team's public
write-up, he says they "rebuild understanding on demand" by asking Claude to explain a slice. The test
of ownership is explanation: "When you can't explain the answer to a question, even by way of your
agent, you've ceded ownership." Delegating entirely is fine where stakes are low (he let an AI pick one
of three similarly rated hotels for a course recording), but not for investing money, advising his
children on careers, or deciding at work "what we should build ... whether it's safe to ship".

### Questions to ask before and after delegating

Did I form a hypothesis before asking, even a bad one (with no guidance whatsoever, ask for what
Thariq Shihipar calls a "blind spot pass")? Am I asking it to help me think or to think for me?
"What would have to be true for this to be wrong?", because "a model's self-assessment of confidence
is much less valuable than an actual test you can perform". Have I heard the counter-argument (he
asks "more than one model to argue the opposite side")? "Would I bet on this in front of the person
who has to maintain it?" And "What am I no longer practicing?"

### Verification is itself surrenderable

He argues "the bottleneck has shifted from coding to being sure you're right" and endorses Boris
Cherny's "give Claude a way to verify its work". But "Is there evidence that supports my conclusion?"
can become "Did the check turn green?": "If the test is written with the same mistake as the feature, it'll pass", and "a green
check only conveys one property." His rules: "When a check goes green, ask what it proved. Then ask
what it didn't"; "Define 'verified' upfront, because post-facto, you'll rationalize any outcome"; make
the finish line a test, screenshot, log, or trace; and read the executed command and its output
**before** the agent's summary. He recommends baking a fresh-context subagent self-critique into the
loop and always asks "Did I miss anything?", which he says typically yields "two or three more
things" (anecdotal). He quotes the Claude Code review write-up: "If you can't say what the checks
would miss, ask for a real review rather than a quick approval." Outside code, spot-check a couple
of source documents behind an agent's synthesis of "fifty customer calls" and any number a
recommendation depends on.

### Review past the diff, and cap volume

In his 600-line pull request example, structure, names, and passing tests lead to approval while "a
subtle ordering change in a transaction boundary, or a flipped default" slips through: "you did review
it ... but only for what you already knew you'd find." He recommends reading "the diff as if the AI
didn't write it", asking the agent to list "the decisions and assumptions it made" (defaults, scope,
which clashing requirement it reinterpreted), quizzing yourself on random lines, and a practice he
attributes to others: "I only merge after I pass the quiz perfectly." The **orchestration tax** is "the
gap between what your agents generate and what you'd feel comfortable putting your name on"; if it
grows, "tighten the checks ... or slow down", because "When you're producing more than you can stand
behind, you're no longer reviewing. You're hoping."

### Intent at the front, standards at the end

The human model moves to "the front and end" of the task. An agent "fills in what you left out", which
he calls **intent debt**; "nobody else can fix this one for you." Write your own brief (audience,
out-of-scope items, definition of done); after a second failed round of corrections, rewrite the
prompt; ask the agent to interview you (Andy Clark's collaborating-versus-delegating distinction).
Watch chained summaries: "the third agent hasn't read the original document." Since "polish is no
longer a useful signal", record why an output failed "in shared config, a hook or a test", which is
how "taste compounds".

### Accountability does not transfer

To "the models will be better at this than me", he answers that "someone is responsible for what
ships", quoting Anthropic's paradox of supervision: "supervising Claude requires the very coding skills
that may atrophy from AI overuse." Practices: weekly, write some code without an agent; monthly, list
what you have stopped doing; schedule checking "as a line item". "You may offload the work and much of
the auditing, but not the accountability."

## Why it matters

The essay gives [[Human Deferral to AI]] a practitioner vocabulary (offloading, deferral, surrender)
and a set of habits aimed at the exact failure that page measures. For [[AI Code Review]] it names a
human-side failure mode, review "only for what you already knew you'd find", and a throughput limit
on human review (the orchestration tax). For [[Agentic Testing]] it restates the oracle problem from
the reviewer's chair: a green check proves one property, and a test sharing the feature's mistake
passes. It is also a third register for [[Addy Osmani]] in this vault: neither evidence assembly nor
reportage, but first-person prescription.

## Tensions / open questions

- **His main self-test may be one the vault's evidence says people fail.** "If you can't explain the
  answer ... you've surrendered it" relies on self-assessment. In
  [[Anthropic - How AI Agents Shape Experts' Judgment Calls]], analysts who felt the result was more
  their own shifted about as much as others, and in **38** cases with a stated preference they switched
  **60%** of the time when the agent disagreed. His habit of writing a hypothesis before asking is close to what
  the study tested and found fragile. The essay does not cite that study.
- **Explaining is not the same as having chosen.** Deferral on judgment calls with several defensible
  answers can leave an engineer able to explain and defend a choice the agent made. His "list the
  decisions and assumptions" practice targets this, but only if the agent reports decisions it did not
  flag as decisions.
- **Multiple models arguing the other side** has the shared-blind-spot limit recorded in
  [[AI Code Review]] ("comparison finds disagreements, not shared errors").
- **"Did I miss anything?" yielding "two or three more things"** is an unmeasured anecdote; whether
  those items were real defects is not reported.
- **On-demand understanding versus team-wide understanding.** The Claude Code team's practice is
  presented as sufficient; [[AI-Native Software Development Lifecycle]] records Anthropic reporting no
  formal method for preserving team-wide codebase understanding. Osmani's essay concerns individuals.
- A link-text quirk: the "this sort of debt is more recoverable" sentence about comprehension debt
  links to his *intent debt* post, so which debt he means is slightly ambiguous.

## Affected pages

- [[Human Deferral to AI]]
- [[AI Code Review]]
- [[Agentic Testing]]
- [[Addy Osmani]]

## Raw capture

- [[knowledge-base/raw/sources/Critical thinking when agents do the work]]

## Citations

- Canonical URL: <https://x.com/addyosmani/status/2117512471930167377> (X article; no tracking
  parameters present).
- Author captured as `@addyosmani`; recorded as Addy Osmani to match the vault's existing entity and
  summary naming.
- Published 2026-11-03 (capture frontmatter); captured 2026-12-03. The `source_id` uses the
  publication date.
- Secondhand attributions as stated in the essay, not checked against originals: "cognitive
  surrender" (Steven Shaw and Gideon Nave, Wharton), "comprehension debt" (Jeremy Twei), cognitive
  debt in teams (Margaret-Anne Storey), "blind spot pass" (Thariq Shihipar), "give Claude a way to
  verify its work" (Boris Cherny), delegating versus collaborating (Andy Clark), and the "paradox of
  supervision" quotation (Anthropic research on its engineers and researchers).
- The capture contains two images with no alt text; their content is not recorded here.

## Related pages

- [[Human Deferral to AI]]
- [[AI Code Review]]
- [[Agentic Testing]]
- [[Addy Osmani]]
- [[Addy Osmani - How the Claude Code Team Does Code Review]]
- [[Addy Osmani - Audit your Agent files]]
- [[AI Builder Club - Addy Osmani's Loop Engineering - The 5 Components]]
- [[Anthropic - How AI Agents Shape Experts' Judgment Calls]]
- [[AI-Native Software Development Lifecycle]]
- [[Loop Engineering]]
- [[Anthropic]]
