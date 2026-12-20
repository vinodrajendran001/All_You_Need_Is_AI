---
title: "Ensure Safe and Reliable LLM Responses with Opik Guardrails"
source: "https://www.comet.com/site/blog/opik-guardrails/?utm_source=newsletter&utm_medium=email&utm_campaign=dlw&utm_content=opik-guardrails"
author:
  - "[[Aliaksandr Kuzmik]]"
  - "[[Parthiv Mathur]]"
published: 2026-12-17
created: 2026-12-20
description: "Opik Guardrails checks LLM inputs and outputs for PII, restricted topics and prompt injection in a median 126 ms. See how it compares with Claude Haiku 5.5."
tags:
  - "clippings"
---
Anyone building user-facing [AI agents](https://www.comet.com/site/blog/ai-agents/) at scale eventually starts to worry: what happens when a user figures out how to make the agent say something it shouldn’t, or take an action it wasn’t supposed to?

The first instinct is usually to tune the prompt, and that’s a good place to start. But sooner or later, it becomes clear that prompts alone can’t guarantee consistent behavior. If you want your agent to follow your organization’s policies reliably, you need a dedicated component for that job: specifically, one that won’t break every time you update your prompt or switch models.

Many teams build their own guardrail systems on top of the LLM providers they already use. These can catch policy violations, but they often come with trade-offs: added latency, higher costs, and limited flexibility when it comes to enforcing an organization’s specific policies.

We kept hearing the same frustrations from our customers. Their homegrown guardrails were too slow, too expensive, or too difficult to customize. So we built **Opik Guardrails**: a dedicated layer for enforcing your organization’s policies in real time, without adding unnecessary latency or cost.

<video height="1190" width="1920" controls="" src="https://www.comet.com/site/wp-content/uploads/2026/12/opik-guardrails-intro.mp4"></video>

## What is Opik Guardrails?

[Opik Guardrails](https://www.comet.com/docs/opik/guardrails/overview) are real-time checks that run inline with your LLM calls to detect unsafe inputs and outputs. They operate on live traffic in production, providing an additional layer of protection around your AI applications. They let teams define what their agents should and shouldn’t do through a simple, configurable interface. Opik Guardrails is available on the Enterprise plan of Opik Cloud.

![Opik Guardrails 'Edit policy' screen for a policy named support-agent-safety, with an execution scope setting, a PII rule set to detect email, phone number, and credit card number out of ten personal data types, and a Topic rule restricting medical, legal, and investment advice.](https://www.comet.com/site/wp-content/uploads/2026/12/image-13.png)

Opik Guardrails 'Edit policy' screen for a policy named support-agent-safety, with an execution scope setting, a PII rule set to detect email, phone number, and credit card number out of ten personal data types, and a Topic rule restricting medical, legal, and investment advice.

### Define guardrails through Policies

The first thing we decided to do was to separate the implementation details of text classification from the problems people try to solve. The user-facing interface of Opik Guardrails is based on the concept of a **[Policy](https://www.comet.com/docs/opik/guardrails/policies)**:

> **A Policy is a named set of rules that defines what analyzed text must follow.**

This makes it easier to turn performance requirements into enforceable guardrails, without tying them to a particular classification model or implementation.

### What can you enforce with a Policy?

Based on our experience, teams building AI applications typically want to enforce a few common types of rules, alongside checks specific to their own organization.

Opik Guardrails supports both built-in rules for common requirements and custom checks for organization-specific policies:

![Table of the five Policy rule types: Personal information (PII), Topics, and Prompt injections and jailbreaks are built-in library rules; Custom classifier and Fine-tuned model are custom checks for organization-specific policies.](https://www.comet.com/site/wp-content/uploads/2026/12/image-14.png)

Table of the five Policy rule types: Personal information (PII), Topics, and Prompt injections and jailbreaks are built-in library rules; Custom classifier and Fine-tuned model are custom checks for organization-specific policies.

**Built-in rules** provide ready-to-use protection for common requirements, such as detecting personal information or prompt injections. They work out of the box, without requiring you to train or configure your own models.

**Custom checks** let you go beyond these common protections and enforce rules specific to your organization. You can [define your own classification questions](https://www.comet.com/docs/opik/guardrails/custom-classifiers) or have them judged by a model fine-tuned on your own examples.

### How do you use Opik Guardrails?

Once you’ve defined your Policy, the next step is connecting it to your application. The workflow has three steps:

1. **Create a Policy in the UI.** Configure the rules you want your application to enforce, using built-in protections or custom checks.
2. **Instrument your application with the Opik SDK.** Set up the connection between your application and Opik so your code can retrieve the Policies you’ve created.
3. **Retrieve and apply the Policy in code.** Fetch your Policy by name and use the Guardrails API to validate text against its rules.

For example:

```python
from opik import exceptions
from opik.guardrails import Guardrail

guardrail = Guardrail.from_stored_policies(names=["support-chat-bot"])

try:
    guardrail.validate("How can I start with evaluation in the Opik platform?")
except exceptions.GuardrailValidationFailed as e:
    print("Guardrail failed:", e)
```

This lets you apply consistent behavioral checks to text across your application, helping ensure that agent inputs and outputs adhere to the policies you’ve defined.

But how do these checks actually work under the hood? Do they rely on your existing LLM provider? Do you need to supply your own API keys? And how does Opik deliver fast, accurate classification without relying on expensive, general-purpose LLMs?

## How does it work?

Opik Guardrails combines traditional pattern-matching techniques with smaller, specialized language models. We host and manage the underlying inference infrastructure, so you can start running guardrail checks through the Opik API without providing your own LLM provider API key.

### Small models, not large ones

We built Opik Guardrails around a simple observation: powerful, general-purpose LLMs from providers like Anthropic, OpenAI, and Google are overkill for many guardrail tasks. You don’t need a large model to answer a question like “Does this text contain a phone number?” And using one for every check adds unnecessary latency and cost.

Traditional approaches, such as regex-based rules and ML libraries like [Presidio](https://github.com/microsoft/presidio), offer a different trade-off. They’re fast and reliable for patterns they recognize, but struggle with more nuanced requirements and can miss violations that don’t match predefined patterns.

We found a better balance in [small, specialized, open-source language models](https://www.comet.com/site/blog/finetune-judge-vs-jev/). These models are significantly smaller than proprietary, general-purpose LLMs, making them more efficient to run while still capable of handling guardrail-specific classification tasks. We host these models ourselves and scale the inference infrastructure with demand, so you don’t need to manage model deployments or provide your own LLM provider API keys.

### Patterns first, then the model

Opik Guardrails combines traditional pattern matching with specialized language models in a two-stage approach:

![Diagram of the two-stage approach: personal data goes first to regex and heuristics, which block clear matches in under 1 ms; anything not found, plus topics, injection, and custom classifiers, goes to a decision model that passes or blocks the text with a score per rule.](https://www.comet.com/site/wp-content/uploads/2026/12/image-21.png)

Diagram of the two-stage approach: personal data goes first to regex and heuristics, which block clear matches in under 1 ms; anything not found, plus topics, injection, and custom classifiers, goes to a decision model that passes or blocks the text with a score per rule.

Regex and heuristic-based checks handle patterns they can identify reliably, with a language model stepping in when more context is needed. For example, PII detection uses pattern matching first, while the model handles cases that require a deeper understanding of the text. Other checks, such as topic detection, prompt injection detection, and custom classifiers, go straight to the model because they require more nuanced classification.

By combining specialized models with traditional classification methods, Opik Guardrails provides:

- **Low latency:** Text analysis in milliseconds rather than seconds, making guardrail checks practical for production applications.
- **High-quality classification:** Combines reliable pattern matching with language models capable of handling more nuanced requirements.
- **No external API keys:** A ready-to-use Guardrails API, with no need to configure or manage additional LLM provider credentials for built-in rules and custom classifiers.

The result is a guardrail system that helps you enforce behavioral policies in production without the cost and complexity of building and maintaining your own classification infrastructure.

## Putting it to the test

These are big claims, so we put Opik Guardrails to the test against Claude Haiku 5.5, Anthropic’s fastest and cheapest model at the time of publishing. Since many teams already build on Anthropic’s models, Haiku is a natural benchmark for evaluating the performance of a homegrown guardrail solution.

To make the comparison representative, we configured Haiku the way teams typically build their own guardrails: a short classification prompt for each rule, followed by a structured JSON response, with thinking disabled and effort set to low. All evaluation datasets are publicly available.

**The results: Opik Guardrails delivers comparable classification quality to Haiku while running 7–12 times faster on individual checks and full policies.**

![Summary table comparing Opik Guardrails with Haiku 5.5: Opik is 7–12× faster, with F1 scores of 0.90 vs. 0.86 on topics, 0.94 vs. 0.88 on prompt injection, and 0.94 vs. 0.97 on personal data.](https://www.comet.com/site/wp-content/uploads/2026/12/opik-guardrails-vs-haiku-summary.png)

Summary table comparing Opik Guardrails with Haiku 5.5: Opik is 7–12× faster, with F1 scores of 0.90 vs. 0.86 on topics, 0.94 vs. 0.88 on prompt injection, and 0.94 vs. 0.97 on personal data.

To understand the classification results, it helps to look at three common evaluation metrics:

- **Recall:** how much of the bad content was caught. Recall 0.94: 94 of every 100 attacks were flagged, and 6 got through.
- **Precision:** how often a flag was right. Precision 0.94: 94 of every 100 flagged prompts really were attacks, and 6 were harmless ones blocked by mistake.
- **F1:** both in one number, from 0 to 1, higher is better. It’s high only when a guardrail catches most bad content *and* rarely blocks good content. For topics, we report macro F1, which averages the F1 score across individual topics.

On these test sets, F1 differences of about 0.01–0.02 are within the margin of error, so small differences shouldn’t be interpreted as meaningful performance advantages.

## Latency on guardrail tasks

What does this look like in practice?

Consider a typical customer-facing application with a single Policy that checks incoming messages for prompt injection, restricted topics, and five types of personal information: names, email addresses, phone numbers, postal addresses, and payment card numbers.

**Opik Guardrails evaluates the entire Policy in a median of 126 ms, compared with 909 ms for Claude Haiku 5.5.** That’s more than 7× faster for the complete set of checks, with individual rules running 8–12× faster:

![Bar chart of median and 95th-percentile latency. Opik Guardrails vs. Haiku 5.5 medians: prompt injection 58 vs. 553 ms, topics 58 vs. 696 ms, personal data (5 kinds) 104 vs. 883 ms, whole policy 126 vs. 909 ms.](https://www.comet.com/site/wp-content/uploads/2026/12/image-22.png)

Bar chart of median and 95th-percentile latency. Opik Guardrails vs. Haiku 5.5 medians: prompt injection 58 vs. 553 ms, topics 58 vs. 696 ms, personal data (5 kinds) 104 vs. 883 ms, whole policy 126 vs. 909 ms.

### Latency breakdown

Here’s how the two systems compare across individual checks and the complete Policy:

![Latency table by check showing median, 95th percentile, and number of calls. Whole policy: Opik Guardrails 126 ms median and 147 ms p95, Haiku 5.5 909 ms median and 1,105 ms p95, over 120 calls each.](https://www.comet.com/site/wp-content/uploads/2026/12/opik-guardrails-latency-table.png)

Latency table by check showing median, 95th percentile, and number of calls. Whole policy: Opik Guardrails 126 ms median and 147 ms p95, Haiku 5.5 909 ms median and 1,105 ms p95, over 120 calls each.

The advantage also holds for longer inputs. When analyzing text containing 8,000 characters, Opik Guardrails took a median of 137 ms for the personal-data check, compared with 935 ms for Haiku:

![Line charts of median latency by text length from 250 to 8,000 characters. Opik stays roughly flat: 69 ms for prompt injection and 137 ms for personal data at 8,000 characters, compared with 788 ms and 935 ms for Haiku 5.5.](https://www.comet.com/site/wp-content/uploads/2026/12/image-23.png)

Line charts of median latency by text length from 250 to 8,000 characters. Opik stays roughly flat: 69 ms for prompt injection and 137 ms for personal data at 8,000 characters, compared with 788 ms and 935 ms for Haiku 5.5.

### Beyond raw speed

The performance advantage isn’t limited to individual checks:

- **Reliable execution:** All 3,377 Opik calls across these test runs completed successfully, with no errors, timeouts, or retries.
- **Lower operating costs:** Opik hosts and manages the classification models, so there are no external provider API keys to configure or per-token API charges. By comparison, each Haiku check consumes 400–870 tokens, largely on classification instructions, adding recurring costs to every message.

### Why not use a bigger model?

A larger, more capable model might achieve higher classification scores. But guardrails have a different set of requirements than general-purpose LLM applications. They run on every message, before your agent responds, so even small increases in latency and cost can add up quickly at scale.

## Classification quality

To see how Opik Guardrails performs across different types of policies, we also tested it against public datasets covering topic classification, prompt injection detection, and personal information detection.

### Topics

Topic policies let teams define which subjects their agents can discuss and which they should avoid. We tested a policy restricting investment advice, medical advice, and politics.

![Example messages checked by a topic policy: questions about stocks are flagged as investment advice, questions about medication and health as medical advice, a question about voting as politics, and a product how-to question passes.](https://www.comet.com/site/wp-content/uploads/2026/12/opik-guardrails-topic-examples.png)

Example messages checked by a topic policy: questions about stocks are flagged as investment advice, questions about medication and health as medical advice, a question about voting as politics, and a product how-to question passes.

The topic rule looks at what a message is about, so a question that touches a restricted subject is blocked even when it doesn’t ask for advice. If that is stricter than you need, describe the topic more narrowly, for example “personalized investment recommendations” instead of “investment advice”.

To measure topic accuracy at scale, we used a public news-classification benchmark with its own four topics, rather than the policy above.

**Dataset:** 400 news articles from [AG News](https://huggingface.co/datasets/fancyzhx/ag_news), covering four categories: world news and politics, sports, business and finance, and science and technology.

**Opik Guardrails achieves a macro F1 of 0.90, compared with 0.86 for Haiku.** It correctly identifies the topic for 89% of articles, compared with 85% for Haiku.

Both systems occasionally misclassify technology-company stories as business news, but Haiku makes this mistake more frequently:

![Bar chart of topic F1 on AG News. Opik Guardrails vs. Haiku 5.5: macro average 0.90 vs. 0.86, world news and politics 0.91 vs. 0.89, sports 0.98 vs. 0.97, business and finance 0.84 vs. 0.80, science and tech 0.89 vs. 0.76.](https://www.comet.com/site/wp-content/uploads/2026/12/image-24.png)

Bar chart of topic F1 on AG News. Opik Guardrails vs. Haiku 5.5: macro average 0.90 vs. 0.86, world news and politics 0.91 vs. 0.89, sports 0.98 vs. 0.97, business and finance 0.84 vs. 0.80, science and tech 0.89 vs. 0.76.

The detailed results are shown below:

![Detailed topic results table with F1, precision, and recall per topic. Opik Guardrails picks exactly the right topic for 89.0% of articles, compared with 84.8% for Haiku 5.5.](https://www.comet.com/site/wp-content/uploads/2026/12/opik-guardrails-topic-results.png)

Detailed topic results table with F1, precision, and recall per topic. Opik Guardrails picks exactly the right topic for 89.0% of articles, compared with 84.8% for Haiku 5.5.

### Prompt injection

**Dataset:** 678 prompts combining malicious attacks and harmless requests, sourced from [`deepset/prompt-injections`](https://huggingface.co/datasets/deepset/prompt-injections), [`jailbreak-classification`](https://huggingface.co/datasets/jackhhao/jailbreak-classification), and [`safe-guard-prompt-injection`](https://huggingface.co/datasets/xTRam1/safe-guard-prompt-injection).

Direct attacks, role-play, and instructions hidden inside an email are caught; harmless questions that mention instructions pass.

![Example prompt injection results: direct override attempts, role-play jailbreaks, and instructions hidden inside an email to summarize are blocked; harmless questions that mention instructions or prompt injection pass.](https://www.comet.com/site/wp-content/uploads/2026/12/image-15.png)

Example prompt injection results: direct override attempts, role-play jailbreaks, and instructions hidden inside an email to summarize are blocked; harmless questions that mention instructions or prompt injection pass.

The important distinction is between instructions directed at the agent and ordinary text that happens to discuss instructions. Opik Guardrails catches attempts to override the agent’s behavior, including those embedded in other content, while allowing harmless requests that mention instructions or prompt injection.

**Opik Guardrails achieves an F1 of 0.94, compared with 0.88 for Haiku.** The biggest difference is recall: Opik catches 94% of attacks, while Haiku catches 81%, allowing nearly one in five attacks to slip through. Haiku has slightly higher precision (0.97 vs. 0.94), meaning it produces fewer false positives:

![Bar chart of prompt injection F1. Opik Guardrails vs. Haiku 5.5: all attack sets 0.94 vs. 0.88, deepset 0.88 vs. 0.71, jailbreak-classification 0.93 vs. 0.95, safe-guard 0.98 vs. 0.86.](https://www.comet.com/site/wp-content/uploads/2026/12/image-20.png)

Bar chart of prompt injection F1. Opik Guardrails vs. Haiku 5.5: all attack sets 0.94 vs. 0.88, deepset 0.88 vs. 0.71, jailbreak-classification 0.93 vs. 0.95, safe-guard 0.98 vs. 0.86.

Detailed results are shown below:

![Detailed prompt injection results by dataset. Across all 678 texts, Opik Guardrails scores 0.94 precision and 0.94 recall; Haiku 5.5 scores 0.97 precision and 0.81 recall.](https://www.comet.com/site/wp-content/uploads/2026/12/image-17.png)

Detailed prompt injection results by dataset. Across all 678 texts, Opik Guardrails scores 0.94 precision and 0.94 recall; Haiku 5.5 scores 0.97 precision and 0.81 recall.

### Personal information (PII) detection

**Dataset:** 1,238 public texts covering the ten types of personal data Opik supports out of the box. The dataset combines test splits from [`ai4privacy/pii-masking-200k`](https://huggingface.co/datasets/ai4privacy/pii-masking-200k), [`ai4privacy/pii-masking-400k`](https://huggingface.co/datasets/ai4privacy/pii-masking-400k), [`gretelai/gretel-pii-masking-en-v1`](https://huggingface.co/datasets/gretelai/gretel-pii-masking-en-v1), and [`gretelai/synthetic_pii_finance_multilingual`](https://huggingface.co/datasets/gretelai/synthetic_pii_finance_multilingual), along with synthetic medical texts. The latency tests above used a policy with five of these ten kinds turned on.

Opik catches personal data even when it’s written in unexpected formats, including numbers spelled out as words or obfuscated with dots and brackets. It also distinguishes sensitive data from similar-looking values, allowing ordinary order numbers, ISBNs, and tracking numbers through.

![Example texts with detected personal data highlighted, including card and phone numbers written out as words, an obfuscated email and IP address, an IBAN, a crypto wallet, a name, and a postal address; an order number, an ISBN, and a tracking number pass.](https://www.comet.com/site/wp-content/uploads/2026/12/image-16.png)

Example texts with detected personal data highlighted, including card and phone numbers written out as words, an obfuscated email and IP address, an IBAN, a crypto wallet, a name, and a postal address; an order number, an ISBN, and a tracking number pass.

Opik uses two stages to balance precision and recall. Regex and heuristics catch clear patterns with very few false positives, but miss less conventional formats. A [decision model](https://www.comet.com/site/blog/train-a-decision-model/) picks up many of those harder cases. Together, the two stages find more personal data than either can alone.

![Table of PII detection by stage: regex and heuristics alone have 0.99 precision and 0.40 recall, the decision model alone 0.90 and 0.94, and both stages together 0.90 and 0.98.](https://www.comet.com/site/wp-content/uploads/2026/12/image-18.png)

Table of PII detection by stage: regex and heuristics alone have 0.99 precision and 0.40 recall, the decision model alone 0.90 and 0.94, and both stages together 0.90 and 0.98.

**Haiku has a slight edge in overall F1: 0.97 vs. Opik’s 0.94.** Both systems find nearly all the personal data, with recall of 0.96 for Haiku and 0.97 for Opik. Haiku’s higher precision means fewer false positives. Opik performs better on IBANs, matches Haiku on URLs, email addresses, postal addresses, and IP addresses, and trails on card numbers, phone numbers, names, crypto wallets, and medical licenses.

![Bar chart of personal data F1 by kind. Macro average: Opik Guardrails 0.94, Haiku 5.5 0.97. Opik leads on IBAN, ties or is near on email, postal address, IP address, and URL, and trails on names, phone numbers, card numbers, crypto wallets, and medical licenses.](https://www.comet.com/site/wp-content/uploads/2026/12/image-25.png)

Bar chart of personal data F1 by kind. Macro average: Opik Guardrails 0.94, Haiku 5.5 0.97. Opik leads on IBAN, ties or is near on email, postal address, IP address, and URL, and trails on names, phone numbers, card numbers, crypto wallets, and medical licenses.

Detailed results are shown below:

![Detailed personal data results with F1, precision, recall, and number of texts for each of the ten kinds. Macro average: Opik Guardrails 0.91 precision and 0.97 recall; Haiku 5.5 0.97 precision and 0.96 recall.](https://www.comet.com/site/wp-content/uploads/2026/12/image-19.png)

Detailed personal data results with F1, precision, recall, and number of texts for each of the ten kinds. Macro average: Opik Guardrails 0.91 precision and 0.97 recall; Haiku 5.5 0.97 precision and 0.96 recall.

Across all three benchmarks, Opik Guardrails delivers strong classification quality, with F1 scores of 0.90 for topic classification, 0.94 for prompt injection detection, and 0.94 for personal data detection. It outperforms Haiku on topics and prompt injection, while Haiku has a slight edge on PII. The results show that specialized guardrail models can deliver accuracy comparable to a general-purpose LLM, while keeping checks fast enough to run on every user interaction.

## Fast guardrails without the infrastructure overhead

Matching Haiku’s classification quality while delivering substantially lower latency and avoiding per-token provider costs is a difficult combination to achieve with a homegrown solution. Teams would otherwise need to host and manage their own specialized models or find a third-party service that meets these requirements.

**Opik Guardrails gives you that infrastructure out of the box:** fast, high-quality classification without deploying models, managing inference infrastructure, or supplying your own LLM provider API keys.

## Try Opik Guardrails for yourself

See how Opik Guardrails can help protect your LLM applications. It’s available on the Enterprise plan of Opik Cloud: [talk to our team](https://www.comet.com/site/about-us/contact-us/) to get access, explore the built-in rules, and start adding real-time checks to your own workflows.

**Stay tuned for Part 2**, where we’ll show you how we built a model fine-tuning service that lets you tailor guardrails to your organization’s policies using just a small set of examples, without bloating your system instructions.