---
title: "AI isn't only getting better at maths and coding"
source: "https://benjamintodd.org/p/verifiable-tasks?utm_source=tldrai"
author:
  - "[[Benjamin Todd]]"
published: 2026-12-08
created: 2026-12-09
description: "AI isn't only improving at verifiable tasks like maths and coding, it's improving across the board."
tags:
  - "clippings"
---
The most common argument I hear against [imminent superintelligence](https://benjamintodd.org/p/ai-trend-extrapolation) is that AI is only improving at “verifiable” tasks – tasks where we can quickly and accurately check if the answer is correct, like maths and coding.

If true, AI will end up superhuman in some narrow domains, but real world deployment and R&D will remain bottlenecked by softer, fuzzy skills, like social judgement, taste, strategic thinking, and creativity.

This confuses being *worse* at something and *not improving quickly.* But as far as I can see, AI is just a couple of years behind on harder-to-verify tasks, so these gaps will be filled in soon. Here’s why.

> In brief: there is rapid progress across the board, including in many tasks people think of as unverifiable. A few kinds of tasks might be improving more slowly than average (research taste, conceptual reasoning, creative writing), but probably still fast. This makes sense because verifiability is just a matter of degree – the standard techniques still work, they just take longer. AI also generalises from more verifiable tasks to less verifiable ones. Four more years of existing trends would likely create superhuman AI at many difficult-to-verify tasks, but it could happen a lot faster with the discovery of more efficient learning algorithms. And discovering these algorithms is probably itself a verifiable task, so could happen in as little as a year.

## 1\. Wherever we look, there’s rapid progress

There are many ways to define how verifiable a task is more precisely, but it’s difficult to find *any* kinds of tasks that aren’t improving rapidly, including in domains people think of as “unverifiable”. Here’s all the examples I can find.

Conceptual philosophical reasoning should be one of the least verifiable tasks – how would you even measure success? Enter [LMCA](https://conceptualreasoning.ai/lmca): a benchmark of over a thousand conceptual arguments in decision theory, philosophy and AI safety created by the non-profit Redwood Research. Experts are asked to evaluate each argument, assigning a score, AI models are asked to do the same, and the scores are compared.

We see steady, rapid improvement the last three years, and at the post-2023 trend, they reach parity with human experts in the first half of 2028.

[![](https://substackcdn.com/image/fetch/$s_!MhYb!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F56fa3905-a65f-4c2c-99a3-28264cbcf4e9_1316x764.png)](https://substackcdn.com/image/fetch/$s_!MhYb!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F56fa3905-a65f-4c2c-99a3-28264cbcf4e9_1316x764.png)

We see similar results on [another human-graded evaluation](https://www.lesswrong.com/posts/gAnqGRgQ2bQ4jcur6/redwoodbench-can-frontier-models-imitate-conceptual-ai) made by Redwood, in which AI models were asked to comment on google doc research notes about AI alignment research.

People sometimes say AI won’t be able to automate AI R&D because it lacks “research taste” i.e. “the ability to pick interesting problems to solve, design experiments, and interpret experimental results”.

But here’s [a benchmark](https://pzeroresearch.com/work/tasteval/) that attempts to measure research taste in AI research. The model is asked to design experiments to figure out how to optimise an outcome like fine tuning a model for a specific task. A model with better taste is able to spot more efficient experiment designs, and therefore use less compute to get the same level of performance, giving us a quantified measure of skill. Interestingly, performance on the benchmark accelerated around the start of 2026, just as [the acceleration in AI R&D started](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/).

[![](https://substackcdn.com/image/fetch/$s_!RXK5!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbfceed49-c434-4bff-b4ff-2d3fcae54849_1742x926.png)](https://substackcdn.com/image/fetch/$s_!RXK5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbfceed49-c434-4bff-b4ff-2d3fcae54849_1742x926.png)

Turning to typical white collar work: in the past, law would have been considered a domain that involves a lot of fuzzy expert judgement. But scores on law benchmarks are increasing rapidly. For instance Harvey LAB aims to be a [benchmark of realistic agentic legal tasks](https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark). These were so hard that in March 2026 [GPT-5.4 couldn’t complete any](https://www.vals.ai/benchmarks/hlab-v1) of them. But by November, [GPT-6.2 can do about 16%](https://www.vals.ai/benchmarks/hlab).

This is translating into deployment in the messy real world. Spending on AI for law applications increased about 3-fold in 2026.

[![](https://substackcdn.com/image/fetch/$s_!IZQa!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1049e37e-1d9f-43d5-bc31-647ff34d66f9_728x584.png)](https://substackcdn.com/image/fetch/$s_!IZQa!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1049e37e-1d9f-43d5-bc31-647ff34d66f9_728x584.png)

AI also started to make major inroads into financial analysis. Ken Griffin, CEO of one of the world’s largest hedge funds, went from saying in Jan 2026 that AI’s output was mostly “[garbage](https://fortune.com/2026/05/18/billionaire-ken-griffin-ai-garbage-depressed-dramatic-impact-society/)” to four months later [saying](https://x.com/FundamentEdge/status/2055675389767516544), “to be blunt, work that we would usually do with people with masters and PhDs in finance over the course of weeks or months is being done by AI agents over the course of hours or days.”

Financial modelling involves numbers, but it also requires a lot of judgement (e.g. what’s a sensible margin for a business, does this make sense given revenue projections). A year ago the models would make too many spreadsheet errors to be useful, but now they can often one-shot useful projections.

Writing a book is supposed to be a long-horizon, creative, messy task that takes several years to perform and therefore verify, but as of 2026, about 20% of books are over 25% AI-generated. And people are buying them: they account for about 10% of revenue, up from basically zero in 2023.

[![](https://substackcdn.com/image/fetch/$s_!_lZK!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fce960ef5-22bd-4572-8eac-be4d23050881_1302x476.png)](https://substackcdn.com/image/fetch/$s_!_lZK!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fce960ef5-22bd-4572-8eac-be4d23050881_1302x476.png)

When people are asked to rate the creative writing of different AI models side-by-side in [Text Arena](https://www.llmreference.com/benchmark/lmarena-text-creative-writing), we see a steady improvement at the frontier (despite a brief, much complained-about regression with Claude Opus 4.8).

[![](https://substackcdn.com/image/fetch/$s_!xNTG!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe07e06ec-b108-4447-a2e8-ab8533bb10eb_1600x900.png)](https://substackcdn.com/image/fetch/$s_!xNTG!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe07e06ec-b108-4447-a2e8-ab8533bb10eb_1600x900.png)

In 2026, in a [New York Times](https://smarterx.ai/smarterxblog/nyt-ai-writing-quiz-when-use-ai) quiz, readers preferred AI generated text to that from “legendary authors” – like Cormac McCarthy and Ursula Le Guin – over half the time.

Claude has recently gained the ability to one-shot [5-minute music videos](https://claudia.gallery/fable/), requiring narrative, creativity, and synchronisation between music, lyrics and visuals.

We’ve also seen rapid progress on [DesignArena](https://www.designarena.ai/leaderboard), a head-to-head comparison of models on front end design tasks.

(You can say AI is still bad at design and you hate AI music videos, but that is a statement about the *level* rather than the rate of improvement.)

[![](https://substackcdn.com/image/fetch/$s_!IZK3!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa5bd2cdf-b25e-45b6-af8b-ec0ea95f761c_1178x704.png)](https://substackcdn.com/image/fetch/$s_!IZK3!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa5bd2cdf-b25e-45b6-af8b-ec0ea95f761c_1178x704.png)

What about social skills? Dwarkesh Patel made a [benchmark based on the game Blood on the Clocktower](https://www.dwarkesh.com/p/clocktower), which, like Werewolf or Mafia, requires deception and strategy to win. Newer models crush older ones, and are improving quickly.

GPT-6 Astra has an Elo score over 400 points higher than Opus 4.6, which means it would be expected to win over 90% of the time against it. But Opus 4.6 was only released in February!

[![](https://substackcdn.com/image/fetch/$s_!Qksy!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F55d5a28f-32a1-4e97-8269-7c7fde67efee_1272x716.png)](https://substackcdn.com/image/fetch/$s_!Qksy!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F55d5a28f-32a1-4e97-8269-7c7fde67efee_1272x716.png)

In May 2020, you could chat to GPT-3, but it was obviously AI. By March 2025, GPT-4.5 could [pass the Turing Test](https://arxiv.org/abs/2503.23674). By December 2025, the best models were [more persuasive](https://arxiv.org/pdf/2606.16475) when chatting via text than world champion debaters.

History seems less verifiable than science, but AI has [started making](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical) discoveries in history too.

Maths and coding are taken for granted as “verifiable”, and it’s true that a single step of mathematical reasoning can be quickly verified. But let’s think a little more about what’s involved in recent breakthroughs.

To solve the Navier–Stokes problem, a team of AI agents constructed a proof about 100 pages long, which would have taken a human mathematician years to write, making multiple novel insights along the way, to prove something we didn’t already know, and that expert humans struggled to even understand.

In the past, creative mathematical insights would have been considered a hard-to-verify task. Moreover, AI has not solved thousands of Millennium problems during training. It’s learned to generalise from easier problems to harder ones.

Likewise within coding, models are now able to do things like build simple apps end-to-end based on a fairly vague specification. You can’t do this without many softer skills like planning, understanding user intent, and design. Anthropic said Claude has gone from [solving 40% to 90%](https://x.com/calebwatney/status/2119199717607211316) of internal open-ended judgement heavy engineering tasks over the last nine months.

And in the [Hugging Face incident](https://80000hours.org/hugging-face/), around a thousand agents were able to coordinate multiple streams of work over many days to carry out a real world cyber attack, even as human engineers attempted to fight back. They were totally unable to do anything like this a year ago.

Perhaps most importantly, no improvement on unverifiable tasks doesn’t make sense based on my experience using the models. The latest models seem clearly better on almost every dimension than the models even just six months ago, even on fuzzy skills like judgement, creativity, common sense, understanding complex social situations and so on.

For instance, o3 released in April 2025 was the first time I found an AI model useful for discussing real problems in my life, partly because it seemed to actually get what the issue was, and partly because it could instantly do thousands of Google searches about the topic at hand.

But just over a year later, [I posted about](https://substack.com/@benjamintodd/note/c-280133622) how it was still annoying to make decisions with the models, because they tended to get caught in circles. This could already be significantly addressed [by better prompting](https://substack.com/profile/7242130-dewi-erwan/note/c-280144350), but another four months later, I now notice AI can keep track of more considerations than I can, so I find myself tempted to defer to it on messy but low stakes questions.

While writing this post, I’ve only found two cases where AI wasn’t improving. The first was Anthropic’s [TASTE benchmark](https://alignment.anthropic.com/2026/taste/), an even harder evaluation of research taste in AI research.

[![](https://substackcdn.com/image/fetch/$s_!DJ2t!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb41c9024-be65-461f-aec8-d2bf88c44d22_1154x728.png)](https://substackcdn.com/image/fetch/$s_!DJ2t!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb41c9024-be65-461f-aec8-d2bf88c44d22_1154x728.png)

The second was a similar benchmark in [social science](https://freesystems.substack.com/p/benchmarking-ais-research-taste-in), which found AI is already better than human experts at experimental design, but isn’t obviously improving its ability to pick which questions to work on in the first place.

But the explanation could just be that AI can’t yet do the tasks in these benchmarks at all, which means we can’t yet clearly measure a trend. For instance, GPT-1 through GPT-4 would have all scored ~0% on the Frontier Math benchmark, but that didn’t mean they weren’t improving at maths.

In short, AI is improving almost anywhere we have measurements. You might reply that once a task can be measured with a benchmark, it’s already verifiable. That brings us to the next point.

## 2\. The correlation between verifiability and speed of improvement is weaker than people think

If AI were only improving at verifiable tasks, then the rate of improvement should decline rapidly the messier, more realistic and longer horizon the task; because these factors all make tasks harder to verify. But with just a few exceptions, this doesn’t seem to be the case.

METR’s [original time horizon benchmark](https://benjamintodd.substack.com/p/the-most-important-graph-in-ai-right) categorises AI models by the length of the longest tasks they can do from a set of ML research engineering, cyber, software engineering and computer use tasks. Time horizon doubled about every 3 to 5 months since 2024, and in the [second half of 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#overview) may be doubling every 1.5 to 3 months among [Anthropic’s internal models](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/).

When they [categorised tasks within their benchmark](https://arxiv.org/pdf/2503.14499) in terms of how messy they were (i.e. how clear the instructions and outputs were), they found AI was worse at the messier tasks, but *improving* just as fast.

[![](https://substackcdn.com/image/fetch/$s_!SEUV!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb5932a6a-3ffe-4966-8c80-2581939173f6_1348x1288.png)](https://substackcdn.com/image/fetch/$s_!SEUV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb5932a6a-3ffe-4966-8c80-2581939173f6_1348x1288.png)

Many say AI is only improving at benchmarks, but not real world work. This seems obviously untrue because the amount companies spent paying for frontier models has [been exploding](https://benjamintodd.org/p/ai-trend-extrapolation). It grew 6-fold in the first 9 months of 2026 as agentic models started to work, reaching over $100bn annualised. Businesses do not spend $100bn on AI if it’s not useful for real work.

But here’s also a [benchmark of difficult 10-30 hour remote work tasks](https://www.remotelabor.ai/) made of real tasks taken from the freelancing platform Upwork. We don’t only see rapid improvement, but also a ~3 month doubling time, similar to METR. (At that rate, the benchmark will saturate in around a year.)

[![](https://substackcdn.com/image/fetch/$s_!YJI9!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F06623c43-7fac-4b1a-b206-a3a097cdd024_1178x704.png)](https://substackcdn.com/image/fetch/$s_!YJI9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F06623c43-7fac-4b1a-b206-a3a097cdd024_1178x704.png)

In an evaluation of long term strategy and negotiation in which AIs run a [simulated vending machine over a year](https://andonlabs.com/evals/vending-bench-2), GPT-5.1 basically couldn’t make any money, while just a year later, GPT-6 could make around $20,000. [Claude, meanwhile, is running a real-world cafe](https://andonlabs.com/market).

OpenAI and Google DeepMind recently published data on AI’s performance at real-world AI research tasks. They found [AI could only complete 15-minute tasks with 80% reliability](https://x.com/BasilHalperin/status/2119541238856663473). This compares poorly to tasks in the METR benchmark, where AI could do 3h tasks in April, and probably [30h tasks today](https://x.com/ben_j_todd/status/2124139948437901721).

However, [the data is consistent](https://x.com/BasilHalperin/status/2119541251955372491) with the horizon doubling every 2-5 months, about the same *rate* of progress as METR. At the measured rate of a doubling every 2-5 months, 15-minute tasks become 1-16 hour tasks within a year. (And it could go much higher if the acceleration [METR has found](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) among Anthropic’s internal models continues.)

On 20 November, METR released a [new, harder time horizons benchmark](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#overview) (TH2). [They found](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#3b1-on-our-dataset-models-perform-worse-on-tasks-that-we-estimate-are-costlier-to-turn-into-rl-training-environments-even-after-controlling-for-task-length) the tasks costlier to build and score were improving about as fast as the easier ones (and also about as fast as the OpenAI tasks).

[![](https://substackcdn.com/image/fetch/$s_!w7jC!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69fe1aca-d1a7-4013-a890-b6b9fcfb8f8a_1774x1436.png)](https://substackcdn.com/image/fetch/$s_!w7jC!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69fe1aca-d1a7-4013-a890-b6b9fcfb8f8a_1774x1436.png)

OpenAI’s internal use of AI varies a lot depending on the kind of task, but is [growing everywhere](https://openai.com/index/research-acceleration-jagged-frontier/), including in prioritisation and design, suggesting it’s becoming more useful across the board.

[![](https://substackcdn.com/image/fetch/$s_!c5IT!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc6dd487d-1ae3-47c0-ad82-7ebeed2b8fd5_1728x1158.png)](https://substackcdn.com/image/fetch/$s_!c5IT!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc6dd487d-1ae3-47c0-ad82-7ebeed2b8fd5_1728x1158.png)

The research taste benchmark we saw earlier also has about a 3-month doubling time since Oct 2025.

### Are any tasks improving more slowly?

All this said, I think there is evidence for at least some correlation between verifiability and rate of improvement.

The clearest is that maths, perhaps the most verifiable domain, has improved even faster than average, with [time horizons maybe doubling every 1-2 months](https://x.com/ben_j_todd/status/2127445349887623600) the last year.

Second, in METR’s updated [time horizons benchmark](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#overview) (TH2), they split the tasks into more verifiable and less verifiable, in the sense of how easy they are to grade. They found the horizon for the more verifiable tasks was doubling every 1.6 months, compared to 2.8 months for an extended version of their original benchmark (TH1.1). And the *least* verifiable tasks are presumably improving more slowly than average (perhaps doubling every 3-10 months, though we don’t have a good measure).

[![](https://substackcdn.com/image/fetch/$s_!vsDc!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a3de3bf-c71d-4566-9e73-58aa1e7c97a4_1206x941.png)](https://substackcdn.com/image/fetch/$s_!vsDc!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a3de3bf-c71d-4566-9e73-58aa1e7c97a4_1206x941.png)

We also saw that in creative writing, Opus 5.5 is better than earlier models, but its Elo score is only about 100 points higher than the best model a year ago (Sonnet 4.5). This corresponds to winning ⅔ of the time in a head-to-head comparison: noticeably better, but a smaller gap than in other areas.

In addition, METR found that time horizons based on [Tesla’s self driving benchmark](https://metr.org/blog/2025-07-14-how-does-time-horizon-vary-across-domains/) were improving more slowly than average. This is some evidence that AI is improving more slowly at physical tasks compared to virtual ones.[^1] But we lack good robotics benchmarks, so it’s hard to be sure. And we’ve seen [rapid progress in robotics](https://lnkd.in/p/e7WSPMJC) over the last year, which has also been [faster than experts expected](https://benjamintodd.substack.com/p/almost-every-ai-forecast-of-the-last).

In sum, I think the picture is:

1. Most kinds of tasks are improving very fast (2-5 month doubling times)
2. The easiest-to-verify tasks are improving insanely fast (1-2 month doubling times)
3. The hardest-to-verify tasks are improving more slowly, but still fast (3-10 month doubling times)

Perhaps there remains some ineffable, rarefied set of tasks that none of these benchmarks capture and where AI is still not improving – picking research questions being the best candidate I’ve seen. But whatever the tasks are, the set appears to be rapidly shrinking.

Just a few years ago, people would have said experimental design, legal judgement, conceptual reasoning, creative insights and social understanding were all examples of unverifiable tasks, but we’ve seen AI is getting rapidly better at all of them. Why?

## 3\. There’s no such thing as “unverifiable” tasks

We can always get *some* data about success, so verifiability is just a spectrum, from easier to harder.

Verifiability matters because modern [AI systems are trained with reinforcement learning](https://benjamintodd.substack.com/p/the-case-for-agi-by-2030): they do tasks, and when they succeed, they are adjusted to be more likely to act in a similar way again. The more cheaply, quickly and accurately we can know if they’re succeeding, the better this process works.

To simplify a lot, it’s much easier to train an AI to write 1-hour essays than entire novels because a novel takes about 100-times longer to write. That means the training compute that could have been used to write 100 1-hour essays, and therefore to produce 100 positive or negative reinforcement signals, can only be used to write and grade one novel.

However, if you get 100-times more computing power for training, you can probably run the same process with novels too.[^2]

And even with something like a novel, you can create a reward signal based on human evaluations, AI trained to imitate human evaluations, and eventually based on real book sales, reviews and awards.

In practice, the effective compute available for AI training (more chips multiplied by algorithmic efficiency) is increasing about 10 times per year. In turn, AI could one-shot 1,000-word college essays in 2022, was starting to show up in real newspaper op-eds by 2025, and by 2026 can [just about](https://www.themoonlight.io/fr/review/lost-in-stories-consistency-bugs-in-long-story-generation-by-llms) write a coherent 8,000-word short story, including some that have [won literary prizes](https://www.discordiareview.com/p/cbc-prize-winning-poem-story-ai-pangram?open=false).

So we should expect current AI techniques to make progress on “unverifiable tasks”. It just takes more computing power and data, but inputs are also growing fast.

This could explain why AI is both improving rapidly outside of coding and maths, but hasn’t advanced as far elsewhere. It’s travelling at a similar speed, but along a longer road.

And there’s a second reason for the lag: the AI companies aren’t even really *trying* to do many of these tasks. The stated goal of Anthropic and OpenAI is to build an automated AI researcher, and then use *that* to build AIs that can do every other job. On the way, they just need enough applications to pay the bills, and they’ve already gotten this from coding agents. In contrast, there’s not much money in automating literary fiction.

Frontier companies could already gather better data and build custom training environments for much messier white-collar work (Anthropic just [replicated Microsoft Office](https://www.constellationr.com/insights/news/anthropic-rounds-out-its-office-ambitions-claude-sheets-whiteboards-and-more) as a side project), but that effort is better spent on the bigger prize of automating AI research itself.

## 4\. We should expect the models to generalise from more verifiable to less verifiable tasks (and they do)

The first reasoning models like o1 and DeepSeek-R1 were trained with a tiny amount of reinforcement learning on maths and coding problems. But from this, [general-purpose reasoning habits emerged](https://benjamintodd.substack.com/p/the-case-for-agi-by-2030), like reflecting on its answers, [backtracking](https://arxiv.org/abs/2510.07364) when wrong, considering multiple hypotheses, and so on.

[![](https://substackcdn.com/image/fetch/$s_!OKdt!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1c5bc9d-4a34-43b2-9d5d-beed9bba43b1_1272x794.png)](https://substackcdn.com/image/fetch/$s_!OKdt!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1c5bc9d-4a34-43b2-9d5d-beed9bba43b1_1272x794.png)

As a result, o1 also did better on legal benchmarks, despite probably not being given extra training on them. This makes sense. You can learn a habit like “double checking your answers” by doing maths, but that habit is also useful elsewhere.

More recently, we’ve seen AI has been able to generalise from solving maths problems with known answers, to solving genuinely novel problems. Many experts thought crossing this chasm [would take decades](https://benjamintodd.substack.com/p/almost-every-ai-forecast-of-the-last), but it only took a few months. Again, this is because the same skills are useful for both.

People have said that LLMs lack a “world model”, but in the last few months, frontier models have started to be able to do things like [drive real cars](https://www.linkedin.com/posts/benjamin-j-todd_gpt-6-astra-has-randomly-gained-the-ability-activity-7508881159641165824-_pNB) and [pilot drones](https://arxiv.org/pdf/2609.01404), despite never doing these tasks in the real world in training – an impressive example of generalisation.

If there were no generalisation, then we’d need to use a specialist model for every task. Instead, GPT-6 is dramatically better than GPT-4 at almost everything we can measure.

Indeed, a model’s score on one benchmark is [highly predictive](https://epoch.ai/gradient-updates/benchmark-scores-general-capability-claudiness) of its score on unrelated benchmarks, which isn’t what you’d expect to see if its skills weren’t general.

And general purpose reasoning and learning is clearly possible in principle. Humans [were trained at](https://www.dwarkesh.com/p/rsi) hunting and gathering on the savannah, but gained skills that eventually allowed us to understand quantum field theory. AI’s broad improvement suggests it’s trending towards similarly broad learning skills.

## 5\. Self-improving AI could quickly unlock the least verifiable tasks

Personally I think hacking away with current techniques for several more years could easily unlock most hard-to-verify tasks. Bigger pretraining runs definitely seem to help, but also simply doing more reinforcement learning, gathering more data, extending context windows, and creating better agent scaffoldings will help too.

But suppose you disagree. Maybe there is something fundamental current architectures lack, which will prevent AI from mastering hard-to-verify tasks any time soon.

The best candidate for this is probably something like in-context / continual / efficient learning. Human experts don’t only have general reasoning skills, they’ve also learned from lots of messy real-world experience in a particular domain with particular people. This is why it takes ten years e.g. to go from having a PhD to being a top semiconductor engineer, or become a partner at McKinsey.

AIs, however, often need to see [about a million times more data](https://www.dwarkesh.com/p/the-sample-efficiency-black-hole) than a human to learn the same task, and this data often doesn’t exist in sufficient quantities. The best they can do is to load what data exists into their context window, but this is only a couple of days long and makes inference much more expensive.

However, AI’s “training efficiency” has most likely been increasing rapidly over time, which means AI models have needed less data and less training compute to reach the same level of performance.

The chips used to train GPT-4 in 2023 could have been used to [train GPT-2 over 300,000 times](https://benjamintodd.org/p/the-case-for-agi-by-2030). In another four years from now, it’ll be dramatically cheaper to train GPT-6 than today. This will make it possible to rapidly spin up GPT-6-level models trained for specific contexts with less data. [The cost of inference](https://epoch.ai/publications/the-plunging-price-of-thought) for a given level of performance has plunged 90% per year, which also makes it cheaper to extend context windows.

So simply applying existing techniques to extend trends a few more years should create AIs that are far better at continual learning.

In the last five years, we’ve seen a progression from LLMs, to reasoning models, to agentic models, and we should at least expect similar advances the next five years. If continual learning is the bottleneck, then AI researchers will try to make architecture advances that tackle it.

And given the vast increase in intellectual effort going into AI research, there’s also a chance of a more fundamental breakthrough like the transformer, or the deep learning paradigm itself. If humans can learn skills with a million times less data than AIs, that shows that dramatically more efficient learning algorithms are possible in principle, and we might discover them.

In particular, many of the tasks involved in discovering better learning algorithms, like reducing pretraining loss, are [themselves verifiable](https://www.dwarkesh.com/p/rsi). So even if AI only improves at verifiable tasks, it should still boost certain parts of AI progress.

Recursive self-improvement, where AI speeds up its own research, could [compress 5 years of algorithmic progress into under 6 months](https://benjamintodd.substack.com/p/how-ai-driven-feedback-loops-could), rapidly taking us from the fixed models we have today, to general purpose learning agents, which can be dropped into a novel context, and figure out what to do on the fly, like humans can.

The only remaining blocker then would be real-world data (either for pretraining or to create a reward signal). Maybe while the AIs could in principle learn to do almost any job, [the data required wouldn’t exist](https://meagreprotestanthistory.substack.com/p/the-goodhart-singularity), and they wouldn’t have had time to go and try things in the real world to gather it. However, I don’t think this will be a big blocker for a few reasons:

- Enough pretraining data [may already exist](https://epoch.ai/publications/will-we-run-out-of-data-limits-of-llm-scaling-based-on-human-generated-data) to continue trends until at least 2030 at the old trend.
- The AI companies are only spending <5% of their budgets gathering data. This suggests it’s not the key bottleneck, and if it became one, they could spend far more money on it.
- With more computing power, it’s possible to quickly generate huge amounts of virtual data by having AI carry out tasks in games and virtual environments. This is also already happening, and AI itself could assist with this task (as well as other ways to gather more data).
- When general purpose agent AIs are created, there would be enough computing power to run at least hundreds of millions of them, who could then quickly gather real world data about whatever tasks they’re doing.

Imagine an AGI you can drop into a company and have it near instantly read every email and google doc, watch every zoom meeting that’s ever been recorded, interview every employee, engage in endless customer service, track every metric, and so on. When it comes up with new projects, it can monitor all this data to measure the effects. Within just a few months, the systems will already have superhuman amounts of real world data.

Maybe some things can only be learned over years rather than months. This would act as a modest brake on progress for that time. Or maybe not. Humans are able to do things like run companies or lead political movements in their 20s, without having done it before. At some point, AIs will have sufficiently good general reasoning, planning and learning skills to do the same. ([More here](https://www.forethought.org/research/data-bottlenecks).)

## Real-world impact is a lagging indicator

People often say: “if AI is so good, why hasn’t it automated more real jobs? Why is there so little real-world impact compared to performance on benchmarks?”

On the most verifiable tasks, we *are* seeing real-world impact. AI just delivered [25 years of mathematical results in under six months](https://defensesindepth.bio/quantifying-the-mathocalypse/), and is now expanding into physics and computer science.

Elsewhere it’s true it’s behind. Over most of 2026, AI could probably only autonomously do tasks that take a human expert three minutes to three hours, depending on the domain. Besides deployment lags, most jobs are not just a list of one-hour tasks, and a few gaps are enough to block widespread application (which is why I [predicted little employment impact over 2026](https://x.com/ben_j_todd/status/1943637351860695179)).

But impact often doesn’t grow in proportion to capability. Just as we saw coding agents take off in early 2026, cyber-attack agents in May, and maths research agents in October, we’ll probably see similar thresholds hit in other areas soon.

A model that can do 50% of a job is a useful tool that makes workers about twice as productive. But when the next advance means it can now do 90% of the job, it makes workers about 10x more productive, a huge gain. Then when it gets to 99% of the job, you get close to full autonomy, causing another huge gain. The human’s share is the bottleneck, so each step that shrinks it counts for more than the last.

Weak application today only tells you where AI is, not how fast it’s moving. Simply [extrapolating current trends](https://benjamintodd.org/p/ai-trend-extrapolation) gives us AI that can autonomously do a wide range of multiweek tasks within two years, as well as obvious effects on GDP.

Taking everything together, I agree certain hard-to-verify tasks are the best candidate for bottlenecking AI progress. It’s *possible* they won’t fall given another four years of progress, or even after recursive self-improvement starts in earnest. But I wouldn’t bet on it.

Real-world impact is a lagging indicator. If you wait to see it before taking AI seriously, it’ll be too late.

[^1]: Which might in turn be due to the expense involved in collecting data.

[^2]: It may take even more than 100x, but even if it’s 1000x or 10,000x it doesn’t change my basic point. Human-generated data could be another bottleneck, which I’ll come back to.