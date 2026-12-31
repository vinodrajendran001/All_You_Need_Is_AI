---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-30-naivefoal-excited-to-be-unemployed
source_title: "Why is everyone excited to be unemployed?"
source_author: "naivefoal"
source_url: "https://foal.neocities.org/post/llm_programming"
tags:
  - source/summary
  - labor
  - software-industry
  - opinion
source_ids:
  - src-2026-12-30-naivefoal-excited-to-be-unemployed
status: active
---

# naivefoal - Why Is Everyone Excited to Be Unemployed

## Summary

A **polemical opinion essay**, subtitled "Class consciousness in the age of AI", from a personal
Neocities blog whose site name is "naivefoal". No real name is given (see Citations). The author is a
working software developer who abstains from LLMs. The essay argues three things. LLM coding tools
serve employers by destroying developers' bargaining power. Arguments about code quality miss the
point. Developers should organise with other workers and reject generative AI entirely. It mixes a
first-hand workplace anecdote (unnamed employer), US labour history, a few footnoted statistics,
predictions, and several **unsupported allegations** about AI companies, hardware makers and
legislation. Read it as an argument and a worker's testimony, not as evidence about adoption outcomes.

## Key claims

### A mandate seen from inside (anecdotal)

"Executives at my job are predictably threatening to fire developers who don't want to participate in
constructing a lights-out software factory. We've overhauled all our internal workflows, QA, CI
pipelines, and deployments to better facilitate agentic development." Coworkers are split: some "are
ecstatic about the shift in their day-to-day how much faster they're getting things done, but others
are fearful." No employer, team size, timeline or outcome is given.

### High pay was leverage, not generosity

The essay reads the perks era (ball pits, free beer) as image management: "most people would've taken
$20 over an in-office ball pit". High salaries rested on scarcity and on developers' willingness to
leave. "Cultivating a culture of wage transparency is one thing developers and other tech workers have
done right though." This is set against US labour history: the NLRB was established "In the 1930s",
and the "Taft-Hartley Act in 1947" led to "defanged, divided unions". A footnote to a fool.com page
backs the claim that "the median retirement savings for the people closest to retirement age in 2026 is
less than $250,000".

### Quality is the wrong argument

"The reason I abstain from using LLMs is not because the output is "bad." It's certainly good enough in
2026. The only pertinent benchmark by which to judge LLM-generated code is how it affects businesses'
profits." Against the meme that "writing code was never the bottleneck", the author argues that
architecting, benchmarking, review and knowledge sharing can also be sped up, and "At the scale that
99% of businesses operate at, it doesn't matter which option is selected." Employers long indulged
craft, praising a developer who could "squeeze another 10,000 requests-per-second in capacity out of the
API gateway that will only ever receive 100". Cheap generation removes that dependence: "Your
bargaining power is gone." The essay calls this prospect "the ultimate carrot to dangle in front of the
owner class".

### Why agentic development spreads once started

LLM usage "is viral": changes made with an LLM need more LLM use "as the codebase grows untenably". "It
strips a developer of their mental model of the code they submit, so they are now a third-party to
their own code change. Soon, nobody will have a mental model of the code." And "LLMs generate changes
so quickly that they immediately overwhelm traditional code review processes, essentially requiring
that additional LLMs are employed to review the changes as well. Human-in-the-loop development will be
phased out in favor of pure agentic development." The bar for quality is "good enough to make money."

### Predictions

- "software hiring will finally become the buyer's market that outsourcing and offshoring promised".
- The only moats that last are "products built upon proprietary, non-public data, or prohibitively
  expensive ideas that require funding".
- "The overall quality of software will degrade to the point of near-uselessness".
- "Software development as we know it is over."
- Model companies will keep "operating at a loss" for as long as they can to outlast competitors.

### Unsupported allegations

The essay states these as fact. They are recorded here only as its claims:

