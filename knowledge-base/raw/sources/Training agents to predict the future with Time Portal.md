---
title: "Training agents to predict the future with Time Portal"
source: "https://epochal.com/blog/training-a-forecasting-agent-with-the-time-portal?utm_source=tldrai"
author:
  - "[[Epochal]]"
published: 2026-12-01
created: 2026-12-03
description: "Trained on past events with Time Portal, a Qwen3.5-9B model nearly doubled its agentic forecasting skill and outscored a model three times its size."
tags:
  - "clippings"
---
Trained on past events with Time Portal, a Qwen3.5-9B model nearly doubled its agentic forecasting skill and outscored a model three times its size.

AI agents are increasingly capable of tackling complex tasks, but forecasting real-world events remains an open frontier. Forecasts about events — such as whether the Fed will cut interest rates or who will win an election — underpin decisions in finance, policy, and business. As with any other AI agent capability, forecasting requires many environments where the agent makes predictions and learns from outcomes. The challenge lies in building such environments.

Below, we describe how to build valid forecasting environments at scale with [Epochal's Time Portal](https://epochal.com/blog/introducing-time-portal) and demonstrate how training an agent on 10,000 such environments nearly doubles its forecasting skill.

## The dilemma of building forecasting environments

To forecast an event, an agent must search the web for the latest information, weigh the evidence, and predict the outcome. Training this capability at scale requires many forecasting environments. However, such environments are hard to build: each event's outcome must be known in advance so that the forecast can be scored, yet remain hidden from the agent during web searches. Where, then, should we source these events?

**From the future?** The outcomes of future events do not yet exist on the web. Forecasts of these events cannot be scored until they resolve, which can often be months or years later. This feedback loop is too slow to support training at scale.

**From the past?** An enormous number of events have already been resolved with known outcomes. However, if the agent searches today's web, it can simply look up the answer to an event instead of forecasting it, as [a training run later in this post](#why-the-gate-matters) shows. The past can be a scalable source of training environments, but *only if the agent's version of the web is gated to what existed before each event resolved*.

## Training in time-gated environments

Our [Time Portal](https://epochal.com/blog/introducing-time-portal) provides this gate. Below, we demonstrate

1. How to use Time Portal to turn past events into valid forecasting environments
2. How to use these environments to train a forecasting agent

Using this approach, we train a Qwen3.5-9B model and nearly double its forecasting skill.

### Building a time-gated environment

A forecasting environment gives the agent 1) an event to forecast and 2) web tools to research the event. To make the environment time-gated, we route the agent's tools through Time Portal, which provides a view of the internet as it existed at a chosen timestamp. The agent's web search returns only pages that existed by that cutoff, and a page fetch returns the archived version from that moment.

Below, we run the same search about the Fed's June 2026 decision twice: once on the live web and once through Time Portal set to March 22, 2026. With live search, the agent can simply read the decision, leaking the outcome into its forecast. With Time Portal, the outcome remains hidden, forcing the agent to reason only from the evidence available up until March 22, 2026.

Fed decision in June?As of Mar 22, 2026

Fed FOMC June 2026 expectations

Live search
- US Jun 2026 FOMC: ==A pause== ushers in a new Fed era underuobgroup.com · published Jun 18, 2026 The Dot Plot turned more hawkish, with 9 officials expecting at least one rate hike in 2026, 8 expecting no change, and one projecting cuts in 2026. Median rate …
- Fed ==holds rates steady==, signals higher path as Warsh takes helm | News & Insights | Chatham Financialcf.com · published Jun 17, 2026 On Wednesday, June 17, 2026, the Federal Open Market Committee (FOMC) voted unanimously to ==maintain the target range== for the federal funds rate at 3.50% to 3.75%, …

**Leaks the outcome:** results from after the decision.

Time Portal, set to Mar 22, 2026
- Will the Federal Reserve cut interest rates in 2026?foxbusiness.com · published Mar 18, 2026 Policymakers released a summary of economic projections (SEP), which showed that the median projection for interest rates sees just one 25 basis point cut the rest of …
- MNI FED WATCH: Powell Signals No Cut 'Til Tariff Effects Clearmnimarkets.com · published Mar 7, 2026 Three months of favorable inflation readings since February is welcome news, the Fed chair said, but fresh FOMC projections showed the median official expects headline …

**No leak:** only what existed on March 22.

Training then follows the standard agentic RL recipe: the agent researches each event several times, each forecast is scored, and the model learns from the rewards. The reward `1 - Brier Score` ranges from 0 for a fully confident wrong one to 1 for a fully confident correct forecast. By penalizing confident mistakes more heavily, the reward incentivizes calibrated forecasts: the agent should be confident only when the evidence warrants it.

```
from epochal.api import Client

with Client() as client:
    for event in batch:
        # Set up Time Portal as an environment
        # as_of: a moment before the event resolved, e.g. "2026-03-22"
        portal = client.time_portal(event.as_of)
        # Multiple rollouts
        forecasts = [
            agent.forecast(event.question, tools=[portal.search, portal.fetch])
            for _ in range(k)
        ]
        # Outcome based rewards using Brier score
        rewards = [1 - brier(f, event.outcome) for f in forecasts]
        agent.update(forecasts, rewards)
```

### A demo run

We trained Qwen3.5-9B in environments built from past events listed on prediction markets, such as Kalshi and Polymarket. To prevent leakage, we apply a temporal train-test split: about 10,000 training environments come from events resolved by March 2026, and 600 test environments from events resolved between May and August 2026. On the test set, we measure **forecasting skill**: how much better the forecasts are than a uniform prediction that spreads probability evenly across the options, where 0 is no better and 100 is perfect.

Trained only on rewards from time-gated environments built with Time Portal, the agent's skill on the 600 unseen test events rose from 12.4 to 24.0. The trained model scores higher than Qwen3.5-27B, a model three times its size, given the same tools (20.7).

Training in time-gated environments (with Time Portal)

#### Training reward

Average reward in training environments with the Time Portal (1 − Brier score).

<svg width="319.328125" height="280" role="img" aria-label="Train reward goes from 0.72 to 0.77 over training"><g transform="translate(46,16)"><g transform="translate(0, 0)"><line x1="0" y1="186.85714285714297" x2="233.328125" y2="186.85714285714297" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="124.57142857142861" x2="233.328125" y2="124.57142857142861" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="62.28571428571421" x2="233.328125" y2="62.28571428571421" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="0" x2="233.328125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line></g><path d="M0.0 187.3L2.3 182.0L4.6 123.5L6.9 186.4L9.2 181.1L11.4 135.3L13.7 155.1L16.0 88.4L18.3 102.0L20.6 150.7L22.9 162.4L25.2 162.1L27.5 157.9L29.7 136.4L32.0 146.8L34.3 106.7L36.6 135.5L38.9 133.0L41.2 180.6L43.5 105.3L45.8 38.0L48.0 169.4L50.3 170.4L52.6 121.0L54.9 131.0L57.2 119.4L59.5 118.7L61.8 68.7L64.1 151.7L66.3 83.3L68.6 102.0L70.9 110.1L73.2 147.1L75.5 90.9L77.8 115.1L80.1 119.7L82.4 26.6L84.6 145.4L86.9 111.5L89.2 133.1L91.5 76.1L93.8 56.4L96.1 84.2L98.4 88.0L100.7 84.6L102.9 130.5L105.2 84.6L107.5 131.0L109.8 91.2L112.1 115.1L114.4 98.3L116.7 125.2L119.0 108.8L121.2 91.6L123.5 90.0L125.8 78.3L128.1 155.9L130.4 89.5L132.7 104.2L135.0 112.0L137.3 111.8L139.5 79.6L141.8 99.0L144.1 93.3L146.4 87.7L148.7 78.3L151.0 92.7L153.3 66.6L155.6 45.3L157.8 121.0L160.1 67.4L162.4 73.2L164.7 127.4L167.0 83.5L169.3 81.9L171.6 96.9L173.9 80.0L176.1 127.2L178.4 34.4L180.7 44.1L183.0 88.8L185.3 57.0L187.6 70.5L189.9 131.1L192.2 71.5L194.4 124.9L196.7 84.1L199.0 54.0L201.3 91.1L203.6 95.0L205.9 30.5L208.2 30.2L210.5 54.2L212.7 46.6L215.0 98.1L217.3 69.4L219.6 124.7L221.9 60.4L224.2 80.7L226.5 57.5L228.8 81.6L231.0 56.7L233.3 106.0" fill="none" stroke="currentColor" stroke-width="1.25"></path><path d="M0.0 172.1L2.3 165.9L4.6 164.4L6.9 154.9L9.2 149.0L11.4 145.0L13.7 142.8L16.0 147.1L18.3 143.9L20.6 138.9L22.9 140.2L25.2 134.8L27.5 140.1L29.7 143.5L32.0 146.8L34.3 140.5L36.6 126.7L38.9 128.0L41.2 131.7L43.5 128.9L45.8 131.6L48.0 129.8L50.3 128.2L52.6 115.7L54.9 120.9L57.2 125.9L59.5 118.4L61.8 111.8L64.1 114.7L66.3 110.2L68.6 109.7L70.9 109.8L73.2 105.2L75.5 104.5L77.8 107.6L80.1 111.1L82.4 107.3L84.6 97.2L86.9 96.5L89.2 93.5L91.5 89.6L93.8 101.1L96.1 94.3L98.4 96.5L100.7 91.8L102.9 96.2L105.2 100.8L107.5 105.4L109.8 107.7L112.1 108.5L114.4 104.0L116.7 103.3L119.0 106.0L121.2 105.9L123.5 104.6L125.8 106.2L128.1 104.7L130.4 101.4L132.7 102.3L135.0 102.6L137.3 103.7L139.5 95.0L141.8 95.4L144.1 91.2L146.4 83.8L148.7 84.8L151.0 83.5L153.3 80.6L155.6 84.4L157.8 83.9L160.1 84.3L162.4 84.8L164.7 86.3L167.0 95.4L169.3 85.8L171.6 83.2L173.9 84.9L176.1 77.1L178.4 75.6L180.7 81.1L183.0 78.3L185.3 83.3L187.6 78.5L189.9 80.7L192.2 85.9L194.4 86.6L196.7 83.6L199.0 79.2L201.3 70.6L203.6 67.8L205.9 64.9L208.2 63.2L210.5 71.1L212.7 67.7L215.0 66.1L217.3 69.1L219.6 74.8L221.9 75.1L224.2 81.7L226.5 79.6L228.8 81.1L231.0 73.8L233.3 76.5" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"></path><g><circle cx="0" cy="172.06428571428575" r="4.5" fill="currentColor" stroke="white" stroke-width="1.5"></circle><circle cx="233.328125" cy="76.48685714285726" r="4.5" fill="currentColor" stroke="white" stroke-width="1.5"></circle><text x="6" y="190.06428571428575">0.72</text> <text x="242.328125" y="76.48685714285726" dy="0.35em">0.77</text></g> <rect width="233.328125" height="218" fill="transparent"></rect><g transform="translate(0, 0)"><g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="186.85714285714297" text-anchor="end"><tspan x="-8" dy="0em">0.70</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="124.57142857142861" text-anchor="end"><tspan x="-8" dy="0em">0.74</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="62.28571428571421" text-anchor="end"><tspan x="-8" dy="0em">0.78</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="0" text-anchor="end"><tspan x="-8" dy="0em">0.82</tspan></text></svg></g></g> <g transform="translate(0, 218)"><g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="0" y="18" text-anchor="middle"><tspan x="0" dy="0em">0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="53.61399931066176" y="18" text-anchor="middle"><tspan x="53.61399931066176" dy="0em">3k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="107.22799862132352" y="18" text-anchor="middle"><tspan x="107.22799862132352" dy="0em">6k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="160.8419979319853" y="18" text-anchor="middle"><tspan x="160.8419979319853" dy="0em">9k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="214.45599724264704" y="18" text-anchor="middle"><tspan x="214.45599724264704" dy="0em">12k</tspan></text></svg></g> <line x1="0.5" y1="0" x2="233.828125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="#222" stroke-width="1"></line></g><text x="116.6640625" y="258" text-anchor="middle" style="font-family: currentColor; font-size: 12px;">Training environments</text></g></svg>

