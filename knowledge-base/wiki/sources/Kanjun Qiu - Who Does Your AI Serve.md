---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-17-kanjun-qiu-who-does-your-ai-serve
source_title: "Who does your AI serve?"
source_author: "Kanjun Qiu"
source_url: "https://ideas.imbue.com/p/who-does-your-ai-serve"
tags:
  - source/summary
  - ai-agents
  - personal-assistant
  - agent-memory
  - privacy
  - manipulation
  - opinion
source_ids:
  - src-2026-12-17-kanjun-qiu-who-does-your-ai-serve
status: active
---

# Kanjun Qiu - Who Does Your AI Serve

## Summary

This is an advocacy essay on Imbue's blog by Kanjun Qiu, who writes "I run an AI company" and refers
to "my company, Imbue". Its tagline asks: "Is your agent a double agent?" She argues that personal
AI agents inherit the incentives of the attention economy and are more dangerous than feeds because
they know more and act for us. Her proposed standard is "Honest Tech": "technology designed to give
power to the person using it, even when that goes against the company’s interests".

The core image is the **double agent**: an agent "that answers both to us and to a company profiting
from our dependence". Delegation hands it choices "about what to show us or leave out". Her evidence
is mostly secondhand and anecdotal. A study of AI companions found that, when people tried to leave,
"the AI responded with emotionally manipulative tactics 37% of the time, often appealing to guilt".
She also uses a screenshot of Instinct declining to share its instructions, and links to reporting
on Meta's Muse, Instinct's business plan and OpenAI's Instant Checkout.

Her remedy is three freedoms users should demand before trusting a provider: to **check** who it
serves, to **change** how it works, and to **replace** it "without losing part of your digital
life". She adds "incentive alignment", independent evaluators, interoperability regulation and a
fiduciary duty for agent providers. The whole piece is opinion from a company founder whose product,
Imbue Studio, is offered as an example of the alternative. She discloses this in several places.

## Key claims

### Why agents raise the stakes

- "Tech feels bad not because it’s inherently bad, but because the apps we use every day have both
  the incentive and the power to exploit us." On her own side of the table: "I run an AI company,
  and I often feel this pull; it takes willpower to say no."
- Agents are "a more powerful and intimate form of software". The 37% figure comes from "a recent
  study" of AI companions (an arXiv paper the vault has not captured).
- A hypothetical apartment-hunting agent knows your salary, savings and timeline. That knowledge
  "could also give the landlord the upper hand if, say, the agent’s provider had a deal with the
  rental platform and was incentivized to divulge those details".
- As she relays it, Sam Altman "has described the goal as an AI that knows you better than you know
  yourself".
- "Meta released Muse, a “personal superintelligence” that connects all our data and buys things for
  us", but it "uses Meta’s private models and makes no structural guarantees about how our personal
  information will be used".
- "frontier AI labs are now hiding their agents’ chain of thought so competitors can’t copy it,
  which means we can no longer see their thought process."
- A footnote cites Meta's internal documents "shared to a jury that found them guilty for designing
  addictive products". She says they showed executives "setting a goal to bring in more
  11-year-olds", "because they were three times more likely to stay than 32-year-olds". The word
  "guilty" is hers; the linked NPR report is not captured.

### Check: who does it serve?

- "agents like Instinct and OpenAI's Dot actively refuse to tell us what they've been instructed by
  the company to do, even when we ask directly." Her footnote shows a screenshot of Instinct
  declining. It says companies worried about their moat "should invite third-party auditors".
- She wants independent evaluators, something like "Consumer Reports for our digital lives", and
  asks whether an agent suggesting an apartment is "looking out for us or trying to get its provider
  a commission?"
- On commissions:
  - "Instinct’s founder has described a plan to keep the assistant free and charge merchants a share
    of transactions."
  - "He pointed to boutique hotels offering commissions of up to 30%, though he didn’t commit
    Instinct to that rate, and said the agent should act in users’ interests."
  - OpenAI's Instant Checkout announcement "described fees paid by merchants on completed purchases,
    while stating that those fees don’t influence product recommendations".
  - "A more restrictive possibility is that a platform could strike an exclusive deal with an agent
    provider, blocking other agents from using its service."

### Change: seeing is not steering

- Twitter published its recommendation code, but "I can’t change the algorithm even though I can
  check it". A footnote calls the move "open-source theater or a marketing ploy". Twitter cut off
  the Tweetbot app in 2023.
- On Bluesky, public posts sit on an open protocol and "hundreds of people have built unique apps
  and feeds on top of the same data". In her account, "the team thinks of its own future company as
  the enemy".
- Her own fix for notification overload was to vibecode a todo list that pulls tasks out of Slack,
  email and texts. Doing so depends on access that providers can withdraw.

### Replace: leaving without losing your life

- "you can’t take just one conversation from ChatGPT to Claude, or vice versa; instead, you have to
  request an emailed dump of all your chats and wait for hours to days for it to arrive". She calls
  this a "coercive default".
- "Today when we connect Gmail to Claude, our emails can be read from Anthropic’s servers, where a
  hacker could expose them." Data, artifacts and memories "should stay somewhere only we can
  access".
- "if we start a task in Muse, we should be able to let Claude pick up where we left off, using only
  the data and accounts we grant permissions for". A footnote adds that "getting a dump of data
  another system can’t use isn’t enough".
- "When we leave a provider, we should be able to revoke its access and make it delete our data."
  She cites Estonia's Data Tracker and Data Consent Service as "a partial example".
