---
title: "Browser Automation as a Code Optimization Problem"
source: "https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem?utm_source=tldrnewsletter"
author:
  - "[[Arun Patro]]"
  - "[[Jalen Xing]]"
  - "[[Junho Choi <>]]"
published:
created: 2026-12-11
description: "How we made our browser agent faster and cheaper by having it write code instead of clicking, then letting other agents optimize that code, with an optimizer that throws out its own lucky wins."
tags:
  - "clippings"
---
Our old browser agent took almost five minutes, about 40 tool calls and 75 cents to put a MacBook in a cart. The new one does the same task in about a minute, for 9 cents. To get there, we needed to change two parts of our system: we had to let the browser agent write code instead of clicking, and offline we had our browser agent run evals on real sites outside of live user sessions, so then other agents can optimize reusable site functions the online agent calls.

So much finance work happens in a browser. When a vendor emails an invoice link, someone has to open it, download it, and save the PDF. If a vendor doesn't offer an API to retrieve that invoice, an agent has to go through those exact same steps. Agents need to be accurate since they are handling money, but they also need to be cheap and fast, or the cost-benefit doesn't work out.

![A Glass chat on the left: the user pastes a Stripe invoice link and asks for the PDF, amount and due date; Glass browses invoice.stripe.com, attaches the PDF and answers $1.11 USD due December 31, 2027. The downloaded invoice is open on the right.](https://builders.ramp.com/assets/glass-invoice-CYOxpXL1.png)

[Glass](https://glass.ramp.com/) using the browser agent to download an invoice.

Our first bet was to swap clicks for code, replacing 13 existing agent tools with 1 code tool. This single move more than doubled our eval pass rate, but we weren't satisfied. Once an agent's work is code, the same code can be measured, reviewed, and handed off to other agents to improve. So we began optimizing this code offline, which is what this post will primarily focus on. Of the 39 sites we tested, agent-written optimizations passed on 19. Across those 19 sites, median latency dropped 41% and median model cost dropped 65%.

The agents had no problem writing what seemed to be improvements, but there was no reliable way to distinguish a repeatable improvement from a one-off run. In one simulation, our own optimizer promoted a change that cut our pass rate in half. We had to learn how to distinguish real wins from noise, which turned browser optimization from a prompting problem into a code optimization problem.

## Clicking is expensive

A lot of browser agents work one action at a time. The model takes a look at a page, picks an action, and then waits:

```
TOOL CALL: screenshot()                → page image into context
TOOL CALL: click("Sign in")            → new page image into context
TOOL CALL: type("#email", "…")         → new page image into context
TOOL CALL: click("Billing history")    → new page image into context
…
TOOL CALL: click("Download PDF")       → new page image into context

25–50 calls. Every observation stays in context.
```

Each step requires a separate call to the model, turning a task that should take seconds into one that takes minutes. Screenshots can also accumulate in the model's context, making every turn slower and driving up token cost.

## Give the agent code

So we replaced clicking tools with just one tool, `RunCode`. The model writes a short program and `RunCode` executes it against the browser. The clicking and waiting happen within the program, and only the final results go back to the model's context window. This is similar to the principle in Anthropic's [code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) post, applied to browser automation.

```
await page.goto("https://www.ups.com/…/billing");
const rows = await page.locator("tr.invoice").filter({ hasText: "Oct 2026" }).all();
const files = [];
for (const row of rows) {
  const download = await clickAndWaitForDownload(row.getByText("PDF"));
  files.push(await download.path());
}
return { count: files.length, files };
```

![Two timelines for putting a MacBook in a cart. The old agent clicks through about 40 tool calls over 4:45 using 1.63M tokens for $0.75; the new agent writes code in 7 calls over 1:10 using 119K tokens for $0.09.](https://builders.ramp.com/assets/clicks-vs-code-DWt_EMY4.gif)

The same MacBook task, old agent vs new. Numbers are eval averages; the actions shown are illustrative.

That code snippet looks like Playwright on purpose. We decided early not to invent a language for the agent. Building a tidy domain-specific language (DSL) would have been easy and fun, but the model has read a lot of Playwright and TypeScript and none of ours, so the API inside `RunCode` sticks to familiar syntax like `page.goto`, `locator`, and `getByText`. This way the model doesn't waste tokens learning our syntax, and when it gets something wrong, the mistake is a familiar bug it already knows how to fix. We like to call this agent experience; treat the model like a brilliant developer using your API, but design for how LLMs actually work. That doesn't always mean cutting tokens; it's about controlling when the right information enters context so the feedback loop stays tight instead of noisy. For everything we put in the agent's context, and every second it spent waiting on the browser, we asked whether the agent needed it to make its next decision. If not, we cut it or externalized the work into code.

There were two considerations that were particularly important to the feedback loop. The first was reporting partial success; failures are rarely all or nothing. If a click went through but the read after it failed, the tool call result says `actions_completed: true` and tells the agent to reread the page before trying again. An action only counts as "safe to retry" when Playwright's log shows the action never reached the page. On a checkout page, a blind retry can mean a second order and a very unhappy user.

The second was giving the agent both positive and negative feedback, providing the richest context with as few tokens as possible to make the best next move. When something fails, the agent gets the error and the part of the page that caused the error, not a stream of screenshots or convoluted stack trace. The agent can then edit and rerun the program. This gives the agent a very tight feedback loop: a missed locator lists up to five similar controls that are visible on the page, a blocked click names the overlay in the way, and a timeout keeps the last useful state instead of Playwright's whole log. When the agent lands on a new domain, the agent gets that site's notes and function contracts and nothing about sites it never visits. The full SDK stays behind **`browser.help()`** until the agent asks for more info.

Above all else, the one invariant was to make sure our browser agent was secure. The code can touch the page and nothing else. This meant no shell, no filesystem beyond sandboxed browser downloads, and no network access beyond the page. This agent handles Ramp cards and customer credentials; it pays with single-purpose agent cards, and sign-ins come from a reviewed allowlist or the employee's own vault. The runtime fills login fields directly and blocks reading them back, so passwords and card credentials never reach page code.

## One agent, every caller

We soon realized that plenty of other agents across Ramp would need browser capabilities and we did not want to rebuild the same harness and primitives for each agent. Subagent-as-a-tool fits well here for two reasons: browsing would bloat the caller's context, and the handoff is small. One website can flood an agent's context window with screenshots and DOM dumps, while the task just needs a goal and a site as input and returns a brief outcome as output.

The browser agent runs as a subagent on [Laminar](https://builders.ramp.com/post/building-laminar), the harness behind Ramp's agent products: our finance assistants ([Glass](https://ramp.com/glass) and Ask Ramp) and our coding agent ([Inspect](https://builders.ramp.com/post/why-we-built-our-background-agent)).

```
{ "tool": "UseCloudBrowser",
  "initial_message": "Go to ups.com and download every invoice dated October 2026. Tell me if you need me to sign in." }
```

![Agent surfaces (Glass, Ask Ramp, background agents) call one shared browser agent with code execution, browser sessions, guardrails and evidence. It does real work in vendor portals, checkout, invoices and bill pay, and sends traces to evals and improvement agents that send back fixes.](https://builders.ramp.com/assets/browser-stack-BNrAFUfz.png)

One browser stack for every agent

Since the subagent sits behind a tool, we could improve and test the subagent on its own, measure each gain, and pass those gains to every caller.

## Measure it

Browser Factory, our eval system, starts the same Laminar agent directly and points the agent at a real website. Our main focus for these evals was simulating how a browser agent would interact with websites and checkout flows, measuring the outcome (pass, fail or blocked), the cost (time, dollars, tokens) and the agent trace. We benchmarked our previous iterations of browser agents against the new code agent and the results gave us the confidence before we shipped the new code agent to prod.

![Browser Factory comparing four agents on the same MacBook purchase case by pass rate, outcomes, agent time, tokens, cost and tool calls, with charts of recent runs.](https://builders.ramp.com/assets/browser-factory-CBmHE8T8.png)

Browser Factory runs every agent on the same case and compares pass rate, time, tokens, cost and tool calls.

Another area of focus was building robust grading systems. Agents were often reporting success too early, for example reaching a checkout page when the order was never placed. So we began to grade the evals based solely on the final state, checking each requirement of the task against the DOM, screenshots and trace. On 28 runs where whole-task and per-requirement grading disagreed, blind human labels agreed with per-requirement grading 22 times and with whole-task grading 4 times, with no false passes from per-requirement grading, and the other 2 labeled as blocked (more on judges in [Building LLM Judges to Judge LLMs](https://builders.ramp.com/post/building-llm-judges-to-judge-llms)). We also label failures that aren't the agent's fault, such as unexpected site outages, bot walls, or a test case that was flaky.

## Playbooks: a standard library for each site

Code fixed the round trips, but it didn't fix the websites.

On one coffee retailer's site, search shows no products to an automated browser, a guessed product URL quietly redirects to the homepage, and product tiles don't load until you hover over a section heading. With these small nuances in every site, the agent had to rediscover how to navigate this every session.

So we introduced playbooks, a markdown file per site with a few notes plus `site.*` functions the agent can call from its own code. The agent sees only each function's one-line contract and decides when to call the corresponding playbook based on the current site.

![A site playbook for bhphotovideo.com: frontmatter, short notes, and two site functions, searchProducts and addSearchProductToCart, that the agent calls from its own code. The run drops from 44.7s to 23.5s.](https://builders.ramp.com/assets/site-playbook-DxmW4CN-.png)

A playbook: short notes about the site, plus site.\* functions the agent sees only as one-line contracts.

In one of our site examples, B&H, two functions from playbooks took a run from 44.7s to 23.5s and from 5 code calls down to 2. A few rules make them work:

- **Claim success only after verifying.** The add-to-cart function reads the cart before it returns results.
- **Leave the choices to the agent, based on the user's intent.** Functions never pick a product.
- **Return less.** Compact results beat noisy DOM dumps.
- **Be transparent about what may have happened.** Every error says whether the action might have already gone through.

We had to write the first few by hand, which was tedious, but the agent's own traces usually told us exactly what we had to fix. So we started having agents write them.

## Let agents optimize the code

Once a playbook is code, improving the agent becomes an optimization problem:

|  | Definition |
| --- | --- |
| **Objective** | Lower latency and cost on a real task |
| **Constraint** | Pass rate no worse than main, on the same case and on a similar but different one (a fix for "buy an iPhone" must still work for "buy an iPad") |
| **Evidence** | Candidate vs main at the exact commit, up to 6 alternating runs each, win larger than baseline noise, no failed site functions |
| **Action space** | One site's playbook only (grader and eval case stay locked; triage handles bad cases separately) |

Agents do the work at every step, and a person still approves what merges:

![The optimization loop: production sessions become eval cases, which run hourly and are graded on the final page. Triage names one cause, an Inspect agent rewrites the playbook, a controller compares it with main, and a gate merges it only if it is faster or cheaper with no quality loss.](https://builders.ramp.com/assets/optimization-loop-yZh_1Zib.png)

The loop: agents find the work, run and triage evals, then write, prove and ship a fix. An engineer approves the merge.

1. **Find the work.** Twice a week, an agent reads recent agent sessions, finds tasks we don't test yet, and turns them into eval cases. Anyone can also describe a task to Inspect from Slack, and it writes, runs and refines the case, then opens a PR.
2. **Run and triage.** Playbooks need to stay fresh and evals need to run hourly on real sites. If a site redesigns and breaks a playbook, the agent falls back to writing fresh code so the run can still finish, and the hourly evals flag the playbook for a fix. When a case fails, triage names one cause: judge, case, playbook, site or flake. For example, we had one store's eval continuously failing, and found the requirement was wrong (the cart never shows the lid), so the triage agent fixed the case and left the playbook alone. When a retailer blocked our cloud browser, the triage agent changed nothing and flagged the eval case.
3. **Write, prove, ship.** Currently, agents write the playbook but engineers still need to merge the playbook PR. We see a world where agents can continuously merge and self-improve these playbooks.

On McMaster-Carr, a code agent without a playbook was actually slower than the old click agent: about 45s on an order versus 32s. An Inspect session read the traces and found that there were five code calls, two snapshots of a page that hadn't loaded yet, and a 15-second wait for text that could never appear (the part number on the order page is an input value, not text). Under our early bar, the Inspect agent wrote one function, `addPartToOrder`, and ran the case three times on main and three on the candidate branch: 45.3s → 23.1s, one code call, and 3 of 3 candidate runs passing.

## Telling a real win from a one-off

Two clean runs a side was our first bar for merging a playbook, but we encountered two main problems: noise and overfitting. One playbook took 110s on one run and 198s on the next, so at two runs a side, an unchanged playbook performs better about one time in five. The easiest way for an agent to pass a test is to write the eval into the playbook: the exact item, quantity or ZIP code, which guarantees passing the eval case but doesn't extend to other items.

![Illustrative run times for an unchanged playbook and a candidate. Only a candidate that lands outside the range the unchanged playbook already covers counts as a win.](https://builders.ramp.com/assets/noise-band-DGD29KCt.png)

Illustrative runs. A win counts only if it lands outside the range an unchanged playbook already covers.

Naive hill climbing quickly started to tend toward slop. If you simply keep whatever scored better on the last run, you end up chasing low signal noise or overfitting to the test. So the loop evolved into harness-opt, a campaign runner built by Ramp Labs engineer Jeff Zheng. It measures how much a site's results vary with no change at all, then runs the candidate and current playbooks in alternating runs, up to six times each. A change is accepted only if there's a gain that clears a noise threshold adapted from Google Research's [RRSI](https://github.com/google-research/rrsi) method and passes held-out sibling cases.

A check rejects any edit that names the case's item, quantity or address, and the winner has to pass sibling cases the agent never got to see. Running up to a dozen evals per campaign isn't free, so we only run the loop on higher value sites; `RunCode` sufficed for the majority of cases.

But to ensure the optimizer didn't also produce slop, we had to optimize the optimizer itself. Before turning harness-opt on, we simulated whole campaigns, and we'd often catch something we'd missed. For example, a playbook had passing runs that were twice as fast, but its pass rate had fallen from 100% to 50%. This was being accepted in every round and promoted, so we changed the rules before rollout: a lower pass rate must reject a candidate, however fast it is.

For UPS, one campaign cut a guest shipment from 264s to 74s at an eighth of the cost. On the other hand, for Domino's, a winner that was 46% faster never shipped because one of its functions failed once in the final check. We'd rather lose the 46% than ship a function that sometimes fails.

After each campaign, the agent writes down at most two lessons, and later campaigns start with them. Lessons about one site stay with that site, while more broadly applicable lessons that hold anywhere go to every campaign.

The fixes split the same way. Most are site-specific, so they land in a playbook and usually merge within a couple of hours. When the same failure shows up across many sites, the fix belongs in the agent itself whether that be its prompt, SDK, or error feedback. Agents draft most of those changes too, but that loop runs slower and stays engineer-approved, because every change has to hold up across the broader eval set. Most of the feedback rules earlier in this post came from that slower loop.

## Results

On the same 28 purchase sites, switching from clicks to code took the non-blocked pass rate from 33.5% to 81.5%, with 59% fewer tokens per passing run.

Since the evidence check went live, 19 of 39 sites got a playbook that passed it. On those sites, median latency dropped 41% and cost dropped 65%.

![Latency and cost reductions for 12 of the 19 sites where an agent-written playbook passed, against main on the same case. Medians across all 19: latency down 41%, cost down 65%. Per site, latency then cost: RockAuto down 68% and 76%; eBay down 68% and 66%; Bambu Lab down 57% and 90%; CAVA down 57% and 56%; McMaster down 49% and 70%; B&H down 47% and 53%; Ace Hardware down 42% and 48%; Logitech down 37% and 68%; Square invoice down 36% and 52%; CDW down 36% and 53%; Panera down 29% and 49%; Wingstop down 23% and 30%.](https://builders.ramp.com/assets/playbook-results-DxdSX-gz.png)

Selected agent-written playbooks, against main on the same case.

The other 20 did not pass. On Michaels, the playbook worked every time and still made the run 28% slower, so the loop declined it. On SupplyHouse, it couldn't get a clean run, rolled itself back, and left behind a rule we incorporated into the feedback loop: when a fix fails, make the function smaller.

Most of the pull requests behind this came from coding agents, too: of the 456 merged into Browser Factory between September 8 and October 31, 310 were from coding-agent branches.

*How we count: 28 sites is our clicks-vs.-code benchmark; 39 is the broader set tested after the evidence check went live. "Non-blocked" excludes bot walls and site outages; cost is provider-reported model spend; 41% and 65% are medians of each site's candidate-vs.-main change.*

## What we took from it

1. **Give agents code, not clicks, in a language they already know.**
2. **Evals are only as good as the grader.**
3. **Give agents one small, measurable part of the system to improve at a time.**
4. **Guard the optimizer against noise, overfitting, and pass-rate regressions.**

## Beyond playbooks

Ultimately, playbooks are workarounds for sites that constantly change and weren't built for the agentic era. Stripe's invoice pages now expose tools over WebMCP, and our agent calls them from its code instead of hunting for the download button. However, most sites still need to be navigated through clicks, and until the web evolves for agents, we will continue writing playbooks… or rather, the loop will. While browser automation happened to be a problem where this code-based approach yielded a quick ROI, none of this has to be specific to browsers. Wherever an agent's work is code you can measure, agents can improve it.

*Terms and conditions apply. Cards issued by Celtic Bank and Lead Bank, Members FDIC.*

### [Like what you see? Join us →](https://jobs.ashbyhq.com/ramp?utm_source=NrlKrPMv53)

Come build the future of finance automation that increases the lifespan of businesses.