---
title: "This Is The RSI Graph"
source: "https://counterfactual.blog/p/this-is-the-rsi-graph?utm_source=tldrai"
author:
  - "[[Sophie Kim]]"
published: 2026-12-24
created: 2026-12-25
description: "Algorithmic progress is on a *superexponential.* Or: Why compute caps may not be enough"
tags:
  - "clippings"
---
Season’s greetings! Today I bring you two gifts: a masterclass in reading log graphs, and a healthy dose of AI doom.

---

This is a *really, really important graph*:

[![](https://substackcdn.com/image/fetch/$s_!WkQE!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa1a9ed58-2e9c-4b73-b86d-d0959f606183_2560x1428.png)](https://substackcdn.com/image/fetch/$s_!WkQE!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa1a9ed58-2e9c-4b73-b86d-d0959f606183_2560x1428.png)

This is the RSI graph. Source: [Anthropic Roadshow video](https://www.youtube.com/watch?v=sQCZJixZ2Zs)

You don’t need to just take my word for it: our beloved Jacob Coxon has [a whole tweet](https://x.com/hilbertspaess/status/2121331333654086124?I9=QPMtQOD2p3YZim6Y7Wg&s=20) about this graph, naming it as a big factor in his decision to leave Anthropic earlier this year.

**The graph might not make sense yet, but never fear!** In the remainder of this post, I’ll be deconstructing this graph piece by piece, and then zooming out at the end to discuss what the big picture means.

---

## Table of contents

- [A. What is a compute multiplier?](https://counterfactual.blog/i/228107961/a-what-is-a-compute-multiplier)
- [B. Brief high-level notes on the graph](https://counterfactual.blog/i/228107961/b-brief-high-level-notes-on-the-graph)
- [C. How do you read a log graph?](https://counterfactual.blog/i/228107961/c-how-do-you-read-a-log-graph)
	- [What the heck does this all mean?](https://counterfactual.blog/i/228107961/what-the-heck-does-this-all-mean)
	- [A straight line on a log graph is an exponential](https://counterfactual.blog/i/228107961/a-straight-line-on-a-log-graph-is-an-exponential)
- [D. What does it mean that algorithmic progress is on a superexponential?](https://counterfactual.blog/i/228107961/d-what-does-it-mean-that-algorithmic-progress-is-on-a-superexponential)
- [E. The big picture](https://counterfactual.blog/i/228107961/e-the-big-picture)
	- [Brief notes on compute caps](https://counterfactual.blog/i/228107961/brief-notes-on-compute-caps)
- [Appendix](https://counterfactual.blog/i/228107961/appendix)
	- [1\. Does it matter that this is only pretraining compute?](https://counterfactual.blog/i/228107961/1-does-it-matter-that-this-is-only-pretraining-compute)
	- [2\. What is your best guess for the log base?](https://counterfactual.blog/i/228107961/2-what-is-your-best-guess-for-the-log-base)

---

## A. What is a compute multiplier?

A “compute multiplier” is an improvement to AI training that enables you to achieve the same model performance using less computing power. I’ll defer to the Anthropic Roadshow video itself for an example:

> “\[S\]ay you need 100 units of compute to train a model of a certain intelligence. **A 4x compute multiplier means you can use 25 units of compute to train the exact same model.** Or you can use those hundred physical units to train an even more intelligent model that would have previously required 400 units.”
> 
> —[Anthropic Roadshow video script](https://simonwillison.net/2026/Nov/11/anthropic-ipo-roadshow/), courtesy of Simon Willison’s weblog

---

## B. Brief high-level notes on the graph

1. Each bar on the x-axis represents a 3-month increment. Since there’s one label on the x-axis every 3 bars, the labels appear in 9-month increments.
2. This shows the **pre-training compute multiplier**, which is only the first training stage; the graph does not show compute multipliers for fine-tuning or reinforcement learning.
3. A compute multiplier only makes sense relative to a fixed level of performance. The “(code)” in the title most likely means that the graph is tracking how much less pre-training compute is needed to reach the same level of performance on code, compared with July 2024.

On that second point, pre-training used to be the most compute-intensive stage, but this is no longer true:

[![Stacked bar chart of frontier lab compute by workload from early 2024 to late 2026, with pre-training falling from 67% to 10% and post-training with RL rising from 4% to 53%. Source: SemiAnalysis Tokenomics Model, via Social Capital.](https://substackcdn.com/image/fetch/$s_!krPg!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F30eb14f4-4f77-42d8-93aa-cca5cca2bb2e_1400x1400.webp)](https://substackcdn.com/image/fetch/$s_!krPg!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F30eb14f4-4f77-42d8-93aa-cca5cca2bb2e_1400x1400.webp)

Image source: [Social Capital](https://x.com/socialcapital/status/2107239666781208693)

> In early 2024, pre-training ate up 67% of combined lab compute, post-training/RL took a sliver at 5%, and inference held 29%. By the most recent quarter in the dataset and the estimates running out to late 2026, pre-training has collapsed to single digits — 7% — while post-training and reinforcement learning have ballooned to 55%.
> 
> —[OfficeChai](https://officechai.com/ai/while-share-of-inference-has-held-steady-over-the-last-2-years-pre-training-compute-has-moved-to-post-training-semi-analysis/)

I’ll be writing more about whether or not I think this matters later on in this piece.

---

## C. How do you read a log graph?

On the graph above, the y-axis, labeled “compute multiplier,” is shown on a log scale. What does that mean?

At a high level: the height of a point on the chart is *not* the multiplier itself; it is the log of the multiplier:

#### height = logₐ(multiplier)

Okay, this might not make sense yet, and the math and words and stuff might look a bit intimidating, but bear with me! I promise it’ll make more sense if you keep reading.

Concretely, let’s assume for purposes of this explanation that the graph above is log base 2. So the equation we’re working with would be:

#### height = log₂(multiplier)

Here’s a relabeled version I made showing the compute multipliers, assuming this is true:

[![](https://substackcdn.com/image/fetch/$s_!Xu_P!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0003bab5-bb83-4bb5-b723-5afb39d316a0_1828x1006.png)](https://substackcdn.com/image/fetch/$s_!Xu_P!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0003bab5-bb83-4bb5-b723-5afb39d316a0_1828x1006.png)

Here is a breakdown of how each 1x, 2x, 4x, etc is calculated, in case useful (but also feel free to skip this if it’s too confusing; it’s not on the critical path).

Again, remember the equation we’re working with is height = log₂(multiplier).

---

[![](https://substackcdn.com/image/fetch/$s_!AHDR!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F35e44040-ac94-4c89-9d14-d2d2bab7bff3_1204x556.png)](https://substackcdn.com/image/fetch/$s_!AHDR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F35e44040-ac94-4c89-9d14-d2d2bab7bff3_1204x556.png)

---

Also, here are Claude’s guesses about what each dot on the graph represents:

[![](https://substackcdn.com/image/fetch/$s_!uOME!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fccff2abe-acab-42b9-a804-759738b11da0_1204x522.png)](https://substackcdn.com/image/fetch/$s_!uOME!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fccff2abe-acab-42b9-a804-759738b11da0_1204x522.png)

courtesy of Claude Fable 5.2 itself

---

## What the heck does this all mean?

Now that I’ve thrown a bunch of numbers and charts at you, let me try to put all of the above into perspective using one point on the graph.

[![](https://substackcdn.com/image/fetch/$s_!Xu_P!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0003bab5-bb83-4bb5-b723-5afb39d316a0_1828x1006.png)](https://substackcdn.com/image/fetch/$s_!Xu_P!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0003bab5-bb83-4bb5-b723-5afb39d316a0_1828x1006.png)

putting this here again for easy reference

It seems like the line on the graph crosses through 2 around June 2025.

If this graph *really is* log base 2, this means that around June 2025, **Anthropic could have trained a model as capable as Claude 3.5 Sonnet using half the amount of pre-training compute they used initially!**[^1]

And, if we assume the ~24x labeled on the arrow falls around September 2026, this means that around September 2026, **Anthropic could have trained a model as capable as Claude 3.5 Sonnet using 1/24th of the pre-training compute they used to train Claude 3.5 Sonnet in July 2024.**

---

## A straight line on a log graph is an exponential

- On a regular graph, each step up *adds* the same amount (at the first step, 0+1 = 1, then +1 step again = 2, then +1 step again = 3, then +1 step again = 4).
- On a log graph, each step up *multiplies* by the same amount (first you multiply by 2, then multiply that by 2 again to get 4, then at 3 steps up you’re doing 2\*2\*2 to get 8, and so on).

So, the height on a log graph counts how many times you’ve multiplied; two gridlines up means “doubled twice.”

#### Tying this back to “a straight line is an exponential:”

Since height counts doublings, a straight line means **the value doubles on a fixed schedule,** e.g. once every six months. **Growth that doubles on a fixed schedule is exponential growth.** So, this is why an exponential curve, which shoots upward on a regular graph, looks like a plain straight line on a log graph.

To illustrate this point further, here is a totally random toy graph that shows exponential growth, which doubles every six months:

[![](https://substackcdn.com/image/fetch/$s_!-F1v!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0392af55-9fce-46b6-921d-11dff78cc037_1600x992.png)](https://substackcdn.com/image/fetch/$s_!-F1v!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0392af55-9fce-46b6-921d-11dff78cc037_1600x992.png)

Here is a side-by-side comparison of this graph on a regular vs. log scale:

[![](https://substackcdn.com/image/fetch/$s_!5kOB!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b4c9edd-345d-4de2-a79f-74a74c99240a_2400x992.png)](https://substackcdn.com/image/fetch/$s_!5kOB!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b4c9edd-345d-4de2-a79f-74a74c99240a_2400x992.png)

So, this hopefully puts into perspective what the lines on the graph mean. But notably, the lines on the graph are getting *steeper*. Which brings me to:

---

## D. What does it mean that algorithmic progress is on a superexponential?

So, we know from the last section that a straight line on a log graph means the value doubles on a fixed schedule, and that would be exponential growth.

But the RSI graph isn’t one straight line! It’s three, and crucially, *each one is steeper than the last.*

A line that keeps getting steeper means *the doublings keep arriving faster.* That’s what “superexponential” means – *the growth rate itself is growing.*

[![](https://substackcdn.com/image/fetch/$s_!sV2I!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53e364c3-455d-4750-a2cf-170c6b290e02_2480x1033.png)](https://substackcdn.com/image/fetch/$s_!sV2I!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53e364c3-455d-4750-a2cf-170c6b290e02_2480x1033.png)

A helpful illustration, made by Claude

One made-up example to show the difference between the two:

- **Exponential:** doubles after 6 months, then 6 more, then 6 more, then 6 more.
- **Superexponential:** doubles after 12 months, then 6, then 3, then 1.5.

Going back to our graph: in each segment, this is how long it takes the line to climb one gridline (which would mean 1 doubling assuming log base 2):

- **July 2024 to ~April 2025:** about 18 months per gridline
- **~April 2025 to ~March 2026:** about 5 to 6 months per gridline
- **~March 2026 to the arrow:** about 2.5 months per gridline

So, assuming log base 2, this means the doubling time for Anthropic’s pre-training compute efficiency fell from about a year and a half to under three months.

---

## E. The big picture

[![](https://substackcdn.com/image/fetch/$s_!-Oec!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6cb593a2-46e5-404d-b7f7-9186a057c858_1672x941.jpeg)](https://substackcdn.com/image/fetch/$s_!-Oec!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6cb593a2-46e5-404d-b7f7-9186a057c858_1672x941.jpeg)

Regardless of what the *actual* base of the log graph is, the point, at a high level, remains the same: Anthropic is finding pre-training compute multipliers faster than they used to, or finding bigger and better ones than they did previously, or some combination of both. In other words, **algorithmic progress is on a superexponential.**

And **they don’t anticipate it slowing down any time soon,** especially once Claude can discover compute multipliers entirely on its own:

> “Compute multipliers create a competitive advantage for us that’s hard to replicate. They build on each other. Each new multiplier we discover has a positive effect on the multipliers before it. They stack. **We believe that this can accelerate even further as we approach recursive self-improvement. Claude will be able to discover compute multipliers entirely by itself**, allowing the number of compute multipliers to grow faster and faster.”
> 
> —[Anthropic Roadshow video script](https://simonwillison.net/2026/Nov/11/anthropic-ipo-roadshow/), courtesy of Simon Willison’s weblog

What the above quote points to is **a feedback loop.** A better Claude finds compute multipliers faster, which means Anthropic will be able to train a more powerful Claude with the same amount of compute. That new, more powerful Claude will in turn be able to find compute multipliers faster still, and so on.

If, at some point, Claude is able to find these kinds of compute multipliers “entirely by itself” (as Anthropic described in their Roadshow video), that would be recursive self-improvement.

To be clear, we’re not *fully* there yet. But superexponential algorithmic progress is what you’d expect RSI to look like, which is why I’m calling this the RSI graph.

If that’s the case, you might be wondering: what’s the difference between this graph and actual RSI? The answer is, well, *humans*. Today, Claude helps Anthropic’s researchers find compute multipliers; RSI is what happens when Claude doesn’t need those researchers in the loop anymore. And **without humans as the bottleneck, progress would probably be even faster** than what we’re seeing today.

#### Brief notes on compute caps

[![](https://substackcdn.com/image/fetch/$s_!ZtsU!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F428628e3-bfc5-4e6f-bd44-c191379b494b_1672x941.png)](https://substackcdn.com/image/fetch/$s_!ZtsU!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F428628e3-bfc5-4e6f-bd44-c191379b494b_1672x941.png)

chat tried its best

I am very excited about [SB 27](https://counterfactual.blog/p/a-review-of-sb-27-the-keeping-human) (California’s pacing bill, which includes both compute caps and internal deployment lags). However, this graph is one reason why compute caps alone will likely not be enough to prevent fast takeoff. If compute multipliers keep stacking the way Anthropic’s graph shows they are currently, a frontier lab under a fixed compute cap will still be getting more effective compute as time goes on – and, given the curve is superexponential, it will be getting more effective compute *at an accelerating rate*.

That said, compute caps *can* slow the discovery of compute multipliers, since finding them requires experiments and experiments take up R&D compute.

---

## Appendix

#### 1\. Does it matter that this is only pretraining compute?

Well, yes, ideally we’d have the numbers on RL compute multipliers etc (though these are somewhat harder to calculate). That said, [METR](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#process-details) has seen more data on algorithmic efficiency than we have:

[![](https://substackcdn.com/image/fetch/$s_!D4vi!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6fe67b2a-2726-40ac-912d-67951e04a8d6_1612x754.png)](https://substackcdn.com/image/fetch/$s_!D4vi!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6fe67b2a-2726-40ac-912d-67951e04a8d6_1612x754.png)

Most of what they saw is redacted, but their conclusion isn’t:

[![](https://substackcdn.com/image/fetch/$s_!fd2s!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F124ace14-f1c5-48bd-930c-f0565f574657_1590x636.png)](https://substackcdn.com/image/fetch/$s_!fd2s!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F124ace14-f1c5-48bd-930c-f0565f574657_1590x636.png)

So, some folks who have seen a lot more than we have still seem pretty freaked out (if not more so)! METR **“[did not see](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#process-details) evidence for significant bottlenecks which would prevent further capabilities progress** due to limits on algorithmic progress, training compute, experiment compute, or data in the next 12 months,” and they warn of **“a significant risk that further capabilities progress could lead to even faster acceleration.”**

Unfortunately, I don’t think the pre-training caveat matters very much.

---

#### 2\. What is your best guess for the log base?

Frankly I don’t know, and in the interest of getting this post out sooner (I’ve been meaning to publish this piece for weeks rip), decided not to do a deep dive of my own to try and find out.

However, a fellow Inkhaven-er [did a deep dive](https://www.lesswrong.com/posts/WKt2mqJrsFuMiszed/trying-to-understand-that-compute-multiplier-graph), and his best guess was log base 10.[^2]

Here’s a graph showing what that would mean if true:

[![](https://substackcdn.com/image/fetch/$s_!Wr3j!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3951e341-d5f3-4954-b54e-afa7196c1de9_1828x1006.png)](https://substackcdn.com/image/fetch/$s_!Wr3j!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3951e341-d5f3-4954-b54e-afa7196c1de9_1828x1006.png)

Honestly, this seems like a bit of a stretch to me (40,000x feels quite high[^3]), but I don’t have a well-informed take on this.

Alas. If only we could ask Jacob Coxon!

---

[![](https://substackcdn.com/image/fetch/$s_!jaiS!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5a67d0d1-1350-49fb-bd85-179e75361a59_1186x396.png)](https://substackcdn.com/image/fetch/$s_!jaiS!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5a67d0d1-1350-49fb-bd85-179e75361a59_1186x396.png)

[our favorite Jacob Coxon](https://x.com/hilbertspaess/status/2121345104602706400?EC=Z14Zz0GG6GYga9ZbIRM&s=20), still [being a good boy](https://x.com/hilbertspaess/status/2121342670694162574?M5=7jzlyDFLC7o-CXyycOk&s=20) wrt NDA

---

---

∙

[2 Restacks](https://substack.com/note/p-228107961/restacks?utm_source=substack&utm_content=facepile-restacks)

[^1]: **To be abundantly clear,** **I don’t know if this graph is log base 2;** it could be much lower, like 1.25x, or it could be much higher, like 10x. The graph is unlabeled. I’ve just put log base 2 for purposes of this post because it seems reasonable to me, and because it makes it easier to walk through the explanation of the graph.

[^2]: (Flag: I haven’t yet had the chance to read through this deep dive, and don’t have a take on whether or not it seems accurate.)

[^3]: **Edit 12/23:** A good friend who works at a frontier lab (and therefore Actually Knows What He Is Talking About) says that 40,000x seems totally reasonable to him – it would only mean a 200x smaller model, due to the 6ND formula. I’ve written some notes on the 6ND formula [here](https://counterfactual.blog/p/preventing-data-poisoning-seems-surprisingly).