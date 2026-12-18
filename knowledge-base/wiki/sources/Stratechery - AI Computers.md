---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-14-stratechery-ai-computers
source_title: "AI Computers"
source_author: "Stratechery"
source_url: "https://stratechery.com/2026/ai-computers/"
tags:
  - source/summary
  - generative-ui
  - devices
  - agents
  - industry
source_ids:
  - src-2026-12-14-stratechery-ai-computers
status: active
---

# AI Computers

## Summary

This Stratechery article argues that "the previous paradigm was about one device with tons of apps;
the new paradigm is about one AI with tons of devices." It opens with the author's new "AI computer":
a 231-pound workbench fitted with a Raspberry Pi 5, a mic, a camera, a screen and three pedals, which
makes the bench "an extension of my AI agent". From there it argues that "the computer that matters
is the AI agent", and that the agent runs as a continuous process in the cloud. On this view Apple is
wrong to pitch the iPhone as the "intelligent personal hub". Apple should make Siri an agent that
does not depend on apps and sell many more sensor-bearing devices. The piece is a personal setup
report plus strategy argument. Its evidence is the author's own workflows, keynote quotations and
his earlier articles. It has no usage data.

## Key claims

### The bench computer

At a workbench, using AI through a phone means you "have to find it, unlock it, navigate to the app,
take a picture (which entails five taps)". A Mac mini behind the pegboard helps, but still means
walking to the computer to speak each measurement. The new rig solves this. The left pedal takes a
picture, the agent can also take one "on its own", the middle pedal makes the mic live, and the right
pedal "goes to the next step". Claude edited the demo video and "created the entire recording program
that works across the bench camera and mic, room camera, and iPhone camera". The author concedes that
the filmed job is one he "did do previously, so it's not entirely authentic".

A shared display service shows a summary of the ongoing conversation, a list of items to attend to,
and "what my agent was currently doing". It appears on the bench, on any TV in the house and in an
iOS app where items can be acted on. The same service drives a gym workout screen "(this is Codex;
both use the same display service)". A Raspberry Pi Zero wand is planned on the same concept.

### "Speaking and reading" and the iPhone Duo

The iPhone Duo is called "the best AI computer ever made". Its input is solved because "you just talk
to it", and "This is, in my estimation, the ideal AI workflow: speaking and reading." He describes its
problems as "entirely software": too many taps, and Apple transcription so poor that he runs "my own
transcription service ... running on my own server". Because only Siri can reach into apps, "for my
purposes, there is no AI that can reach into my apps". He doesn't miss it, since "most apps were made
for a pre-AI era".

### Apple is thinking about AI the way Microsoft thought about mobile

He quotes CEO John Ternus's September keynote: the iPhone is "an intelligent personal hub". He calls
this "deeply, profoundly wrong, in the way that only an incumbent with a vested stake in preserving
the status quo can get it wrong". He compares it to Microsoft's Windows CE (1996) and Windows Mobile 6
(February 2007), both of which framed mobile as an extension of the PC. "An iPhone is the best device
to access intelligence; that doesn't mean it is the intelligence hub."

### Apps are disposable, and generative UI was the right half of an old forecast

He endorses Mark Gurman's Bloomberg column "Apple Needs to Reinvent iOS for AI" and quotes his own
Update, which pushes back on John Gruber: "AI output is completely disposable, and intended for one
person", so "the market for new apps (and, my bet is, for old apps) is going away." He judges his 2024
"The Gen AI Bridge to the Future" "Half-right, half-wrong". It was right that "the future is
generative UI". It was wrong to focus on wearables as "general purpose computers in their own right":
"No, the computer that matters is the AI agent; the hardware that is necessary is anything and
everything that gives the agent input on the world, and a way to display output." AI "is pulling new
hardware into existence", and glasses "suddenly seem obvious, not because the hardware got good
enough, but because a new paradigm is here."

### Thin clients and demoting the iPhone

He recalls Jobs's 2011 iCloud keynote ("demote the PC and the Mac to just be a device") but notes that
iCloud "still is premised on the concept of sync". Agents differ: "it's about a continuous process
that you check in with at any time, from any device. That process does not live locally". He calls
this "a thin client taken to the absolute extreme": "you don't need any local compute to accomplish
real work. The AI on the server does it all." So Apple should "put AI at the center, and demote the iPhone."

### Siri and more devices

Apple won't, and "probably, for now, should not", let users swap Siri for another agent. Siri's
biggest problem is "one of Apple's own making: Siri is designed to work with apps." "Apps were Apple's
biggest advantage in the deterministic software era; they are their biggest obstacle in the
probabilistic one." Apple "just promoted their head of hardware to CEO" and should "dramatically
expand the number of hardware devices it makes": glasses, useful Homeviews, workbenches, "mics and
cameras and everything in between", recovering lost app revenue by selling more devices. iPhone
Handoff is "baby steps".

## Why it matters

The essay is an industry-strategy argument for the vault's [[Generative User Interface]] thesis:
generated, one-person interfaces don't just extend apps, they replace them. It also locates the UI
outside the phone, on TVs, benches and companion apps. Its "one AI, many devices" frame puts the
agent's state in a cloud process. That cuts against the local-by-default routing argued in
[[On-Device Reasoning]] and against the on-device stack the vault documents for [[Apple]]. Its
"speaking and reading" workflow is a user-side complement to [[Real-Time Voice AI]].

## Tensions / open questions

- The evidence is one power user's custom rig (a self-hosted transcription server, a display service
  and Claude-built software). The piece itself says the demo was not "entirely authentic". Nothing
  shows mainstream users want this.
- The thin-client thesis assumes always-available cloud agents. It does not weigh privacy, latency,
  offline use or cost, the reasons the vault's on-device sources give for keeping work local.
- He wants an agent-first Siri yet accepts that Apple won't open the default agent, so his main
  remedy depends on Apple fixing the component he calls "just isn't very good".
- Product details here (iPhone Duo, Air, Handoff, Homeviews, the CEO change, the September keynote)
  come only from this essay and are not verified elsewhere in the vault.
- The capture ends with a sponsored "Presented by" block relaying OpenRouter usage statistics. It is
  advertising, not part of the argument, and is excluded from this summary.

## Affected pages

- [[Generative User Interface]]
- [[Apple]]
- [[On-Device Reasoning]]
- [[Real-Time Voice AI]]

## Raw capture

- [[knowledge-base/raw/sources/AI Computers]]

## Citations

- Canonical URL: <https://stratechery.com/2026/ai-computers/>
- Published on Stratechery December 14, 2026; captured December 15, 2026. The capture's author field
  is empty and no author is named in the text, which is written in the first person by Stratechery's
  author (it cites "Wednesday's Update" and earlier Stratechery articles as his own). Following the
  rule for unattributed captures, the publisher is used as author. A read-only fetch of the canonical
  URL was refused (HTTP 403), so no byline was recovered. The captured link carried a `utm_source`
  parameter, removed here.
- Quoted within the essay: John Ternus's September iPhone keynote, Microsoft press releases (1996 and
  2007), Mark Gurman (Bloomberg), Stratechery's own "Thin Is In" and "The Gen AI Bridge to the Future",
  and Steve Jobs's iCloud keynote.

## Related pages

- [[Generative User Interface]]
- [[Apple]]
- [[On-Device Reasoning]]
- [[Real-Time Voice AI]]
- [[Computer Use Agents]]
- [[AI Agents in Production]]
- [[OpenAI]]
- [[Anthropic]]
