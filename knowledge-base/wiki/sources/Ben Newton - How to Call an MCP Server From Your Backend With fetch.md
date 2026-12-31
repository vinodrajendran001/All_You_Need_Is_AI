---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-25-newton-mcp-server-fetch
source_title: "How to Call an MCP Server From Your Backend With fetch"
source_author: "Ben Newton"
source_url: "https://benenewton.com/blog/call-mcp-server-from-server-code"
tags:
  - source/summary
  - mcp
  - tool-use
  - security
  - reliability
source_ids:
  - src-2026-12-25-newton-mcp-server-fetch
status: active
---

# Ben Newton - How to Call an MCP Server From Your Backend With fetch

## Summary

This is a practitioner how-to post by Ben Newton, who builds VitalWall ("my live wall product") and runs MCP servers on it and on BlackOps. A VitalWall code sample had a server posting a cleared payment to a wall, and the `fetch` URL was the MCP endpoint. He had thought of MCP URLs as belonging to agents. His point: "An MCP server on the web takes a plain POST with some JSON in it. Any backend can send that, with no SDK and no model involved." The post covers four things:

- the call itself;
- when to skip the agent;
- which servers a single POST will not work on;
- what to lock down before production.

It is one developer's advice built around his own product. It has no measurements.

## Key claims

### The call

- A `tools/list` request with a bearer token returns "every tool with its name, a description and a schema for its inputs". "So the reference comes straight from the server you're about to call."
- Calling a tool "is the same POST with a different method" (`tools/call`). His TypeScript helper for Node 18 or newer does four things:
  - reads the token from the environment;
  - sends `Accept: application/json, text/event-stream`;
  - sets a five-second timeout (`AbortSignal.timeout(5000)`);
  - throws on a failed HTTP status, on a JSON-RPC `error`, and on `result.isError`.
- His example calls `post_item` with a `wall_id` and the content `'Payment cleared: $129.00'`. "The token stays in the server's environment and never gets near the page."
- The `isError` check is easy to miss. "A tool can fail and still hand you an HTTP 200." A wrong wall ID or a token without the right scope returns a normal response with `isError: true` inside. "MCP does that on purpose so a model can read the message and try again. If your code only checks `res.ok`, the post fails and your logs say it went fine."

### When to skip the agent

- "I'd use it when there's nothing to decide." Putting an agent in the middle adds "a model call, a wait and a chance it picks the wrong tool, all to run a line you already knew you wanted."
- The agent keeps the same tool. A request to Claude to post a note and the payment webhook both go through `post_item`: "Same endpoint and same tool, whether an agent or your own code makes the call."
- "If a product has a real REST API that does what you need, use that." This route is for when the MCP server exists and the REST API does not, or lacks the needed operation. From the builder's side, an MCP server's sign-in, input checks and tool list are "most of an API".

### Where one POST is not enough

- VitalWall's server "keeps no sessions and answers in plain JSON", so the helper covers it. Other servers depend on the MCP spec version they follow.
- **2025-11-25 and older.** The client sends an `initialize` request, then an `initialized` notification. The server can issue a session ID and "turn away any call that doesn't send it back".
- **2026-07-28.** "The handshake and the sessions are gone, and every call stands on its own." Each call must carry `MCP-Protocol-Version`, `Mcp-Method` and `Mcp-Name` headers, plus the version and client capabilities in a `_meta` block. VitalWall is still on the older versions.
- On both versions the server chooses JSON or an event stream. If the response starts with `data:`, it is a stream. Once sessions or streams are involved, he advises using "the official TypeScript SDK".
- "Some MCP servers only take OAuth, and a cron job can't click Allow. You want one that gives you an API token."

### What to lock down first

- **An agent might read what you post.** "Text your server sends through a tool today can land in some agent's context tomorrow, and text can carry instructions." Build the message from fields you control, such as the amount and an order number, and leave out anything a customer typed. "If you run the server, tell the agent which parts came from outside."
- **One token per job.** Use the smallest scope that works so one token can be killed alone. VitalWall's scopes are Read Walls, Write Items and Manage Walls; "A payment server needs Write Items and nothing else."
- **Check permission on every call** (server side): the scope and who owns the record, each time a tool runs. "Checking once when a client connects won't cover you, and on the newest spec there's no session to hang that check on."
- **Retries can run the tool twice.** "If the call worked and the response got lost, your retry does it again. The `id` in the JSON won't save you, because all it does is match a response to its request. The tool needs its own argument for a unique ID, and it has to ignore repeats. If it doesn't have one, leave the automatic retry off."
- **Tool names are now an interface.** "Tool names can't change quietly anymore." An agent reads the tool list and works with whatever is there, but code with a typed-in tool name breaks when the tool is renamed.

## Why it matters

The post treats an MCP server as an ordinary API that deterministic code can call. It gives a simple rule for when a model belongs in the path: only when something has to be decided. Two details carry beyond VitalWall:

- **In-band failures.** MCP reports tool failures inside a successful HTTP response so that a model can recover. Code that checks only the transport status logs a failure as a success.
- **Request IDs are not idempotency keys.** The JSON-RPC `id` only matches a response to its request. Duplicate suppression has to be an argument in the tool's own schema, and the tool has to honour it.

Both matter for [[Model Context Protocol]] and for retry policy in [[LLM Application Resilience]].

## Tensions / open questions

- **One developer, one friendly server.** VitalWall is his product, and its server is the easy case: no sessions, plain JSON. The post reports no failure rates and no tests on other servers.
- **"Tell the agent" needs a mechanism.** Editorial observation: the post asks server operators to tell the agent which text came from outside, but does not say how. [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]] argues that harnesses lack a standard way to mark such text.
- **OAuth versus unattended code.** Servers that require interactive OAuth cannot be called from a cron job. So the backend route depends on the provider also issuing API tokens.
- **Turning retries off leaves an unknown outcome.** Editorial observation: "leave the automatic retry off" avoids duplicate effects. But after a lost response, the caller still does not know whether the tool ran. The post does not say how to find out.
- **Statelessness moves checks to each call.** Per the post, the 2026-07-28 spec has no session to hang a permission check on, so authorization has to happen on every call.

## Affected pages

- [[Model Context Protocol]]
- [[LLM Application Resilience]]

## Raw capture

- [[knowledge-base/raw/sources/How to Call an MCP Server From Your Backend With fetch]]

## Citations

- Source URL: <https://benenewton.com/blog/call-mcp-server-from-server-code>
- Attribution: Ben Newton (capture author field), on his own blog. He describes VitalWall as "my live wall product" and mentions his MCP servers on BlackOps.
- Dates: published 2026-12-25 per the capture; captured 2026-12-30. The source ID uses the publication date. A `utm_source=tldrai` parameter was removed from the URL.
- Excluded: the closing BlackOps promotion and follow links. The post's demo and walkthrough links were not followed.

## Related pages

- [[Model Context Protocol]]
- [[LLM Application Resilience]]
- [[Tool Use and Function Calling]]
- [[Philipp Schmid - Why I'm Bullish on MCP for 2027]]
- [[Douwe Maan - Bitter Lesson-proof Primitives for Trustworthy Agents]]
- [[Dewan Ahmed - Sandboxes Are the New Permission Model]]
