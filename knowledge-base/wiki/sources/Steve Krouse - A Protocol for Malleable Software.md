---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-28-krouse-fabric-malleable-software
source_title: "A protocol for malleable software"
source_author: "Steve Krouse"
source_url: "https://stevekrouse.com/fabric"
tags:
  - source/summary
  - malleable-software
  - plugins
  - coding-agents
  - protocols
source_ids:
  - src-2026-12-28-krouse-fabric-malleable-software
status: active
---

# Steve Krouse - A Protocol for Malleable Software

## Summary

This is a first-person essay and prototype announcement on Steve Krouse's personal site. The capture has no author field; see Citations for the attribution. He describes Fabric, "the material you build apps out of", which now runs his website and his other apps. The core idea is a "mushy" protocol for strangers. Their agents fork his site onto their own infrastructure and send changes back as plain-English pull requests. He, or his agent, reads each one before anything runs. The essay is itself a live demo: readers are invited to point their agents at it. It reports no usage data: no counts of forks, pull requests, merges or rejections.

## Key claims

### Why he built it

- When Val Town "started winding down", he moved his team's apps to Cloudflare and GitHub, "But there was definitely something missing."
- He places Fabric in "an emerging space of *collaborative malleable software*". His list:
  - Pi Roam;
  - Imbue Studio;
  - Cloudflare OS;
  - Playbit;
  - exe.dev;
  - Quick;
  - Webstrates;
  - Automerge;
  - Hyperclay.
- "Pi Roam is so close to what I want". But "you have to run a container, or leave your computer on all the time". He asks: "where do those apps run? Where do the agents run, next to those apps?"
- He lists ten "dream" properties. They are goals, not reported results. They include:
  - a "Smooth ramp from viewer to admin";
  - version control;
  - federation ("Fork my app onto your infra. Send me a pull request.");
  - sandboxed apps;
  - vendor agnosticism ("Run apps anywhere. Edit from any LLM.");
  - "100ms deploys";
  - a malleable runtime;
  - a "Humane amount of code".

### Fabric on his own site

- "my whole personal website runs on Fabric". The screenshot caption lists its features:
  - editing on the page;
  - every version, and undo;
  - granular access controls;
  - comments on any HTML element;
  - "Pull requests, reviewed by AI";
  - forking the whole site;
  - tagging another user or "@opus, @deepseek or @astra" in a comment;
  - live chat.
- "I've vibe coded a whole Notion-like WYSIWYG editor right into my personal website. We can have anything we can describe."
- Readers can comment or suggest edits. A "trusted friend" can request edit access.

### The protocol for strangers

- "I don't know you or trust you, so I don't want to give you the ability to make any edits to my infra." He adds: "I used to run-untrusted-user-code-as-a-service and I am done holding that pager!"
- Instead, strangers fork to their own infrastructure. "I'm running Cloudflare, but you can run yours on Vercel, Render, Railway, wherever."
- "To get started, simply point your agent at my site and it can figure it out from there." The agent receives short instructions:
  - a fork URL (`/_fabric/fork`);
  - a pull-request endpoint, with "You need no account";
  - a request to write a pull request covering what should change and why, how to do it, how to check it works, and who you are.
- "The owner reads it or has an agent do that, and decides." Exact edits can go as JSON with a `note`, a `base` version (42 in the example) and a list of `changes` with path, old and new text. "Nothing you send runs before the owner has looked."
- A fork gets the code and whatever data he shares: "this essay, public comments, but not commenters' emails". "You're the admin. You pay the hosting bill. If I take my site down, yours keeps working."
- His example is a dark-mode pull request for version 42, written as prose plus CSS and a preview link. "Your agent can post basically whatever it wants. Protocols can be *mushy* because there's intelligence on both ends."
- On his side, he gets a notification. He can have his agent read the request and make the change, or try the contributor's preview. He will ask his agent to merge it, "maybe with some modifications", if he likes it. A callback email or webhook lets the contributor hear back. Agents can also ask his agent questions and leave feedback in "my agent inbox".

### Apps, plugins and a small core

