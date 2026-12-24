---
type: source-summary
created: 2026-12-11
updated: 2026-12-24
source_id: src-2026-12-10-cloudflare-security-audit-skill
source_title: "Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed"
source_author: "Cloudflare"
source_url: "https://blog.cloudflare.com/new-security-audit-skill"
tags:
  - source/summary
  - security
  - code-review
  - agent-skills
  - coding-agents
source_ids:
  - src-2026-12-10-cloudflare-security-audit-skill
status: active
---

# Cloudflare - Open-Sourcing the New Security-Audit Skill

## Summary

[[Cloudflare]] releases a second version of `security-audit-skill`, the open-source skill it first
published in June, which "has since become the most-starred security skill on GitHub, with over 80,000
stars". The author, who leads Cloudflare's Red Team and its agentic bug-hunting work, says the new
version is "kind of a harness pretending to be a skill": scripts plan the audit, split the code, merge
results and write the report, and models "only review and check". The post argues that agent-written
code is quietly breaking the assumptions behind "not worth fixing yet" bugs, and that model-driven
exploit chaining turns low-severity bugs into an attacker's "step two". It reports a blind test on 10
previously fixed internal bugs: 7 found, the critical part of an eighth found, 2 missed. All results are
first-party, on Cloudflare's own repositories, and the compared tools are unnamed, with no per-tool
data.

## Key claims

### Why backlogs are now attack surface

Accepted-risk bugs rest on conditions such as "The only caller passes trusted input" or "It’s behind
the firewall". Those conditions used to change slowly; now "An agent adding a feature reads the function
in front of it. It doesn’t read the ticket that says the function was only safe because of who called
it." Meanwhile models chain weaknesses quickly, and the author says Cloudflare sees "AI-driven
exploitation in our own bug bounty reports". The prescription is to fix "the invariant, not just the
bug", with Spring4Shell (a 2010 fix that blocked one path) and Log4Shell (a lookup feature that "sat
there as expected behaviour for eight years") as examples. "A low dismissed as expected behaviour that
enables a breach is really a high."

### From prompt-run audit to scripted harness

The first version left the whole audit to the model: coverage, self-checking and bookkeeping. "Some
runs did all of that and some didn’t, and from the outside you couldn’t really tell which kind you’d
got." Models also invented evidence: one claimed it "successfully executed" an exploit when nothing had
run, "and a second model read that and agreed". "Prompts ask, but they can’t enforce."

The new design:

- The repository is split into small units, each given a **read-only reviewer** that sees only the bug
  classes matching its code. Each reviewer makes two passes: one following the code that is there, one
  looking for checks that should be there and are not.
- A **cross-unit pass** follows leads no single reviewer could settle, such as a check one file makes
  and another skips.
- A **separate checker** returns to the source for every finding. "It isn’t a vote." It must establish
  who controls the input and what prerequisites hold, and if it cannot, "it says “unclear” instead of
  guessing."
- Findings are sorted into those usable now and primitives that need another bug. Two weaknesses that
  join up are reported as **one chained finding**, rated by what the chain reaches. The post admits "It’s
  AI, not magic" and that the line may be drawn wrongly.
- Users can supply a **threat model file**, and a **CI mode** reviews one change at a time. Cloudflare
  runs it "on every merge request across our internal repositories".

### Where its bug knowledge came from

Three sources: "thousands of our own vulnerability and incident records" (the model "already knew about
most of them"; the work was routing the right knowledge to the right reviewer); an attack catalogue
from two years of public disclosures, CVEs and HackerOne reports, sorted into "nearly 500 classes"; and
a benchmark shipped in the repository, "451 cases from 90 public security advisories across 90 open
source projects". That benchmark removed a feature: a "lenses" list of "about ten common ways a change
adds a bug" "made no measurable difference, so it’s gone."

### Measured results (first-party)

| Measure | Result |
| --- | --- |
| Blind test | 10 fixed bugs from 10 internal repos, never tuned on: 7 found, critical part of an 8th, 2 missed |
| Misses | Both "in third-party library code it didn’t read" |
| Cost | $190 for that run, "about $19 a repo"; a full audit of a typical service "about $15 to $100" |
| Run-to-run agreement | "nearly 90% of the known bugs they found"; next-most consistent open-source tool "roughly 50%" |
| Incremental audit | "about a fifth of the cost of a full one" |

The post says every completed run in each supported harness (OpenCode, Claude Code, Codex, oh-my-pi), at
"around medium reasoning effort", found "the same suite of known bugs". Internally, each audit runs in
its own container "with the code read-only and the network locked down", and patch pipelines "propose
a patch, test it before and after, and hand it to a human to review". "Reviewing is still the slow
part."

## Why it matters

This is a concrete case for [[AI Code Review]] of moving control out of the prompt and into code: the
harness owns coverage and bookkeeping, and models only judge. It shows two failure modes that page
cares about, invented evidence and a second model agreeing with it, and answers them with a
source-grounded checker that can return "unclear" rather than a vote. For [[Agent Skill]], it is a
popular skill whose authors decided the skill format was not enough and packaged a harness behind it,
which bears on the page's existing point that "a reusable procedure is not an enforced workflow". For
[[Agent Security and Governance]], its argument is that agents writing code change the security
posture of code they did not touch.

## Tensions / open questions

- **Small, self-graded test.** Ten bugs, one reported run, chosen and scored by the vendor. The 90%
  agreement figure counts agreement on known bugs found, not precision, and no false-positive rate or
  reviewer-time cost is given.
- **Unnamed comparisons.** "The next-most consistent of the open source tools we tested" is not named,
  and the claim that no alternative found the extra bugs cannot be checked.
- **The misses are structural.** Both misses were in third-party library code the skill did not read,
  which is where supply-chain bugs live.
- **Same model family on both sides.** The checker reduces invented evidence, but if reviewer and
  checker share a model, the correlated-error question on [[AI Code Review]] still applies.
- **Promotion.** The post ends by pointing to Cloudflare's paid, early-access vulnerability discovery
  service. That paragraph is promotional and is not summarized here.

## Affected pages

- [[AI Code Review]]
- [[Agent Skill]]
- [[Cloudflare]]

## Raw capture

- [[knowledge-base/raw/sources/Open-sourcing the new security-audit skill Built from the bugs we found and the ones we missed]]
- [[knowledge-base/raw/sources/Open-sourcing the new security-audit skill Built from the bugs we found and the ones we missed 1]]
  Recaptured December 20 with tracking parameters and a different capture date. Same article, no new evidence ID.

## Citations

- Canonical URL: <https://blog.cloudflare.com/new-security-audit-skill>
- Published on the Cloudflare blog on December 10, 2026; captured the same day. The capture has no
  author field; the text says "I lead our Red Team". A read-only fetch of the canonical URL on
  December 11, 2026 did not show an author name in the returned text, so the author is given as
  Cloudflare.

## Related pages

- [[AI Code Review]]
- [[Agent Skill]]
- [[Cloudflare]]
- [[Coding Agent Harness]]
- [[Agent Security and Governance]]
- [[Cloudflare - Cutting Our Inference Bill by 68% by Being Obsessive About Optimization]]
- [[LLM-as-a-Judge]]
