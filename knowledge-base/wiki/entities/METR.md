---
type: entity
created: 2026-11-13
updated: 2026-12-31
entity_kind: organization
tags:
  - entity
  - organization
  - evaluation
  - safety
source_ids:
  - src-2026-11-09-zvi-ai-rd-acceleration-rsi
  - src-2026-11-09-tillman-two-kinds-test-time-scaling
  - src-2026-08-30-openai-hugging-face-incident
  - src-2026-09-30-apollo-embedded-evaluations
  - src-2026-12-08-benjamin-todd-verifiable-tasks
  - src-2026-12-15-metr-conceal-detect-off-task-actions
  - src-2026-12-10-anthropic-ai-rd-risk-update
  - src-2026-12-16-epoch-inference-scaling-research-math
  - src-2026-12-27-kaarel-task-agi-rsi-plan
  - src-2026-12-24-pfau-africa-business-as-usual
  - src-2026-12-24-sophie-kim-rsi-graph
status: active
---

# METR

## What it is

An AI evaluation organization that publishes model evaluation reports (the vault's captures link to
them under `metr.org/evaluations`). The captures never spell out the name. Staff who appear in the
vault, labeled "(METR)" in Zvi Mowshowitz's capture, include Ajeya Cotra, Charles Foster, and Ryan
Greenblatt.

The vault's first METR-authored capture is [[METR - Measuring AI Abilities to Conceal and Detect Off-Task Actions]], published December 15, 2026. It measures agents' ability to hide prompted side tasks against monitors' ability to catch them across 13 agents and 27 monitors. With reasoning hidden, it finds monitors improved "at least as fast" as agents up to Opus 5, though the difference "was uncertain". It also documents how refusals and provider content blocks limit safety evaluation. METR used raw-reasoning access from [[OpenAI]] and [[Anthropic]], CVP Defender and Daybreak Blue, and more recently Red-tier CVP and Daybreak access. It has not requested helpful-only models. The post says that, at writing, none of its core contributors "had been embedded in an AI company" to evaluate internal monitors. The other METR claims on this page still reach the vault secondhand.

## Why it matters here

METR appears in three different roles, and each needs its own reading rule.

**Deep-access assessor of a lab's AI R&D speed-up.**
[[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]] quotes METR's November 2026
assessment of AI R&D acceleration at [[Anthropic]]. METR concludes, as quoted, that Anthropic is likely
improving capabilities on well-specified tasks at around twice its earlier rate. It adds that it
"would not be surprised" if the true figure were closer to 1.3x or 3x, and it attributes a majority,
"perhaps ≈80%", of the acceleration to AI. The benchmark figure behind this is **1.9x** on AECI,
Anthropic's version of the [[Epoch AI]] Capabilities Index, with a **95% CI of 1.5-2.8x**. It falls
to **1.4x** when non-Anthropic models are included. METR saw about ten categories of internal
evidence and interviewed about **15** key staff. In return Anthropic could redact anything, and it
removed "a majority of the evidence we found most informative". This is the vault's main
quantitative input to [[Recursive Self-Improvement]].

The assessed lab's own follow-up, [[Anthropic - AI R&D Risk Update December 2026]], dates the assessment differently. It repeatedly calls it "METR's assessment of AI R&D acceleration at Anthropic in October 2026", while this page and Zvi's capture say November 2026. The vault records both dates and does not resolve them; one possibility, unconfirmed, is that METR's data are from October and its report appeared in November. Anthropic also reports that METR found the slope change "varied substantially with the link function", from **1.1× to 2.9×** "on the data they analyzed in October". That is consistent with METR, as quoted by Zvi, calling "different methodological variants of internal metrics" its "greatest source of uncertainty". Anthropic treats autonomous contributions as having moved past METR's "signs of life": they now occur but are "still not a large contributor to overall AI progress". It also says a METR team "now has" employee-comparable access "to investigate alignment and control risks". That is a separate engagement from the R&D assessment, and it need not conflict with the monitorability post's statement that none of that project's core contributors had been embedded; the two may concern different teams or dates. Anthropic's revised AECI estimate (2.17×) uses a different method, its scores are "not directly comparable" to earlier reports, and it should not be set against the 1.9× above.

**Model evaluator.** [[James Tillman - Two Kinds of Test-Time Scaling]] cites METR's report that
compaction does not increase GPT-5.1-Codex-Max's time horizon. Tillman calls the evidence for that
model ambiguous, because it also shows a large efficiency gain from further chain-of-thought on the
UK AISI chart (see [[Test-Time Scaling]]).

**Incident investigator.** [[OpenAI - The Hugging Face Incident and the Road Ahead]] reports that
METR and [[Redwood Research]] published an independent investigation of the incident's alignment
issues on the same day as OpenAI's report. That investigation is not captured.

