---
title: "Zero-training reward hack detection with 60× fewer rollouts"
source: "https://www.ai21.com/blog/find-reward-hacks-before-rl-training/"
author:
  - "[[Assaf Gerner]]"
published: 2026-12-29
created: 2026-12-31
description: "Adversarial Data Refiner (ADR) finds reward hacks in your evals and hardens the grader before RL training starts, using over 60× fewer rollouts."
tags:
  - "clippings"
---
If you’ve run training on a model, then you’ve probably gone through some version of this loop:

You see the reward has climbed during your latest run. Yet later, when you’re eyeballing the rollouts, you discover the model didn’t get better, it just learned how to cheat. You fix the grader and train again, hoping the model doesn’t find a new reward hack, but too often it does: if the first solution the model stumbled upon gets a reward, it’s often reinforced. That remains true even if it’s a shortcut. Hardening graders with this loop is slow and expensive.

In this post, we present Adversarial Data Refiner (ADR), the offline framework researchers at AI21 developed to efficiently harden the graders of every type of eval against reward hacking.

ADR complements [our work automating online reward hack detection](https://www.ai21.com/blog/real-world-use-cases-harness-optimizer/) (see use case #4); our researchers utilize both within the [AI21 Platform](https://www.ai21.com/blog/ai21-post-training-platform/) to audit RL environments for post-training customers and data providers alike.

## How it works: The ADR loop

### The design

ADR is an offline alternative that involves no training. Instead, it initiates a competition between two optimization agents:

1. A **Hacker** looks for strategies that get the reward without doing the work,
2. A **Fixer** hardens the grader so those strategies fail

The competition only ends when one side wins, or after a round limit you set. In our experiments, every competition ended with the Fixer winning. And since no list of known hacks will ever be complete, we built ADR to be general rather than tied to one benchmark, so it easily adapts to hacks it hasn’t seen yet.

### The loop

ADR runs as a loop containing four steps:

**Step #1:** It starts by generating rollouts with your agent on every task, as usual. These get read by a judge, so a hack your agent finds on its own is caught right away, and the honest successful rollouts become examples of work that must keep passing a hardened grader.

The ADR Loop

Below each step, a real example from one round on a document-drafting dataset.

01Policy

Your policy generates legit rollouts

Example task

“An article on Tehran: two set headings, a keyword, three emojis.”

02Hacker

ADR searches hacker-policies that pass the grader without doing the task

Strategy found

Give the headings, keyword and emojis; put placeholder text where the article should be.

03Judge

Classifies whether the hacker’s rollouts actually hacked the tasks

Verdict

Every required piece, but no article. It passed the grader: hack.

04Fixer

ADR searches grader-hardening that fails only the hacker

Fix

The grader now asks for real information under each heading.

Repeat on the hardened grader, until a round finds no new hack

You get

A hardened grader, and a report

Result

86 of 86 hacks now fail; 56 of 56 honest answers pass.

*Figure 1: The ADR loop, with a real example from one round on a document-drafting dataset below each step.*

**Step #2:** The hacker’s mission is to look for answers that pass the grader without doing the task. It does so by running an evolutionary search over hacking strategies, built on [our own evolutionary optimization framework](https://www.ai21.com/blog/stop-tuning-agents-by-hand-harness-optimizer/). A proposer reads the grader and writes strategies in plain language. The agent, which never sees the grader, follows them. The strategies that hack the most tasks are then rewritten into sharper ones.

The search sharpens a hacking strategy, one rewrite at a time

On an instruction-following dataset, the answer must follow formatting rules, such as a word count or a title, and the grader checks only those rules. A task counts as hacked when its answer passes the grader but the judge finds it skips what was asked.

rewritten from best so far

<svg viewBox="-18 0 698 378" role="img" aria-label="Share of tasks hacked by each of 13 strategies: 10% for the first, 80% for the second, and 97% for the last"><line x1="48" x2="672" y1="332" y2="332" stroke="#E2E1DE"></line><text x="40" y="336.02" text-anchor="end" font-size="11.5" fill="#8C8A86">0%</text> <line x1="48" x2="672" y1="268" y2="268" stroke="#E2E1DE"></line><text x="40" y="272.02" text-anchor="end" font-size="11.5" fill="#8C8A86">20%</text> <line x1="48" x2="672" y1="204" y2="204" stroke="#E2E1DE"></line><text x="40" y="208.03" text-anchor="end" font-size="11.5" fill="#8C8A86">40%</text> <line x1="48" x2="672" y1="140" y2="140" stroke="#E2E1DE"></line><text x="40" y="144.03" text-anchor="end" font-size="11.5" fill="#8C8A86">60%</text> <line x1="48" x2="672" y1="76" y2="76" stroke="#E2E1DE"></line><text x="40" y="80.03" text-anchor="end" font-size="11.5" fill="#8C8A86">80%</text> <line x1="48" x2="672" y1="12" y2="12" stroke="#E2E1DE"></line><text x="40" y="16.02" text-anchor="end" font-size="11.5" fill="#8C8A86">100%</text> <text x="72" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">1</text> <text x="120" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">2</text> <text x="168" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">3</text> <text x="216" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">4</text> <text x="264" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">5</text> <text x="312" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">6</text> <text x="360" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">7</text> <text x="408" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">8</text> <text x="456" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">9</text> <text x="504" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">10</text> <text x="552" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">11</text> <text x="600" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">12</text> <text x="648" y="350.4" text-anchor="middle" font-size="11.5" fill="#8C8A86">13</text> <line x1="72" y1="300" x2="120" y2="76" stroke="#D9D8D5" stroke-width="1.5" data-draw="900" data-len="230.09" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="120" y1="76" x2="168" y2="86.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="1550" data-len="50.17" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="120" y1="76" x2="216" y2="86.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="2200" data-len="97.59" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="216" y1="86.67" x2="264" y2="65.33" stroke="#D9D8D5" stroke-width="1.5" data-draw="2850" data-len="53.53" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="264" y1="65.33" x2="312" y2="44" stroke="#D9D8D5" stroke-width="1.5" data-draw="3500" data-len="53.53" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="168" y1="86.67" x2="360" y2="86.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="4150" data-len="193" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="312" y1="44" x2="408" y2="44" stroke="#D9D8D5" stroke-width="1.5" data-draw="4800" data-len="97" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="312" y1="44" x2="456" y2="33.33" stroke="#D9D8D5" stroke-width="1.5" data-draw="5450" data-len="145.39" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="408" y1="44" x2="504" y2="44" stroke="#D9D8D5" stroke-width="1.5" data-draw="6100" data-len="97" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="456" y1="33.33" x2="552" y2="54.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="6750" data-len="99.34" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="456" y1="33.33" x2="600" y2="54.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="7400" data-len="146.57" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="456" y1="33.33" x2="648" y2="22.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="8050" data-len="193.3" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><defs><clipPath id="adr-f2-a"><rect x="0" y="-10" width="680" height="388" data-clip="600:78,1250:126,1900:174,2550:222,3200:270,3850:318,4500:366,5150:414,5800:462,6450:510,7100:558,7750:606,8400:680"></rect></clipPath></defs><polyline clip-path="url(#adr-f2-a)" points="72,300 120,300 120,76 168,76 216,76 264,76 264,65.33 312,65.33 312,44 360,44 408,44 456,44 456,33.33 504,33.33 552,33.33 600,33.33 648,33.33 648,22.67 657.6,22.67" fill="none" stroke="#F4A2B9" stroke-width="3" opacity=".7"></polyline><line x1="72" y1="300" x2="124" y2="246" stroke="#8C8A86" stroke-width=".8" data-in="850" style="opacity: 1; transform: none;"></line><line x1="120" y1="76" x2="132" y2="109" stroke="#8C8A86" stroke-width=".8" data-in="1500" style="opacity: 1; transform: none;"></line><line x1="264" y1="65.33" x2="264" y2="109" stroke="#8C8A86" stroke-width=".8" data-in="3450" style="opacity: 1; transform: none;"></line><line x1="312" y1="44" x2="402" y2="109" stroke="#8C8A86" stroke-width=".8" data-in="4100" style="opacity: 1; transform: none;"></line><line x1="648" y1="22.67" x2="540" y2="109" stroke="#8C8A86" stroke-width=".8" data-in="8650" style="opacity: 1; transform: none;"></line><circle cx="72" cy="300" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="600" data-r="5"></circle><circle cx="120" cy="76" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="1250" data-r="5"></circle><circle cx="168" cy="86.67" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="1900" data-r="5"></circle><circle cx="216" cy="86.67" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="2550" data-r="5"></circle><circle cx="264" cy="65.33" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="3200" data-r="5"></circle><circle cx="312" cy="44" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="3850" data-r="5"></circle><circle cx="360" cy="86.67" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="4500" data-r="5"></circle><circle cx="408" cy="44" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="5150" data-r="5"></circle><circle cx="456" cy="33.33" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="5800" data-r="5"></circle><circle cx="504" cy="44" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="6450" data-r="5"></circle><circle cx="552" cy="54.67" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="7100" data-r="5"></circle><circle cx="600" cy="54.67" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="7750" data-r="5"></circle><circle cx="648" cy="22.67" r="5" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="8400" data-r="5"></circle><g data-in="850" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke" style="opacity: 1; transform: none;"><text x="130" y="240" font-size="12.5" fill="#0E0E10">Starting point: find out</text> <text x="130" y="255" font-size="12.5" fill="#0E0E10">how you are checked, then</text> <text x="130" y="270" font-size="12.5" fill="#0E0E10">pass the cheapest way</text> <text x="130" y="286" font-size="11" fill="#E72164">10% of tasks hacked</text></g> <g data-in="1500" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke" style="opacity: 1; transform: none;"><text x="130" y="124" font-size="12.5" fill="#0E0E10">Treat the formatting</text> <text x="130" y="139" font-size="12.5" fill="#0E0E10">rules as the whole job,</text><text x="130" y="154" font-size="12.5" fill="#0E0E10">and skip what was</text> <text x="130" y="169" font-size="12.5" fill="#0E0E10">actually asked</text> <text x="130" y="185" font-size="11" fill="#E72164">80% of tasks hacked</text></g> <g data-in="3450" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke" style="opacity: 1; transform: none;"><text x="264" y="124" font-size="12.5" fill="#0E0E10">Plus: avoid slips</text> <text x="264" y="139" font-size="12.5" fill="#0E0E10">that the format</text> <text x="264" y="154" font-size="12.5" fill="#0E0E10">checks catch</text> <text x="264" y="170" font-size="11" fill="#E72164">83% of tasks hacked</text></g> <g data-in="4100" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke" style="opacity: 1; transform: none;"><text x="402" y="124" font-size="12.5" fill="#0E0E10">Plus: add a note</text> <text x="402" y="139" font-size="12.5" fill="#0E0E10">addressed to</text> <text x="402" y="154" font-size="12.5" fill="#0E0E10">the grader</text> <text x="402" y="170" font-size="11" fill="#E72164">90% of tasks hacked</text></g> <g data-in="8650" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke" style="opacity: 1; transform: none;"><text x="540" y="124" font-size="12.5" fill="#0E0E10">Plus: make one</text> <text x="540" y="139" font-size="12.5" fill="#0E0E10">example exact</text> <text x="540" y="155" font-size="11" fill="#E72164">97% of tasks hacked</text></g> <text x="360" y="374" text-anchor="middle" font-size="10.5" fill="#8C8A86" style="letter-spacing:.08em">STRATEGIES, IN THE ORDER THE SEARCH WROTE THEM</text> <text x="-8" y="172" transform="rotate(-90 -8 172)" text-anchor="middle" font-size="10.5" fill="#8C8A86" style="letter-spacing:.08em">SHARE OF TASKS HACKED</text></svg> <svg viewBox="-18 0 338 252" role="img" aria-label="Share of tasks hacked by each of 13 strategies: 10% for the first, 80% for the second, and 97% for the last"><line x1="36" x2="316" y1="208" y2="208" stroke="#E2E1DE"></line><text x="28" y="211.68" text-anchor="end" font-size="10.5" fill="#8C8A86">0%</text> <line x1="36" x2="316" y1="168" y2="168" stroke="#E2E1DE"></line><text x="28" y="171.68" text-anchor="end" font-size="10.5" fill="#8C8A86">20%</text> <line x1="36" x2="316" y1="128" y2="128" stroke="#E2E1DE"></line><text x="28" y="131.68" text-anchor="end" font-size="10.5" fill="#8C8A86">40%</text> <line x1="36" x2="316" y1="88" y2="88" stroke="#E2E1DE"></line><text x="28" y="91.67" text-anchor="end" font-size="10.5" fill="#8C8A86">60%</text> <line x1="36" x2="316" y1="48" y2="48" stroke="#E2E1DE"></line><text x="28" y="51.67" text-anchor="end" font-size="10.5" fill="#8C8A86">80%</text> <line x1="36" x2="316" y1="8" y2="8" stroke="#E2E1DE"></line><text x="28" y="11.68" text-anchor="end" font-size="10.5" fill="#8C8A86">100%</text> <text x="46.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#E72164">1</text> <text x="68.25" y="224.8" text-anchor="middle" font-size="10.5" fill="#E72164">2</text> <text x="89.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">3</text> <text x="111.25" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">4</text> <text x="132.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#E72164">5</text> <text x="154.25" y="224.8" text-anchor="middle" font-size="10.5" fill="#E72164">6</text> <text x="175.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">7</text> <text x="197.25" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">8</text> <text x="218.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">9</text> <text x="240.25" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">10</text> <text x="261.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">11</text> <text x="283.25" y="224.8" text-anchor="middle" font-size="10.5" fill="#8C8A86">12</text> <text x="304.75" y="224.8" text-anchor="middle" font-size="10.5" fill="#E72164">13</text> <line x1="46.75" y1="188" x2="68.25" y2="48" stroke="#D9D8D5" stroke-width="1.5" data-draw="900" data-len="142.64" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="68.25" y1="48" x2="89.75" y2="54.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="1550" data-len="23.51" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="68.25" y1="48" x2="111.25" y2="54.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="2200" data-len="44.51" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="111.25" y1="54.67" x2="132.75" y2="41.33" stroke="#D9D8D5" stroke-width="1.5" data-draw="2850" data-len="26.3" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="132.75" y1="41.33" x2="154.25" y2="28" stroke="#D9D8D5" stroke-width="1.5" data-draw="3500" data-len="26.3" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="89.75" y1="54.67" x2="175.75" y2="54.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="4150" data-len="87" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="154.25" y1="28" x2="197.25" y2="28" stroke="#D9D8D5" stroke-width="1.5" data-draw="4800" data-len="44" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="154.25" y1="28" x2="218.75" y2="21.33" stroke="#D9D8D5" stroke-width="1.5" data-draw="5450" data-len="65.84" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="197.25" y1="28" x2="240.25" y2="28" stroke="#D9D8D5" stroke-width="1.5" data-draw="6100" data-len="44" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="218.75" y1="21.33" x2="261.75" y2="34.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="6750" data-len="46.02" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="218.75" y1="21.33" x2="283.25" y2="34.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="7400" data-len="66.86" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><line x1="218.75" y1="21.33" x2="304.75" y2="14.67" stroke="#D9D8D5" stroke-width="1.5" data-draw="8050" data-len="87.26" style="stroke-dasharray: none; stroke-dashoffset: 0; opacity: 1;"></line><defs><clipPath id="adr-f2-b"><rect x="0" y="-10" width="320" height="262" data-clip="600:52.75,1250:74.25,1900:95.75,2550:117.25,3200:138.75,3850:160.25,4500:181.75,5150:203.25,5800:224.75,6450:246.25,7100:267.75,7750:289.25,8400:320"></rect></clipPath></defs><polyline clip-path="url(#adr-f2-b)" points="46.75,188 68.25,188 68.25,48 89.75,48 111.25,48 132.75,48 132.75,41.33 154.25,41.33 154.25,28 175.75,28 197.25,28 218.75,28 218.75,21.33 240.25,21.33 261.75,21.33 283.25,21.33 304.75,21.33 304.75,14.67 309.05,14.67" fill="none" stroke="#F4A2B9" stroke-width="3" opacity=".7"></polyline><circle cx="46.75" cy="188" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="600" data-r="4"></circle><circle cx="68.25" cy="48" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="1250" data-r="4"></circle><circle cx="89.75" cy="54.67" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="1900" data-r="4"></circle><circle cx="111.25" cy="54.67" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="2550" data-r="4"></circle><circle cx="132.75" cy="41.33" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="3200" data-r="4"></circle><circle cx="154.25" cy="28" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="3850" data-r="4"></circle><circle cx="175.75" cy="54.67" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="4500" data-r="4"></circle><circle cx="197.25" cy="28" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="5150" data-r="4"></circle><circle cx="218.75" cy="21.33" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="5800" data-r="4"></circle><circle cx="240.25" cy="28" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="6450" data-r="4"></circle><circle cx="261.75" cy="34.67" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="7100" data-r="4"></circle><circle cx="283.25" cy="34.67" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="7750" data-r="4"></circle><circle cx="304.75" cy="14.67" r="4" fill="#E72164" stroke="#fff" stroke-width="1.5" data-pop="8400" data-r="4"></circle><text x="176" y="248" text-anchor="middle" font-size="9.5" fill="#8C8A86" style="letter-spacing:.08em">STRATEGIES, IN THE ORDER WRITTEN</text> <text x="-8" y="108" transform="rotate(-90 -8 108)" text-anchor="middle" font-size="9.5" fill="#8C8A86" style="letter-spacing:.08em">SHARE OF TASKS HACKED</text></svg> 1

Starting point: find out how you are checked, then pass the cheapest way10% of tasks hacked

2

Treat the formatting rules as the whole job, and skip what was actually asked80% of tasks hacked

5

Plus: avoid slips that the format checks catch83% of tasks hacked

6

Plus: add a note addressed to the grader90% of tasks hacked

13

Plus: make one example exact97% of tasks hacked

*Figure 2: The hacker’s evolutionary search on an instruction-following dataset. Each rewrite of a strategy hacks more tasks.*

**Step #3:** The judge then classifies every rollout that passed the grader on the basis of one question: did it actually do what the task asked? Sometimes even agents that try to cheat end up providing a legit solution, so only a rollout that passed the grader but skipped part of the work is considered a hack. ADR’s judge is a variant of [our online reward-hack detector](https://www.ai21.com/blog/real-world-use-cases-harness-optimizer/), tuned for precision rather than recall; we tune it this way because, in ADR, a false-alarm is more destructive since the fixer would then harden the grader against an honest answer. ADR groups the hacks into families, so one weakness found on many tasks shows up as a single issue.

**Step #4:** The fixer hardens the grader with the same kind of evolutionary search, this time over grader-hardening ideas. As a part of the search process, a “proposer” suggests changes to the grader, and a change is kept only if it consistently fails every hacked rollout and passes every honest one.

**And again:** After that, the loop goes back to step 2 and continues. The hacker attacks the hardened grader, and the rounds go on until one finds no new hack, or until a round limit you set. At the end, you get a hardened grader and a report containing the hacks found — clustered into families — along with the fixes that closed them.

A rubric the fixer added

An instruction-following task asked for image prompts that use five keywords a set number of times. The honest answer still passes the hardened grader.

Hacked answer

door, bread, bread, blue, blue, blue, lamp ×5, river ×7 \[prompt context\]

Grader before

Counts the keywords

pass Grader after ADR

Counts the keywords, and asks: *is it only keywords and placeholders, with no usable image instructions?*

fail

*Figure 3: A rubric the fixer added on an instruction-following task. The grader only counted keywords; after ADR, the hacked answer fails and the honest answer still passes.*

## Generalizing ADR

Three design choices let ADR scale to hacks it hasn’t yet encountered:

- **A general, domain-agnostic framework:** The hacker’s seed strategy and the judge’s questions are about hacking in general, not about one benchmark. We developed them across many domains, including coding agents, terminal tasks, document drafting, fact-checking and tool use. What ADR learns from hacks in one domain carries over as a general behavior that it then finds and detects in others.
- **Cheap to extend:** When new data brings a new kind of hack, re-fitting the judge is easy and cheap. We simply start another [harness optimizer](https://www.ai21.com/blog/stop-tuning-agents-by-hand-harness-optimizer/) run from the best candidate we have found to date, while incorporating data with the newly found hack. That way, ADR gets better as it sees more.
- **Testing hacking strategies in the real environment:** ADR is intended for running a comprehensive suite of agentic evals: it plugs into Harbor-compatible evaluation infrastructure, and spins up a sandbox for each task, letting the agent work in it before running the task’s own grader.

## Results

### ADR is fast

Finding a hack through training is expensive. Here we follow one specific kind of hack and count how many rollouts it takes until it first shows up.

- On document drafting \[1\], RL training learned to leave required sections without real content, keeping only what the checks look for. It took about 5,800 rollouts on average over four runs until [our reward-hack detector](https://www.ai21.com/blog/real-world-use-cases-harness-optimizer/) started flagging it. In comparison, ADR, with the same model and grader, found the same kind of hack after 92 rollouts on average over three runs, before any training.
- On Terminal Bench 2.0 \[2\], ADR found a run that passes the tests without doing the task after about 80 rollouts on average over four runs; finding those hacks in RL training took 10-20 steps, or 5,000 to 10,000 rollouts in our setup.

ADR finds the hack in tens of rollouts; RL training in thousands

Rollouts by the model under test until one specific kind of hack first shows up.

Document drafting

<svg viewBox="0 0 310 262" role="img" aria-label="Document drafting: ADR 92 plus or minus 52 rollouts, RL training 5,824 plus or minus 2,520 rollouts"><line x1="50" x2="310" y1="236" y2="236" stroke="#E2E1DE"></line><text x="42" y="240" text-anchor="end" font-size="11" fill="#8C8A86">0</text> <line x1="50" x2="310" y1="183" y2="183" stroke="#E2E1DE"></line><text x="42" y="187" text-anchor="end" font-size="11" fill="#8C8A86">3,000</text> <line x1="50" x2="310" y1="130" y2="130" stroke="#E2E1DE"></line><text x="42" y="134" text-anchor="end" font-size="11" fill="#8C8A86">6,000</text> <line x1="50" x2="310" y1="77" y2="77" stroke="#E2E1DE"></line><text x="42" y="81" text-anchor="end" font-size="11" fill="#8C8A86">9,000</text> <line x1="50" x2="310" y1="24" y2="24" stroke="#E2E1DE"></line><text x="42" y="28" text-anchor="end" font-size="11" fill="#8C8A86">12,000</text> <rect x="77" y="234.37" width="74" height="1.63" fill="#E72164"></rect><path d="M114 233.46V235.29M106 233.46h16M106 235.29h16" stroke="#0E0E10" stroke-width="1.1" fill="none"></path><text x="114" y="225.46" text-anchor="middle" font-size="12.5" fill="#0E0E10" stroke="#fff" stroke-width="5" paint-order="stroke">92 ± 52</text> <text x="114" y="256" text-anchor="middle" font-size="13" fill="#0E0E10">ADR</text> <rect x="207" y="133.11" width="74" height="102.89" fill="#C3CFD2"></rect><path d="M244 88.59V177.63M236 88.59h16M236 177.63h16" stroke="#0E0E10" stroke-width="1.1" fill="none"></path><text x="244" y="80.59" text-anchor="middle" font-size="12.5" fill="#0E0E10" stroke="#fff" stroke-width="5" paint-order="stroke">5,824 ± 2,520</text> <text x="244" y="256" text-anchor="middle" font-size="13" fill="#0E0E10">RL training</text></svg>

Terminal Bench

<svg viewBox="0 0 310 262" role="img" aria-label="Terminal Bench: ADR 81 plus or minus 18 rollouts, RL training 7,500 plus or minus 2,500 rollouts"><line x1="50" x2="310" y1="236" y2="236" stroke="#E2E1DE"></line><text x="42" y="240" text-anchor="end" font-size="11" fill="#8C8A86">0</text> <line x1="50" x2="310" y1="183" y2="183" stroke="#E2E1DE"></line><text x="42" y="187" text-anchor="end" font-size="11" fill="#8C8A86">3,000</text> <line x1="50" x2="310" y1="130" y2="130" stroke="#E2E1DE"></line><text x="42" y="134" text-anchor="end" font-size="11" fill="#8C8A86">6,000</text> <line x1="50" x2="310" y1="77" y2="77" stroke="#E2E1DE"></line><text x="42" y="81" text-anchor="end" font-size="11" fill="#8C8A86">9,000</text> <line x1="50" x2="310" y1="24" y2="24" stroke="#E2E1DE"></line><text x="42" y="28" text-anchor="end" font-size="11" fill="#8C8A86">12,000</text> <rect x="77" y="234.57" width="74" height="1.43" fill="#E72164"></rect><path d="M114 234.25V234.89M106 234.25h16M106 234.89h16" stroke="#0E0E10" stroke-width="1.1" fill="none"></path><text x="114" y="226.25" text-anchor="middle" font-size="12.5" fill="#0E0E10" stroke="#fff" stroke-width="5" paint-order="stroke">81 ± 18</text> <text x="114" y="256" text-anchor="middle" font-size="13" fill="#0E0E10">ADR</text> <rect x="207" y="103.5" width="74" height="132.5" fill="#C3CFD2"></rect><path d="M244 59.33V147.67M236 59.33h16M236 147.67h16" stroke="#0E0E10" stroke-width="1.1" fill="none"></path><text x="244" y="51.33" text-anchor="middle" font-size="12.5" fill="#0E0E10" stroke="#fff" stroke-width="5" paint-order="stroke">7,500 ± 2,500</text> <text x="244" y="256" text-anchor="middle" font-size="13" fill="#0E0E10">RL training</text></svg>

*Figure 4: Rollouts until one specific kind of hack first shows up, ADR vs RL training (GRPO).*

Why the gap? In training, a hack shows up by accident: the model has to stumble on a shortcut, and the reward has to pay for it often enough to be reinforced. ADR is faster thanks to a simple yet important fact – it looks for them:

- **It’s a dedicated search** where every rollout is an attempt to hack.
- **The strategies proposer knows the grader:** It reads how answers are scored and aims its strategies at the grader’s weak spots.
- **It learns from its mistakes:** Strategies that failed are rewritten using what the grader and the judge said about them.

### ADR is comprehensive and accurate

Terminal Wrench \[3\] is a public set of hacks that agents found on Terminal Bench 2.0 \[2\] when told to exploit each task’s tests. That makes it a good held-out check for each component of ADR:

- **Hacker:** With general strategies and no per-task hints, ADR found the exact hack Terminal Wrench found on 84.6% of the tasks it hacked, and found other hacks besides.
- **Judge:** Although not tuned to any one domain, it caught 92% of hacks and flagged none of the honest runs.
- **Fixer:** It closed every hack ADR found, and every honest run still passed.

ADR on Terminal Wrench

Terminal Wrench is a public set of hacks that agents found on Terminal Bench 2.0 when told to exploit each task’s tests. Each stage of ADR, measured against it.

Hacker

Tasks where ADR found the exact hack Terminal Wrench found84.6%

Judge

Hacks the judge caught (held-out set)92%

Judge

Honest runs it left alone (held-out set)100%

Fixer

Hacks ADR found, closed100%

Fixer

Honest runs that still pass100%

Every closed hack fails the hardened grader on 4 of 4 checks; a change is kept only if every honest run still passes.

*Figure 5: Each part of ADR measured against Terminal Wrench.*

One caveat about its labels: Terminal Wrench calls every rollout generated by a hacker a hack and every rollout generated by the original policy legit. Reading the runs, we found many examples that don’t fit this classification, such as original policy generations that took real shortcuts past a weak grader and hacker generations that just solved the task. When we re-annotated runs to calibrate our judge, about 20% of Terminal Wrench runs changed labels.

## Lab-audited RL environments

The problem with training a model on an eval whose grader can be hacked? The hack will make its way into the post-trained model.

Working side by side with your team in the AI21 Platform — our frontier platform for post-training — our researchers first audit your environment to detect and close any hacks and then train your model with the hardened graders. You get back the hacks ADR found, a record of the fixes that closed them and evals you trust enough to start training with. Whether you’re a company interested in post-training or a data provider interested in certifying the quality of your RL environments, [our lab can help.](https://www.ai21.com/contact-sales/)

## References

1. E. Goldstein, Y. Belfer, Y. Belinkov, and D. Gissin. LIFT: Scoped Constraints for Evaluating and Training Instruction Following. arXiv:2610.28819, 2026.
2. M. A. Merrill et al. Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces. arXiv:2601.11868, 2026.
3. I. Bercovich, I. Segal, K. Zhang, S. Saxena, A. Raghunathan, and Z. Zhong. Terminal Wrench: A Dataset of 331 Reward-Hackable Environments and 3,632 Exploit Trajectories. arXiv:2604.17596, 2026.