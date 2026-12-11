---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-10-18-birep-llm-ui-smells
source_title: "LLM UI Smells"
source_author: "birep"
source_url: "https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb"
tags:
  - source/summary
  - code-review
  - ui-design
  - slop
  - frontend
source_ids:
  - src-2026-10-18-birep-llm-ui-smells
status: active
---

# LLM UI Smells

## Summary

"LLM UI Smells & How to Avoid Them" is a short GitHub gist by the user `birep` that catalogues the visual
and copywriting habits of model-generated interfaces and gives a checklist for removing them. It opens
with an unattributed film-making quote: "The worst thing you can have in cinema is an unmotivated camera
move." The gist argues that LLMs add the interface equivalent (parallax for its own sake, glowing purple
orbs, glassmorphism, pulsing status dots, metadata "eyebrows") and that every flourish should instead
"orient the user, communicate state, and reduce cognitive friction." It names three causes, eight smells
with fixes, and a seven-row audit table. It is an opinionated style guide: there are no measurements,
no model comparisons, and the causal explanations are the author's hypotheses.

## Key claims

### The principle: every move must be motivated

The test for any flourish is: "Does this flourish communicate a state change or guide attention to a
high-priority action?" If not, "it is unmotivated. Cut it." An element that does not help users
understand "what the tool does, where they are, or what action to take next" is visual noise. The
closing rule: "**If a design choice only exists to announce that the creator knew how to make it, delete
it.**"

### Three proposed causes

1. **Distributional convergence.** Unconstrained, a model's visual choices converge on "the statistical
   average of every generic Tailwind/Dribbble/tutorial page scraped between 2019 and 2024: purple
   gradients, rounded cards, Inter font, 3-column feature grids."
2. **The RLHF "flamboyance" trap.** Raters working quickly "tend to reward output that *looks*
   high-effort, flashy, and complete at a glance."
3. **Context leakage.** Models "bleed" prompt context into user-facing copy: told to run client-side, a
   model writes "100% Client-Side WebAssembly Processing" across the header. "The model cannot separate
   *instructions given to it* from *what the user needs to read*."

### Eight smells

1. **Monospace "eyebrows"**: tiny uppercase mono labels such as `// SYSTEM STATUS: OPTIMAL` over every
   header, "decorative cargo-culting". Fix: remove them.
2. **Context leakage in copy**: "Built with Hugo. Written from Neovim.", "Real services, no mocks.",
   server state shown as the person's state ("Not processed yet."), or a database field turned into a
   label. Fix: audit every string "through the user's eyes".
3. **Pulsing badges and fake telemetry**: `ACTIVE`, `VERIFIED`, `LIVE`, `SYNCED` on static or always-true
   states. Fix: badges are for "**exceptional state changes**"; animate only in-flight processes.
4. **Purple/aurora monoculture**: an "unprovoked `#6366f1` / `#8b5cf6`" primary button, 135° gradients,
   and aurora blobs. Fix: neutrals plus "a single, deliberate, brand-specific accent color."
5. **"Fingernail" cards and card inception**: notched tabs on cards and cards nested in cards in an
   auto-fit grid, because models "struggle with whitespace and visual hierarchy." Fix: spacing, rules,
   and typographic hierarchy; an asymmetric primary workspace.
6. **Emoji over-decoration**: `🚀 Fast Performance`, `✨ Smart Workflows`. Fix: "Ban emojis in UI controls
   and headings entirely"; use one consistent icon set.
7. **Performative marketing copy**: verbs like *Elevate, Supercharge, Unleash*; "It's not just a dashboard
   — it's your command center"; a hint that repeats its button; a disabled button labelled with an
   instruction. Fix: "literal, humble, human copy", for example "Assign bugs, track progress, and ship
   updates."
8. **The second-order "tasteful AI" trap**: over-correcting into an "indie-hacker aesthetic" of cream
   paper (`#FBF9F5`), editorial serifs (Fraunces, Playfair, Cormorant) with JetBrains Mono, terracotta or
   sage accents, and `//` headings. "The counter-trend to slop has itself become a statistical average."
   Fix: match the design language to the medium and domain.

### The checklist

Seven checks, each with a pass condition and a red flag: Motivation, Eyebrows, Telemetry, Leakage, Copy
Voice, Containers, and Iconography. For example, Containers passes when "Whitespace and type contrast
structure the layout" and fails on "12 identical rounded bordered cards on a rigid grid."

## Why it matters

Most of the vault's review material is about correctness and code structure. This gist gives
[[AI Code Review]] a concrete, checkable rubric for a different layer: what agent-built software looks
and reads like to its users. It extends the point recorded under "The slop worth reviewing has moved from
lines to design" from code architecture to interface design and copy, and the checklist is the kind of
rule set that could be encoded as a review skill or a lint (banned colour values, emoji in headings,
leaked implementation terms). The context-leakage smell is also a user-facing symptom of a known agent
weakness: instructions and output share one channel.

## Tensions / open questions

- **No evidence.** The three causes are plausible hypotheses, not findings. The RLHF "flamboyance" claim
  in particular is asserted without citation; it is not the same thing as [[Sycophancy]], which concerns
  agreement with the user, though both are framed as rater-reward effects.
- **Training-window claim.** "Scraped between 2019 and 2024" is a specific claim the gist does not
  support.
- **Taste as a moving target.** Smell 8 concedes that any stable "anti-slop" style becomes the new
  average, so a fixed checklist may age quickly; the durable part is the "motivated move" test.
- **Context dependence.** Some flagged strings are fine in some products (a privacy notice on a public
  file tool; a `LIVE` badge on a real live feed). The gist's examples assume an internal or simple tool.
- **Authorship.** The author is known only as a GitHub handle, and the gist has been revised several
  times; later revisions may differ from the capture.

## Affected pages

- [[AI Code Review]]

## Raw capture

- [[knowledge-base/raw/sources/LLM UI Smells]]

## Citations

- Canonical URL: <https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb> (the captured link
  carried a `utm_source=tldrnewsletter` parameter, removed here).
- **Author.** The capture's `author` field holds only a numeric id (`262588213843476`), not a name. The gist
  URL's owner segment is `birep`, and the public GitHub API for this gist (fetched during ingest) gives
  owner login `birep`, whose profile shows the name "birep", the company "likolabs", and the site
  birep.net. No real name was found, so the handle is used as the author.
- **Date.** The capture has no `published` field. The GitHub API gives the gist's creation as
  2026-10-18T00:51:35Z with 7 revisions, the latest on 2026-11-13; the source ID uses the creation date.
  The capture was made on 2026-12-08 and should reflect the 2026-11-13 revision.
- The opening cinema quote is unattributed in the gist and was not traced.

## Related pages

- [[AI Code Review]]
- [[Generative User Interface]]
- [[Sycophancy]]
- [[Agent Skill]]
- [[Gabe Orlanski - Slop Is Moving Up the Stack]]
- [[Avi Chawla - Anatomy of an AI Software Factory]]
- [[Ryan McCue - Most of My Tokens Go to Verification Now]]
- [[Kieran Gill - The State of Agentic Engineering]]
