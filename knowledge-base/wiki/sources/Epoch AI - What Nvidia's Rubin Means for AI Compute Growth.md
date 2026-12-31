---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-23-epoch-josh-you-nvidia-rubin
source_title: "What does Nvidia's Rubin mean for AI compute growth?"
source_author: "Josh You (Epoch AI)"
source_url: "https://epoch.ai/latest/nvidia-rubin-ai-compute-buildout"
tags:
  - source/summary
  - accelerators
  - compute-forecasting
  - nvidia
  - inference-benchmarks
source_ids:
  - src-2026-12-23-epoch-josh-you-nvidia-rubin
status: active
---

# Epoch AI - What Nvidia's Rubin Means for AI Compute Growth

## Summary

This is a data analysis with forecast scenarios by Josh You of [[Epoch AI]]. The claims are Epoch's
estimates and models. They are built from [[NVIDIA]]'s revenue disclosures and specifications,
analyst price estimates, Nvidia's own MLPerf runs, [[SemiAnalysis]]'s InferenceX benchmarks and
Epoch's Inference Performance Index (IPI). No new measurement is reported.

The article answers two questions. First, how many Rubin GPUs did Nvidia sell in its first quarter on
sale? The estimate is roughly 200,000, "almost 1.8 million" H100-equivalents (H100e) in FP8 terms.
Second, how much does one Rubin count for in practice? The peak FP8 ratio is 3.5 GB300s. Benchmark
ratios fall on either side of that value depending on the workload and required response speed.
The author concludes that "one Rubin is worth
roughly more than two GB300s for most practical purposes, and equating one to 3.5 GB300s is plausible
if somewhat optimistic". Holding the revenue and product assumptions fixed, Epoch projects 2× or
3.5× growth in compute shipped between the July 2026 and July 2027 quarters.

## Key claims

### Units sold

- "We estimate that Nvidia sold roughly 200,000 (median 210,000; CI: 170,000 to 240,000) Rubin GPUs in
  its fiscal quarter ending October 25, 2026." Nvidia shipped "roughly 5.7 million H100e" in total that
  quarter, "up almost 40%" on the previous quarter.
- The method runs as follows:
  - The Vera Rubin platform brought in "nearly $20 billion" of system-level revenue.
  - An assumed 20% networking share leaves $16 billion of compute revenue.
  - Analysts put NVL72 racks at "$7.5 to $7.8 million, or over $100,000 per GPU", which "overstates
    costs" for most buyers. The GPU itself costs $55,000.
  - Epoch takes "roughly $75,000 in Nvidia compute revenue per Rubin GPU (likely between $65,000 and
    $86,500)". Epoch rounds $16 billion divided by $75,000 to roughly 210,000 GPUs.
- Nvidia sells to intermediaries, so Rubins in final owners' hands by October 25 were "significantly
  lower than the 200,000 sold during the quarter".
- Rubin was "less than 20% of the company's total data center revenue". Its volumes are "likely to grow
  at least fivefold", so "Nvidia may soon ship over 10 million H100e per quarter".

### Specifications per GPU

| Metric | Rubin against GB300 | Rubin against H100 |
| --- | --- | --- |
| FP8 compute (17.5 PFLOP/s) | 3.5× | around 8.8× |
| FP4 compute | 2.3× (35 vs 15 PFLOP/s) | not stated |
| 16-bit compute | 1.6× | not stated |
| Total processing performance (TPP) | 2.3× (140 vs 60) | "still delivers the equivalent of 8.8 H100s" |
| HBM capacity (288 GB) | same | 3.6× |
| HBM bandwidth (19.2 vs 8 TB/s) | 2.4× | "almost 6×" |

### Per dollar and per watt (rack-level systems)

| System | FP8 PFLOP/s per $1M | FP8 PFLOP/s per MW | Capacity per $1M | Bandwidth per $1M |
| --- | --- | --- | --- | --- |
| H100 (DGX, $270k) | 59 | 1,550 | 2.4 TB | 99 TB/s |
| GB200 NVL72 ($3.35M) | 107 | 2,700 | 4.0 TB | 172 TB/s |
| GB300 NVL72 ($3.85M) | 94 | 2,600 | 5.4 TB | 150 TB/s |
| Rubin NVL72 ($7M) | 180 | 6,700 | 3.0 TB | 197 TB/s |

- The Rubin NVL72 is "roughly 1.7× to 1.9× as cost-efficient as Blackwell GB200 or GB300 respectively"
  in compute. It is "more than twice as energy efficient as GB300s" in FP8 per watt.
- Because the memory gains trail the compute gains, Rubin's "capacity per dollar and watt is lower".
  The $7M Rubin price is "roughly adjusted down for large buyer discounts". Power is "rack power only".

