---
title: "Introducing Gemini Helium"
source: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
author:
  - "[[Koray Kavukcuoglu]]"
published: 2026-12-18
created: 2026-12-22
description: "Google introduces Gemini Helium to power high-volume workflows and coding tasks with lower latency and costs. See what's new."
tags:
  - "clippings"
---
Today, we’re introducing Gemini Helium — bringing best-in-class intelligence with speed and efficiency for high-volume workloads, parallel subagents, and complex everyday tasks.

Compared to Gemini Hydrogen, Helium delivers stronger performance with lower latency and cost. At its default thinking setting, it matches Hydrogen’s top intelligence score while using over 40% fewer output tokens. And in our internal live coding tests, it lowers estimated costs by 20% to 30% at medium thinking and completes coding turns up to two times faster at xhigh.

These gains carry straight into real-world work. It leads its class for multi-step business workflows, as seen on Zapier’s refreshed [AutomationBench](https://zapier.com/benchmarks) v1.5 where it scores 52.0%, even ahead of some larger frontier models. It is also built to run reliably at production scale, making faster, more targeted code edits, with 40% fewer developer cancellations or reverts in our live internal coding tests.

Helium also leads its class on the updated [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/) v5.1 with a score of 55 at its xhigh thinking level — up from 50 for Gemini Hydrogen, and behind only larger frontier models.

Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window. It is rolling out today in the Gemini API, [Google AI Studio](https://aistudio.google.com/docs/whats-new-gemini-helium), [Google Antigravity](https://antigravity.google/), [Gemini for business,](https://cloud.google.com/gemini-enterprise) the [Gemini app](http://gemini.google.com/), and for Google AI Pro and Ultra subscribers in [AI Mode in Google Search](http://aimode.google/).

## Fast, disciplined coding and subagent execution

![the evaluation chart showing benchmarks for Gemini Helium](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-helium__evals__table.gif)

Helium is built for high-frequency workflows and tool calls that would be too slow or costly on a larger model. Beyond speed and efficiency, it improves on Hydrogen across coding quality, agent discipline, and multi-step execution:

- **Everyday development and subagent tasks:** Helium excels in handling scoped edits, bug fixes, backend pull requests, UI iteration, and codebase investigations end-to-end. On [Arena’s Code Arena: WebDev](https://arena.ai/leaderboard/code/webdev) leaderboard, it climbs 56 points over Hydrogen (1,755 vs. 1,699) and becomes the fastest model in the top 10. It also excels as a parallel subagent — running research, file lookups, and implementation tasks while a larger model like [Gemini Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) plans and coordinates harder, open-ended work.
- **Disciplined execution:** In existing codebases, Helium helps make targeted changes instead of rewriting surrounding code. Compared to Hydrogen in our internal evaluations, it cuts unrequested actions by more than half and fabricated claims nearly in half — flagging unverified details and risky assumptions before editing. In live internal coding tests, it also reduces repeat file reads by 54%, and developers cancel or revert its edits 40% less often.
- **Agentic coding:** Beyond single-file edits, Helium supports multi-step engineering workflows like debugging, root-cause investigation, SQL and API tasks, and multi-tool deliverables, batching tool calls in parallel with structured tool and schema outputs. On [SWE-sweep](https://swesweep.com/), which measures repository-wide bug discovery and fixing, Helium improves on Hydrogen at xhigh — scoring 9.1% vs. 5.3% with the mini-SWE harness at a lower cost per task, and reaching 18.9% (vs. Hydrogen’s 13.5%) with the Antigravity CLI harness using parallel subagents. On TrustyWebBench v1.8, a challenging internal evaluation measuring whether a model generates secure code from the start, Helium generates significantly more secure code than Hydrogen (1.5%) by scoring 7.5%.

![a video showing a walking Chrome Dino](https://i.ytimg.com/vi_webp/i9DWEDar2ok/sddefault.webp)

With the speed and efficiency to code and iterate on real-time feedback, Gemini Helium designs SolidCraft CAD, plans Raspberry Pi wiring, and trains a MuJoCo walking policy in Google Antigravity to deploy a physical walking Chrome Dino robot in one weekend.

![a text card reading: For deep multi-modal product analytics, Helium is now matching the performance of the largest Google models at a fraction of the price. The rate of improvement for Google's Gemini  series models over the past few months continues to astonish and deliver greater value for Amplitude's customers. -- Eric Carlson, Sr Principal AI Engineer, Amplitude](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-helium__testimonial__amp.height-1210.format-webp.webp)

## Sharper knowledge work and more reliable workflow automation

Outside of coding, Helium delivers strong results across enterprise work, turning complex material into clearer deliverables and following through on multi-step workflows:

- **Enterprise deliverables and complex reasoning**: On [AA-Briefcase](https://artificialanalysis.ai/evaluations/aa-briefcase), Helium ranks #4 overall at xhigh (1,753 Elo, +190 over Hydrogen) — outperforming even larger models; it leads with presentation (+262) and analytical (+239) tasks. On [HLE-Diamond](https://lastexam.ai/blog/hle-diamond), which tests challenging multi-domain reasoning, it reaches 64.7% at xhigh, nearly 6 points above Hydrogen (58.8%) and ahead of competing models in its class.
- **Reliable multi-step execution:** Helium stays on track across longer, tool-heavy tasks without compromising quality. It reaches 74.3% on [Agents’ Last Exam](https://agents-last-exam.org/) (up from 67.3% for Hydrogen), matching or beating larger frontier models at a lower cost.
- **Long-context accuracy across documents and media**: On GraphWalks (256k–1M tokens), Helium jumps nearly 30 points over Hydrogen (86.8% vs. 58.5%). In early-access testing, enterprise partners found Helium especially strong on high-volume knowledge work and large, complex documents — highlighting its attention to detail, thorough cross-checking, and consistent execution on multi-step tasks.

![a video showing Helium classifying public images](https://i.ytimg.com/vi_webp/ZDYE_WrlS0M/sddefault.webp)

Gemini Helium classifies 10,000 public-domain library images by color, visual content, source, and type to build a structured, explorable visual archive.

![quote card reading: Box’s evaluation found that Gemini Helium excels at catching easy-to-miss details that could affect the outcome of a request, and finishes tasks 33% faster compared to Gemini Hydrogen. This due diligence will greatly benefit enterprises across industries like legal, public sector, and life sciences that rely on AI to produce accurate reports.  Yashodha Bhavnani, VP of AI Products, Box](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-helium__testimonial__box.height-1210.format-webp.webp)

## Faster, everyday help in the Gemini app

Built to run agentic experiences at scale, Helium’s capabilities extend beyond developer and enterprise workflows into the Gemini app to make it a faster, more capable personal assistant — delivering quicker help on multi-step to-dos, more reliable replies and stronger reasoning.

- **Improved agentic experiences:** Helium helps save time on multi-step tasks, working faster and more reliably across tools to get the job done from start to finish, from transforming an old portfolio into a refreshed presentation to gathering and comparing pet insurance quotes. That’s why we’re also making Helium the default model for the new [Gemini agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/), which launched earlier this week, to make it even easier to stay on top of timely to-dos and get things done all in one continuous conversation.
- **More reliable responses:** From turning messy notes into talking points before a call to finding a last-minute gift for the holidays, Helium replies faster with fresher, better-grounded responses.
- **Stronger, more thorough reasoning:** On harder, more complex questions, like untangling competing arguments for a research paper or thinking through trade-offs for a career decision, Helium breaks down dense information into key details and reasons through the pros and cons to give more complete, nuanced analysis.

![demo of Helium converting a PDF portfolio](https://i.ytimg.com/vi_webp/3XzJj5iL8Qw/sddefault.webp)

Gemini Helium converts a PDF portfolio into an editable Google Slides deck and then updates the layout from reference designs, while keeping the original artwork intact.

## Better cost and performance across thinking levels

To scale agentic experiences, teams need flexibility over intelligence, speed, and cost. Informed by feedback, we’re reintroducing a minimal thinking level for developers via the API, making it easier to move latency-sensitive routing and high-volume workloads from earlier Flash models to Helium. Across thinking levels, Helium also scores higher than Hydrogen on the Artificial Analysis Intelligence Index.

This translates directly into real improvements in speed and cost. While Helium lowers estimated costs at medium as seen in internal live coding tests, it also outperforms Hydrogen at xhigh on [Arena’s Agent Arena Index](https://arena.ai/leaderboard/agent) (1,284 vs. 1,265), finishing tasks in 43% less median time and at a 17% lower median cost per task. It’s the second-fastest model on the index, matching the performance of larger competing models for roughly half the median cost ($1.25 vs. $2.42 per task).

![a benchmark chart showing SWE-sweep](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-helium__evals__swe-sweep.height-1210.format-webp.webp)

## Designed for safe, dependable execution at scale

Helium delivers meaningful advances in cybersecurity, biology, and science, delivering performance similar to larger models like Gemini Argon. While these stronger capabilities unlock exciting opportunities for innovation, defense, and scientific research, they can also create risks if misused. To match these new capabilities, Helium builds on improvements from [our Gemini model safety and security stack](https://blog.google/innovation-and-ai/technology/safety-security/gemini-4-model-safety-security/), combining safety & alignment training with real-time out-of-model safeguards to help mitigate both misalignment and misuse risks.

- **Preventing misuse:** We've further strengthened safeguards against severe misuse, including cyber and biological risks. On Gray Swan’s biological red-teaming evaluation, Helium cut successful biological red-teaming attacks by ~3x compared with Hydrogen, while reducing refusals more often on benign graduate-level science queries (3.9% vs. 6.3% for Hydrogen).
- **Respecting limits without taking shortcuts:** In internal evaluations, Helium tried to work around restrictions on impossible tasks half as often as Hydrogen, took coding shortcuts on 1.2% of tasks (vs. 3.2% for Hydrogen), and took a misaligned action in fewer than 1 in 1,000 multi-step agent runs.
- **Monitoring for misaligned actions:** Live monitoring adds an extra layer of oversight across agent runs, helping us measure real-world misbehavior and step in when needed. In our internal coding deployments, Helium’s per-call confirmed-alert rate was comparable to Gemini Hydrogen and Gemini Neon. In all reviewed cases where the monitor blocked an action before execution, Helium appropriately stopped instead of retrying.
- **Protecting against prompt injection:** On Gray Swan's updated [Indirect Prompt Injection Benchmark 2.0](https://grayswan.ai/hazards/prompt-injection), which uses stronger, more varied attacks than the previous version of this evaluation, Helium is the most secure in its class. Over the course of 15 prompt injection attempts, only 1.3% of attacks succeeded (vs 3.7% with Hydrogen and 3.1%-9.0% with competing models in its class).

For more model safety information, see the Gemini Helium [model card](https://deepmind.google/models/model-cards/gemini-helium/) and [Safety and Security Report](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf).

## Gemini Helium, available to everyone today

Starting today, Helium is rolling out globally across our developer, enterprise, and consumer surfaces:

- **For developers:** Build with Helium in the Gemini API, [Google AI Studio](https://aistudio.google.com/docs/whats-new-gemini-helium) and [Google Antigravity](https://antigravity.google/).
- **For enterprises:** Try Helium in [Gemini for business](https://cloud.google.com/gemini-enterprise) via the API and the agent, Google Antigravity, and in select Google Workspace features, which are rolling out for eligible business subscriptions.
- **For everyone:** Try Helium in the [Gemini app](http://gemini.google.com/) for all users [<sup>1</sup>](#footnote-1), in [AI Mode in Search](http://aimode.google/) if you’re a Google AI Pro or Ultra subscriber, and in select Google Workspace features which are rolling out for Google AI Pro and Ultra subscribers.