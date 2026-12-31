---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-30-annelies-gamble-what-ai-needs-next
source_title: "What AI Needs Next"
source_author: "Annelies Gamble"
source_url: "https://www.mixtureofexperts.co/p/what-ai-needs-next"
tags:
  - source/summary
  - robotics
  - verification
  - mathematics
  - agent-adoption
  - forecasting
  - opinion
source_ids:
  - src-2026-12-30-annelies-gamble-what-ai-needs-next
status: active
---

# Annelies Gamble - What AI Needs Next

## Summary

This is a year-end newsletter essay from Mixture of Experts by Annelies Gamble, described as "Seven
reflections after a year of speaking to a mixture of experts." It is built mostly from short quotes
taken from her own interviews over the year, plus four chart captions and her own forecasts
for 2027. It runs no study of its own.

Its thesis is in the closing section: "Right now, the models are ahead of everything around them.
Checking their work, reorganizing companies, deploying AI in the physical world, building power, and
patching new security threats all move slower than the models improve." The seven numbered sections
name what she thinks AI needs next:

1. more efficient learning;
2. faster verification;
3. organisations redesigned around AI;
4. real-world robot deployments;
5. vertically integrated feedback loops;
6. power and infrastructure;
7. security.

She ends on optimism about the companies that will be built in these slower areas.

Several of its factual claims are unsourced or secondhand. The claim about "more than a dozen" Erdős
problems has no source, and the chart caption beside it cites only epoch.ai/benchmarks without
naming the benchmark. The survey percentages are in an image caption from a report the vault has not
captured. The claim about "GPT-Ada" for robotics rests only on what unnamed researchers told her. An
author's note says "An LLM was used for light copy editing only (spelling, grammar, and clarity)."

## Key claims

### 1. Learning efficiency

- "AI solved or disproved more than a dozen open Erdős problems but still can’t reliably fold
  laundry." She frames this as Moravec's paradox.
- A chart caption: "Every math benchmark built to stump AI has been solved in turn, each faster than
  the last. The newest one, made of open Erdős problems, started 2026 at zero and is already above a
  third." Its only source line is epoch.ai/benchmarks.
- Yann LeCun: "We’re never going to get to human-level AI by just training on text". His alternative
  is JEPA, which predicts in an abstract representation rather than pixels.
- Adam Marblestone thinks the missing piece is the objective rather than the architecture. On the
  Dwarkesh Patel podcast he argued that the field "has neglected the role of specific reward
  functions".
- Greg Kamradt of the ARC Prize Foundation: "Once AI is able to learn at the efficiency of a human,
  then we have AGI".

### 2. Verification

- Her forecast: progress in more fields "is going to suddenly start flipping in the way coding did a
  couple years ago and math did this year". In fields like biology, she expects it to be
  "bottlenecked by downstream verification, which depends on things AI doesn’t directly impact, like
  experimental capacity and, for clinical applications, regulatory review".
- In September, Google, Google DeepMind and MIT FutureTech published "AI in Science: Early
  Insights". Its co-lead Mihai Codreanu told her: "Even if models get very good, we’ll still need
  humans to validate them". The caption reports: "Among surveyed scientists, 44% report that their
  main bottleneck has moved downstream, and 41% report a growing backlog of untested hypotheses.
  Among those saving time with AI, nearly half spend more than a quarter of that saved time
  verifying its outputs."
- The author gives this as one reason Recursive is starting with AI research, "where experiments run
  on computers and scale with compute". Its co-founder Tim Shi told her that in fields like biology
  or physics, "validation is expensive and you have to pick and choose which idea to validate." He
  wants many directions: "That’s why you want to simulate a community of scientists". In her words,
  giving agents more freedom to experiment makes evaluation harder, which is why Shi believes that
  "defining [a grading] rubric is going to be the key component of RSI."
- Anna Marie Wagner of Transfyr describes a serial-dilution exercise in which most participants,
  "including experienced scientists, miss a 5% window for accuracy and precision". Her example of
  what goes wrong: "we would get data sets where the model was better at recognizing what lab did an
  experiment than what the experiment was designed to measure in the first place."

### 3. Organisations

- In Pablo Lubroth's interview of Jack Scannell, Scannell references an analogy from David Shaywitz
  to the early electrification of factories. As she retells it, many factories kept their steam-era
  layouts for decades, "simply bolted on the electric motor, and saw almost no improvement" until
  they redesigned the whole floor. Her application: "We’ve invented the AI equivalent of the
  electric motor, but we’re still bolting it onto layouts built for steam."
- Praveen Rao (Google Cloud) describes a progression toward "systems of action". He calls the
  arrangement "a contract between the AI tool and the systems of record that’s providing this
  input", and says "You empower your people to have the kill switch".
- Shiv Trisal (Databricks) calls the people who bridge disparate systems "human middleware". He
  warns: "Your productivity actually drops before it goes back up", and asks "The question is how
  many places in the organization can you afford that to happen?"
- John Hart (MIT) says good-enough tools exist for many workflow steps, "but I don’t know if we’re
  fully absorbing that potential yet". He now thinks of workflows "decomposed into the different
  operations represented by tailored models and agents, and orchestrated at scale".
- Her view: the revolution will "eventually dwarf the Industrial Revolution by orders of magnitude
  (some people say it already has)". The redesign will not take as long as electrification did, "but
  I do think we’re only just starting on the hardest part".

### 4. Robots

- "Foundation models are quickly commoditizing baseline capability." Robotics researchers she spoke
  with "earlier this week" were "commenting on how incredible GPT-Ada is for robotics". Her forecast
  is that real-world deployment data is "what will set robotics companies apart in 2027".