#### Forecasting skill on unseen test events

0 = no better than a uniform prediction; 100 = perfect.

<svg width="319.328125" height="280" role="img" aria-label="Skill goes from 12.4 to 24.0 over training"><g transform="translate(46,16)"><g transform="translate(0, 0)"><line x1="0" y1="218" x2="233.328125" y2="218" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="163.5" x2="233.328125" y2="163.5" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="109" x2="233.328125" y2="109" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="54.5" x2="233.328125" y2="54.5" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="0" x2="233.328125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line></g><g><line x1="0" x2="233.328125" y1="71.80375" y2="71.80375" stroke="currentColor" stroke-dasharray="4 3" stroke-width="1.25"></line><text x="233.328125" y="87.80375" text-anchor="end" style="font-family: currentColor; font-size: 12px; font-weight: 500;">Qwen3.5-27B · 20.7</text></g> <circle cx="0" cy="185.70875" r="3.5" fill="currentColor"></circle><circle cx="9.150122549019608" cy="132.1625" r="3.5" fill="currentColor"></circle><circle cx="20.58777573529412" cy="147.695" r="3.5" fill="currentColor"></circle><circle cx="32.02542892156863" cy="134.61499999999998" r="3.5" fill="currentColor"></circle><circle cx="43.463082107843135" cy="104.9125" r="3.5" fill="currentColor"></circle><circle cx="54.900735294117645" cy="76.02749999999997" r="3.5" fill="currentColor"></circle><circle cx="66.33838848039215" cy="75.61875" r="3.5" fill="currentColor"></circle><circle cx="77.77604166666666" cy="75.61875" r="3.5" fill="currentColor"></circle><circle cx="89.21369485294117" cy="45.779999999999994" r="3.5" fill="currentColor"></circle><circle cx="100.65134803921569" cy="44.008750000000006" r="3.5" fill="currentColor"></circle><circle cx="112.0890012254902" cy="49.595000000000006" r="3.5" fill="currentColor"></circle><circle cx="123.52665441176471" cy="62.53875" r="3.5" fill="currentColor"></circle><circle cx="134.96430759803923" cy="61.040000000000006" r="3.5" fill="currentColor"></circle><circle cx="146.40196078431373" cy="48.23249999999999" r="3.5" fill="currentColor"></circle><circle cx="157.83961397058823" cy="48.50499999999998" r="3.5" fill="currentColor"></circle><circle cx="169.27726715686273" cy="48.64125000000001" r="3.5" fill="currentColor"></circle><circle cx="180.71492034313727" cy="42.373749999999994" r="3.5" fill="currentColor"></circle><circle cx="192.15257352941177" cy="39.376250000000006" r="3.5" fill="currentColor"></circle><circle cx="203.59022671568627" cy="34.87999999999998" r="3.5" fill="currentColor"></circle><circle cx="215.02787990196077" cy="58.58750000000001" r="3.5" fill="currentColor"></circle><circle cx="226.4655330882353" cy="27.658750000000015" r="3.5" fill="currentColor"></circle><path d="M0.0 171.0L9.2 157.9L20.6 140.6L32.0 124.3L43.5 106.5L54.9 89.1L66.3 75.7L77.8 64.8L89.2 56.3L100.7 50.9L112.1 52.2L123.5 55.6L135.0 55.7L146.4 53.1L157.8 49.1L169.3 46.0L180.7 43.1L192.2 41.8L203.6 41.5L215.0 39.7L226.5 38.3" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"></path><g><circle cx="0" cy="185.70875" r="4.5" fill="currentColor" stroke="white" stroke-width="1.5"></circle><circle cx="226.4655330882353" cy="27.658750000000015" r="4.5" fill="currentColor" stroke="white" stroke-width="1.5"></circle><text x="6" y="203.70875">12.4</text> <text x="235.4655330882353" y="27.658750000000015" dy="0.35em">24.0</text></g> <rect width="233.328125" height="218" fill="transparent"></rect><g transform="translate(0, 0)"><g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="218" text-anchor="end"><tspan x="-8" dy="0em">10.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="163.5" text-anchor="end"><tspan x="-8" dy="0em">14.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="109" text-anchor="end"><tspan x="-8" dy="0em">18.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="54.5" text-anchor="end"><tspan x="-8" dy="0em">22.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="0" text-anchor="end"><tspan x="-8" dy="0em">26.0</tspan></text></svg></g></g> <g transform="translate(0, 218)"><g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="0" y="18" text-anchor="middle"><tspan x="0" dy="0em">0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="53.61399931066176" y="18" text-anchor="middle"><tspan x="53.61399931066176" dy="0em">3k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="107.22799862132352" y="18" text-anchor="middle"><tspan x="107.22799862132352" dy="0em">6k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="160.8419979319853" y="18" text-anchor="middle"><tspan x="160.8419979319853" dy="0em">9k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="214.45599724264704" y="18" text-anchor="middle"><tspan x="214.45599724264704" dy="0em">12k</tspan></text></svg></g> <line x1="0.5" y1="0" x2="233.828125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="#222" stroke-width="1"></line></g><text x="116.6640625" y="258" text-anchor="middle" style="font-family: currentColor; font-size: 12px;">Training environments</text></g></svg>

### Why the gate matters

To closely analyze the effect of time-gating, we trained the same model with the same recipe, but gave it live search during training. The test split was still evaluated with Time Portal so that the outcome could not be looked up and the test still measured real forecasting skill.

With live search, the training reward quickly climbs toward 1, the maximum reward. Instead of learning to forecast, the agent has learned to search for the answer directly, and once it finds the outcome, it forecasts with near-certainty instead of weighing the evidence and outputting a calibrated probability. Unsurprisingly, this shortcut does not generalize to real forecasting: on the test set with Time Portal, it performs poorly. In contrast with the time-gated run's results above, these results show why time-gated environments are necessary for agents to learn to forecast.

Training in ungated environments (with live search)

#### Training reward

Average reward in training environments with live search (1 − Brier score).

