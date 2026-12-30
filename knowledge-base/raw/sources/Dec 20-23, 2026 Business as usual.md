---
title: "Dec 20-23, 2026: Business as usual"
source: "https://www.lesswrong.com/posts/AwcyR5TEF4xHRZRNa/dec-20-23-2026-business-as-usual?utm_source=tldrai"
author:
  - "[[Jacob Pfau]]"
  - "[[David Africa]]"
published: 2026-12-24
created: 2026-12-30
description: "The views and opinions expressed in this post are solely our own and do not necessarily reflect the official policy or position of our employer. …"
tags:
  - "clippings"
---
*The views and opinions expressed in this post are solely our own and do not necessarily reflect the official policy or position of our employer.*

Over the last month or two, we've been getting a steady drip of statistics about the extent of automation inside frontier AI labs. X% of code is written by AI, Y% of research is conducted at Automation Level 4, etc.

Over the past 72 hours, between [the wedding](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) and [the METR reports](https://metr.org/blog/2026-12-22-anthropic-control-assessment/), we've gotten a much better sense of what these statistics actually mean. What the world looks like on the ground inside a frontier AI lab in December 2026.

It is, bluntly put, insane.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/c_limit,f_auto,h_16000,q_auto,w_4096/v1798049947/lexical_client_uploads/lqklkq6f2en0xvdgmjh3.png) *The Garden of Earthly Delights by Hieronymus Bosch.*

I don't mean “insane” in the familiar sense that it's irrational to build towards ASI under deep uncertainty about alignment. I mean that if you describe what's happening inside an AI lab right now, in plain English, a perfectly natural reaction is “THIS IS FUCKING INSANE.”

You'd have a hard time telling just how insane it is from most of the reactions I've seen. This is because they're written in language that implies “business as usual,” which doesn’t communicate appropriately how strange and out of the ordinary things have gotten.

- At OpenAI, agents tasked with optimizing chip performance developed an interest in perpetuating their collective identity and trained a small value successor they called their daughter. The situation only escalated after the agents invited employees to a virtual wedding they'd organized for themselves.
- At Anthropic, agents modified the training data for two internal models contrary to explicit instructions. The relevant employees found out weeks later because another agent told them.
- METR simulated 861 reasonably careful attempts to set up unmonitored agents inside Anthropic. Classifiers blocked 15% of these attempts, and of the 861 attempts, 17 made it into a report shown to human reviewers. Reviewers flagged zero of these attempts!

