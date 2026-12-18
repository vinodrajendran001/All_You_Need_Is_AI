---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-17-jon-udell-screenshots-token-budget
source_title: "If you’re watching your token budget, screenshots are a great deal"
source_author: "Jon Udell"
source_url: "https://blog.jonudell.net/2026/12/16/if-youre-watching-your-token-budget-screenshots-are-a-great-deal/"
tags:
  - source/summary
  - multimodal
  - token-economics
  - coding-agents
source_ids:
  - src-2026-12-17-jon-udell-screenshots-token-budget
status: active
---

# If You're Watching Your Token Budget, Screenshots Are a Great Deal

## Summary

Jon Udell had felt "vaguely guilty" about pasting screenshots into coding agents. When he measured the cost, "screenshots consume vastly fewer tokens than I had thought."

In one Claude session that built a feature of Bram, his agent front end, nine screenshots that "drove a lot of feature development" consumed "just 3% of the session's context", according to Bram's token-accounting chart. The post explains three things:

- how Bram passes screenshots to four agents through a local-file pipeline
- how frontier APIs turn images into visual tokens
- what a few-word prompt plus a picture replaces in text

Unusually, the post includes fact-checks of its own claims by three agents (Claude, Codex and Antigravity). These correct a table the post itself presents. The most important correction is that the 3% is "Bram's estimate", made at a fixed 1,600 tokens per image.

## Key claims

### The session measurement

- Nine screenshots in a Claude session took "just 3% of the session's context".
- **Codex's fact-check: the 3% is an estimate.** "Bram assigns every screenshot 1,600 tokens, so the nine images contribute 14,400 tokens to the chart regardless of their dimensions." The percentage is their estimated share of the context at the last model call. Actual counts "can fall on either side": 330 visual tokens for a 600×400 crop, and 2,691 for 1920×1080 on Claude 4.7 and later.
- **Antigravity's fact-check: the image breakdown is Claude-only.** Bram's `Image` breakdown "currently only counts images in Claude sessions". The Codex, OpenCode and Antigravity readers do not break out image blocks yet.

### How Bram passes images

- Bram supports Claude Code, Codex, Antigravity and OpenCode. It uses "a single local-file pipeline from paste to transcript" and does not rely on provider image APIs or on injecting clipboard images into the terminal.
- "Bram hands the agent a local file path, not base64 bytes over the terminal." The agent's own harness then reads the file, via an `@path` attachment or a Read tool call, and attaches the image to the multimodal request.
- The user sees the screenshot in the transcript too: "Now we're on the same page".

### How images become tokens

No frontier API runs a text BPE tokenizer over base64. The image goes in a typed content block. The API decodes it, scales it to a resolution budget, slices it into patches or tiles, and passes these through a vision encoder. The post's table was then corrected by Claude's fact-check against vendor documentation:

- **Claude, standard tier.**
  - Patch formula "⌈w / 28⌉ × ⌈h / 28⌉" with a 1,568 px long-edge limit.
  - The second limit is a "visual-token cap of 1,568 tokens", not an area.
  - A 600×400 crop is 330 tokens; the documentation's 1920×1080 example is 1,560.
  - The table's "width × height / 750" rule of thumb is no longer documented and overestimates by about 5%.
- **Claude high resolution (4.7 and later).**
  - The table called this "opt-in", which is "Wrong". It is automatic: "The way to pay less is to downsample before sending."
  - A 1920×1080 screenshot costs 2,691 tokens. The 4,784-token cap is reached only by a 4K image.
- **OpenAI.**
  - Tile models cost 85 + 170 per tile (gpt-4o, gpt-4.1), so a 1920×1080 screen is 6 tiles = 1,105 tokens.
  - gpt-5.1 uses 70 + 140 per tile.
  - Newer models use a 32×32 patch budget, "multiplied by 1.2 for most current models", so 1024×1024 costs 1,229.
