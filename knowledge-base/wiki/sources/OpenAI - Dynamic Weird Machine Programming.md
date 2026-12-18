---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-17-openai-dynamic-weird-machine-programming
source_title: "Dynamic Weird Machine Programming"
source_author: "Dave Aitel (OpenAI)"
source_url: "https://openai.com/index/dynamic-weird-machine-programming/"
tags:
  - source/summary
  - security
  - cyber-capabilities
  - exploitation
  - dual-use
source_ids:
  - src-2026-12-17-openai-dynamic-weird-machine-programming
status: active
---

# Dynamic Weird Machine Programming

## Summary

Dave Aitel of [[OpenAI]] describes what the post calls a new exploitation technique, **dynamic
weird machine programming**. A reasoning model runs inside a live exploit, decides what to inspect,
interprets disclosed heap memory, and chooses its next action against the specific running target.
The case study is a heap vulnerability in NGINX's HTTP/2 code. On a heavily loaded Rocky Linux
server, OpenAI says a conventional hardcoded exploit "stopped in every run we observed", while the
model-in-the-loop exploit using GPT‑6 Cyber "reached code execution in every run under the same
conditions". The post concludes that the gap between "vulnerable" and "reliably exploitable" is
shrinking. It asks defenders to measure exploitability with models and to revise CVSS scores
accordingly. This is a vendor write-up of an internal test. The number of runs is not given, and
no harness or exploit code is published.

## Key claims

### Finding bugs is easier than validating them

According to the post, building Aardvark showed that "finding bugs was often much easier than
validating them". Aardvark became Codex Security, which is "now part of Daybreak". The post gives
a rough rubric: **impact ≈ reliability of exploitation × number of vulnerable systems on the
internet × importance of those systems**. Measuring the first factor "increasingly means asking a
capable model to exploit the bug, with an experienced researcher guiding it".

### Why heap exploits break in the wild, and what changed

Ikotas Labs, a Japanese security firm, found the NGINX HTTP/2 bug "using Codex" and shared a
working remote-code-execution exploit. OpenAI's follow-on exploit used the bug's live memory
reader to find its own heap objects. It then met an unexpected byte and stopped, because
continuing would have crashed the worker. Rather than spend "another couple days" on heap
grooming, the team gave GPT‑6 Cyber the live reader and a local copy of the NGINX source. The
model "found another usable object, checked its assumptions against the running process", and
completed the exploit "on the fly". It did this without knowing in advance that the target was
Rocky Linux. The tests also showed information disclosure and code execution on machines with and
without AVX-512, which the model can detect at runtime.

### Exploits that never reach a final version

The post traces a lineage for this framing:

- gera (2002): "Turning bugs into primitives" and "Turning primitives into exploits".
- jp's 2003 Phrack heap work, in which constrained writes leak the process's memory layout.
- Weird-machine research, which treats a vulnerable program as exposing "unintended computational
  machinery".

The new step is that "the exploit can keep working itself out while it runs". In the post's
words, "*No 'final version' of the exploit ever needs to exist*." Porting an exploit to new
releases and configurations used to be finished before shipping. Some of that work can now
happen inside the running exploit.

### Composition beyond memory corruption

A web example makes the same point:

1. Register an ordinary account.
2. Use a SQL injection with limited database read in a reporting feature.
3. Request a password reset for an administrator.
4. Read the reset token from the database through the injection.
5. Redeem the token through the normal recovery flow.

The post says models are "incredibly good" at combining "tiny mistakes into a serious
compromise".

### Disclosure and recommendations

The issue is tracked as CVE-2026-123007, and F5 fixed it in NGINX Open Source 1.31.9 and 1.30.7.
OpenAI recommends that defenders:

- add AI-assisted testing to vulnerability triage;
- revise CVSS scores "where the evidence indicates higher exploitability";
- record a model's success rate, the deployments it handles, and the time and human help it
  needs;
- for many classes of bug, rewrite risky legacy code in memory-safe languages.

OpenAI also points to its programs Patch the Planet and Daybreak for Frontline Defenders. It may
release "open-source skills or test harnesses". It wants defenders "to have time to patch before
comparable capabilities become widely available". The closing Codex and Daybreak sign-up links are
promotional and are not summarized here.

## Why it matters

This is an offensive capability claim from a frontier lab, published as defensive guidance. It
adds a reliability dimension to the dual-use picture in [[Agent Security and Governance]]. Earlier
vault captures are about finding and chaining bugs, for example
[[Cloudflare - Open-Sourcing the New Security-Audit Skill]]. This post argues that exploit
*reliability* across real deployments, long a practical barrier for defenders, also yields to
models. If that holds, triage based on "hard to exploit" loses value. That matches
[[Anthropic - AI R&D Risk Update December 2026]]'s report of over 18,000 internal security issues
fixed, a count it calls representative of AI-driven vulnerability discovery. It also parallels [[AI-Discovered Cryptographic Attacks]] in
another domain.

## Tensions / open questions

- **Run counts are not given.** "Every trial" and "every run we observed" are reported without a
  number, and there is a single target configuration.
- **Not independently tested.** GPT‑6 Cyber is OpenAI's own model. No harness,
  transcripts or exploit are published, so the result cannot be replicated.
- **Human guidance is not quantified.** Researchers set up the primitives and the source context,
  and the rubric assumes an "experienced researcher guiding" the model. The post does not say how
  much autonomy the model had compared with human setup.
- **Dual use.** Publishing the technique tells attackers as well as defenders. OpenAI's argument
  for disclosure is that defenders need the exploitability context first.
- **Missing byline metadata.** The author comes from the article body; the capture's author and
  published fields are empty.

## Affected pages

- [[OpenAI]]
- [[Agent Security and Governance]]

## Raw capture

- [[knowledge-base/raw/sources/Dynamic Weird Machine Programming]]

## Citations

- Canonical URL: <https://openai.com/index/dynamic-weird-machine-programming/>
- OpenAI. The byline "By: Dave Aitel, Member of Technical Staff at OpenAI" appears in the body;
  the capture's `author` and `published` fields are empty. The URL has no date, so the source ID
  uses the capture date, 2026-12-17. The captured link's `utm_source` tracking parameter was
  removed.

## Related pages

- [[OpenAI]]
- [[Agent Security and Governance]]
- [[AI-Discovered Cryptographic Attacks]]
- [[Cloudflare - Open-Sourcing the New Security-Audit Skill]]
- [[OpenAI - The Hugging Face Incident and the Road Ahead]]
- [[Anthropic - AI R&D Risk Update December 2026]]
