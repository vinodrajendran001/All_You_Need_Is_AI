# Workspace Knowledge Base Schema

This workspace contains a persistent Obsidian-friendly knowledge base rooted at `knowledge-base/`.
Treat it as an LLM-maintained wiki for AI, LLMs, agents, and adjacent topics.

## Non-negotiable rules

- Keep all knowledge-base artifacts inside `knowledge-base/` and this root `CLAUDE.md`.
- Treat files in `knowledge-base/raw/sources/` as immutable after capture unless a user explicitly asks to correct metadata or replace a bad capture.
- On every ingest, update the raw source capture if needed, the source summary page, all materially affected concept/entity/overview/synthesis pages, `knowledge-base/wiki/index.md`, and `knowledge-base/wiki/log.md`.
- Use Obsidian wikilinks for vault-internal references.
- Prefer updating existing pages over creating near-duplicate notes.
- Preserve contradictions and uncertainty; do not erase older claims without recording what changed.
- Keep source-backed facts tied to a source page or raw capture.
- Do not modify unrelated workspace content unless the task explicitly requires it.

## Directory map

- `knowledge-base/raw/inbox/` - drop zone for newly collected sources before formal ingest
- `knowledge-base/raw/sources/` - immutable captured source notes
- `knowledge-base/raw/assets/` - locally stored attachments referenced by raw sources
- `knowledge-base/wiki/index.md` - content-oriented catalog; read this first during queries
- `knowledge-base/wiki/log.md` - append-only chronological record of ingests, queries, and lint passes
- `knowledge-base/wiki/overviews/` - high-level orientation pages
- `knowledge-base/wiki/sources/` - one wiki page per ingested source
- `knowledge-base/wiki/concepts/` - durable concept pages maintained across sources
- `knowledge-base/wiki/entities/` - people, orgs, tools, models, datasets, and other named things
- `knowledge-base/wiki/syntheses/` - multi-source theses, comparisons, and durable analyses
- `knowledge-base/wiki/queries/` - filed answers worth keeping beyond chat
- `knowledge-base/wiki/posts/` - LinkedIn and X post drafts derived from the vault, plus the post archive
- `knowledge-base/wiki/posts/images/` - original comics attached to the drafts, not source evidence
- `knowledge-base/wiki/lint/` - wiki health-check reports
- `knowledge-base/templates/` - templates for all recurring page types

## Naming conventions

- Raw source captures: `YYYY-MM-DD Author - Title.md`
- Source summary pages: `Author - Title.md` when disambiguation helps, otherwise `Title.md`
- Concept pages: singular noun phrase, e.g. `Persistent Wiki.md`
- Entity pages: canonical proper noun, e.g. `Andrej Karpathy.md`
- Query outputs: `YYYY-MM-DD Short Question.md`
- Post drafts: `YYYY-MM-DD Post Slug.md`, dated by the day the post is drafted
- Lint reports: `YYYY-MM-DD Lint Pass.md`

## Frontmatter schema

Use these common fields wherever they make sense:

```yaml
type:
created:
updated:
tags: []
source_ids: []
status: active
```

Type-specific expectations:

- `raw-source`: `source_id`, `title`, `author`, `url`, `captured`
- `source-summary`: `source_id`, `source_title`, `source_author`, `source_url`
- `entity`: `entity_kind`
- `query`: `question`
- `social-post`: `platforms`, `pages_used`, `topics`, `covers_from`, `covers_through`; `status` runs `draft` -> `ready` -> `published`
- `lint-report`: `scope`

## Workflows

### Ingest

1. Save the source under `knowledge-base/raw/sources/` if it is not already captured.
2. Read the raw source and the relevant pages surfaced by `knowledge-base/wiki/index.md`.
3. Create or update the source summary page in `knowledge-base/wiki/sources/`.
4. Update every affected concept, entity, overview, or synthesis page.
5. Update `knowledge-base/wiki/index.md`.
6. Append a new entry to `knowledge-base/wiki/log.md` using the exact heading format `## [YYYY-MM-DD] ingest | Title`.

### Query

1. Read `knowledge-base/wiki/index.md` first.
2. Follow links into the most relevant wiki pages before consulting raw sources.
3. Answer with citations to the source summary pages and raw captures when needed.
4. If the answer is durable, newly generated query pages may be filed under `knowledge-base/wiki/queries/`, which is local-only and ignored by Git.
5. Do not add local-only query pages, their titles, or their contents to tracked index, log, overview, concept, entity, or synthesis pages unless the user explicitly asks to publish them.
6. Existing tracked query pages may remain indexed and maintained normally.