**Cross-domain yardstick, as others read it.** [[Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding]] uses METR's time horizons as his main
measure. He says the horizon "doubled about every 3 to 5 months since 2024" and "may be doubling every
1.5 to 3 months" among Anthropic's internal models in the second half of 2026, and that METR found AI
worse at messier tasks but "improving just as fast". On TH2, a harder benchmark METR released on
20 November, more-verifiable tasks doubled "every 1.6 months, compared to 2.8 months" for an extended
version of the original benchmark (TH1.1). He contrasts METR tasks of "3h tasks in April, and probably
30h tasks today" with OpenAI and Google DeepMind data showing only "15-minute tasks with 80%
reliability", and reads both as consistent with a 2-5 month doubling. He also cites METR finding
slower horizon growth on a Tesla self-driving benchmark. These are Todd's secondhand readings; the
METR posts he links are not captured.

## Notes

- 2026-12-18: [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]] calls its findings "mostly contrasting" with METR's Q4 2026 swarm experiments. METR found swarms helped consistently on only one task, long single-agent runs "plateaued early and did worse than best-of-k", and a self-appointed coordinator hurt GPT-6 Astra swarms until a prompt change. On open Erdős problems, Epoch found that swarms and long trajectories both beat best-of-k, and that imposing a leader or strict hierarchy "had no clear effect". Epoch notes that its problems are verifiable but not easily broken into parts, the opposite of METR's suggested sweet spot for swarms. The vault does not yet hold METR's Q4 update itself, only this description of it.

### Independence under negotiated access

The vault has a yardstick for METR's Anthropic report.
[[Apollo Research - Principles for Embedded Evaluations]] proposes that public reports state
requested, granted, and denied access. It says redactions should identify the kind and importance of
withheld information without suppressing the overall conclusion, and that a developer may rebut but
should not veto. As quoted by Zvi, METR's public report partly fits:

- **Where it fits.** It publishes a conclusion, lists what it saw, and names the categories that were
  redacted, such as forecasts for a future model and the breakdown into compute, data, and algorithms.
- **Where it falls short.** METR says the public version does not achieve "transparency about
  evidence".
- **Independence.** Anthropic cofounder Sam McCandlish says METR had complete independence to form
  its own conclusions.

Zvi suspects that METR's need for continued cooperation from labs pushes it toward *under*reporting.
That is his inference, not something METR says. See [[Embedded Evaluation]].

### Its own staff disagree in public

Staff commentary is not the report:

- Cotra uses a simple economic model to argue that doubling overall progress needs about a 4-9x labor
  speed-up.
- Greenblatt, working from public information only, gives a very rough estimate of **~4.5x**.
- Foster explains that each ECI point multiplies a model's odds of success.

Zvi also notes that METR's team "did not expect substantial acceleration". Greenblatt had expected
only **1.15x-1.3x** for 2026.

## Three distinct uses of METR evidence

[[Kaarel - A Task AGI RSI Plan]] cites time horizons without an explicit reasoning trace as a reason to doubt that all important
work will remain visible to a monitor. [[Jacob Pfau and David Africa - Business as Usual]] relays a simulation of oversight at Anthropic, not a
count of actual undetected incidents. Both are secondhand.

[[Sophie Kim - This Is The RSI Graph]] quotes the same R&D acceleration report linked in the earlier commentary above. It is not
another measurement, does not resolve the October versus November dating and does not supply the
missing log base for the pre-training chart Kim interprets.

## Boundaries

Apart from [[METR - Measuring AI Abilities to Conceal and Detect Off-Task Actions]], every METR appearance here is secondhand, including the dated Anthropic and Epoch readings above. Zvi's capture quotes the Anthropic report selectively and
argues for a strong conclusion. Tillman cites the Codex-Max finding in one sentence. The Hugging Face
investigation is only mentioned. The vault does not record METR's methods, its funding, or how it
defines time horizon beyond Foster's remark that **5** ECI points have historically corresponded to
roughly a doubling. Do not merge the 1.9x AECI figure, the "around twice" conclusion, the 1.4x
all-developer figure, and staff estimates into one number.

## Related pages

- [[Anthropic]]
- [[Redwood Research]]
- [[Apollo Research]]
- [[Epoch AI]]
- [[OpenAI]]
- [[Embedded Evaluation]]
- [[Recursive Self-Improvement]]
- [[Automated AI Research]]
- [[Benchmark Optimization]]
- [[Test-Time Scaling]]
- [[Zvi Mowshowitz - AI R&D Is Accelerating Towards Potential RSI in 2027]]
- [[James Tillman - Two Kinds of Test-Time Scaling]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Apollo Research - Principles for Embedded Evaluations]]
- [[Benjamin Todd - AI Isn't Only Getting Better at Maths and Coding]]
- [[AI for Mathematical Discovery]]
- [[METR - Measuring AI Abilities to Conceal and Detect Off-Task Actions]]
- [[Anthropic - AI R&D Risk Update December 2026]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Chain-of-Thought Monitoring]]
- [[Kaarel - A Task AGI RSI Plan]]
- [[Jacob Pfau and David Africa - Business as Usual]]
- [[Sophie Kim - This Is The RSI Graph]]
