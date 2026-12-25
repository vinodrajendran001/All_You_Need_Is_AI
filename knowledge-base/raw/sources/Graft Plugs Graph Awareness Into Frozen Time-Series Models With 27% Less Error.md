---
title: "Graft Plugs Graph Awareness Into Frozen Time-Series Models With 27% Less Error"
source: "https://alphasignal.ai/paper/graft-plugs-graph-awareness-into-frozen-time-series-models-with-27-less-error?utm_campaign=8888a085f48a7c37&utm_source=newsletter"
author:
  - "[[AlphaSignal newsroom]]"
published: 2026-12-23
created: 2026-12-25
description: "Graft, a graph adapter for frozen Chronos-2 and Moirai-small, improves PEMS and METR-LA traffic forecasts with 10% labeled data."
tags:
  - "clippings"
---
**2 of 3 free Pro articles left.** Pro has no limit. [Upgrade](https://alphasignal.ai/pricing)

[AlphaSignal](https://alphasignal.ai/company/alphasignal)

![](https://alphasignal.ai/cdn-cgi/imagedelivery/kokADdxuw1FCXyR2p8D2CQ/808e23fb-cef3-47ce-eeb6-752ab566fc00/w1440)

Set AI source

Copy page

[Paper](https://arxiv.org/abs/2612.27840?utm_source=alphasignal) [Repo](https://github.com/amazon-science/chronos-forecasting?utm_source=alphasignal)

## Takeaways

- Graft adds a graph adapter to frozen time-series foundation models for urban spatio-temporal forecasting without retraining the backbone.
- A causal-mediated graph adapter (CMGA) injects hierarchical graph corrections into the model's latent forecast tokens.
- Evaluated on seven benchmarks including [PEMS03/04/07/08, PEMS-BAY, METR-LA, and NYC-BIKE](https://arxiv.org/abs/2612.27840?utm_source=alphasignal) under a 10% few-shot setup.
- Instantiated with both Chronos-2 and Moirai-small backbones, with both kept fully frozen during adaptation.
- Reports competitive few-shot accuracy while substantially cutting GPU memory versus full fine-tuning of the TSFM.
- Graph adapter design also applied to multivariate anomaly detection on SMD, SWaT, WADI, and PSM.

Researchers at Southwest Jiaotong University and JD iCity have introduced [Graft](https://arxiv.org/abs/2612.27840?utm_source=alphasignal), a lightweight adapter that adds graph awareness to frozen time-series foundation models. The approach targets networked forecasting problems such as traffic flow, road speed, and bike demand, where conditions at one location depend on activity elsewhere. Graft trains only its graph modules, preserving the backbone and reducing the memory required for full fine-tuning.

Time-series foundation models, or TSFMs, such as [Chronos-2](https://github.com/amazon-science/chronos-forecasting?utm_source=alphasignal) and Moirai can forecast individual sequences without task-specific training. Urban systems expose their main limitation: processing each sensor independently discards road connections, neighboring stations, and other relationships that shape future values.

## Why isolated forecasts miss network effects

Dedicated spatio-temporal models can consume both time-series histories and graph structure. Building them often requires large domain-specific training corpora and substantial compute, while transfer remains difficult because a road network, bike system, or industrial plant has its own topology. Graft reuses a general temporal backbone and learns the target graph through a smaller set of trainable modules.

![Comparison of independent time-series forecasting, spatio-temporal models, and Graft](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/b982d692-2eeb-4751-746a-09b5703a4e00/public)

Graft preserves a temporal foundation model while adding a target-specific graph path.

## A graph path around the backbone

During adaptation, Graft combines historical observations, node attributes, and a target-domain adjacency matrix that identifies connected nodes. The temporal backbone remains frozen throughout training, and the original forecasting head produces the final output.

1. **Encode each series.** The frozen backbone converts every node’s history into latent forecast tokens.
2. **Build graph tokens.** Graft aligns historical values, node features, and graph connections with the forecast timeline.
3. **Match representations.** A projection maps the graph tokens into the same representation space as the backbone tokens.
4. **Fuse temporal and spatial signals.** A learned gate controls how graph-derived information modifies each temporal representation.
5. **Refine graph dependencies.** The causal-mediated graph adapter, or CMGA, learns hierarchical corrections from connected nodes.
6. **Generate the forecast.** The fused tokens return to the frozen forecasting head.

Freezing the backbone removes the need to store its optimizer states and parameter gradients during adaptation, which accounts for much of the reported memory reduction. The full backbone still runs during training and inference, so Graft reduces adaptation cost without eliminating the model’s forward-pass compute.

![Graft architecture showing graph-token construction, gated fusion, CMGA, and a frozen forecasting backbone](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/231ac661-895c-45e0-71f4-38fb30dae800/public)

Only the graph adaptation path receives parameter updates.

## Seven datasets, two frozen backbones

The evaluation covers seven urban benchmarks and two temporal backbones. The main few-shot setting uses 10% of each dataset’s labeled training split to fit the adapter.

| Category | Evaluation coverage |
| --- | --- |
| Traffic flow | PEMS03, PEMS04, PEMS07, PEMS08 |
| Traffic speed | PEMS-BAY, METR-LA |
| Bike demand | NYC-BIKE |
| Frozen backbones | Chronos-2, Moirai-small |
| Adaptation data | 10% of labeled training data |

The paper reports competitive few-shot errors with lower GPU memory use than full TSFM fine-tuning. One PEMS-BAY comparison reduces mean absolute error from 3.95 to 2.86, a 27.6% decrease; lower MAE indicates a more accurate forecast. The exact baseline and forecast horizon attached to that comparison remain important when assessing the expected gain for another deployment.

Ablation experiments raise forecasting error when CMGA is removed or replaced with a vanilla attention adapter. Those results identify structured graph refinement as a contributor within the tested architecture, while stopping short of establishing that CMGA will outperform every alternative graph adapter.

![Reported GPU memory and forecasting accuracy trade-off for Graft and full fine-tuning](https://imagedelivery.net/kokADdxuw1FCXyR2p8D2CQ/d789b44d-f55e-4971-7592-b797142d1800/public)

The reported trade-off reflects lower adaptation memory because the temporal backbone remains frozen.

## Correlation becomes an edge

The authors also test whether the adapter disrupts conventional multivariate forecasting on ETTh1, ETTm1, ETTm2, and Exchange. In this auxiliary setting, they compare joint fine-tuning with fine-tuning Chronos-2 alone and report that adding Graft does not degrade temporal forecasting performance.

For anomaly detection, the experiments reinterpret inter-variable correlations as graph edges and evaluate SMD, SWaT, WADI, and PSM. This extends the design beyond geographic networks to industrial variables with measurable relationships. A correlation-derived graph represents statistical association and does not establish causal links among variables.

## When the architecture fits

- **An existing TSFM already performs well.** Graft preserves the backbone, tokenizer, and forecasting head.
- **The variables have meaningful relationships.** Candidate graphs include roads, sensor networks, pipes, bike stations, and inter-variable correlation matrices.
- **Labeled target data is limited.** The headline evaluation focuses on a 10% few-shot regime.
- **Full fine-tuning exceeds the memory budget.** Training updates only the graph adaptation modules.

## Constraints that shape the build

- **Pre-training overlaps the domain.** Chronos-2 lists LargeST, containing 8,196 time series, in its pre-training corpus. Exposure to large traffic datasets may strengthen its urban forecasting baseline and complicate claims about transfer to wholly unfamiliar domains.
- **Deployment requires a stable graph.** Node ordering, attributes, and adjacency data must remain consistent between training and inference. A poor or outdated graph can supply misleading context.
- **The adapter lacks a released implementation.** At the time of the preprint, the authors had not published code or weights, leaving teams to reproduce the gated fusion and CMGA blocks from the paper.
- **The evidence remains author-reported.** The results come from a preprint and await independent reproduction across additional graphs, label budgets, forecast horizons, and hardware configurations.