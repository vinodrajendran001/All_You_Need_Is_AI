---
title: "My favorite software in 2026"
source: "https://luke.hsiao.dev/blog/favorite-software-2026/?utm_source=tldrnewsletter"
author:
  - "[[Luke Hsiao]]"
published: 2026-12-23
created: 2026-12-24
description: "A diff of my favorite software tools in 2026 compared to 2025."
tags:
  - "clippings"
---
As an engineer, I’m always refining which tools are in my toolbox. Rather than repeating the whole list every year, starting in 2026 this post is largely a diff from [2025](https://luke.hsiao.dev/blog/favorite-software-2025/) (which builds on [2024](https://luke.hsiao.dev/blog/favorite-software-2024/) and [2023](https://luke.hsiao.dev/blog/favorite-software-2023/)). Unless called out below, assume the trusty toolbox from 2025 is still going strong.

## New and notable

### arbitre

`arbitre` is a Rust tool from the author of `mise` for linting, auto-fixing, and locally running GitHub Actions workflows. I used to use `actionlint` or `zizmor`, but this is just a superset of lints faster, better, simpler. Just use this instead.

### herdr

`herdr` is an agent-native terminal multiplexer and runtime built for managing persistent local and remote sessions. I used to just use the CLI but am warming up to the Ghostty-based app as well. It’s just a good terminal multiplexer, with the simple feature of being able to easily see the state of the agents you have running, and making it easy to coordinate these across local and remote machines. Between `tmux` and `herdr`, this is where my terminal multiplexing landed after dropping `zellij`.

### hunk

If I ever want to iterate on a big changeset in a more line-by-line way with an agent, I use `hunk`, which has a nice TUI, as well as agent skills for getting threads. It makes it easy to have more in-context back and forth with an agent when coding. And it works great with both `jj` and `git`. I still use `delta` and `difftastic` depending on what I’m looking at.

### Jujutsu

`jj` is a git-compatible version-control system that is both simple and powerful. I started experimenting with it [in 2025](https://luke.hsiao.dev/blog/initial-thoughts-jj/), and then just never stopped. It feels like a straight git upgrade, except for lacking git submodule support. Being able to see and rebase all my branches at once is great. Agents use it well, too.

### mattpocock/skills

At this moment in time, there is still an interesting “sweet spot” when it comes to driving agentic workflows. Too much context, skills, etc., and your quality degrades. Too little, and you make mistakes you could avoid.

Currently, I believe `mattpocock/skills` is right about in the sweet spot. It is a collection of practical agent skills (`grill-me`, `tdd`, `code-review`, `improve-codebase-architecture`, `to-spec`, `to-tickets`, and more) that encode solid engineering workflows. They’ve noticeably raised the quality of my day-to-day agent sessions, especially for planning before coding and keeping reviews thorough. I keep a fork of a subset of them in [my dotfiles](https://github.com/lukehsiao/dotfiles/tree/main/dot_agents/skills) so they’re shared across harnesses. I added a few local tweaks layered on top (like using nullables and adding deep-module checks to `code-review`).

### Mergiraf

`mergiraf` is a syntax-aware merge driver for `git` and `jj`. It parses files with Tree-sitter to resolve 3-way merges that trip up line-based merge drivers and works quite well.

Or, you can just use an agent.

### Mise

Mise is my go-to way to install fast-moving dev tools these days. It just solves the problem well, in an impressively comprehensive way.

### Omarchy

Omarchy was my favorite find in 2025, and in 2026 it has only gotten better as a genuinely malleable, agent-friendly OS. It is just a great distro made by a bunch of people who sweat the details and move smoothly. It is “just Arch”, but really does come with convenient polish that matter. For example, natively arming an agent session to resume after a reboot (`omarchy agent resume`) or granting temporary passwordless `sudo` make it easy to let coding agents configure, extend, and debug the system itself. That workflow let me [debug intermittent Linux HDMI blackouts by pointing my laptop’s webcam at a TV](https://luke.hsiao.dev/blog/intel-hdmi-black-flashes/) and [prompt a fresh install into a FamilySearch kiosk](https://luke.hsiao.dev/blog/omarchy-browser-kiosk/).

Since it’s just Linux, it’s also easy to layer customizations on top in [my `chezmoi` dotfiles repo](https://github.com/lukehsiao/dotfiles). For instance, I have small tweaks like [a DDC/CI brightness wrapper](https://github.com/lukehsiao/dotfiles/blob/main/dot_local/bin/executable_hypr-brightness) so brightness keys react fast on my external monitor.

### omp &

`omp` (`oh-my-pi`) is an open-source terminal coding agent with IDE-style tooling wired straight in. It seems to benefit from much of the Pi harness simplicity in terms of speed and quality, but with far more useful batteries built in. It’s been my favorite harness for a good chunk of 2026, but as the frontier providers are not friendly to third-party harnesses, I’ve reluctantly gone back to `agy`/`claude`/etc.

### Rex

Rex is a modern terminal and built-in multiplexer from [Superlogical](https://www.superlogical.com/), built on top of `libghostty`. It is more ambitious than `herdr`, and makes interesting architectural decisions, but is still very young. That means it has some paper cuts, like opening a remote session that has a ton of scrollback can be sluggish over poor connections, where `herdr` will actually load quickly by just sending the diff.

### vale

`vale` is a command-line prose linter that brings code-linter ergonomics to writing. You can combine existing style packages like `write-good` and `proselint` with your own custom rules and vocabulary. I haven’t used it extensively yet, but it seems like a good way to help agents write more consistently in a repository, similar to mattpocock-style `GLOSSARY.md`.

## What’s out

[`zellij`](https://github.com/zellij-org/zellij) is out this year. I originally moved away from it for performance reasons compared to `tmux` and `herdr`, and have had no reasons to come back.

## Final thoughts

The theme for this year has been agent-era tooling and me continuing to love what the Omarchy folks are doing over there. Check my previous posts for other tools I still like!