---
title: "What a Robot Does with a Billion Tokens a Day"
source: "https://whattotelltherobot.com/p/what-a-robot-does-with-a-billion?utm_source=tldrai"
author:
  - "[[David Watkins]]"
published: 2026-12-28
created: 2026-12-30
description: "Why Micron’s \"Robot RAM\" pitch and the AI industry’s sudden interest in robotics are really about the same problem."
tags:
  - "clippings"
---
### Why Micron’s "Robot RAM" pitch and the AI industry’s sudden interest in robotics are really about the same problem.

*While writing this blog post I spun up a training job for SGS with my favorite Kinova Mico and by the time I was done writing the post I had this video doing things I could never have imagined being done so quickly during my Ph.D., even in sim*

On December 24, Gamers Nexus published a video called [Micron's Next Big Memory Scam: Robot RAM “Demand”](https://www.youtube.com/watch?v=U6nmgTvAfgg&utm_source=chatgpt.com). The summary is straightforward. Micron is posting gross margins north of 86% while tightening supply on consumer memory, and its pitch to investors for why memory prices will stay high even if data center demand cools off is humanoid robots. According to [Micron’s December earnings presentation](https://s25.q4cdn.com/621799436/files/doc_financials/2027/q1/Q1-27-Earnings-Deck.pdf?utm_source=chatgpt.com#page=14), high-end humanoid robots require over 100 GB of DRAM and multiple terabytes of storage, something I have personally seen in robotics companies being a likely reality in terms of GPU and CPU based memory requirements.

If you work in robotics, your first reaction is probably to laugh. Your second reaction should be to pay attention.

Micron is not just inventing a convenient story to justify DRAM prices. They are reflecting a broader structural issue across the AI ecosystem: the industry needs a new source of rapid, compounding compute demand, and robotics is the next market segment positioned to fill that role.

## The Token Demand Problem

For the last few years, the AI infrastructure business model has relied on a simple assumption: token consumption will grow rapidly and indefinitely. Build the data centers, buy the GPUs and HBM, and customer demand will scale to match. The stakes are even higher for companies financing data center construction with debt and [depreciating GPUs over five or six years](https://s205.q4cdn.com/133937190/files/doc_financials/2025/q4/CoreWeave-Inc-FY25-10-K-7.pdf#page=97). Those economics depend on keeping the hardware productive long after the next generation of chips arrives.

The problem is that the most accessible customer segment, software developers and knowledge workers, is starting to look saturated. The developers who want to use coding agents are already using them. AI companies can still get incremental growth out of that market by running longer agent loops, generating more tests, or refactoring larger repositories, but incremental growth does not justify trillion-dollar infrastructure buildouts.

The data is already showing signs of this slowdown. [Apollo’s 2027 Data Center Outlook](https://www.apollo.com/content/dam/apolloaem/pdf/daily-spark/2026/dec/16/121626-DataCenters.pdf#page=49), pulling from the [Ramp AI Index](https://ramp.com/data/ai-index), showed U.S. business spending on AI tokens slowing to 1% to 3% a month between August and November 2026, down sharply from 87% monthly growth in March 2025. Median AI spend per employee actually ticked down slightly to $16.10 a month in November. Even on [OpenRouter](https://openrouter.ai/state-of-ai/2026), where raw token volume kept climbing, paid spend held roughly flat through the fall because caching and efficiency drove the average price per paid token down 84% in 2026. Apollo’s own analysts titled a recent note: "Slowing Token Spend Shows Compute Demand Isn't Unlimited".

When unit prices fall quickly and your core market plateaus, you have a growth problem. You need a new market segment with a much higher ceiling for token consumption.

As we argued in [Robotics Really Is Harder](https://whattotelltherobot.com/p/robotics-really-is-harder), robots have to process continuous streams of high-dimensional sensor data and produce actions at correspondingly high frequencies. The trillion-dollar question is how much of that computation will translate into billable tokens.

## Three Ways to Move a Robot

There are three overlapping approaches to programming a robot that are particularly relevant to this discussion.

- **Vision-Language-Action (VLA) models.** Train a visuomotor policy that maps observations and language instructions directly to actions, typically running locally on the robot.
- **Code as Policies (CaP) and agentic harnesses.** Let frontier models write, test, and compose executable control code, including calls to existing MPC solvers, perception pipelines, and learned policies.
- **Model Predictive Control (MPC) and classical modeling.** Engineers explicitly model the physics, dynamics, and constraints of the system and use those models to optimize trajectories at runtime.

All three approaches can benefit from sim2real and real2sim2real pipelines, where we reconstruct real environments in simulation, develop and test policies at computational speed, and transfer them back to physical robots.

My bet is that we are going to use all three together. A frontier model might write a controller that invokes an MPC solver to position an arm and a learned visuomotor policy to fold a shirt. The interesting question for AI labs is whether that frontier model needs to be called every time the robot folds another shirt.

Notice, though, which one of those three options frontier AI labs need to dominate the narrative: the one that keeps their models in the loop, consuming tokens continuously.

## Back-of-the-Envelope: How a Robot Burns a Billion Tokens a Day

If you take current state-of-the-art Code as Policies benchmarks and extrapolate them to a deployed robot, you can see why AI labs are optimistic about robotics, and where the math gets risky for them.

Recent benchmarks give us concrete numbers to work with. In [ACE-CaP-0](https://arxiv.org/abs/2611.16872?utm_source=chatgpt.com) (November 2026), researchers developed a working charger-insertion policy using between 730,000 and 1.09 million output tokens over 2.6 to 3.7 hours. In [CaP-Bench](https://arxiv.org/abs/2603.22435?utm_source=chatgpt.com), the multi-turn CaP-Agent0 configuration allowed [up to 66 language and vision-language model calls per trial](https://rho-robotics.github.io/?utm_source=chatgpt.com), with cube-stacking trials averaging 113.6 seconds.

These are illustrative scenarios. The benchmarks give us measured development costs, execution times, and maximum call counts. The context sizes, intervention frequencies, and sustained utilization rates are assumptions about what deployment might look like. If we include input context from camera frames, sensor histories, codebase state, and execution traces, we can start to estimate how many tokens a working robot might consume over a 16-hour shift.

[![Estimated daily token demand per robot. Best case, continuous frontier loop: ~800M to 1B tokens, from ~66 calls per 2-minute task at ~25k to 30k tokens per call for 16 hours. Medium case, reusable intermediates plus corner cases: ~5M to 12M tokens, from ~30 to 50 interventions per shift at ~150k to 250k tokens each. Worst case, compile or distill once: ~1M output tokens (~20M total) in development and zero runtime tokens.](https://substackcdn.com/image/fetch/$s_!JRs2!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcb370fc6-c373-463f-b59b-ba046e364e19_1950x2529.png)](https://substackcdn.com/image/fetch/$s_!JRs2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcb370fc6-c373-463f-b59b-ba046e364e19_1950x2529.png)

Estimated daily token demand per robot. Best case, continuous frontier loop: ~800M to 1B tokens, from ~66 calls per 2-minute task at ~25k to 30k tokens per call for 16 hours. Medium case, reusable intermediates plus corner cases: ~5M to 12M tokens, from ~30 to 50 interventions per shift at ~150k to 250k tokens each. Worst case, compile or distill once: ~1M output tokens (~20M total) in development and zero runtime tokens.

Look closely at the gap between the Best Case and the Worst Case.

In the Best Case, a single factory or home robot really does become a billion-token-a-day consumer. Every robot is worth dozens of heavy software engineering users on an API bill.

In the Medium Case, the engineering starts to crystallize. Teams build useful structural intermediates that transfer across a product category with minor bespoke adjustments, and they only call the frontier model when an edge case comes up. That is still a meaningful recurring revenue stream, but it is two orders of magnitude smaller than the continuous-inference scenario.

In the Worst Case for AI labs (which is actually a great outcome for robotics engineers), you only need the frontier model to solve the problem once or twice. We are already seeing this in the research. Systems like [RHO](https://rho-robotics.github.io/) and ACE-CaP-0 front-load the LLM search during development and ship frozen policies that achieve 70% to 92% success with zero LLM calls in the control loop. Better yet, you can use simulation rollouts to distill compact VLAs, which is something I have seen firsthand with Ti0.1 and π₀-style work. That turns expensive frontier reasoning into lightweight, generalizable intermediates that run locally at low cost.

There is a particularly interesting result buried in [Figure 4 of the ACE-CaP-0 report](https://acerobotics2025.github.io/ACE-CaP/reports/ace-cap-0/?utm_source=chatgpt.com). The authors compared three different ways of developing a policy for the same charger-insertion task.

[![ACE-CaP-0 charger-insertion benchmark, listing output tokens, development time, and real-world success. Real-world only: 730K tokens, 3.7 hours, 86.7% success. Sequential real2sim2real: 1.86M tokens, 3.5 hours, 0% success. Simulation on demand: 1.09M tokens, 2.6 hours, 100% success.](https://substackcdn.com/image/fetch/$s_!ONt-!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2bb43b1c-5169-43ae-9d1a-19de1ab7f25b_1950x921.png)](https://substackcdn.com/image/fetch/$s_!ONt-!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2bb43b1c-5169-43ae-9d1a-19de1ab7f25b_1950x921.png)

The approach that consumed the most tokens failed every single real-world evaluation. The simulated environment provided cleaner visual and depth information than the physical robot could actually observe, and the resulting policy failed to grasp the plug.

I’ve noticed something similar when I ask models to design mechanisms. They seem much more comfortable with legs and bicycles than with mechanisms for manipulating objects. My guess is that the models may have benefited from internal test harnesses for locomotion. You can put a design in simulation, train a controller, and score it on how well it gets around a course. A well-defined manipulation task, like picking up a peg and inserting it on a NIST board, gives us a way to try the same thing with grippers. If SGS can help train a controller for each candidate, we can compare grippers on how reliably they do the job.

That search could burn a lot of tokens during development as models propose and revise designs. Once a team ships a gripper and a controller that can run locally, each deployed robot can repeat the task without calling the model. For the AI labs, that could mean a burst of token demand during development with little recurring demand from the deployed fleet.

I think this is going to be a recurring theme in robotics. How you structure the learning problem, what information you make available to the agent, and when you choose to use simulation can matter considerably more than how much inference you throw at the problem.

## The Hype Feedback Loop

It would be easy to frame this as hardware and AI companies forcing a bad narrative onto robotics. Micron's 100 GB Robot RAM pitch and the AI labs' need for a new growth story are very real.

That is only half of what is happening, though.

Unlike traditional robotics incumbents, who are understandably slow and focused on reliability, safety, and deterministic control, the new wave of robotics startups is genuinely excited about how much more capable robots are becoming because of these tools. Honestly, I am too. Having frontier models that can synthesize policies, bridge perception gaps, and speed up simulation-to-real pipelines is a real technical step forward.

That genuine excitement creates a feedback loop. New robotics companies lean heavily into frontier models to demonstrate new capabilities. AI labs point to that activity as proof that physical AI is the next major driver of token demand. Valuations climb, and memory makers like Micron get to tell Wall Street that every humanoid robot is going to need a workstation's worth of DRAM.

The irony is that Micron might be right about the memory and the frontier labs might be wrong about the tokens.

Every robot we ship might need a workstation’s worth of DRAM precisely because we figured out how to stop paying a frontier model to fold every shirt.

---

∙