---
type: social-post
created:
updated:
tags:
  - post
platforms:
  - linkedin
  - x
pages_used: []
topics: []
covers_from:
covers_through:
status: draft
---

# {{post_title}}

<!-- One thesis per file, built from two to four articles, written for two platforms. Filename convention: `YYYY-MM-DD Post Slug.md`,
     dated by the day the post is drafted.
     `covers_from` / `covers_through` are the ingest window this post was selected from; the next
     run reads `covers_through` from the newest post to find its own window start.
     `pages_used` lists every wiki page the post's claims are traceable to — it is both the
     fact-check basis and the anti-repeat record. The first entry is the spine page, which enters
     a 6-week cooldown; every combined article's source summary is listed too. Posts deliberately declare no `source_ids`: attribution lives in
     `pages_used` and `## Attribution`, so posts never enter source-ID parity or traceability checks.
     `topics` is 2-4 short lowercase phrases used for dedupe against the archive.
     `platforms` records which variants this file carries; both are drafted in the same run.
     `status`: draft -> ready -> published.

     Source exclusion: do not select or support a post with ByteByteGo material, including
     evidence inherited through mixed-source wiki pages or roundups. Read and cite eligible
     non-ByteByteGo evidence directly. Preserve historical posts and wiki sources.
     For a replacement, reuse and rescan the rejected draft's window, then mark the old file
     superseded and remove it from the archive's active topics and cooldown.

     Both variants must survive the same `## Reader check` and `## Fact check`. The X version is
     not a truncation of the LinkedIn version — it is the same complete idea re-argued for a faster
     room. If a claim has to be dropped to fit, drop the claim; never drop the context or caveat
     that makes a remaining claim understandable and honest. -->

## LinkedIn post

