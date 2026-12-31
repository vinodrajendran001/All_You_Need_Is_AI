---
type: concept
created: 2026-05-08
updated: 2026-12-31
tags:
  - concept
  - wiki
  - llm
source_ids:
  - src-2026-05-08-karpathy-llm-wiki
  - src-2026-09-02-meta-organizational-second-brain
  - src-2026-10-09-dickson-agent-stack-optimization
  - src-2026-10-29-decagon-autoresearch-inference
  - src-2026-11-04-axjns-agents-share-work
  - src-2026-11-04-axjns-synthetic-membrane-paper
  - src-2026-11-04-bytebytego-netflix-performance-agents
  - src-2026-12-02-arjun-kumar-bitter-lesson-agent-memory
  - src-2026-12-22-alphasignal-acumen-skills
status: active
---

# Persistent Wiki

## Definition

A persistent wiki is an interlinked markdown layer that the LLM updates over time so that synthesis, cross-references, and contradictions accumulate instead of being recomputed from raw sources for every question.

## Why it matters

It changes the value of the system from "good retrieval at query time" to "continuously improving compiled knowledge." The wiki becomes the durable working memory of the vault.

## Current synthesis

- The wiki sits between raw sources and downstream questions.
- Each ingest should strengthen or revise existing pages instead of producing isolated summaries.
- Good query answers can become durable pages, which means exploration compounds too.
- Maintenance cost stays low because the LLM can update many related files in one pass.

## What belongs in the wiki, and what stays in retrieval

This page has assumed the wiki is the right home for synthesis without saying what should *not* live there.
[[Meta - An Organizational Second Brain]] supplies a criterion from a production deployment: **split wiki from
retrieval by information density and expected usage frequency.** Dense material that is needed often becomes a
curated file the agent reads directly; sparse or rarely needed material stays in a retrieval corpus. That is a
resource-allocation rule rather than an architectural preference, and it makes the boundary decidable per topic
instead of per system.

The same source gives the wiki-as-context approach its first reported magnitude. Routing an agent through gateway
files and indexes rather than loading a fixed context — **progressive disclosure** — cut tokens per turn by
roughly **80%**. A curated wiki is not only better organised than a corpus; at that ratio it is materially
cheaper to consult.

It also shifts who the wiki is for. In that deployment the primary reader is an agent, and the file structure is
shaped by what an agent needs to traverse: gateway files that orient before descending, taxonomy files that fix
vocabulary, position files that each answer one question. This vault's pages are still shaped for a human reader
who happens to be assisted by a model. Whether those two audiences want the same page granularity is now an open
question with evidence on one side.

The convergence is worth noting for what it is: an independent team, a different domain, no shared code, and the
same shape. See [[Institutional Knowledge Agents]].

## A wiki can feed future procedures as well as future answers

[[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]] describes WikiSkill
as an intermediate store between raw execution traces and executable skills. Successes, failures,
and rejected fixes become structured experience for later skill optimization instead of
remaining scattered across runs.

That is a different output path from this vault's source-to-answer loop: **trace to evidence
wiki to proposed skill to evaluation**. The shared principle is retaining provenance and failed
attempts so that compression does not leave only an apparently successful procedure.

The proposal does not establish that every stored explanation is right, or that merely keeping
a wiki improves performance. The clipping reports no isolated WikiSkill gain. A practical
extension would retain model/task versions, the observations behind an edit, and its acceptance
or rejection evidence; these are maintenance implications, not a measured result or a claim that
this vault already executes that optimization loop.

## Experimental memory needs conditions, failed attempts, and contradictory outcomes

[[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]] describes
shared versioned Markdown and structured records as memory for later inference-optimization
campaigns. The record retains unsuccessful trials, recipes, measurements, and model, hardware,
workload, and engine conditions rather than only a winning setting.

This makes contradiction useful: a change can help one endpoint and hurt another without
either result being discarded. The wiki should retain the conditions under which each claim
held, while the experiment record keeps both the original campaign reference and the evolving
working baseline. That extends the earlier trace-to-skill proposal into a trace-to-next-
experiment path.

The source does not isolate a causal gain from the wiki itself. Durable notes can preserve
bad interpretations as effectively as good ones; their value depends on attached measurements
and acceptance evidence, not merely on agents sharing a Markdown directory.

## A shared record for several agents adds lineage, retraction, and dependent-report rules

[[axjns.dev - Agents Need Somewhere to Share Their Work]] and
[[axjns.dev - The Synthetic Membrane - A Coordination Layer for Multi-Agent AI Systems]] propose a
shared, persistent record for agent teams. Several of its rules restate this vault's own conventions,
and one names a risk the vault does not yet check.

- **Lineage.** "A summary points back to its source." This is the vault's rule that every source page
  points to its raw capture and every claim stays tied to a source page.
- **Retraction stays visible.** "A retracted claim stays identifiable as retracted." The paper's record
  is append-only: "Corrections append a superseding or retracting record; ordinary queries should make
  the current status clear." That matches this vault's rule to preserve contradictions and record what
  changed instead of erasing older claims.