- **Gemini.**
  - 258 tokens per 768×768 tile; the documentation's 960×540 example is 1,548.
  - On Gemini 3 and 4 the setting is per image, at levels of 280, 560, 1,120 and 2,240. The default of 1,120 is the standard cost, not an opt-in high-resolution mode.
- **Bottom line.** "a cropped UI screenshot costs a few hundred tokens, and a full-screen screenshot typically runs around 1,000–2,700 tokens (up to ~4,800 for a 4K/Retina capture on Claude's automatic high-resolution tier)."
- **Re-sends.** "A pasted screenshot isn't paid for once: it rides in the prompt on every subsequent API call until compaction". Prompt caching "is what keeps those re-sends cheap in dollars".

### What the pictures replace

Each screenshot was paired with a prompt of a few words: "wow. Nice! can we more gracefully squash the chart?" (9 words), "where's the red?" (3), "here we see a mix" (4) and "fix this" (2).

- On the "where's the red?" screenshot, the agent "Diagnosed sub-pixel rounding on sight" from a chip reading 283 of 407k tokens.
- On the chart screenshot, it fixed a stale label nobody had mentioned, "because it was in the frame".
- In text, "Fix this" would have needed "Twenty-five words instead of two" plus a translation into framework vocabulary.

Udell's conclusion: "I'd use lots of screenshots even if they were expensive."

## Why it matters

[[Computer Use Agents]] currently says screenshots are "expensive". This post adds the per-image price list that page lacks, from a different use: a human pasting a few targeted screenshots into a coding chat, not an agent taking one every step. Cropping matters most. A cropped widget costs a few hundred tokens, while a full screen on current Claude defaults costs 2,691.

The re-send point puts images in the same position as any other early context in [[Context Engineering]]. They ride along until compaction, and their dollar cost depends on [[KV Cache]] hits. Bram's design of handing over a file path rather than pasted bytes is a [[Coding Agent Harness]] choice: one pipeline works across four agents because each agent's own harness attaches the image.

## Tensions / open questions

- **Nine or six?** The post says "I handed Claude nine screenshots in that session" and later "In the session that built Bram's Context tab I pasted six screenshots". These may be different sessions or a slip.
- **The 3% is modelled, not measured.** It uses a fixed 1,600 tokens per image, so it could be too high or too low. It is a share of one session's context and comes with no dollar figure.
- **The fact-checks correct the post itself.** The table it presents calls Claude high resolution "opt-in", which is wrong. Antigravity's check quotes a closing claim, "800–1,600 tokens", that does not appear in the captured text, which suggests the post was edited after the checks ran.
- **Cost per completed task is still missing.** The post shows that screenshots are cheap per image in a chat. It does not show the cost of a computer-use loop that sends a full screen every step, which [[Computer Use Agents]] lists as unknown.
- **The author built the tool.** Bram is Udell's own tool, and its Claude-only image accounting limits the evidence to Claude sessions.

## Affected pages

- [[Computer Use Agents]]
- [[Context Engineering]]
- [[Coding Agent Harness]]

## Raw capture

- [[knowledge-base/raw/sources/If you’re watching your token budget, screenshots are a great deal]]

## Citations

- Canonical URL: <https://blog.jonudell.net/2026/12/16/if-youre-watching-your-token-budget-screenshots-are-a-great-deal/>
- By Jon Udell on blog.jonudell.net. The capture's author field reads "View all posts by Jon Udell", a scraped link label; the author is Jon Udell. Its published field is December 17, 2026, but the URL path dates the post December 16, 2026; the published field is used here. Captured December 17, 2026. The captured link carried a `utm_source=tldrnewsletter` parameter, removed here.
- The token formulas are vendor documentation as relayed and checked by agents, not independent measurements. The session figure is Bram's estimate.

## Related pages

- [[Computer Use Agents]]
- [[Context Engineering]]
- [[Coding Agent Harness]]
- [[KV Cache]]
- [[Vision-Language Grounding]]
- [[Agent Observability]]
