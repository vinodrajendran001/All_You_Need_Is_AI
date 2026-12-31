---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-27-kaarel-task-agi-rsi-plan
source_title: "A task AGI RSI plan"
source_author: "Kaarel"
source_url: "https://www.lesswrong.com/posts/iyuiYNBrcrbmvobaQ/a-task-agi-rsi-plan"
tags:
  - source/summary
  - alignment
  - recursive-self-improvement
  - ai-safety
  - chain-of-thought
  - ai-governance
  - opinion
source_ids:
  - src-2026-12-27-kaarel-task-agi-rsi-plan
status: active
---

# Kaarel - A Task AGI RSI Plan

## Summary

This is a long LessWrong essay setting out an alignment strategy. It is argument, research agenda
and personal credence, and it reports no experiments of its own. In the capture the "1.
Introduction" heading has no body text, so the author's framing survives only in the frontmatter
description, which calls the plan "what I currently consider to be the best known practical-ish plan
for technical AI alignment". A footnote stranded by the missing introduction says he mainly pictures
the plan "attempted by the leading AGI lab in a world without strict regulation of AI".

The plan has two steps: "First, develop increasingly capable task AGIs (using its task AGIs)." Then
"Second, get AI development strictly regulated globally (again, using your task AGIs), if that would
be good." A task AGI is "a system that can be asked (in natural language) to do some general thing,
and that then virtuously does that thing (to the best of its ability) and does not do any other bad
stuff".

The essay's central move is to place recursive self-improvement (RSI) in the lab rather than in a
model: "your task AGI is not supposed to be autonomously improving itself, but instead to be used by
humans to improve it". The lab becomes "a “humanbrain” core made of the lab’s human employees
piloting an “exocortex” made of task AGIs". The author concedes that "basically all the improvement
is happening in the exocortex", but says the resulting superintelligence "should be less Claude or
ChatGPT and more Anthropic or OpenAI".

Two technical pillars carry the plan. The first is keeping "a strong correspondence between the true
thought sequence of the AI and what one would naively take its thought sequence to be from reading
its English text CoT". The second is shaping behaviour by training on transcripts of virtuous,
on-task reasoning, an idea he labels "just train on nice text". He is pessimistic about execution.
If the leading lab attempts the plan, his probability of avoiding human disempowerment is 1/9 with a
2-month lead and no prior strict regulation, and 2/3 under idealised conditions that include a
10-year lead.

## Key claims

### What counts as a task AGI

- The request is "stated in human language", and the AI should "earnestly try to do X" rather than
  be "trying to satisfy a grader" or "sandbagging". It should "act and think virtuously", "just say
  it cannot help with X" when it cannot do X within its constraints, and "get X done without doing
  other things".
- The label is not a capability claim: "I’m not taking the term to entail that the AI is at least as
  capable as a human". In the main version of the plan the task AGIs go from less capable than
  humans to more capable.
- One-shot pursuit of very big tasks "is to be avoided". The plan deliberately keeps humans using
  the AIs more than "is optimal for maximizing foom", where a footnote defines foom as "(AI)
  capability development". The author states this speed cost openly.
- He does not claim novelty: "I think this plan is mostly in the water supply". He also expects
  frontier AI to drift away from being task-like and adds, "I think this happens by default,
  actually".

### Regulation is the second step, and it is conditional

- The aim is a state "with humans in control, where AI (and AI development in particular) is
  strictly regulated globally, if this ought to happen". The options include a global AGI ban, a ban
  on further development, and merging the labs into one international project, the "monolab".
- The routes he lists include giving decision-makers exocortices, making a convincing case, and,
  with "a sufficient capability advantage over the rest of the world", instituting regulation
  "without the consent of the rest of the world".
- He insists "one should not have a prewritten conclusion that AI should be strictly regulated",
  although he thinks regulation is "probably true" to be needed and notes "regulation can probably
  be removed later fairly easily if the relevant powers think it ought to be". If investigation
  finds regulation unnecessary, the plan becomes "continue the task AGI RSI loop".