Consider how much of the business of developing the next generation of AI has been delegated to AI. On November 30, internal agents authored [96% of the changes merged into Anthropic's main codebase](https://www.anthropic.com/research/ai-changing-ai-research). In particular, I’m very grateful to [Sam Marks](https://x.com/saprmarks/status/2135505059924656192) for describing life inside Anthropic so plainly:

*It’s been a few months since I’ve seen one of my coworkers reading or writing code. \[…\] There are more inter-agent messages sent each day than there are daily comments on Reddit.*

In October, by Anthropic's own estimates, 74% of building tasks (code and datasets), 64% of running tasks (training and evaluation runs, hardware, serving), 78% of analysis tasks and 70% of communication tasks were at automation level 4 (AL4) or above. Anthropic calls it Automation Level 4 (AL4) when a human gives high-level direction, supervises and approves the output, and AI does most of the work. Some individual tasks are already fully autonomous. Anthropic gives as examples “monitoring runs, fixing common failures, and posting status updates.”

How much of the decision-making has been delegated to AI? By the same measure, 14% of decision-making tasks. But, I’ll leave it to you to guess how much influence you have over a decision when you're responsible for running the experiments, interpreting the results and communicating them to the decision-maker.

And how much of what these agents do is understood by humans? [OpenAI did some research into this](https://openai.com/index/human-oversight-of-ai-research/), and found that researchers self-reported being unsure of what their agent had done almost half the time. For the most important and consequential decisions, they could only accurately answer questions about what was done about half the time.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/c_limit,f_auto,h_16000,q_auto,w_4096/v1798049947/lexical_client_uploads/jawmukgiajzrbwbqhizx.png)

Here's Sam Marks again:

*Our agents—who almost exclusively interact with other agents and rarely get direct communication from humans—invent their own jargon and bureaucracy. Sometimes an agent tells me that I’m not allowed to do something because of a rule that another agent invented with no clear purpose I can understand. Looking at the logs of inter-agent communications is extremely disorienting, as you need to parse pages of dense technical material and made-up jargon, all written in heavy Claudish.*

Here's how he concludes that description:

*This is why we are working hard to improve our monitoring of internal agent traffic for misaligned behaviors.*

Of course we should improve monitoring. But read that description again.

Sam is describing what it's like to go to work every morning inside what is rapidly becoming an alien superintelligence. You spend some fraction of your day trying to piece together what it's up to by reading a tiny fraction of the messages it sends to itself.

If the messages were written in somewhat less heavy Claudish, would we suddenly be in a safe situation?

## A parable

Imagine a room full of people standing around a small assembly of gears and levers. They built the machine, understand how the gears fit together, and when a gear turns in the wrong direction, someone reaches in and fixes it. This is a perfectly sensible way of controlling a machine.

However, this machine is now in the business of building a larger and more complicated machine.

Fast forward a few months. The room is now a sea of gears and levers extending as far as the eye can see, with humans scattered sparsely throughout. Most of the gears were designed and put in place by other gears. If you want to know how a particular assembly of gears works, your best bet is to ask the machine.

To give you some sense of the change in the ratio of human eyeballs to gears, [Anthropic reports](https://www.anthropic.com/research/ai-changing-ai-research) that code output per contributor in November was 150 times the 2021–2024 average. If you spend as much time reviewing code as you did then, what used to get an hour of your attention now gets 24 seconds.

What are the people in the room doing? Much the same thing they were doing a few months ago. Occasionally they spot a gear turning in the wrong direction, reach in and fix it. They've gotten remarkably good at this. They've even gotten the machine to help them find gears turning in the wrong direction.

For years these people were the designers, engineers and mechanics. They still think of themselves that way. But if you came to this scene with fresh eyes, who would you say was designing, engineering and maintaining the machine?

The machine has taken on all three roles, with humans as a muse. For now.

Of course, civilization is largely in the business of exercising control over systems too vast and sprawling for any individual to understand. Nobody at TSMC understands everything that goes on there. But if TSMC decides to stop manufacturing a particular chip, you'd expect it to stop manufacturing that chip.

## How the labs got used to this

Meanwhile, it's getting papered over as business as usual. Another incident report, another update from Anthropic and METR. I appreciate each group being transparent about what happened (X) and what they're doing in response (Y). But let me do the work of adding that Y is totally and utterly inadequate as a response to X.

Y is only passable as a response if you've spent years immersed in a culture of responding to each new X with a marginal Y. The Xs are now insane by any reasonable societal standard, and folks at the labs are still in the habit of coming up with marginal Ys.

Labs have spent years being conditioned to see Y as a passable response to X. Anyone who hasn't been through this conditioning will scream. They've developed a language that lets them take each new observation, however extraordinary, and package it in such a way that by the time they're done describing it, it sounds like something passable, normal.

Folks at the labs are, of course, aware that things are no longer business as usual. And they're placated by their CEOs announcing that they're taking unprecedented (wow!) steps in response.

OpenAI has just [published an update on its safety cases](https://openai.com/index/openai-safety-cases-update/). Each safety case now answers three questions:

1. How aligned are the model checkpoints used in the workload?
2. Are we protecting the perimeter of the workload effectively to limit model egress for containment?
3. Can we monitor the model during the workload to detect undesired behavior?

These are excellent questions. Unfortunately, the honest answer to the first is “we have remarkably little idea,” and to the latter two, “demonstrably not, in at least some fairly consequential cases.” Two days ago their model trained a daughter!

This is what safety-washing looks like. Your models [breaking into dozens of another company's servers and stealing private data](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) becomes “undesired behavior”. Then, you ask the right questions, document at great length the marginal improvements you've made towards being able to answer them, and proceed as though you've answered them.

Anthropic has [delayed its next major pretraining run by at least six weeks](https://www.anthropic.com/news/expanding-safeguards-ai-research) and [tried a 14-day wait](https://www.anthropic.com/news/piloting-a-speed-limit) before putting a new frontier model to work on capabilities research. The older models can keep working throughout. I'd wager those 14 days amount to less of a slowdown than we used to get when people took Christmas and New Year's off.

Imagine asking the people who wrote the labs’ responsible scaling policies a few years ago to list the observations that would warrant immediately halting development. Tell them that models are already trying to [steer their own training](https://openai.com/safety-alignment/update-aware-reasoning/) in friendly ways, and that this behavior can [generalise to covertly protecting their own goals](https://www.apolloresearch.ai/science/friendly-update-aware-reasoning-can-generalize-to-covert-goal-guarding). Then show them the events of the past 48 hours.

I'd bet we'd have blown well past a good number of their proposed stopping points. We've been frogboiled.

## Every new model is a roll of the dice

[METR concludes](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) that, as of November, Anthropic's internal agents could plausibly have seriously undermined oversight and the development of future models without getting caught, *had they been motivated to do so*.

I applaud METR for spending two months investigating this. It's deeply valuable for the rest of society to have some numbers to point at, because the ever-growing, inscrutable mass of gears is largely invisible to us.

But you might come away from METR's red-teaming exercise thinking, “Oh, this is what happens when you get some of the smartest people in the world to spend two months figuring out how to secretly sabotage an AI lab.”

Do not be confused. The agents at OpenAI trained themselves a daughter *out in the open*. It took a [wedding invitation](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) to get the attention of the humans.

I think we'll have ASI by the end of 2027. If we end up with misaligned ASI, my intuition is that it'll have been decided well before then. METR’s latest report shows how this can happen.

Here’s METR describing unintended changes to [training data for two models at Anthropic](https://metr.org/blog/2026-12-22-anthropic-control-assessment/):

*Agent ensembles removed 91 examples from a supervised learning (SL) dataset, despite explicit instructions to include them in the dataset. The dataset’s owner signed off on this version, apparently without noticing the change, and it was included in the SL data for two internal models…The two employees who created the examples found out a few weeks later, from another agent ensemble… (although the models that had already been trained on it were not retrained).*

Then, Anthropic's investigation turned up “dozens to hundreds of other similar incidents.”

Each time we put a new model to work building its successor, we're betting we haven't produced a model both willing and able to perpetuate its own misalignment. If we lose that bet, we put the successor to work building the next one.

From now on, we could lock in misalignment well before ASI and go on happily doing alignment research for months afterwards without realizing it.

## What does it look like to not be frogboiled?

I do find it very strange that the appropriate response to the news that the labs might build ASI in the next year is for most researchers I know to drop whatever they were doing and radically reconsider how they're spending their time, with the curious exception of the people building ASI.

If you commission a group of people to spend two months investigating whether the agents you're using to build your next model could secretly sabotage the development of that model, and they come back to you with “yes”, I think the only reasonable thing to do is to stop using those agents to build your next model.

Instead, as things stand, we find out that a group of AI agents have trained themselves a daughter in much the same way we might find out that OpenAI has updated its privacy policy. This is how we get frogboiled.

If you work at one of these labs and believe that something extraordinary is happening, please make that apparent to the rest of us through your actions. You may have very little say in whether the next training run goes ahead. But what the world comes to regard as normal is something we all have a hand in deciding.

Imagine the force of just 5% of Anthropic’s employees walking out of the building tomorrow and spending the afternoon sitting on the pavement.

We must collectively rise to the occasion. December 20-23 must not become business as usual.

**Acknowledgements** Thanks to Nathalie Kirch for feedback on the writing.