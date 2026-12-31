---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-24-troughton-smith-end-of-an-era
source_title: "End Of An Era"
source_author: "Steve Troughton-Smith"
source_url: "https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era"
tags:
  - source/summary
  - coding-agents
  - reverse-engineering
  - game-development
  - opinion
source_ids:
  - src-2026-12-24-troughton-smith-end-of-an-era
status: active
---

# Steve Troughton-Smith - End of an Era

## Summary

A **first-person narrative and opinion essay** from the High Caffeine Content blog, dated 24 December
2026 and attributed to app developer Steve Troughton-Smith from evidence in the capture (see
Citations). It tells how one developer spent 2026 moving from hand-written apps to "agent-driven"
side projects with OpenAI's Codex and GPT-6 models: emulators, a SimCity 2000 port and many small Swift
games. It then lists convictions about IDEs, middleware, open source, Apple's platforms and the
software industry. Everything about his own projects is **self-reported**. The essay shows screenshots
and links two YouTube demos, but describes no tests, published code, benchmarks or failed attempts.
Its opening account of industry-wide ports and DRM defeats is **uncited**. It is a vivid practitioner
data point, not evidence of capability.

## Key claims

### One user's model timeline

He started with Codex "back in March" for "traditional apps and a little bit of porting work".
"Towards the end of September we got a new wave of model releases from Anthropic and OpenAI, including
the GPT-6 family of models." After shipping "Broadcasts 4 and all my other apps out the door for iOS 27
and iPhone Duo, all still majority-hand-written apps", he "moved from GPT-6 Astra to GPT-6.1 Sol as my
daily workhorse model, as it went a long way with the usage quotas on the lower end of OpenAI's
subscription pricing". Then "GPT-6.3 Astra hit like an atomic bomb in December", which he calls
"OpenAI's first killer model offering for game dev".

### "But then, software started to break" (uncited)

He describes a wave of "game decompiles/recompiles": native Switch games "like Tears of the Kingdom,
on Macs and iPads", "A Grand Theft Auto V port for iPad", iOS running on Android phones, Switch and
3DS, and macOS on Android tablets and Raspberry Pi. He adds that "FairPlay, the cornerstone of the App
Store's encryption model, was suddenly trivial to defeat". None of this is sourced. His conclusion is
that "very little, software-wise, was now impossible to the current generation of models, given
enough time".

### Emulators booted from original firmware

With Sol in Codex he built an iPhone 5 emulator on qemu-ios: "Within a day, I had an iPhone 5
emulation core that could install and boot iOS 6 from the original firmware files". Later versions
went "all the way up to iOS 10.3.4". Such projects "traditionally would have taken an incredible
developer years of intense reverse-engineering effort, well beyond my skill level. Codex was handling
a new one every day. Trivial." Sol then added the iPhone 5's "Qualcomm cellular modem" (calls, SMS,
GPS), host camera pass-through and the matching iPad models ("All of this, never-before-emulated.").
Told to "go out and find the Lumia 800 firmware and build an emulator that can boot it", it found the
firmware itself. It also built a way to compile Windows Phone Silverlight apps on macOS and deploy them
into the VM. An iPhone 6 and 6 Plus emulator "eventually could boot all the way to iOS 11".

### A 1:1 SimCity 2000 port, then new art without image generation

Handed the disk images of the original Macintosh SimCity 2000, Sol worked out "how to decompile it
using the tools available on my Mac, and within *20 minutes* it had a real SC2K city map running in a
Swift-based engine of its own". It then "ported every last aspect of the game to Swift, 1:1". For new
tiles the "Number one rule: no AI-generated images". Sol spent "a multi-day process" on Python pixel
art and later lowpoly Blender models. He stopped because the port was "A throwaway project that I could
never really release."

### Games in hours with GPT-6.3 Astra

He reports building games "*two or three at a time per day*, for the two weeks it's been out there".
All were "written in Swift, with a bespoke DirectX 12 renderer, running in realtime 4K60 on my gaming
PC's RTX 3080 Ti", with no third-party assets, engine, code or image generation, and with "Swift's
warnings-as-errors on". "Very few of them had more than an hour of work put into them." He chose Swift
over Rust partly because "I can't imagine ever wanting to read Rust code" if he ever had to take over.
He also asserts, without data, that "some of the top selling games on Steam this past week have been
written with heavy AI assistance".

### He no longer reads agent-written code

"I haven't begun a new project with hand-written code in Xcode since March. I haven't read any of the
code in agent-driven projects either — it's inconsequential. It can be rewritten in seconds; easy come,
easy go. It can be battle-tested by Codex and Astra far better than I could have ever managed myself."
His shipping apps are the exception: "The only hand-written code I still work on is with my production
apps". He expects that to become "a major competitive disadvantage".