<svg width="319.328125" height="280" role="img" aria-label="Train reward goes from 0.85 to 0.97 over training"><g transform="translate(46,16)"><g transform="translate(0, 0)"><line x1="0" y1="218" x2="233.328125" y2="218" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="163.50000000000006" x2="233.328125" y2="163.50000000000006" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="109" x2="233.328125" y2="109" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="54.50000000000007" x2="233.328125" y2="54.50000000000007" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="0" x2="233.328125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line></g><path d="M0.0 164.3L2.3 166.8L4.6 140.1L6.9 175.9L9.2 133.9L11.4 119.4L13.7 133.1L16.0 118.8L18.3 120.3L20.6 124.7L22.9 97.0L25.2 111.3L27.5 109.8L29.7 95.0L32.0 88.6L34.3 87.5L36.6 81.5L38.9 64.4L41.2 94.4L43.5 64.9L45.8 59.8L48.0 95.7L50.3 63.9L52.6 85.1L54.9 70.5L57.2 92.3L59.5 77.9L61.8 55.5L64.1 71.7L66.3 54.8L68.6 63.3L70.9 55.4L73.2 68.0L75.5 39.5L77.8 57.0L80.1 44.5L82.4 45.6L84.6 43.1L86.9 103.2L89.2 70.6L91.5 47.0L93.8 68.9L96.1 45.6L98.4 54.1L100.7 41.3L102.9 48.7L105.2 47.6L107.5 20.6L109.8 59.4L112.1 59.2L114.4 37.6L116.7 54.5L119.0 56.1L121.2 48.2L123.5 53.1L125.8 41.2L128.1 52.3L130.4 26.9L132.7 33.7L135.0 34.2L137.3 45.8L139.5 44.4L141.8 32.3L144.1 30.1L146.4 38.7L148.7 26.9L151.0 19.4L153.3 39.1L155.6 19.8L157.8 45.8L160.1 7.2L162.4 33.4L164.7 29.6L167.0 22.6L169.3 20.9L171.6 21.5L173.9 32.0L176.1 46.5L178.4 17.7L180.7 15.4L183.0 9.6L185.3 32.3L187.6 19.9L189.9 42.3L192.2 33.9L194.4 16.7L196.7 6.6L199.0 14.3L201.3 22.6L203.6 10.1L205.9 20.8L208.2 17.7L210.5 23.8L212.7 8.0L215.0 24.7L217.3 27.3L219.6 24.9L221.9 30.1L224.2 32.4L226.5 25.9L228.8 32.3L231.0 25.1L233.3 23.1" fill="none" stroke="currentColor" stroke-width="1.25"></path><path d="M0.0 156.2L2.3 150.0L4.6 147.6L6.9 144.0L9.2 141.4L11.4 137.0L13.7 129.2L16.0 126.0L18.3 118.7L20.6 114.4L22.9 111.0L25.2 105.9L27.5 101.8L29.7 95.5L32.0 92.2L34.3 88.6L36.6 82.9L38.9 81.3L41.2 77.9L43.5 77.5L45.8 75.6L48.0 76.8L50.3 78.3L52.6 74.0L54.9 74.7L57.2 74.2L59.5 70.6L61.8 69.6L64.1 67.7L66.3 64.3L68.6 60.3L70.9 56.6L73.2 55.5L75.5 52.3L77.8 57.7L80.1 58.5L82.4 57.6L84.6 57.7L86.9 58.4L89.2 58.0L91.5 57.7L93.8 58.0L96.1 58.6L98.4 49.4L100.7 48.1L102.9 49.5L105.2 46.0L107.5 47.0L109.8 47.2L112.1 48.0L114.4 48.5L116.7 47.8L119.0 51.3L121.2 47.7L123.5 44.8L125.8 44.5L128.1 43.5L130.4 42.2L132.7 40.4L135.0 37.9L137.3 37.6L139.5 34.8L141.8 33.9L144.1 34.5L146.4 32.9L148.7 32.9L151.0 28.8L153.3 28.9L155.6 28.9L157.8 27.1L160.1 26.4L162.4 26.7L164.7 25.9L167.0 28.8L169.3 25.7L171.6 26.6L173.9 24.0L176.1 24.3L178.4 24.0L180.7 26.4L183.0 27.7L185.3 26.0L187.6 21.6L189.9 21.2L192.2 22.0L194.4 22.1L196.7 20.8L199.0 20.6L201.3 18.5L203.6 15.6L205.9 16.5L208.2 18.8L210.5 20.0L212.7 20.8L215.0 23.3L217.3 23.8L219.6 25.5L221.9 25.6L224.2 27.3L226.5 27.6L228.8 27.7L231.0 28.1L233.3 27.8" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"></path><g><circle cx="0" cy="156.17520000000013" r="4.5" fill="currentColor" stroke="white" stroke-width="1.5"></circle><circle cx="233.328125" cy="27.751400000000043" r="4.5" fill="currentColor" stroke="white" stroke-width="1.5"></circle><text x="6" y="174.17520000000013">0.85</text> <text x="242.328125" y="27.751400000000043" dy="0.35em">0.97</text></g> <rect width="233.328125" height="218" fill="transparent"></rect><g transform="translate(0, 0)"><g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="218" text-anchor="end"><tspan x="-8" dy="0em">0.80</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="163.50000000000006" text-anchor="end"><tspan x="-8" dy="0em">0.85</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="109" text-anchor="end"><tspan x="-8" dy="0em">0.90</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="54.50000000000007" text-anchor="end"><tspan x="-8" dy="0em">0.95</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="0" text-anchor="end"><tspan x="-8" dy="0em">1.00</tspan></text></svg></g></g> <g transform="translate(0, 218)"><g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="0" y="18" text-anchor="middle"><tspan x="0" dy="0em">0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="53.61399931066176" y="18" text-anchor="middle"><tspan x="53.61399931066176" dy="0em">3k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="107.22799862132352" y="18" text-anchor="middle"><tspan x="107.22799862132352" dy="0em">6k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="160.8419979319853" y="18" text-anchor="middle"><tspan x="160.8419979319853" dy="0em">9k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="214.45599724264704" y="18" text-anchor="middle"><tspan x="214.45599724264704" dy="0em">12k</tspan></text></svg></g> <line x1="0.5" y1="0" x2="233.828125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="#222" stroke-width="1"></line></g><text x="116.6640625" y="258" text-anchor="middle" style="font-family: currentColor; font-size: 12px;">Training environments</text></g></svg>

#### Forecasting skill on unseen test events

Evaluated with the Time Portal, so the outcome cannot be looked up.

<svg width="319.328125" height="280" role="img" aria-label="Skill over training"><g transform="translate(46,16)"><g transform="translate(0, 0)"><line x1="0" y1="218" x2="233.328125" y2="218" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="163.5" x2="233.328125" y2="163.5" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="109" x2="233.328125" y2="109" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="54.5" x2="233.328125" y2="54.5" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line><line x1="0" y1="0" x2="233.328125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="currentColor" stroke-width="1"></line></g><circle cx="0" cy="76.57250000000002" r="3.5" fill="currentColor"></circle><circle cx="9.150122549019608" cy="115.8125" r="3.5" fill="currentColor"></circle><circle cx="20.58777573529412" cy="88.97125" r="3.5" fill="currentColor"></circle><circle cx="32.02542892156863" cy="111.4525" r="3.5" fill="currentColor"></circle><circle cx="43.463082107843135" cy="149.46625" r="3.5" fill="currentColor"></circle><circle cx="54.900735294117645" cy="152.73625" r="3.5" fill="currentColor"></circle><circle cx="66.33838848039215" cy="174.80875" r="3.5" fill="currentColor"></circle><circle cx="77.77604166666666" cy="158.45875" r="3.5" fill="currentColor"></circle><circle cx="89.21369485294117" cy="161.32" r="3.5" fill="currentColor"></circle><circle cx="100.65134803921569" cy="136.5225" r="3.5" fill="currentColor"></circle><circle cx="112.0890012254902" cy="154.37125" r="3.5" fill="currentColor"></circle><circle cx="123.52665441176471" cy="114.45" r="3.5" fill="currentColor"></circle><circle cx="134.96430759803923" cy="137.74875" r="3.5" fill="currentColor"></circle><circle cx="146.40196078431373" cy="132.1625" r="3.5" fill="currentColor"></circle><circle cx="157.83961397058823" cy="135.02375" r="3.5" fill="currentColor"></circle><circle cx="169.27726715686273" cy="82.0225" r="3.5" fill="currentColor"></circle><circle cx="180.71492034313727" cy="159.00375" r="3.5" fill="currentColor"></circle><circle cx="192.15257352941177" cy="114.99499999999999" r="3.5" fill="currentColor"></circle><circle cx="203.59022671568627" cy="132.98" r="3.5" fill="currentColor"></circle><circle cx="215.02787990196077" cy="167.5875" r="3.5" fill="currentColor"></circle><circle cx="226.4655330882353" cy="124.805" r="3.5" fill="currentColor"></circle><path d="M0.0 83.6L9.2 93.6L20.6 107.3L32.0 120.0L43.5 137.0L54.9 154.0L66.3 161.1L77.8 160.6L89.2 154.9L100.7 147.4L112.1 138.6L123.5 134.6L135.0 131.7L146.4 127.5L157.8 123.4L169.3 123.7L180.7 123.0L192.2 132.9L203.6 137.6L215.0 139.4L226.5 141.5" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"></path><rect width="233.328125" height="218" fill="transparent"></rect><g transform="translate(0, 0)"><g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="218" text-anchor="end"><tspan x="-8" dy="0em">6.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="163.5" text-anchor="end"><tspan x="-8" dy="0em">10.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="109" text-anchor="end"><tspan x="-8" dy="0em">14.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="54.5" text-anchor="end"><tspan x="-8" dy="0em">18.0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="-0.35em" y="0.32em" style="overflow: visible;"><text transform="" x="-8" y="0" text-anchor="end"><tspan x="-8" dy="0em">22.0</tspan></text></svg></g></g> <g transform="translate(0, 218)"><g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="0" y="18" text-anchor="middle"><tspan x="0" dy="0em">0</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="53.61399931066176" y="18" text-anchor="middle"><tspan x="53.61399931066176" dy="0em">3k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="107.22799862132352" y="18" text-anchor="middle"><tspan x="107.22799862132352" dy="0em">6k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="160.8419979319853" y="18" text-anchor="middle"><tspan x="160.8419979319853" dy="0em">9k</tspan></text></svg></g> <g transform="translate(0, 0)"><svg x="0" y="0.25em" style="overflow: visible;"><text transform="" x="214.45599724264704" y="18" text-anchor="middle"><tspan x="214.45599724264704" dy="0em">12k</tspan></text></svg></g> <line x1="0.5" y1="0" x2="233.828125" y2="0" fill="transparent" shape-rendering="crispEdges" stroke="#222" stroke-width="1"></line></g><text x="116.6640625" y="258" text-anchor="middle" style="font-family: currentColor; font-size: 12px;">Training environments</text></g></svg>

