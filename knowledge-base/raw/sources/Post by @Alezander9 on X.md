---
title: "Post by @Alezander9 on X"
source: "https://x.com/Alezander9/status/2133656429634707813"
author:
  - "[[@Alezander9]]"
published: 2026-12-18
created: 2026-12-20
description: "I found out how Skydive really works I monitored it carefully and rebuilt the loop on the public API A traditional computer use agent work"
tags:
  - "clippings"
---
I found out how Skydive really works

I monitored it carefully and rebuilt the loop on the public API

A traditional computer use agent works in turns:

1\. It asks for a screenshot

2\. The model reads it, thinks, and writes a whole reply

3\. Only then does the action run. Then the next screenshot

In Skydive the model never takes a screenshot

There are three parts: the app, the model, and likely a service between them

→ The Mac streams the whole desktop as live video and your voice as audio, over one WebRTC connection

→ The service likely queues the frames, picks the newest, and feeds them into a model that never stops running. No new request for each frame. OpenAI has not published this part, but the app's telemetry names the steps

→ The model is constantly running in a short loop and most of the time responds with nothing. Sometimes it writes commands, and the Mac runs it just 31 ms after it arrives

The evidence I found from testing Skydive:

→ Your voice is sent off in small chunks. I said "Click that button for me, please, right away." It clicked before the sentence ended

→ "Click A. No, wait, click B": it clicked A first, 15 times out of 15

→ The model hears your real voice, not a transcript: it can pick the option said louder

→ All this passive listening drains your usage: Skydive allows about 5 hours a week on the Pro 100 plan

Here is how to build this loop yourself, with any model:

1\. Build a service that sends screenshots automatically. It keeps only the frames that changed

2\. Most models don't accept audio, so turn speech into text and send that

3\. Send these to the model on a loop, always with the newest frame

4\. Set up a fast model with no reasoning, make sure caching works, and keep one connection open

5\. Stream the reply: the model writes short commands, and each one runs the moment it is written

If you control the model provider yourself: add new frames to a running model, with no new request. Each new request costs about 0.2 s before the model starts

I tested this loop on the public API, with the same model as Skydive:

→ From a typed instruction to the click: 0.56 to 0.62 s. Skydive: 0.78 s. Traditional loop: 2.9 to 3.5 s

→ When a target appears on the screen: 0.64 to 0.82 s. Skydive: 0.54 s. Traditional loop: 1.3 to 1.6 s

The speed is in the loop, not in the model

---

## Comments

> **Hemant @heman10x** · [2026-12-17](https://x.com/heman10x/status/2133667152016343486)
> 
> the speed really is in the loop. I rebuilt basically this exact loop in an oss mac app (Skydrift) + put two local tiers in front so common actions don't even pay the 0.6s cloud trip:
> 
> → ScreenCaptureKit pushes only changed frames into an event-driven ring
> 
> → local Parakeet 0.6B Show more
> 
> > I built Skydrift an open-source version of @OpenAI's Skydive that runs locally on your macbook air.
> > 
> > Skydive starts at $100/mo. Skydrift uses your $20 sub for claude or GPT (or runs fully local via Ollama).
> > 
> > It has a 3-tier Mac engine + local 38 ms voice:
> > 
> > \- 8 ms local shortcuts
> > 
> > \-
> 
> > **Alexander Yue @Alezander9** · [2026-12-17](https://x.com/Alezander9/status/2133667980173283688)
> > 
> > Looks good, now you just need a graphics card powerful enough to do local inference and save that trip too

> **Olivier @OlivierLegris** · [2026-12-17](https://x.com/OlivierLegris/status/2133680909933007165)
> 
> Can you write in more detail your understanding of the video ingestion pipeline based on the telemetry?
> 
> I did not find any evidence of "The service likely queues the frames, picks the newest, and feeds them into a model that never stops running."
> 
> > **Alexander Yue @Alezander9** · [2026-12-17](https://x.com/Alezander9/status/2133682786695520266)
> > 
> > Really? Even in the telemetry sent you can see things like: "input\_frame\_received, input\_frame\_enqueued, input\_frame\_injected" and then "n\_input\_embeddings" and "wait\_to\_inject"
> > 
> > LLMs dont have video input. Even astra 6.3 video input tool just samples frames (you can ask it what Show more

> **Port OS @portpowered** · [2026-12-18](https://x.com/portpowered/status/2133895457630031964)
> 
> Some numbers were wrong here:
> 
> 1\. actions only get acted on if they're within ~50ms of some frame between the image that the action started and the current frame on computer.
> 
> 2\. mac does best effort, sometimes it lags ~95ms p95
> 
> > **Alexander Yue @Alezander9** · [2026-12-18](https://x.com/Alezander9/status/2134042307364356565)
> > 
> > Hmm good finds
> > 
> > I like your smart home things too, seems we have overlap in the server-worker agents we are building

> **Sebastian Wallkötter, PhD @FirefoxMetzger** · [2026-12-17](https://x.com/FirefoxMetzger/status/2133671855533805639)
> 
> Hm, how important is model intelligence for this type of computer use?
> 
> If it runs in real-time in ms then the model must be quite small, so I wonder if you could substitute with a local model in your own build. The Gemma 4 series comes with native audio and video support...
> 
> > **Alexander Yue @Alezander9** · [2026-12-17](https://x.com/Alezander9/status/2133680927478108648)
> > 
> > Its gpt 6.1 terra on fast mode
> > 
> > Model intelligence does matter a lot still. Its not really realtime, more like 3-5 fps

> **𝗡𝗞 @oneofhisfootmen** · [2026-12-17](https://x.com/oneofhisfootmen/status/2133689775001370807)
> 
> That would explain why it consumes so much usage, and why the open source versions seem much less refined. It’s a super nice capability to have, looking forward to the day where it can be both good and cheap to use 24/7
> 
> > **Alexander Yue @Alezander9** · [2026-12-17](https://x.com/Alezander9/status/2133696409274831254)
> > 
> > Maybe I’ll open source a version then