### A local model reused the pipelines

"local models are only months behind". Qwen 4 reused the Sol and Astra pipelines to build Swift games
for Windows and to remix his Astra projects. It also "ported Mac OS X v10.0 to Intel for me based on
the open-source XNU of the era, building its own Rosetta out of PearPC, all while running locally from
a sometimes-spare RTX 5080 gaming PC on my home network". He hedges: "This was clearly pushing the
limits of what was possible with Qwen, but it *was* possible." No model size is given.

### Convictions, stated "firmly and with conviction"

- "Traditional IDEs, where you type code and compile programs, are over". "if the next Xcode isn't an
  agentic harness driven by a frontier-level coding model, it might just be gameover".
- "Middleware is over". "Agentic models thrive on complexity", so what would help is "access to
  deeper, more-complex, traditionally-private layers of the OS".
- "There are no moats." "I don't know how "Open Source" survives this shift."
- "Every app that cannot be driven headlessly by an agentic workflow is going to be replaced by one
  that can". He notes a rush among productivity apps to introduce "agent-automation standards like MCP".
- "The bottom is about to fall out of the software industry, big-time". What remains is "your taste,
  and your audience".
- "*iPadOS on a $3000+ iPad Pro has no future in this world*". In Apple's place he "would ship a
  macOS-on-iPad firmware as a developer transition kit *today*".

He concedes "I'm ahead of the curve on this one". He calls the common objections (theft,
hallucination, bad code, environmental impact) "all valid complaints" but does not answer them. He
closes that it is "no longer safe or smart to share what I'm working on". Competitors use AI to scrape
App Store categories, and anything he open-sources "is just going straight into the models".

## Why it matters

For [[Legacy Code Modernization with AI Agents]] this is the hobbyist end of "recovered behavior
becomes the specification": firmware images and a decompiled binary stand in for missing source.
Unlike REA's showcases, though, no comparison harness is described, so claims such as "1:1" and
"boot iOS 6" rest on his own judgement. For [[AI-Native Software Development Lifecycle]] it is the
extreme case of small projects that drop human code reading, with the risk line drawn by the author:
production apps stay hand-written. It adds one heavy user's view of the [[OpenAI]] GPT-6 line and of
[[Qwen]] running locally. It is also a second 2026 essay predicting upheaval for [[Apple]]'s iPad and
Xcode.

## Tensions / open questions

- "battle-tested by Codex and Astra" means the vendor's own models check their output. No tests,
  failure counts or abandoned projects are reported.
- Timing: he places the GPT-6 wave "Towards the end of September". The vault's summary of
  [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] records GPT-6 Astra
  as "released September 3, 2026". His vague phrase may cover several releases, so the conflict is
  recorded, not resolved.
- He does not discuss the legality of decompiling commercial games or defeating FairPlay, though he
  calls the SimCity port unreleasable.
- He picks Swift so that a human could read the code, yet says reading it is "inconsequential".
- "Qwen 4" names a family, not a size. The Mac OS X port has no stated test or completeness.

## Affected pages

- [[Legacy Code Modernization with AI Agents]]
- [[AI-Native Software Development Lifecycle]]
- [[OpenAI]]
- [[Qwen]]
- [[Apple]]

## Raw capture

- [[knowledge-base/raw/sources/End Of An Era]]

## Citations

- Source URL: <https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era> (`utm_source`
  removed).
- Author: the capture has no author field. Attribution to Steve Troughton-Smith rests on evidence in
  the capture: project links to `mastodon.social/@stroughtonsmith`, a link to his own earlier High
  Caffeine Content post on Codex ("back in March") and his app Broadcasts 4. A read-only fetch of the
  canonical page recovered the `fediverse:creator` tag `@stroughtonsmith@mastodon.social`. No
  web-only content is used as evidence.
- Date: ID date 2026-12-24 from the URL (`20261224`). The fetched page also shows "December 24 2026".
  Captured 2026-12-30.
- Not read: the March Codex post, the linked Mastodon posts, the two YouTube demos (Stargate, T-Rex
  Breakout), the Steam listing and the Swift MCP SDK announcement.

## Related pages

- [[Legacy Code Modernization with AI Agents]]
- [[AI-Native Software Development Lifecycle]]
- [[@0xCodila - Reverse Engineering with REA and Opus 5.5 (Full Course)]]
- [[Kieran Gill - The State of Agentic Engineering]]
- [[Coding Agent Harness]]
- [[Model Context Protocol]]
- [[Stratechery - AI Computers]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Sergey Tselovalnikov - Software Innovation from Removing Layers]]
