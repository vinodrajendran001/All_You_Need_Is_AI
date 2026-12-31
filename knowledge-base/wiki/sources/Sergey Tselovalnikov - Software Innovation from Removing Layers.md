---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-29-tselovalnikov-removing-layers
source_title: "The next wave of software innovation will come from removing layers"
source_author: "Sergey Tselovalnikov"
source_url: "https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers"
tags:
  - source/summary
  - coding-agents
  - software-architecture
  - performance
  - opinion
source_ids:
  - src-2026-12-29-tselovalnikov-removing-layers
status: active
---

# Sergey Tselovalnikov - Software Innovation from Removing Layers

## Summary

An **opinion essay** by Sergey Tselovalnikov, with an "An Update" section answering reader objections.
Its thesis: abstraction layers exist because of "the limitations of our brains", and with AI agents
"the next wave of software innovation" will "come from removing layers instead" of adding them. Agents
make it cheap to skip a generic layer or to build a narrower one tailored to the project. The evidence
is a short list of linked public examples (Redis, GitHub, Discord, Bazel, Amazon) and a forecast for
2027. There is no data. The update narrows the claim considerably: for most applications "the most
likely answer is that it's not worth changing them".

## Key claims

### Layers solve one problem and create another

The essay opens with David Wheeler's line that any problem in computer science "can be solved with
another level of indirection", and "a popular corollary": "… except for the problem of too many levels
of indirection." A small Kotlin/Spring Boot endpoint built around `findByCustomerIdAndPaidTrue` shows the
stack. Fully understanding it means knowing how Spring Data JPA derives the query, how Hibernate maps
it to SQL, how Spring MVC routes requests, and below that HTTP, the JVM and its JIT, system calls,
JDBC and the database's query optimiser. A diagram captioned as the "Nebraska" tower of abstractions,
"a homage to 2347" (an xkcd comic), stacks libraries and frameworks on runtimes, operating systems,
instruction sets and hardware.

### The costs of a generic layer

Abstractions reduce code and give "a consistent interface to different underlying implementations".
But a layer "can not only hurt performance but also hide a number of capabilities". It reduces the
interface "to the lowest common denominator": a generic ORM can hide database-specific features, and a
cross-platform runtime can limit access to OS-specific APIs.

### Agents change a stable trade-off

Building from lower-level primitives "is nothing new. Exceptional engineers have been able to do it for
a long time", but the cost for a typical project "would also be exceptionally high". With agents, the
essay says, "AI now allows us to skip it or build an alternative, tailored, abstraction very cheaply."

### Examples offered

- Replacing large third-party libraries with small tailored code; a Redis pull request is cited as one
  of many examples that "are pretty much commonplace".
- Whole runtime layers: GitHub "migrated Copilot runtime from Node to Rust", Discord's "Project
  Phoenix", and Bazel's plans to "gradually move from Java to Rust".
- "Amazon engineers built cryptographic primitives directly in assembly while formally proving their
  correctness, which made some optimisations possible that would be incredibly hard to implement
  otherwise."

The essay links these but does not give their details. Only for Redis does it say, in the update, that
"the agents helped". It does not describe AI's role in the GitHub, Discord, Bazel or Amazon cases,
although the GitHub link's URL ends in `using-copilot`.

### A forecast, with a floor

"In 2027, I do expect to see even more established projects start reconsidering the layers of
abstraction they've been accumulating over the years, and the rising cost of compute might further
accelerate this movement." How far down applications will go is "still unclear". It is "unlikely that
many would gain much from going all the way down to assembly or running on a custom OS", because the
lower layers are more generic.

### The update narrows the claim

1. Abstractions help humans and agents alike. The author is "by no means suggesting removing them all",
   citing "software engineering is programming integrated over time".
2. Abstractions and dependencies differ, and he "used the terminology somewhat liberally". In the Redis
   case "the agents helped remove a heavy dependency, while the abstraction itself hasn't changed". The
   biggest wins should come where "the replacement *dependency* comes with a new *abstraction*".
3. Existing layers have been refined for a long time, "so changing them will always carry some risk",
   and "the most likely answer is that it's not worth changing them". The exceptions are cases
   "previously too costly but might now be a perfectly rational thing to do".
4. On maintenance cost: "It might not be, and the cost might or might not be worth it."
   "Historically, it often made sense to pay a runtime cost to avoid significant upfront and ongoing
   engineering costs", because shared abstractions spread development cost across many applications.

## Why it matters

The essay extends the author's earlier [[Sergey Tselovalnikov - How to Be a 10x Engineer in 2027 and Beyond]],
which argued that cheaper code makes previously uneconomic projects worth doing. Here the uneconomic
project is removing a layer. For [[Software Performance Engineering]] it adds a lever beside tuning:
cheaper code can make it rational to delete a generic layer and its runtime cost. For
[[Legacy Code Modernization with AI Agents]] it names a motive for migration that is neither debt nor
licence cost: escaping a runtime or framework, as in the GitHub port the vault already records in
[[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]].

## Tensions / open questions

- The examples are cited, not analysed. The essay gives no performance or maintenance figures for any
  of them.
- Its own update cuts against the headline. If changing layers usually is not worth it, the claim
  narrows to the minority of cases where the new economics flip the answer.
- Maintenance is the unanswered cost. A tailored layer is code the team must now own, and the essay
  only says the cost "might or might not be worth it".
- Tailored code below a familiar abstraction may be harder for the next human to follow, which is the
  "limitations of our brains" problem the layers were built to solve. The essay does not discuss that.

## Affected pages

- [[Software Performance Engineering]]
- [[Legacy Code Modernization with AI Agents]]
- [[Sergey Tselovalnikov]]

## Raw capture

- [[knowledge-base/raw/sources/The next wave of software innovation will come from removing layers]]

## Citations

- Source URL:
  <https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers>
  (`utm_source` removed).
- Author normalization: the capture's author field reads "Sergey Tselovalnikov on 29 December 2026", a
  clipper byline artefact. It is normalized to the person's name, as in the earlier summary of his
  10x-engineer essay.
- Date: ID date 2026-12-29 from the capture's `published` field (also in the URL). Captured 2026-12-30.
- Not read: the Redis pull request, GitHub's Copilot runtime post, Discord's Project Phoenix post, the
  Bazel issue, the Amazon Science post on machine-code verification, and the Abseil software
  engineering book chapter.

## Related pages

- [[Sergey Tselovalnikov]]
- [[Sergey Tselovalnikov - How to Be a 10x Engineer in 2027 and Beyond]]
- [[Software Performance Engineering]]
- [[Legacy Code Modernization with AI Agents]]
- [[ByteByteGo - How GitHub Used AI to Port Copilot From TypeScript to Rust in Record Time]]
- [[Daniel Lemire - A Summer of AI Optimization]]
- [[Niko Matsakis - Rust in 2027 Runtime Safety as the New Normal]]
- [[Steve Troughton-Smith - End of an Era]]