### Practice

- **Training.** In "Nvidia's own MLPerf benchmark runs", Rubin beat the GB300 "by 2× on a per-GPU
  basis when pre-training DeepSeek-V3 in FP8". Elsewhere the advantage "fell to as low as 1.4×".
  SemiAnalysis found that H100 training performance improved "by 34% to 57%" over 2024, so early
  results may understate the mature figure.
- **Inference (InferenceX).** Rubin produced "2.2× to 4.8× as many tokens per GPU when serving
  DeepSeek-V4 Pro at 75 to 100 tokens per second per user". Footnote 19 derives this from per-TCO
  advantages of 1.4× at 75 tps/user and 3.1× at 100 tps/user. Each is multiplied by the ratio of
  SemiAnalysis's hourly costs per GPU: $3.61 for Rubin divided by $2.31 for GB300. At 170 tps/user
  Rubin is ">60x better", read as "Rubin makes a higher interactivity level viable".
- **IPI.** The index "equates the Rubin to around 2.2 GB300s", averaged from 1.8× to 6.9× between 50
  and 400 tokens/second/user. That is equal to "around 18 H200s and 50 H100s", but "only about 20%
  more IPI per dollar".

### Scenarios for the fiscal quarter ending July 2027

- Both scenarios assume 75% revenue growth and that all sales are the current Rubin, not Rubin Ultra.
- Nvidia sold about 4 million H100e in the July 2026 quarter. The projection is 8 million if one
  Rubin counts as 2 GB300s (5 H100e), or 14 million at 3.5 GB300s (8.8 H100e).
- Forecast revenue growth "almost exactly offsets Rubin's price increase over Blackwell". The 2×
  multiplier "does not correspond to any specific metric".

## Why it matters

The vault's [[NVIDIA]] page records Wafer's list keeping Rubin on a "dated frontier watchlist" until
"a specification, a shipped implementation, and a reproducible measurement all exist". This article
supplies the first two and a set of vendor and third-party measurements, though not an independent
reproduction. It also shows why a single "×" figure for a new accelerator is underdetermined. Depending on format, metric, interactivity and
normalisation, the same chip counts as 1.4×, 2×, 2.2×, 3.5× or more than 60× a GB300.

## Tensions / open questions

- The unit count stacks assumptions: the 20% networking share, analyst rack prices and the
  $65,000–$86,500 range. Revenue is "system-level", and Nvidia's fiscal quarters straddle two calendar
  quarters.
- H100e here are spec-sheet FP8 equivalents. MLPerf's 1.4×–2× and the IPI estimate of 2.2× are
  below the 3.5× FP8 ratio to GB300. The 2.2×–4.8× InferenceX range spans it.
- Interactivity decides the inference figure. "Blackwell and Rubin may have different economically
  optimal serving speeds", which the author calls "an empirical economic question" that "cannot be
  settled here".
- Capacity per $1M falls from 5.4 TB (GB300) to 3.0 TB (Rubin). Footnote 14 says capacity holds the
  weights and "the KV cache during inference", so capacity-bound workloads would gain least. That last
  step is a reviewer inference; the article does not measure such a workload.
- Rubin Ultra's specs are unconfirmed. The 75% guidance is for total revenue in fiscal 2028; applying
  it to these quarters "is a simplification". Nvidia's market share "is not necessarily stable".

## Affected pages

- [[AI Accelerator Architecture]]
- [[NVIDIA]]
- [[Epoch AI]]
- [[SemiAnalysis]]
- [[Serving Benchmarks and Goodput]]

## Raw capture

- [[knowledge-base/raw/sources/What does Nvidia's Rubin mean for AI compute growth]]

## Citations

- Source URL: <https://epoch.ai/latest/nvidia-rubin-ai-compute-buildout> (the captured link carried a
  `utm_source` tracking parameter, removed here).
- Attribution: Josh You, Epoch AI (capture `author` field, brackets stripped, and the article's "About
  the authors" section).
- Dates: published December 23, 2026 (capture frontmatter), used for the source ID; captured December
  25, 2026. Figures are taken from the prose, the chart alt text and the footnotes. Footnote 15 gives
  the system prices and rack powers (10.2, 132, 140 and 187 kW).

## Related pages

- [[AI Accelerator Architecture]]
- [[NVIDIA]]
- [[Epoch AI]]
- [[SemiAnalysis]]
- [[Serving Benchmarks and Goodput]]
- [[Arithmetic Intensity and the Roofline Model]]
- [[Jason Li - How Many AI Agents Could We Run]]
- [[Wafer - AI Performance Engineering Resources]]
- [[SemiAnalysis - TPU Inference Externalization Full Steam Ahead]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
