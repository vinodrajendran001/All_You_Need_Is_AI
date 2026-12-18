---
type: source-summary
created: 2026-12-18
updated: 2026-12-18
source_id: src-2026-12-12-anand-dn-qwen4-gb10
source_title: "Beyond tokens per second: Qwen4-35B-A3B on a GB10"
source_author: "Anand D N"
source_url: "https://runtimenotes.com/blog/beyond-tokens-per-second-qwen4-35b-a3b-on-a-gb10/"
tags:
  - source/summary
  - qwen
  - local-inference
  - reasoning-effort
  - coding-agents
  - inference-serving
source_ids:
  - src-2026-12-12-anand-dn-qwen4-gb10
status: active
---

# Beyond tokens per second: Qwen4-35B-A3B on a GB10

## Summary

Anand D N runs **Qwen4-35B-A3B** (official FP8, vLLM) as a daily agent model on one **NVIDIA GB10**. It shares the GB10's **128 GB** with a resident Qwen3.8-27B: Qwen4 gets half the memory and the 27B about a third. He sets aside "another round of tokens-per-second benchmarks" and measures agent work instead. The work is a coding job inside a 128K-token prompt, twenty everyday tasks against the 27B, a reasoning-dropout reproduction, three open-ended jobs, and only then throughput.

His three headline results:
- The 128K coding job "passed all twelve tests, as did four concurrent copies of it".
- Everyday tasks finished "up to 3.8× as fast" as on the 27B at each model's default effort, "with two fewer passes out of sixty".
- "How the agent client handles conversation history made a large difference to how often the model kept reasoning on later turns."

The last is the most transferable. When the client drops past reasoning, Qwen4 stops reasoning on most later turns. The author attributes this to the chat template. It is a single-operator study with three runs per setting at most.

## Key claims

### Long-context coding and concurrency

- The task was a Python ledger library with **12** tests, **5** hidden. Every run used high effort, sent reasoning back, and capped replies at **32,768** tokens.
- Discovering the project through tools took **22** turns and **84.0 s**. With the files inside a **127,997**-token prompt it took **8** turns and **79.8 s**, using **696** reasoning tokens against **1,987**.
- Two concurrent copies took **62.4** and **49.8 s**. Four took **64.4**, **71.1**, **75.7** and **84.7 s**. All passed 12/12, with the 27B resident throughout.
- "The first turn of the 128K run took 55.1 seconds"; later turns took **1.4 to 6.4** seconds. Prefix caching "likely explains" why two copies beat the single run. This is offered as an explanation, not tested.

### Qwen4 against Qwen3.8-27B on everyday jobs

Twenty tasks, three attempts each, against a fixed grader:

| Arm | Passed | Wall | Reasoning tokens |
| --- | --- | --- | --- |
| Qwen4, thinking off | 52/60 | 2.7 min | 0 |
| 27B, thinking off | 53/60 | 2.7 min | 0 |
| Qwen4, low | 53/60 | 6.4 min | 13,500 |
| 27B, low | 57/60 | 16.0 min | 45,600 |
| Qwen4, high (default) | 55/60 | 12.7 min | 32,400 |
| 27B, xhigh (default) | 57/60 | 48.2 min | 104,900 |

- The pre-set bar for a winner was the lower time to a correct answer on **14 of 20** jobs. Qwen4 cleared it with **17** at low and **18** at high. With thinking off, the split was **13** to **7**, so "neither model cleared it".
- "The 27B remained slightly more reliable." Qwen4 overran a 120-word summary limit in **8 of 9** attempts. On an email task it checked the date with a shell command instead of sending the email; the 27B also missed this at its default. With thinking off it failed a rotated-search bug fix and a parallel tool call on all three attempts each.
- Routing only the summary task to the 27B gave **58 of 60**, "scored from the stored results", but still fell short of the 14-job bar. A planning agent in front raised the summary to 1 of 3. It also dropped the email from 1 of 3 to 0 and the bug fix from 3 of 3 to 2.

### Reasoning dropout when the client omits history