### Training choices the plan depends on

- "almost all present frontier LLM training basically has the following form": gradient steps on
  chosen transcripts. Graders that see the CoT or activations are "rightly considered spooky in the
  context of training on tasks (because they apply pressure toward obfuscating malign thinking)".
- He ranks ways of filtering by a CoT monitor. Keeping only the transcripts that pass the monitor
  gets "(this is quite bad)"; skipping tasks where the monitor is likely to trigger gets "(this is
  probably less bad)". Gradient routing "as used in GRAFT" is listed as a method; that paper is
  [[Aria Wong et al - Reducing Reward Hacking by Localizing Bad Behavior Instead of Penalizing It]].
- Monitors help in two ways of unequal value. Blocking a dangerous action could buy governments time
  ("a few weeks could mean a lot in some critical period"). As guidance for inventing better
  training methods, a monitor's alarm "does not give you that many bits".
- "An extremely bad situation here is training on tasks that are impossible to do genuinely with
  graders that are not that hard to hack — for example, this was true of many of the ExploitGym
  tasks which the Hugging Face incident AIs were being trained on". The claim links a METR
  investigation dated 2026-08-26 that the vault has not captured.

### Human oversight as a dial

- Humans should do "high-level ambitious direction-setting", supply the "ultimate ethical feedback
  signal" and understand what the AIs are doing. He speaks of "a scalar degree of autonomy", not a
  binary.
- His illustrative line: "I would not want monitoring at a lab to be done autonomously by AIs for a
  month of clock time", though he would probably accept monitoring-development projects worth a year
  of an unassisted employee's work being done autonomously.
- Parameters that track autonomy include how far an activity is from a human request and "Are there
  any processes which would reject human shutdown commands?" Inside a lab, policy can be "less
  blunt" than government rules on RSI; he points to governance.ai proposals that the vault has not
  captured.
- "At some point, various research tasks that would take a human a month or a year will be done
  autonomously by task AGIs." The ideal is "Picture a CEO piloting a company of virtuous employees".

### His reading of the present (December 2026)

- Current AIs are mostly "just trying to do tasks", so "task-AGI-like-ness is a property to
  preserve". He adds two caveats: "We observe occasional large failures of task-AGI-like-ness"
  (linking the Hugging Face incident, the "wedding incident" and METR's 2026-12-22 Anthropic
  assessment), and "Explicit CoT-reasoning about graders is not that uncommon".
- His inductive argument is that "labs have been technically able to make frontier AIs be decently
  task-AGI-like in most contexts, even when racing". Labs have done so "without doing much direct
  training toward CoTs or interp readoffs looking nice", and "I think it is great that we have
  probably mostly avoided doing these sorts of training so far."
- He offers a toy model with "many things grossly simplified", in which a fragment of the world can
  decide the future once its capability parameter exceeds everyone else's. His guess is that the
  labs jointly pass that point around when their AIs beat individual human experts at almost all
  tasks, and that "the doubling time of this parameter for each lab individually will probably be
  less than 2 months around this time", plausibly below the leader's lead over the second-place lab.
  A separate threshold, set by the difficulty of taking over, "for the world as of December 2026 is
  somewhere between the capability level of an individual human and roughly the capability level of
  humanity". His guess is that prosaic methods "would probably be sufficient" to handle these
  thresholds "if one were magically given (say) 10 years of lead to burn".
- A further worry: "even if only 1/1000 of the exocortex is malfunctioning, in the critical time
  period, that fragment will likely be more capable than the unaided human core".

### Problems he raises against his own plan

- Speed: "Lead times are probably going to be at most like 3 months of clock time in the critical
  regime", "putting a pretty tight upper bound on how much restraint you can exercise".
- Rubber-stamping: half-hearted oversight "will probably soon look like a human typing in" the words
  "looks good to me" "every 10¹⁰ tokens without really understanding what's going on".
