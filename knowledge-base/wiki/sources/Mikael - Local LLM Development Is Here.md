---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-mikael-klabbet-local-llm-development
source_title: "Local LLM Development is here?"
source_author: "Mikael"
source_url: "https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/"
tags:
  - source/summary
  - local-inference
  - coding-agents
  - model-routing
  - qwen
source_ids:
  - src-2026-12-07-mikael-klabbet-local-llm-development
status: active
---

# Local LLM Development is here?

## Summary

A developer blogging as Mikael on the klabbet blog ran one real work task, needing both frontend and
backend changes, through two setups in VS Code with GitHub Copilot as the harness: Copilot "auto"
(which resolved to **GPT Terra 6.1**) and **Qwen4-35B-A3B** running on his local machine. Planning
was comparable; implementation took longer with Qwen4 because it needed more corrections, and its
result had two security issues that the GPT result did not. His conclusion is "yes, but!": Qwen4
could replace the frontier model in his workflow if he wrote fuller requirements, and he proposes
"Use GPT for planning and Qwen4 for implementation." This is a single-task, single-run personal
comparison, explicitly opinionated about cost and vendors.

## Key claims

### Motivation and setup

He gives three reasons for local models: privacy for proprietary code, cost ("Tokens are heavily
subsidized and the prize is destined to blow up"), and a political objection to large AI vendors.
He does not use Claude because using it as his sole provider would cost him "$500 out of my own
pocket every month"; Copilot "auto" picks a model with "a 10% discount on every prompt" and lands
him at "$200 per month". He says his workflow already lets a cheap model ("like GPT Luna") do as well
as expensive ones, which prompts the question of whether a local model can too. The task was
estimated at 1-2 hours with his GenAI workflow and 6-8 hours without.

### Results on one task

| Step | Qwen4 35B A3B | GPT Terra 6.1 |
| --- | --- | --- |
| Planning time | 4 min 30 s | 5 min 0 s |
| Implementation time | 89 min | 58 min |
| Corrections (re-prompts after review) | 10 | 4 |

He stresses that Qwen4 "was **not** slower in generating the responses"; the extra time came from
corrections. His diagnosis: his prompt left requirements implicit, and GPT was better at "filling in
the blanks". "Qwen4 was not worse in generating code. It was worse in guessing what I really
wanted." Qwen4's plan was "*almost* as good" but missed security parts, so Copilot Review then found
**2** issues in the Qwen4 code, both security-related, and **0** in the GPT code. A footnote concedes
Copilot Review "might have come up with 0 issues, because of bias. Copilot Review is using GPT under
the hood."

### Cost and the split

The GPT solution cost **202** credits, "about $2". The local run was "free" as in "please ignore my
$6000 laptop". He "would gladly spend $2 to save 30 minutes every day", but proposes frontier planning plus local
implementation, and closes with an imagined reader's line that this "could reduce token spend with
80%".

## Why it matters

The vault's local-coding sources so far are setup guides and hardware arithmetic
([[Sebastian Raschka - Using Local Coding Agents]], [[Onur Sirin - How Local LLMs Run]]). This is a
hands-on, same-task comparison of a fresh local model against a hosted one inside the same
[[Coding Agent Harness]], and its failure mode is specific: generation quality and speed were
comparable, but the local model inferred unstated requirements less well, and the missing
requirements were security checks. That shifts the local-model question from benchmark parity
(argued in [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]) toward specification
quality, and it is a practitioner instance of role-based [[Model Routing]]: the stronger model plans,
the local model executes.

## Tensions / open questions

- **n = 1.** One task, one run per model, judged by the author; time includes his own review and
  re-prompting. No variance or repeat is reported.
- **Hardware and serving are unstated.** Only "my $6000 laptop" is given: no quantization, runtime,
  context length or tokens per second, so "not slower in generating" cannot be checked.
- **The reviewer shares a vendor with one contestant**, as the author notes.
- **The 80% figure is not derived.** It is put in a hypothetical reader's mouth; no token accounting
  of planning versus implementation is given.
- **Planning quality carried the security gap.** If plans come from the frontier model, the security
  steps would be in the plan, but whether Qwen4 then implements them faithfully is untested.
- **Parameter description.** He says A3B "means that 3 billion parameters are activated for every
  prompt"; [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]] gives ~3.8B active
  per token. Activation is per token, not per prompt.

## Affected pages

- [[Coding Agent Harness]]
- [[Model Routing]]
- [[Qwen]]

## Raw capture

- [[knowledge-base/raw/sources/Local LLM Development is here]]

## Citations

- Canonical URL: <https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/> (tracking
  parameter `utm_source=tldrnewsletter` removed).
- Author captured only as "Mikael"; no surname appears in the capture, and a read-only fetch of the
  public page returned HTTP 403, so none was recovered. Publisher: klabbet blog.
- Date: the source ID uses **2026-12-07**, the date in the post's own URL path; the clipper's
  `published` field says 2026-12-08. Captured December 10, 2026. The title's question mark is dropped
  from the page name.

## Related pages

- [[Coding Agent Harness]]
- [[Model Routing]]
- [[Qwen]]
- [[On-Device Reasoning]]
- [[AI Code Review]]
- [[Agent Planning]]
- [[Sebastian Raschka - Using Local Coding Agents]]
- [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[GitHub]]
