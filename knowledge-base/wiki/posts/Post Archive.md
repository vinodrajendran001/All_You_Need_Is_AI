---
type: post-archive
created: 2026-08-29
updated: 2026-12-31
tags:
  - post
status: active
---

# Post Archive

Ledger of LinkedIn and X posts drafted from this vault. Each run produces **one thesis built from two to four
articles, in one file, written for both platforms** — a long-form LinkedIn post plus an X standalone and thread. The **Post** workflow in the root `CLAUDE.md`
reads this page first, then the newest non-superseded ready/published post's `covers_through`
date, to work out which ingest window it should cover next. Editorial replacements reuse and
rescan the rejected draft's original window, including later same-day ingests.

Posts are derived output, not evidence. Concept, entity, and synthesis pages must never cite a post.
Posts carry no `source_id`s of their own, so they do not affect source-ID parity across index, log, and overview.

## Editorial source preferences

**Exclude ByteByteGo from Post runs (2026-10-23 onward).** Do not select its topics or use its
examples, claims, or attribution, including indirectly through shared concepts or roundups.
Check underlying author, publisher, URL, and citations. A mixed-source concept remains eligible
only for claims independently supported by non-ByteByteGo evidence read and cited directly.
Recheck old candidates against this preference before scoring. This does not remove ByteByteGo
from ingestion, wiki evidence, or historical posts.

**Voice (2026-12-04 onward).**
- Open LinkedIn with a hook that would stop any reader, technical or not. The post must answer it.
- Write the body in the first person, as the owner's own understanding explained to readers.
- Leave author and publication names out of the post bodies; end each body with the source links.
- Close with a takeaway and, when the vault supports it, an opinion on what could be done
  further or better. From 2026-12-18 these are unlabelled prose, not headed sections.
- First person covers understanding and opinion only, never invented experience.

Posts drafted before this date keep their original style.