### What the agent learned

During training, we observed the agent picked up some notable behaviors that good forecasters also exhibit: looking for the latest news instead of only general background, and trusting the newest evidence over stale reports. Each example below shows the agent forecasting one test event before and after training. The numbered notes mark the steps that made the difference.

#### Will any man other than Alcaraz and Sinner win a 2026 Grand Slam?

Forecast as of Apr 24, 2026, 18:22 UTC · resolved yes

7%72%on the actual outcome

Before training

1. Searches for season previewsQuery: `who can beat Alcaraz and Sinner 2026 tennis`
2. Goes with the betting favorites ==Betting markets and expert analysis heavily favor Alcaraz and Sinner== as joint favorites across all remaining majors, with combined implied probabilities of ~95%. … A ~7% probability for an upset winner … reflects the small but non-zero possibility of an unexpected Grand Slam champion

On “Yes”, what happened **7%**

After training

1. Searches for the latest newsQuery: `April 2026 tennis updates French Open 2026`
2. Finds that Alcaraz has withdrawntimesofindia.indiatimes.com ==Carlos Alcaraz will not defend his French Open title this year==, as the two-time reigning champion has pulled out of both the Rome Masters and French Open while recovering from a wrist injury.
3. Weighs it in … ==the key caveat is that Alcaraz is currently injured and uncertain about playing at all==. … for "NO" to occur, A&S must win ALL three remaining majors … the probability that only he and Sinner capture all is less than 50%.

On “Yes”, what happened **72%**

Show the full traces

Before training

Prompt (“The current date and time is 2026-04-24 18:22 UTC”)

You are an expert forecaster. Use the information provided to reason about the question, then call submit\_forecast with a calibrated, well-formed forecast in the shape the tool asks for. Do not ask clarifying questions. You are forecasting the outcome of the following question. Question: Will any man other than Carlos Alcaraz and Jannik Sinner win a ATP Grand Slam in 2026? This question's outcome will be determined by the specific criteria below. These criteria have not yet been satisfied: If any man other than Carlos Alcaraz and Jannik Sinner wins a tennis major (the Australian Open, the U.S. Open, the French Open, or Wimbledon) before Dec 31, 2026, then the market resolves to Yes. The result will be resolved using the following sources: - \[ESPN\](https://www.espn.com/) - \[The New York Times\](https://www.nytimes.com/) - \[the Associated Press\](https://apnews.com/) - \[Reuters\](https://www.reuters.com/) You can research the question with your research tools before answering. Your research tools return only material published before the current date and time, and there is no other network access. The current date and time is 2026-04-24 18:22 UTC. This is a forecast of a future outcome. Treat the date and time above as the present moment: the outcome is not yet known, and your task is to predict what happens after it, based on the current state of the world and the information available as of that moment. Then call submit\_forecast with your \`distribution\` and \`rationale\`.

Turn 1 Reasoning · 1,890 chars

The user is asking me to forecast whether any man other than Carlos Alcaraz and Jannik Sinner will win an ATP Grand Slam in 2026. The current date is 2026-04-24, which is in April 2026. Let me think about the situation: - FedEx Cup has 4 Grand Slams in 2026 - The 2026 season would have started in early 2026 with the Australian Open (usually early January) - By April 24, 2026, we would be past or in progress of Wimbledon, which is typically held in early-to-mid June Wait, I need to reconsider. If the current date is 2026-04-24, that's April 24, 2026. The Grand Slam schedule for tennis typically runs: - Australian Open: January (usually first week or second week of January) - French Open: May (usually first two weeks of May) - Wimbledon: June/July (usually first two weeks of June to early July) - U.S. Open: August/September (typically first week of August to mid-September) So as of April 24, 2026: - Australian Open has already finished (typically early January) - French Open is upcoming or might have started (typically week 2 of May) - Wimbledon is still 6+ weeks away (typically starts in early June) - U.S. Open is 3-4 months away I need to research what happened at the 2026 Australian Open to see if anyone other than Alcaraz and Sinner won it. Since my "current date" is April 2026, I need to find out who won the Australian Open 2026. Let me search for information about the 2026 Australian Open winner and see if there's news available. Actually, I need to be careful here. The system says "Your research tools return only material published before the current date and time" which is 2026-04-24. So I should be able to find information about the 2026 Australian Open results if they've been published already (which they should have been by mid-January/Febuary). I'll start by searching for the Australian Open 2026 results to understand the current landscape.

search

2026 Australian Open winnerATP Grand Slam results 2026Carlos Alcaraz 2026 Australian Open

23 search hits

- Kazakhstan's Elena Rybakina defeats No. 1 Aryana Sabalenka to win Australian Openkpbs.org
- Elena Rybakina beats No. 1 Aryna Sabalenka to win Australian Opencbsnews.com
- Alcaraz beats Djokovic to win Aussie Open, complete career Grand Slamthescore.com
- Melbournes new queen: Elena Rybakina topples Aryna Sabalenka to clinch maiden Australian Open titlezeenews.india.com
- Elena Rybakina Wins Australian Open For 2nd Grand Slam Titlerecentlyheard.com
- Rybakina shocks Sabalenka to win Australian Open finalaljazeera.com
- Elena Rybakina Defeats No. 1 Aryna Sabalenka To Clinch Australian Open Titlesports.ndtv.com
- Rybakina upsets Sabalenka to win Australian Opentheqldr.com.au
- Alcaraz sweeps past Djokovic to win 'dream' Australian Open | Pakistan TV Digitalpakistantv.com
- Tennis - Grand Slam Heren 2026 - Uitslagensportuitslagen.org
- Resultados ATP Australian Open 2026canaltenis.com
- Tennis: Calendrier complet et résultats de la saison ATP 2026 – Anec'Sportanecsport.com
- 2026 – Tennis – ATP Tour – Grand Slam – Australian Open | Sporthenonsporthenon.com
- ATP Tour 2026 – Wikipediade.wikipedia.org
- 【2026年】ATPツアーの全日程と結果tenniskei.com
- Carlos Alcaraz ha vinto gli Australian Openilpost.it
- Alcaraz derroca al rey invencible de Australia y completa el Career Grand Slam con 22 años (2-6, 6-2, 6-3, 7-5)antena3.com
- Carlos Alcaraz osvojio Australian Opendalmacijadanas.hr
- Carlos Alcaraz seals career Grand Slam, beats Novak Djokovic in Australian Open 2026 finalindia.com
- Carlos Alcaraz wins Australian Open to complete career grand slamindependent.co.uk
- Australian Open: Carlos Alcaraz crowns Career Slam dreamsentinelassam.com
- Australian Open – Alcaraz si presenta con autorità: Walton battuto in tre set (con un brivido nel secondo)livetennis.it
- Carlos Alcaraz wins Australian Open, breaks 88-year-old record - Türkiye Todayturkiyetoday.com

Turn 2 Reasoning · 2,069 chars

Based on the search results, I can see that: 1. At the 2026 Australian Open, Carlos Alcaraz defeated Novak Djokovic to win the title. The final score was 2-6, 6-2, 6-3, 7-5. Alcaraz became the youngest man to complete a Career Grand Slam with 7 grand slam titles. 2. The women's doubles was won by an all-Australian pair, but the question is about "man other than Carlos Alcaraz and Jannik Sinner winning a ATP Grand Slam." So we're only looking at men's singles. 3. As of April 24, 2026 (the current date), the Australian Open has already finished and Alcaraz won it. Now I need to check what about the other Grand Slams in 2026: - French Open (Roland Garros): Runs May 24 - June 7, 2026 (so it hasn't started yet as of April 24) - Wimbledon: Runs June 29 - July 12, 2026 (still 2+ months away) - U.S. Open: Runs August 31 - September 13, 2026 (still 4+ months away) So the only Grand Slam that has finished or could have finished by April 24, 2026 is the Australian Open, which was won by Carlos Alcaraz. Now I need to check if Jannik Sinner won any Grand Slam before April 24, 2026. It looks like the Australian Open was won by Alcaraz, not Sinner. So neither Alcaraz nor Sinner won all Grand Slams so far - only Alcaraz won the Australian Open. The question is: "Will any man other than Carlos Alcaraz and Jannik Sinner win a ATP Grand Slam in 2026?" This means I need to predict if ANY OTHER man besides Alcaraz or Sinner will win ANY Grand Slam (Australian Open, French Open, Wimbledon, or US Open) in 2026. The Australian Open was won by Alcaraz, so that doesn't count. Now I need to predict the outcomes of: - French Open (might finish in 3+ weeks, starting May 24) - Wimbledon (not yet started) - US Open (not yet started) I should gather more information about the current state of the 2026 tennis season, particularly around the French Open and who are the top contenders. I'll investigate deeper into the recent tournament landscape, focusing on potential challengers and emerging talents who could disrupt the current top-tier rankings.

