---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-29-kekalainen-three-levels-ai-independence
source_title: "Three levels of AI independence: from open-weight models to open source software and hardware"
source_author: "Otto Kekäläinen"
source_url: "https://optimizedbyotto.com/post/three-levels-of-ai-independence/"
tags:
  - source/summary
  - open-weights
  - local-inference
  - open-hardware
  - qwen
source_ids:
  - src-2026-12-29-kekalainen-three-levels-ai-independence
status: active
---

# Otto Kekäläinen - Three Levels of AI Independence

## Summary

This is a personal blog essay by Otto Kekäläinen. It mixes an argument with a first-person hardware
report. He holds that "refusing to use AI at all isn’t really practical", so "we should find and
promote good ways to use AI". He then ranks three steps towards independence from AI vendors, each
costing more effort than the last:

1. open-weight models;
2. open source software;
3. open hardware.

The second half reports his own experience at level 3. He ran Qwen4-35B-A3B on a RISC-V board that
draws about as much power as a laptop. It was usable for background work but not for chat, and it
took a day to finish GPQA Diamond. All measurements are his own, on one device, without a stated
method.

He discloses an interest at level 1: Aivantage.fi, a Finnish company "which I co-founded", offers
open-weight models to business customers.

## Key claims

### Why independence matters

- He says frontier labs' stories about "rogue AI" "seem to stem more from their need to promote
  themselves than from a desire to highlight the actual immediate and concrete risks".
- His own concerns are different:
  - skill atrophy among less eager users;
  - "The more capable the AI models are, the higher the risk of centralization of power and
    incentives that corrupt it."

### The three levels

His table gives each level an action, an effort, a cost and a gain:

| Level | What you do | Effort | What you gain |
| --- | --- | --- | --- |
| 1: Open-weight models | Use them, "for example through a hosted service" | "Low: attainable for anyone" | "Freedom to switch models, and habits that aren’t tied to a closed ecosystem" |
| 2: Open source software | "Run your AI tools on Linux with an open harness and chat app" | "Medium: some time spent testing software" | "No vendor lock-in, and software you can customize" |
| 3: Open hardware | "Run the AI on your own open hardware" | "High: essentially maintaining your own Linux server" | "Full control, with everything local and usable offline" |

The costs run from "An affordable service fee" through "Mostly your time" to "Buying the device, plus
your time".

**Level 1.**

- He writes that "the best open-weight models are not far behind the closed frontier models", citing
  linked leaderboards.
- He names DeepSeek, Kimi, GLM, Qwen, Muse and Mistral. As hosts he names Aivantage.fi, OpenRouter.ai,
  Venice.ai and Inferact.
- Allen AI goes further and "publishes the full training pipeline".
- His main argument is habit: "Using exclusively one model will teach you to work in a specific way and
  create lock-in through habit."

**Level 2.**

- He says closed labs seek "a double lock-in to both the models and all the software harnesses around
  them".
- He suggests open harnesses (Pi, OpenCode, OpenClaw or Hermes) and chat apps (LibreChat, AnythingLLM,
  Jan).
- He argues openness now matters to non-programmers too: "You can easily point modern LLMs at any
  piece of software and ask them to customize it for you, even if you don’t know how to program at
  all."

**Level 3.**

- Tools such as Jan, Ollama and llama.cpp "make it possible to run small models on your current
  hardware". However, "to get reasonable performance on a large language model (LLM), specialized or
  latest generation hardware is needed".
- His summary line: "There is no cloud — only other people’s computers."

### The RISC-V board

**The hardware**

- The DC-ROMA RISC-V Mainboard III is built on the SpacemiT K3. The K3 "is advertised at up to 60
  TOPS of AI performance (INT4, sparse)".
- DeepComputing fitted it with "32 GB of RAM and a 1 TB SSD". It can sit in an enclosure or in a
  Framework laptop.
- The text says it "draws only 30W when running at full load". The photo caption reads "a 20W draw,
  with the peak being 30W".

**How open it is.** The K3 "is not fully open hardware": "the instruction set is open, but the chip
itself is SpacemiT’s own design, and as far as I can tell the design files of the chip are not
public". SpacemiT does publish a user manual, a hardware design guide and reference schematics.

**What it can run**

- Speed:
  - Qwen4-35B-A3B, "the largest practical model it can run", runs "at about 10 tokens per second".
  - That "is not enough for interactive chat use, but it is enough to run various background
    tasks".
  - A screenshot caption shows llama.cpp "generating 11.2 tokens per second".
- GPQA Diamond: "using Q4_0 quantization and xhigh reasoning", the model "was able to score above
  80% — on par with Claude Opus 4.1 from mid-2025 on this benchmark. It just took a day to complete
  it."

