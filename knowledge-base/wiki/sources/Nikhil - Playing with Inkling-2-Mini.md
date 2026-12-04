---
type: source-summary
created: 2026-12-04
updated: 2026-12-04
source_id: src-2026-12-02-rnikhil-inkling-2-mini
source_title: "Playing with Inkling-2-Mini, a small open source model"
source_author: "Nikhil (rnikhil.com; recovered from the site's About page)"
source_url: "https://rnikhil.com/2026/12/02/playing-with-inkling-mini"
tags:
  - source/summary
  - lora
  - fine-tuning
  - local-models
  - distillation
source_ids:
  - src-2026-12-02-rnikhil-inkling-2-mini
status: active
---

# Playing with Inkling-2-Mini, a small open source model

## Summary

A short personal blog post. The author reproduces a third party's LoRA fine-tune of
**Inkling-2-Mini** that writes tweets which sound human. He trains it through Tinker, the
fine-tuning API of [[Thinking Machines]], then gets the result running locally on a Mac.

The trigger was a tweet by Jacob Posel claiming that an Inkling-2-Mini LoRA trained on **619** real
human tweets could "beat Opus at sounding human", backed by screenshots from the Pangram AI-text
detector. Posel shared only a Tinker checkpoint, not weights. The author therefore retrained from
Posel's published data, slop-checker scripts and methodology. This time he saved a downloadable
adapter, merged it into the base model and quantized it, ending with a local tweet writer.

All of it is anecdotal: one user, one task, a small test set, scored by a checker that is most
likely the one used to filter the training drafts.

## Key claims

### The recipe

- **Training on Tinker.** The author used Tinker's API and "Jacob's recipe", the `METHODOLOGY.md`
  in Posel's Hugging Face repo.
  1. He trained a LoRA for **3** passes over the **619** rough-notes-to-tweet pairs, followed by "a
     distillation pass".
  2. Tinker lets you sample a checkpoint you cannot download, so he drew drafts from Posel's.
  3. He kept the **567** drafts that passed Posel's slop checker and "still said what the rough notes
     said".
  4. He trained **2** more passes on those drafts mixed with the real tweets.
- **Cost.** The run cost "about $0.80" in Tinker credits. The author says the figure was "mistyped
  in my tweet".
- **Sampling a closed checkpoint.** In effect the author distilled from a checkpoint he could not
  download, which is a small, informal instance of [[Knowledge Distillation]].

### Getting it onto a laptop

- **The adapter.** The downloaded LoRA adapter was "about 1.4GB". Ollama would not load it natively.
- **Conversion.** The author merged the adapter into the base model, converted it to GGUF with
  llama.cpp and quantized it to Q8. The result is published on Hugging Face.
- **Model size and speed.** "The base is 26B parameters, but only ~3.5-5B are active per token
  (mixture of experts)." It uses "~31GB of RAM" and runs at "about 27 tok/sec" on a 48GB M5 Pro.

### How well it works

- **Checker results.** On **71** tweets from **10** authors the model had not seen, **58** came back
  clean on the checker; "his original got 62 correct".
- **The checker is probably the training filter.** The post refers only to "the checker", which
  in context is most likely Posel's slop checker, used to filter the training drafts. It is
  therefore probably not an independent measure of human-likeness.
- **Failure modes.** "It does sometimes make up facts though." It is "great at writing short tweets
  but sucks at anything long". The author advises fact-checking numbers and sampling at several
  temperatures.

### The author's broader takeaway

He had underrated "how far the local small model ecosystem has come in the last 2 years" and
expects phone-sized models "getting fine-tuned on the fly". This is the author's opinion, not a
finding.

## Why it matters

This is the vault's first record of **Inkling-2-Mini** and of Tinker used end to end by an outsider.
It shows a closed-checkpoint fine-tuning service and local open deployment fitting together. A
hosted LoRA can be distilled through sampling, retrained cheaply and exported, after which the merged
model runs on a laptop with no service dependency. It is also a concrete local-deployment datapoint
for an MoE base whose active parameter count is far below its stored count.

## Tensions / open questions

- **Who makes Inkling-2-Mini.** The capture never names the maker. The link to
  [[Thinking Machines]] rests on Tinker being that lab's service and on the vault's existing Inkling
  pages ([[ByteByteGo - The New American AI Model Designed to Be Customized]],
  [[Thinking Machines - End-to-End 4-Bit Training]]). How "Mini" relates to Inkling 2 Small is not
  stated.
- **Adapter size.** The "about 1.4GB" adapter contrasts with
  [[Shashank Shekhar - The State of Post-Training Systems]], which says a Tinker LoRA adapter is
  "tens of megabytes". Rank, target modules or save format could explain the gap; the post does not
  say.
- **No baseline.** The post gives no comparison with the untuned base or with a human-written
  baseline. "Beat Opus" is Posel's claim, relayed here, not a test the author ran.
- **Active parameters.** The figure is given as a range ("~3.5-5B"), not a single number.

## Affected pages

- [[Thinking Machines]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Open Model Ecosystems]]

## Raw capture

- [[knowledge-base/raw/sources/Playing with Inkling-2-Mini, a small open source model]]

## Citations

- Canonical URL: <https://rnikhil.com/2026/12/02/playing-with-inkling-mini>
- Published December 2, 2026 (the date in the frontmatter and the URL); captured December 4, 2026.
- **Author.** The capture's `author` field is empty. A read-only fetch of the site's About page
  (`rnikhil.com/about`) recovered the first name, "Hey, I am Nikhil", and nothing more. The Hugging
  Face username is `rnikhilcom`. No figures were imported from the web fetch.
- **Third-party references.** Posel's tweet and his `poseljacob/Inkling-2-Mini-tweet-v5`
  repository are cited by the author, not ingested here.

## Related pages

- [[Thinking Machines]]
- [[Parameter-Efficient Fine-Tuning]]
- [[Open Model Ecosystems]]
- [[Knowledge Distillation]]
- [[Small Language Models]]
- [[Model Quantization and Efficiency]]
- [[ByteByteGo - The New American AI Model Designed to Be Customized]]
- [[Thinking Machines - End-to-End 4-Bit Training]]
- [[Shashank Shekhar - The State of Post-Training Systems]]
