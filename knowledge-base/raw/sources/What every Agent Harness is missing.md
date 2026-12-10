---
title: "What every Agent Harness is missing"
source: "https://glass.ramp.com/news/what-every-agent-harness-is-missing"
author:
  - "[[Alexander Osmonov]]"
published: 2026-12-09
created: 2026-12-10
description: "DeepSeek's spatiotemporal composability paper has one practical idea nobody is taking seriously enough: everything in an agent harness should be a plugin."
tags:
  - "clippings"
---
HarnessSessionsToolsLlmRuntimeLoopsSwarms

DeepSeek released one of the most important [papers](https://arxiv.org/abs/2608.25512) of 2026 and as far as I can tell, none of the major harnesses on the market have taken its central idea seriously.

The paper, *A Programming Paradigm for Spatiotemporal Composability*, introduces the concept of **spatiotemporal composability**. It's a rather complicated paper, but the practical idea is straightforward: *everything in the harness is a plugin.*

To get a deeper understanding of the framework, I ported the [Cordis](https://github.com/cordiverse/cordis) library from TypeScript to Python as [Pydis](https://github.com/os-monov/pydis), *which is open source and available for you to explore.*

```
harness = await (
    Harness()
    .plugin(Sessions)
    .plugin(Projection)
    .plugin(SystemPrompt)
    .plugin(Tools)
    .plugin(ToolCalls)
    .plugin(LlmRuntime)
    .plugin(RampRouter, provider_settings)
    .plugin(Loops)
    .plugin(Swarms)
    .build()
)

try:
    session = harness.sessions.create(
        "demo", provider="ramp-router", model=model
    )
    result = await session.run("Explain composability.")
finally:
    await harness.aclose()
```

In the code above, you can see that every part of the harness is composable. More importantly, new functionality can be added independently *of other existing plugins.*

This is an opinionated explanation of why you, as a leader, should care about this and what it means for running your team or business.

## Product vs. Harness

For context, my name is Alex and I lead Laminar, Ramp's custom harness and managed agents platform. Today, our platform runs millions of sessions a day across 100+ agents, including our biggest ones: [Stack](https://ramp.com/stack), [Inspect](https://ramp.com/inspect), and of course [Glass](https://ramp.com/glass). I spend a lot of time working with these teams to make sure they have the primitives to build whatever product experience they want without fighting the runtime.

One of the biggest mistakes people make is perceiving Codex or Claude Code as the entire "harness", as if a product and its harness are the same thing. They aren't.

A harness is the headless for-loop that owns the runtime underneath, ensuring that durability, tool execution, context, and the core primitives for building an agent run smoothly. A product team, on the other hand, leverages those primitives to build the specific experiences they want.

Even though Salesforce relies on a database and a huge amount of its value comes from properly storing customer data, you would never refer to Salesforce as a "database". Separating the two creates a clear separation of concerns, and when you're investigating an agent's trajectory, you need to know which layer is responsible so that you can fix the right thing.

More importantly, if the product team is trying to build something new, the harness itself might have a gap, like pausing a loop for an approval or steering a subagent mid-turn. Rather than hacking around this at the product layer, owning Laminar lets us extend the harness natively to support whatever we are trying to push for in our products.

<svg viewBox="0 0 638 194" role="img" aria-label="You wouldn&#39;t call Salesforce a database: comparing traditional software built on a database with agent software built on a harness"><g style="--step:1" data-ends="salesforce database"><path pathLength="1" d="M151 61L151 117" fill="none" stroke="currentColor"></path><polygon points="151,117 148,111 154,111" fill="none" stroke="currentColor"></polygon><text x="159" y="93" text-anchor="start" fill="currentColor">built on</text></g> <g style="--step:1" data-ends="agent-app harness"><path pathLength="1" d="M487 61L487 117" fill="none" stroke="currentColor"></path><polygon points="487,117 484,111 490,111" fill="none" stroke="currentColor"></polygon><text x="495" y="93" text-anchor="start" fill="currentColor">built on</text></g> <g style="--step:0" data-node="salesforce"><rect x="1" y="1" width="300" height="60" fill="none" stroke="currentColor"></rect><text x="15" y="27" fill="currentColor">Salesforce</text> <text x="15" y="47" fill="currentColor">Traditional software · Product</text></g> <g style="--step:2" data-node="database"><rect x="1" y="117" width="300" height="76" fill="none" stroke="currentColor"></rect><text x="15" y="143" fill="currentColor">Database</text> <text x="15" y="163" fill="currentColor">Stateful runtime</text> <text x="15" y="179" fill="currentColor">Operation: SQL query</text></g> <g style="--step:0" data-node="agent-app"><rect x="337" y="1" width="300" height="60" fill="none" stroke="currentColor"></rect><text x="351" y="27" fill="currentColor">Codex app / Claude Code</text> <text x="351" y="47" fill="currentColor">Agent software · Product</text></g> <g style="--step:2" data-node="harness"><rect x="337" y="117" width="300" height="76" fill="none" stroke="currentColor"></rect><text x="351" y="143" fill="currentColor">Harness</text> <text x="351" y="163" fill="currentColor">Stateful runtime</text> <text x="351" y="179" fill="currentColor">Operation: Model call</text></g></svg>

You wouldn't call Salesforce a database.

## Prepare for the Unexpected

One of the best and worst parts of building in the world of AI is that only a handful of people know what happens next. So when the ground keeps moving underneath you, where should you invest engineering time?

**You invest in a harness that makes changing your mind cheap.**

Half of what we build in harnesses today will either be obsolete with better models or replaced by better patterns. For example, you might spend weeks:

- Rewriting compaction logic, only for 10M-token context windows to make it unnecessary.
- Building Code Mode to orchestrate tool calls in a script, only for models to natively emit DAGs of parallel tool calls.
- Debating how to orchestrate swarms (leader/follower, distributed, parallel), only for one stronger model to beat all of them.

You shouldn't have to rebuild your architecture every time the models get better. You should be able to swap out a plugin, measure performance, and keep building. Investing in this architecture is how Ramp keeps its agents, including Glass, moving as fast as the models do.

## Many teams, One harness is Hard

In an enterprise setting, dozens (if not hundreds) of teams will build agents across a variety of domains, including support, finance, ops, and sales. They should run on a shared harness so that as the platform gets better and gains new capabilities, every team benefits automatically.

<svg viewBox="0 0 638 194" role="img" aria-label="Hundreds of teams, one agent platform: Support, Finance, Operations, and Sales agents with custom plugins built on a shared harness"><g style="--step:1" data-ends="support shared-harness"><path pathLength="1" d="M67 77L67 133" fill="none" stroke="currentColor"></path><polygon points="67,133 64,127 70,127" fill="none" stroke="currentColor"></polygon></g><g style="--step:1" data-ends="finance shared-harness"><path pathLength="1" d="M235 77L235 133" fill="none" stroke="currentColor"></path><polygon points="235,133 232,127 238,127" fill="none" stroke="currentColor"></polygon></g><g style="--step:1" data-ends="ops shared-harness"><path pathLength="1" d="M403 77L403 133" fill="none" stroke="currentColor"></path><polygon points="403,133 400,127 406,127" fill="none" stroke="currentColor"></polygon></g><g style="--step:1" data-ends="sales shared-harness"><path pathLength="1" d="M571 77L571 133" fill="none" stroke="currentColor"></path><polygon points="571,133 568,127 574,127" fill="none" stroke="currentColor"></polygon></g><g style="--step:0" data-node="support"><rect x="1" y="1" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="15" y="27" fill="currentColor">Support</text> <text x="15" y="47" fill="currentColor">Resolution agent</text> <text x="15" y="63" fill="currentColor">Plugin: Escalations</text></g> <g style="--step:0" data-node="finance"><rect x="169" y="1" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="183" y="27" fill="currentColor">Finance</text> <text x="183" y="47" fill="currentColor">Expense agent</text> <text x="183" y="63" fill="currentColor">Plugin: Approval rules</text></g> <g style="--step:0" data-node="ops"><rect x="337" y="1" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="351" y="27" fill="currentColor">Operations</text> <text x="351" y="47" fill="currentColor">Incident agent</text> <text x="351" y="63" fill="currentColor">Plugin: Recovery steps</text></g> <g style="--step:0" data-node="sales"><rect x="505" y="1" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="519" y="27" fill="currentColor">Sales</text> <text x="519" y="47" fill="currentColor">Account agent</text> <text x="519" y="63" fill="currentColor">Plugin: CRM workflows</text></g> <g style="--step:2" data-node="shared-harness"><rect x="1" y="133" width="636" height="60" fill="none" stroke="currentColor"></rect><text x="15" y="159" fill="currentColor">Shared harness</text> <text x="15" y="179" fill="currentColor">Sessions · Tool execution · Context · Permissions · Tracing</text></g></svg>

One team's reusable plugin becomes another team's starting point.

Sharing a foundation doesn't mean every team needs the same behavior. If you've ever built software, you know that the last 20% is the hardest and arguably the most important. If you take an off-the-shelf harness, you get something working fast, and then hit a wall the moment you need it to do something bespoke to your organization. Your requirements don't fit the built-in behavior, and the harness doesn't have the flexibility you need. You send feedback to your vendor, and they tell you, "It's on the roadmap."

[Aaron Levie](https://x.com/levie/status/2127123010494865813) put it well:

> Platforms will emerge for solving agent swarms and background agents in almost every domain of work. There will certainly be overlap architecturally between these systems, but there is a ton of domain depth and custom implementation required for each vertical.

With a plugin-based harness, your team can write, test, and ship that last 20% on top of the shared platform without waiting on anyone else. When a plugin is useful beyond one team, anyone in the company can adopt it. *Subtly important, the code your engineers write stays proprietary instead of becoming another feature on a vendor's roadmap.*

## What building a plugin looks like

Say your company runs a shared base harness (`Sessions`, `Projection`, `Tools`, `LlmRuntime`, `Loops`) with default platform-managed persistence. It already encrypts data at rest and in transit, but the platform team still holds the keys and owns the shared database.

Now imagine leadership is working on an M&A deal with Legal and HR. Their chat application has access to highly sensitive documents, so sensitive that the payloads can't live in the shared database at all, and no platform engineer should ever be able to read them. They need every session encrypted with an AWS KMS key that *their* team controls, stored in a separate, isolated data store (like a dedicated S3 bucket). They should be able to add this functionality without affecting any other sessions or agents on the platform.

A plain tool can't do this, as it requires refactoring how the runtime persists state. With a plugin architecture, `persistence` is just a service slot, so the team writes a plugin that swaps out the default database for their own storage and layers KMS encryption on top:

```
import os
import boto3
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from pydis.core import Context, Service
from pydis.plugins.sessions import Session

class EncryptedSessions(Service):
    provide = "persistence"
    requirements = ("sessions",)

    def __init__(self, ctx: Context, config: dict):
        super().__init__(ctx)
        self.key_arn = config["kms_key_arn"]
        self.store = config["data_store"]
        self.kms = boto3.client("kms")

    async def save(self, session: Session) -> None:
        key = self.kms.generate_data_key(KeyId=self.key_arn, KeySpec="AES_256")
        nonce = os.urandom(12)
        ciphertext = AESGCM(key["Plaintext"]).encrypt(
            nonce, serialize_events(session.events), None
        )
        await self.store.put(
            session.id,
            {"encrypted_key": key["CiphertextBlob"], "nonce": nonce, "ciphertext": ciphertext},
        )

    async def load(self, session_id: str) -> Session:
        record = await self.store.get(session_id)
        data_key = self.kms.decrypt(CiphertextBlob=record["encrypted_key"])["Plaintext"]
        payload = AESGCM(data_key).decrypt(record["nonce"], record["ciphertext"], None)
        return self.ctx.sessions.restore(session_id, deserialize_events(payload))
```

Wiring this plugin into the harness is then just a one-line change:

```
harness = await (
    Harness()
    .plugin(Sessions)
    .plugin(Projection)
    .plugin(Tools)
    .plugin(LlmRuntime)
    .plugin(Loops)
    ### simple, one-line change
    .plugin(
        EncryptedSessions,
        {"kms_key_arn": LEGAL_KMS_KEY_ARN, "data_store": LEGAL_S3_BUCKET},
    )
    .build()
)
```

## Your company deserves a state-of-the-art harness

Business leaders like [Satya Nadella](https://www.microsoft.com/en-us/investor/events/fy-2027/latest-from-satya) and [Nikesh Arora](https://www.iconiq.com/videos/palo-alto-networks-ceo-nikesh-arora-on-where-ai-goes-next) have been arguing that companies need to control their intelligence and become less dependent on someone else's models. I believe the same argument applies to harnesses. Yes, the model generates responses, but the harness is what turns that intelligence into actual work. **And every company deserves a headless, state-of-the-art harness that adapts to how they actually work.**

After working with LLMs for the last four years, I've learned to stop burying the model call under unnecessary abstractions. In the same way there's something beautiful about `db.insert()`, there's something incredibly beautiful about the simplicity of `llm.generate()`. Your harness should be no different. It should be legible, reverse-engineerable, and every abstraction you add on top of it needs to earn its place.

Ultimately, this legibility unlocks something bigger. Most companies will not staff a dedicated platform team to build and maintain a custom harness from scratch, even if they want all of the benefits. But when the harness is clean and every plugin has a clear boundary, an engineer is not the only person capable of writing them. Imagine Glass adapting to your business in real time, writing, testing, and storing custom plugins on your company's behalf as your workflows, tools, and SOPs evolve.

<svg viewBox="0 0 470 310" role="img" aria-label="Isolated Python plugins per company running on top of Laminar under Glass"><g style="--step:1" data-ends="glass company-a"><path pathLength="1" d="M67 61L67 117" fill="none" stroke="currentColor"></path><polygon points="67,117 64,111 70,111" fill="none" stroke="currentColor"></polygon></g><g style="--step:1" data-ends="glass company-b"><path pathLength="1" d="M235 61L235 117" fill="none" stroke="currentColor"></path><polygon points="235,117 232,111 238,111" fill="none" stroke="currentColor"></polygon></g><g style="--step:1" data-ends="glass company-c"><path pathLength="1" d="M403 61L403 117" fill="none" stroke="currentColor"></path><polygon points="403,117 400,111 406,111" fill="none" stroke="currentColor"></polygon></g><g style="--step:3" data-ends="company-a laminar"><path pathLength="1" d="M67 193L67 249" fill="none" stroke="currentColor"></path><polygon points="67,249 64,243 70,243" fill="none" stroke="currentColor"></polygon></g><g style="--step:3" data-ends="company-b laminar"><path pathLength="1" d="M235 193L235 249" fill="none" stroke="currentColor"></path><polygon points="235,249 232,243 238,243" fill="none" stroke="currentColor"></polygon></g><g style="--step:3" data-ends="company-c laminar"><path pathLength="1" d="M403 193L403 249" fill="none" stroke="currentColor"></path><polygon points="403,249 400,243 406,243" fill="none" stroke="currentColor"></polygon></g><g style="--step:0" data-node="glass"><rect x="1" y="1" width="468" height="60" fill="none" stroke="currentColor"></rect><text x="15" y="27" fill="currentColor">Glass</text> <text x="15" y="47" fill="currentColor">Adapts to each company</text></g> <g style="--step:2" data-node="company-a"><rect x="1" y="117" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="15" y="143" fill="currentColor">Company A</text> <text x="15" y="163" fill="currentColor">approvals.py</text> <text x="15" y="179" fill="currentColor">erp_sync.py</text></g> <g style="--step:2" data-node="company-b"><rect x="169" y="117" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="183" y="143" fill="currentColor">Company B</text> <text x="183" y="163" fill="currentColor">escalations.py</text> <text x="183" y="179" fill="currentColor">crm_rules.py</text></g> <g style="--step:2" data-node="company-c"><rect x="337" y="117" width="132" height="76" fill="none" stroke="currentColor"></rect><text x="351" y="143" fill="currentColor">Company C</text> <text x="351" y="163" fill="currentColor">kms_vault.py</text> <text x="351" y="179" fill="currentColor">eu_storage.py</text></g> <g style="--step:4" data-node="laminar"><rect x="1" y="249" width="468" height="60" fill="none" stroke="currentColor"></rect><text x="15" y="275" fill="currentColor">Shared Harness (Laminar)</text> <text x="15" y="295" fill="currentColor">Sessions · Tool execution · Context · Permissions · Tracing</text></g></svg>

Isolated plugins per company, running on one shared harness.

If you want to talk agents, shoot me a DM on [X](https://x.com/alexosmonov) or connect on [LinkedIn](https://www.linkedin.com/in/thealexanderosmonov).

Author

Date

Category

[Engineering](https://glass.ramp.com/news/category/engineering)

Share