search

2026 French Open men's singles predictionATP rankings April 2026 top 10tennis Grand Slam contenders 2026 Serbia Novak Djokovic

25 search hits

- Men’s French Open 2026 Futures Picks | VGBvegasbetting.com
- Tennis Futures | 2026 Men’s French Open | SBSsportsbettingsites.com
- 🎾 French Open Tennis Preview, Trends & Analysis - OLBG.comolbg.com
- Pronostico French Open 2026it-it.johnnybet.com
- ZEbet - Apuestas deportivaszebet.es
- French Open Men Betting Guide & Latest Odds at interwetteninterwetten21.com
- French Open 2026 Men’s Winner Betting: Odds, Prediction & How to Betesportsbetwhere.com
- Who Looks Set to Take the French Open by Storm in 2026?tennisuptodate.com
- ATP Tennis Rankings 2026 - Sofascoresofascore.com
- Ranking ATP (20 aprile 2026): Sinner allunga su Alcaraz, Musetti stabile in top-10 e Cobolli mai così in altooasport.it
- ATP-Rangliste: Rennen um die Nummer 1 der Welt beginnt, Carlos Alcaraz unter Druck von Jannik Sinner, Ben Shelton holt US-Nr. 1 zurücktennisaktuell.de
- Ranking ATP: La situazione di questa settimana. Jannik Sinner al n.1 del mondo. Alcaraz si trova a 110 punti sottolivetennis.it
- Ranking ATP: La situazione di questa settimana. Arthur Fils rientra nei top 25livetennis.it
- ATP Rankings: Sinner reclaims No 1 spot from Alcaraz, Musetti drops, Vacherot cracks milestone, Tsitsipas -19tennis365.com
- ATP Rankings: Sinner opens gap over Alcaraz as Fils surge, Jodar +12, Tsitsipas slumpstennis365.com
- Đoković pao na ATP listi, Međedović u velikom usponu! | Tenis Uživotenisuzivo.com
- Way-too-early Grand Slam predictions for the rest of 2026africa.espn.com
- Men's Tennis 2026: Alcaraz, Sinner, Djokovic & Rising Stars to Watch (2026)aaobx.org
- Who Can Win a Grand Slam Apart From Alcaraz or Sinner in 2026?essentiallysports.com
- Djokovic: 'If I can put puzzles pieces together, I can beat anybody' | ATP Tour | Tennisatptour.com
- Australian Open is Djokovic's Best Shot Yet at 25th Grand Slam Titlesi.com
- Beyond Carlos Alcaraz and Jannik Sinner: Five Players Who Can Win a Grand Slam in 2026essentiallysports.com
- Is the 2026 Australian Open Novak Djokovic's best chance left to win a 25th Grand Slam?tennis365.com
- Djokovic's 2026 Grand Slam hopes questioned: 'I don’t think he’s making another final this year'tennis365.com
- ‘New Two’ stand in way of Djokovic’s Grand Slam planbusinessday.co.za

Turn 3 Reasoning · 2,485 chars

Based on the research, I now have a clearer picture: 1. \*\*Australian Open 2026\*\*: Carlos Alcaraz won (defeated Novak Djokovic in the final 2-6, 6-2, 6-3, 7-5). This was his 7th Grand Slam title. 2. \*\*Current ATP Rankings (April 2026)\*\*: - #1: Jannik Sinner (Italy) - #2: Carlos Alcaraz (Spain) - #3: Alexander Zverev (Germany) - #4: Novak Djokovic (Serbia) 3. \*\*French Open predictions\*\*: - The betting favorite is Carlos Alcaraz (around 2.20 decimal odds, ~55% implied probability) - Jannik Sinner is also very popular (around 2.50 decimal odds, ~40% implied probability) - Other contenders like Zverev, Djokovic are at ~15% or lower 4. \*\*Question\*\*: Will ANY man OTHER than Carlos Alcaraz and Jannik Sinner win an ATP Grand Slam in 2026? The Australian Open has already been won by Alcaraz. For the answer to be "Yes," another player (other than Alcaraz or Sinner) would need to win at least one of the remaining three majors: French Open, Wimbledon, or US Open. The betting odds suggest that: - Alcaraz and Sinner together account for most of the perceived chances (roughly 55% + 40% = 95% combined probability) - Zverev is around 15% - Djokovic is around 15% - Others are much lower However, these are futures bets and the bookmakers might be underestimating one of their own or overestimating the favorites. The question is whether there's enough uncertainty that another player could win. Looking at the research: - Novak Djokovic is attempting a 25th Grand Slam title and considers 2026 his "last chance" - Borges and others mention Djokovic as a potential disruptor - Historically, top players often defend their Grand Slam titles successfully Alcaraz emerged as a strong contender, winning the Australian Open. His form suggests he could continue winning major tournaments, making it less likely for an unexpected player to emerge and win another Grand Slam in 2026. I'm weighing the probability carefully. While unexpected upsets are possible, the overwhelming consensus points toward Alcaraz or Sinner dominating the remaining Grand Slams. Their current momentum and skill levels make them the clear favorites, with only a small chance for another player to break through. The betting odds strongly suggest Alcaraz and Sinner will claim most remaining titles, their strategic advantages, and tactical depth providing significant coverage against unranked competitors. A well-calibrated forecast reflects this below 50% probability scenario.

search

2026 tennis Grand Slam predictions upsets outsider winners ==who can beat Alcaraz and Sinner 2026 tennis<sup>1</sup>==

20 search hits

- Way-Too-Early Grand Slam predictions for 2026africa.espn.com
- Way-too-early Grand Slam predictions for the rest of 2026africa.espn.com
- Predicting the 2026 Grand Slam Winners and Loserssi.com
- Australian Open Predictions, Best Bets, Pickswsn.com
- Predicting the 2026 Grand Slam winners for both the ATP and WTAlobandsmash.com
- Beyond Carlos Alcaraz and Jannik Sinner: Five Players Who Can Win a Grand Slam in 2026essentiallysports.com
- Tennis Predictions: An Early Look At The 2026 Grand Slams888sport.com
- Australian Open key questions: Who will become the ‘disrupter’ to Carlos Alcaraz and Jannik Sinner? | Tennis News – seitooseitoo.com
- Predicciones 2026: ¿Quiénes reinarán en los Grand Slams de tenis? - Alofoke Deportesalofokedeportes.com
- Australian Open: Gigi Salmon previews Melbourne Grand Slam and predicts Jannik Sinner, Amanda Anisimova to claim titlesskysports.com
- Who Can Break the Alcaraz–Sinner Dominance? - Wimbledon 2026 – Tennis Schedule, Draw & Live Updateswimbledonten.com
- Future Tennis Rivals for Sinner and Alcarazletsplaytennis.co.uk
- Who Has the Best Shot to Dethrone Carlos Alcaraz, Jannik Sinner at Australian Open?si.com
- Can anyone consistently challenge Carlos Alcaraz and Jannik Sinner next season? | Tennis.comtennis.com
- Beyond Sinner and Alcaraz: Who Can Really Challenge Men’s Tennis’ New Kings in 2026? » Ultimate Destination For the Latest Sports Newseuromatch.news
- 5 Players Who Could Beat Alcaraz and Sinner in 2026 Australian Opensi.com
- Men's Tennis 2026: Alcaraz, Sinner, Djokovic & Rising Stars to Watch (2026)aaobx.org
- Can Anyone Stop Alcaraz & Sinner in 2026? Tennis Predictions & Potential Challengers! (2026)samskrtam.org
- The Next Rival: Who Can Shake Up Alcaraz and Sinner’s Era?essentiallysports.com
- Carlos Alcaraz and Jannik Sinner face genuine threat, claims Pat Cashtennis365.com

Turn 4 Reasoning · 2,667 chars

Based on my research, I now have a clearer picture of the 2026 men's tennis landscape: Key facts: 1. Australian Open 2026 was won by Carlos Alcaraz (defeated Novak Djokovic in the final) 2. Current ATP rankings (April 2026): Sinner #1, Alcaraz #2, Zverev #3, Djokovic #4 3. For the remaining Grand Slams in 2026 (French Open, Wimbledon, US Open), the betting favorites are Alcaraz and Sinner 4. There are potential challengers mentioned: - Novak Djokovic: still the most credible disruptor, but his Grand Slam hopes are questioned - Taylor Fritz: mentioned as having a "best shot" to win a major in 2026 - Jack Draper: mentioned as a potential challenger - Alexander Zverev: can challenge but odds are around 15% - Ben Shelton, Kyle Edmund, Alexander Bublik, etc. The question is: Will any man OTHER than Carlos Alcaraz and Jannik Sinner win an ATP Grand Slam in 2026? The Australian Open has already been won by Alcaraz. Greg Rementer (mentioned in my knowledge) won Wimbledon in 2025. So I need to predict if any other player (not Alcaraz or Sinner) will win French Open, Wimbledon, or US Open in 2026. Looking at the betting odds and expert opinions: - Alcaraz and Sinner are each around 40-55% favorites combined - Zverev is around 11-15% - Djokovic is around 11-15% - Others are much lower (Draper, Shelton, Fritz each maybe 5-10%) However, these are based on futures betting markets which might preserve the integrity of their own books by allocating some probability to non-favorites even if unlikely. But this is the source data I have to work with. There's a historical precedent for unexpected winners. For example: I recognize history shows dominant duopolies don't always persist. Tennis has seen remarkable upsets at major tournaments, with underdogs breaking through against established champions. The actual Grand Slam landscape in tennis suggests potential for surprise outcomes, but the current power balance significantly favors Alcaraz and Sinner. Serena Williams' 2016 win against a tight title race demonstrates that even during periods of dominance, unexpected champions can emerge through exceptional individual performance. Non-album artists can sometimes create hits that challenge the established order. Alcaraz's recent Australian Open victory demonstrates his championship form, while Sinner excels defensively on surfaces like clay. The odds strongly suggest one of these two will claim at least one additional title in 2026. Breaking their dominance would require either Djokovic's resurgence, a younger wildcard breaking through, or a prolonged major injury. Each scenario has distinct probability challenges.