- From her essay with Saman Farid and Haomiao Huang: "The climb from general-but-unreliable to
  general-and-reliable happens off-revenue." Without customer deployments "it’s very hard to know
  whether your internal benchmarks are accurate reflections of what will happen on a customer’s
  production line".
- Ken Goldberg's answer for deploying today is "good old-fashioned engineering": constrain the
  environment, use known geometry, add fallback logic, and combine learned models with established
  methods. In his words, "if the robot is going down even once a week, your customers are going to
  give you a lot of grief."
- Her conclusion: "the path to general robots starts with robots that do a narrow set of tasks
  well".

### 5. Vertical integration

- Zane Hengsperger of Nox Metals: "Software companies are important, but vertically integrated
  factories are 10x more important".
- Her own view on chemical synthesis: the data on what can and cannot be made must come from systems
  that actually try, so "synthesis will unlock the learning loop".
- Her forecast: "More and more AI companies will look like manufacturers, suppliers and service
  businesses".

### 6. Power

- Ben Pouladian: "Chips are scarce this quarter. Power is scarce this decade." On skilled trades:
  "You can’t spin it up like an AWS instance."
- A caption: "The forecast for how much power US data centers will need in 2035 has more than
  doubled in 15 months."
- Wayne Nelms of Ornn: "It’s all about trust." Her belief is that "compute will become a commodity,
  just like oil", and that it needs market infrastructure.

### 7. Security

- "Finding security weaknesses got really easy this year, but fixing those weaknesses didn’t." She
  cites an Anthropic update that the vault has not captured.
- "Jensen Huang believes we need swarms of open models to defend against cyber threats. Anthropic
  has gone the other way, limiting its strongest model to a small group of defenders first."
- Her forecast: "In 2027, we’ll see a lot more breaches, but we’ll also see a lot more incredible
  cyber companies getting built."
- A caption: "Published software flaws jumped from 48,000 in 2025 to 124,000 in 2026."

## Why it matters

The essay collects, in one place, practitioners' accounts of where AI's gains stall after the model.
For [[Automated AI Research]], it adds survey figures on the verification bottleneck and a founder's
claim that rubric design is central to recursive self-improvement (RSI). For
[[AI for Mathematical Discovery]], it adds a year-level claim about Erdős problems. For
[[Enterprise AI Adoption]], it adds manufacturing and industrial voices on why bolting AI onto old
workflows underdelivers. For [[Robot Training Data]], it explains why deployment data is hard to
get: reliability must be paid for before revenue arrives.

## Tensions / open questions

- The Erdős claims are unattributed. The "more than a dozen" problems solved or disproved is a
  year-level claim with no list. The caption's benchmark is unnamed. The vault's Epoch material
  describes a FrontierMath Erdős benchmark and a separate experiment on problems with no prior
  published solution. Whether the caption's benchmark is FrontierMath Erdős is not established, so
  figures from that material should not be combined with this essay's.
- The survey percentages come from an image caption. The report itself is not captured, so sample
  size and question wording are unknown.
- GPT-Ada is not described on any vault page. Its only other appearance is in the raw capture behind
  [[Geby Jaff - A Language Model Built by Hand]], as the model that Codex agents ran there. The
  claim about its value for robotics is relayed from unnamed researchers.
- Tim Shi's claim that a grading rubric is "going to be the key component of RSI" is a founder's
  view, reported from an interview, not a result. It bears on the [[Recursive Self-Improvement]]
  question of what evaluation signal is strong enough for automated research loops.
- The CVE caption counts published flaws, not breaches. The breach forecast is her opinion.
- Hart's decomposition into tailored models and agents, and Trisal's productivity dip, are interview
  remarks, not measured outcomes.
- The interviews and essays she draws on are linked rather than captured, so the wider context of
  each quote cannot be checked here.

## Affected pages

- [[Automated AI Research]]
- [[AI for Mathematical Discovery]]
- [[Enterprise AI Adoption]]
- [[Robot Training Data]]

## Raw capture

- [[knowledge-base/raw/sources/What AI Needs Next]]

## Citations

- Source URL: <https://www.mixtureofexperts.co/p/what-ai-needs-next> (the tracking parameter
  `utm_source=tldrnewsletter` was removed).
- Attribution: Annelies Gamble, the byline in the capture; the newsletter is Mixture of Experts
  (mixtureofexperts.co).
- Dates: published 2026-12-30; captured 2026-12-30. ID date = published date.
- Secondhand material, none captured in the vault:
  - the four chart captions, with sources epoch.ai/benchmarks, the "AI in Science" PDF,
    research.contrary.com and a datahub.io CVE dataset;
  - her interview posts;
  - Anthropic's Glasswing update.
- The author's note says an LLM was used for light copy editing only.

## Related pages

- [[Automated AI Research]]
- [[AI for Mathematical Discovery]]
- [[Enterprise AI Adoption]]
- [[Robot Training Data]]
- [[Recursive Self-Improvement]]
- [[Epoch AI]]
- [[Epoch AI - Testing the Limits of Inference Scaling for Research Mathematics]]
- [[Konstantin Kakaes - The AI Avalanche Continues to Sweep Over Math]]
- [[Brian Potter - How to Train Your Robot]]
- [[Zach Wills - The Levels of Agentic Engineering]]
- [[Joint-Embedding Predictive Architecture]]
- [[Reward Design for RL]]
- [[Google Cloud]]
- [[Databricks]]
- [[Elliot Hershberg - What If Everything Goes Right]]