- **Repetition is not corroboration.** "Repeated summaries of the same source are dependent reports,
  not independent corroboration." A wiki multiplies restatements by design: one source feeds a summary,
  several concept pages and possibly a synthesis. A claim that appears on five pages may still rest on
  one source. The `source_ids` field records which sources stand behind a page, not how many
  independent sources support a given sentence.
- **Restricted views.** The paper's communications agent receives "a restricted summary suitable for
  its role". This vault has one reader class, but an agent-facing wiki like Meta's would need per-reader
  scope.

The two pieces differ from this vault in one structural way. Their record also coordinates action:
claims on tasks, leases and approvals. A persistent wiki records knowledge, and nothing in it should be
read as granting authority to act. [[Multi-Agent Coordination]] covers the action side. Both pieces are
proposals, the paper with an unrun evaluation plan, so none of these rules has measured support here.

## A production team chose plain Markdown in Git over a vector store

[[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]] reports that Netflix's
performance agents get persistence from a Pattern Catalog: a Git repository of plain Markdown files,
with no vector database or complex knowledge store, an idea the account says was borrowed from the
"LLM-wiki" concept popularized by Andrej Karpathy. Its four stated principles map onto this page: one
centralized source of truth so teams do not debug the same issue twice, entries that work unchanged
across offline profiling, pull-request checks, and local tools, a format a script can inject into an
LLM's system prompt, and contents that developers can review, diff, and trace through Git history.

The account says the format "scales well to 100s of detailed performance rules without the need for
complex search infrastructure". That is a capability claim, not a reported catalog size, and the
account relays a conference talk without measuring the catalog's effect. Its useful addition is the
reader: here the wiki is consumed by CI tooling and injected into prompts, not only queried by people.

## A model-written wiki did not help the strongest models on one benchmark

[[Arjun Kumar - The Bitter Lesson for Agent Memory]] tests a version of this page's premise: an
agent that, after each task, writes and links wiki pages citing the events they came from, and reads
them on the next task. On a 40-episode SQL benchmark the wiki added **+0.227** mean reward for
Sonnet 5.5 but **-0.011** for Opus 5.5 and **-0.004** for GPT-6.1 Terra, relative to letting the
model search its raw event log alone. The authors conclude that "stronger models reconstruct what
they need better from the raw event log", and in their worked example Sonnet's notes had not
recorded the post-migration column it needed.

Two limits keep this from settling the question for this vault. The wiki there was written by a
companion reflection agent for the task agent's own next task, not curated for human readers, and
the raw log was always available underneath; this vault keeps raw captures too. The post itself
proposes retaining summaries as an index into the log rather than discarding them. The result is
first-party and on one suite.

## A test of structured notes against the transcripts they came from

The earlier WikiSkill description did not isolate the contribution of a wiki. [[Alpha Signal - Acumen Turns Coding Agents Into Skill Writers]] reports a direct
comparison during skill revision on one Python package. With Fable as the writer, held-out exact
match went from 93% without notes to 91% with them; with Astra it went from 62% to 58%. The notes
cost about $32 and $11 extra per optimization run, respectively.

The authors report no statistically significant improvement. The lower point estimates do not
establish harm either. All splits reused the same workflows, and the reviser could already inspect
their traces. The experiment leaves open whether structured memory helps when the raw history spans
many unrelated tasks.

## Open questions

- When should a new idea extend an existing concept page versus creating a fresh one?
- What review cadence keeps the wiki coherent as the number of sources grows?
- A claim restated across many pages can look better supported than it is. Should pages mark when a
  sentence rests on a single source, and could a lint pass detect repetition that reads as
  corroboration?

## Related pages

- [[axjns.dev - Agents Need Somewhere to Share Their Work]]
- [[axjns.dev - The Synthetic Membrane - A Coordination Layer for Multi-Agent AI Systems]]
- [[Multi-Agent Coordination]]
- [[Agent Memory]]
- [[Pavi Dhiman and Cyrus Asgari - Building an Inference Stack That Improves Itself]]
- [[Decagon]]
- [[Automated AI Research]]
- [[Loop Engineering]]
- [[Ben Dickson - How AI Agents Are Learning to Optimize Their Own Stack]]
- [[Agent Skill]]
- [[Harness Optimization]]
- [[Andrej Karpathy - LLM Wiki]]
- [[AI Knowledge Base Overview]]
- [[Schema-Driven Knowledge Base]]
- [[Ingest Query Lint Loop]]
- [[Index and Log]]
- [[Obsidian]]
- [[Institutional Knowledge Agents]]
- [[Meta - An Organizational Second Brain]]
- [[Meta]]
- [[Retrieval-Augmented Generation]]
- [[Context Engineering]]
- [[ByteByteGo - How Netflix Uses AI Agents for Performance Engineering]]
- [[Arjun Kumar - The Bitter Lesson for Agent Memory]]
- [[Alpha Signal - Acumen Turns Coding Agents Into Skill Writers]]