<!-- Paste-ready text. Nothing above or below it should need editing before it goes live.

     Voice (user preference, 2026-12-04): this is MY reading of the articles, explained to readers
     in my own words, as "here is what I read and how I understand it". It is not a report of who
     said what.
     - Do not name the author, byline, or publication in the body. Say "one article", "a second
       write-up", "the paper", "the team". Name a product, model, or method only when the reader
       needs it to follow the idea.
     - The source links at the end of the body carry attribution.

     Multi-article synthesis (user preference, 2026-12-18): combine two to four articles into ONE
     interpreted thesis. At least two come from the window; at most one earlier vault source may
     add contrast or history. Each article plays a named role (evidence, contrasting result,
     mechanism, limitation, or practical case) and gets its own setup. Drop any article that does
     not change the argument. Keep every number with its own article's conditions; never merge
     metrics across articles or imply one article confirms another unless the vault records it.

     Author lens (user preference, 2026-12-18): read the articles as the owner, whose experience is
     recorded under `## Author lens` in [[Post Archive]]: production LLM inference, request routing,
     GPU co-scheduling, Kubernetes model serving, compute efficiency, and on-device or automotive
     systems under tight latency and hardware limits. Include an unlabelled lens passage on what
     the combined articles change for someone running models under those constraints. The owner's
     results may appear only as recorded there (same numbers, conditions, scope), at most once,
     and only when they illuminate the articles. Never invent new experience or employer detail.
     Never bend an article to fit the lens; say plainly what does not carry over.

     Reader promise: a smart reader outside the topic must understand the post without opening the
     link, reading the source notes, or already knowing the products and acronyms.

     Anatomy:
     1. Hook          - 1-2 lines written to stop ANY scroller, technical or not: a curiosity gap,
                        a surprising contrast, a counterintuitive result, or a bold, plain-language
                        claim. Clickbait energy is welcome; clickbait dishonesty is not. The hook
                        must be true, traceable to `pages_used`, and fully paid off by the post.
                        It must not promise more than the evidence shows.
     2. Situation     - the real-world problem the articles circle, in plain language, and why I
                        read them together.
     3. The articles  - each article in turn: what it tested or argued, its key number with its
                        condition, and its role in the argument. One short paragraph each.
     4. The connection- my thesis: what the articles mean together (agreement, tension, pattern,
                        or shared gap). Mark interpretation as mine ("my reading is...").
     5. Mechanism     - why the pattern holds, or why the results differ. Use "because", not just a
                        sequence of facts.
     6. Limitations   - where each piece of evidence stops and what the combination does not prove.
     7. Lens passage  - the author lens: what this changes for someone serving, routing,
                        scheduling, evaluating, or deploying models under latency, GPU, or device
                        limits. At most one recorded result from the Author lens, when relevant.
     8. Takeaway      - a short unlabelled paragraph ("Before swapping models, I'd check...")
                        telling the reader what to do, measure, or reconsider.
     9. Opinion       - when the vault supports it, unlabelled ("And I'd like to see..."): one or
                        two concrete suggestions for what
                        could be done further, better, or improved, such as a missing test, an
                        independent replication, a gap between claim and evidence, or a combination
                        of the articles' approaches. Ground it in `## Takeaway and opinion basis`;
                        omit it rather than invent one.
    10. Question      - optional: one genuine question for the comments, after the opinion.
    11. Source links  - last lines: "Sources:" then one URL per article, in the order discussed.

     Honest first person: "I" is for reading, understanding, takeaway, opinion, and the owner's
     experience exactly as recorded in the Author lens. Never invent experiences, experiments,
     results, jobs, or anecdotes ("I ran this in production", "at my company we tried this").
     Opinion sentences add no new facts; any fact inside one must still trace to `pages_used` or
     the Author lens.

     Clarity rules:
     - Plain-language explanation comes before the technical name.
     - Expand every acronym on first use and explain what it does; if used only once, omit it.
     - Translate specialist metrics into reader meaning ("delay between generated tokens under
       100 ms"), rather than dropping labels such as ITL or SLO into the prose.
     - Every number travels with what was measured, under which condition, and why it matters.
     - Use explicit transitions: hook -> problem -> each article -> connection -> reason ->
       limitations -> lens passage -> takeaway -> opinion.

     Reach and format (user preference, 2026-12-18; earlier posts averaged ~100 impressions):
     - NO section labels anywhere in the public copy: never "My takeaway:", "My opinion:",
       "From where I sit:", "Article 1:". The post reads as one continuous voice. The anatomy
       above is an order of ideas, not printed headings. "Sources:" and the links stay at the end.
     - No reading-log framing: never "I read this week", "three things I read"; present the
       ideas directly.
     - The hook fits in the first two lines (about 200 characters) shown before "see more".
     - One idea per paragraph, one to three short lines each, blank lines between.
     - End the prose with one specific, easy-to-answer question drawn from readers' experience.
       No engagement bait, no tagging strangers.
     - Every article gets enough setup to stand on its own; four articles is the ceiling, and
       two fully explained articles beat four skimmed ones.
     - The hook, title, and first paragraph must be understandable without domain vocabulary.

     Voice: hook first, clear always, technical third. Write like a curious practitioner sharing
     what they just understood with an intelligent colleague from another field. Fun should come
     from the hook, a precise analogy, or a sharp observation, never from cleverness that replaces
     explanation.

     Length: HARD LIMIT 3,000 characters for the whole LinkedIn post, including links and
     hashtags (LinkedIn's limit); aim for 2,000-2,900. Count it, do not estimate. Cut weaker
     detail before cutting context, mechanism, caveats, takeaway, or opinion.

     Banned: author or publication names in the body; "According to <name>" and "<name> argues"
     framing; emoji spam; "game changer", "mind-blowing", "the future is here", "let that sink
     in", "I'm excited to share"; hooks the post does not pay off; fake urgency; invented personal
     anecdotes or results; hustle-bait; and any claim not traceable to `pages_used`.

     Allowed and encouraged: curiosity-gap and contrast hooks, a question hook the post answers,
     dry humour, a mild contrarian framing when the vault supports it, admitting what is still
     unknown, and saying plainly what surprised me. -->

## X post

<!-- Same idea, different room. Give BOTH forms below and mark which one to ship.

     A) Standalone post - one self-contained post, <= 280 characters including the primary
        article's link.
        It must contain the situation, the core idea, and the practical meaning — not merely tease
        the thread. Use one number only when its condition also fits.
        Print the character count next to it. Count it, do not estimate.

        Write it in the same first-person explainer voice: my one-line reading of what the
        articles show together plus what to do about it, then the primary article's link. No author or
        publication names.

     B) Thread - 6 to 8 posts, each <= 280 characters, numbered, each with its own count.
        Post 1 is the hook and must stand alone, because most readers see only that one. It
        follows the same honest-curiosity rule as the LinkedIn hook.
        Post 2 supplies the missing context. Middle posts take one article each, then one post
        connects them into the thesis and one carries the author-lens reading. Posts must
        connect logically rather than read as independent fact cards. A post near the end carries
        the caveats, which never get cut for length. The closing post gives the takeaway and, if
        grounded, the opinion on what could be improved, without labels. Put the source links in the closing
        post(s), splitting across posts if needed to stay within 280 characters.

     Voice differences from LinkedIn: shorter sentences and no windup, but not less explanation.
     Put the plain-language meaning before specialist vocabulary. Do not assume acronyms such as
     GRPO, EPD, ITL, SLO, or TTFT are known. Hashtags: 0-1, or none at all. No "a thread" preamble,
     no "1/n" if the platform already numbers posts, and no engagement bait.

     Same hard rules as LinkedIn: no claim outside `pages_used`, numbers verbatim, no author or
     publication names, every source link present in the thread, and anything the vault flags as
     uncertain or
     self-reported stays hedged. -->