### Post

Weekly LinkedIn and X posts drafted from the most recent ingests. One thesis per run, built by combining
**two to four articles** and read through the owner's professional lens, written for both platforms in the
**same file**, with one original black-and-white superhero comic for both platforms. Nothing is published automatically.
Recompute the window and check for repeat topics on every run; never assume a fixed cadence or date.

**Editorial source exclusion (user preference, 2026-10-23):** Do not use ByteByteGo for Post
topic selection, examples, factual support, or attribution. Check source authors, publishers,
URLs, and underlying citations, not just page titles. A mixed-source concept is eligible only
for claims independently supported by a non-ByteByteGo source that is read and cited directly;
do not repackage ByteByteGo evidence through a concept page or another roundup. Apply this
filter to archived candidates too. This restriction is for Post only: preserve existing wiki
evidence, raw captures, and historical posts.

**Author lens (user, 2026-12-24):** Use the owner's experience as background only. Read
`## Author lens` in `knowledge-base/wiki/posts/Post Archive.md`: production LLM inference, AI
workload orchestration (request routing, GPU co-scheduling, Kubernetes model serving), compute
efficiency, and on-device or automotive systems with tight latency and hardware limits.
- **Show the judgment:** pick one real constraint, explain what breaks or who pays for the
  trade-off, then say what I'd measure or change before deploying. For example, if an assistant
  acts faster, how much time does a person still have to cancel? Weave this into the argument.
- **Keep the profile out of the copy and artwork:** no career history, employers, personal
  benchmarks, or claims of having tried the technique. Use "I'd test..." rather than "I tested...".
- **The lens interprets; it does not distort:** never bend an article's evidence to fit the
  owner's field. If an article is not about inference or deployment, say plainly what carries
  over and what does not.

**Multi-article synthesis (user, 2026-12-18):** A post combines two to four articles into one
interpreted thesis rather than retelling a single article.
- At least two articles come from the current window. At most one earlier vault source may be
  added as contrast or history, and it must be eligible under the source exclusion.
- Each article has an explicit role in the argument (evidence, contrasting result, mechanism,
  limitation, or practical case) and gets enough setup for a cold reader to follow it. An
  article that does not change the argument is dropped.
- The thesis is the owner's interpretation of what the articles mean together: an agreement, a
  tension, a pattern, or a gap none of them closes. Cross-article claims must be supported by the
  articles or the vault's recorded cross-source observations; mark interpretation as such.
- Preserve each article's own caveats. Combining sources must never merge different metrics,
  hardware, or conditions into one number or imply that one article confirms another unless
  the vault records that.

**Voice preference (user, 2026-12-24):** Make the reader laugh at a familiar situation, then
explain the engineering behind it in the owner's voice.
- **Hook and payoff:** a playful exaggeration, absurd analogy or imagined scene is welcome if
  obviously a joke even in isolation. Never exaggerate a number, finding or real event. Ground
  the joke promptly in what actually happened. Return to it near the end with a realistic
  takeaway. Each X opening must also work on its own, without a later correction.
- **First-person explainer:** write the body as "here is how I understand it", in the owner's
  words, for the reader.
- **No author names:** do not name the author, byline, or publication in the post bodies. The
  source links carry attribution, and every post body ends with them. Name a product, model, or
  method only when the reader needs it to follow the idea.
- **Ending:** end with the owner's takeaway for the reader and, when the vault supports one,
  the owner's opinion on what could be done further, better, or improved, written as natural
  prose (see the reach and format preference below).
- **Honest first person:** use it for interpretation, decisions and opinion, never invented
  experiences, experiments or results. Ground the opinion in the vault's tensions, open
  questions, limitations, or cross-source observations, and record that basis in the draft. If
  nothing supports an opinion, omit it rather than invent one.