- "rogue agents" will be used for "false flag attacks (euphemistically referred to as "warning shots"
  by AI safety people)" to justify regulation such as the S.A.F.E. AI Act (footnoted to a draft bill).
- Hardware makers are pricing out local models: AMD's CEO "recently" described AMD as a "data center
  first company", alongside "Nvidia reducing production of consumer GPUs", and "Nvidia is also making
  moves to purchase Hugging Face". None of these is sourced.
- The TRACE Act was "pushed by legislators with financial ties to Anthropic" and would require
  platforms "to identify both the uploaders and downloaders" of open-weight models. The footnote links
  only the draft bill.
- A "select group of 5-10 corporations" and the government will share money, compute and non-public
  models; the footnote links an Anthropic post on safeguards for AI research.

### The call to action

"For developers, there are two ways forward": keep participating, or "Join up with the rest of the
working class". "Generative AI usage is unethical across the board." "AI is poised to become the
largest setback to workers' rights in all of history."

## Why it matters

[[Enterprise AI Adoption]] mostly describes adoption from the buyer's side. This is the employee's
side of a mandated rollout: a threat of firing, rebuilt pipelines and a split workforce. For
[[AI-Native Software Development Lifecycle]] it sets out a failure path as a prediction, not an
observation. Generated code erodes the submitter's mental model, review volume forces machine review,
and humans drop out of the loop. Software-factory designs on that page try to prevent exactly this with
independent inspectors and risk tiers. It also echoes Dex Horthy's account, relayed in
[[Gergely Orosz - What's a Software Factory Anyway]], of a dark factory whose codebase became too
complex to understand.

## Tensions / open questions

- The workplace anecdote has no employer, size, timeline or measured outcome.
- The allegations about Nvidia, AMD, the TRACE Act's backers and "false flag attacks" are uncited or
  footnoted only to bill drafts and a vendor post. None is corroborated elsewhere in the vault, so
  they are not proposed for entity pages.
- "It's certainly good enough in 2026" concedes a quality level that other vault sources dispute at
  the design level.
- The "viral" mechanism is argued, not measured. [[Yehuda Cohen - On Trying to Outrun AI]] reports
  demand for the work rising at one services firm rather than jobs vanishing.
- The author's own career details (no college degree, an average job tenure of "about 3 years", and a
  first job that kept only "the top performer") are context, not evidence.

## Affected pages

- [[Enterprise AI Adoption]]
- [[AI-Native Software Development Lifecycle]]

## Raw capture

- [[knowledge-base/raw/sources/Why is everyone excited to be unemployed]]

## Citations

- Source URL: <https://foal.neocities.org/post/llm_programming> (`utm_source` removed).
- Author: the capture has no author field and no byline. `source_author` uses the site name
  "naivefoal", recovered by a read-only fetch of the canonical page (site title); the site's About page
  gives no real name. The author is referred to without pronouns.
- Date: the capture has no `published` date, so the ID uses the capture `created` date, 2026-12-30.
  The fetched page shows a published date of "2026/12/24" and "Last modified: 2026/12/28"; these
  web-only dates are noted for the integrator but not used for the ID.
- Footnoted sources not read: the fool.com retirement-savings page, the S.A.F.E. AI Act and TRACE Act
  drafts, the Anthropic safeguards post, DataReportal's device-trends report and the recommended
  reading list. The thanks to a test reader is excluded.

## Related pages

- [[Enterprise AI Adoption]]
- [[AI-Native Software Development Lifecycle]]
- [[Yehuda Cohen - On Trying to Outrun AI]]
- [[Gergely Orosz - What's a Software Factory Anyway]]
- [[Gergely Orosz - Building AI Agents with Angie Jones]]
- [[Noah Carl - The Strange Death of Intellectual Life]]
- [[Human Deferral to AI]]
- [[Steve Troughton-Smith - End of an Era]]
- [[Flavio Copes - Your Job Is to Automate]]