**The costs**

- "The initial shipment of this device was delayed by over half a year".
- He reported "several firmware and hardware issues that still need to be resolved before this can
  be recommended for general use".
- He has "tens of custom patches for llama.cpp and other pieces of the software stack".

**What he gains.** He lists:

- inspecting and modifying every layer;
- offline use;
- running "off a battery even in a power blackout";
- no "excessive noise or water use for cooling".

### Conclusion

- Level 1 "just boils down to a single purchase decision".
- Level 3 "is something that perhaps only one person per family, neighborhood or organization will do".
- He "would much rather live in a world where every neighborhood had its own local AI machine". In his
  view, distributed systems trade efficiency for resiliency.

## Why it matters

- **Open weights are only the first level.** For [[Open Model Ecosystems]], the essay separates open
  weights from openness of the software and hardware beneath them. It prices each step in effort.
  - Level 1 is explicitly hosted, which matches the vault's existing point that open weights and
    local inference are different things.
  - It also names the lock-ins a weights licence does not touch: habits, harnesses and chips.
- **A low-power local operating point.** For [[On-Device Reasoning]], it adds a first-hand case: a
  30W-class RISC-V board running a 35B-A3B model at about 10 tokens a second, judged fine for
  background tasks and too slow for chat. That sits below the 20 to 30 tokens a second that
  [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]] calls "a real tool".
- **A quantized accuracy point for Qwen4.** For [[Qwen]], it gives an accuracy figure under
  quantization: Q4_0 at xhigh scored "above 80%" on GPQA Diamond. The vault's launch-card figure for
  the unquantized model is 86.9%.

## Tensions / open questions

- **The measurements are informal.**
  - There is one device and, as described, one GPQA run, with no exact score.
  - He does not name the GPQA harness.
  - His GPQA comparison with Claude Opus 4.1 gives no figure for Opus 4.1.
  - The 10 tokens a second has no prompt length, context or workload. The screenshot shows 11.2.
- **The GPQA results cannot be ranked.** "Above 80%" is a lower bound, not an exact score. It
  cannot establish a gap from the 86.9% on Qwen's card or the 87.1% Fermion measured at 16-bit.
  The different harnesses and reasoning settings also prevent attributing a difference to quantization.
- **How it fits is unexplained.** The post does not give the Q4_0 file size or say how the model fits
  beside the system in 32 GB of RAM.
  - Elsewhere, Fermion puts Qwen4 at "56.8B parameters in all".
  - Hartford's Q4_K_M build is 36 GB.
  - The launch post notes that a runtime supports "PLE offloading to SSD", but the essay does not
    say whether llama.cpp did anything similar here.
- **The power figures disagree.** The text says 30W "at full load"; the caption shows 20W with a 30W
  peak. The 60 TOPS figure is advertised and sparse INT4, and his measured speed is not tied to it.
- **Openness is partial.** The board is open at the instruction-set level only.
- **The author has a stake.** His level-1 argument promotes hosted open-weight services, and he
  co-founded one. He discloses this.

## Affected pages

- [[Open Model Ecosystems]]
- [[On-Device Reasoning]]
- [[Qwen]]

## Raw capture

- [[knowledge-base/raw/sources/Three levels of AI independence from open-weight models to open source software and hardware]]

## Citations

- Canonical URL: <https://optimizedbyotto.com/post/three-levels-of-ai-independence/>. The captured
  link carried a `utm_source=tldrnewsletter` parameter, removed here.
- Published December 29, 2026 and captured December 30, 2026. The source ID uses the publication date.
- Author: Otto Kekäläinen, as captured.
- Comparison figures from other vault sources:
  - Qwen4's 86.9% GPQA Diamond figure and the 36 GB Q4_K_M build come from
    [[Eric Hartford - Local AI Is Going to Be the Daily Driver]].
  - The 87.1% figure and the 56.8B parameter count come from
    [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]].
  - The "PLE offloading to SSD" quote comes from
    [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]].
  - The "a real tool" quote comes from
    [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]].

## Related pages

- [[Eric Hartford - Local AI Is Going to Be the Daily Driver]]
- [[Ali Zahid Raja - Your Model Doesn't Have to Fit in Your GPU Anymore]]
- [[Hugging Face - Welcome Qwen 4 - Cutting-Edge Intelligence On-Device]]
- [[Fermion Research - Neutrino-2 Frontier 26B Reasoning in 4.8 GB]]
- [[Alpha Signal - Why 2027 Can Be the Breakout Year for Local AI]]
- [[Open Model Ecosystems]]
- [[On-Device Reasoning]]
- [[Qwen]]
- [[Model Quantization and Efficiency]]
