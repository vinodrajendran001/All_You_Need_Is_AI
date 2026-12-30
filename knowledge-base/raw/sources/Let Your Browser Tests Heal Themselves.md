---
title: "Let Your Browser Tests Heal Themselves"
source: "https://blog.exe.dev/lazycue?utm_source=tldrnewsletter"
author:
  - "[[Philip Zeyliger]]"
published: 2026-12-30
created: 2026-12-30
description: "Playwright maintenance got you down? Let LazyCue self-heal your text-based test."
tags:
  - "clippings"
---
The deterministic test lobby has [taken us for fools](https://blog.exe.dev/big-serverless-has-taken-us-for-fools). In the context of browser tests (Selenium, Playwright, Cypress), we often encode the test in a way that’s tied up with the implementation details, and then have to deal with the tedium of fixing it. We react to a test failure by cutting and pasting it into an agent, and then blindly (let’s be honest) committing that.

I found myself doing this with Shelley’s Playwright tests, and LazyCue was born as a result. In LazyCue, the test is a paragraph or so describing what you want to test. On the first run, a “cache” of browser instructions is stored. In CI, that cache is executed, but if it fails, LazyCue calls out to an (embedded) agentic loop to “heal” the cache. If it can do that, it commits the changes, and CI forges ahead, **and pushes the modified tree**. CI modifying the tree under test isn’t new to us. Our [Lightweight Merge Queue](https://blog.exe.dev/sketch/lightweight-merge-queue) (no longer on GitHub Actions, but otherwise fundamentally similar) has been modifying the tree under test for formatting for almost two years now.

## Here’s an Example

You can embed LazyCue in Go’s test framework, but you can also call it directly:

```
$ export ANTHROPIC_API_KEY=...
$ go run github.com/boldsoftware/shelley/lazycue/cmd/lazycue@latest \
    --base-url https://blog.exe.dev/ \
    'navigate to /sharing-with-agents and verify there is a youtube embed'
PASS  [generated → v1]  3.046s total, 3.035s agent
  navigate to /sharing-with-agents and verify there is a youtube embed
  ✓ navigate /sharing-with-agents                       490ms
  ✓ wait_visible iframe[src*='youtube']                   1ms
  ⚡ 7,175 in / 120 out tokens  ~$0.029
```

On the first run, LazyCue’s embedded agent writes a test. The second run is much faster because LazyCue reuses the cached cues.

```
$ go run github.com/boldsoftware/shelley/lazycue/cmd/lazycue@latest \
    --base-url https://blog.exe.dev/ \
    'navigate to /sharing-with-agents and verify there is a youtube embed'
PASS  [cached v1]  861ms
  navigate to /sharing-with-agents and verify there is a youtube embed
  ✓ navigate /sharing-with-agents                       547ms
  ✓ wait_visible iframe[src*='youtube']                   1ms
```

## And a Video

Naturally, LazyCue can generate videos of what it’s doing. This is a Shelley test that makes sure that ANSI color codes are correctly shown in tool output.

<video controls="" width="600" height="1110"><source src="https://blog.exe.dev/assets/lazycue-ansi-colors.mp4" type="video/mp4"></video>

## Where Is the Cache?

The best camera is the one you have with you. The best cache is the one your CI system already carries around: `git`. It turns out this works fine, as long as you’re willing to put aside the dogma that CI must not change the repo under test.

## Does It Work? Is There a Lot of Cache Churn?

It works. The cache churn has been minimal.

More seriously, as we’ve done more and more agentic development, I’ve found that I don’t have as much of a “feel” for which tests are really important and fail for the right reasons. LazyCue tests are no different from any other kind of test in this respect.

## What’s in a Name?

When you forget your line in the theater, someone will give you a **cue**. All the other theater names (Playwright, Puppeteer, Stagehand, …) were taken, so LazyCue is the name of this little bit.

## Use It or Write Your Own

If you’re interested, it’s dead simple to call out to LazyCue as its own thing or embed it in your own tests. If you’re outside the Node ecosystem, LazyCue brings the extra benefit of not requiring Node to run browser tests, thanks to the excellent Go [chromedp](https://github.com/chromedp/chromedp) library that it depends on. LazyCue is in the Shelley Git repo at [https://github.com/boldsoftware/shelley/tree/main/lazycue](https://github.com/boldsoftware/shelley/tree/main/lazycue).