**Reach and format preference (user, 2026-12-18):** Earlier posts averaged about 100 LinkedIn
impressions. Optimize for reach without promising a result.
- **No section labels in public copy:** the bodies read as one continuous post from the owner.
  Never print "My takeaway:", "My opinion:", "From where I sit:", "Article 1:", or similar
  headings. The takeaway, opinion, and lens passage are woven into first-person prose ("Before
  swapping models, I'd check..."). The closing "Sources:" line and links stay.
- **No reading-log framing:** never say "I read this week", "three things I read", or similar;
  present the ideas directly ("Put three recent findings side by side...").
- **The first two lines decide reach:** LinkedIn shows only about two lines before "see more".
  The hook must fit there (about 200 characters), stand alone, and create curiosity in plain
  words a non-specialist understands.
- **Four short LinkedIn paragraphs (2026-12-24):** open with one funny or curious line a
  stranger can picture. Show the problem with a surprising, concrete finding and its scope.
  Explain a solution and why it would help. Close with a decision or test I'd make as an
  engineer. Keep the same everyday example throughout. No labels. Links and hashtags are
  outside the four paragraphs. Carry the same flow into X within its own limits.
- **Hard length limit:** the whole LinkedIn post, including links and hashtags, must be at most
  **3,000 characters** (LinkedIn's limit). Count it; don't pad a short post to reach a target.
- **Invite comments honestly:** weave one specific, easy-to-answer question into the closing
  paragraph. No engagement bait ("comment YES", "agree?"), no tagging strangers.
- **Hashtags:** include 2-3 specific hashtags after the four LinkedIn paragraphs and before
  the source links. Include one relevant hashtag in the X standalone and once in the thread
  opener. Count them as part of the copy.

Earlier posts keep their original style.

1. **Orient.** Read `knowledge-base/wiki/posts/Post Archive.md` first: the posts table, the topics covered, and
   the spine pages still in cooldown.
2. **Compute the window.** For a normal run, `covers_from` is the `covers_through` date of the newest
   non-superseded `ready` or `published` post in the archive; if none exists, use 7 days before today.
   `covers_through` is today. Because the start is anchored to the last post rather than to a calendar week,
   skipped weeks are still covered on the next run. For an editorial replacement, reuse the rejected draft's
   original window and rescan it, including same-day ingests added since that draft. Do not advance the window
   merely because a draft was rejected.
3. **Collect what changed.** Take every `## [YYYY-MM-DD] ingest | Title` heading in `wiki/log.md` inside the window,
   then cross-check with `git log --since=<covers_from> --name-only -- knowledge-base/wiki` for pages that changed
   without a log entry. The log entries are the primary signal because they already record why each source mattered.
   For each potential lead, verify the publication or substantive release date in the capture.
   A recent clip, edit, repost or ingest does not make an old story new. Record unknown dates as unknown.
4. **Shortlist 3-5 multi-article angles and score each 1-5** on **clarity**, **completeness**, **lens fit**,
   **surprise**, **concreteness**, **reach**, and **freshness**. Each angle names its thesis and the two to four
   articles it combines, with each article's role. Clarity, completeness, and lens fit are hard gates: reject any
   angle scoring below 4 on any of them, even if it has the highest total. Lens fit asks whether the combined
   articles say something useful to someone who serves, routes, schedules, evaluates, or deploys models under
   real constraints. Prefer angles where the articles agree, collide, or leave the same gap. Reject a pile of
   loosely related summaries, an angle where only one article does the work, and "Company X released model Y".
   For each contender, name the practical takeaway and sketch how a visual joke could demonstrate it.
   If the same cartoon could accompany any AI post, rethink it. Among qualifying angles, prioritize
   a verified development from the last seven days,
   then the strongest combination of practical insight and humour. If none is that recent, use the
   freshest supported angle without implying it just happened. Never relax the two-in-window minimum;
   if it cannot be met, report the gap without advancing the window.
5. **Draft both variants** from `knowledge-base/templates/social-post.md` into `knowledge-base/wiki/posts/`, following
   the anatomy and voice rules in that template, the author lens, the multi-article rules, and the voice preference
   above. Open with the funny situation. Use the articles to explain the surprise, the mechanism and its
   limits as one story, not a procession of article summaries. Pay off the opening with the practical
   decision and, where grounded, an improvement, as unlabelled prose followed by the source links. The
   LinkedIn post must stay within 3,000 characters including links and hashtags; cut weaker detail rather than
   context, mechanism, or caveats. The X variant contains a complete standalone post
   (linking the primary article) and a connected 6-8 post thread whose closing posts carry every source link. Plain-language
   meaning comes before technical names, every acronym is expanded or removed, and every specialist metric is
   translated. Record the shortlist and scores under `## Why this topic` and the vault evidence behind the
   takeaway and opinion under `## Takeaway and opinion basis`.
6. **Draw the takeaway.** Start from the closing advice, not just the hook. In one or two panels,
   show the choice and its consequence. Make the hero's power or limitation deliver the joke.
   Use the look of a vintage American superhero comic: black ink on white, bold shadows, halftone
   dots, cross-hatching, dramatic action and short, hand-lettered speech balloons. No colour.
   Prefer Marvel heroes where authorized and relevant. Otherwise draw an original interpretation
   of a mythic hero such as Norse Thor, or invent a hero. Do not copy published panels or costumes.
   Create a new **1200 x 1200 PNG** in `wiki/posts/images/` with the Markdown file's exact stem.
   Generate locally or draw an original SVG and render it to PNG (e.g. with librsvg and Cairo).
   A prompt or reused example is not a finished comic. Embed the PNG with descriptive alt text under
   `## Post image` after the X copy. Attach it to LinkedIn and the chosen X standalone or first thread
   post when sharing; the image markup and alt text are outside both copy counts.
7. **Run the reader check.** Read only the public LinkedIn and X bodies. A reader unfamiliar with the sources must
   be able to state: the problem, the single thesis, what each article contributed, why they belong together,
   why it happened, where it can fail, what it means for someone running models under real constraints, the
   writer's takeaway, and (if present) what the writer thinks could be improved. Check that the hook would make
   a non-specialist stop and that the post pays it off, that the post reads as the writer's own explanation, that no
   author or publication is named in the bodies, that LinkedIn has four unlabelled paragraphs,
   that a reader can repeat one new fact and one practical action, and that no unexplained
   term remains. If any answer is missing, rewrite the post;
   notes do not compensate for unclear public prose.
8. **Fact-check both variants and the comic before marking `ready`.** Trace every factual sentence to
   `pages_used`. Match each number verbatim with its own conditions and each link to its summary's
   `source_url`. Check that the public copy names no author or publication and includes no career details.
   The joke must be unmistakable and the payoff supported. Ground the opinion in
   `## Takeaway and opinion basis` without adding new facts. Preserve uncertainty, self-reporting, missing controls and
   contradictions in the copy. Check that X compression keeps the setup, mechanism, conclusion and every
   qualifier needed for accuracy. Cut unverifiable claims rather than softening them; record what was cut.
   View the PNG alone at phone width. State the lesson visible in the action and compare it with the
   post's takeaway. If only the topic, character or opening joke comes across, redraw it. Check
   legibility, alt text and any implied claims.
   If the image cannot be produced or verified, keep `draft`, explain the blocker and do not advance
   the archive window or cooldown.
9. **File.** Update the archive's posts table, topics covered, and cooldown list, then append a log entry using the
   heading format `## [YYYY-MM-DD] post | Title`. When replacing an unpublished draft, retain the old file
   as `draft` with a visible superseded notice and replacement link, move it to the archive's superseded
   list, and remove its active topic/cooldown entry. Preserve historical log entries. Refresh index and
   overview page totals for new Markdown pages only. Return links to the draft and the uploadable PNG.

Posts are derived output, not evidence: they declare no `source_id`s, they are never cited by concept, entity, or
synthesis pages, and they do not participate in source-ID parity or traceability checks. Attribution lives in
`pages_used`, the draft's `## Attribution` section (authors and URLs, kept for traceability), and the source
links at the end of each post body. Draw only on tracked pages — `wiki/queries/` is local-only
and must not reach a public post.

### Lint

1. Look for orphan pages, stale claims, contradictions, missing cross-links, thin summaries, and gaps worth researching.
2. Record findings in `knowledge-base/wiki/lint/`.
3. Fix what can be fixed immediately.
4. Update the index if new pages were created and append a log entry.

## Page expectations

- Source pages summarize a source, extract durable claims, list affected pages, and point back to the raw capture.
- Concept pages synthesize across sources; they should not simply restate one source.
- Entity pages explain why the named thing matters to this vault.
- Overview pages orient the reader quickly and link outward to the most important pages.
- Post pages are derived public-facing output; they cite the vault but the vault never cites them.
- Every substantive wiki page should end with a `## Related pages` section.

## Current focus

The current domain is AI, especially LLMs, agents, tooling, and learning workflows. Existing notes elsewhere in the workspace are background material, but this knowledge base should stay self-consistent and maintain its own index, log, and page graph.