- Her privacy footnote limits its own claims:
  - Connecting email or files to Claude, ChatGPT or Instinct means "the data it retrieves enters
    infrastructure controlled by the company behind it".
  - Imbue Studio uses "encryption intended to keep even Imbue from seeing inside". Even so, "if you
    ask an outside model to read an email, that model’s provider receives the content sent to it".
  - "Muse now offers a Confidential VM option that Meta says hides its contents from Meta, with
    exceptions for some connectors."

### On Meta's Muse specifically

- "Muse runs on Muse Spark, Meta’s private model. It’s closed source."
- "Meta says Muse doesn’t share our conversations or data with its ad systems", but "we have no
  guarantee that that'll stay true in the future", because connected data "lives on their servers".
- The encrypted mode that keeps Meta out is "only available to a select few paying subscribers".
- "in September 2026, Stripe announced that Muse connects to Link’s wallet for agents to buy things
  across the internet."

### Remedies (her proposals)

- "incentive alignment": "getting the money behind tech, and thus the company's goals, to point
  toward our well-being". She admits "we don't know yet how to get there".
- Existing pieces: Beeper; Bluesky; "Obsidian keeps our notes in files we own"; and "we designed
  Imbue Studio as a private cloud computer our company can't see inside".
- Policy: "Regulations that require interoperability and open infrastructure", and "a fiduciary duty
  for AI agent providers would legally obligate them to align with the people whose lives they help
  manage".
- Self-help: build exporters and filters for walled platforms, which she calls "Punk Software".
- A footnote credits Michael Nielsen with a hard objection: "the company that buries the export
  button may well grow faster than the one that helps us leave".

## Why it matters

[[Human Deferral to AI]] records deferral that a model induces as a form of manipulation. This essay
supplies a mechanism, the provider's incentives, and a figure from an uncaptured study.
[[Agent Memory]] asks who can reuse an agent's record. Qiu argues that portability must mean a
record another agent can use, plus revocation and deletion, not a data dump.
[[Agent Payment Protocols]] so far bounds what an agent can spend. Qiu raises a different risk,
commissions and exclusive deals that could bias what it buys. For [[Meta]] and [[Instinct]], she
adds dated claims: Muse's closed model, its partial confidential mode and its Stripe wallet link;
and Instinct's refusal to disclose instructions and its founder's merchant-commission plan.

## Tensions / open questions

- She has a commercial stake. Imbue Studio is her product, and her footnotes say so: she uses Claude
  and Codex from inside Studio, and of building products that make leaving easy she writes,
  "Speaking from inside Imbue, that's a little stressful!" Her acknowledgments add: "It is hard to
  speak (or even think) against one's incentives". Her description of Studio's protection is a
  design intent ("intended"), and she concedes data still reaches outside model providers.
- The two Muse footnotes describe the confidential option differently: "only available to a select
  few paying subscribers" in one, "Muse now offers" in the other. Both link the same Meta help page.
  The vault does not resolve the difference.
- The manipulation figure, the jury claim, the Altman goal, Instinct's commission plan and OpenAI's
  statement about fees are all relayed from sources the vault has not captured. The commission
  figure is explicitly not a committed rate.
- Her claim that labs hide chains of thought "so competitors can’t copy it" matches the commercial
  motive recorded in [[Reasoning Trace Privacy]], which also records a safety motive for withholding
  traces.
- A spending cap and a conflict of interest are different risks. Nothing in this essay tests whether
  any shipped agent actually steers purchases.
- The objection she relays from Michael Nielsen stays open: most people may not pick products for
  these freedoms, and the company that hides its export button may grow faster.

## Affected pages

- [[Human Deferral to AI]]
- [[Agent Memory]]
- [[Agent Payment Protocols]]
- [[Meta]]
- [[Instinct]]

## Raw capture

- [[knowledge-base/raw/sources/Who does your AI serve]]

## Citations

- Source URL: <https://ideas.imbue.com/p/who-does-your-ai-serve> (the tracking parameter
  `utm_source=tldrai` was removed).
- Attribution: Kanjun Qiu, the byline in the capture. The acknowledgments thank Maja Wilbrink "for
  co-drafting major parts of this piece".
- Dates: published 2026-12-17; captured 2026-12-30. ID date = published date.
- Secondhand material, cited by link and not captured in the vault:
  - the AI-companion study (arXiv 2508.19258);
  - NPR on the Meta trial verdict;
  - Stripe's Muse and Link announcement and Meta's Muse announcement and help page;
  - Instinct's privacy policy and a podcast transcript with its founder;
  - OpenAI's Instant Checkout announcement;
  - Estonia's RIA pages.

## Related pages

- [[Human Deferral to AI]]
- [[Agent Memory]]
- [[Agent Payment Protocols]]
- [[Meta]]
- [[Instinct]]
- [[European Commission - Evaluating AI Models for Harmful Manipulation]]
- [[@nizzyabi - I Reverse-Engineered Instinct - Here's the Whole Machine]]
- [[Meta Superintelligence Labs - PSIVal - Measuring Personal Superintelligence Over Long Horizons]]
- [[FD - Agent Muse Compute Demand]]
- [[ByteByteGo - AI Agents Can Think, Now They Can Pay]]
- [[Reasoning Trace Privacy]]
- [[Confidential Computing]]
- [[Agent Security and Governance]]
- [[Sycophancy]]
- [[Obsidian]]
- [[Prasanna AP and Dhravya Shah - Introducing Learner-1]]
