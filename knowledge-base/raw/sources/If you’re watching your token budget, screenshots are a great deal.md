---
title: "If you’re watching your token budget, screenshots are a great deal"
source: "https://blog.jonudell.net/2026/12/16/if-youre-watching-your-token-budget-screenshots-are-a-great-deal/?utm_source=tldrnewsletter"
author:
  - "[[View all posts by Jon Udell]]"
published: 2026-12-17
created: 2026-12-17
description: "When I'm asked how do to something in a web app my advice is always to take a screenshot and show it to ChatGPT or Claude. These LLM-backed services can identify the app and help you figure out where you are in its UI and what to do next. The spatial intelligence of what we…"
tags:
  - "clippings"
---
When I’m asked how do to something in a web app my advice is always to take a screenshot and show it to ChatGPT or Claude. These LLM-backed services can identify the app and help you figure out where you are in its UI and what to do next. The spatial intelligence of what we call language models is counter-intuitive, and my sense is that many folks have not yet adopted this wildly powerful technique. For those of us building UIs it is equally valuable. Bad layout? Wrong font? Snap a picture, show it to your agent, the picture really is worth a thousand words.

What about the token cost, though? I’d been feeling vaguely guilty about my prolific use of screenshots but, when I finally got around to measuring the cost, the result was another counter-intuitive surprise: screenshots consume vastly fewer tokens than I had thought. Here is [Bram](https://judell.github.io/bram) ‘s token accounting chart for a Claude session.

[![](https://i0.wp.com/jonudell.info/images/screenshots-01.png?w=656&ssl=1)](https://i0.wp.com/jonudell.info/images/screenshots-01.png?ssl=1)

I handed Claude nine screenshots in that session, you can unfold the details to see its breakdown of them.

Claude’s breakdown of nine screenshot in a session
1. **The first look at the tab.** The ECharts legend had wrapped onto the bar in the narrow pane. You asked to squash the chart more gracefully; the legend became chips and the bar a strip.
2. **The strip with chips.** “Where’s the red?” Your messages were under a tenth of a percent, so their segment was under a pixel; every kind got a minimum sliver.
3. **A tooltip reading “Thinking: 119k tokens (26.4%)”.** “What are thinking tokens?” That led to the explanations on chips, in the About dialog and in block headers.
4. **The block list, top rows.** Three asks at once: put the thinking sentence prominently in the pane, give the right pane a close button and Markdown rendering, and fold the eye-watering figures.
5. **Thinking rows, a mix of “(redacted)” and sentences.** “Here we see a mix.” The rows were relabelled to distinguish bouts with a progress note from bouts without.
6. **The whole tab after your relaunch.** “Do not understand the mix.” The rows became “Thinking” and “Thinking · “note””, and the explanation gained the sentence about progress notes.
7. **The Runs under section,** and
8. **The “How these figures are made” fold.** Sent together as “remove these elements”; both were removed once the message arrived as item feedback.
9. **The About Context dialog showing literal `{$item.title}: {$item.explain}`.** “Fix this.” The glossary rows were bound to a prebuilt line.

Those screenshots, which conveyed dense information and drove a lot of feature development, consumed just 3% of the session’s context!

## How Bram manages screenshots

When you paste a screenshot into a terminal-based coding agent (Bram supports Claude Code, Codex, Antigravity, and OpenCode), you’ll see something like this in the terminal.

[![](https://i0.wp.com/jonudell.info/images/screenshots-02.png?w=656&ssl=1)](https://i0.wp.com/jonudell.info/images/screenshots-02.png?ssl=1)

The model sees it but you don’t. Here’s how it looks in Bram.

[![](https://i0.wp.com/jonudell.info/images/screenshots-03.png)](https://i0.wp.com/jonudell.info/images/screenshots-03.png)

Now we’re on the same page, both seeing the thing we are talking about.

This works across all four agents without relying on provider-specific image APIs or clipboard-image injection into the terminal. Instead, it uses a single local-file pipeline from paste to transcript. Bram hands the agent a local file path, not base64 bytes over the terminal. The agent’s own harness then reads that image file, via @path attachment or a Read tool call, and attaches the image payload to the model’s multimodal API request.

## How LLMs tokenize screenshots

None of the frontier multimodal APIs run a text [byte-pair-encoding (BPE) tokenizer](https://huggingface.co/learn/llm-course/chapter6/5) over base64 image strings. Instead, the harness sends the image in a structured multimodal content block (type: “image”, input\_image, or inline binary part), the API decodes the PNG/JPEG back into an RGB pixel grid, scales it to fit a resolution budget, slices it into visual patches or tiles, and passes those patches through a vision encoder that emits a sequence of visual token embeddings into the same transformer context window as text tokens.

For details and multi-agent fact-checks, you can unfold this explanation.

Tiling and token cost across providers

| Provider / Family | Resizing / Tiling Pipeline | Token Cost Formula | Typical Screenshot Cost |
| --- | --- | --- | --- |
| Anthropic Claude (standard tier) | Proportions preserved; downscaled if long edge > 1,568 px or area exceeds ~1.15 MP | Rule of thumb: width × height / 750<br>Exact patch grid: ⌈w / 28⌉ × ⌈h / 28⌉ (28×28 px patches) | ~320 tokens (600×400 crop) to ~1,568–1,600 tokens (full screen, capped) |
| Anthropic Claude (high-res opt-in, newer tiers e.g. 4.7+) | Extended long-edge cap up to 2,576 px | Same 28×28 patch grid | Up to ~4,784 tokens when opted in for dense UI/documents |
| OpenAI GPT Vision (tile-based: GPT-4o / GPT-4 Turbo) | Fit inside 2048×2048, then scale shortest side to 768 px; grid of 512×512 tiles | 85 + 170 × tiles (low detail = flat 85 tokens) | 765–1,105 tokens for typical high-detail screens *(newer OpenAI models also use a 32×32 patch-budget scheme)* |
| Google Gemini (1.5 / 2.0 standard) | Both sides ≤ 384 px → single block; larger images cropped/scaled into 768×768 tiles | 258 tokens per tile *(newer high-res modes offer 560 / 1,120-token tiers)* | 258 tokens (small crop) to ~516–1,548 tokens (multi-tile screen) |

## Claude’s fact-check

Sources: Anthropic’s [Vision](https://platform.claude.com/docs/en/build-with-claude/vision) and [Coordinates and bounding boxes](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates) pages; OpenAI’s [Images and vision](https://developers.openai.com/api/docs/guides/images-vision) guide; Google’s [Image understanding](https://aistudio.google.com/docs/image-understanding) and [Media resolution](https://aistudio.google.com/docs/media-resolution) pages. The overall picture holds: every vendor takes the image as a typed content block and bills by patches or tiles, never by the base64 characters. The cell-level details are mostly right, with a few errors noted below.

#### Anthropic Claude, standard tier

- **Confirmed:** the 1,568 px long-edge limit and the patch formula ⌈w / 28⌉ × ⌈h / 28⌉, both stated on the Vision page.
- **Imprecise:** “area exceeds ~1.15 MP”. The documented second limit is a visual-token cap of 1,568 tokens, not an area. At 784 px per token that is about 1.2 MP; the docs show a 1092×1092 image (1.19 MP) going through unresized.
- **No longer documented:** the “width × height / 750” rule of thumb. The current docs give only the patch formula. Since each patch covers 784 px, dividing by 750 overestimates by about 5%, so it remains a usable approximation.
- **Close:** “~320 tokens” for 600×400. The formula gives 22 × 15 = 330.
- **Close:** “~1,568–1,600 capped”. The cap is 1,568 visual tokens; the docs’ 1920×1080 example costs 1,560. Nothing reaches 1,600.

#### Anthropic Claude, high-resolution tier

- **Wrong:** “opt-in” and “when opted in”. The docs say high-resolution support on Claude 4.7 and later is automatic, with no beta header or client-side opt-in. The way to pay less is to downsample before sending.
- **Confirmed:** 2,576 px long edge, the same 28×28 grid, and the 4,784-token cap.
- **Context missing:** 4,784 is reached only by a 4K image (3840×2160). The docs’ 1920×1080 screenshot costs 2,691 on this tier, which is what a full-screen capture to a current Claude model actually costs by default.

#### OpenAI GPT Vision

- **Confirmed:** fit inside 2048×2048, scale the shortest side to 768 px, count 512 px tiles; 85 base + 170 per tile for gpt-4o and gpt-4.1; low detail is the flat base amount.
- **Model list is dated:** GPT-4 Turbo is not on the current page. The tile-based models listed today are gpt-5.1, gpt-4.1, gpt-4o and gpt-4o-mini (plus deprecated o-series). gpt-5.1 uses 70 + 140 per tile, and gpt-4o-mini uses 2,833 + 5,667.
- **Consistent, not quoted:** “765–1,105”. A 1920×1080 screen scales to 1365×768, which is 3 × 2 = 6 tiles, so 85 + 6 × 170 = 1,105; a 4-tile image is 765. The page gives no worked example for tiles.
- **Confirmed:** the 32×32 patch scheme for newer models (gpt-5.2 through gpt-6-astra, gpt-4.1-mini): patches = ⌈w / 32⌉ × ⌈h / 32⌉, shrunk to a per-model patch budget, then multiplied by 1.2 for most current models. The docs’ example: 1024×1024 costs 1,229 tokens.

#### Google Gemini

- **Confirmed:** 258 tokens when both sides are ≤ 384 px; larger images are tiled into 768×768 tiles at 258 tokens each. The docs’ 960×540 example is 6 tiles, 1,548 tokens, matching the top of the “516–1,548” range.
- **Unconfirmed:** “(1.5 / 2.0 standard)”. The image-understanding page does not say which model generations the 258-token rule applies to. The media-resolution page says Gemini 3 and 4 differ from earlier models, so the attribution is plausible but not stated.
- **Misdescribed:** “newer high-res modes offer 560 / 1,120-token tiers”. On Gemini 3 and 4 the media\_resolution setting is per image, not per tile, and the levels are low 280, medium 560, high 1,120 and ultra\_high 2,240. The default is 1,120, so it is the standard cost on those models, not an opt-in high-res mode.

## Codex’s fact-check

The 3% is Bram’s estimate. Bram assigns every screenshot 1,600 tokens, so the nine images contribute 14,400 tokens to the chart regardless of their dimensions. The percentage describes their estimated share of the context at the last model call. [Bram’s counting rule](https://github.com/judell/bram/blob/8cf66f9538707b8b968e3901c9a3afc765152779/src-tauri/src/context_stack.rs#L55-L58).

The actual count can fall on either side of that estimate. On Claude 4.7 and later, a 600×400 crop uses 330 visual tokens, while a 1920×1080 screenshot uses 2,691 at the model’s default resolution. [Anthropic’s formula and examples](https://platform.claude.com/docs/en/build-with-claude/vision#resolution-and-token-cost).

## Antigravity’s fact-check

- **The closing takeaway lags current Claude defaults.** The paragraph below says a full-screen screenshot “in standard mode tops out around 800–1,600 tokens.” Because Claude 4.7+ enables high-resolution automatically with no standard-mode toggle, a 1920×1080 capture is 2,691 tokens and a Retina/4K full-screen capture hits the 4,784-token cap (~3× higher). Cropping to the widget you’re debugging still keeps it in the few-hundred-token range, so the practical habit holds even though the full-screen ceiling moved.
- **Repeated turns and prompt caching.** A pasted screenshot isn’t paid for once: it rides in the prompt on every subsequent API call until compaction. Earlier text does the same, which is why the *share* of the context window stays small, and prompt caching (which bills repeated prefix tokens at a steep discount while the cache stays warm) is what keeps those re-sends cheap in dollars.
- **Provider scope of Bram’s chart.** Bram’s local-file paste pipeline works across all four agents, as described, but the Context tab’s `Image` breakdown currently only counts images in Claude sessions; the Codex, OpenCode, and Antigravity readers don’t break out image blocks yet ([`context_stack.rs`](https://github.com/judell/bram/blob/8cf66f9538707b8b968e3901c9a3afc765152779/src-tauri/src/context_stack.rs#L72-L76)).

The bottom line is that every major provider converges on the same order of magnitude: a cropped UI screenshot costs a few hundred tokens, and a full-screen screenshot typically runs around 1,000–2,700 tokens (up to ~4,800 for a 4K/Retina capture on Claude’s automatic high-resolution tier).

## What screenshots buy

Screenshots are an unreasonably cheap and effective way to communicate with LLMs. In the session that built Bram’s Context tab I pasted six screenshots, each paired with a prompt of the few words. Four examples show what the pictures conveyed.

| What I typed | What the agent saw | What happened |
| --- | --- | --- |
| “wow. Nice! can we more gracefully squash the chart?” (9 words) | The chart legend wrapping onto the stacked bar in the narrow pane, and in the same frame a stale “Thinking (not re-sent)” label I hadn’t mentioned | Replaced the legend with wrapping filter chips and fixed the stale label in the same pass |
| “where’s the red?” (3 words) | A red “You” chip reading 283 of 407k tokens, next to a stacked bar with no visible red segment | Diagnosed sub-pixel rounding on sight; added a minimum visual width of 0.5% while keeping the exact count in the tooltip |
| “here we see a mix” (4 words) | “Thinking (redacted)” rows interleaved with “Thinking: \<progress note>” rows, the residue of a binary that hadn’t been reloaded | Unified the labeling into “Thinking” versus “Thinking · “note”” and added plain-English explanations |
| “fix this” (2 words) | Raw template text, `{$item.title}: {$item.explain}`, rendered verbatim across all ten rows of the About dialog’s glossary | No clarifying question; bound a prebuilt line property in the markup and the helper, and committed |

Now imagine each of those turns without the picture.

“Can we more gracefully squash the chart?” I would have had to describe the viewport, the legend wrapping, the overlap onto the bar, and which labels collided. And I still wouldn’t have mentioned the stale label sitting nearby, which the agent caught for free because it was in the frame.

“Where’s the red?” In text, the agent’s first move is a question: is the red chip missing from the legend, is the color broken, or is the segment absent from the bar, and what are the numbers? That is a full round trip, probably with a dump of the context stack, to reach a diagnosis it made in a second from the juxtaposition of “283” in the chip and an empty left edge on the bar.

“Fix this.” I would have had to write something like “In the About Context dialog, every glossary row displays the literal expression *{$item.title}: {$item.explain}* instead of the interpolated title and explanation.” Twenty-five words instead of two, and a translation of a visual glitch into framework vocabulary that the agent then has to translate back.

I’d use lots of screenshots even if they were expensive. It was a pleasant surprise to discover how cheap they really are.