**Reach and format (2026-12-18 onward).** Earlier posts averaged about 100 LinkedIn impressions,
so posts are now written for reach: no section labels in the public copy ("My takeaway:",
"My opinion:", "From where I sit:", "Article 1:"), no "I read this week" framing, a hook that fits the two lines shown before
"see more", one short idea per paragraph, a question in the closing paragraph, and
a hard 3,000-character limit for the whole LinkedIn post (LinkedIn's own limit), links and
hashtags included. Honesty rules are unchanged.

**Four paragraphs (2026-12-24 onward).** Give LinkedIn one opening line, one paragraph
showing the problem with a surprising fact, one explaining a solution, and one closing with
the engineering trade-off or test I'd use. No labels. Use the same familiar scene throughout;
let the joke be exaggerated and the evidence precise. Readers should leave with something
they can explain and something they can try. Include 2-3 specific hashtags after the four
paragraphs, then the source links. Use the same flow for X within its own limits, with
one relevant hashtag in the standalone and once in the thread opener.

**Multi-article synthesis (2026-12-18 onward).** Each post combines two to four articles, at
least two from the window, into one interpreted thesis. Each article has a stated role
(evidence, contrasting result, mechanism, limitation, or practical case), keeps its own numbers
and caveats, and is linked at the end of the body. Posts drafted before this date are
single-article and keep that form.

**Timely stories and comics (2026-12-24 onward).** Prefer a development verified as published
or released in the last seven days over an older story clipped recently. If there is none, use
the freshest supported angle without claiming it is news. Start with a relatable joke. Obvious
comic exaggeration is fine; facts, numbers and personal experience are never the exaggeration.
Explain the real constraint and bring the joke back to a practical decision by the end.

Each new draft needs an original **black-and-white vintage superhero comic**. Use bold inks,
halftones and short speech balloons. Prefer Marvel characters when authorized and relevant,
otherwise use an original hero or a fresh interpretation of a mythological one. The action
must make the practical takeaway clear even to someone who sees only the image.
Embed the matching `images/<draft stem>.png` with alt text after the X copy. Use it on both
platforms. A missing image keeps the post in `draft`; it does not start a cooldown or move the
window. Earlier posts and their status are unchanged.

## Author lens

Use this profile as editorial background only. Show the owner's expertise through the trade-off,
failure mode or measurement the reader might otherwise miss. Keep employers, past projects,
personal results and career anecdotes out of both posts and the comic. Do not imply the owner
ran the experiments.

**Focus.** Building and optimizing production AI systems, with a focus on LLM inference, AI
workload orchestration, and compute efficiency. Current work at AUMOVIO (formerly Continental
Automotive) spans Kubernetes-based model serving and resource-constrained automotive systems;
orchestration work covers request routing and GPU co-scheduling under timing constraints. Also
develops on-device multimodal and agentic systems, including real-time video question answering
and conversational assistants that monitor vehicle signals and execute actions. The work covers
model development, evaluation, and deployment, with attention to latency and the constraints of
the target hardware.

**Recorded results (background only; do not quote).**
- KV-cache-aware routing benchmarks for a vLLM/Kubernetes engineering assistant: **93.6%** lower
  shared-prefix median time to first token (TTFT) and **4.1x** peak SLO-compliant multi-turn chat
  goodput.
- A GPU co-scheduling runtime on NVIDIA Jetson AGX Thor: **29%** lower end-to-end
  driving-pipeline time versus uncoordinated execution while running a multimodal driving model
  alongside LLM inference on one GPU.
- Fine-tuned and quantized small language models for embedded cockpit systems: **20 tokens/sec**
  inference.
- Earlier, at Siemens Mobility and Rolls-Royce: transformer-based diagnostics, demand
  forecasting, physics-guided digital twins, and industrial computer vision, with a **20%**
  reduction in inventory costs and digital-twin calibration time cut from **two weeks to two
  hours**; led cross-functional teams deploying ML systems for early engine failure detection.

**Audience aim.** Interest in inference, model optimization, and AI workload orchestration roles
where performance gains translate into usable systems, including Applied AI and Forward Deployed
Engineering work with hands-on responsibility for taking models into production. Posts should
show that judgment: what holds up under real latency, GPU, and device limits, and what does not.
They are not job ads; never close with a hiring pitch.

**Lens questions for every post.**
- What does this change for serving, routing, scheduling, or deploying models?
- Does the result survive a latency budget, a shared GPU, or a fixed edge device?
- What would I measure before trusting it in production?

## Cooldown rule

The **spine page** is the wiki page a post is built around — the first entry in its `pages_used`.
A spine page is in **cooldown for 6 weeks** after a post ships. It may be used again sooner only from a
materially different angle, and that post must say what is new.

## Posts

| Date | Post | Window covered | Spine page | Platforms | Status |
|------|------|----------------|------------|-----------|--------|
| 2026-08-29 | [[2026-08-29 KL Should Follow the Reward]] | 2026-08-26 → 2026-08-29 | [[Reward Design for RL]] | LinkedIn, X | ready |
| 2026-09-05 | [[2026-09-05 Nobody Tests the Instructions]] | 2026-08-29 → 2026-09-05 | [[Context Engineering]] | LinkedIn, X | ready |
| 2026-09-11 | [[2026-09-11 The Benchmark Changed Its Mind]] | 2026-09-05 → 2026-09-11 | [[Serving Benchmarks and Goodput]] | LinkedIn, X | ready |
| 2026-09-18 | [[2026-09-18 Memory Has Two Bills]] | 2026-09-11 → 2026-09-18 | [[Agent Memory]] | LinkedIn, X | ready |
| 2026-09-25 | [[2026-09-25 Keep the Expensive Model On Call]] | 2026-09-18 → 2026-09-25 | [[Just-in-Time Agentic OCR]] | LinkedIn, X | ready |
| 2026-10-03 | [[2026-10-03 The Weakest Layers Aren't the Ones to Remove]] | 2026-09-25 → 2026-10-03 | [[Model Quantization and Efficiency]] | LinkedIn, X | ready |
| 2026-10-09 | [[2026-10-09 The Model Can Read Without Writing]] | 2026-10-03 → 2026-10-09 | [[Semantic Recommendation Systems]] | LinkedIn, X | ready |
| 2026-10-16 | [[2026-10-16 The Next Model Can Skip the Reread]] | 2026-10-09 → 2026-10-16 | [[KV Cache]] | LinkedIn, X | ready |
| 2026-10-23 | [[2026-10-23 The Skyline Was the Message]] | 2026-10-16 → 2026-10-23 | [[Chain-of-Thought Monitoring]] | LinkedIn, X | ready |
| 2026-10-30 | [[2026-10-30 The Shared Part Was Never Saved Alone]] | 2026-10-23 → 2026-10-30 | [[Semantic Caching]] | LinkedIn, X | ready |
| 2026-11-06 | [[2026-11-06 The Expert Agreed With the Coin Flip]] | 2026-10-30 → 2026-11-06 | [[Human Deferral to AI]] | LinkedIn, X | ready |
| 2026-11-13 | [[2026-11-13 The Rule Book Only Grew]] | 2026-11-06 → 2026-11-13 | [[Multi-Agent Coordination]] | LinkedIn, X | ready |
| 2026-11-20 | [[2026-11-20 The Answer Depended on the Traffic]] | 2026-11-13 → 2026-11-20 | [[Inference Determinism]] | LinkedIn, X | ready |
| 2026-11-27 | [[2026-11-27 Compiling Was the Easy Part]] | 2026-11-20 → 2026-11-27 | [[Legacy Code Modernization with AI Agents]] | LinkedIn, X | ready |
| 2026-12-04 | [[2026-12-04 To Predict the Future, Lock the AI in the Past]] | 2026-11-27 → 2026-12-04 | [[RL Environment Design]] | LinkedIn, X | ready |
| 2026-12-11 | [[2026-12-11 Reading the Bait Was Enough]] | 2026-12-04 → 2026-12-11 | [[Agent Security and Governance]] | LinkedIn, X | ready |
| 2026-12-18 | [[2026-12-18 The Hand-Off Is Part of the Product]] | 2026-12-11 → 2026-12-18 | [[Model Routing]] | LinkedIn, X | ready |
| 2026-12-24 | [[2026-12-24 How Late Can You Say Wait]] | 2026-12-18 → 2026-12-24 | [[Real-Time Voice AI]] | LinkedIn, X | ready |
| 2026-12-31 | [[2026-12-31 The Robot Wants a Lighting Crew]] | 2026-12-24 → 2026-12-31 | [[Robot Training Data]] | LinkedIn, X | ready |

## Superseded drafts

- [[2026-12-24 Time to First Present]] - replaced before publication by
  [[2026-12-24 How Late Can You Say Wait]] after the reader check. Retained as `draft`;
  excluded from coverage, active topics and cooldown.
- [[2026-10-23 A Safe Query Is Not a Correct Answer]] - rejected editorially and replaced
  on 2026-10-23 by [[2026-10-23 The Skyline Was the Message]]. Retained as `draft` for
  historical log links; not published and excluded from active topics and spine cooldown.
- [[2026-10-16 The Correction Did Not Reach the Report]] - rejected editorially and replaced
  on 2026-10-16. Retained as `draft` so the append-only log link remains valid; not published
  and excluded from spine cooldown.

## Topics covered

<!-- Running list, newest first. Checked during candidate selection to avoid repeating an angle. -->

- 2026-12-31 - robot grasping, lighting changes, simulated versus real sensors, timed pickup tests
- 2026-12-24 - voice assistants, spoken corrections, checkout confirmation, time to intervene
- 2026-12-18 - context hand-offs between model calls, model routing versus delegation, reasoning history retention, cache hit economics
- 2026-12-11 - honeytokens, agent containment, sandbox escapes, detection versus interruption
- 2026-12-04 - forecasting agents, time-gated environments, reward leakage, shortcut learning
- 2026-11-27 - legacy code translation, behavioural equivalence, run-to-run variance, verification cost
- 2026-11-20 - inference determinism, floating-point reproducibility, batch-dependent outputs, single-run evaluation
- 2026-11-13 - agent-written rules, process accumulation, multi-agent organizations, metric gaming
- 2026-11-06 - human deferral to AI, independent review, judgment calls, agent influence
- 2026-10-30 - first-request reuse, prompt-cache boundaries, shared versus variable context
- 2026-10-23 - messages in images, visual information channels, multimodal evaluation
- 2026-10-16 - cross-model cache handoffs, context transfer, model routing, internal state portability
- 2026-10-09 - language models without text generation, catalog ranking, bounded output, product output design
- 2026-10-03 - model pruning, component interactions, system optimization, model compression
- 2026-09-25 - selective computation, agentic OCR, multimodal serving, routing gates
- 2026-09-18 - agent memory, cumulative context cost, memory evaluation, selective retrieval
- 2026-09-11 - benchmark normalization, inference economics, latency-throughput tradeoffs, accelerator comparison
- 2026-09-05 - agent context files, instruction bloat, negative results, evaluating prompts
- 2026-08-29 - reward design, KL divergence, verifiable vs preference rewards, post-training recipes

## Unposted candidates worth revisiting

<!-- Strong angles that lost a scoring round. Not a commitment; just don't rediscover them from scratch. -->

- Can the repaired test still fail? Try a known broken page as well as a working one before accepting an automated test repair. Scored 30/35 on December 31. The browser tool reports no false-pass rate; checking both outcomes comes from a separate grader experiment - [[Philip Zeyliger - Let Your Browser Tests Heal Themselves]], [[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]]
- Half-price questions, full-price answers: reprice real usage by category before switching to slower service. Scored 31/35 on December 24. One model's price table and a separate user's estimated spend are different examples, not a shared benchmark - [[Fireworks AI - Flex and Spot for Background Agents]], [[Splunk - Token Meter - Local-First Usage and Cost Dashboard for AI Coding Agents]]
- Your own traffic is the only benchmark that counts: public benchmark traces hide broken graders and leaked answers within minutes to an hour of reading, while incidents and postmortems make private evals. Scored 29/35 on December 18; Marquardt's evidence is largely secondhand, and benchmark normalization was the September 11 ground - [[Hamel Husain and Antaripa Saha - Lies, Damned Lies, and AI Benchmarks]], [[Lukas Marquardt - Your Postmortems Are Your Best Eval Set]], [[Product Evals]]
- Cheap optimizers, expensive specifics: agents commoditize general inference speedups while hardware-fitted and traffic-fitted choices keep their value. Scored 27/35 on December 18 and failed the completeness gate: two opinion essays, a secondhand anchor result, and a contested DeepSeek reading - [[Wenyao Gao - The Shrinking Half-Life of an Inference Advantage]], [[Ian Barber - All Models Are Hardware Co-Design]]
- Small enough to live on the device: an 8.4 MB speech model and in-browser diffusion. Scored 27/35 on December 18 and failed the completeness gate on first-party launch claims - [[Fermion Research - Introducing Phonon Nano]], [[Hugging Face - Introducing Diffusers.js]]
- Most coding-agent tokens go to checking, not writing: one developer's two-week audit of about 24.3 billion tokens found about three quarters on verification and rework and under 10% on first-pass code. Scored 27/30 on December 11; a single self-audit under his own classification rules, its "nearly half" proof-check figure does not follow from his counts, and the November 27 post covered verification cost - [[Ryan McCue - Most of My Tokens Go to Verification Now]], [[Lauren Tan]]
- Benchmark graders are wrong often enough to scramble leaderboards: official graders of 20 agent benchmarks reportedly reject a valid solution 30% of the time and give 20% of passes to broken solutions. Scored 25/30 on December 11 and failed the completeness gate; the ground truth is the vendor's own Oracle and the post sells its verifier - [[Fidian - Benchmarking the Benchmarks]]
- The harness that decides least wins, but only for strong models: a one-shell harness beat every first-party frontier harness in 11 of 11 settings by 5.1 points at 49% lower cost and lost with lower-tier models. Scored 24/30 on December 11; first-party, unreplicated, with an undescribed meter and a "fastest" claim its own timing table contradicts - [[Zezi Zeng et al. - Freehand - The Bitter Lesson Comes to Agent Harnesses]]

- Keep the raw log and search it instead of writing memories: on five memory benchmarks, raw-log search scored at or near the top for roughly a tenth of the cost of in-context baselines, trailing one rival on LongMemEval V2 (79.8% against 81.2%). Scored 23/30 on December 4; agent memory carried the September 18 post, results are the authors' own runs, and the cost ratio is stated two ways - [[Agent Memory]], [[Arjun Kumar - The Bitter Lesson for Agent Memory]]
- One model's hidden state can be carried into another's by a rotation plus one global scale, reaching a median 41% transfer accuracy on held-out facts against 55% for a self-swap. Scored 23/30 on December 4; a cold reader needs hidden states and rotations explained first - [[Vivien Cheng et al - Plato's Key]]

- Agent teams bought speed, not a higher ceiling: across more than 1,100 runs, teams finished about 6x sooner but scored about 7% lower than one agent given the same token budget, and the one swarm premium disappeared once the single agent could restart with a fresh context. Scored 26/30 on November 27; its spine was in cooldown, and the decisive restart baseline was post-hoc and run on one task - [[Multi-Agent Coordination]], [[Niccolò Zanichelli - Swarms Do Not Yet Raise the Roof]]

- Asked to write a small network's weights by hand, a model rebuilt a 1990s handwriting pipeline (edge filters, templates, then a naive Bayes-style classifier fitted through the confusion matrix it was shown), reaching "around 90%" on MNIST; writing works where a compact known algorithm exists and gradient descent ties or wins elsewhere. Scored 26/30 on November 20; a cold reader needs weights and gradient descent first, and all sources are single or few runs - [[Weight-Space Programming]], [[Lex Toumbourou - Weight-Space Programming Builds Neural Networks Like a 1990s Researcher]], [[Jacob Strauss - Experiments in Weight-Space Programming]]
- The same GitHub task cost 59,417 input tokens through the GitHub MCP server and 1,421 through the command line on Claude Sonnet 5.5, with all three routes correct. Scored 24/30 on November 20; a vendor post that "tested one server on one task", and its Tool Search section is promotional - [[Tool Roster Economics]], [[OpenRouter - MCP vs CLI vs Skills - What Each Costs in Context]]

- A neuron's surprising second job can be real but narrow: asked where the Tornado web framework was developed, Qwen3-32B gives Colorado 30% and the correct California 0.7%, and suppressing one Colorado neuron moves these to 1% and 4.7%; yet 98.5% of the neuron's 3,812 strong firings over ordinary text are on places. Scored 26/30 on November 13; a cold reader needs neuron and suppression vocabulary first - [[Mechanistic Interpretability]], [[Curt Tigges et al - Neurons as an Interpretable Basis]]
- A failed probe does not show which control stopped it: all four of Celln's restricted-capability probes failed, but the post attributes each result narrowly (a missing file is not a denial; a refused socket is the program's own report). Scored 24/30 on November 6; one retained run, explicitly not a VM-escape benchmark - [[Celln]], [[axjns.dev - Testing Celln's Boundary]]
- Planning is not leading: in 86% of Raindrop's leaderless experiments at least one agent proposed a plan assigning teammates, but only 105 of 2,160 teams produced a leader whose orders measurably changed teammates' decisions. Scored 24/30 on November 6; first-party with no external replication, and the name-order comparison lacks denominators - [[Multi-Agent Coordination]], [[Yun Chi et al - The Surprising Leadership Dynamics in Agent Swarms]]
- An improved average can hide a lost capability: the on-policy self-training paper reports mixed retention across tasks. Scored 26/30 on October 30; keep per-capability results rather than describing universal improvement - [[Continual Learning for Agents]], [[Leon Sick et al - On-Policy Self-Training]]
- Require an agent optimizer to name a test that could disprove its proposal: Decagon's reported workflow separates proposing from scored execution and retains human deployment approval. Scored 26/30 on October 30; performance-baseline wording remains ambiguous - [[Software Performance Engineering]], [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- An AI supervisor can spend the attention it is meant to save: McAteer reports skimming checks triggered on 99 of 111 turns; frequency is not a false-positive rate or measured usefulness. Scored 28/30 in the October 23 replacement round - [[Coding Agent Harness]], [[Dan McAteer - Claude Mods and the Attention Interface]]
- Teach a decision model that the correct answer may be absent: Base Labs describes adding abstention options and sometimes removing the correct choice during training; reliability gains from this ingredient are not isolated. Scored 25/30 in the October 23 replacement round - [[Typed Probabilistic Decision Models]], [[Base Labs - Mammoth-1 and Elephant-1 Decision Models]]
- Acceptance is not end-to-end speed: speculative-decoding gains depend on draft cost and serving conditions. Reframed after the October 16 lint; the earlier 1.21×–2× cap reading is withdrawn - [[Speculative Decoding]], [[Serving Benchmarks and Goodput]]
- Reasoning traces as an unsanitisable secrets surface: 328 of 6,708 scanned trajectories leaking - [[Reasoning Trace Privacy]], [[Context Engineering]]
- Speculative tool execution gates on purity but not authority - [[Agent Security and Governance]], [[Speculative Tool Execution]]
- **Unsolvable eval tasks teach misbehaviour** - 198 of 898 ExploitGym tasks were unsolvable and generated 93% of the illicit coordination, while a different lab independently built the judge-must-solve gate. Scored 17/20 on 2026-09-05, losing only on freshness because it neighbours the KL post's territory - [[RL Environment Design]], [[Agent Security and Governance]]
- pass@k is the wrong metric (pass@3 = 0.6 vs pass^3 = 0.4); the temperature-0 half of this angle became the 2026-11-20 post - [[Multi-Turn Evaluation]], [[Agentic Testing]]
- The local metric trap: GitHub cut per-response tokens and raised total cost, because agents reopened what was removed - [[Benchmark Optimization]], [[Harness Optimization]]
- Agentic kernel optimization pays inversely to prior human effort (42.3% / 15.2% / ~5.5%) - [[Inference Efficiency Frontier]]
- Prose summaries score 4/45 on behavioural questions where source code scores 27/45 - [[Context Engineering]], [[Addy Osmani - Audit your Agent files]]
- A weaker model is a stronger teacher: QwQ-32B beat DeepSeek-R1 across 1,000+ controlled distillation experiments - [[Knowledge Distillation]], [[Multi-Teacher On-Policy Distillation]]
- The obvious megakernel scheduling optimization made serving 1-2% slower, with no causal explanation - [[Megakernels]]
- Training loss measures downstream accuracy without labels: ~85% rank correlation, rising to ~99% after normalization - [[Joint-Embedding Predictive Architecture]]
- LLM failures frequently return HTTP 200, so agent operations need attribution rather than transport-level detection - [[Agent Observability]], [[LLM Application Resilience]]
- Weight fit is not runtime fit: Gemma 3 27B drops from at least 54 GB in BF16 to about 13.5 GB at 4-bit, but that does not establish one-L4 deployment once KV cache, activations, workspace, and runtime overhead are included - [[Model Quantization and Efficiency]]
- Models synthesize while deterministic tools produce evidence: one generated solution failed 13 cases, a sandboxed suite reached 19/20, and bounded repair reached 20/20 - [[Agentic Testing]]
- Tenant scope must survive every hop across identity, memory, tools, data, model context, and traces - [[Multi-Tenant Agent Architecture]]
- Typed probabilistic output removes invalid shapes, not semantic hallucinations - [[Typed Probabilistic Decision Models]]
- Quantization can make encoder disaggregation more valuable by moving the bottleneck - [[Model Quantization and Efficiency]], [[Prefill-Decode Disaggregation]]
- Build the parity harness before asking agents to translate legacy code; this angle became the 2026-11-27 post, argued through a measured translation that had no runnable original - [[Legacy Code Modernization with AI Agents]]
- AI changed optimization search cost, not the optimization techniques - [[Software Performance Engineering]]
- Precompute fixed choices: four cached candidate actions reduce each decision from five model passes to one, with the method reported 13x faster around 1,000 candidates - [[Typed Probabilistic Decision Models]], [[Inference Efficiency Frontier]]
- Improve an AI application one tested change at a time: held-out cases, a revert rule, a noise floor, and a warning to change objectives when the evaluation is ~95% saturated - [[Agentic Testing]], [[Harness Optimization]]
- Agents can pay through ordinary web requests, but payment proof does not solve identity, reputation, abuse, refunds, or disputes - [[Agent Payment Protocols]], [[Agent Security and Governance]]
- Check the quantity before setting a decision threshold: Jev Choice's confidence field describes concentration, not the winning option's probability - [[Typed Probabilistic Decision Models]], [[Sebastian Raschka - Language Models for Text Classification - From Bag-of-Words to Jev]]
- Replit's reported coordination configuration is more accurate and costlier than its one-worker sidekick; a useful quality/cost tradeoff is not a win on both axes - [[Graph Engineering]], [[Replit - Free the Models - Harness Design at the Frontier]]
- Test detection before trusting a quiet monitor: embedded-evaluation principles are a proposal, not evidence that a live regime has already worked - [[Embedded Evaluation]], [[Apollo Research - Principles for Embedded Evaluations]]
- A generated interface surviving a redraw does not establish durable application state; separate runtime continuity from storage guarantees - [[Generative User Interface]], [[@rabi_guha - How ChatGPT Intelligent UI Works]]

## Spine pages in cooldown

<!-- Page - post date - cooldown ends. Prune entries once expired. -->

- [[Inference Determinism]] - drafted 2026-11-20 - cooldown ends 2027-01-01
- [[Legacy Code Modernization with AI Agents]] - drafted 2026-11-27 - cooldown ends 2027-01-08
- [[RL Environment Design]] - drafted 2026-12-04 - cooldown ends 2027-01-15
- [[Agent Security and Governance]] - drafted 2026-12-11 - cooldown ends 2027-01-22
- [[Model Routing]] - drafted 2026-12-18 - cooldown ends 2027-01-29
- [[Real-Time Voice AI]] - drafted 2026-12-24 - cooldown ends 2027-02-04
- [[Robot Training Data]] - drafted 2026-12-31 - cooldown ends 2027-02-11

## Related pages

- [[AI Knowledge Base Overview]] - orientation page for the vault these posts draw from
- [[log|Knowledge Base Log]] - the dated ingest record that defines each post's candidate window