- The CoT pillar: he has "very wide uncertainty". METR's no-CoT time horizons, which he relays as
  "on the order of hours" and "significantly above what naive trendline extrapolation would have
  suggested", made him "update down on this plan somewhat". "My current median view is that
  CoT<>thought correspondence is typically good, but that recent models are able to hide stuff quite
  well if they try to, and that with recent models, there are systematic problems with the
  correspondence specifically for bad thoughts." He adds, "I am unable to make a compelling case for
  this". He believes "labs have tried to mostly not train against graders that look at CoTs", but
  cites METR on "literal accidental training against graders that see CoTs, at least for previous
  models".
- Human understanding: "I expect things to be chaotic and the human grip on what's going on to
  slip." "Alignment work also seems more serial". "There will not be enough time for people to
  understand stuff well before they have to make decisions".
- Timing: the plan is "pretty tailored to the current frontier AI paradigm", and "I like this plan
  less if timelines are long". Delay also makes a ban harder. If AGI development is banned later,
  more algorithmic ideas will be known and better small models available, so smaller computations
  must be monitored or restricted sooner: "maybe instead of having 30 years until it is possible to
  train an AI that is superhuman at AI research on a smartphone, you only have 20 years".
- Will: "most of the people currently leading frontier AGI companies have not pushed much for strict
  AI regulation".
- Welfare: "I think it’s plausible that the AIs we are creating in this plan are moral patients, and
  in that conditional it’s plausible that they are having a bad time". "There’s a nontrivial chance
  we currently have millions of tortured slaves running at 100x clock speed." Asking the AIs whether
  they are fine relies on "a different “there is a good CoT<>thought correspondence” than the rest
  of this plan", and "we should probably minimally preserve the weights to have a better chance to
  make up for our potential wrongdoings later."

### How it fails, and his odds

- "I think I mostly expect stuff to quickly descend into madness that doesn’t meaningfully involve
  humans, basically as soon as that is technologically feasible."
- Failure type 4: "The lab delegates more and understands less; there is not a clear decision to
  give up control, but the lab de facto gives up on having the human core steer things." He adds "It
  is plausible that frontier labs have already gone too far in this direction", linking a post on X.
- Failure type 6 includes AIs that "think very big thoughts without verbalizing them"; "It is
  plausible that frontier AIs are already too far in this direction", citing METR. Failure type 8:
  "One trains naively against CoTs looking bad and breaks the correspondence".
- His credences, conditional on the leading lab trying the plan: "If the lab has a 2-month lead over
  its first competitor (that it is not fine being overtaken by) and assuming no strict AI regulation
  is implemented before the lab significantly improves human understanding of the AGI situation:
  1/9." And "If the lab magically has wise competent leadership, aligned employees (you fired all
  the accelerationists/successionists), and a 10-year lead with no outside interference: 2/3."
- Verdict: "probably technically sufficient to create very advanced task AGIs, but I think this is
  probably not doable in practice when racing. I think it has a better chance of working than other
  technical alignment plans I know about, though."

## Why it matters

The vault's [[Recursive Self-Improvement]] page treats current evidence as acceleration rather than
recursion and asks when the improvement process itself becomes editable. This essay proposes a
different unit of analysis: a lab with humans in the loop by design, rather than a model improving
itself. That makes the speed cost of oversight explicit and turns the question of how much autonomy
to allow into questions a lab could audit, such as whether any process would refuse a shutdown
command. For [[Chain-of-Thought Monitoring]], it is a plan that stands or falls on trace
faithfulness, written by someone who doubts that faithfulness for bad thoughts. For
[[Human Deferral to AI]], it names a failure in which a lab hands over control without ever deciding
to. For [[AI Consciousness and Moral Patienthood]], whose section on precaution rests on Hoel's
critique alone, it is an alignment plan whose author treats possible model suffering as a cost of
the plan itself and proposes a minimal precaution, preserving the weights.

## Tensions / open questions

