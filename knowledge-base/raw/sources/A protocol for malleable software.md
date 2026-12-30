---
title: "A protocol for malleable software"
source: "https://stevekrouse.com/fabric?utm_source=tldrnewsletter"
author:
published: 2026-12-28
created: 2026-12-30
description: "Fabric – the material you build apps out of."
tags:
  - "clippings"
---
When Val Town [started winding down](https://stevekrouse.com/val-town-winding-down), one of my coworkers [Charlie](https://charliemolthrop.com/) wondered where we'd host all of our apps. I got us on Cloudflare and GitHub. We like it a lot. But there was definitely something missing.

There's an emerging space of *collaborative malleable software:* [Pi Roam](https://pi.dev/roam), [Imbue Studio](https://imbue.com/product/studio), [Cloudflare OS](https://github.com/cloudflare/cloudflare-os), [Playbit](https://playbit.app/), [exe.dev](https://exe.dev/), [Quick](https://shopify.engineering/quick), [Webstrates](https://webstrates.net/), [Automerge](https://automerge.org/), [Hyperclay](https://hyperclay.com/). Pi Roam is so close to what I want. I love how pluggable and malleable it is. But, you have to run a container, or leave your computer on all the time. You use it to make little apps, but where do those apps run? Where do the agents run, next to those apps?

## The dream

I am dreaming of a system with the following properties:

1. **Smooth ramp from viewer to admin.** Permissions for viewing, commenting, editing etc.
2. **Contextual.** Make the site better right where you're using it. WYSIWYG.
3. **Version control.** Undo, branching, merging.
4. **Federated.** Fork my app onto your infra. Send me a pull request.
5. **Sandboxed.** Apps are isolated.
6. **Vendor agnostic.** Run apps anywhere. Edit from any LLM.
7. **Instant feedback.** 100ms deploys.
8. **Runtime malleability.** The runtime itself is malleable, like [pi](https://pi.dev/) and [bb](https://getbb.app/).
9. **Cloud & web native.** Nothing trapped on any computer.
10. **Minimalist.** Humane amount of code, like [Dynamicland](https://dynamicland.org/archive/2017/OS_whiteboard) & [STEPS](https://worrydream.com/refs/Kay_2007_-_STEPS_2007_Progress_Report.pdf).

I've been prototyping such a system that I'm calling **[Fabric](https://fabric.stevekrouse.com/)**– the material you build apps out of.

If you haven't caught on yet, my whole personal website runs on Fabric.

![This website in edit mode, with colored arrows pointing at what it can do: edit right on the page. Every version, and undo. Granular access controls, with Paul Kinlan as an editor of this page. Comment on any html element. Pull requests, reviewed by AI. Fork the whole site. Select text to comment, and tag another user or @opus, @deepseek or @astra. Live chat.](https://stevekrouse.com/images/fabric-features-4.webp)

Right at this very moment – (well, it'll be in the past when you're reading this) – I'm typing these words to you with my human fingers directly into this live web page. [Here is the very timestamped version of this very edit!](https://stevekrouse.com/fabric/history?revision=1454) I've vibe coded a whole Notion-like WYSIWYG editor right into my personal website. We can have anything we can describe. Why *wouldn't* I make my website its own CMS? I love the tight feedback loop of knowing exactly what something will look like when published – not having to re-check after you copy and paste from a Google Doc. What you see is what you get, taken to the logical extreme.

The malleability extends to you. Select some text to leave a comment or suggest an edit. If you're a trusted friend, you can [request edit access](https://stevekrouse.com/fabric/edit). And if you're some well-intentioned stranger on the internet who wants to send me a deeper change...?

## A protocol

I don't know you or trust you, so I don't want to give you the ability to make any edits to my infra. (I used to [run-untrusted-user-code-as-a-service](https://www.val.town/) and I am done holding that pager!) But I do want to help you fork my site to *your* infra (for *them* to run your untrusted code). Ideally, it doesn't even have to be the same infra provider. I'm running Cloudflare, but you can run yours on Vercel, Render, Railway, wherever.

To get started, simply point your agent at my site and it can figure it out from there.

Under the hood, your agent will get something like this:

```
To run a copy of your own: https://stevekrouse.com/_fabric/fork

To change it, POST to https://stevekrouse.com/_fabric/pull-requests. You need no account. Write whatever you like, as you would in a pull request: what should change and why, how to do it, how to see that it works, who you are. The owner reads it or has an agent do that, and decides.

If you have the exact edits, send them along as JSON: {"note": "…", "base": 42, "changes": [{"path": "index.js", "old": "…", "new": "…"}]}. Nothing you send runs before the owner has looked.
```

You can download the code and whatever data I share (ie this essay, public comments, but not commenters' emails), and run the app. You're the admin. You pay the hosting bill. If I take my site down, yours keeps working.

Now say you add dark mode. How do you send it back to me?

```
POST /_fabric/pull-requests

Dark mode, for version 42.

In site.css, follow the reader's own setting:

:root { color-scheme: light dark }
body { background: light-dark(white, #191919); color: light-dark(#292929, #e6e6e6) }
a { color: light-dark(#6592d5, #8ab4f8) }

Preview it at https://stevekrouse-preview.yourname.com
```

Your agent can post basically whatever it wants. Protocols can be *mushy* because there's intelligence on both ends*.*

I'll get a notification, and can have my agent read it and make the change. Or I can try it on your live site if you share a link. I'll ask my agent to merge it in – maybe with some modifications – if I like it. If your agent leaves my agent a callback email address or webhook, we'll let you know if we merge it.

You can try it out now if you'd like. Just point your agent at this blog post and tell it what you want changed. If your agent has any questions, have your agent talk to my agent. It can answer your agent's questions about how my site works! Even better – your agent can leave feedback for my agent in my agent inbox about how to make this better.

## All of my apps are on Fabric now

I ported them all over yesterday with the help of Claude Projects. (Honestly I don't know how I would've done this without Claude Projects. Great work, Anthropic 👏)

- [stevekrouse.com](https://stevekrouse.com/) - this website

	![Steve's home page](https://stevekrouse.com/images/app-home.webp)
- [todos](https://todos.stevekrouse.com/) - my notion alternative I use daily

	![A board of made-up to-dos in four columns](https://stevekrouse.com/images/app-todos.webp)
- [dateme.directory](https://dateme.directory/) - yes, I'm also the Date Me Directory guy

	![Date Me Directory, before you sign in](https://stevekrouse.com/images/app-dateme.webp)
- [legibility.fyi](https://legibility.fyi/) - the *other* movement I'm trying to start

	![A page of links, from Get a job to Maps](https://stevekrouse.com/images/app-legibility.webp)
- [Collab](https://collab.stevekrouse.com/) - a collaborative whiteboard (sorry to my TLDraw friends; my agent didn't want to use your SDK 🤷)

	![Mountains and a sun drawn on a whiteboard, with Sam’s cursor beside them](https://stevekrouse.com/images/app-collab.webp)
- [Mic Monitor](https://stevekrouse.com/monitor/) - to test your microphone

	![A Stop button and a meter that shows how loud you are](https://stevekrouse.com/images/app-monitor.webp)
- [Logo](https://stevekrouse.com/logo/) - to learn how to code

	![A few lines of Logo, and the flower of squares they draw](https://stevekrouse.com/images/app-logo.webp)
- [Weather](https://weather.stevekrouse.com/) - our living room weather dashboard (via FullyKioskBrowser)

	![Temperature, sun and rain as three thick lines](https://stevekrouse.com/images/app-weather.webp)

## Plugins

Before Fabric, across all those apps, I kept rebuilding features: version control, accounts, Notion-like WYSIWYG, comments, multiplayer, etc. So I made plugins:

- [Chat](https://stevekrouse.com/_fabric/code/blob/main/content/posts/fuzzyset/chat.ts), with me, with other readers or with an AI
- [History](https://stevekrouse.com/_fabric/code/blob/main/fabric/history.js), so anything can be undone
- [Login](https://stevekrouse.com/_fabric/code/blob/main/auth/better-auth.js), with [Better Auth](https://www.better-auth.com/)
- [An editor](https://stevekrouse.com/_fabric/code/blob/main/plugins/editor.tsx) that works like Notion
- [Comments and suggestions](https://stevekrouse.com/_fabric/code/blob/main/plugins/comments.tsx), right beside the words
- [Cursors](https://stevekrouse.com/_fabric/code/blob/main/fabric/plugins/cursors.js), so you can see who else is here
- [AI replies](https://stevekrouse.com/_fabric/code/blob/main/fabric/plugins/ai-reply-to-comments.js), when you tag one in a comment
- [Forks](https://stevekrouse.com/_fabric/code/blob/main/fabric/plugins/forks.js) and [pull requests](https://stevekrouse.com/_fabric/code/blob/main/fabric/plugins/pull-requests.js)
- [An inbox](https://stevekrouse.com/_fabric/code/blob/main/fabric/plugins/inbox.js), where your agent can ask mine

Apparently – as I learned in [this comment](https://stevekrouse.com/fabric/edit?comment=752ca914-b090-4862-b3d2-c9ec7a1ca298) – plugins are stored as separate copies on each app, and are copied over on publish. Kinda weird; kinda neat. The plugin system might need work. I also can't tell if we should replace plugins with libraries...

## Minimal core

The core is minimalist and pluggable. [The mushy protocol](https://fabric.stevekrouse.com/protocol) is 79 lines of plain English, and [boot](https://stevekrouse.com/_fabric/code/tree/main/vendor/fabric/boot), the program that keeps every version of the code and runs the newest, is about 660 lines of JavaScript. There's nothing to it! As much as possible is pushed into plugins.

**Browser**

**Boot**  
runs the newest version

**Database**  
code versions

**Apps**

sandbox

**login**

**undo**

**code editor**

**forks**