**A) Standalone** (n chars):

**B) Thread:**

1.
2.
3.
4.
5.
6.

**Ship:**

## Hook variants

<!-- Three scroll-stopping openings aimed at ALL LinkedIn readers, not just specialists, in
     different registers, e.g. the curiosity gap, the surprising contrast or number, the
     myth-correction, or the plain-language bold claim. Each must be true and paid off by the post.
     Mark the recommended one and say in one line why a non-specialist would stop for it. Note if
     the X variant should lead with a different one; the platforms reward different hooks. -->

1.
2.
3.

**Recommended:**

## Why this topic

<!-- Why this angle beat the other candidates in the window. For each shortlisted angle, record
     the thesis, the two to four articles it combines with each article's role, and the scores on
     clarity / completeness / lens fit / surprise / concreteness / reach / freshness. Clarity,
     completeness, and lens fit are hard gates: each must score at least 4/5, regardless of total.
     Reject angles where one article does all the work or where the articles merely share a
     topic. -->

## Reader check

<!-- Blocking. Read ONLY the LinkedIn and X bodies, not these notes or the source pages.

     A reader unfamiliar with the topic must be able to answer, in one sentence each:
     1. What problem or situation is this about?
     2. What is the post's single thesis?
     3. What did each article contribute, and why do they belong together?
     4. Why does the pattern or result hold?
     5. What does the evidence not prove, or when can the idea fail?
     6. What does it mean for someone running models under latency, GPU, or device limits?
     7. What is the writer's takeaway for the reader?
     8. If the post gives an opinion, what does the writer think could be done further or better?

     Also verify:
     - The hook would make a non-specialist stop scrolling, and the post fully pays it off.
     - The post reads as the writer's own explanation, not a list of who said what.
     - No author, byline, or publication is named in either body; each body ends with the links.
     - No article is a passenger: removing any one of them would weaken the thesis.
     - The lens passage interprets the articles; it does not change their findings.
     - No section labels ("My takeaway:", "My opinion:", "From where I sit:", "Article 1:") appear;
       no "I read this week" framing; the hook fits in the first two lines; the LinkedIn post is
       at most 3,000 characters.
     - No unexplained acronym, product name, benchmark name, or specialist metric remains.
     - Every paragraph connects to the one before it; no fact appears merely because it is striking.
     - The final paragraph completes the argument before the engagement question.
     - A cold reader can retell the post accurately without opening a source.

     If any answer is missing, rewrite the public post. Do not merely document the gap here. -->

## Fact check

<!-- Blocking, and it covers BOTH variants. The post is not `ready` until this is complete.
     - Every factual sentence traced to a page in `pages_used`.
     - Every number matches the vault verbatim, including units and conditions.
     - Every source link in each body matches its summary's `source_url`, and neither body names
       an author or publication.
     - Each number stays with its own article's metric, hardware, and conditions; no cross-article
       merging, and no "confirms" unless the vault records the agreement.
     - Any experience statement matches the `## Author lens` in [[Post Archive]] verbatim in
       numbers, conditions, and scope, appears at most once, and adds no new employer detail.
     - The hook is literally true and is paid off by the body; no hook overpromises.
     - Opinion and takeaway sentences add no new facts, contain no invented experience, and match
       `## Takeaway and opinion basis`.
     - Source exclusion check: no ByteByteGo topic, example, attribution, or inherited
       factual support. Mixed-source pages require claim-level non-ByteByteGo provenance.
     - Anything the vault flags as uncertain, self-reported, unablated, or contradicted is hedged
       in the post itself, not just noted here.
     - Compression check: confirm the X variant did not drop a qualifier that changes a claim's
       truth value. Shortening is where honest claims quietly become false ones.
     - Comprehension check: confirm shortening did not remove the setup, mechanism, or conclusion
       that lets a reader understand why the remaining fact matters.
     - Unverifiable claims are cut, not softened. Record what was cut and why. -->

## Takeaway and opinion basis

<!-- For the record, not for publishing. For the takeaway, the lens passage, the
     cross-article thesis, and each opinion suggestion, name the vault evidence it rests on: a Tensions bullet, open question, limitation, missing
     ablation or replication, or cross-source observation, with its [[page]]. If an opinion has no
     basis here, delete it from the post. -->

## Attribution

<!-- Kept for traceability; NOT named in the post bodies. One line per combined article: its role,
     original author, and link, taken from the source summary's `source_author` / `source_url`.
     Each post body ends with the same links. -->

## Hashtags

<!-- LinkedIn: 3-5, specific over generic. Prefer #ContextEngineering or #SpeculativeDecoding
     over #AI / #Innovation / #Tech.
     X: 0-1, usually none. -->

## Related pages