- He reproduced a reported vLLM issue (#72149) with a research agent: **48** documents, a report with **13** verifiable facts, **15** runs (five setups × three).
- "Every run produced a correct report and none got stuck in a tool loop."
- With earlier reasoning omitted, Qwen4 returned zero reasoning tokens on most later turns, "typically starting between turns three and seven". Turns with no reasoning:
  - low effort, omitted: **65 to 84%**
  - high effort, omitted: **62 to 74%**
  - low effort, retained: **0 to 43%**
  - high effort, retained: **0 to 4%**
- At high effort with reasoning retained, "only one of 69 turns returned no reasoning tokens".
- Cause, in his words: the explanation "appears to be in Qwen4's chat template". When past assistant messages "arrive without their reasoning, the template inserts empty thinking blocks".
- The worst run, low effort with reasoning omitted, took **49** turns and **1.21 million** input tokens, against **24 to 28** turns with reasoning returned.
- Hermes Agent needs `reasoning_echo: true`. "Some providers reject `reasoning_content`."

### Open-ended jobs

- Three jobs: a homepage redesign (**4** turns, **673** reasoning tokens), a 3D desk scene (**5** turns, **16,345**), and an architecture note (**4** turns, **224**; **15,100** characters).
- Each output had a flaw: a leftover mountain line, a three.js link that 404s so the page loads a fallback, and Mermaid syntax that "some Mermaid versions reject".
- The first redesign attempt failed. Raising the completion budget "from 12K to 32K" and fetching the homepage only once fixed it: "The cap has to hold the thinking and the whole file."

### Throughput, prefill and drafting

- On tonyd2wild's 512-token essay bench, this server does **52.5** tok/s for one request and **111.7 to 113.1** for four. tonyd2wild's vLLM NVFP4 tier (0.62 share) does **48.1** / **140.9**, and the TensorFold tiers do **59.7** / **146.6** and **78.2** / **166.4**.
- Time to first token at 8K / 128K / 250K was **2.6 / 43.7 / 89.0 s** for code. Decode "fell by less than 5%" (code **59.1 to 56.9** tok/s). "The prefill is the wait, whatever the decode speed."
- Mia's TensorFold recipe, with the box to itself, reports **131,121** tokens to first token in **26.59 s**.
- Compared with one-token MTP, three-token MTP gave **+20.6%** on code, **+27%** on structured output and **−9.3%** on the essay. DFlash2 gave **+29%**, **+42%** and **−9 to −18%**. He keeps one-token MTP as "a reasonable compromise" for a mixed workload.
- Setup details:
  - pinned `vllm/vllm-openai:qwen4` image, because "vLLM 0.35.0 can't load this checkpoint"
  - **262,144**-token context, FP8 KV cache
  - `medium` effort "returns HTTP 400"
- GPQA Diamond scored **172** with the image's pico kernels and **174** without, "a gap inside one run's sampling error".

## Why it matters

This is the first agent-workload study of Qwen4 in the vault on shared, memory-constrained local hardware. It adds a client-side cause to the effort findings on [[Reasoning Effort Control]]. [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]] found the model "copies whether to think from its own history". Anand shows the client can *erase* that history and switch reasoning off on 62–84% of turns, and that retaining it restores reasoning at high effort. Effort is a setting the client honours or quietly undoes, not just a request parameter.

The everyday comparison is also a rare pre-registered speed-versus-reliability result. Qwen4 is much faster but slightly less reliable. Simple routing or planning fixes did not close the gap, which bears on [[Model Routing]]. The throughput section argues against judging local serving by decode speed, because prefill dominates long-context agent latency (see [[LLM Inference]] and [[Speculative Decoding]]).

## Tensions / open questions

- **The sample size is small.** There are three attempts per task and three runs per dropout setup. The −2/60 and −4/60 reliability gaps are within a few attempts.
- **The chat-template explanation is inferred**, not traced in code ("appears to be"). It fits Khare's history-copying finding, but neither isolates the template.
- **Prefix caching as the reason two copies beat one is untested.**
- **Dropout did not hurt accuracy here.** All reports were correct, which contrasts with the vLLM issue's reported tool loops. The cost appeared as turns and input tokens in one worst case.
- **The throughput comparisons differ in memory share.** His server has 0.50 and the 27B is resident; the community numbers come from different conditions.
- **The capture's "roughly 3 billion" active parameters per token** is the name-level figure. The Hugging Face launch post gives ~3.8B.

## Affected pages

- [[Reasoning Effort Control]]
- [[Qwen]]
- [[Speculative Decoding]]
- [[Coding Agent Harness]]
- [[NVIDIA]]

## Raw capture

- [[knowledge-base/raw/sources/Beyond tokens per second Qwen4-35B-A3B on a GB10]]

## Citations

- Canonical URL: <https://runtimenotes.com/blog/beyond-tokens-per-second-qwen4-35b-a3b-on-a-gb10/>
- By Anand D N on runtimenotes.com, published December 12, 2026; captured December 15, 2026 (the captured link carried a `utm_source=tldrai` parameter, removed here).

## Related pages

- [[Qwen]]
- [[Reasoning Effort Control]]
- [[Siddhant Khare - Nine Strange Things Qwen4 Did on One Rented GPU]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Mikael - Local LLM Development Is Here]]
- [[Speculative Decoding]]
- [[LLM Inference]]
- [[KV Cache]]
- [[Inference Serving Engines]]
- [[Coding Agent Harness]]
- [[Model Routing]]
- [[Nous Research]]
- [[NVIDIA]]
- [[On-Device Reasoning]]
