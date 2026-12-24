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
     run reads `covers_through` from the newest non-superseded ready or published post.
     `pages_used` lists every wiki page the post's claims are traceable to — it is both the
     fact-check basis and the anti-repeat record. The first entry is the spine page, which enters
     a 6-week cooldown; every combined article's source summary is listed too. Posts deliberately declare no `source_ids`: attribution lives in
     `pages_used` and `## Attribution`, so posts never enter source-ID parity or traceability checks.
     `topics` is 2-4 short lowercase phrases used for dedupe against the archive.
     `platforms` records which variants this file carries; both are drafted in the same run.
     `status`: draft -> ready -> published. A draft needs both text variants and a verified
     original PNG under `## Post image` before it can be ready. Remove all drafting comments.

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

     Voice: tell one funny, timely story in my own words. Start with a situation a stranger
     recognizes, then show the surprising engineering decision hiding inside it.
     - Do not name the author, byline, or publication in the body. Name a product, model, or
       method only when the reader needs it to follow the idea.
     - The source links at the end of the body carry attribution.

     Multi-article synthesis (user preference, 2026-12-18): combine two to four articles into ONE
     interpreted thesis. At least two come from the window; at most one earlier vault source may
     add contrast or history. Each article plays a named role (evidence, contrasting result,
     mechanism, limitation, or practical case) and gets its own setup. Drop any article that does
     not change the argument. Keep every number with its own article's conditions; never merge
     metrics across articles or imply one article confirms another unless the vault records it.

     Author lens (2026-12-24): use `## Author lens` in [[Post Archive]] as background, never as
     public copy. Show expertise through a concrete choice about inference, routing, scheduling,
     evaluation or deployment under a real constraint. No employers, career anecdotes or personal
     benchmark results. Never bend evidence to fit the lens; say what does not carry over.

     Reader promise: a smart reader outside the topic must understand the post without opening the
     link, reading the source notes, or already knowing the products and acronyms.

     Anatomy:
     1. Hook          - 1-2 lines. Make the surprise funny in plain language. An obviously
                        exaggerated metaphor or imagined scene is fine. Never inflate a result,
                        fabricate an incident, or rely on a later disclaimer to make it honest.
     2. Situation     - ground the joke immediately. What actually happened, and why now?
     3. Evidence      - weave in what each article tested or argued, with conditions intact.
                        Follow the story, not the order of the reading list.
     4. The connection- what I think the articles mean together (agreement, tension or gap).
     5. Mechanism     - why the pattern holds, or why the results differ. Use "because", not just a
                        sequence of facts.
     6. Limitations   - where each piece of evidence stops and what the combination does not prove.
     7. Lens          - what fails under a latency, memory or compute limit? What would I
                        measure before making the trade-off? Give the reader a reason to care.
     8. Takeaway      - bring back the opening joke with a realistic action. For instance,
                        if a fast assistant beats its user to the word "wait", I'd time how
                        long the user still has to cancel, not just how fast the app responds.
     9. Opinion       - when the vault supports it, unlabelled ("And I'd like to see..."): one or
                        two concrete suggestions for what
                        could be done further, better, or improved, such as a missing test, an
                        independent replication, a gap between claim and evidence, or a combination
                        of the articles' approaches. Ground it in `## Takeaway and opinion basis`;
                        omit it rather than invent one.
    10. Question      - one specific, easy-to-answer question after the payoff.
    11. Source links  - last lines: "Sources:" then one URL per article, in the order discussed.

     Honest first person: "I" is for interpretation, opinion and what I'd do next. Never imply
     I ran the experiments. Any fact inside an opinion must still trace to `pages_used`.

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

     Humour: let the same absurd situation carry the hook, the insight and the comic. Aim the
     joke at the mismatch between what a system optimizes and what a person wants. The copy must
     still be funny and useful without the picture. Don't explain the punchline.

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

        Give the joke a short turn that also conveys my practical judgment, then the primary
        article's link. No author or publication names, personal credentials or results.

     B) Thread - 6 to 8 posts, each <= 280 characters, numbered, each with its own count.
        Post 1 is the hook and must stand alone, because most readers see only that one. It
        can exaggerate the same obvious joke, never a fact. It must make sense without the image.
        Post 2 supplies the missing context. Middle posts take one article each, then one post
        connects them into the thesis and one carries the author-lens reading. Posts must
        connect logically rather than read as independent fact cards. A post near the end carries
        the caveats, which never get cut for length. Bring the joke back to a realistic takeaway and, if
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

## Post image

<!-- Media attachment for LinkedIn and the X standalone or first thread post. Do not paste this
     section into either body or count it as post text. Replace both placeholders below.

     Start with the practical takeaway in one sentence. Turn it into an action and consequence
     a reader can understand without the prose. Use one panel or a two-panel setup and payoff.
     Make the hero's power part of the joke, not a decorative pose or a caption reciting the lesson.

     Original black-and-white vintage superhero comic, like early Spider-Man inking: bold black
     shapes, white highlights, halftone dots, cross-hatching, foreshortening and expressive faces.
     Short hand-lettered balloons, readable on a phone. No colour, logos or copied panels.
     Prefer Marvel characters when authorized and relevant; otherwise use an original design
     based on a public-domain hero or a new character.

     Style reference only (templates/social-post-comic-example.png): a message races toward
     the wrong Alex. Norse Thor hits UNDO with his hammer. The visual payoff shows why fast
     actions need a chance to cancel. Draw a fresh scene for every post.

     Save a real 1200 x 1200 PNG in wiki/posts/images/ with the draft's date and title as its stem.
     If needed, draw a bespoke SVG locally and render it to PNG. The alt text below describes
     the action and includes any dialogue. Supply it as the platform alt text. A prompt alone
     is not a deliverable. If the image is missing or unreadable, leave status: draft. -->

![{{comic_alt_text}}](<images/{{post_stem}}.png>)

## Hook variants

<!-- Three scroll-stopping openings aimed at ALL LinkedIn readers, not just specialists, in
     different registers: a comic exaggeration, a dry observation and a surprising factual
     contrast. All need an honest payoff. Note the real point behind the winning joke.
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
     topic. For each, record the lead's verified publication/release date (or unknown), why it
     matters now, and how the visual joke demonstrates the takeaway. Prefer qualifying developments from the last seven days,
     not recent recaptures. Otherwise choose the freshest supported angle without news framing. -->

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
     - A non-specialist gets the joke. The ending turns it into a grounded decision, not hype.
     - The post reads as the writer's own explanation, not a list of who said what.
     - No author, byline, or publication is named in either body; each body ends with the links.
     - No article is a passenger: removing any one of them would weaken the thesis.
     - A reader can name the constraint, trade-off and next check without seeing my resume.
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
     - No career details or personal benchmark claims in either variant, the artwork or its alt text.
     - Verify any freshness claim against the actual event date. Any exaggeration clearly belongs
       to the joke, never to a fact. The body pays off the hook without having to retract it.
     - Comic-only check: hide the prose and view the PNG at phone width. Record the lesson the
       action conveys. If it differs from the closing advice or only conveys the topic, redraw.
       Check black-and-white contrast, legible dialogue, accurate alt text and implied claims.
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

<!-- LinkedIn: at most 3, specific over generic. Prefer #ContextEngineering or #SpeculativeDecoding
     over #AI / #Innovation / #Tech.
     X: 0-1, usually none. -->

## Related pages