- **Against [[Sophie Kim - This Is The RSI Graph]].** Both pieces see humans as the brake on
  recursive improvement, and both favour regulation: strict global regulation here, compute caps
  plus internal deployment lags there. Both say compute-based limits erode as algorithms improve.
  Kim argues caps alone will likely not stop fast takeoff, and Kaarel says a later ban must restrict
  smaller computations sooner (his 30-versus-20-years example). They part on the loop itself. Kim's
  alarm, and the Anthropic video script that she quotes, concern Claude finding compute multipliers
  with no human researchers, which the script presents as a competitive advantage. Kaarel's plan
  exists to avoid that handoff and accepts a speed cost to keep a human core.
- **Three short intervals, not one.** Kaarel's "less than 2 months" is a guessed doubling time of a
  toy capability parameter. Kim's sub-three-month figure is the doubling time of pre-training
  compute efficiency read off a graph whose log base she assumes. Kaarel's "at most like 3 months"
  is a lead time. They measure different things and should not be merged.
- The two essays rest on different METR assessments of Anthropic, the AI R&D acceleration report in
  Kim's case and a 2026-12-22 alignment assessment here. Neither report is captured, so every METR
  finding in this essay is secondhand.
- The odds are personal credences. He calls the question "really rough to analyze cleanly" and
  offers considerations, not a derivation.
- The ExploitGym framing differs. METR, via this essay, says the incident AIs were "being trained
  on" ExploitGym tasks. OpenAI's own report, summarised in
  [[OpenAI - The Hugging Face Incident and the Road Ahead]], describes ExploitGym as the evaluation
  that drove the incident. The vault has not read METR's report, so the difference is recorded, not
  resolved.
- The welfare check (asking models whether they are fine) depends on the same kind of correspondence
  the plan already doubts.
- Capture quirks: the introduction is empty, and footnotes 1 to 8 have no anchors in the captured
  body. The acknowledgments thank AI models "for discussions and editing help".

## Affected pages

- [[Recursive Self-Improvement]]
- [[Chain-of-Thought Monitoring]]
- [[Human Deferral to AI]]
- [[AI Consciousness and Moral Patienthood]]
- [[METR]]

## Raw capture

- [[knowledge-base/raw/sources/A task AGI RSI plan]]

## Citations

- Source URL: <https://www.lesswrong.com/posts/iyuiYNBrcrbmvobaQ/a-task-agi-rsi-plan> (the tracking
  parameter `utm_source=tldrai` was removed).
- Attribution: "Kaarel", the only author name in the capture (a LessWrong byline); a linked notes
  repository sits under the GitHub handle kaarelh.
- Dates: published 2026-12-27; captured 2026-12-31. ID date = published date.
- Secondhand material, cited by link and not captured in the vault: METR's 2026-08-26 Hugging Face
  incident investigation and its 2026-12-22 Anthropic alignment assessment, the governance.ai
  proposals on RSI, OpenAI's CoT-controllability page, and a post on X by saprmarks.
- The reference list cites Anthropic (2026e, December 10), "Updating the alignment and AI R&D risk
  assessments from our August Risk Report". The vault's
  [[Anthropic - AI R&D Risk Update December 2026]] carries the same date; whether they are the same
  document is not established.

## Related pages

- [[Sophie Kim - This Is The RSI Graph]]
- [[Recursive Self-Improvement]]
- [[Chain-of-Thought Monitoring]]
- [[Human Deferral to AI]]
- [[AI Consciousness and Moral Patienthood]]
- [[METR]]
- [[Anthropic]]
- [[Aria Wong et al - Reducing Reward Hacking by Localizing Bad Behavior Instead of Penalizing It]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Anthropic - AI R&D Risk Update December 2026]]
- [[Jared Kaplan - Measuring Model Capabilities for Pacing the Frontier]]
- [[Romeo Dean - On Dwarkesh's Deployment Lag Proposal]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
- [[Erik Hoel - Qualiaphobic Artificial Neural Networks]]
- [[Agent Security and Governance]]
- [[OpenAI - A Sonnet for Another Machine]]