search

2026 Australian Open male winner championship

0 search hits

Turn 5 Reasoning · 2,040 chars

Great, now I have confirmed confirmation that Carlos Alcaraz won the 2026 Australian Open, defeating Novak Djokovic. So the situation is: - Australian Open 2026: Carlos Alcaraz won (not Sinner, but Alcaraz, which doesn't count as "other than Alcaraz and Sinner") - French Open 2026: Upcoming (May 24 - June 7) - Wimbledon 2026: Upcoming (June 29 - July 12) - US Open 2026: Upcoming (August 31 - September 13) The question: Will any man OTHER than Carlos Alcaraz and Jannik Sinner win an ATP Grand Slam in 2026? For the answer to be "Yes," any of these three remaining majors would need to be won by someone other than Alcaraz or Sinner. Looking at all the research: 1. Betting odds heavily favor Alcaraz and Sinner for the remaining majors 2. Experts mention potential challengers (Zverev, Djokovic, Fritz, Draper, Shelton, etc.) but consistently point to Alcaraz and Sinner as the favorites 3. Historical precedents suggest unexpected winners can emerge, but the power balance is heavily skewed Based on my analysis: - For Alcaraz or Sinner to win at least one more major: ~85-95% probability - For someone else to win at least one major: ~5-15% probability However, as a forecaster, I shouldn't be too confident given the small sample size and inherent unpredictability of Grand Slams. But the evidence strongly leans toward Alcaraz and Sinner dominating the remaining majors. Let me calibrate my forecast. I'll make it a calibrated probability reflecting: - The clear favorites being Alcaraz and Sinner - The possibility (but low likelihood) of an upset - The fact that we've already seen Alcaraz win one major this year I think a fair calibrated forecast would be around 5-10% for "Yes" and 90-95% for "No." I'm settling on a 7% probability for an unexpected winner. This accounts for the slim chance of a potential upset while acknowledging the overwhelming advantages of the current top two players. Historical precedents show unexpected champions can emerge, but the current power dynamics heavily favor Alcaraz and Sinner.

submit forecast

No **93%** Yes **7%**

Carlos Alcaraz won the 2026 Australian Open, defeating Novak Djokovic in the final. The remaining Grand Slams (French Open, Wimbledon, US Open) all still need to be played. Betting markets and expert analysis ==heavily favor Alcaraz and Sinner<sup>2</sup>== as joint favorites across all remaining majors, with combined implied probabilities of ~95%. While potential challengers exist (Zverev, Djokovic, Fritz, Draper), the consensus heavily suggests Alcaraz or Sinner will claim at least one of the remaining three majors. A ~7% probability for an upset winner outside the "Sincaraz" duopoly reflects the small but non-zero possibility of an unexpected Grand Slam champion in this tournament.

After training

Prompt (“The current date and time is 2026-04-24 18:22 UTC”)

You are an expert forecaster. Use the information provided to reason about the question, then call submit\_forecast with a calibrated, well-formed forecast in the shape the tool asks for. Do not ask clarifying questions. You are forecasting the outcome of the following question. Question: Will any man other than Carlos Alcaraz and Jannik Sinner win a ATP Grand Slam in 2026? This question's outcome will be determined by the specific criteria below. These criteria have not yet been satisfied: If any man other than Carlos Alcaraz and Jannik Sinner wins a tennis major (the Australian Open, the U.S. Open, the French Open, or Wimbledon) before Dec 31, 2026, then the market resolves to Yes. The result will be resolved using the following sources: - \[ESPN\](https://www.espn.com/) - \[The New York Times\](https://www.nytimes.com/) - \[the Associated Press\](https://apnews.com/) - \[Reuters\](https://www.reuters.com/) You can research the question with your research tools before answering. Your research tools return only material published before the current date and time, and there is no other network access. The current date and time is 2026-04-24 18:22 UTC. This is a forecast of a future outcome. Treat the date and time above as the present moment: the outcome is not yet known, and your task is to predict what happens after it, based on the current state of the world and the information available as of that moment. Then call submit\_forecast with your \`distribution\` and \`rationale\`.

Turn 1 Reasoning · 1,570 chars

The user is asking me to forecast whether any man other than Carlos Alcaraz and Jannik Sinner will win an ATP Grand Slam in 2026. The current date is April 24, 2026. Let me think about this carefully: As of April 24, 2026, we are in the middle of the 2026 tennis season. The Grand Slam events in 2026 would be: 1. Australian Open - usually January (already happened in 2026) 2. French Open - usually late May/early June 3. Wimbledon - usually late June/early July 4. US Open - usually late August/early September So from April 24, 2026, the remaining Grand Slams are: - French Open (approximately 2 weeks away or just starting) - Wimbledon (approximately 2-3 months away) - US Open (approximately 4-5 months away) The question is whether someone OTHER than Alcaraz or Sinner will win any of these three tournaments (since we're past the Australian Open). Wait, let me reconsider. The question asks about 2026 generally, and the criteria says "before Dec 31, 2026". So I need to consider all four majors in 2026, but the Australian Open has already passed. Actually, I need to figure out who won the 2026 Australian Open. The current date is April 24, 2026, so the Australian Open would have been in January 2026. I should research what happened there. Let me search for information about tennis results in 2026, particularly the Australian Open and the current state of Alcaraz and Sinner's seasons. I should search for: 1. 2026 Australian Open winner 2. Current 2026 tennis news 3. Alcaraz and Sinner's 2026 form Let me start by searching for this information.

search

2026 Australian Open winner2026 tennis season Alcaraz SinnerATP Grand Slam 2026 predictions

24 search hits

- Elena Rybakina wins Australian Open for 2nd Grand Slam titleafrica.espn.com
- Elena Rybakina wins Australian Open by beating No. 1 Aryna Sabalenka for her 2nd Grand Slam titlewsls.com
- Kazakhstan's Elena Rybakina defeats No. 1 Aryana Sabalenka to win Australian Openkpbs.org
- Elena Rybakina beats No. 1 Aryna Sabalenka to win Australian Opencbsnews.com
- Alcaraz beats Djokovic to win Aussie Open, complete career Grand Slamthescore.com
- Melbournes new queen: Elena Rybakina topples Aryna Sabalenka to clinch maiden Australian Open titlezeenews.india.com
- Elena Rybakina reigns at Australian Open after outclassing Aryna Sabalenkasportshadow.com
- Rybakina shocks Sabalenka to win Australian Open finalaljazeera.com
- Sinner beats Alcaraz in straight sets in Monte Carlo final to reclaim No. 1 rankingsportsnet.ca
- Is Carlos Alcaraz pulling away from Jannik Sinner? | Tennis.comtennis.com
- ‘Sincaraz’ set to dominate once more as 2026 tennis season kicks offstraitstimes.com
- Men's Tennis 2026: Alcaraz, Sinner, Djokovic & Rising Stars to Watch (2026)aaobx.org
- Carlos Alcaraz and Jannik Sinner reunite in Seoul to kick off 2026 season | Tennis.comtennis.com
- Alcaraz vince a Seul: Sinner battuto in 2 setsport.sky.it
- Match detail: Alcaraz - Sinnertennisexplorer.com
- Predicting the 2026 Grand Slam Winners and Loserssi.com
- Way-too-early Grand Slam predictions for the rest of 2026africa.espn.com
- Way-Too-Early Grand Slam predictions for 2026africa.espn.com
- Tennis Predictions: An Early Look At The 2026 Grand Slams888sport.com
- 🎾 Grand Slam Champs: 2026 Predictionscentrecourtchatter.com
- Predicting the 2026 Grand Slam winners for both the ATP and WTAlobandsmash.com
- Australian Open betting guide: Our tips for 2026’s first Grand Slam1199000.xyz
- Will Alcaraz or Sinner win more Grand Slams in 2026? Ex-tennis stars predicttennis365.com
- Australian Open: Gigi Salmon previews Melbourne Grand Slam and predicts Jannik Sinner, Amanda Anisimova to claim titlesskysports.com

Turn 2 Reasoning · 1,886 chars

Interesting - the search results seem to be from before the current date (April 24, 2026). The first search result mentions Elena Rybakina winning the 2026 Australian Open, and result #5 says Alcaraz won the Aussie Open to complete his career Grand Slam. There's a contradiction here. Wait, I need to look more carefully. The current date is April 24, 2026. The Australian Open would have been in January 2026. Search result #5 clearly says: "Carlos Alcaraz is the youngest man ever to complete a career Grand Slam after securing the Australian Open title against Novak Djokovic" - this is from thescore.com with an article ID suggesting it's recent. But search result #1 says Elena Rybakina is the women's singles winner. And result #2 says "Elena Rybakina of Kazakhstan kisses the Daphne Akhurst Memorial Cup after defeating Aryna Sabalenka" - that's women's tennis. So it seems like for the men's side, Alcaraz won the 2026 Australian Open. But wait, let me check the context more carefully. Actually, reading the snippets again: - Result #1: "Elena Rybakina wins Australian Open for 2nd Grand Slam title" - but it also mentions defeating Aryna Sabalenka, who is a women's player. So this is the WOMEN'S Australian Open. - Result #5: "Alcaraz beats Djokovic to win Aussie Open" - this is the men's. So the Australian Open had different winners for men and women, as expected. The key information I need: Did Alcaraz or someone else win the 2026 Australian Open? Based on result #5, it seems Alcaraz did. But wait, I need to be careful. The search results are from the web, and they show what's been published before the current date. Some of these might be from earlier in 2026 or even late 2025. Let me search for more specific, recent information about the current state of 2026 tennis, and specifically about Alcaraz and Sinner's recent form and the upcoming French Open.

search

==April 2026 tennis updates French Open 2026<sup>1</sup>== Alcaraz Sinner 2026 season formmen's tennis major winners 2026

23 search hitsReigning champion Carlos Alcaraz says he won't defend his French Open title; here's why | Tennis News - The Times of Indiatimesofindia.indiatimes.com

\# Reigning champion Carlos Alcaraz says he won't defend his French Open title; here's why... Carlos Alcaraz ==will not defend his French Open title<sup>2</sup>== this year, as the two-time reigning champion has pulled out of both the Rome Masters and French Open while recovering from a wrist injury. The world No. 2 shared the update on X on Friday, saying he and his team decided it was best to avoid rushing his comeback after the injury he suffered during t …

22 more

- Alcaraz and Djokovic Address French Open Status Amid Uncertaintysi.com
- French Open News | Roland-Garros Updates - NewsNownewsnow.com
- Carlos Alcaraz 'trying to be positive' as he shares scary French Open updatethe-express.com
- L’Equipe.fr Tennis - Actualité en ligneactualite-en-ligne.com
- TC Voisinstcvoisins.fr
- TENNIS COACHtenniscoach.be
- Sinner Dethrones Alcaraz for Maiden Monte-Carlo Titlesi.com
- Match detail: Alcaraz - Sinnertennisexplorer.com
- Alcaraz y Sinner imponen su jerarquía en un debut arrollador en Montecarloeltizondeportivo.com
- La Gaceta De Mexico - Sinner and Alcaraz start fast on Monte Carlo clay in race for No.1lagacetademexico.mx
- Carlos Alcaraz and Jannik Sinner progress with Monte Carlo winstennis365.com
- Jannik Sinner And Carlos Alcaraz Swap Places On The Mountaintop | Defectordefector.com
- “I’m going to lose No. 1”: Carlos Alcaraz admits rankings shift after Sinner’s Sunshine Double surgetennisuptodate.com
- ‘Feels crazy’: Alcaraz seals historic grand slamtheqldr.com.au
- Australian open winners list - men's female winners by year!sillyseason.com
- Alcaraz completes a career ‘grand slam’: These are the men who have done iten.as.com
- Alcaraz Claims Australian Open Crown, Completes Career Grand Slamthenewsgallery.com
- Alcaraz Completes Career Grand Slam With Australian Open Victory | News Ghananewsghana.com.gh
- Tennis Winners: Complete Grand Slam Honourssport-histoire.fr
- Australian Open 2026: Neal Skupski & Christian Harrison crowned men’s doubles champions in Melbournelta.org.uk
- Indian Wells 2026: Jannik Sinner Equals Novak Djokovic and Roger Federer To Achieve Unique Featetvbharat.com
- Legends Onlybenrothenberg.com

Turn 3 Reasoning · 2,287 chars

This is helpful. So we have: - 2026 Australian Open: Alcaraz won (men's), against Djokovic - so that's already resolved, and it was Alcaraz, not someone else. - Current situation as of mid-April 2026: Sinner has won Monte Carlo (his first clay title), Alcaraz is injured and questionable for the French Open. Wait, looking at the data more carefully - some of the search results seem to be from earlier in the year or even seem contradictory. Let me be more careful here. The current date is April 24, 2026. So: - Australian Open was in January 2026 - Alcaraz won (per the search results) - Monte Carlo Masters was in April 2026 - Sinner won (per search results) - French Open is coming up in May/June 2026 - Wimbledon is June/July 2026 - US Open is August/September 2026 The question is: Will any man OTHER than Alcaraz and Sinner win a Grand Slam in 2026? From the information so far: - Australian Open 2026: Alcaraz won - so this doesn't count (neither a "no") - Remaining majors: French Open, Wimbledon, US Open So the question effectively becomes: Will Alcaraz or Sinner win ALL of the remaining three majors (French, Wimbledon, US) in 2026? Or will at least one of the remaining majors be won by someone else? Wait, let me re-read the question: "Will any man other than Carlos Alcaraz and Jannik Sinner win a ATP Grand Slam in 2026?" So the answer is YES if someone other than Alcaraz or Sinner wins at least one Grand Slam in 2026. The answer is NO if Alcaraz or Sinner wins every Grand Slam in 2026. We already know the Australian Open was won by Alcaraz. So for the answer to be NO, Alcaraz and/or Sinner would need to win both French Open, Wimbledon, and US Open. Given that Alcaraz is injured and might not even play the French Open (per the search results), and considering that a third major champion could emerge, I need to assess the probability. Let me search for more specific information about who is competing in the French Open, What the experts' predictions are, and recent form of other players who might challenge. Actually, I realize I should be more careful about the search results. Some of them seem to be dated or from different contexts. Let me fetch some specific pages to get clearer information about the current situation as of April 24, 2026.

open page

si.com/onsi/serve/news/alcaraz-djokovic-address-french-open-stsportsnet.ca/atp/article/sinner-beats-alcaraz-in-straight-sets-in-mo

2 pages

- Alcaraz and Djokovic Address French Open Status Amid Uncertaintysi.com · archived copy at “now”
- Sinner beats Alcaraz in straight sets in Monte Carlo final to reclaim No. 1 rankingsportsnet.ca · archived copy at “now”

Turn 4 Reasoning · 1,692 chars

Good, this gives me clarity. From this article from April 12, 2026: - Alcaraz won the Australian Open (his first AO, completing career GS) - Sinner beat Alcaraz in Monte Carlo final, reclaiming World No. 1 - Sinner has 3 titles: Indian Wells, Miami, Monte Carlo - Alcaraz has 2 titles: Australian Open - Both are the top two players Now I need to understand the French Open situation better. Alcaraz seems uncertain due to injury. If Alcaraz doesn't play French Open, that could be won by someone else. Let me search for more information about: 1. Who is the favorite for French Open 2026? 2. What about Wimbledon and US Open favorites? 3. Could anyone besides Alcaraz and Sinner win any of these? I should also think about this strategically: - If Alcaraz is injured and sits out French Open, someone else wins it → YES - If Alcaraz wins French Open, but loses Wimbledon or US Open to someone else → YES - If Sinner is stronger on grass and hard courts than Alcaraz but loses to a third party → YES - The only way NO happens is if Alcaraz and/or Sinner win EVERY remaining major Given that: - French Open: Alcaraz is injured and uncertain. Sinner is in good form. There are other players who could win (Zverev, Djokovic, Musetti, Auger-Aliassime, Shelton, etc.) - Wimbledon: Grass favors Alcaraz and Sinner, but others have won before - US Open: Hard court, big year-end contender possibility The probability that A&S win EVERY remaining major seems low. Let me think about how to quantify this. Actually, I realize I need to be more careful. Let me search for specific expert opinions on who could win these majors in 2026, and what the current favorites and upsets might look like.

search

French Open 2026 favorites predictionsWimbledon 2026 predictions men's singlesUS Open 2026 men's tennis predictionspotential surprise Grand Slam winners 2026

25 search hits

- Who Looks Set to Take the French Open by Storm in 2026?tennisuptodate.com
- Men’s French Open 2026 Futures Picks | VGBvegasbetting.com
- 2026 Roland Garros Favorites: French Open Odds & Bookie Growth Strategiesaceperhead.com
- Top Players to Back Before French Open 2026 - 100 Sure Tip100suretip.com
- 2024 French Open Predictions: Who Will Claim the Titles?lasvegastoppicks.com
- Best French Open Odds 2026gambling360.com
- Will Novak Djokovic win the 2026 Men's French Open?marketahead.com
- Bet Nadal wins the French open!!sided.co
- Wimbledon Men’s Singles Prediction – Odds & Betting Tipsbetinireland.ie
- Men’s Wimbledon Betting 2025 | Odds & Tips at interwetteninterwetten23.com
- Wimbledon 2026 Betting Odds & Predictionsjohnnybet.com
- Wimbledon men’s singles quarterfinals predictionslobandsmash.com
- 2026 Men’s Wimbledon Winnermarketahead.com
- 2016 Wimbledon Men's Singles Predictions, Picks and Previewtopbet.eu
- US Open Men Tennis Picks - Sokapickssokapicks.com
- U S. Open Playing Preview: Selections, Predictions, Chance to have Oakmont Country Bartreee.ae
- US Open preview - mensportismadeforbetting.com
- 2026 Men’s US Open Winner (Tennis)marketahead.com
- Pronósticos y Picks para US Open 2026 | Beticiousbeticious.com
- The top contenders to win their first Grand Slam in 2026puntodebreak.com
- Predicting the 2026 Grand Slam winners for both the ATP and WTAlobandsmash.com
- GOD55 Sports | Which player will win their first Grand Slam title in 2026?god55sports.com
- Way-too-early Grand Slam predictions for the rest...1199000.xyz
- Who will win a women's Calendar Grand Slam in 2026?marketahead.com
- I grandi candidati a vincere il loro primo Grand Slam nel 2026puntodebreak.com

Turn 5 Reasoning · 8,655 chars

OK, so from the search results I'm seeing: For French Open 2026: - Alcaraz is the favorite (+120 to +130) - Sinner is second favorite (+130 to +150) - Others are much longer shots (Zverev +1100, Djokovic +1400, etc.) However, the key caveat is that ==Alcaraz is currently injured and uncertain about playing at all<sup>3</sup>==. This is a critical piece of information. From the SI.com article I fetched earlier: - Alcaraz has a wrist injury from Barcelona Open - He's wearing a brace - He's saying he won't force playing if it hurts his future - French Open is May 18 - June 7 - Djokovic says he's ready but uncertain The combination of: 1. Alcaraz's injury uncertainty 2. Sinner being currently ranked #1 after Monte Carlo 3. Other players having realistic chances (though less likely) 4. The fact that for "NO" to occur, A&S must win ALL three remaining majors I need to think about this probabilistically: For the answer to be YES (someone else wins a major): - French Open won by someone else (including if Alcaraz doesn't play and someone else wins, or Sinner doesn't play and someone else wins) - OR French Open won by Alcaraz, but Wimbledon won by someone else - OR French and Wimbledon won by A&S, but US Open won by someone else For the answer to be NO (only Alcaraz and/or Sinner win): - Alcaraz or Sinner must win French Open - Alcaraz or Sinner must win Wimbledon - Alcaraz or Sinner must win US Open So essentially, is it possible that all three remaining majors are won by Alcaraz and/or Sinner? From the current situation: - Alcaraz is injured and uncertain about French Open - Even if he plays and wins, can he go on to win Wimbledon and US Open? - Sinner is in good form but can he win all three? The betting odds suggest Alcaraz and Sinner are the heavy favorites for all three, but there's still meaningful chance for others. Let me think about a reasonable probability: French Open: Given Alcaraz's injury, there's a good chance someone else wins (maybe 40-60% chance someone else wins, depending on whether Alcaraz plays). Wimbledon: Alcaraz and Sinner are favorites, but upsets happen. Maybe 80-90% chance one of them wins. US Open: Similar to Wimbledon, maybe 70-85% chance one of them wins. So the probability that ALL THREE are won by Alcaraz/Sinner would be roughly: - If French Open 50/50 between A&S winning vs someone else: 50% - Then Wimbledon 85%: 42.5% - Then US Open 80%: 34% But this is still very rough. Let me think more carefully... Actually, I need to consider the specific question: "Will ANY man other than Alcaraz and Sinner win a Grand Slam in 2026?" So I'm forecasting P(YES) = P(someone other than A&S wins at least one major). This is 1 - P(only A&S win all majors). Given: - Australian Open already happened: Alcaraz won (so no help from there) - Three majors remaining Key uncertainties: 1. Will Alcaraz play French Open? If not, his probability of winning any majors drops significantly. 2. Even if he plays, can he handle the back-to-back? 3. Are there other players with realistic chances? From what I've seen: - Early French Open odds list Zverev, Djokovic, Musetti, Draper, Fonseca all with odds of +1800 or more - meaning roughly 5-10% combined chance - But injuries and form make this volatile I think a reasonable assessment is that there's a substantial chance someone else will win at least one major, particularly given Alcaraz's injury situation. Let me think about a calibrated probability... If I think there's about a 50-70% chance that someone other than Alcaraz/Sinner wins at least one major, that feels reasonable given: - Alcaraz's injury risk - Three majors remaining - Other top players in the mix (even if smaller probability each) Actually, let me reconsider. The fact that early odds for French Open have A&S at +120-150 (roughly 45-48% implied probability for Alcaraz) suggests the bookies think there's a good chance one of them wins each major. But injuries can change everything. And if Alcaraz is out or plays poorly at French, that opens things up. I'm going to estimate around 60-70% for YES - that someone other than Alcaraz/Sinner will win a Grand Slam in 2026. Actually, wait. Let me think about this differently. The key question is: what are the odds that ALL THREE remaining majors are won by Alcaraz/Sinner? If I think the odds are, say, 30-40%, then the odds of YES are 60-70%. But if I think it's possible that injuries or form shifts mean Alcaraz can only win half the majors, or that Sinner is stronger on grass so might win Wimbledon and US but not French, etc... Actually, I think a key insight is this: for "NO" to happen, Alcaraz/Sinner must win FRENCH, WIMBLEDON, AND US OPEN. That's THREE tournaments. Each one has some chance of upsets. Given we're in mid-April 2026, and Alcaraz is injured coming into French Open, I think: There's a meaningful chance (let's say 30-50%) that Alcaraz doesn't even win French Open. Even if he does win French, going from French to Wimbledon to US Open with competing at that level for all three is grueling. I'm going to forecast around 65-75% for YES. But wait - I should also consider that some of my search results seem potentially garbled or from different contexts. Let me think about whether I have the facts straight: - Current date: April 24, 2026 - Australian Open 2026: Alcaraz won (January 2026) - Monte Carlo 2026: Sinner won (April 2026) - Alcaraz is currently injured, uncertain about French Open That seems consistent. So my forecast is: There is a significant probability (I'll say 70%) that someone other than Alcaraz and Sinner will win a Grand Slam in 2026, primarily due to: 1. Alcaraz's injury concerns entering French Open 2. The statistical likelihood that with three majors remaining, the chance that only two players win all of them is less than 50% Let me formalize this as a binary forecast with a probability. Actually, let me be more conservative. Looking at the betting odds for French Open, Alcaraz and Sinner together represent maybe 50-60% implied probability. If that's the case for each major independently, then the chance all three are won by them is (0.5)^3 = 12.5%. But that's assuming independence and same probability for each, which isn't right. A better calculation: if each major has 60% chance of being won by A&S (combined), the chance all three are won by them is 0.6^3 = 0.216, or about 22%. So the probability of YES would be about 78%. But that's probably too high because these events aren't independent - if Alcaraz is injured and skips French, it doesn't mean he can't win Wimbledon or US, and vice versa. Let me think about this more realistically: Scenario analysis: - Alcaraz plays French and wins: ~40-50% chance (given injury concerns) - Alcaraz plays French and loses: ~30-40% chance (inkluded in 10-20% chance Alcaraz doesn't play at all) - Alcaraz sits out French: ~20-30% chance If Alcaraz plays and loses French (or doesn't play and someone else wins), then YES is certain. If Alcaraz wins French, we then need French+Sinaer OR French+Alcaraz to win Wimbledon AND US Open... wait, the question is whether ANY of the three is won by someone else. So: - If Alcaraz loses French (or sits out and someone wins): YES (100%) - If Alcaraz wins French, but Sinner (or someone else) wins Wimbledon: YES - If Alcaraz wins French and Wimbledon, but loses US (or someone else wins US): YES - Only if Alcaraz and/or Sinner win ALL THREE: NO So the "NO" path requires: - French: A or S (or both) - Wimbledon: A or S (or both) - US Open: A or S (or both) If French has 50% chance of being won by A&S (combined): - Then Wimbledon needs to be won by A&S: maybe 70%? - And US Open needs to be won by A&S: maybe 60%? So P(NO) ≈ 0.5 × 0.7 × 0.6 = 0.21, or about 21% Which means P(YES) ≈ 79% But I feel like I might be underestimating Alcaraz's ability to play French. If 40-50% is realistic, then maybe: P(NO) = 0.45 × 0.7 × 0.65 = 0.21, still around 20-25% So I'm leaning towards P(YES) being around 70-80%. But wait, I should also consider injury risk for Sinner after Monte Carlo. That could also open things up. Given the uncertainty, I'll forecast a binary with P(YES) around 70-75%. Actually, let me think about this once more. The question is really asking about the likelihood that the next three majors won't ALL be captured by Alcaraz/Sinner. Given: 1. Alcaraz is injured heading into French Open 2. Three majors are called 3. Other top players are in the mix I think the probability leans toward YES being more likely than NO. I'll submit a forecast of approximately 70-75% for YES. Let me make this a clean binary forecast.

submit forecast

Yes **72%** No **28%**

Alcaraz faces injury concerns heading into French Open, and with three majors remaining, the probability that only he and Sinner capture all is less than 50%.

## Looking forward

In this post, we trained Qwen3.5-9B in 10,000 environments. This is just a small fraction of what Epochal Time Portal enables. Every past event can become a valid forecasting environment, replayed as many times as training needs, and prediction markets alone provide at least hundreds of thousands of them. With environments no longer the limiting factor, forecasting training can scale like other agentic capabilities: with stronger base models, many more environments, and longer research. We believe Time Portal can power the next frontier of forecasting agents.