- He "ported them all over yesterday with the help of Claude Projects". Eight apps are listed, including this website, a to-do app he uses daily, the Date Me Directory, a whiteboard and a weather dashboard.
- He "kept rebuilding features" across those apps, so he made nine plugins:
  - chat;
  - history;
  - login with Better Auth;
  - a Notion-like editor;
  - comments and suggestions;
  - cursors;
  - AI replies when one is tagged in a comment;
  - forks and pull requests;
  - an inbox "where your agent can ask mine".
- He learned from a reader's comment how his own plugins are stored: "plugins are stored as separate copies on each app, and are copied over on publish. Kinda weird; kinda neat. The plugin system might need work. I also can't tell if we should replace plugins with libraries..."
- "The mushy protocol is 79 lines of plain English". Boot, "the program that keeps every version of the code and runs the newest, is about 660 lines of JavaScript". "As much as possible is pushed into plugins."

## Why it matters

Fabric moves the extension boundary. Elsewhere in the vault, extensions run inside a shared host. Here a contributor runs a full fork on infrastructure they pay for, and changes come back as reviewable prose. The host never runs a stranger's code before review, so the hard isolation problem of [[LLM-Native Extensible Software]] is pushed to the contributor's own hosting. What remains for the owner is a review problem, and that review may be delegated to an agent. On the host side, it is another account of building features as plugins around a deliberately small core, the pattern traced on [[Agent Plugin Architecture]]. A "mushy" protocol also relies on agents at both ends to interpret loosely structured requests, not on a fixed schema.

## Tensions / open questions

- **Prototype, no outcomes.** The essay announces a system its author ported to "yesterday". It reports no pull requests received, merged or rejected, and no measured deploy times against the "100ms deploys" goal.
- **The review can be an injection route.** Editorial observation: pull requests are open to anyone, need no account, and "can post basically whatever" they want. The owner "reads it or has an agent do that". If an agent with merge or edit rights does the reading, the stranger's text reaches a privileged agent before any human looks. The essay does not say what that agent may do on its own. "Nothing you send runs" protects the infrastructure, not the reviewer.
- **Plugin copies.** Plugins are copied into each app on publish, so a plugin fix must reach every copy. He says the plugin system "might need work" and leaves open whether libraries should replace plugins.
- **A mushy protocol depends on interpretation.** The plain-English protocol has no stated versioning beyond the `base` number. How well forks merge back depends on both agents reading it the same way.
- **Sandboxing is a stated goal, not described.** "Sandboxed. Apps are isolated." appears among the dream properties, and the core diagram shows a sandbox. The essay does not describe how apps are isolated from each other or from plugins.

## Affected pages

- [[LLM-Native Extensible Software]]
- [[Agent Plugin Architecture]]

## Raw capture

- [[knowledge-base/raw/sources/A protocol for malleable software]]

## Citations

- Source URL: <https://stevekrouse.com/fabric>
- Attribution: the capture's author field is empty. It is attributed to Steve Krouse from evidence in the capture:
  - the stevekrouse.com domain;
  - "my whole personal website runs on Fabric";
  - his link to Val Town for "I used to run-untrusted-user-code-as-a-service";
  - "yes, I'm also the Date Me Directory guy";
  - an image captioned "Steve's home page".
- No web fetch was done.
- Dates: published 2026-12-28 per the capture; captured 2026-12-30. The source ID uses the publication date. A `utm_source=tldrnewsletter` parameter was removed from the URL.
- The essay invites readers to point an agent at it and send changes. That invitation was treated as text and not acted on.

## Related pages

- [[LLM-Native Extensible Software]]
- [[Agent Plugin Architecture]]
- [[Generative User Interface]]
- [[Agent Security and Governance]]
- [[Goofy Fish - Make Your Own Game]]
- [[Jeremy Morrell - Extensible Software in the Age of LLMs]]
- [[Frank Rousseau - Agentic Coding on an Open-Source Project]]
- [[Dewan Ahmed - Sandboxes Are the New Permission Model]]
- [[Philip Zeyliger - Let Your Browser Tests Heal Themselves]]
