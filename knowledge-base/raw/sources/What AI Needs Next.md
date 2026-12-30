---
title: "What AI Needs Next"
source: "https://www.mixtureofexperts.co/p/what-ai-needs-next?utm_source=tldrnewsletter"
author:
  - "[[Annelies Gamble]]"
published: 2026-12-30
created: 2026-12-30
description: "Seven reflections after a year of speaking to a mixture of experts."
tags:
  - "clippings"
---
## 1\. More efficient ways to learn about the world

2026 made it hard to ignore Moravec’s paradox. What humans find hard and what machines find hard are still very different. AI solved or disproved more than a dozen open Erdős problems but still can’t reliably fold laundry.

[![](https://substackcdn.com/image/fetch/$s_!S8HE!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4610915e-95bf-4e74-b14c-97f053a3d69f_1920x1080.png)](https://substackcdn.com/image/fetch/$s_!S8HE!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4610915e-95bf-4e74-b14c-97f053a3d69f_1920x1080.png)

Every math benchmark built to stump AI has been solved in turn, each faster than the last. The newest one, made of open Erdős problems, started 2026 at zero and is already above a third. Source: [epoch.ai/benchmarks](https://epoch.ai/benchmarks)

“We’re never going to get to human-level AI by just training on text,” [Yann LeCun](https://www.mixtureofexperts.co/p/ai-for-the-real-world-a-conversation) told me. “If you want a system to act intelligently, it has to be able to predict the consequences of its actions.” His proposed alternative is the Joint Embedding Predictive Architecture (JEPA). Instead of predicting every pixel, JEPA is about learning an abstract representation of the world and predicting what happens next in that representation.

[Adam Marblestone](https://www.mixtureofexperts.co/p/whats-worth-reading-off-a-brain) also thinks something is missing, but believes it’s more about the objective (what a system is rewarded for) rather than the architecture. On the [Dwarkesh Patel](https://open.substack.com/users/4281466-dwarkesh-patel?utm_source=mentions) [podcast](https://www.dwarkesh.com/p/adam-marblestone), Adam argued that the field has neglected the role of specific reward functions. Machine learning gravitates toward mathematically simple objectives, like predicting the next token. His hunch is that the brain works the opposite way. Evolution itself only rewards survival, but over millions of years it built a brain that comes with many specific reward signals of its own: [many different ones for different regions, switched on at different stages of development](https://arxiv.org/abs/1606.03813). Those are what guide learning within a single lifetime. In my conversation with him, we talked about what those early rewards might be. “Am I making eye contact with the parent? Am I finding novelty? Am I controlling my environment? These are all things that the brain probably has to have some way of detecting and rewarding,” Adam said. A child is able to learn so much from so little, perhaps because the rewards tell it what to care about and when.

[Greg Kamradt](https://www.mixtureofexperts.co/p/measuring-the-road-to-agi) is president of the ARC Prize Foundation, which measures intelligence by how quickly a system picks up a skill it has never seen. “Once AI is able to learn at the efficiency of a human, then we have AGI,” he told me.

## 2\. Faster verification to keep pace with discovery

Progress across a lot more fields is going to suddenly start flipping in the way coding did a couple years ago and math did this year. But in fields like biology, that progress is going to be bottlenecked by downstream verification, which depends on things AI doesn’t directly impact, like experimental capacity and, for clinical applications, regulatory review.

In September, Google, Google DeepMind, and MIT FutureTech published a study, [AI in Science: Early Insights](https://ai.google/static/documents/AI-in-Science.pdf). [Mihai Codreanu](https://www.mixtureofexperts.co/p/the-next-bottleneck-in-ai-for-science), who co-led the study, told me AI helps scientists save time, but part of that time goes back into checking the model’s work. “Even if models get very good, we’ll still need humans to validate them,” Mihai told me. AI has sped up how fast we can come up with new hypotheses, but this only matters if verification can keep up.

[![](https://substackcdn.com/image/fetch/$s_!C35d!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F12e84f96-d9d3-4dd2-85e1-f23b1e8d26a5_1172x460.png)](https://substackcdn.com/image/fetch/$s_!C35d!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F12e84f96-d9d3-4dd2-85e1-f23b1e8d26a5_1172x460.png)

Among surveyed scientists, 44% report that their main bottleneck has moved downstream, and 41% report a growing backlog of untested hypotheses. Among those saving time with AI, nearly half spend more than a quarter of that saved time verifying its outputs. Source: [ai.google/static/documents/AI-in-Science.pdf](https://www.google.com/url?q=https://ai.google/static/documents/AI-in-Science.pdf&sa=D&source=docs&ust=1798487924456394&usg=AOvVaw35SYPUFYSesRhjL_a-r7iZ)

This is one reason why [Recursive](https://recursive.com/) is starting with AI research, where experiments run on computers and scale with compute. Co-founder [Tim Shi](https://www.mixtureofexperts.co/p/building-recursively-self-improving) told me that in fields like biology or [physics](https://www.mixtureofexperts.co/p/pinns-neural-operators-and-the-future), “validation is expensive and you have to pick and choose which idea to validate.” He also thinks it’s only by having many different directions that you can actually discover something unexpected. “That’s why you want to simulate a community of scientists,” he told me. The goal is to encourage “curiosity in the model” and have it “explore a wider space of possibilities.” But by giving agents a wider space of possibilities and more freedom to experiment, evaluation becomes harder. That’s why Tim believes that “defining \[a grading\] rubric is going to be the key component of RSI.”

Verification is even harder in the physical sciences because the experiment used to check a result is itself hard to reproduce. [Anna Marie Wagner](https://www.mixtureofexperts.co/p/sciences-observability-problem), co-founder of [Transfyr](https://www.transfyr.ai/), described a simple serial-dilution exercise in which most participants, including experienced scientists, miss a 5% window for accuracy and precision. There is so much variation that a written protocol doesn’t capture. As she put it, “we would get data sets where the model was better at recognizing what lab did an experiment than what the experiment was designed to measure in the first place.”

Up until now, most advancements in AI for science have focused on the parts of science that were already digitizable, such as sequences and molecular structures. That’s great progress, but it doesn’t address the physical problems that determine whether a drug succeeds in a human or whether it can be manufactured at scale. These problems continue to stymie progress and keep innovations from getting out of the lab.

## 3\. Organizations redesigned around AI capabilities

In [Pablo Lubroth’s interview of Jack Scannell](https://decodingbio.substack.com/p/a-conversation-with-jack-scannell), Scannell references an analogy from David Shaywitz to the early electrification of factories during the Second Industrial Revolution. Even decades after electric power arrived, many factories kept their layouts, which had been built for steam. They simply bolted on the electric motor, and saw almost no improvement. Only once they redesigned their whole floor around the new power source did they reap the benefits.

It feels like [we’re at a similar point in the AI revolution](https://www.mixtureofexperts.co/p/redesigning-around-a-new-power-source). We’ve invented the AI equivalent of the electric motor, but we’re still bolting it onto layouts built for steam.

[Praveen Rao](https://www.mixtureofexperts.co/p/manufacturing-is-a-jenga-problem), Global Director of Manufacturing at Google Cloud, described a progression “from systems of engagement, systems of record, to systems of intelligence, to systems of action. The diagnosis needs to lead to treatment, another measurement, and confirmation that the patient improved,” he said. The system needs clear boundaries around the actions a model can propose and the conditions under which those actions can execute. “It’s a contract between the AI tool and the systems of record that’s providing this input,” he said. Human authority has to be explicit, too. “You empower your people to have the kill switch,” he said. “That’s how you hold people accountable as well.”

[Shiv Trisal](https://www.mixtureofexperts.co/p/why-ai-capability-isnt-always-translating), Global Industrials and Energy GTM Leader at Databricks, referred to the people bridging disparate systems as “human middleware.” People spend time learning tools and changing their routines. “Your productivity actually drops before it goes back up,” he told me. “The question is how many places in the organization can you afford that to happen?” Companies need to be selective about where they implement AI, and how many changes they make at once.

[John Hart](https://www.mixtureofexperts.co/p/the-future-of-new-manufacturing-building), head of MIT’s Department of Mechanical Engineering and co-lead of MIT’s Initiative for New Manufacturing, believes good-enough tools already exist for many steps in a workflow like making an injection mold, “but I don’t know if we’re fully absorbing that potential yet,” he said. He used to imagine one giant model that could take a design all the way to a finished part. “Now I think more about how the workflow can be decomposed into the different operations represented by tailored models and agents, and orchestrated at scale,” he said.

We’re in the midst of a major revolution, one I believe will eventually dwarf the Industrial Revolution by orders of magnitude (some people say it already has). AI is the new power source. Because of it, we’re designing new molecules, discovering new materials, and simulating parts faster than ever. But how we reorient ourselves to translate those discoveries into finished goods and viable businesses is still an open question. I don’t think it will take as long as it took factories to redesign around electric motors, but I do think we’re only just starting on the hardest part.

## 4\. More real-world deployments, which is how we get to better robots

Foundation models are quickly commoditizing baseline capability. I was talking to a group of robotics researchers earlier this week and they were all commenting on how incredible GPT-Ada is for robotics. The model alone is not where a robotics company can differentiate. But what the frontier labs can’t easily get is data from real-world deployments, and that’s what will set robotics companies apart in 2027.

The catch is that you can’t collect deployment data without deployments, and customers only pay for robots that work. As I wrote in [this essay with Saman Farid and Haomiao Huang](https://www.mixtureofexperts.co/p/getting-to-general-robots-that-dont), “The climb from general-but-unreliable to general-and-reliable happens off-revenue. In other words, if your general robot isn’t reliable enough for customers to pay for it, you have to fund that climb yourself. And without customer deployments, it’s very hard to know whether your internal benchmarks are accurate reflections of what will happen on a customer’s production line.”

[Ken Goldberg](https://www.mixtureofexperts.co/p/should-robot-generalists-get-off)’s answer for getting a robot reliable enough to deploy today is “good old-fashioned engineering”: constrain the environment, use known geometry, add fallback logic and combine learned models with established methods. “You never think about uptime when you’re doing research,” he said, “but if the robot is going down even once a week, your customers are going to give you a lot of grief.”

That is why I think the path to general robots starts with robots that do a narrow set of tasks well. As Saman and Haomiao put it, “The winners of the LLM era were the ones who had the most data and the widest distribution. The winners of the robotics era will be the ones that start with narrow tasks that customers will pay for, then use the data from those deployments to expand. Over time, they will build toward a general robot while getting paid along the way.”

## 5\. A tight feedback loop between doing and learning

Companies that vertically integrate have the advantage of tight feedback loops. AI is enabling business models that previously may not have looked as attractive.

Manufacturing is one domain where this is true now more than ever. [Zane Hengsperger](https://www.mixtureofexperts.co/p/the-promise-of-the-ai-native-manufacturer) is building [Nox Metals](https://noxmetals.com/) around this idea. “Software companies are important, but vertically integrated factories are 10x more important,” he told me. Nox is an AI-powered metals supplier and modern metal service center. It sits between mills and machine shops, cuts metal to the sizes customers need, and is building software to optimize pricing, inventory selection, nesting, scheduling, and fulfillment. Nox sells metal at the end of the day, but it uses AI to drive prediction and optimization throughout the operation.

[Chemical synthesis](https://www.mixtureofexperts.co/p/americas-role-in-the-next-golden) is another. If we want generative AI to discover new drugs, materials, catalysts, and industrial chemicals, we need much richer data on what we can make, what we cannot make, what failed, and why. This data has to come from the systems that are actually trying to make new molecules. Those systems need to record what happens and feed the results back into the models. In other words, synthesis will unlock the learning loop.

More and more AI companies will look like manufacturers, suppliers and service businesses, because how much of the workflow they control will decide how much they can improve the end output.

## 6\. The power and infrastructure to scale

[Ben Pouladian](https://www.mixtureofexperts.co/p/stop-talking-just-about-gpus), founder of BEP Research, put it well when he told me, “Chips are scarce this quarter. Power is scarce this decade.” AI infrastructure comes online as a sequence, not a single event, so the idea of a single choke point oversimplifies how the stack gets built. One of the last things that goes into a data center is the compute hardware. “First, you need to actually build the thing and make sure there’s power and it works,” Ben said. Working backwards, you need software orchestration, racks, chips, cooling and electrical, construction, community acceptance, permitting, grid interconnection, powered land, and electricity. And then there is labor. Tradespeople take decades to train. “It’s purely physical, human, blue-collar labor,” Ben said. “You can’t spin it up like an AWS instance.”

[![](https://substackcdn.com/image/fetch/$s_!lrVL!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F283c6614-72ff-43db-8517-57fc1e08ce59_1240x1107.png)](https://substackcdn.com/image/fetch/$s_!lrVL!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F283c6614-72ff-43db-8517-57fc1e08ce59_1240x1107.png)

The forecast for how much power US data centers will need in 2035 has more than doubled in 15 months. Source: [research.contrary.com/cutting-edges/2026/electricity-has-become-bottleneck-ai-data-centers](https://www.google.com/url?q=https://research.contrary.com/cutting-edges/2026/electricity-has-become-bottleneck-ai-data-centers&sa=D&source=docs&ust=1798493858045797&usg=AOvVaw1YYAwIY5KT6tEHaEXZfvtQ)

My [conversation with Wayne Nelms](https://www.mixtureofexperts.co/p/the-next-commodity-market-building), co-founder of [Ornn](https://ornn.com/), added the importance of market infrastructure. “It’s all about trust. We have to make it a safer investment. And how do you do that? You have to provide risk mitigation tools,” Wayne said. We’re still in a supply-constrained market for compute. But my belief is that compute will become a commodity, just like oil, and just like oil, it needs market infrastructure so buyers and sellers can transact in a liquid market.

## 7\. Security

The topic I’ve explored the least this year that I think will matter the most next year is security. Finding security weaknesses got really easy this year, but [fixing those weaknesses didn’t](https://www.anthropic.com/news/glasswing-initial-update). Jensen Huang believes we need swarms of open models to defend against cyber threats. Anthropic has gone the other way, limiting its strongest model to a small group of defenders first. In 2027, we’ll see a lot more breaches, but we’ll also see a lot more incredible cyber companies getting built.

[![](https://substackcdn.com/image/fetch/$s_!M_4R!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F58bc6f66-60f4-45ea-b4e8-58feafc34243_1180x900.png)](https://substackcdn.com/image/fetch/$s_!M_4R!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F58bc6f66-60f4-45ea-b4e8-58feafc34243_1180x900.png)

Published software flaws jumped from 48,000 in 2025 to 124,000 in 2026. Source: [datahub.io/core/software-vulnerabilities-cve](https://www.google.com/url?q=https://datahub.io/core/software-vulnerabilities-cve&sa=D&source=docs&ust=1798487924458028&usg=AOvVaw0W8a2k9oytaZyGl_eWDWHk)

## 2027

Right now, the models are ahead of everything around them. Checking their work, reorganizing companies, deploying AI in the physical world, building power, and patching new security threats all move slower than the models improve. These slower parts are where the companies of the next few years will get built and these are the companies that will shape the future! I’ve never felt this excited and this overwhelmed about what’s to come.

*Author’s note: An LLM was used for light copy editing only (spelling, grammar, and clarity). Content, meaning, tone, and structure remain unchanged.*